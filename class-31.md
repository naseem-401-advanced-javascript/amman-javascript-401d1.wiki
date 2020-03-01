# Hooks API.
***
## Hooks:
Hooks are JavaScript functions, but they impose additional rules:

- Hooks must be named with a use prefix (i.e. useFishingPole)
- Only call Hooks at the top level. Don’t call Hooks inside loops, conditions, or nested functions.
- Only call Hooks from React function components. Don’t call Hooks from regular JavaScript functions.

## Built In Hooks:
```useState()```
Returns a stateVariable and setterFunction for you to use to manage state in a functional component

