+++
title = "On implicit default traits and trait definitions"
date = 2026-12-10
authors = ["lcnr"]
extra.cross_post = "https://lcnr.de/blog/2026/12/10/implicit-default-traits-trait-definitions.html"
extra.goals = ["move-trait", "scalable-vectors"]
+++


It would be really nice to change Rust to support immoveable and unforgettable types. For this, we're currently experimenting with adding new implicit default trait bounds in Rust with the goal of potentially adding `Move` and `Forget` traits. See [the relevant Project Goal](https://github.com/rust-lang/goals/issues/635) and [zulip channel](https://rust-lang.zulipchat.com/#narrow/channel/549962-t-lang.2Fmove-trait). We're still very much experimenting here, but it is quite exciting. This work is also relevant for [extern types and scalable vectors](https://github.com/rust-lang/goals/issues/270).

I am approaching this from the perspective of "performance is hard", and "allowing the ecosystem to migrate is hard". There are other challenging issues here, but I am far less involved with these. This post is about ecosystem migration.

We don't want adding new implicit trait bounds to be a breaking change. We want library authors to update their crate to opt-out of these bounds without causing a breaking change. This does not work for trait definitions. A trait definition is both a promise to users of that trait, and a set of requirements for implementors of the trait. Trait definitions are constrained in both directions, so any changes to them are breaking by default. There are three places where implicit bounds become relevant. I am going to use `Forget` in all of the examples.

This blogpost supersedes on [a previous blogpost of mine](https://lcnr.de/blog/2025/11/28/implicit-auto-traits-assoc-types.html).

## Supertrait bounds and generic parameters

We need to add `Forget` as an implicit supertrait bound as otherwise the trait item definitions and default values/method bodies would stop being well-formed.
```rust
struct Adt<U>(U);
trait Bar<V> {}
fn is_forget<X>() {}

trait SelfBound: Sized {
    type Assoc: Bar<Adt<Self>> + Bar<Self>;
    fn foo(_: Adt<Self>) {
        is_forget::<Self>();
    }
}

trait TraitParam<T> {
    type Assoc: Bar<Adt<T>> + Bar<T>;
    fn foo(_: Adt<T>) {
        is_forget::<T>();
    }
}
```
As we need to add an implicit `Forget` bound on `U` and `X`, we also need to add one on `Self` and `T` here.

A library author can remove the implicit default bound on the generic parameter of `TraitParam` as long as the definition of `TraitParam` does not actually rely on it. A library author cannot remove the implicit bound on `Self` of `SelfBound`, even if no item definition or item default value depends on it, as we tend to elaborate super traits by default.
```rust
trait Elaborated {}
trait Trait: Elaborated {}
fn is_elaborated<T: Elaborated>() {}
fn foo<T: Trait>() {
    // This compiles, stops compiling when removing the `Elaborated`
    // supertrait bound.
    is_elaborated::<T>(); 
}
```
For this, [waffle](https://github.com/WaffleLapkin) has suggested to add a way to get *required, but not elaborated* supertrait bounds, see [this zulip discussion](https://rust-lang.zulipchat.com/#narrow/channel/144729-t-types/topic/Required.2C.20but.20.28mostly.29.20not.20implied.20.28trait.29.20bounds/with/640195873). These would also allow library authors to remove the implicit super trait bound without causing a breaking change 🎉

## Associated type defaults

These are worse unfortunately. One major issue has been `<&ExternType as Deref>::Target`. References to extern types cannot implement `Deref` as the extern type is not `MetaSized`. See the [Sized Hierarchy tracking issue](https://github.com/rust-lang/rust/issues/144404).

Users of the trait very much rely on that item bound, so removing it later on is a breaking change.
```rust
trait Trait {
    type Assoc;
}

fn implicitly_requires_forget<T>() {}
fn foo<T: Trait>() {
    implicitly_requires_forget::<T::Assoc>();
}
fn bar<T>() {}
```

### Elaboration schenanigans

We could do a specialized fix, which changes elaboration of `T: Trait` in an edition-dependent way. Where in current editions, we implicitly add a `T::Assoc: Forget` bound. This is quite weird in a lot of ways and does not seem like a good solution we can expose to users. It is a lot more practical for traits from the standard library, e.g. `Deref`.

Users need a way to opt-out of this implicit bound in their function definitions, e.g. how can `bar` be changed to accept impls of `Trait` for which `T::Assoc: Forget` does not hold. It would be unfortunate if old editions had no way of actually representing this. This would also affect traits from the standard library.

#### Why this is not a good general approach

Would we do this novel kind of elaboration for all traits, or only for existing ones; how do we distinguish between existing and newly added traits.

---

It does not work for all traits, as traits which are recursively reachable via item bounds would cause elaboration to diverge.
```rust
trait Trait {
    type Assoc: Trait;
}
fn foo<T: Trait>() {}
// would be elaborated to
fn foo<T: Trait>()
where
    T::Assoc: Forget,
    T::Assoc::Assoc: Forget,
    T::Assoc::Assoc::Assoc: Forget,
    // .. and so on
{}
```
Alternatively, we could add a new kind of `Clause` to the compiler to do this elaboration on demand. This would solve elaborating the where-clauses as assumptions. I don't see how we can prove such diverging where-clauses in the general case however. I don't think this is practical.

---

The way elaboration works inside of the trait definition itself is weird, we'd probably disable it there, as in, trait items don't get a `Self::Assoc: Forget` where-bound. This is fine as due to the potential divergence of this elaboration approach elaborating like this would have to be opt-in anyways.

---

This sort of elaboration does mean that `T: Deref` where-clauses on trait items is scuffed as even with this edition-dependent hack, there's no future-compatible way to migrate traits which rely on `T: Deref` to stop relying on `T::Assoc: Forget`.

### FCW on missing `Forget` bounds

I introduced the idea of lowering missing trait bounds to future-compatability warnings instead of hard errors in [a previous blogpost](https://lcnr.de/blog/2025/11/28/implicit-auto-traits-assoc-types.html). Talking with [David Wood](https://github.com/davidtwco), [Yosh Wuyts](https://github.com/yoshuawuyts), and [lqd](https://github.com/lqd) I walked away from our meeting[^1] expecting that we want this FCW to support not adding or migrating away from these implicit default bounds.

The approach from our meeting notes was to start with an implicit `Forget` bound and then allow users to remove item bounds without this being a breaking change.

This is unfortunately also non-trivial. There's no way users can fix the FCW if they are in a trait implementation. For that, they'd need to change the trait definition and that cannot be done without being breaking. I don't know how I feel about FCWs which cannot really be fixed.
```rust
// crate A
trait Trait {
    // Libraries want to opt-out of requiring
    // associated types to implement `Trait`
    // without this being a breaking change.
    type Assoc: ?Forget; 
}

fn requires_forget<T: Forget>() {}
// crate B
trait Other {
    fn foo<T: Trait>();
}
// crate C
impl Other for MyType {
    fn foo<T: Trait>() {
        // This will FCW, there's no way to fix that
        // FCW without propagating it up to crate B.
        requires_forget::<T::Assoc>();
    }
}
```

## Where does this leave us

I feel like there are two open questions here:
- is it fine to consider something a minor change if it results in potentially unfixeable FCW?
- is adding support for this FCW still desirable?

I am unsure about the first question. I am personally weakly inclined towards no. We should implement required - but not elaborated - supertraits, so that we don't have to add implicit supertrait bounds for new traits.

I think we should initially consider relaxing item bounds to be a breaking change and then long-term give users powerful tools to evolve their trait definitions, this is something we want to tackle as part of the [Library Trait Evolution Initiative](https://rust-lang.zulipchat.com/#narrow/channel/612373-t-lang.2Flibrary-trait-evolution). I've unfortunately haven't engaged too much with this recently, but consider this to be more generally a quite impactful effort, if we're able to come up with a good design here.

Whether this FCW is more generally desirable is a more interesting question to me. I would like us to strengthen the trait bounds of standard library functions without this being a breaking change. One concrete example here might be casting to `dyn Any` requiring an explicit trait bound to give us more design space and to increase our parametricity guarantees. I don't particularly care about this example itself, do think that not having the ability to do such changes at all is preventing us from even coming up with cases where it'd be useful. *Build it and they'll come*.

## Generic parameters of trait items

Even harder than associated type bounds are generic parameters of trait items. Removing the implicit trait bounds there is also breaking. This should also be covered by the [Library Trait Evolution Initiative](https://rust-lang.zulipchat.com/#narrow/channel/612373-t-lang.2Flibrary-trait-evolution).
```rust
// crate A
trait Trait {
    type Assoc<T>;
    fn foo<U>();
}

// crate B
struct MyType;
impl Trait for MyType {
    type Assoc<T> = ReqForget<T>;
    fn foo<U>() {
        require_forget::<U>();
    }
}
```

## Random note about default items

Imagine a trait which requires `Self: Forget` only in a default method. This means the trait author wouldn't be able to weaken this requirement as doing so would break the default method. A solution for this was part of the original [specialization RFC](https://github.com/rust-lang/rfcs/blob/main/text/1210-impl-specialization.md): [`default impl`](https://github.com/rust-lang/rfcs/blob/main/text/1210-impl-specialization.md#default-impls). Would be nice to have this in some form :)


[^1]: meeting nodes: https://hackmd.io/PIDAU3bOTsKMULd9S2IKPQ