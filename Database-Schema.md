## Users

| column name | data type | details
| ----------- | --------- | -------- |
|  id | integer | not null, primary key |
|  username | string | not null, unique |
|  email | string | not null, unique |
|  hashedPassword | binary | not null |
|  createdAt | date | not null |
|  updatedAt | date | not null |

## Spots

| column name | data type | details
| ----------- | --------- | -------- |
|  id | integer | not null, primary key |
|  city | string | not null |
|  state | string | not null |
|  country | string | not null |
|  price | decimal | not null |
|  imgUrl | string | not null |
|  userId | integer | not null, foreign key |
|  createdAt | date | not null |
|  updatedAt | date | not null |

* userId references **users** table

## Bookings

| column name | data type | details
| ----------- | --------- | -------- |
|  id | integer | not null, primary key |
|  userId | integer | not null, foreign key |
|  spotId | integer | not null, foreign key |
|  createdAt | date | not null |
|  updatedAt | date | not null |

* userId references **users** table
* spotId references **spots** table

## Reviews

| column name | data type | details
| ----------- | --------- | -------- |
|  id | integer | not null, primary key |
|  userId | integer | not null, foreign key |
|  spotId | integer | not null, foreign key |
|  reviewContent | text | not null |
|  createdAt | date | not null |
|  updatedAt | date | not null |

* userId references **users** table
* spotId references **spots** table