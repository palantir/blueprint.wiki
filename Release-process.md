## Prepare the release commit

1. Ensure all relevant PRs have merged to `master`.
1. Create release branch based off latest `master`. Use [SemVer](http://semver.org/) to come up with the next version number: `[major].[minor].[patch]` (all three numbers are required).

   ```
   git checkout master
   git pull
   git checkout -b release/[version number]
   ```

1. Compile the monorepo with `yarn compile-libs`.
1. Run the `prepRelease` script to interactively bump package versions and build the documentation site. Only bump packages that have changed!

   ```
   ./scripts/prep-release
   ```

1. __Manually audit the dependencies between packages.__ This is an important step as not all packages need to depend on the latest version of the core package. 
    - ⚠️  Lerna updates package dependency versions, so you'll need to revert those changes (unless `datetime` does actually require the latest version of `core`, for instance).
1. Update the root `package.json` version accordingly (Lerna doesn't handle that one).
1. Review and commit the changes.

    ```
    git commit -a -m "Prepare release v[version number]"
    ```

## Review the release PR

1. Create a PR on GitHub. Write the release notes in the description.
1. This PR _must_ change the contents of the `docs/` folder, or it will fail. This folder should contain the latest documentation site which will be available at http://blueprintjs.com/docs.
1. Perform regression pass on the release artifacts.
1. Merge the release PR!
1. At this point, the site has been updated since it uses the contents of the `docs/` folder.

## Writing release notes

See other releases for example format. We typically describe changes using the following groups:

1. 🔥 __BREAKING__
1. __NEW__
1. __Fixed__
1. __Changed__
1. __Deprecated__

A 🌟 is used to indicate release highlights: features or fixes of particular note.

A useful way to determine exactly what happened in a release is to [diff the commits with the previous version](https://github.com/palantir/blueprint/compare/release-1.10.0...release-1.11.0) or use the relevant [milestone](https://github.com/palantir/blueprint/milestones).

## Publish to NPM

1. Draft a new release on GitHub. Use the release notes from the PR description.
1. The release tag must be in the format `release-[version number]`, such as `release-1.0.0`.
1. Release target should be the `master` branch.
1. Release title should be `v[version number]`, such as `v1.0.0`.
1. Publish the release! CircleCI will automatically publish the appropriate packages to NPM.