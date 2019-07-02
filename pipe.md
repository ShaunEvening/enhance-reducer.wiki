Takes multiple higher-order reducers and returns a new higher-order reducer piping the given base reducer through all of the given higher-order reducers from left to right

```js
const enhancedReducer = pipe(
  hor1,
  hor2
  hor3,
  hor4
)(baseReducer);
```
