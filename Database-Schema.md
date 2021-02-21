![](https://i.gyazo.com/951ef465655aa84c1028819688d57ee6.png)

***

# Tables

## Users
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| username | varchar(30) | not null, indexed, unique |
| email | varchar(50) | not null, indexed, unique |
| firstName | varchar(50) | not null |
| lastName | varchar(50) | not null |
| websiteUrl | varchar(100) |  |
| avatarUrl | varchar(100) |  |
| hashedPassword | string | not null |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* ASSOCIATION

## PLACEHOLDER
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| title | varchar(30) | not null, indexed |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |


***

# Stretch Goal Tables
* PLACEHOLDER