### index.js:
if react-hot-loader exists, we use it and enter App.js.

### App.js:
wrap our Drummachine component in MuiThemeProvider which is from Material-ui.

### Drummachine.js:
#### at global
* fadeoutID: to hide the loading spinner after components mounted.
* logoID: to hide the loading BEACT Logo after components mounted.
* keys: to make a array consists of A-Z that detectKeyboard can use.

#### componentDidMount
* detectKeyboard(): using [keymaster.js](https://github.com/madrobby/keymaster), 

