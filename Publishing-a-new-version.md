1. Use `npm version <major|minor|patch> --no-git-tag-version` to update the package.json and its lockfile, or update it manually in both files
2. [Build a new binary](https://github.com/inthepocket/hubble-scripts/wiki/Building-a-universal-binary)
3. Commit all these changes and be sure to point them to the `master` branch.
4. A new release will be drafted in the [Github releases](https://github.com/inthepocket/hubble-scripts/releases) tab through [Release Drafter](https://github.com/toolmantim/release-drafter). Edit this release as required.
5. Before publishing this release, attach the binary you built in step 2 to this release and hit publish.