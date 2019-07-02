Used to handle the resetting of a reducer's state back to the given initial state. This function takes two arguments:

- `resetActiontype`: The action type to listen for to reset state back to the given initial state
- `initialState`: The state you want to reset the reducer's state to upon recieveing the given resetActionType

```js
const INITIAL_SHOPPING_CART_STATE = {
  cart: [],
  userId: '',
  isPremiumMember: false,
  isLoading: false,
  success: false,
  error: false,
};

const shoppingCartReducer = (state, action) => {
  switch (action.type) {
    case 'SET_USER_ID': {
      /* snip */
    }
    case 'SET_IS_PREMIUM_MEMBER': {
      /* snip */
    }
    default: {
      return state;
    }
  }
};

const enhancedShoppingCartReducer = withResetState(
  'RESET_SHOPPING_CART_STATE',
  INITIAL_SHOPPING_CART_STATE,
)(shoppingCartReducer);
```