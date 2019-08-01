**FlatListItem** extends **React.Component**
Represents an entry in a flat list of food items.


db
---
Database reference to the foods table in the Firebase database

platedb
---
Database reference to the plate table in the Firebase database

favdb
---
Database reference to the favourites table in the Firebase database

```javascript
state = {
    isSelected: false,
}
```

|FlatListItem|
|:---|
|+alertItemName(item)|

alertItemName(item)
---
Handles adding and removing a food *item* from the food list, and plate and favourite foods databases. If not previously selected, set isSelected to true and colour yellow, otherwise use the default list item styling and rerender the item.

---

**List** extends **React.Component**

```javascript
state = {
    name: '',
    test: '',
    names: [],
    refresh: 0,
}
```

|List|
|:---|
|+onChangeText(name)|
|+determineGroup(input)|
|+showFavourites|
|+search(searchString)|


onChangeText(name)
---
Callback for when text is edited in the search foods searchbar. if the length of the given *name* is greater than two, search through the foods database to find anything that remotely matches it by name using *search*. Otherwise, just show the list of favourite foods.


determineGroup(input)
---
Maps a classification group for food (present in the database as group, in the form of up to 3 characters) to a given food group from:
grains, sandwich, rice, pasta, pizza, bread, cereals, biscuits, cakes, pastries, pudding, savouries, milk, cream, cheese, icecream, egg, potato, beans, veg, vegdish, fruit, juice, nuts, herbs, fish, bacon, beef, chicken, game, burger, oil, drinks, booze, sweets, chocolate, snacks, soup, sauce, and misc.

showFavourites()
---
Shows all of the recorded favourite food items in a list.

search(searchString)
---
Searches through the foods database and displays food items that have a name containing the searchString as a FoodList. This then allows the search food to be selected and added to the plate.
