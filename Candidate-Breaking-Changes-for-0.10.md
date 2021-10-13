# Candidate Breaking Changes for 0.10

This is a list of candidate breaking changes for 0.10. **We will not necessarily go through with all of them!** We're building a master list here so we can prioritize and decide which changes are worth it and which ones aren't worth the disruption.

## High priority

- [ ] Add a private field to `Throw` so that it can't be constructed by users
- [ ] [New Borrow API](https://github.com/neon-bindings/rfcs/pull/44)
- [ ] Make `Object::get()` and `JsFunction::call()` return generic type to eliminate need for casts
- [ ] Create functions from closures
- [ ] Drop the type argument from `JsFunction`

## Lower priority

- Align `argument_opt()` signature with `argument()` signature
- Rename `cx.global()` to `cx.global_object()` and add `cx.global::<JsFunction>("Array")`
- Eliminate panics based on throwing state by having (nearly) all APIs return a `Result`
- Eliminate the `Context` trait and make it just a struct, passing `Arguments` as a second parameter to Neon functions

# Soft Changes for 0.10

These changes can probably be done with aliasing to avoid backwards incompatibility

- Rename `downcast_or_throw()` <== let's try to avoid needing to do this, thanks to implicit downcasting in more contexts
- ~Keep `cx.global()` as-is and add `cx.get::<JsFunction>("Array")?`~ <== rejected: "context" suggests getting from local context, i.e. `this`

# Pushing to 0.11

- [No default backend](https://github.com/neon-bindings/neon/issues/786)
