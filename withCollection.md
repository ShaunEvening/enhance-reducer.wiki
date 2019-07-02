Used to handle the setting, adding to, deleting, and editing of a collection of objects in a reducer. This function accepts three arguments:

- `stateKey`: The key in the reducer state where the collection is stored
- `itemIdKey`: The key of the unique id of the items stored in the collection
- `collectionActionTypes`: A map of action types to listen for to handle collection changes
  - `setCollection`: sets a collection of given items from the action payload to the state's collection
  - `addToCollection`: Adds a given item from the action payload to the state's collection
  - `removeFromCollection`: Removes an item of the given id from the action payload from the state's collection
  - `editItemInCollection`: Replaces the an item in the state's collection with the item of matching id from the action payload
  - `clearCollection`: Sets the state's collection to an empty array

```js
const INITIAL_SHOPPING_CART_STATE = {
  cart: [],
  userId: '',
  isPremiumMember: false,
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

const enhancedShoppingCartReducer = withCollection('cart', 'productId', {
  setCollection: 'SET_SHOPPING_CART',
  addToCollection: 'ADD_ITEM_TO_CART',
  removeFromCollection: 'REMOVE_FROM_CART',
  editItemInCollection: 'EDIT_ITEM_IN_CART',
  clearCollection: 'EMPTY_CART',
})(shoppingCartReducer);
```