# Component Composition
***
## Routing
Using ```react-router```, you can easily toggle the visibility of components (or even pages) based on the URL/Route that the user engages with.
```import { Route } from 'react-router-dom';```
To use Browser Router properly, you eliminate your use of ```<a>``` tags and instead use it’s built-in ```<Link>``` component.
In practice, then, use the router component to look at either``` /``` or ```/stuff``` and based on that, displaying either the ```Home``` or the ```List``` component…

## Component Composition - Logical
In this setup, you are sending your child components the raw data and allowing them to render the output as they decide.

## Component Composition - Using Logic-less Children

This is typically used when your ```children``` are already in JSX form (pre-rendered) and you need to display them as a whole

