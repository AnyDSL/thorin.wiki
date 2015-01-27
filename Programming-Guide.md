# Programming Guide

This guide describes the most important classes and programming concepts in Thorin. Please make sure to also read about the intermediate representation [Thorin](thorin) itself. This guide assumes that you are already familiar with Thorin.

## A First Tutorial

Before getting into detail, let us discuss how to manually construct a Thorin representation of the following program:

```rust
fn main(i : int) -> int {
    a : int;
    if (i == 0)
        a = 23;
    else
        a = 42;

    return a;
}
```

As outlined in the [Thorin documentation](thorin) this program is represented in Thorin as follows:

```
main(i : u32, return : fn(u32)) : fn(u32, fn(u32))
    u1 cond = cmp_eq i, u32 0
    fn() to = select cond, if_then, if_else
    to()

if_then = lambda() : fn()
    next(23)

if_else = lambda() : fn()
    next(42)

next(a : u32) : fn(u32)
    return(a)
```

Now let us construct this program with the C++ API:

```cpp
World world; // serves as container for our program

// create the four functions:
auto main = world.lambda(world.fn_type({world.type_u32(), world.fn_type({world.type_u32()})}));
auto if_then = world.lambda(); // defaults to 'fn()'
auto if_else = world.lambda(); // defaults to 'fn()'
auto next = world.lambda(world.fn_type({world.type_u32()}));

// create comparison:
const Def* cmp = world.relop_cmp_eq(main->param(0), world.literal_u32(0));

// wire lambdas
main->branch(cmp, if_then, if_else);
if_then->jump(next, {world.literal_u32(23)});
if_else->jump(next, {world.literal_u32(23)});
next->jump(main->param(1), {next->param(0)});
```

Here, we computed SSA form manually. However, if we look at the original example it is not directly visible where to add parameters to local functions and so forth. For this reason, AnyDSL offers a built-in SSA construction algorithm. Simply create a unique number which serves as handle for each variable.

```cpp
World world; // serves as container for our program

// create the four functions:
Lambda* main = world.lambda(world.pi({world.type_u32(), world.pi1(world.type_u32())}));
Lambda* if_then = world.basicblock(); // same as world.lambda() but this time if_then is "unsealed"
Lambda* if_else = world.basicblock(); // same as world.lambda() but this time if_else is "unsealed"
Lambda* next = world.lambda(world.pi({world.type_u32()}));

// create comparison:
const Def* cmp = world.relop_cmp_eq(main->param(0), world.literal_u32(0));

// seal "basic blocks" as soon as possible, i.e., you promise to not add additional predecessors later on
main->branch(cmp, if_then, if_else);
if_then->seal();
if_else->seal();

// We use handle '0' to represent variable 'a' in the original program.
// Now let us create the assignments:
if_then->set_value(0, world.literal_u32(23));
if_else->set_value(0, world.literal_u32(42));

// wire next
if_then->jump(next, {});
if_else->jump(next, {});
next->seal();
next->jump(main->param(1), {next->get_value(0, world.type_u32()}));
```

