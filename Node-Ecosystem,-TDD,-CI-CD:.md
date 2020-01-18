# Node Ecosystem, TDD, CI/CD:
---
## Use Your Computer like A Developer:
1. Keep all of your projects in one place and always use version control. 
2. Use git best practices, even when you are working on personal projects!
3. Use the command line whenever possible.


## File Naming Rules:
•	- Use lowercase for all code file names.
•	- Use kabob-case (“-“ separated words) for all code filenames with multiple “words”.
•	- If you are forcing a file to be first or last in a listing or are calling out importance, it is standard to capitalize the entire filename.
•	- Github sets the standard of README.md for this reason.
## Node.js:
It is compromised of the V8 Javascript runtime and the NodeAPIs. V8 supports many features in the latest version of Javascript, called ES6 (or ES2015), which has added many new syntax features and optimizations.


## package.json:
The package.json file is used to describe and configure a Node.js package. The only two fields that are required by a package.json are name and version but we often use npm init or npm init -y to automate the creation of this file.

## Semantic Versioning:
Semantic versioning describes how to manage version changes to a software product. Semver formats the version number using a MAJOR.MINOR.PATCH construct. You should change a MAJOR version when you make incompatible API changes.


## CommonJS modules:
 modules enables developers with the ability to organize their code into small files that define specific functionality,  In a CommonJS module, anything that is assigned to module.exports can be accessible to another module through invoking the require function.


## Test Driven Development:
(TDD) is a methodology for writing code. It expects developers to create small and testable features. TDD can speed up development time, validate the integrity of new code, and help developers understand their goals. TDD is broken down into three steps:
RED
Make a plan for the code that needs to be written. Write tests that will run your code and check for expected behaviors. At this point, if you run your tests, they should fail (red).
GREEN
Write code to pass the specifications of your tests, without making it perfect. If you succeed, when you run your tests, they should pass (green).
REFACTOR
Refactor your code for speed, memory optimization, and most importantly readability. Your tests should still pass after this step.


## Running Tests
•	Install jest and eslint as dependencies
•	Install a valid .eslintrc.json file in your project
•	Edit your package.json to include test commands (see below)
•	Run npm test in your project to run your test suite
•	Run npm run test-watch in your project to continually test your code as you develop


## Continuous Integration:
 The process of regularly merging individually developed features of code into a shared repository as frequently as they are made. In the most basic setup, a team could simply use git to merge code into a master branch. However more advanced CI patterns can be developed. These patterns can automate static analysis (lining), running unit and integration tests, testing platform support, enforcing code reviews, and much more.


## Continuous Delivery:
Continuous Delivery (CD) is the process of deploying software in short cycles by ensuring that software can be deployed at any time. CD pairs very will with advanced CI setups that help ensure the core product is always a stable code base.










