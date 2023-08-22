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

Common style rules which are not enforced by ESLint include:
- Use `camelCase` for function and variable definitions
- Use `PascalCase` for type definitions
- Use `kebab-case` for directory names
- Try to keep lines below 80 characters, never go above 100
- Use the `function` keyword for named functions 
- Use arrow function expressions for anonymous functions
- Prefer `null` over the `undefined` keyword

## Client

### Naming

Use `PascalCase` for views and other React components, for example, `CourseView`.

Export only one React component per file and use the same name for the file as the component. For example, `CourseView.tsx` exports the view `CourseView`. Most of the time only one component is created per file but additional smaller components used by the main exported component can be included in the same file.

Name the subdirectories of components according to the view which uses the components. For example, the components in `components/course-view` are used by `CourseView`. However, this guideline isn't that important when components are used by multiple views. In that case the directory should be named something which describes all the components in it. For example, the directory `components/typography` includes a component `LightLabelBoldValue` which is used by multiple views.

### Import order

Imports should be divided into up to three sections separated by an empty line between each section. The three sections and their ordering should be:

1. Imports from external packages and the Aalto Grades common module.
2. Internal components.
3. Other imports.

Within each section, imports should be ordered alphabetically according to the module being imported from. When importing multiple functions, types, or variables from a single module, order the individual imports alphabetically as well.

For example:

```tsx
// External libraries and common
import {
  AssessmentModelData, AttainmentData, CourseData, SystemRole, UserData
} from 'aalto-grades-common/types';
import { Box, Button, CircularProgress, Grow, Typography } from '@mui/material';
import { JSX, useState, useEffect } from 'react';
import { NavigateFunction, Params, useNavigate, useParams } from 'react-router-dom';
import { UseQueryResult } from '@tanstack/react-query';

// Own components
import Attainments from './course-view/Attainments';
import CreateAssessmentModelDialog from './course-view/CreateAssessmentModelDialog';
import CourseDetails from './course-view/CourseDetails';
import InstancesTable from './course-view/InstancesTable';

// Other imports
import {
  useGetAllAssessmentModels, useGetCourse, useGetRootAttainment
} from '../hooks/useApi';
import useAuth, { AuthContextType } from '../hooks/useAuth';
import { State } from '../types';
```

### Commenting

Use a space before starting descriptive comments and inside JavaScript curly bracket comments. For example:
```tsx
{ /* Add nested routes when needed */ }
```
```tsx
// TODO: This will not always be a number
```

If code is commented out, spaces aren’t needed. For example:
```tsx
/*function handleCloseFileDialog(): void {
  setShowFileDialog(false);
  props.refetch();
}*/
```
```tsx
//<TextFieldBox fieldData={teachersData} setFunction={setTeacher}/>
```

### Other notes

Use spaces inside curly brackets except when setting values of component properties.

For example, here spaces are used when commenting TypeScript inside a component. However, spaces aren't used when a function is defined for `onClick` since this is a property of the component `Button`.
``` 
{
  /* admins and teachers are shown the button for creating a new course */
  (auth.role == SystemRole.Admin) && (
    <Button 
      size='large'
      variant='contained' 
      onClick={() => {
        navigate('/create-course');
      }}
    >
      Create New Course
    </Button>
  )
}
```

## Server

### Naming

Use `SCREAMING_SNAKE_CASE` for constants defined in `src/configs`.

Use `camelCase` for TypeScript file names, for example `courseInstance.ts`.

For functions which retrieve data internally, such as from the Aalto Grades database, use the verb `get`, for example `getCourse`. For functions which retrieve data from an external service, such as Sisu, use the verb `fetch`, for example `fetchCourseFromSisu`.

### Import order

Imports should be divided into up to four sections separated by an empty line between each section. The four sections and their ordering should be:

1. Imports from external packages and the Aalto Grades common module.
2. Internal config constants.
3. Internal Sequelize models.
4. Other imports.

Within each section, imports should be ordered alphabetically according to the module being imported from. When importing multiple functions, types, or variables from a single module, order the individual imports alphabetically as well.

For example:

```ts
// External packages and common.
import { CourseData } from 'aalto-grades-common';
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