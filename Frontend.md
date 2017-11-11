## Frontend Structure:

### index.js:
[injectTapEventPlugin](https://github.com/zilverline/react-tap-event-plugin) & [react-hot-loader](https://github.com/gaearon/react-hot-loader)

### Drummachine.js:
#### componentDidMount
* detectKeyboard(): use [keymaster.js](https://github.com/madrobby/keymaster) to listen on keyboard event.  
[a-z]: the window displays both matching animation and audio sample.  
[space]: start/pause the sequencer, which toggle state 'playing'.   
[up/down]: add/subtract sequencer's BPM by 10.    
[right/left]: load the next/previous audio sample set.    
[shift + right/left]: load the next/previous animation set.  
[1-8]: set sequencer's to preset schema.     

* use [axios](https://github.com/mzabriskie/axios) to get and set state of patternlist, recordlist, and keyboard matching samples in [MongoDB](https://github.com/mongodb/mongo).

#### states:
* currentBeat: now-playing index in the row of sequencer.


#### functions:
* setCurrentBeat: set the current now-playing index in the row of sequencer.  

### Matrix.js:  
* Count mouse idle time (IdleDetection.js).  
* Hover effect on matrix elements.  
* Render matrix elements.  

***

## Animation Structure:

***

## Audio Structure:  
### Keyboard  
We use [keymaster](https://github.com/madrobby/keymaster) to listen on keyboard event. When key event occurs, we play the matching audio sample from Multiplayer by [Tone.js](https://github.com/Tonejs/Tone.js/).  

### Sequencer  
#### Basic  
#### Pattern  
#### Chain  
#### Recorder  