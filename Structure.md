# Client

```
General note: 
The set up for the client was done with Create React App. The high level structure comes from the set up
and in order for the build process to succeed public/index.html and src/index.js must exist with these filenames.


public:
  index.html   - The main html document, works as a basis for the app.
  Pictures & their license files
src
  components   - Views and React components that are used by different views.  
                 Most of the components are under a folder that corresponds to the view that uses these components.  
                 For example the view CourseView.js uses the components from components/course-view.
  context      - Local context to keep things in storage over multiple views.
  hooks        - Custom hooks.
  mock-data    - Mock data that is temporarily used/has been used to mock the data coming from the server. 
                 Some unit tests also use this data.
  services     - Services used by different views. For example, sorting and text formatting services,  
                 and services to get, post, put and delete data.
  tests        - Unit tests for different views. Each view has its own test file with multiple unit tests.
  App.js       - A React App component that defines the app's theme and its overall structure (routes are defined here).
  index.js.    - Index file which creates the root element. The App component is rendered inside this root. 
                 Some global styles are also defined here.
```

# Server

```
src
  configs      - Environment variables, constants, and other configuration variables.
  controllers  - Logic for routes.
    utils      - Utility functions used by multiple controllers.
  database     - Sequelize and database definitions.
    migrations - Migrations for transitioning database from one state to another and keeping track of these changes.
    models     - Model definitions for Sequelize and for querying the database.
    seeders    - Seeder functions for populating and deleting data from the database.
  middleware   - Express middleware other than controllers, for example error handling and authorization.
  routes       - Declaratively defines routes using Express routers without any logic.
  types        - Generally applicable exported types and Yup validation schema objects.
```