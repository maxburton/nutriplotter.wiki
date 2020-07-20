# Setup

## Local Testing/Publishing
* Install node modules:
`npm install`
* Start metro runner:
`expo start`
* Publish app to Expo website:
`expo publish`

## Troubleshooting
* If npm gives you trouble, try deleting node_modules and running npm install again

* If you get the error message when running expo start:
```
error Invalid regular expression: /(.*\\__fixtures__\\.*|node_modules[\\\]react[\\\]dist[\\\].*|website\\node_modules\\.*|heapCapture\\bundle\.js|.*\\__tests__\\.*)$/: Unterminated character class.
```
**try the following:**
> Got this issue today on windows, but don't need to downgrade node, just as discussed on stackoverflow just need to change some hashes on your project:

Navigate to `\node_modules\metro-config\src\defaults\blacklist.js` and find:
```
var sharedBlacklist = [
  /node_modules[/\\]react[/\\]dist[/\\].*/,
  /website\/node_modules\/.*/,
  /heapCapture\/bundle\.js/,
  /.*\/__tests__\/.*/
];
```
change to:
```
var sharedBlacklist = [
  /node_modules[\/\\]react[\/\\]dist[\/\\].*/,
  /website\/node_modules\/.*/,
  /heapCapture\/bundle\.js/,
  /.*\/__tests__\/.*/
];
```

* If you get the error message when running expo start:
```
Invariant Violation: ART has been removed from React Native
```
This is due to react-native-pie being outdated and no longer supported.

**try the following:**

Navigate to Pie.js and change the import statements to:
```
import React from 'react'
import PropTypes from 'prop-types'
import { Platform } from 'react-native'
import { Surface, Shape, Path, Group } from '@react-native-community/art'
```

* If you get the error message when running expo start:
```
 Error with task: undefined is not an object (evaluating '_this.view._component.measureInWindow')
```
This is due to react-navigation causing breaking changes, so a quick fix:

**try the following:**

Navigate to node_modules/react-native-safe-area-view/index.js and change the following:
```
this.view._component.measureInWindow((winX, winY, winWidth, winHeight) => {
```
to
```
this.view.getNode().measureInWindow((winX, winY, winWidth, winHeight) => {
```
