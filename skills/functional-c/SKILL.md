---
name: functional-c
description: >
  Write C by thinking functionally and implementing imperatively, after Hartel & Muller's
  "Functional C": state the function as a pure recursive definition first, then derive the loop,
  the storage and the module interface from it by fixed transformations. Use this skill whenever
  the user asks to write, generate, review, refactor or design C code (C99 and later, including
  embedded and firmware C) — especially when they mention pure functions, side effects, global
  state, recursion versus loops, tagged unions, function pointers, callbacks with a context
  argument, opaque types, ownership or memory leaks. Apply it by default for "write this in C",
  "clean up this C", "make this C more functional", "get rid of this global", and for porting an
  algorithm from Haskell, OCaml, SML, Elm or Swift to C. Not for C++, and not for Objective-C.
---

# Functional C

Think functionally, implement imperatively. The functional version of a function is the
specification you can reason about. The C version is derived from it by a small set of
mechanical transformations, each of which preserves meaning. Efficiency comes from the
derivation, not from writing the mutable version first and hoping it is right.

Source: Pieter Hartel and Henk Muller, *Functional C* (Addison-Wesley, 1997). The book
uses SML and C89. This skill keeps its method and states it for C99 and later.

## The method

For any function that is not trivial, work in this order:

1. **Specify.** Write the type signature and a pure definition: by cases, recursive where
   needed. Pseudocode in an ML or Haskell notation is fine. It goes in a comment above the
   C function when the derivation is not obvious.
2. **Make it total.** Every case of the input has an answer or an explicit failure.
3. **Make it tail recursive** if it loops, by adding an accumulating argument.
4. **Transform to C** with the schemas below.
5. **Only then optimise** storage: reuse cells, open lists, in-place arrays. Each such step
   stays behind the same pure interface.

When reviewing existing C, run the method backwards: ask what pure function a loop
computes. If you cannot write that down, the loop is the problem, not your reading of it.

## Rules for every function

- **Pure by default.** The result depends only on the arguments. No reads of mutable
  globals, no writes outside the function's own locals.
- **Side effects are visible in the signature.** A function that works by side effect
  returns `void` (or a status) and takes a pointer to what it changes. A function that
  returns a value does not also change the world. Callers must be able to tell a function
  from a procedure by its prototype.
- **`const` is the default.** Declare a local `const` unless a loop schema assigns to it.
  Take read-only pointer parameters as `const T *`. A non-`const` pointer parameter means
  "this function may modify the pointee" and nothing else.
- **Total, not partial.** C does not warn about a missing case. End every `if` chain with
  an `else`, and every `switch` over a tag with a case for each enumerator. Handle the
  impossible case explicitly (`abort()`, an assertion, or an error result) instead of
  falling off the end of the function.
- **Initialise at declaration.** Declare a variable where its first value is known.
- **Smallest scope, shortest lifetime.** Temporaries live inside the loop body, not at the
  top of the function.
- **No casts to silence the compiler.** A cast tells the compiler to stop checking. Fix the
  types instead. The exception is the single cast from `void *` at the top of a callback,
  and in C that conversion is implicit, so write it as an initialised local, not a cast.
- **Machine arithmetic is not mathematics.** Integer overflow, integer division and
  floating-point rounding break algebraic laws. Reordering an expression is a change of
  meaning until shown otherwise.

## Recursion to loops

A recursive C function that is not tail recursive uses stack proportional to its depth.
Do not ship that for unbounded input. Derive the loop.

### Tail recursion becomes `while`

```
f(x) = if p(x) then f(g(x)) else h(x)
```

```c
T f(X x) {
    while (p(x)) {
        x = g(x);
    }
    return h(x);
}
```

The parameter is the loop variable. Nothing else is needed.

### Several arguments: multiple assignment, then order it

With arguments `(a, b)`, the recursive call `f(a', b')` is one simultaneous assignment
`(a, b) = (a', b')`. C has none, so split it into single assignments, and check each
right-hand side for a variable that has already been overwritten.

