## Users

| column name | data type | details
| ----------- | --------- | -------- |
|  id | int | not null, primary key
|  username | string | not null, unique
|  email | string | not null, unique
|  hashedPassword | binary | not null
|  createdAt | timestamp | not null
|  updatedAt | timestamp | not null