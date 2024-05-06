## Migrations

Migrations utilize the [Sequelize Command Line Interface](https://github.com/sequelize/cli). The database which the CLI will connect is defined in `server/src/configs/database.ts`, more information about the options of the CLI can be found [here](https://github.com/sequelize/cli/blob/main/docs/README.md). For more detailed information about migrations themselves, see the [Sequelize documentation](https://sequelize.org/docs/v6/other-topics/migrations/).

Migration, seeder, config and model paths are defined in `server/.sequelizerc`.

### Running migrations

Run database migrations all the way to latest one:
```
$ npm run migration:up
```

Run one migration down:
```
$ npm run migration:down
```

Run all migrations down:
```
$ npm run migration:down:all
```

### Creating migrations

Migration files are placed in `server/src/database/migrations`. Migration files are named with ascending numbering and name describing the actions the migration does to the database state. For example:
```
00001-initial-migration.ts
00002-add-indexes.ts
```

Use the example below as a template for creating new migrations. The `up` property should run the new migration to the database, the `down` property should undo the changes `up` creates.

```ts
// SPDX-FileCopyrightText: YYYY_REPLACE_WITH_CURRENT_YEAR The Aalto Grades Developers
//
// SPDX-License-Identifier: MIT

import {DataTypes, QueryInterface, Transaction} from 'sequelize';

import logger from '../../configs/winston';

export default {
  up: async (queryInterface: QueryInterface): Promise<void> => {
    // Use transactions if running multiple changes to the database in one migration.
    const transaction: Transaction =
      await queryInterface.sequelize.transaction();
    try {
      await queryInterface.addColumn(
        'table_name',
        'column_name',
        {type: DataTypes.INTEGER, allowNull: false},
        {transaction}
      );

      await transaction.commit();
    } catch (error) {
      await transaction.rollback();
      logger.error(error);
    }
  },
  down: async (queryInterface: QueryInterface): Promise<void> => {
    const transaction: Transaction =
      await queryInterface.sequelize.transaction();
    try {
      await queryInterface.removeColumn('table_name', 'column_name', {
        transaction,
      });

      await transaction.commit();
    } catch (error) {
      await transaction.rollback();
      logger.error(error);
    }
  },
};
```

## Seeds

Seeders are used to manage data migrations to the database. Seed files include the mock and test data the database will be populated with.

Seeder files are placed in `server/src/database/seeders`. Seeder files are named with ascending numbering and name describing the actions seeder does to the database state. For example:
```
001-load-test-data.ts
002-add-more-data-points.ts
```

### Running seeds

Run seeder files all the way to latest one:
```
$ npm run seed:up
```

Run one seeder file down (delete the populated data from the database):
```
$ npm run seed:down
```