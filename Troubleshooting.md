> If you encounter an issue which is not listed here, take a look at [the issues](https://github.com/inthepocket/hubble-scripts/issues) or [create a new one](https://github.com/inthepocket/hubble-scripts/issues/new).

## ./hubble-cli: Permission denied

hubble-cli is not executable. We try to release the binary with the permission set to executable but it might happen from time to time that this is not the case. If you encounter this error, use the following command to mark it as executable:

```shell
$ chmod +x ./hubble-cli
```
