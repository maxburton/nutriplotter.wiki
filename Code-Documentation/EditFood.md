**FlatListItem** extends **React.Component**

```javascript
state = {
    grams: this.props.item.name[1],
    maximum: global.maximum,
    refresh: 0,
}
```

|FlatListItem|
|:---|
|+updatePlate(val)|
|+plusButtonPressed|
|+minusButtonPressed|
|+sliderChange(newVal)|
|+rerenderPie(rand)|
|+deleteItem(foodName)|
|+recalculateMaximum|


updatePlate(val)
---
For the current food item, update the plate so that the amount of it present is set to *val*. Additionally update the plate database to reflect this change.

plusButtonPressed()
---
Increment the amount of the current food item by 1g unless it's at the maximum value given in *state*.

minusButtonPressed()
---
Decrement the amount of the current food item by 1g unless it's at 0g.

sliderChange(newVal)
---
When amount of food present changes by *newVal* on the slider, decrease the global maximum amount left to account for this. Change the amount of the current food item by *newVal* and rerender the pie chart of plate food types to reflect how much out of the total allowed amount on the plate the current food item now takes up.

rerenderPie(newVal)
---
Update the pie chart to correspond with the new values present in its distribution.

deleteItem(foodName)
---
Remove the current food item from the plate, increase proportionately the remaining maximum amount left and rerender the pie chart.

recalculateMaximum()
---
Recalculate the remaining amount (in percentage) of space left untaken on the plate. 

---
**EditFoodScreen** extends **React.Component**


```javascript
 state = { 
    empty:'Your plate is empty! Add some by searching on the plate screen.',
    foods:[],
    refresh: 0,
}
```

|EditFoodScreen|
|:---|
|+recalculateMaximum|
|+onClearClick|
|+deletePlate|
|+refreshFlatList|
|+capitalizeFirstLetter(string)|


recalculateMaximum()
---
Recalculate the remaining amount (in percentage) of space left untaken on the plate.

onClearClick()
---
Asks the user through an alert if they want to remove all food items from their plate. If so, deletePlate is called.

deletePlate()
---
Removes all of the food items from the plate, resets the remaining percentage of remaining space to 100.

refreshFlatList()
---
Update the food items on plate list with any items that have been added or removed.

capitalizeFirstLetter(string)
---
Capitalises a string only to the first letter for display within the app (in the database, all name ids for food are lowercase/