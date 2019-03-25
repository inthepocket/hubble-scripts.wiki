You will need to copy the following binaries/scripts in your project and call them to use hubble-scripts directly in your project:

- [hubble-cli]: for [extracting design tokens](https://github.com/inthepocket/hubble-scripts/wiki/Exporting-design-tokens)
- [sketchtool.sh]: for [extracting assets](https://github.com/inthepocket/hubble-scripts/wiki/Exporting-assets)

Since these are language independent they can easily be used in any type of project! Below is a practical example of integrating it in a node project using npm run-tasks.

```diff
{
  "scripts": {
+   "hubble:data": "./scripts/hubble-cli ...",
+   "hubble:assets": "./scripts/sketchtool.sh ...",
+   "hubble": "npm run hubble:data && npm run hubble:assets"
  }
}
```

[hubble-cli]: https://github.com/inthepocket/hubble-scripts/releases/latest
[sketchtool.sh]: https://github.com/inthepocket/hubble-scripts/blob/master/sketchtool.sh
