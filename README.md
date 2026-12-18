# Travel Agency Database (MySQL)

A relational database for a travel agency, covering employees and guides, travel packages, destinations, customers, bookings and reviews. Built as a university databases assignment (2024–2025).

**Stack:** MySQL

## What's included

- **Schema:** 10 tables with primary keys, foreign keys and constraints: `Employees`, `GuidesLanguages`, `Packages`, `Destinations`, `PackageDestinations`, `Customers`, `Bookings`, `PackageCategories`, `SalesTracking`, `PackageReviews`. Many-to-many links connect packages with destinations and categories.
- **Sample data** for every table
- **Analytical queries:** most popular destination, full package details, revenue per package, packages per guide, customer with the most bookings
- **Stored procedures:**
  - `AddPackageReview` adds a review and rejects it if the booking doesn't exist
  - `GeneratePassengerList` lists the customers booked on a package
- **Triggers:** `SalesTracking` (booking count, revenue, available seats) is updated automatically after every insert, update or delete on `Bookings`

## Running it

```bash
mysql -u root -p < "Travel Agency/Travel Agency.sql"
```

This creates the `TravelAgencyDB` database, its tables, sample data, procedures and triggers. Then, for example:

```sql
USE TravelAgencyDB;
CALL GeneratePassengerList(101);
SELECT * FROM SalesTracking;
```

## Files

- `Travel Agency/Travel Agency.sql`: the full schema, data, queries, procedures and triggers
- `Travel Agency/Documentation Travel Agency.pdf`: documentation
- `Travel Agency/Project_2024-2025 SQL.pdf`: the assignment brief
