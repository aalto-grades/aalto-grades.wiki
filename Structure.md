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