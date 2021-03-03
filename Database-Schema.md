Database Schema
Worldly uses a postgreSQL Relational Database
User
table
Column Name	Data Type	Details	Default	Nullable
id	serial	PK		false
firstName	varchar(50)		"" (empty string)	false
lastName	varchar(50)		"" (empty string)	false
username	varchar(30)	unique		false
email	varchar(255)	unique		false
phoneNumber	varchar(15)			false
biography	text(200)		"" (empty string)	false
isEmbassador	boolean		false	false
mileage	integer		0	false
hashedPassword	varchar(60)			false
associations
User hasMany Reviews via Reviews.userId
User hasMany Bookings via Bookings.userId
If User.isEmbassador = true

User hasMany events via Event.ownerId
Events
table
Column Name	Data Type	Details	Default	Nullable
id	serial	PK		false
ownerId	integer	FK		false
description	text			false
attendance	varchar(100)			false
location	point(long,lat)			false
cost	integer			false
created_at	timestamp		current_timestamp	false
updated_at	time stamp		current_timestamp	false
associations
Events hasMany Event_Offerings via Event_Offerings.eventId
ownerId references (belongs to) Users.id
Locations
table
Column Name	Data Type	Details	Default	Nullable
id	serial	PK		false
eventId	integer	FK		false
longitude	float			false
latitude	float			false
city	float			false
country	varchar(255)			false
Continent	integer			false
associations
Events hasMany Event_Offerings via Event_Offerings.eventId
ownerId references (belongs to) Users.id
PhotoGallery
table
Column Name	Data Type	Details	Default	Nullable
id	serial	PK		false
eventId	integer	FK		false
description	text			false
url	varchar(100)			false
associations
eventId references (belongs to) Event.id
Event_Offerings
table
Column Name	Data Type	Details	Default	Nullable
id	serial	PK		false
eventId	integer	FK		false
date	date			false
time	time with timezone			false
created_at	timestamp		current_timestamp	false
updated_at	time stamp		current_timestamp	false
associations
eventId references (belongs to) Events.id
Bookings
table
Column Name	Data Type	Details	Default	Nullable
id	serial	PK		false
userId	integer	FK		false
timeSlot	integer	FK		false
created_at	timestamp		current_timestamp	false
updated_at	time stamp		current_timestamp	false
associations
userId references (belongs to) Users.id
timeSlot references (belongs to) Event_Offerings.id
Reviews
table
Column Name	Data Type	Details	Default	Nullable
id	serial	PK		false
eventId	integer	FK		false
userId	integer	FK		false
rating	integer			false
comment	varchar(250)			false
created_at	timestamp		current_timestamp	false
updated_at	time stamp		current_timestamp	false
associations
userId references (belongs to) Users.id
eventId references (belongs to) Events.id
extra | type (event or embassador) | varchar(100) | |

Schema Diagram
