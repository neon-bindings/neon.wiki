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
