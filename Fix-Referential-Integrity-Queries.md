## Deleting a User

Run this query after deleting any records from the `users` table to ensure referential integrity is maintained.

```sql
--SELECT * FROM activities
DELETE FROM activities
WHERE activities.[user_id] NOT IN (SELECT [users].id FROM [users]);
```