### Keyboard  
#### A-Z  
We use [keymaster](https://github.com/madrobby/keymaster) to listen on keyboard event. When key event occurs, we play the matching audio sample from Multiplayer by [Tone.js](https://github.com/Tonejs/Tone.js/).  

#### Space Bar
Start or stop the sequencer by the current boolean state **playing**.  

#### Up & Down  
Pass +10 or -10 to the **Transport.bpm** to change the sequencer playing speed.  

#### Right & Left  
Point to the next or previous element in the array **drumUrls**, which contains different sample sets, and **loadSamples()** to change sequencer's sample set.  

***

### Sequencer  
#### Basis Mode  
By 2D array, we set 16 columns with audio samples to loop through. Each column contains 8 samples, marked as 1 or 0 for play or not to play.  

When the sequencer starts, it plays from the first column's first element to the last. Then the second column. Once it plays through the last column, it starts from first column again.  

Samples from the same column sound like playing at the same time due to short processing time, while fixed notation spaning between columns makes the sample playing a beat.   

#### Pattern Mode  
We Post the 2D array of current sequencer schema and the inputed pattern name to database, and send the data to api. Then we get them and setState to render the pattern list.  

Whenever the list item is clicked, the schema of sequencer will be changed as the pattern in state.  

#### Chain Mode  
We could continually push the 2D array of sequencer schema into the array of state **drumNoteChain**. As the sequencer reaches an end of a schema, it plays the schema of the second array element, and so on. Once it plays through the last array element, it starts again from the first.  

#### Recorder  


