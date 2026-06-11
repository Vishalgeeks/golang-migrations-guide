# Database Migrations in Go — Complete Guide

A comprehensive guide to understanding database migrations in Go.

---

## Table of Contents

1. [What is a Migration?](#what-is-a-migration)
2. [Why Do We Need Migrations?](#why-do-we-need-migrations)
3. [How Migrations Work](#how-migrations-work)
4. [Migration Files](#migration-files)
5. [Naming Convention](#naming-convention)
6. [Up and Down Migrations](#up-and-down-migrations)
7. [Migration Libraries in Go](#migration-libraries-in-go)
8. [How Tracking Works](#how-tracking-works)
9. [Migration Workflow](#migration-workflow)
10. [Best Practices](#best-practices)
11. [Common Mistakes to Avoid](#common-mistakes-to-avoid)

---

## What is a Migration?

A **database migration** is a controlled, versioned change to your database schema. 
Think of it like Git for your database — every change is tracked, numbered, 
and can be applied or rolled back at any time.

Just as you wouldn't manually edit production code without version control, 
you should never manually alter a production database without migrations.

---

## Why Do We Need Migrations?

When building real-world applications, your database structure constantly evolves:

- A new feature needs a new table
- A bug fix requires renaming a column
- Performance improvements need new indexes
- Business requirements change data types

Without migrations, these changes become chaotic — especially in teams where 
multiple developers work on the same database, or when deploying to staging 
and production environments.

**Migrations solve this by:**
- Keeping every schema change in version control
- Allowing the entire team to apply the same changes in the same order
- Making it possible to roll back a bad change instantly
- Giving you a full history of how your database evolved

---

## How Migrations Work

Migrations work like a numbered queue of SQL instructions. Each migration 
has a version number and contains the SQL needed to move the schema 
**forward** (up) or **backward** (down).

When you run migrations:
1. The library checks which version your database is currently at
2. It finds all migration files with a higher version number
3. It runs them in order, one by one
4. It updates the version tracker after each one

This ensures your database is always in a known, consistent state.

---

## Migration Files

Each migration is a plain `.sql` file stored in a `migrations/` folder 
inside your project. The files come in pairs — one for applying the change, 
one for reversing it.

```
migrations/
├── 000001_create_users.up.sql
├── 000001_create_users.down.sql
├── 000002_add_products_table.up.sql
├── 000002_add_products_table.down.sql
├── 000003_add_email_index.up.sql
└── 000003_add_email_index.down.sql
```

---

## Naming Convention

Migration files follow a strict naming pattern:

```
{version}_{description}.{direction}.sql
```

| Part | Example | Purpose |
|---|---|---|
| `version` | `000001` | Order in which migrations run |
| `description` | `create_users` | Human-readable summary of the change |
| `direction` | `up` or `down` | Apply or rollback |
| `extension` | `.sql` | Plain SQL file |

Always use **zero-padded numbers** like `000001` instead of just `1` — 
this ensures correct alphabetical ordering across all operating systems.

---

## Up and Down Migrations

Every migration must have both an `up` and a `down` file.

### Up Migration
The `up` file contains the SQL to **apply** the change — creating tables, 
adding columns, inserting seed data, etc.

### Down Migration
The `down` file contains the SQL to **reverse** the change — dropping tables, 
removing columns, deleting seeded data, etc.

The `down` migration should always be the **exact reverse** of the `up` migration. 
This is what makes rollbacks safe and predictable.

**Example pair:**

`000001_create_users.up.sql` — creates the users table  
`000001_create_users.down.sql` — drops the users table

`000002_add_age_column.up.sql` — adds an age column to users  
`000002_add_age_column.down.sql` — removes the age column from users

---

## Migration Libraries in Go

Go has several mature libraries for handling migrations:

| Library | Description |
|---|---|
| `golang-migrate` | Most widely used. Supports CLI and programmatic use. Works with PostgreSQL, MySQL, SQLite, and more. |
| `goose` | Simple and flexible. Supports both SQL and Go-based migrations. |
| `atlas` | Advanced tool with schema diffing, versioning, and cloud support. |
| `dbmate` | Language-agnostic CLI tool. Works well in Docker environments. |

For most Go projects, **golang-migrate** is the standard choice due to 
its wide database support and active maintenance.

---

## How Tracking Works

When you run migrations for the first time, the library automatically 
creates a special table in your database called `schema_migrations`.

This table stores:
- The **version number** of the last successfully applied migration
- A **dirty flag** that indicates if a migration failed halfway through

Every time you run `Up()`, the library:
1. Reads the current version from `schema_migrations`
2. Scans the `migrations/` folder for files with higher version numbers
3. Runs only the new ones
4. Updates the version number after each successful migration

This means running migrations is always **safe and idempotent** — 
you can run `Up()` a hundred times and it will only apply what hasn't been applied yet.

### The Dirty State

If a migration fails halfway through, the `dirty` column is set to `true`. 
This prevents any further migrations from running until the issue is resolved. 
You must manually fix the problem and use `Force()` to reset the version 
before continuing.

---

## Migration Workflow

The typical workflow when adding a new feature that requires a schema change:

1. **Write the migration files** — create both `up` and `down` SQL files with the next version number
2. **Test locally** — run `Up()` to apply and `Down()` to verify rollback works
3. **Commit to Git** — migration files must be committed alongside the feature code
4. **Deploy** — on deployment, run `Up()` before starting the application server
5. **Verify** — confirm the schema change was applied correctly in the database

---

## Best Practices

**Always write both up and down migrations**  
Even if you think you will never roll back, the `down` migration is essential 
for testing and for recovering from bad deployments.

**Never modify an applied migration**  
Once a migration has been applied — especially in production — treat it as 
permanent. If you need to change something, create a new migration.

**Keep migrations small and focused**  
One migration should do one thing. Avoid combining unrelated schema changes 
in a single migration file.

**Run migrations before starting the server**  
In production, always apply pending migrations before the application server 
starts. This prevents your app from running against an outdated schema.

**Commit migrations with feature code**  
A feature that needs a new table should include both the application code 
and the migration file in the same Git commit or pull request.

**Test rollbacks regularly**  
Periodically test that your `down` migrations actually work. A rollback 
that has never been tested is a rollback that will fail when you need it most.

---

## Common Mistakes to Avoid

**Skipping version numbers**  
If you skip from `000003` to `000005`, the migration library may behave 
unexpectedly. Always use the next sequential number.

**Editing migration files after applying them**  
The version number in `schema_migrations` is tied to the file. Editing 
the file does not re-run it — it just creates a mismatch between what 
was applied and what the file currently says.

**Not handling the dirty state**  
If a migration partially fails and you ignore the dirty flag, your schema 
will be in an inconsistent state. Always investigate and fix dirty migrations immediately.

**Putting application logic in migrations**  
Migrations should only contain schema changes — DDL statements like 
`CREATE`, `ALTER`, `DROP`. Avoid putting complex business logic or 
large data transformations in migration files.

---

## Summary

| Concept | Description |
|---|---|
| Migration | A versioned SQL file that changes your database schema |
| Up | Apply the change |
| Down | Reverse the change |
| schema_migrations | Table that tracks which migrations have been applied |
| Dirty state | A failed migration that must be manually resolved |
| golang-migrate | The most popular migration library for Go |