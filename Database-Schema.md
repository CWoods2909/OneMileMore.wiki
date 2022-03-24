
![image](https://user-images.githubusercontent.com/83300311/158428988-7766068c-7d97-4cbc-8cd0-56d36ee80a49.png)


# Users
| column name    | data type      |  details         |
|----------------|----------------|------------------|
| id             | integer        | not null, PK     |
| username       | string(50)     | not null, unique |
| email          | string(100)    | not null, unique |
| hashed_password | binary string  | not null         |
| createdAt      | datetime       | not null         |
| updatedAt      | datetime       | not null         |


# Events
|column name| data type | details|
|-----------|-----------|---------|
|id |integer| not null, PK|
| userId | integer | not null, FK(user) |
| eventName | string(100)| not null, unique|
|location | string(100)| not null|
|length | integer | not null|
|date| dateTime | not null|
| time | string | not null |
|description | text | not null|
| createdAt | Date | not null |
| updatedAt | dateTime | not null |  

# Comments
| column name | data type |  details               |
|-------------|-----------|------------------------|
| id | integer | not null, PK |
| body | text | not null |
| userId | integer | not null, FK(user) |
| eventId | integer | not null, FK(event)|
| createdAt | dateTime | not null |
| updatedAt | dateTime | not null |  

# Attending 
| column name | data type |  details               |
|-------------|-----------|------------------------|
| userId | integer | not null, PK, FK(user) |
| eventId | integer | not null, PK, FK(event) |
| createdAt | dateTime | not null |
| updatedAt | dateTime | not null |  



