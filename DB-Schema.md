


![Screenshot (110)](https://user-images.githubusercontent.com/99559369/172161830-23777127-0cd6-40ca-94cd-3bc2421abe07.png)



## _`users`_

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null |
| email | string | not null, unique |
| hashedPassword | string | not null, Binary |
| created_at | date | not null |
| updated_at | date | not null |

* index on **`email`**, **`username`**


## _`songs`_

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| title | string | not null unique |
| audio_file | string | not null |
| imaUrl | string | allow null |
| genre | text | not null |
| artist | string | not null |
| album | string | not null |
| userId | integer | not null, foreign key |
| created_at | date | not null |
| updated_at | date | not null |

* index on **`title`**,**`artist`**,**`album`**,**`userId`**
* **`song`** will belong to **`user`**
* **`user`** will have many **`songs`**


## _`comments`_

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| content | string | not null |
| song_id | integer | not null, foreign key |
| commenter_id | integer | not null, foreign key |
| created_at | date | not null |
| updated_at | date | not null |

* index on **`song_id`**, **`commenter_id`**
* **`song_id`** is a reference to a **`song`**
* **`commenter_id`** is a reference to a **`user`**
* **`user`** will have many **`comments`**
* **`comment`** will belong to **`user`**