```c
/* gcd(m, n) = if n > 0 then gcd(n, m mod n) else m */
unsigned gcd(unsigned m, unsigned n) {
    while (n > 0) {
        const unsigned old_n = n;   /* (m, n) = (n, m % n) */
        n = m % old_n;
        m = old_n;
    }
    return m;
}
```

Writing `m = n; n = m % n;` here is the classic bug: `n` becomes 0 on the first pass.
When the assignments are independent, order them so each variable is read before it is
written. When they depend on each other, save the old value in a `const` local inside the
loop body. An identity assignment (`n = n`) is dropped.

### Non-tail recursion: accumulate first

```
fac(n)      = if n > 1 then n * fac(n - 1) else 1          -- not tail recursive
fac'(n, b)  = if n > 1 then fac'(n - 1, n * b) else b      -- tail recursive
fac(n)      = fac'(n, 1)
```

The accumulator carries what the pending multiplications would have done. This step
relies on a property of the operator (here associativity). Name it. For floating point or
overflowing integers the rewrite can change the result.

Then apply the `while` schema and inline the helper. The accumulator becomes a local
initialised to the base value:

```c
unsigned long fac(unsigned n) {
    unsigned long b = 1;
    while (n > 1) {
        b = n * b;
        n = n - 1;
    }
    return b;
}
```

### Several exits and several continuations

When the recursion ends in more than one place and continues in more than one way, use
`while (true)` with one branch per case. A termination case is a `return`. A continuation
case is the (multiple) assignment. Locals bound by `let` are computed at the top of the
body.

```c
double bisection(double (*f)(double), double lo, double hi) {
    while (true) {
        const double mid = (lo + hi) / 2.0;
        const double f_mid = f(mid);
        if (fabs(f_mid) < EPS) {
            return mid;
        } else if (fabs(hi - lo) < DELTA) {
            return mid;
        } else if (f_mid < 0.0) {
            lo = mid;
        } else {
            hi = mid;
        }
    }
}
```

Prefer several plain exits to one compound loop condition that encodes all of them.

### Folds over a range become `for`

| Functional form | C |
|---|---|
| `foldl f r [m..n]` | `acc = r; for (i = m; i <= n; i++) acc = f(acc, i);` |
| `foldr f r [m..n]` | `acc = r; for (i = n; i >= m; i--) acc = f(i, acc);` |
| `foldl f r (map g xs)` | same loop, `acc = f(acc, g(i))` |
| `foldl f r (filter p xs)` | same loop, `if (p(i)) acc = f(acc, i);` |

Keep generating the indices and accumulating the result as separate ideas in the
specification. Fuse them into one loop only in the C. Use `for` when the iteration count
is known on entry and `while` when it is not. With an unsigned index, `i >= m` never
fails when `m` is 0, so write the descending loop as `for (i = n + 1; i-- > m; )`.

## Data

### Algebraic data types: tag plus union

A sum type is an `enum` tag and a `union`, wrapped in one `struct`. Never read a union
member without checking the tag.

```c
typedef enum { SHAPE_CIRCLE, SHAPE_RECT } shape_tag;

typedef struct {
    shape_tag tag;
    union {
        struct { double radius; } circle;
        struct { double width, height; } rect;
    } as;
} shape;

static shape circle(double radius) {
    return (shape){ .tag = SHAPE_CIRCLE, .as.circle = { radius } };
}

double area(shape s) {
    switch (s.tag) {
        case SHAPE_CIRCLE: return PI * s.as.circle.radius * s.as.circle.radius;
        case SHAPE_RECT:   return s.as.rect.width * s.as.rect.height;
    }
    abort();
}
```

- Build values only through constructor functions, so the tag and the payload cannot
  disagree.
- Pattern matching is `switch` on the tag. List every enumerator and leave out `default`,
  so `-Wswitch` reports a constructor you forgot. Put the trap for a corrupt tag after the
  `switch`.
- Each case ends in `return` or `break`. Fall-through is not a matching feature.
- A recursive type needs a named struct: `typedef struct node node; struct node { ...; node *next; };`.

### Values and references

