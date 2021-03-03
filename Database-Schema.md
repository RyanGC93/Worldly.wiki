<div class='title'>Database Schema</div>
<div class='sub-title'>Worldly uses a postgreSQL Relational Database</div>

<div class='spacer'> </div>

<div class='container'>

# `User` 

<div class='header'>table</div>

|  Column Name                    | Data Type            | Details              | Default              | Nullable             |
| ------------------------------- | -------------------- |--------------------  |--------------------  |--------------------  |
| **id**                          | serial               | **PK**               |                      | false                | 
| firstName                       | varchar(50)          |                      | "" (empty string)    | false                | 
| lastName                        | varchar(50)          |                      | "" (empty string)    | false                | 
| username                        | varchar(30)          | unique               |                      | false                | 
| email                           | varchar(255)         | unique               |                      | false                |  
| phoneNumber                     | varchar(15)          |                      |                      | false                |  
| biography                       | text(200)            |                      | "" (empty string)    | false                | 
| isEmbassador                    | boolean              |                      | false                | false                |                    
| mileage                         | integer              |                      | 0                    | false                | 
| hashedPassword                  | varchar(60)          |                      |                      | false                | 

<div class='header'>associations</div>

- `User` hasMany `Reviews` via `Reviews.userId`
- `User` hasMany `Bookings` via `Bookings.userId`

**If User.isEmbassador = true**
- `User` hasMany `events` via `Event.ownerId`
</div>
<div class='spacer'> </div>






<div class='container'>

# `Events`
<div class='header'>table</div>

| Column Name                     | Data Type            | Details              | Default              | Nullable             |
| ------------------------------- | -------------------- | -------------------- |--------------------  |--------------------  |
| **id**                          | **serial**           | **PK**               |                      | false                | 
| ownerId                         | integer              | **FK**               |                      | false                |
| description                     | text                 |                      |                      | false                |
| attendance                      | varchar(100)         |                      |                      | false                |
| location                        | point(long,lat)      |                      |                      | false                |
| cost                            | integer              |                      |                      | false                |
| created_at                      | timestamp            |                      |  current_timestamp   | false                |
| updated_at                      | time stamp           |                      |  current_timestamp   | false                |

<div class='header'>associations</div>

- `Events` hasMany `Event_Offerings` via `Event_Offerings.eventId`
- `ownerId` references (belongs to) `Users.id`
</div>
<div class='spacer'> </div>


<div class='container'>

# `Locations`
<div class='header'>table</div>

| Column Name                     | Data Type            | Details              | Default              | Nullable             |
| ------------------------------- | -------------------- | -------------------- |--------------------  |--------------------  |
| **id**                          | **serial**           | **PK**               |                      | false                | 
| eventId                         | integer              | **FK**               |                      | false                |
| longitude                       | float                |                      |                      | false                |
| latitude                        | float         |                      |                      | false                |
| city                           | float         |                      |                      | false                |
| country                         | varchar(255)      |                      |                      | false                |
| Continent                       | integer              |                      |                      | false                |


<div class='header'>associations</div>

- `Events` hasMany `Event_Offerings` via `Event_Offerings.eventId`
- `ownerId` references (belongs to) `Users.id`
</div>
<div class='spacer'> </div>

# `PhotoGallery`
<div class='header'>table</div>

| Column Name                     | Data Type            | Details              | Default              | Nullable             |
| ------------------------------- | -------------------- | -------------------- |--------------------  |--------------------  |
| **id**                          | **serial**           | **PK**               |                      | false                | 
| eventId                         | integer              | **FK**               |                      | false                |
| description                     | text                 |                      |                      | false                |
| url                             | varchar(100)         |                      |                      | false                |

<div class='header'>associations</div>


- `eventId` references (belongs to) `Event.id`
</div>
<div class='spacer'> </div>


<div class='container'>

# `Event_Offerings`
<div class='header'>table</div>

| Column Name                     | Data Type            | Details              | Default              | Nullable             |
| ------------------------------- | -------------------- | -------------------- |--------------------  |--------------------  |
| **id**                          | **serial**           | **PK**               |                      | false                |   
| eventId                         | integer              | **FK**               |                      | false                | 
| date                            | date                 |                      |                      | false                | 
| time                            | time with timezone   |                      |                      | false                | 
| created_at                      | timestamp            |                      |  current_timestamp   | false                |
| updated_at                      | time stamp           |                      |  current_timestamp   | false                |

<div class='header'>associations</div>

- `eventId` references (belongs to) `Events.id`
</div>
<div class='spacer'> </div>




<div class='container'>

# `Bookings`
<div class='header'>table</div>

| Column Name                     | Data Type            | Details              | Default              | Nullable             |
| ------------------------------- | -------------------- | -------------------- |--------------------  |--------------------  |
| **id**                          | **serial**           | **PK**               |                      | false                |  
| userId                          | integer              | **FK**               |                      | false                |
| timeSlot                        | integer              | **FK**               |                      | false                |
| created_at                      | timestamp            |                      |  current_timestamp   | false                |
| updated_at                      | time stamp           |                      |  current_timestamp   | false                |

<div class='header'>associations</div>

- `userId` references (belongs to) `Users.id`
- `timeSlot` references (belongs to) `Event_Offerings.id`
</div>
<div class='spacer'> </div>






<div class='container'>

# `Reviews`
<div class='header'>table</div>

| Column Name                     | Data Type            | Details              | Default              | Nullable             |
| ------------------------------- | -------------------- | -------------------- |--------------------  |--------------------  |
| **id**                          | **serial**           | **PK**               |                      | false                |   
| eventId                         | integer              | **FK**               |                      | false                | 
| userId                          | integer              | **FK**               |                      | false                | 
| rating                          | integer              |                      |                      | false                | 
| comment                         | varchar(250)         |                      |                      | false                | 
| created_at                      | timestamp            |                      |  current_timestamp   | false                |
| updated_at                      | time stamp           |                      |  current_timestamp   | false                |

<div class='header'>associations</div>

- `userId` references (belongs to) `Users.id`
- `eventId` references (belongs to) `Events.id`

extra
| type (event or embassador)      | varchar(100)         |             |
</div>
<div class='spacer'> </div>







## Schema Diagram
![](https://i.imgur.com/uYFvgyl.png)



