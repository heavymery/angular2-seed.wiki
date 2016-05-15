- `master` : Used to sync with upstream repository. (use **rebase** to sync)
- `develop` : Only for feature development of `master`. (should be synced to `master` by `rebase master` before start new feature development)
- `...` : Other branches. (should be created from `master` or `develop`)

**CAUTION:** After created other branch, should use **merge** to get new changes from `master`(or `develop`).