Code style is primarily enforced by [ESLint](https://eslint.org/). The client and server use a common shared ESLint configuration located at the root of the repository, but in addition they also have their own configurations which may extend or change the shared configuration in small ways.

In order to run the linter, you must first install dependencies for the common configuration at the root of the repository with:

```
$ npm ci
```

Then do the same in the subdirectory of the part of the system you want to run the linter in. Finally, to run the linter, use the following command:

```
$ npm run lint
```

If the linter isn't satisfied, you may need to manually edit the code to fix the issues, but you can get the linter to automatically fix some of them with:

```
$ npm run lint:fix
```

> For VSCode users linting & formatting is automatic if you install the ESlint extension and follow the instructions in `.vscode/suggested.settings.json`

### Common styles

Common style rules of which some are not enforced by ESLint include:

- Use `camelCase` for function and variable definitions
- Use `PascalCase` for type definitions
- Use `kebab-case` for directory names
- Use arrow function expressions for functions
- Prefer `null` over the `undefined` keyword
- Prefer types over interfaces

## Client

### Naming

Use `PascalCase` for views and other React components, for example, `CourseView`.

Export only one React component per file and use the same name for the file as the component. For example, `CourseView.tsx` exports the view `CourseView`. Most of the time only one component is created per file but additional smaller components used by the main exported component can be included in the same file.

## Server

### Naming

Use `SCREAMING_SNAKE_CASE` for constants.

Use `camelCase` for TypeScript file names, for example `courseInstance.ts`.

For functions which retrieve data internally, such as from the Aalto Grades database, use the verb `get`, for example `getCourse`. For functions which retrieve data from an external service, such as A+, use the verb `fetch`, for example `fetchAplusGrades`.
