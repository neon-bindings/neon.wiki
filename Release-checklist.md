These are the steps for publishing a new release of Neon:

<details><summary>Update release notes</summary>

  - Update the release notes in `RELEASES.md`.
  - Update the authors list in `AUTHORS.md` with any new contributors.</details>

<details><summary>Bump version numbers</summary>

  - Run `./dev/bump.sh patch`
  - Visually verify the printed diff</details>

<details><summary>Validate the repo</summary>

  - Run `./dev/validate.sh`
  - Ensure the validation passed</details>

<details><summary>Commit, push, and release on GitHub</summary>

  - Run `./dev/commit.sh dherman`
  - Input personal access token when prompted</details>

<details><summary>Publish</summary>

  - Run `./dev/publish.sh`</details>

## Steps to manually publishing N-API pre-release

The following should be performed _prior_ to the full release.

1. In `Cargo.toml`:
   1. append `-napi` to the release number: `a.b.c-napi`.
   1. Change the `default` feature flag to `napi-experimental`
   1. Remove `[workspace]` section
   1. Change `docs.rs` features to `features = ["docs-only", "napi-experimental", "event-queue-api", "proc-macros", "try-catch-api"]`
   1. Add `default-features = false` to `docs.rs` section
1. `cargo publish --no-verify --allow-dirty` to publish with unstaged files
1. Reset changes with `git checkout --hard`
