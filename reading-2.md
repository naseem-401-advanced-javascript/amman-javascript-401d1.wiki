# Functional Programming:
----
 programming with a distinction between pure code and impure code.  Pure code has no side effects. It’s referentially transparent,same results every time you run it.  Impure code contains (and often relies on) side effects, so running it twice is different from running it once.
Functional programming is about modeling your solution as pure functions.
rocedural is about modeling your solution as sequential steps. 
Object Oriented is about modeling your solution as communicating objects.
Pure functions return a value solely based on what was passed into it.
Higher order functions functions are treated as objects, therefore we can pass functions around as we would any other value, function that operates on other functions. They can take in a function as input, or return one as output.

## The main tenets of functional programming
•	Pure Functions
•	Higher Order Functions
•	Examples: map, filter, reduce
•	Immutable State

# Objects and Inheritance
JavaScript objects use prototype-based inheritance. when methods or properties are attached to object’s prototype they become available for use on that object and its descendants.

Syntactic Sugar:
•	function() becomes class {}
•	call() becomes extends

# Errors
Error messages are super important tools for debugging broken code. Javascript has many built in error messages, but you can also define your own errors in your programs.

## Type	Reason
Error	generic error
ReferenceError	an attempt was made to access a variable that is not defined
SyntaxError	the javascript is not valid
TypeError	a provided argument was no the allowable type
SystemError	a Node.js error that occurs when a system error has occurred

# Writing Good Error Messages
•	a timestamp so that a timeline of the error can be made
•	a message about the problem that occurred
•	a message about the cause of the problem
•	a consistent format (so that it can be parsed and searched)
•	a severity level (low, med high) or (0 - 10)

# Handling Thrown Errors:
Throwing an Error is a great way to force developers to use a function correctly. Un-handled errors will often crash Javascript and stop program execution.

## System Error Cheat Sheet
•	EACCESS - an attempt to access a file without the right permissions
•	EADDRINUSE - an attempt to start a server on a PORT that is already in use
•	ECONNREFUSED - a connection was deliberately refused by the target machine
•	ECONNRESET - a connection was forcibly closed by a peer
•	EEXIST - a file exists and the attempted action required that it didn’t
•	EISDIR - an action expected to act on a file but found a directory
•	EMFILE - too many files were open for your operating system to handle
•	ENOENT - an action expected a file, but did not find one
•	ENOTDIR - an action expected a directory, but found something else
•	ENOTEMPTY - an action expected an empty directory, but found one with data in it
•	EPERM - an attempt to do something that you currently don’t have permissions to do
•	EPIPE - an attempt to write data to a connection that had been closed
 
