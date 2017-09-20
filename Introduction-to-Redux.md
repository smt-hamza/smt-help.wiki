## Why Redux

- de facto standard in the React community
- creator has joined fb group
- fb uses itself

## Framework specific reasons

- **one store**: all state is stored in one object
- **reduced boilerplate**
- **isomorphic/universal**
- **immutable store**
- **hot reloading**: reload a module without losing state
- **time-travel debugging**: step forward and backward through state changes in your code
- **small api**: only 2k gzipped

## Do I Need Redux

Redux is useful when:
- complex data flows
- inter-component communication
- non-hierarchical data
- many actions
- same data used in multiple places

### Redux Store

What makes redux special is it's store. The store allows us to connect components which are other not connected to dispatch actions or subscribe to them. This way our app state and data stay synced throughout the application.

**Action disptached by component**
![Action disptached by component](note_images/image1473356864425.png)

**Data / State change trickles down to the relevant components**
![Data / State change trickles down to the relevant components](note_images/image1473356902824.png)


## Three Core Redux Principles

- one immutable store (state cant be changed)
- actions trigger changes
- reducers update state 


**Three Principles of Redux**
![Three Principles of Redux](note_images/image1473358001092.png)

## Redux Flow

1. An action describes user intent

> object with a type key and data key (can be whatever you want)

```javascript
{ type: RATE_COURSE, rating: 5 }
```

2. Store gets notified of action
3. Store sends action to reducers
4. Reducers accept state and return new state

> Reducer

```javascript
function appReducer(state = defaultState, action) {
  switch(action.type) {
    case RATE_COURSE:
      // return new state
    default:
      return state;
  }
}
```

5. Store gets new state
6. React updates UI components


**Data-flow through react-redux app**
![Data-flow through react-redux app](note_images/image1473358653456.png)
