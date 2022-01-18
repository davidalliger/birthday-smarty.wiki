# Database Schema
## Users
| name | data type | constraints |
|------|-----|---|
| id | serial | primary key |
| username | string | unique, not null |
| email | string | not null, unique |
| birthday | datetime | not null |
| hashedPassword | string | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |
## Buddies
| name | data type | constraints |
|------|-----|---|
| id | serial | primary key |
| userId | integer | not null, foreign key |
| birthday | datetime | not null |
| groupId | integer | not null, foreign key |
| gift | boolean |
| mute | boolean | 
| createdAt | datetime | not null |
| updatedAt | datetime | not null |
* userId references table Users
* groupId references table Groups 
## Groups
| name | data type | constraints |
|------|-----|---|
| id | serial | primary key |
| beforeNum | integer | not null |
| beforeUnitId | integer| not null, foreign key |
| frequencyNum | integer | not null |
| frequencyUnitId | integer| not null, foreign key |
| colorId | integer | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |
* beforeUnitId references table TimeUnits
* frequencyUnitId references table TimeUnits
* colorId references table Colors
## TimeUnits
| name | data type | constraints |
|------|-----|---|
| id | serial | primary key |
| name | string | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |
## Colors
| name | data type | constraints |
|------|-----|---|
| id | serial | primary key |
| name | string | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |