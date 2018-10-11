Schema for this project:
## `Users`

| **column name** | **data type** | **details** |
| :---         |     :---:      | :--- |
| `id` | integer  | not null, primary key |
| `first_name`  | string  | not null|
| `last_name`  | string  | not null |
| `email` | string | not null, indexed, unique|
| `password_digest`| string | not null|
| `zipcode`| integer | not null |
|`session_token` | string | not null, indexed, unique|
|`created_at`| datetime | not null |
|`updated_at`| datetime | not null| 

## `Businesses`

| **column name** | **data type** | **details** |
| :---         |     :---:      | :--- |
| `id` | integer  | not null, primary key |
| `restaurant_name` | string  | not null, indexed |
| `street` | string | not null |
| `neighborhood`| string | |
| `city`| string | not null|
| `state`| string | not null|
|`zipcode` | string | not null|
|`delivery` | boolean ||
|`takeout` | boolean | |
|`outdoor_seating` | boolean ||
|`gender_neutral_restrooms` | boolean | |
| `dogs_allowed` | boolean | |
|`full_bar` | boolean | |
|`breakfast` | boolean | |
|`lunch` | boolean | |
|`dinner` | boolean | |
|`brunch` | boolean | |
|`created_at`| datetime | not null |
|`updated_at`| datetime | not null| 

## `Pictures`

| **column name** | **data type** | **details** |
| :---         |     :---:      | :--- |
| `id` | integer  | not null, primary key |
| `caption` | string  |  |
| `author_id`| integer | foreign key, indexed|
| `business_id`| integer | foreign key|
|`created_at`| datetime | not null |
|`updated_at`| datetime | not null| 

-The following could be null since, some pictures will be used just on the user side or just on the business side:
   - author_id references users
   - business_id references business 



## `Reviews`

| **column name** | **data type** | **details** |
| :---         |     :---:      | :--- |
| `id` | integer  | not null, primary key |
| `body` | text | not null|
| `author_id`| integer | foreign key, not null, indexed|
| `business_id`| integer | foreign key, not null, indexed|
| `useful`| integer | |
| `funny`| integer | |
| `cool`| integer | |
|`created_at`| datetime | not null |
|`updated_at`| datetime | not null| 


- author_id references users
- business_id references business
