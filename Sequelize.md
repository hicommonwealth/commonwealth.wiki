## Overview

**If you're looking for database migration best practices, go [here](https://github.com/hicommonwealth/commonwealth/wiki/Database-Migrations) instead.**

We currently use sequelize as an ORM for managing our relationship with our postgres backend. This page aims to collect information regarding the current structure and best practices around sequelize.

For a deeper dive into sequelize itself, see the [v6 docs](https://sequelize.org/docs/v6/).

## Overall Structure

### Database Initialization

The [database.ts](../blob/master/packages/commonwealth/server/database.ts) file contains several important initialization items:
1. the `sequelize` variable initializes a connection to the database on server startup, via the `DATABASE_URI` environment variable. On Heroku, this is set automatically to the database connected to the deployment. See [environment variables](https://github.com/hicommonwealth/commonwealth/wiki/Environment-Variables) for more details.
2. The `models` variable is a record of Model factories, used to generate Sequelize `Models`, which represent tables in the database. Any reference to e.g. `models.Address.create()` is invoking a function on the `Address` model, representing the underlying `Addresses` table (note the automatic pluralization applied by sequelize -- for more information, see [model definition](#model-definition)). This variable must match the type `Models` declared in [models.ts](../blob/master/packages/commonwealth/server/models.ts).
3. The `db` variable is the top-level export for accessing the database. It must match the type `DB` declared in [models.ts](../blob/master/packages/commonwealth/server/models.ts).

### Models Folder

Each model, representing a database table, must be defined in its own file in the [models folder](../blob/master/packages/commonwealth/server/models/). See [Model Definition](#model-definition) for details on how to define a model.

### Migrations Folder

Database Migrations are a series of date-prefixed that implement updates to the database schema. Each change to a model must be accompanied by a corresponding migration. A fresh, timestamped migration file can be generated locally using `npx sequelize migration:generate --name <name-of-migration>`. Best practices for writing migrations can be found [here](https://github.com/hicommonwealth/commonwealth/wiki/Database-Migrations).

Migration state is tracked in a `SequelizeMeta` database table, which is a list of the filenames of all migrations that have been run against the current database. If any files exist in the [migrations folder](../blob/master/packages/commonwealth/server/migrations/) which are not present in the `SequelizeMeta` table, the `npx sequelize db:migrate` function will run them in alphanumeric order (hence the timestamp prefix). The migrate function is run automatically on Heroku deployment, or can be run locally using `yarn migrate-db`.

Migrations can be reversed, if a `down()` function is defined, by running `npx sequelize db:migrate:undo`. On running the undo command, Sequelize will attempt to run the `down()` function of the most recent row in the `SequelizeMeta` table. In this way, the state of the database schema can be moved back and forth between changes to the schema. However, some migrations cannot be reversed, and the file must be present in order to reverse a migration, so ensure that down migrations are run before pushing changes which may remove the underlying migration file.

**WARNING: _migrations update the actual state of the database_. If updates to model definitions do not match the changes made to the database by migrations, bugs may occur when performing Sequelize operations.**

## Model Definition

### The Model File

A model definition consists of the following parts:

1. `Attributes` type: a Typescript representation of the table schema. May optionally include other Attributes objects as fields, if related by foreign key association. _Definition constraint: all required fields are necessary for successful `create()` call, i.e. row insertion. All other fields must be optional (e.g. sequences, nullable values, values with defaults), even if required in the table schema itself._
2. `Instance` type: a Typescript representation of an existing database row. Typically only includes mixin functions for querying other instances via foreign key relation. Accepts the `Attributes` type as a type argument.
3. `ModelStatic` type: a Typescript representation of the `Model`, i.e. the table itself. Used as return type for the Model Factory function. Accepts the `Instance` as type argument. Extending to add table-wide helpers is not considered good practice.
4. Model Factory function: a function that accepts a `Sequelize` object, i.e. an active database connection, and a `DataTypes` object, i.e. the Sequelize library, and returns a `Model`. The body of this function includes a [model definition](#defining-the-model) and an `associate()` function, which initializes associations with other models at database initialization time. **This function is the default export of a model file**, and is used as the Factory function in the [database.ts initializer](#database-initialization).

### Defining the Model

TODO

## Model Usage

TODO