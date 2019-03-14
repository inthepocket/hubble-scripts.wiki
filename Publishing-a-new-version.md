> Currently we only have a manual flow for publishing new versions

1. Edit the `package.json, package-lock.json` files and update the version according to semver spec.
2. [Build a new binary](https://github.com/inthepocket/hubble-scripts/wiki/Building-a-universal-binary)
3. Commit all these changes and be sure to point them to the `master` branch.
4. Go to the [Github releases tab](https://github.com/inthepocket/hubble-scripts/releases) and manually draft a new release. The release title should be `Version number: Most important version change`
5. Use the following template in the release notes:

```markdown
> Summary of this release

__New features:__
<!-- Use a unordered list with the commit hash after the feature -->

__Fixes:__

__Breaking changes:__

__Other changes:__
```

6. Attach the binary you built in step 2 to this release and hit publish