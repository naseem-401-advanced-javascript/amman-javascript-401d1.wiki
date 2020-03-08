# Combined Reducers
***
## Combined reducers:
 is pulling in more than one reducer from source and creating a keyed object from them.

## What’s the point?
- Obey the Single Responsibility Principle
  - Each reducer really should have only 1 part of state to manage

## What about the actions?
- Each reducer technically has it’s own actions and creators.
- However, they can cross over and both be dispatched.
