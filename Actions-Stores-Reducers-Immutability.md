## Actions

Events happening in the app are called 'actions'.
They are just plain object describing events. They *must* have *type* key. The second property can hold data and is optional and can be of any type.

> Example Action Creator

```javascript
const rateCourse = (rating) => ({ type: RATE_COURSE, rating: rating });
```

## Store

In Redux you create the store by calling 'createStore' in your app entrypoint.
You pass in the reducer in your 'createStore' fuctionn.

```javascript
let store = createStore(reducer);
```

The store only handles data. Reducers handle state changes.

> **Redux Store API**

```javascript
store.dispatch(action)
store.subscribe(action)
store.getState()
replaceReducer(nextReducer) // -> for hot reloading

// NO API FOR CHANGING STORE, only way to dispatch action is by dispatchin an action
```

## Immutability

Immutability in a fundamental concept in Redux.
**To change state return a new object.**

| Already immutable | Mutable |
|:---|----|
| Number | Objects |
| String | Arrays |
| Boolean | Functions |
| Undefined |  |
| Null |  |

> Immutability Example

```javascript
// current state
state = {
  name: 'Mark',
  role: 'Author'
}

// traditional app - mutating state
state.role = 'admin';
return state;

// immutable way - returning new object
return state = {
  name: 'Mark',
  role: 'admin'
}
```

> Creating copies of existing objects

```javascript
// Signature
Object.assign(target, ...sources);

// Example
Object.assign({}, state, { role: 'admin' });
```

**Object Assign**
- creates new empty objects
- first parameter is the target (new empty object)
- pass in our state as the second parameter
- pass in what needs to be updated in the following parameters
- **needs to be polyfilled, cant be transpiled to ES5**

### Why Immutability

- **clarity**: when state is changed, we know exactly when and where it happened -> the reducer. In traditional apps state can be manipulated from many places which makes debugging harder
- **performance**: without Immutability redux would have to check the whole state in order for it to know if something was updated, with immutability redux only has to check the memory reference of the old state vs new state. If they are the same, then no changes have to be made. Are they different? That means the state has changed, and the app needs to be updated.
- **amazing debugging**: 
  - time-travel debugging
  - undo / redo
  - turn off individual actions
  - play interaction back

### Handling Immutability

**ES6**
- Object.assign
- Spread operator

### How do i enforce immutability

- Trust
- redux-immutable-state-invariant -> on dev side

## Reducers

Simple functions that accepts state and action and return new state.

> Reducer Example

```javascript
const myReducer = (state, action) => // return new state based on action;
```

> **WRONGLY IMPLEMENTED** Counter Reducer

```javascript
// state is mutated
const myReducer = (state, action) => {
  switch (action.type) {
    case 'INCREMENT_COUNTER':
      state.counter++;
      return state;
    default:
      return state;
  }
}
```

> **CORRECTLY IMPLEMENTED** Counter Reducer

```javascript
const myReducer = (state, action) => {
  switch (action.type) {
    case 'INCREMENT_COUNTER':
      return (
        Object.assign({}, state, { counter: state.counter + 1 });
      );
    default:
      return state;
  }
}
```

### Reducers must be pure functions

- produce no sideeffects
- calling them with same set of arguments always return same value.

**Forbidden in reducers**:
- mutate arguments
- perform side effects (api call, routing transitions, ..)
- call non-pure functions (returned value should be dependant an passed in arguments, and no function like Date.now() or Math.random())

**All reducers are called when an action is dispatched**
![All reducers are called when an action is dispatched](note_images/image1473410417136.png)

**Reducer = "Slice" of state**
![Reducer = "Slice" of state](note_images/image1473410766823.png)

_Straight from redux FAQ_:
Write independent small reducer functions that are each responsible for update to a specific slice of state. We call this pattern "reducer composition". A given action could be handled by all, some, or none of them.