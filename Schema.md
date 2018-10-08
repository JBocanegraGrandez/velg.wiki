Schema for this project:
## `Users`

| **column name** | **data type** | **details** |
| :---         |     :---:      | :--- |
| `id` | integer  | not null, primary key |
| `username`  | string  | not null, indexed |
| `email` | string | not null, indexed, unique|
| `password_digest`| string | not null|
| `location`| string | not null|
|`session_token` | string | not null, indexed, unique|
|`created_at`| datetime | not null |
|`updated_at`| datetime | not null| 

## `Business`

| **column name** | **data type** | **details** |
| :---         |     :---:      | :--- |
| `id` | integer  | not null, primary key |
| `restaurant_name` | string  | not null, indexed |
| `address` | string | not null |
| `city`| string | not null|
| `state`| string | not null|
|`zipcode` | string | not null|
|`delivery` | boolean | not null|
|`takeout` | boolean | not null|
|`outdoor_seating` | boolean | not null|
|`gender_neutral_restrooms` | boolean | not null|
| `dogs_allowed` | boolean | not null|
|`full_bar` | boolean | not null|
|`breakfast` | boolean | not null|
|`lunch` | boolean | not null|
|`dinner` | boolean | not null|
|`brunch` | boolean | not null|
|`created_at`| datetime | not null |
|`updated_at`| datetime | not null| 

## `Reviews`

| **column name** | **data type** | **details** |
| :---         |     :---:      | :--- |
| `id` | integer  | not null, primary key |
| `rating` | string  | not null, indexed |
| `body` | text | not null|
| `author_id`| integer | foreign key, not null, indexed|
| `business_id`| integer | foreign key, not null|
| `useful`| integer | |
| `funny`| integer | |
| `cool`| integer | |
|`created_at`| datetime | not null |
|`updated_at`| datetime | not null| 


- author_id references users
- business_id references business
