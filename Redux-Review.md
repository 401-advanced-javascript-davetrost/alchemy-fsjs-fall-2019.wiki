# Redux Review

## Reading Sources
- [Using Object Spread Operator](https://redux.js.org/recipes/using-object-spread-operator)
- [Data Flow](https://redux.js.org/basics/data-flow)
- [Combined Reducers](https://redux.js.org/api/combinereducers)

## Using Object Spread Operator
It's become very natural to see the following pattern in JavaScript: 
```
return {
   ...originalObject,
   keyToOverwrite: newValue,
   keyToAdd: value
};
```
It's useful when dealing with objects as a way to overwrite or add information to specific keys without impacting (or having to reassign) any other keys in the object. For Redux, this pattern is often used when setting one of the items in the state object while keeping the rest of the state intact.

Also, remember that with this pattern, the keys to be overwritten/updated must come *after* the spread operator ('...') because object literal notation in JS is read in top-to-bottom order and the last-in value wins.

## Data Flow
This article is about the way a website can capture interactions and translate those into state changes using Redux. For me, the simplest way to demonstrate this data flow is with a diagram. My favorite is here (https://levelup.gitconnected.com/redux-logic-flow-crazy-simple-summary-35416eadabd8)
![Redux data flow](https://miro.medium.com/max/3165/1*zOCTZhMGZhE84_OSU7k9ig.jpeg)

## Combined Reducers
There is a convention in website construction with Redux to separate different 'slices' of business logic into different branches of the state. Redux provides `combineReducers` as a utility function that allows for the separation of Redux reducers into different files (small slices approach) and also handles combining them into a single level of state (Redux's *thing*). The docs note that it is entirely possible to write reducer logic without using combineReducer, but the pattern is pervasive, probably because of the good mental model it introduces. 

> One frequently asked question is whether Redux "calls all reducers" when dispatching an action. Since there really is only one root reducer function, the default answer is "no, it does not". However, combineReducers has specific behavior that does work that way. In order to assemble the new state tree, combineReducers will call each slice reducer with its current slice of state and the current action, giving the slice reducer a chance to respond and update its slice of state if needed. So, in that sense, using combineReducers does "call all reducers", or at least all of the slice reducers it is wrapping.

> You can use it at all levels of your reducer structure, not just to create the root reducer. It's very common to have multiple combined reducers in various places, which are composed together to create the root reducer.

Some rules surround the combineReducers() function. So, any reducer passed into it must satisfy these rules:
- For any action that is not recognized, it must return the state given to it as the first argument.
- It must never return undefined. 
- If the state given to it is undefined, it must return the initial state for the specific reducer.
