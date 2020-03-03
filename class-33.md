# Context
***
Context provides a means of passing state down the component tree through a Provider/Consumer relationship.

At as high a level as makes sense, a “provider” can make it’s state available, along with means of altering it (methods).

At the lower levels any component can “opt-in” and become a “consumer” and receive ```this.state``` from context.

## In a class style component, you can attach to context in 2 ways:

- Wrap your component with, and use a function to “get” the context object itself, which is ```this.state``` from the provider component.
- Statically declare a connection to the context provider and then use ```this.context``` to connect to state from the context provider

In a functional component, you can use the ```useContext()``` hook to tap right in.

Returns and provides access to whatever your context provider exports