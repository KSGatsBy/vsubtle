# vsubtle

Partial Verus verification of `subtle` 2.6.1. The reference source is in `upstream/`.

**What is proved**

- `Choice::unwrap_u8` returns the underlying `u8` exposed by the closed `Choice::raw` specification.
- `CtOption::new(value, is_some)` constructs a `CtOption<T>` whose closed `spec_value` and `spec_is_some` specifications equal `value` and `is_some`.
- `CtOption::expect(msg)` and `CtOption::unwrap()` return `spec_value()` when the raw value of `spec_is_some()` is exactly 1. This precondition matches the runtime assertion in each method.
- `CtOption::is_some()` returns the exact `Choice` tag exposed by `spec_is_some()`.
- `Option::<T>::from(source)` and `source.into_option()` for `source: CtOption<T>` return `Some(source.spec_value())` exactly when `source.spec_is_some().raw() == 1`. Both return `None` for every other tag, with no precondition on the tag or the payload.
- `BlackBox::new(value)` stores `value` as observed through `BlackBox::spec_value()`.

For choices whose raw tag is 0 or 1, the following proofs use the contracts of `ConditionallySelectable`:

- `conditional_select` specifies the first input for 0 and the second for 1. The default `conditional_assign` preserves the receiver for 0 and copies the other value for 1. The default `conditional_swap` preserves both values for 0 and exchanges them for 1.
- The signed and unsigned 8-, 16-, 32- and 64-bit integer implementations satisfy all three contracts. The 128-bit implementations do too when the `i128` feature is enabled. The proofs cover both outputs of the swap.
- `Choice::conditional_select` satisfies the selection contract by delegating to the verified `u8` implementation.
- The blanket implementation of `ConditionallyNegatable::conditional_negate` requires a binary selector and a valid call to negation on `&T` for either selector. It computes the negation before selecting. On normal return, 0 preserves the original value. For 1, the result satisfies the postcondition of `<&T as Neg>::neg` on the original value. It also equals the reference negation's `neg_spec` when `<&T as NegSpec>::obeys_neg_spec()` holds. A specification for `T` alone does not establish this condition for `&T`.
- `CtOption<T>::conditional_select` selects both the payload and the tag from the first input for 0 and the second input for 1. Only the selector needs a valid tag.
- `CtOption::map(f)` preserves the tag. It evaluates `T::default()` for either tag, so normal return guarantees that some value satisfies the default postcondition. For 1, the closure must accept the stored value and its postcondition relates that value to the new payload. For 0, the closure must accept every value allowed by the contract of `T::default()`. The new payload satisfies the closure's postcondition for some such default value.
- `CtOption::unwrap_or(def)` returns the stored value for 1 and `def` for 0.
- `CtOption::unwrap_or_else(f)` requires the precondition of `f` for both tags because the implementation always calls it. On normal return with tag 0, the result satisfies the postcondition of `f`. With tag 1, the result equals the stored value and there exists a value satisfying the postcondition of `f`. That fallback value may differ from the stored value.

**Verified caller with a known tag**

The caller supplies the fact that `tag.raw() == 1`. The contract of `CtOption::new` preserves both the tag and the payload, so `unwrap` can return the payload without an extra runtime check in the caller.

```rust
use subtle::{Choice, CtOption};
use vstd::prelude::*;

verus! {
pub fn unwrap_known_some<T>(value: T, tag: Choice) -> (result: T)
    requires tag.raw() == 1u8,
    ensures result == value,
{
    CtOption::new(value, tag).unwrap()
}
}
```

The byte conversion `Choice::from(1u8)` has no verified contract establishing that its raw tag is 1. The example starts after the caller has established the tag independently.

**Trust and limits**

The proofs rely on Verus and `vstd` with no crate-local trusted code. The generic results require implementations that meet the trait contracts. The `ConditionallySelectable` implementations for `Ordering` and arrays remain unverified. The proofs do not establish a global invariant on `Choice` or constant-time behavior. `BlackBox::get`, the `black_box` optimization barrier, `Choice::not` and the remaining `CtOption` methods are outside this scope. `verikit.toml` records the invariants relied on for the 2 upstream `unsafe` audit sites in `src/lib.rs`.

**Reproduce**

```sh
cargo vk check-all
cargo vk test --no-default-features
cargo vk test --all-features
rustfmt --edition 2018 --check src/lib.rs
```
