## Node expands JavaScript

- Better ways to organize code into reusable pieces
- Ways to deal with files and IO
- Ways to deal with databases
- Ability to communicate over HTTP
- Ability to accept requests and send responses
- Way to deal with work that takes a long time


## Modules Exports and Require

- Node uses Common JS modules
- All modules in Node get wrapped in IIFE functions, that get `require` and `module` as parameters
- The authored code is a the body of that function
- `require` is a function, that you pass a path to
- `module.exports` is what the require function returns
