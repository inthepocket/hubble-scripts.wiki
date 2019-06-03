1. Use `npm version <major|minor|patch>` to update the package.json and its lockfile, or update it manually in both files
2. Remove the tag that npm generates. Github will automatically publish the correct tag. (e.g `git tag -d v3.4.0`)
3. [Build a new binary](https://github.com/inthepocket/hubble-scripts/wiki/Building-a-universal-binary)
4. Commit all these changes and be sure to point them to the `master` branch.
5. A new release will be drafted in the [Github releases](https://github.com/inthepocket/hubble-scripts/releases) tab through [Release Drafter](https://github.com/toolmantim/release-drafter). Edit this release as required.
6. Before publishing this release, attach the binary you built in step 2 to this release and hit publish.