- Pass and return small structs by value. That is the pure interface and compilers handle
  it well.
- Pass a large struct by `const T *` for efficiency. This does not change the meaning.
- Pass by non-`const` pointer only when the function is a procedure that updates the
  pointee.
- Return several results as a struct, not through out-parameters, unless one of them is an
  error status.
- A pointer must not outlive what it points to. Never return the address of a local, and
  never store the address of a local in a structure that outlives the block.

### Sequences

An array is a mapping from indices to values. C stores no length with it and checks no
bound, so pass the length with the pointer (or wrap both in a struct) and either argue
that an index is in range or check it. Off-by-one at the upper bound is the default
mistake: the length is not the last index. A function that returns an array returns only
a pointer, so it must not point into its own stack frame.

## Higher-order functions

C has function pointers but no closures and no partial application. The replacement is the
**extra argument**: every higher-order function takes a `void *` next to the function
pointer and passes it through untouched. The callback receives it as its first parameter.

```c
typedef double (*real_fn)(void *env, double x);

double integrate(real_fn f, void *env, double lo, double hi);

typedef struct { double b, c; } quadratic_env;

static double quadratic(void *env, double x) {
    const quadratic_env *q = env;
    return x * x - q->b * x - q->c;
}

double example(void) {
    quadratic_env q = { .b = 2.0, .c = 3.0 };
    return integrate(quadratic, &q, 1.0, 4.0);
}
```

- One captured value is passed by pointer. Several are packed in a struct. That struct is
  the closure environment.
- The callback's parameter is `void *` and is converted on its first line. Do not declare
  the callback with the concrete pointer type and cast the function pointer at the call:
  calling through a function pointer of another type is undefined behaviour.
- `void *` is not a type variable. In `'a -> ('a -> b)` both `'a` are the same type. In C
  two `void *` are unrelated, and the compiler will accept the wrong environment for a
  callback. Check the pairing by reading the functional signature. Keep the environment
  type and its callback next to each other in one file.
- The environment must live at least as long as the last call through it. A callback
  registered for later (event handlers, timers, interrupt handlers) needs an environment
  with static or heap lifetime, never a local of the function that registered it.
- Prefer one general higher-order function with small callbacks over several specialised
  copies of the same loop.

Generic containers use the same mechanism: elements are `void *`, and the container takes
the element size and copies the element in, so a caller cannot leave a pointer to its own
local inside. Such a container is only as type-safe as its callers. Wrap it in typed
functions (or `static inline` wrappers) per element type at the module boundary.

## State

Three ways to write a generator, and which to choose:

```c
/* 1. Pure: state in, state out. Best building block; awkward when callers chain it. */
typedef struct { unsigned value; unsigned seed; } rng_step;
rng_step rng_next(unsigned seed, unsigned range);

/* 2. Hidden global: short calls, but impure and only one stream can exist. Avoid. */
unsigned rng_next(unsigned range);

/* 3. State lifted out: the caller owns the state and passes it explicitly. Default. */
typedef struct rng rng;
rng *rng_new(unsigned seed);
unsigned rng_next(rng *state, unsigned range);
void rng_free(rng *state);
```

Form 3 is form 1 with the old state overwritten in place of a new one returned. It still
has a side effect, but the effect is on an argument, so the prototype shows it. Two
independent streams are two states.

- Replace a file-scope or function-scope `static` variable by a state struct that the
  caller creates and passes in. This is the standard fix for "this function cannot be
  tested" and "this module cannot be used twice".
- A global is acceptable when the thing is truly single and external to the program
  (a memory-mapped register, `errno`). Then keep it `static` to one module and expose
  functions, not the variable.
- When an argument list grows because the same values travel together through every
  call, group them in one struct and pass that.

## Efficiency behind a pure interface

A function may use assignment, reuse of cells and in-place update internally, provided a
caller cannot tell it from the pure version. Hide the mutation in a `static` helper when
it does not fit that rule.

### Open lists: build in order without recursion

Mapping, filtering, copying or reading into a linked list is not tail recursive when it
conses on the way back. Accumulating reverses the list. In C, keep a pointer to the
pointer that the next cell must be stored through:

