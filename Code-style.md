# Code style

Code style is primarily enforced by [ESLint](https://eslint.org/). The client
and server both have their own ESLint configuration, and they may slightly
differ, but major common points are:
- Use `camelCase` for function and variable definitions
- Use `PascalCase` for type definitions
- Use 2 spaces for indentation
- Use single quotes for strings
- Always include semicolons

For both the client and server, to run the linter, use the following command in
the respective subdirectory:
```
$ npm run lint
```
If the linter isn't satisfied, you may need to manually edit the code to fix
the issues, but you can get the linter to automatically fix some of them with:
```
$ npm run lint:fix
```

## Client

## Server

Define all named functions using the `function` keyword, define all anonymous functions as arrow functions.