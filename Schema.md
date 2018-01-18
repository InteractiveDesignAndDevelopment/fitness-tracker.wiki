## activities

| Type | Column Name      | Data Type | Allow Nulls | Default Value    |
| ---- | ---------------- | --------- | ----------- | ---------------- |
| PK   | id               | int       | false       | &lt;identity&gt; |
| FK   | user_id          | int       | false       |                  |
| FK   | challenge_id     | int       | false       |                  |
| FK   | activity_type_id | int       | false       |                  |
|      | measure          | int       | false       |                  |
|      | activity_date    | date      | false       |                  |
|      | created_at       | datetime  | true        | getutcdate()     |

## activity_types

| Type | Column Name | Data Type     | Allow Nulls | Default Value    |
| ---- | ----------- | ------------- | ----------- | ---------------- |
| PK   | id          | int           | false       | &lt;identity&gt; |
|      | name        | nvarchar(255) | false       |                  |
|      | is_enabled  | int           | true        |                  |
|      | created_at  | datetime      | true        | getutcdate()     |

## challenges

| Type | Column Name | Data Type     | Allow Nulls | Default Value    |
| ---- | ----------- | ------------- | ----------- | ---------------- |
| PK   | id          | int           | false       | &lt;identity&gt; |
|      | name        | nvarchar(255) | false       |                  |
|      | is_default  | int           | true        | 0                |
|      | is_open     | int           | true        | 0                |
|      | created_at  | datetime      | true        | getutcdate()     |

## users

| Type | Column Name  | Data Type     | Allow Nulls | Default Value    |
| ---- | ------------ | ------------- | ----------- | ---------------- |
| PK   | id           | int           | false       | &lt;identity&gt; |
| FK   | user_type_id | int           | false       |                  |
|      | first_name   | nvarchar(255) | false       |                  |
|      | last_name    | nvarchar(255) | false       |                  |
|      | email        | nvarchar(255) | false       |                  |
|      | created_at   | datetime      | true        | getutcdate()     |

## user_types

| Type | Column Name | Data Type     | Allow Nulls | Default Value    |
| ---- | ----------- | ------------- | ----------- | ---------------- |
| PK   | id          | int           | false       | &lt;identity&gt; |
|      | name        | nvarchar(255) | false       |                  |
|      | created_at  | datetime      | true        | getutcdate()     |
