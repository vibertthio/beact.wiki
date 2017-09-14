***


> # **_BEACT BIAAAAATCH!!!_**


***


## Frontend Structure:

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
* detectKeyboard(): use [keymaster.js](https://github.com/madrobby/keymaster) to listen on keyboard event.  
[a-z]: the window displays both matching animation and audio sample.  
[space]: start the sequencer, which toggle state 'playing'.   
[up/down]: add/subtract sequencer's BPM by 10.    
[right/left]: load the next/previous audio sample set.    
[shift + right/left]: load the next/previous animation set.  
[1-8]: set sequencer's to preset schema.     

* use [axios](https://github.com/mzabriskie/axios) to get and set state of patternlist, recordlist, and keyboard matching samples in [MongoDB](https://github.com/mongodb/mongo).

* hide the loading Logo and display the matrix.

## Animation Structure:

## Audio Structure:
* sequencer

## Backend Structure:

### server.js:
use [webpack-dev-middleware](https://github.com/webpack/webpack-dev-middleware) with [webpack-hot-middleware](https://github.com/glenjamin/webpack-hot-middleware) to serve frontend files

### api
routes to
* notes: save the sequencer patterns played in a recording.  
* patterns: save the matrix patterns showed on window.  
* keys: save the keys played on keyboards in a recording.  


### Database:


