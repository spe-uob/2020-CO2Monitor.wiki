# Database 

1. [Buildings](#buildings)
2. [Rooms](#rooms)
3. [Devices](#devices)
4. [Data](#data)

***
# Buildings

| Syntax      | Data Type   | Description                |
| :---        | :---        |:---                        |
| ID          | Long        | Primary Key                |
| Name        | String      | Name of building           |

***
# Rooms

| Syntax      | Data Type   | Description                |
| :---        | :---        |:---                        |
| ID          | Long        | Primary Key                |
| Name        | String      | Name of building           |
| BuildingId  | Long        | Foreign key of building    |

***
# Devices

| Syntax      | Data Type   | Description                |
| :---        | :---        |:---                        |
| ID          | Long        | Primary Key[IOT ID]        |
| Description | String      | Description of Device      |
| RoomId      | Long        | Foreign key of Room        |

***
# Data

| Syntax      | Data Type   | Description                |
| :---        | :---        |:---                        |
| ID          | Long        | Primary Key                |
| Date        | Date        | Date and time of reading   |
| CO2         | Int         | CO2 reading                |
| DeviceId    | Long        | Foreign key of Device      |

***