```c
node *list_copy(const node *xs) {
    node *result = NULL;
    node **last = &result;
    for (; xs != NULL; xs = xs->next) {
        node *cell = node_new(xs->head, NULL);
        *last = cell;
        last = &cell->next;
    }
    return result;
}
```

`last` starts at the result variable and then follows the `next` field of the newest
cell, so the empty case and the append case are the same code. The same shape gives
`append`, `map`, `filter`, and reading a stream into a list.

### Unroll, then specialise

`while (c) { s; }` equals `if (c) { s; while (c) { s; } }`. After unrolling, the first
iteration can be simplified using the known initial values. Use it to remove a
first-time-only test from a loop body.

### One pass over a stream

A stream (`FILE *`, a socket, a UART) can be read once. If the specification needs the
data twice, either merge the two folds into one loop that carries both accumulators, or
buffer exactly the window the algorithm looks back over. Do not read the whole input into
memory by default. Merging trades two reusable functions for one specialised one: keep
the separate versions in the specification.

### Arrays in place

The functional algorithm on lists (quicksort by filtering) explains why the result is
right. The array version (partition in place) is a different program that reuses the
caller's storage. Present it as a procedure: `void sort(T *xs, size_t n)`. Derive it from
the understanding of the list version, and state the loop invariant in a comment.

## Storage

The functional specification assumes a garbage collector. C does not have one, so every
function's contract includes what it does to storage:

- Document for each pointer parameter and result: borrowed, copied, or ownership
  transferred. `append(xs, ys)` that copies `xs` and shares `ys` is a different function
  from one that copies both.
- Free a block where its last reference dies, in the same function when possible.
  Freeing too early gives a dangling pointer. Freeing too late, or never, is a leak.
- Read what you need from a cell before freeing it (`next = xs->next; free(xs); xs = next;`).
- Check every allocation result. Allocate with `sizeof *p`, not `sizeof(type)`.
- When the number of references cannot be known statically, count them at run time:
  start at 1, increment on each copy of the pointer, decrement on each drop, free at 0.
  Reserve this for large, infrequently allocated objects.
- When allocation must be avoided (firmware, interrupt context), keep the same interfaces
  and let the caller supply the storage: a buffer and its length, or a state struct.

## Modules

- The header is the interface, the `.c` file is the implementation. Export only what
  clients need. Everything else is `static`.
- **Abstract data types:** the header declares `typedef struct thing thing;` and
  functions on `thing *`. The struct body is defined only in the `.c` file. Clients can
  hold and pass the pointer but cannot depend on the layout.
- A module's implementation includes its own header, so the compiler checks the
  definitions against the prototypes.
- Guard every header against double inclusion.
- Macros are textual substitution, not functions: arguments may be evaluated twice and
  precedence leaks. Use `static inline` functions and `enum` or `static const` constants.
  Keep macros for what only the preprocessor can do.
- Hide a platform or device dependency behind a module whose interface is a struct of
  function pointers plus a `void *` state. That is the extra-argument technique applied to
  a whole driver, and it lets a test supply a fake.

## Review checklist

When reviewing or refactoring C, report these first:

1. A function that returns a value and also mutates something reachable by the caller.
2. Mutable file-scope or `static` local state that could be a caller-owned struct.
3. A recursive function with unbounded depth, or a loop with no stated function it computes.
4. Sequential assignments derived from a simultaneous update, in an order that reads an
   already-overwritten variable.
5. A union read without a tag check, a `switch` on a tag that does not cover every
   enumerator, or a missing final `else`.
6. A cast, especially of a function pointer or to and from `void *`, and a `void *`
   environment paired with the wrong callback.
7. A pointer that can outlive its target: the address of a local returned or stored, and a
   callback environment on the stack.
8. An allocation with no owner named, a missing `free`, or a use after `free`.
9. Struct layouts or helper functions exposed in a header that clients do not need.
10. A function-like macro where a `static inline` function would do.

For each finding, give the pure function the code was meant to compute and the derived
replacement, not only the complaint.
