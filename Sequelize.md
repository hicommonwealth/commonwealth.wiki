## Overview

**If you're looking for database migration best practices, go [here](https://github.com/hicommonwealth/commonwealth/wiki/Database-Migrations) instead.**

We currently use sequelize as an ORM for managing our relationship with our postgres backend. This page aims to collect information regarding the current structure and best practices around sequelize.

For a deeper dive into sequelize itself, see the [v6 docs](https://sequelize.org/docs/v6/).

## Overall Structure

The [database.ts](../blob/master/packages/commonwealth/server/database.ts) file contains several important initialization items:
1. the `sequelize` variable initializes a connection to the database on server startup, via the `DATABASE_URI` environment variable. On Heroku, this is set automatically to the database connected to the deployment. See [environment variables](https://github.com/hicommonwealth/commonwealth/wiki/Environment-Variables) for more details.
2. The `models` variable is a record of Model factories, used to generate Sequelize `Models`, which represent tables in the database. Any reference to e.g. `models.Address.create()` is invoking a function on the `Address` model, representing the underlying `Addresses` table (note the automatic pluralization applied by sequelize -- for more information, see [model definition](#model-definition)). This variable must match the type `Models` declared in [models.ts](../blob/master/packages/commonwealth/server/models.ts).
3. The `db` variable is the top-level export for accessing the database. It must match the type `DB` declared in [models.ts](../blob/master/packages/commonwealth/server/models.ts).

## Model Definition

### The Model File

Each model, representing a database table, must be defined in its own file in the [models folder](../blob/master/packages/commonwealth/server/models/). A model definition consists of the following parts:

1. `Attributes` type: a Typescript representation of the table schema. May optionally include other Attributes objects as fields, if related by foreign key association. _Definition constraint: all required fields are necessary for successful `create()` call, i.e. row insertion. All other fields must be optional (e.g. sequences, nullable values, values with defaults), even if required in the table schema itself._
2. `Instance` type: a Typescript representation of an existing database row. Typically only includes mixin functions for querying other instances via foreign key relation. Accepts the `Attributes` type as a type argument.
3. `ModelStatic` type: a Typescript representation of the `Model`, i.e. the table itself. Used as return type for the Model Factory function. Accepts the `Instance` as type argument. Extending to add table-wide helpers is not considered good practice.
4. Model Factory function: a function that accepts a `Sequelize` object, i.e. an active database connection, and a `DataTypes` object, i.e. the Sequelize library, and returns a `Model`. The body of this function includes a [model definition](#defining-the-model) and an `associate()` function, which initializes associations with other models at database initialization time. **This function is the default export of a models file** and is used as the Factory function in the [database.ts initializer](#overall-structure).

### Defining the Model

TODO

## Model Usage

TODO