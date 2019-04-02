> __Before trying to export assets, make sure you have [read the instructions to format your document to support asset extraction](https://github.com/inthepocket/hubble-sketch-plugin/wiki/Extracting-Assets)__

## About the sketchtool binary

Assets can be exported using [sketchtool]. This binary by Sketch, provides functionality to interface with a Sketch file. Unfortunately, we can not bundle this binary or make it a hard dependency, since it would break systems that don't have Sketch installed, and thus are not macOS.

## Using hubble-scripts for asset extraction

The hubble-scripts repo provides an [easy wrapper around sketchtool][shell wrapper] to export assets in the same way as you would with hubble-cli. You can choose to use sketchtool directly or use the wrapper to export your assets.

We have decided to default to exporting SVG (for web) and PNG (@1x,@2x,@3x) for mobile. You could add additional formats in the [shell wrapper].

```shell
$ ./sketchtool.sh "/Users/hubble/Desktop/MyDesign.sketch"
$ ls -l ./assets/images
-rw-r--r--  1 hubble  staff    953 Mar 25 14:43 icon-check.png
-rw-r--r--  1 hubble  staff    991 Mar 25 14:43 icon-check@2x.png
-rw-r--r--  1 hubble  staff   1012 Mar 25 14:43 icon-check@3x.png
drwxr-xr-x  3 hubble  staff     96 Mar 25 13:54 illustrations
...
```

## Style Dictionary

The final result of hubble-scripts is a design token file. Our default token format contains all the information gathered from the sketch file. We provide an additional option to export to a [style dictionary][style dictionary] compatible format, to make use of the transforms of that project to pipe your tokens to a desired platform/language.

### Style Dictionary compatibility chart

We are currently generating the following valid Style Dictionary Tokens in the output file:

| Token              | Type  | Status | Notes                                             |
|--------------------|-------|--------|---------------------------------------------------|
| font family name   | asset | ✅     | Font file not exported                            |
| font size          | size  | ✅     |                                                   |
| font color         | color | ✅     | Does not reuse existing colors previously defined |
| font weight        |       | ⛔️     |                                                   |
| color              | color | ✅     | Additionally includes the color name as a comment |
| gradient colors    | color | ⛔️     |                                                   |
| gradient direction |       | ⛔️     |                                                   |
| gradient position  |       | ⛔️     |                                                   |
| shadow color       | color | ✅     |                                                   |
| shadow position    |       | ⛔️     |                                                   |
| shadow spread      |       | ⛔️     |                                                   |
| shadow blur        |       | ⛔️     |                                                   |
| border color       | color | ✅     |                                                   |
| border width       | size  | ✅     |                                                   |
| border radius      |       | ⛔️     |                                                   |

[sketchtool]: https://developer.sketchapp.com/guides/sketchtool/
[shell wrapper]: https://github.com/inthepocket/hubble-scripts/blob/master/sketchtool.sh
[style dictionary]: https://amzn.github.io/style-dictionary
