# Feature request: rewrite the tests, add agent docs

From a review of all repos, 2026-12-17. Delete this file in the commit that completes it.

## Why

The last real commit (2026-08-09) says "Tests need to be rewritten". `uv.lock` is git-ignored, and the repo is named DocPytestAgent while the local folder keeps the old name. Several other repos rely on its `autotest.toml`.

## Asks, in order

1. **Rewrite the tests** at the CLI seam with a fake model server, so they run offline.
2. **Add `CODEBASE.md` and `CLAUDE.md`**, and track `uv.lock`.
3. **Rename the local folder** to `DocPytestAgent`.

## Done when

The suite passes offline without a running model.
