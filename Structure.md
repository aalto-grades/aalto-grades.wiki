# Server

```
src
  configs       - Environment variables, constants, and other configuration variables.
  controllers  - Logic for routes.
    utils      - Utility functions used by multiple controllers.
  database     - Sequelize and database definitions.
    migrations
    models
    seeders
  middleware   - Express middleware other than controllers, for example error handling and authorization.
  routes       - Declaratively defines routes using Express routers without any logic.
  types        - Generally applicable exported types and Yup validation schema objects.
```