## Workflow

1. Create a new feature branch off of `dev`

   > minor fixes can be done right on `dev`

   > urgent hot-fixes can be done directly on `master` (for now)

2. Once done, open a PR against `dev` for review by the [Eldarion](https://eldarion.com/) team

3. The [Eldarion](https://eldarion.com/) team will then merge the PR into `dev`, which will auto-deploy the code to a dev server at https://scaife-dev.perseus.org

4. The [Eldarion](https://eldarion.com/) team will regularly merge `dev` to `master` with full PR review (Recent Changes on [home page](https://scaife.perseus.org/) is updated at this time)

5. Once the merge is complete, `master` is auto-deployed to the production server at https://scaife.perseus.org/