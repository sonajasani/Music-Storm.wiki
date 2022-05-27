

![MusicStorm](https://user-images.githubusercontent.com/99559369/170799812-16e070c4-9383-4237-a18b-18a7ebbb4180.png)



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
| image_url | string | allow null |
| description | string | not null |
| artist_id | string | not null, foreign key |
| created_at | date | not null |
| updated_at | date | not null |

* index on **`title`**, **`artist_id`**
* **`artist_id`** is a reference to a **`artist`**
* **`artist`** will have many **`songs`**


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


## _`playlists`_

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| title | string | not null |
| song_id | integer | not null, foreign key |
| user_id | integer | not null, foreign key |
| created_at | date | not null |
| updated_at | date | not null |

* index on **`title`**
* **`song_id`** is a reference to a **`song`**
* **`user_id`** is a reference to a **`user`**
* **`playlist`** will belong to a **`user`**
* **`playlist`** will have many **`songs`**


## _`likes`_

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| liked | boolean | default false |
| song_id | integer | not null, foreign key |
| liker_id | integer | not null, foreign key |
| created_at | date | not null |
| updated_at | date | not null |

* index on **`liker_id`**, **`song_id`**
* **`song_id`** is a reference to a **`song`**
* **`liker_id`** is a reference to a **`user`**

## _`artists`_

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| name | string | not null |
| image_url | string | allow null |
| created_at | date | not null |
| updated_at | date | not null |

* index on **`name`**




