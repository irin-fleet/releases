# releases

Public CI runner for the private `irin-fleet/irin` repo.

This repo holds **only workflows**. No irin source code is stored here. The `irin-ci` workflow checks irin out at run time using a read-only deploy key (secret `IRIN_DEPLOY_KEY`), then runs lint, typecheck, unit/integration tests and browser tests. This runs on free public-repo Actions minutes.

Triggers:
- Push of a tag `irin-<sha>` (pushed automatically by irin's `trigger-releases-ci` workflow).
- Manual: Actions → irin-ci → Run workflow (optionally give an irin sha or branch).

Note: logs here are public. Never print env values or secrets in irin's test scripts.
