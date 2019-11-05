## Workflow for features and minor fixes

- Create a feature/fix branch off of `dev`.  Fixes should branched from `dev` onto a  branch with a `fix/` prefix.
- Once done, open a PR against `dev` for review by the Scaife Viewer team.
- If there are special instructions for deploying the feature (e.g., re-index content, add an environment variable, etc), add a `### Deployment Steps` heading to the PR body:
```
### Deployment Steps
- [ ] Set `FOO=bar` env var
```
- The Scaife Viewer team will then merge the PR into `dev`, which will auto-deploy the code to a dev server at https://scaife-dev.perseus.org

## Workflow for merging dev into master via a release PR
- The Scaife Viewer team will regularly merge `dev` to `master` via a release PR
  - The PR should be created by a Scaife Viewer team member designated as the release manager (currently/ [@jacobwegner](https://github.com/jacobwegner))
  - The PR body should reference changes since the last release PR (features and fixes)
  - As part of the PR, the release manager will update the _Recent Changes_ section on the homepage with changes since the last dev --> master release
  - After the release PR has been merged, a GitHub release and tag against `master` will be created in the `YYYY-MM-DD-###` format
  - Notify @jtauber to send an email to [scaife-viewer.org](https://scaife.perseus.org) subscribers
  - The GH release will have the features/fixes from the PR body
- Once the merge is complete, `master` is auto-deployed to the production server at https://scaife.perseus.org/

## Workflow for hotfixes

Hot fixes should branched from `master` onto a  branch with a `hotfix/` prefix
- After the hotfix PR has been merged to master,  a GitHub relase and tag against master will be created in the `YYYY-MM-DD-###` format
- The GH release will have the fixe(s) from the PR body