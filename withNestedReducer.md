Used to add a nested reducer to handle a chunk of your base reducers state. This function takes two arguments:

- `nestedReducer`: The reducer you would like to have handle a chunk of the base reducers state
- `stateKey`: The key of the base reducer's state that you would like the given nested reducer to handle

```js
const INITIAL_NESTED_REDUCER_STATE = {
  someStuff: '',
  anotherThing: 0,
};

const nestedReducer = (state, action) => {
  switch (action.type) {
    case 'SOME_STUFF': {
      /* snip */
    }
    case 'SOME_OTHER_THING': {
      /* snip */
    }
    default: {
      return state;
    }
  }
};

const INITIAL_PARENT_REDUCER_STATE = {
  nested: { ...INITIAL_NESTED_REDUCER_STATE },
  a: 0,
  b: '',
};

const parentReducer = (state, action) => {
  switch (action.type) {
    case 'UPDATE_A': {
      /* snip */
    }
    case 'UPDATE_B': {
      /* snip */
    }
    default: {
      return state;
    }
  }
};

const combinedReducers = withNestedReducer(nestedReducer, 'nested')(parentReducer);
```