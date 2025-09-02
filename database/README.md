# Database Setup and Migration Documentation

This directory contains the necessary information and instructions for setting up and managing the database for the Airbnb clone project.

## Database Overview

The Airbnb clone project uses PostgreSQL as its database management system. This database will store all necessary data related to users, listings, bookings, reviews, and more.

## Migrations

Migrations are used to manage changes to the database schema over time. Each migration file should contain the necessary SQL commands to create, modify, or delete database tables and fields.

### Creating Migrations

To create a new migration, follow these steps:

1. Create a new file in the `migrations` directory with a descriptive name (e.g., `YYYYMMDD_create_users_table.sql`).
2. Write the SQL commands needed for the migration in the newly created file.
3. Ensure that the migration file is properly formatted and tested.

### Running Migrations

To apply migrations to the database, use the following command:

```bash
# Example command (replace with your migration tool command)
npm run migrate
```

### Rollback Migrations

If you need to revert a migration, use the rollback command:

```bash
# Example command (replace with your migration tool command)
npm run migrate:rollback
```

## Database Configuration

Ensure that your database connection settings are correctly configured in the backend application. This typically involves setting environment variables for the database URL, username, password, and other relevant settings.

## Additional Resources

- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Database Migration Tools](https://www.npmjs.com/package/db-migrate)

This README will be updated as the project evolves and more information becomes available.