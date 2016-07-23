This page details a typical developer environment setup. Although VS Code is used as the reference IDE, these notes and instructions should carry over with little modification to most typical node js developer environments setups.

_As a general rule, no reliance (dependency) is been made with an specific IDE feature or extension._

## Linting

This project uses the [js-beautify](https://github.com/beautify-web/js-beautify) ([NPM](https://www.npmjs.com/package/js-beautify) for source formatting. 

### IDE Support

* VS Code - [ESLint Ext](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)

### CLI

To use eslint from the command line, a global install of eslint is required

`npm install -g eslint`

The command to eslint a source code file is

`eslint yourfile.js`

## Hinting

## Formatting

This project uses the [node-style-guide](https://github.com/felixge/node-style-guide) ([NPM](https://www.npmjs.com/package/node-style-guide) for source styling. 

### IDE Support

* VS Code - [beautify ](https://marketplace.visualstudio.com/items?itemName=HookyQR.beautify)
 * This extension does not contain a key-binding by default. How to edit/add one can be found [here](https://code.visualstudio.com/docs/customization/keybindings).
 * To use: in the file you want to beautify, press the F1 key and type beautify.

### NPM script

To beautify the whole solution, the `beautify-solution` NPM script is available.

`npm run beautify-solution`

### CLI

The command to beautify a source code file is

`js-beautify -f {path to file} ----config {path to .jsbeautifyrc}`

## IntelliSense (Auto-complete)

For IDEs or text editors that support IntelliSense (Auto-complete), the following NPM command is recommend to be run in order to supply the correct javascript type definitions.

`npm install -g typings`
`typings install dt~node --global`
`typings install dt~express dt~serve-static dt~express-serve-static-core --global`

Read more about typings and VS Code [here](typings install dt~node --global
typings install dt~express dt~serve-static dt~express-serve-static-core --global)

## Links

### Node

* [Node API](https://nodejs.org/api/)

### VS Code IDE

* [IDE Extensions](https://marketplace.visualstudio.com/)
* [Working with node](https://code.visualstudio.com/docs/runtimes/nodejs)

### NPM

* [NPM](https://www.npmjs.com/)
* [NPM CLI] (https://docs.npmjs.com/cli/access)