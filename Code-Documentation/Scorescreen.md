### Overview
ScoreScreen extends React.Component and is a help page accessed through submitting plate on the homeScreen

The following methods are unique to ScoreScreen: other methods present are overridden from the extended React.Component class and as such should be referred to [here](https://reactjs.org/docs/react-component.html).

|ScoreScreen|
|:---------|
|+displayDialoge()|
|+savePlate(plateName, plate, score)|
|+tweakPlate()|
|+newPlate()|
|+componentDidMount()|
|+render()|


### Methods
displayDialog
---
function for setting state of dialogVisible to true

savePlate
---
Saves the current plate into device memory for viewing on SavedPlateScreen

tweakPlate
---
sends user back to homeScreen with same plate but points deduction

newPlate
---
sends user back to homeScreen with blank plate

componentDidMount
---
on screen load in, state var of plate being saved is set to false

render
---
renders the screen output
