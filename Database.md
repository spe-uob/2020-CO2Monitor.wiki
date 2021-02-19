# Database 

1. [Buildings](#buildings)
2. [Rooms](#rooms)
3. [Devices](#devices)
4. [Data](#data)

***
# Buildings

| Syntax      | Data Type   | Description                |
| :---        | :---        |:---                        |
| ID          | Int         | Primary Key                |
| Name        | String      | Name of building           |

***
# Rooms

| Syntax      | Data Type   | Description                |
| :---        | :---        |:---                        |
| ID          | Int         | Primary Key                |
| Name        | String      | Name of building           |
| BuildingId  | Int         | Foreign key of building    |

***
# Devices

| Syntax      | Data Type   | Description                |
| :---        | :---        |:---                        |
| ID          | Int         | Primary Key                |
| iotId       | Int         | ID of IOT Device           |
| Description | String      | Description of Device      |
| RoomId      | Int         | Foreign key of Room        |

***
# Data

| Syntax      | Data Type   | Description                |
| :---        | :---        |:---                        |
| ID          | Int         | Primary Key                |
| Date        | Date        | Date and time of reading   |
| CO2         | Float       | CO2 reading                |
| DeviceId    | Int         | Foreign key of Device      |

***