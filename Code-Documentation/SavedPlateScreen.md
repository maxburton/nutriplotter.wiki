### Overview
SavedPlateScreen extends React.Component and is a page to display all local saved plates accessed through the tab navigation bar at the bottom of the app. Most of the work is handled by a FlatListComponent which the docs for are at the bottom of the page.

The following methods are unique to SavedPlateScreen: other methods present are overridden from the extended React.Component class and as such should be referred to [here](https://reactjs.org/docs/react-component.html).

|SavedPlateScreen|
|:---------|
|+componentDidMount()|
|+load()|
|+render()|

### Methods
componentDidMount()
---
When the screen loads in, this function runs and calls load()

load
---
refreshes the page contents

render
---
render page output

|FlatListComponent|
|:---------|
|+loadPlate()|

loadPlate
---
When a saved plate is clicked, it will load this save into the main plate screen
