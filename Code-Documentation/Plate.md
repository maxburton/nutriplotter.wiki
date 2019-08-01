**Plate** extends **React.Component**

```javascript
state = {
    foods: [],
    pieSeries: [],
    pieColours: [],
    empty: true,
    isLoaded: false,
    refresh: 0,
    isModalVisible: false
  }
```

|Plate|
|:---|
|+drawPie|
|+platePressed|
|+closeModal|
|+renderFoodFromState|
|+renderPieSeries|
|+clearFoodState|
|+getFoodNames|
|+deleteItem(searchString)|

drawPie()
---
Calculate the percentages (of the total plate mass) of each group of food present on the plate and returns an object giving such percentages, alongside a distinct colour for each of them

platePressed()
---
Allows the plate edit modal to appear so the user can adjust what is on their plate and how much of each is on

closeModal()
---
Hides the modal so that the user can select another food/submit the plate.

renderFoodFromState()
---
For each food in the plate's state, add its component render JSX to an array, return the array for rendering by the plate.
  
renderPieSeries()
---
Give the % of the pie chart as a given nutrition score, which dynamically updates to reflect what's on the plate.

clearFoodState()
---
Empties the foods and sets the empty state to true.

getFoodNames()
---
Get the names of all food items on the plate

deleteItem(searchString)
Remove a food from the plate database.
  