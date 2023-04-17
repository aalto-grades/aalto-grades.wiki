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

### Naming

Use `PascalCase` for views and other React components, for example CourseView.

Use `camelCase` for functions and variables, for example `currentInstance` and `getInstances`.

Export only one React component per file and name the files that export React components with the same name as the component. For example, `CourseView.js` has the line `export default CourseView;` at the end. Most of the time only one React component is created per file but additional smaller React components can be created per file that are used by the final React component that is exported by that file.

For naming directories, use hyphens to separate the words. For example, course-view and mock-data.

Name the directories under components according to the view that uses the components under this directory. For example, `CourseView.js` uses components under the directory `components/course-view`. However, following this guideline isn't that important when components are used by different views. Then the directory should be named as something that fits the components it contains. For example, a directory called typography exports a component `LightLabelBoldValue` that is used by multiple views.

### Import order

```
import from 'react';
import from 'react-dom';
import from 'react-router-dom';
import from 'prop-types';
import '@testing-library/jest-dom/extend-expect';
import from '@testing-library';
import from '@mui/material';
import from 'styled-components';
import from '/components';
import from '/services';
import from '/context';
import from '/hooks';
import from '/mock-data';

```

### Commenting

Use a space before starting descriptive comments, and inside JavaScript curly bracket comments.

Examples for spaces: 

`{ /* Add nested routes when needed */ }`

`// TODO: update actual instance/save basic information`

If code is commented out, spaces aren’t needed.

Examples for no spaces:
```
/*const teachersData = {
  fieldId: 'teachers',
  fieldLabel: 'Responsibe Teachers',
  fieldHelperText: 'Give the emails of the responsible teachers of the new course.'
};*/
```
`//<TextFieldBox fieldData={teachersData} setFunction={setTeacher}/>`

### Other notes

Use spaces inside curly brackets except when properties for components are provided.

For example, here spaces are used when commenting JavaScript inside a component, and calling a JavaScript function on click. However, spaces aren't used when a function is defined for `onClick` since this is a property of the component `Button`.
``` 
{ /* admins and teachers are shown the button for creating a new course */
  auth.role == 'SYSADMIN' &&
  <Button size='large' variant='contained' onClick={() => { navigate('/create-course'); }}>
    Create New Course
  </Button>
}
```

Divide lines into multiple ones if a line is too long. A linter for this hasn't been applied because it made the lines too short.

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