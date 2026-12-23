# Laravel SQL Exporter (minvws/laravel-sql-exporter)

This package is a slim package that allows you to export your Laravel database migrations to an SQL file.

## Installation

### Requirements

- PHP 8.2 or higher
- Laravel 12 or 13
- Composer
- A database connection: the export command runs the migrations against the configured database and records the
  executed queries

### Install

Install the package via Composer (as a **dev dependency**):

```bash
composer require --dev minvws/laravel-sql-exporter
```

### Setup

The service provider `MinVWS\SqlExporter\SqlExporterServiceProvider` is registered automatically through Laravel
package discovery. It registers the `sql-export` Artisan command when running in the console.

## Configuration

The package merges its default configuration under the `sql-export` key. The paths can be set with environment
variables:

| Config key | Environment variable | Default | Description |
| --- | --- | --- | --- |
| `laravel_migrations_path` | `SQL_EXPORT_LARAVEL_MIGRATIONS_PATH` | `database/migrations` | Path to the Laravel migrations directory |
| `sql_migrations_path` | `SQL_EXPORT_SQL_MIGRATIONS_PATH` | `database/sql` | Directory the SQL migration files are written to |
| `sql_excluded_queries` | - | Queries on the `migrations` table and schema lookups | Queries starting with one of these strings are excluded from the export |

The default paths are relative to the base path of the application.

## Usage

After installing the package, you can run the following command to export your migrations to an SQL file:

```bash
vendor/bin/sail artisan sql-export migration_description
```

The argument (`outputMigrationName`) is used in the name of the generated file:
`<sql_migrations_path>/<Y_m_d_His>_<migration_description>.sql`.

By default, the Laravel migrations are read from the `database/migrations` folder of the working directory.
By default, the SQL file will be saved in the `database/sql` folder of the working directory.

You can specify the Laravel migrations and the output location by adding
the `--laravelMigrationsPath` or the `--sqlMigrationsPath` options:

```bash
vendor/bin/sail artisan sql-export migration_description \
  --laravelMigrationsPath=/path/to/laravel/migrations \
  --sqlMigrationsPath=/path/to/sql/migrations
```

Only migrations newer than the one recorded in `current_migration.txt` in the Laravel migrations directory are
exported. After a successful export the command writes the name of the last exported migration to this file.

## Development

To contribute to the development of this package, you can clone the repository and run the following command to
install the dependencies:

```bash
composer install
```

A running PostgreSQL database is required to run the tests.
To create the database run the following command:

```bash
docker run --name laravel-sql-export-test-postgres -v "$(pwd)/tests/fixtures/init.sql:/docker-entrypoint-initdb.d/10-create-testing-database.sql" -e POSTGRES_PASSWORD=password -p 55322:5432 -d postgres || docker start laravel-sql-export-test-postgres ||  echo "Unable to start Postgres container, it may already be running"
```

To run the tests, you can use the following command:

```bash
vendor/bin/phpunit
```

To run the code style checks, the tests and static analysis (PHPStan and Psalm) together, use:

```bash
composer test
```

To stop and remove the PostgreSQL container after running the tests, you can use:

```bash
docker stop laravel-sql-export-test-postgres
docker rm laravel-sql-export-test-postgres
```

## Contributing

If you encounter any issues or have suggestions for improvements, please open an issue or submit a pull
request on the [GitHub repository](https://github.com/minvws/nl-rdo-laravel-sql-export). For non-trivial changes, we recommend
opening an issue first so we can discuss your planned changes. This increases the chance that your pull
request will be accepted.

## License

This repository is released under the EUPL-1.2 license. See [LICENSE](./LICENSE) for details.

This repository follows the [REUSE Specification](https://reuse.software/spec-3.3/).
See [REUSE.toml](./REUSE.toml) for details.

## Part of iCore

This package is part of the iCore project.
