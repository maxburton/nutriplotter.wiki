# Changelog

## Pre-Release

### v0.0.3

* Fixed food list (off-by-one error), now displays correct foods
* Adjusted size of pie chart for aesthetic improvements
* "Back to plate" text in edit food component is now independant of scrollview (stays at top of modal)

### v0.0.2
* Updated to Expo SDK 38
* New pie chart library utilising SVGs (slices sorted alphabetically by group)
* Python scripts altered to allow for hand picked datasets of food
* Fixed so that if an old version of the app has foods that don't exist in the current version in their search history, it will simply be ignored and won't display
* Optimised images and removed unused assets
* Wiki updated with better setup docs

### v0.0.1
All work done since the Uni project ended. Includes a fully functioning app, with:
* 3000+ foods to choose and search from
* Pie chart displaying plate percentages and 20+ food icons for food groups
* Side items (basic, only one choice)
* Scoring system based on 1/3 of daily recommended nutrients of 13 nutritional categories
* Plate converted to % by using 1/5 of the 100g weights for a total plate weight of 500g
* Plates can be saved and reloaded
* Facebook integration
* Help Screen
* Foods can be finely tuned or altered using a slider