Hi and welcome to the Collie CLI Wiki!

This is where you can find important resources for your journey with Collie. Either as a user or as a contributor.

<!-- TODO ## Using Collie tutorial section + 'Before Using' section explaining some stuff. -->

## Contributing

### How to release new code

We are using GitHub Action as CI/CD solution for Collie. The definition of releasing pipeline can be found here: `.github/workflows/releases.yml`. The versions have this format `va.b.c`, e.g. `v0.1.0`. The first number (`a`) representing a breaking change, the second (`b`) indicates new features and the third (`c`) indicates patches. As of right now, the release pipeline increases only the feature indicator (`b`) by one on each release. It does this automatically. In case there is a breaking change, a manual intervention is required by the Collie team to ensure that the first number (`a`) is increased.

The release will be triggered on each push on `main`. This makes sure that `main` always contains the code of the latest release. Direct pushes to `main` are prevented. The full workflow from forth to back is as follows:

- For changes on code a new branch must be created from `develop`. E.g. you create a new great feature that is ready for review. You create a branch `feature/something-really-great`. After approval ✅,  you merge this branch into `develop`.
- You want to release this code as a new feature release (e.g. going from `v0.2.0` to `v0.3.0`)

- **Important: change the version number in `main.ts`. Branch from `develop`, open a PR and merge it back into `develop`. This process is sadly not automated at the moment.**
- You open a pull request that merges `develop` into `main`. You will need at least one approval by someone for this.
- After merging the PR into `main`, a new release is created shortly after. This is all automatic. The install script also always works with the latest version, so you're done. Nice! 🎉 