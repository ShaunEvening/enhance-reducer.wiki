Used to handles the loading flags of async code for the given reducer. explicitly sets the `isLoading`, `success`, `error` flags to true or false based on the fired action. This function takes one argument, a map of action types to listen for to update the reducers loadable state:

- `isLoadingAction`: Sets the loadable state to `{ isLoading: true, success: false, error: false }`
- `successAction`: Sets the loadable state to `{ isLoading: false, success: true, error: false }`
- `errorAction`: Sets the loadable state to `{ isLoading: false, success: false, error: true }`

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

const enhancedShoppingCartReducer = withLoadable({
  isLoadingAction: 'PURCHASE_CART',
  successAction: 'PURCHASE_CART_SUCCESS',
  errorAction: 'PURCHASE_CART_ERROR',
})(shoppingCartreducer);
```