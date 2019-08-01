### Overview
HomeScreen extends React.Component and is first page the user sees when the app is opened.

The following methods are unique to HomeScreen: other methods present are overridden from the extended React.Component class and as such should be referred to [here](https://reactjs.org/docs/react-component.html).

|HomeScreen|
|:---------|
|+load()   |
|+updateStateHome(rand)|
|async +updateScore (score)|
|+toggleTheme()|
|+_toggleModal()|
|+_resultsClick()|
|+calculateScore()|
|+calculatePercentage(nutrient, amount)|
|+submitPlate()|
|+tweakPlate()|
|+resetGlobalTotals()|
|+calculateTotals(foodDocs, i, multiplier)|
|+render()|
|-getSummary()|

### Methods
load
---
Calls updateStateHome(rand) with Math.random() as an argument.

updateStateHome
---
Changes state.refresh to the given random number

updateScore
---
Makes an asynchonous call to the remote Firebase database and waits for a promise (to return values from the database) to be completed. The scores for the signed in user (if there is one) are written into a global object.

toggleTheme
---
Inverts the background colour theme for the app from dark to light. (Deprecated)

_toggleModal
---
Makes the plate nutrition summary modal appear on screen.

resultsClick
---
If there is food on the plate, we open up the nutrition summary modal, otherwise we show an alert of "Your plate is empty!"

calculateScore
---
Calculates the nutrition score based on the nutrition factors of each food present on the plate, how close they are to their ideal RDA and how many re-attempts (tweaks) were made.

calculatePercentage(nutrient, amount)
---
Calculates how much of a given amount of food satisfies the RDA of a given nutrient

submitPlate
---
Calculates the score, updates the user score accordingly and takes the user to the ScoreScreen

tweakPlate
---
Removes the nutritional information modal and increments the (global) number of tweaks made so that the user can be penalised a given number of points for each mistake.

resetGlobalTotals
---
Resets the score totals for each nutritional attribute.

calculateTotals
---
Calculates the total amount of each nutrient present based on what food is present on the plate and how much of each food (in grams) is present.

getSummary
---
Presents the total nutrition of the plate, score by score.