> This project uses [jest](https://jestjs.io/) to run tests. You can trigger the tests with `npm test`.

## Mocks & sample output

All tests will be validated against the sample output in [`__mocks__`][mocks]. You can regenerate these using `npm run generate:mocks` which will consume `__mocks__/sample_sketchfile.sketch` and output a new config & sketch2json dump.

An output using Document Colors, Gradients will be generated, as well as output using artboards formatting only.

[mocks]: https://github.com/inthepocket/hubble-scripts/tree/master/__mocks__
