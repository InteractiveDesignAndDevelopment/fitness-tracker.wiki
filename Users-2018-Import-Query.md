## `users_2018` Entity as Imported

| Column Name |
| ----------- |
| Name        |
| [Email]     |

## Insert Query

```sql
INSERT INTO [users]
     SELECT '1' AS user_type_id,
             LTRIM(RTRIM(IIF(0 < CHARINDEX(',', users_2018.Name), 
                 LEFT(users_2018.Name, CHARINDEX(',', users_2018.Name) - 1),
                 RIGHT(users_2018.Name, CHARINDEX(' ', REVERSE(users_2018.Name)) - 1)
             ))) AS first_name,
             LTRIM(RTRIM(IIF(0 < CHARINDEX(',', users_2018.Name), 
                 RIGHT(users_2018.Name, CHARINDEX(',', REVERSE(users_2018.Name)) - 1),
                 LEFT(users_2018.Name, CHARINDEX(' ', users_2018.Name) - 1)
             ))) AS last_name,
             users_2018.Email AS email,
             GETUTCDATE() AS created_at
        FROM users_2018
       WHERE LOWER(users_2018.Email) NOT IN (SELECT LOWER(email) FROM users)
```