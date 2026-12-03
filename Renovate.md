<!-- owner: Automata | zone: technical | purpose: Summary of the org-wide Renovate preset -->
# Renovate

The org-wide Renovate preset lives in
[`.github/renovate.json`](https://github.com/shikanime-labs/.github/blob/main/.github/renovate.json)
in this repo. The canonical documentation is
[`docs/renovate.md`](https://github.com/shikanime-labs/.github/blob/main/docs/renovate.md)
— this page is a summary, not a duplicate.

## Summary

- Extends `config:best-practices` and `security:openssf-scorecard`.
- Enables the `nix` manager so `flake.nix` inputs and `flake.lock` get
  updates.
- Sibling repos carry inline copies of the same shape, so a preset change
  propagates as an org-wide batch of identical PRs.
- No `postUpgradeTasks`: the Mend-hosted app's allowlist never ran `nix fmt`,
  so the block was removed from all 19 carrying repos in
  [#40](https://github.com/shikanime-labs/.github/pull/40). Formatting is
  gated by CI instead.

See the canonical doc for the full rationale and history.
