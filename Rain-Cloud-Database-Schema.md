

<a href="https://dbdiagram.io/d/6168b143940c4c4eec9654f5"><img src="https://i.ibb.co/TLRSH4q/Rain-Cloud.png" alt="Rain-Cloud" border="0"></a>

_Click on picture to go to dbdiagram page_


# Tables

# `users` 
| column name | data type | details |
|-|-|-|
|  id | integer | primary key, increment |
|  username | string | not null, unique |
|  hashedPassword | string | not null |
|  email | string | not null, unique |
|  profilePic | varchar |  |
|  createdAt | datetime | not null |
|  updatedAt | datetime | not null |


# `sounds`
 | column name | data type | details |
 |-|-|-|
 | id | integer | primary key, increment |
 | name | string | not null, unique |
 | content | text | not null |
 | userId | integer | not null, foreign key |
 | playlistId | integer | not null, foreign key |
 | file | varchar | not null, unique |
 | createdAt | datetime | not null |
 | updatedAt | datetime | not null |
 
* `userId` references `users` table
* `playlistId` references `playlists` table

# `playlists`
| column name | data type | details |
|-|-|-| 
|id | integer | primary key, not null |
| name | string | not null |
| content | text | not null |
| userId | integer | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* `userId` references `users` table

# `comments`
| column name | data type | details |
|-|-|-|  
|id | integer | primary key, not null |
| content | text | not null, unique |
| soundsId | integer | not null, foreign key |
| userId | integer | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* `userId` references `users` table
* `soundsId` references `sounds` table

# `stored` 
| column name | data type | details |
|-|-|-| 
|id| integer| primary key, not null |
|soundId | integer | not null, foreign key |
|playlistId | integer | not null, foreign key|

*`soundId` references `sounds` table
*`playlistId` references `playlists` table
