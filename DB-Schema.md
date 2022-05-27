



## _users_

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null |
| email | string | not null, unique |
| session_token | string | not null, unique |
| created_at | date | not null |
| updated_at | date | not null |

* index on **email**


## _songs_

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| title | string | not null unique |
| uploader_id | integer | not null, foreign key |
| artist | string | not null |
| created_at | date | not null |
| updated_at | date | not null |

* index on **title**, **artist**
* **uploader_id** is a refrence to a **user**
* **user** will have many **songs**


## _coments_

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| content | string | not null |
| song_id | integer | not null, foreign key |
| commenter_id | integer | not null, foreign key |
| created_at | date | not null |
| updated_at | date | not null |








