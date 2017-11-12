With the help of [two.js](https://github.com/jonobr1/two.js/) and [tween.js](https://github.com/tweenjs/tween.js/), we draw animations on canvas whenever a sound occurs.  

***

### Setup  
Setup the array named **animation** to store animations/animations set with parameters, which would be used by **Two** and **Tween**.  

When **changeSequencerAnimations** is triggered, we reset **two** and pass the new **currentSequencerAnimationsIndex** to **setSequencerAnimations**.  

### Trigger  
#### Keyboard  
Map the played key to its matching animation index by **animationKey2IndexMapping**, then pass it to trigger the animation.  

#### Sequencer  
Pass the indexes of clicked elements in the played column to **triggerSequencerAnimation**.  

### Draw  


***

### Naruto (Hidden Feature)  


***

### Resize  