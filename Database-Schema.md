# Schema of the PostgresQL database, which consists of 7 tables storing information on users, movies, and the interactions between them.

## Tables in Database

### Users
|  column name | data type  | details   | 
|---|---|---|
| id | integer  | not null, primary key  | 
| username  | varchar(30)  | not null, unique |   
| firstName  | varchar(50)   | not null   | 
| lastName | varchar(50)  |  not null  | 
| email  | varchar(250)  |  not null, unique  |   
| phone  | varchar(20)  |  not null  |   
| password  | varchar(60) | not null   |   
* indexes on email and username


### Homes
|  column name | data type  | details   | 
|---|---|---|
| id | integer  | not null, primary key  | 
|  street | varchar(100)  | not null |
|  city | varchar(100)  | not null |
|  state | varchar(2)  |  not null |
|  zipcode | varchar(10)  | not null |
|  userId | integer | not null |
| photoUrl | varchar(255) |  not null |
|  sqft | integer  | not null |
|  beds | integer  |  not null |
|  baths | integer  | not null |
|  yearBuilt | integer | not null |
* foreignKey userId references Users.id

### Bookings
|  column name | data type  | details   | 
|---|---|---|
| id | integer  | not null, primary key  | 
|  date | date |  not null |
|  title |  varchar(255) |  not null |
|  description | text |   |
|  intervalDays |  integer |  not null |
|  homeId | integer |  not null |
|  eventId |  integer |  not null |
* foreignKey homeId references Homes.id
* foreignKey eventId references Events.id

### Events
|  column name | data type  | details   | 
|---|---|---|
| id | integer  | not null, primary key  | 
| title | varchar(255)  | not null  |
| description | text  |  |
|  intervalDays |  integer |  not null |
| imageUrl | varchar(255) |  not null |


### Categories
|  column name | data type  | details   | 
|---|---|---|
| id | integer  | not null, primary key  | 
|  type | varchar(50)  | not null |
| iconClass | varchar(20) |  not null |

### Events_Categories
|  column name | data type  | details   | 
|---|---|---|
| id | integer  | not null, primary key  | 
| eventId | integer |  not null |
| categoryId | integer |  not null |
* foreignKey eventId references Events.id
* foreignKey categoryId references Categories.id

## Schema Diagram
![](https://github.com/amandahinton/homeslice/blob/main/design/database/database_schema.png)