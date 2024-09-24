I recommend reading through the other documentation, including the various `README.md` files and the rest of the wiki. Easy issues have been marked with `good first issue`.

### Libraries used

Here are some of the libraries used in the project

- [TanStack Table](https://tanstack.com/table/latest) for the grades table
- [TanStack Query](https://tanstack.com/query/latest) for frontend API data & query management
- [React Flow](https://reactflow.dev/) for the grading models
- [Playwright](https://playwright.dev/)
  - Playwright contains a [test generation tool](https://playwright.dev/docs/codegen) that allows creating e2e tests easily and quickly

### Graph

The way the graph works is that `Graph.tsx` contains all of the data and settings of the nodes and provides it to them. The nodes edit their own settings themselves and then `Graph.tsx` calculates new node values when necessary. There are some weird race conditions which is why you might see random `setTimeout(() => {}, 0)` in the code to run some code later after the previous data updated / loaded.

### Git structure

We use a `main` branch and a `dev` branch and then feature branches. When developing normally, you:

1. Create a new branch for your edits
2. Create a pull request into `dev`
3. Get someone to review the code. (If the team has more than one (active) member)
4. Squash it to `dev`

When doing a release onto the `main` branch:

1. Update the version number in the root `package.json`
2. Create a pull request onto the `main` branch
3. Merge `dev` into `main` **without squashing**
4. Create a github release and tag for the new version on the `main` branch

When doing quick security patches into `main`:

1. Temporarily remove restrictions from github to be able to push to `main`
2. Push to `main`
3. Create a github release and tag for the new version on the `main` branch
4. Merge the new `main` branch onto `dev`
5. Put the github restrictions back on

### Small extra stuff

- Assistants shouldn't be able to see student names and emails, only the student numbers
- In the Aalto SAML login we get the field `eduuser`, which is currently completely unused
- We don't have much documentation on the Aalto SAML login, so when working on it, please write some
- If `gradingModel.coursePartId` is set, it is a course part model, otherwise it is a final grade model
- We have quite strict eslint rules, especially around typescript
  - You might run into the rule `react-hooks/exhaustive-deps`, usually it means that you are doing something wrong. [Here](https://react.dev/learn/you-might-not-need-an-effect) are some alternatives.
- In the client we use `react-global-modal` and there are a few points related to it
  - In the related code `ConfirmDialog.tsx` we want to set the title and body if they are not set when calling it, but in that case they get set to the library's defaults which we detect and replace with out own defaults.
  - Also the typings of the library are a bit wrong which is why we need to patch it. [Related issue](https://github.com/aalto-grades/aalto-grades/issues/861)
- Sometimes we have `<span>` elements around buttons but those used because a `<Tooltip>` component doesn't like disabled buttons and they must be wrapped in `<span>` elements.
