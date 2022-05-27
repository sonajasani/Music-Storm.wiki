



##  `users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null |
| email | string | not null, unique |
| hashedPassword | string | not null, BINARY |
| created_at | date | not null |
| updated_at | date | not null |

* index on `email, unique: true`