Please refer to [Braun et al.](http://www.cdl.uni-saarland.de/papers/bbhlmz13cc.pdf) for details about this algorithm.

## Basics

### Casts

Use the `as` method as static cast. An assertion will be raised in the debug version if this cast is not possible during runtime. Moreover, it is checked at compile time whether the target type of the cast is a subtype of the casted type. Thus, prefer the `as` method over an ordinary cast. The `isa` method is a more convenient version of a `dynamic_cast`. It also checks subtyping:

```cpp
const T* a = foo->isa<T>(); // short hand for: const T* t = dynamic_cast<const T*>(foo)
      T* b = foo->isa<T>(); // short hand for:       T* t = dynamic_cast<      T*>(foo)

const T* a = foo->as<T>();  // short hand for: const T* t = static_cast<const T*>(foo)
      T* b = foo->as<T>();  // short hand for:       T* t = static_cast<      T*>(foo)
```

Note that in C++ you can do the following to build a "type-if":

```cpp
void foo(const Def*) {
    if (auto primop = def->isa<PrimOp>()) {
        // do sth with primop
    else if (auto param = def->isa<Param>()) {
        // do sth with param
    } else {
        auto lambda = def->as<Lambda>(); // must be a Lambda; there are only three kinds of definitions
        // you can also get rid of const in the case of a Lambda (see below)
        Lambda* lambda = def->as_lambda();
        // do sth with lambda
    }
}
```


### Array and ArrayRef

An `Array` is just a fixed sized array allocated on the heap:

```cpp
Array<int> a(10); // an array of 10 ints
```

An `ArrayRef` _points_ to an `Array`, `std::vector` or a C-style array:

```cpp
ArrayRef<int> ref(a); // points to 'a', no additional dynamic memory operations (heap operations) are performed
```

This is the preferred class when passing a list of things to functions. AnyDSL makes heavy use of this. Remember that `ArrayRef` already _is_ the reference. So pass this class _as value_ to other functions. References to an `ArrayRef` are almost always superfluous.

Note that `ArrayRef` has an constructor for [std::initializer_list](http://en.cppreference.com/w/cpp/utility/initializer_list). Thus, all functions/methods expecting `ArrayRef`s can also use C++11's brace syntax:

```cpp
auto pi = world.pi({world.type_u32(), world.type_u32(), world.type_u64()}); // pi(u32, u32, u64)
```

### Ranged-based `for`

In previous versions, AnyDSL provided a fancy `for_all` macro. As development has now switched to C++11, we strongly encourage to make extensively use of ranged-based `for` and `auto`. Note that the aforementioned `Array` and `ArrayRef` classes work just fine with range-based `for`.

## Definitions

As outlined in the [Thorin guide](thorin) there exists three possibilities to define values:

1. primops,
2. lambdas and
3. their parameters.

Each definition inherits from the `Def` class. A `Primop` class inheriting from `Def` is the base class for all primops. The `Lambda` class (also inheriting from `Def`) represents a function. Once created, a `Lambda` instance automatically creates its parameters (represented by the `Parameter` class which is the third and last class inheriting from `Def`):

```cpp
World w;
Lambda* lambda = w.lambda(w.pi2(w.type_u32), w.type_f32()); // create a lambda of type pi(u32, f32)
const Param* uparam = lambda->param(0);
const Param* fparam = lambda->param(1);
```

We can later on add additional parameters if required. Pay attention that any potential users of this lambda are likely to become broken. Thus, only do this when constructing a function but never afterwards:

```cpp
lambda->append_param(w.type_u1)); // lambda is now of type pi(u32, f32, u1)
const Param* bparam = lambda->param(2);
```

Note that lambdas are always mutable. You can always modify their contents. In particular, you would like to fill a lambda by specifying a body. You do this by letting this function jump to a target:

```cpp
lambda->jump2(some_function, uparam, fparam)); // creates a jump: some_function(uparam, fparam)
```

An assertion is raised if a type error occurs, i.e., `some_function`'s type must be `pi(u32, f32)`.
You can always update the body to your liking:

```cpp
lambda->jump3(some_other_function, a, b, c);
```

Do not worry about leaking memory. This is all handled by AnyDSL. Any definitions which become dead and/or unreachable will be deleted after invoking `cleanup`:

```cpp
w.cleanup(); // get rid of dead and unreachable code; also unused types will be destroyed.
```

## The World

The most important class in AnyDSL is the `World` class. This class serves three main purposes:

* It is a factory class to construct functions, primops and types. The constructor of the actual classes are private. Always use `World`'s factory methods to retrieve an instance of your node.
* When constructing primops several local optimizations are performed (see below).
* The whole program you want to construct lives in a `World` instance. You can create several `World` instances. But these are completely independent of each other. If you mix things across world instances your program is broken.

## The C++ `const` qualifier and mutating objects

Once created, primops, types and parameters are immutable. They are internally stored in the `world`; parameters are handled by their `Lambda`. For this reason you will always get `const` pointers to parameters and primops. 

### Mutating Lambdas

However as outlined above, lambdas are mutable. To be on the safe side you will always get `const Def*` objects. If this object is in fact a `Lambda` you want to get rid of the `const` qualifier as lambdas are mutable. Use the `as_lambda` and `isa_lambda` for this purpose:

```cpp
void foo(const Def* def) {
    if (Lambda* lambda = def->isa_lambda()) { // dynamic_cast
        // you may now mutate 'lambda'
    }
    //...
    Lambda* lambda = def->as_lambda(); // static_cast (checked in the debug version)
    // you may now mutate 'lambda'
}
```

### Mutating Primops and Parameters

Primops and Parameters cannot really be mutated. Instead, create a new thing and replace the old node with the new one:

```cpp
const PrimOp* old_primop = ...;
const PrimOp* new_primop = ...;
old_primop->replace(new_primop);
```

From now on, `old_primop` still lives in the `World` but it is dead. Unless you create new users for `old_primop` it will be wiped out as dead code after the next invocation of `World::cleanup()`. Maybe you want to "update" the second operand of some primop. You can do this by "rebuilding" the primop in question:

```cpp
const ArithOp* add = ...;
Array<const Def*> new_ops = add.ops();
new_ops[1] = world.literal_u32(42);
const PrimOp* updated = world.rebuild(add, new_ops);
add->replace(update);
```

## Primops and Local Optimizations

When ever you construct a new primop, local optimizations are performed in order to simplify the program under construction. For this reason, `World`'s factory methods always return `const Def*`:

```cpp
const Def* def = world.arithop_add(world.literal_u32(1), world.literal_u32(2));
// def is NOT an ArithOp; it is a PrimLit of value 3
```

Thus, never assume anything about `def`. And there really is no reason to do this. It may even be the case that due to the built-in common subexpression elimination you get a pointer to a definition you have already built:

```cpp
const Def* def1 = world.arithop_add(a, b);
// ...
const Def* def2 = world.arithop_add(a, b);
// def1 == def2 due to the built-in CSE
```
