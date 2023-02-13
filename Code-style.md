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

80 characters is a soft limit for line length, 100 is a hard limit. Try to keep lines below 80 characters, never go above 100 (enforced by ESLint).

Define all named functions using the `function` keyword, define all anonymous functions as arrow functions.

### Naming

Use `SCREAMING_SNAKE_CASE` for constants defined in `src/configs`.

Use `camelCase` for TypeScript file names, for example `courseInstance.ts`.

For functions which retrieve data internally, such as from the Aalto Grades database, use the verb `get`, for example `getCourse`. For functions which retrieve data from an external service, such as Sisu, use the verb `fetch`, for example `fetchCourseFromSisu`.

### Import order

Imports should be divided into up to four sections separated by an empty line between each section. The four sections and their ordering should be:

1. Imports from external packages.
2. Internal config constants.
3. Internal Sequelize models.
4. Other imports.

Within each section, imports should be ordered alphabetically according to the module being imported from. When importing multiple functions, types, or variables from a single module, order the individual imports alphabetically as well.

For example:

```ts
// External packges.
import argon from 'argon2';
import { IVerifyOptions, Strategy as LocalStrategy } from 'passport-local';
import * as yup from 'yup';

// Internal constants.
import { JWT_COOKIE_EXPIRY_MS, JWT_EXPIRY_SECONDS } from '../configs/constants';
import { JWT_SECRET, TEST_ENV } from '../configs/environment';

// Sequelize models.
import User from '../database/models/user';

// Other imports.
import { UserRole } from '../types/user';
```