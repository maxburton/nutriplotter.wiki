
**SideItem** extends **React.Component**

A side item which the user can have alongside their plate of food, (for example, a a slice of bread). Side items influence the overall nutrition and hence the overall score while not taking space on the plate up.


```javascript
state = {
    isDown: false,
    isPressed: false,
    type: this.props.type,
    refresh: 0,
}
```

|SideItem|
|:---|
|+sideItemPressed()|

sideItemPressed()
---
Handles the onTouch event for the side items. If a side item has been selected, add it to the array of side items we have selected with our meal and update the side items database to reflect that it has been selected. Finally, negate isPressed. 