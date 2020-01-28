# Express: Router Parameters
---
Express lets you run middleware only when certain parameters are present and expected, eliminating that choice.

## Sub Documents in Mongoose

Mongoose is a schema driven ORM, which gives us the opportunity to provide structure to our Mongo documents. By default, Mongo (all NoSQL Databases, really) are not structured by default. Mongoose takes some of that pain away from us as developers and allows us to provide some level of rules and validation around our data models.

With the addition of “Sub Documents”, Mongoose gives you the ability to take that a step further and use a schema to describe a deeper part of a data model. This can be useful when a document contains potentially a list of other documents. 

## Sub-documents docs

Sub Documents are great for supportive data such as comments on a blog post, but they’re not “populated” unless you do this manually. This can be difficult to manage, and does represent a downside to NoSQL modeling. If you, using the example above, modify a “house” document, it does nothing to any “adult” records … in the setup above, houses (and children) are totally distinct collections that don’t relate to anything.

## Joining Data/Documents in Mongo

There are definitely other scenarios where you’ll want data to be joined in real time. Take for example, a sports team, where you have a list of teams and a list of players. Generally speaking, players only play on one team at a time. So when modeling a team with a list of players, it would be advantageous to somehow link those two collections together.

populate() is a method we can use in Mongoose to connect 2 collections
- Method 1: physically joining using a reference to another collection
- Method 2: Virtual Population:
  -  Create a virtual field in a document pointed to a field in another one.
  - In pre('find') you do a collection “on the fly” which can be more efficient than storing the relation.

- Pre and Post hooks (middleware)
  - Mongoose allows you to inject logic at various points in the lifecycle of a data record.
  - User can perform validation, normalization


