![](https://i.gyazo.com/951ef465655aa84c1028819688d57ee6.png)

***

# Tables

## Users
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| email | varchar(50) | not null, indexed, unique |
| first_name | varchar(50) | not null |
| last_name | varchar(50) | not null |
| image_url | varchar(100) |  |
| location | varchar(200) |  |
| hashedPassword | string | not null |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* ASSOCIATION

## Group Members
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| user_id| integer | foreign key, not null |
| group_id| integer | foreign key, not null |
*ASSOCIATION

## PLACEHOLDER
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| title | varchar(30) | not null, indexed |

## PLACEHOLDER
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| title | varchar(30) | not null, indexed |

## PLACEHOLDER
| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| title | varchar(30) | not null, indexed |