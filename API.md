
# API Page

1. [Buildings](#buildings)
2. [Rooms](#rooms)
3. [Devices](#devices)
4. [Data](#data)

***
# Test Table

| Syntax      | Data Type   | Description   |
| :---        | :---        |:---           |
| Header      | String      | Here's this   |
| Paragraph   | Int         | And more      |


***
# Buildings

## Retrieve a List of Buildings
`/buildings`
| Syntax      | Data Type   | Description                |
| :---        | :---        |:---                        |
| ID          | Int         | Primary Key                |
| Name        | String      | Name of building           |
| Links       | Object      | links to self and children |

```json
[
  {
    "id": 0,
    "name": "MVB",
    "links": {
      "self": "http://foo/buildings/0",
      "children": "http://foo/buildings/0/rooms"
    }
  },
  {
    "id": 1,
    "name": "Queens",
    "links": {
      "self": "http://foo/buildings/1",
      "children": "http://foo/buildings/1/rooms"
    }
  }
]
```
## Get a Building
`/buildings/:id`

***
# Rooms

## Retrieve a List of Rooms
`/buildings/:id/rooms`
| Syntax      | Data Type   | Description                |
| :---        | :---        |:---                        |
| ID          | Int         | Primary Key                |
| Name        | String      | Name of room               |
| Links       | Object      | links to self and children |

```json
[
  {
    "id": 0,
    "name": "1.1",
    "links": {
      "self": "http://foo/buildings/:id/rooms/0",
      "children": "http://foo/buildings/:id/rooms/0/sensors"
    }
  },
  {
    "id": 1,
    "name": "2.3",
    "links": {
      "self": "http://foo/buildings/:id/rooms/1",
      "children": "http://foo/buildings/:id/rooms/1/sensors"
    }
  }
]
```
## Get a Room
`/buildings/:id/rooms/:id`

***
# Devices

## Retrieve a List of Devices
`/buildings/:id/rooms/:id/devices`
| Syntax      | Data Type   | Description                |
| :---        | :---        |:---                        |
| ID          | Int         | Primary Key                |
| Description | String      | Description of device      |
| Links       | Object      | links to self and children |

```json
[
  {  
  "id": 10,  
  "description": "Back of room a",  
  "links": {
      "self": "http://foo/buildings/:id/rooms/:id/devices/10",
      "children": "http://foo//buildings/:id/rooms/:id/devices/10/data"
    }  
  },  
  {  
    "id": 11,  
    "description": "Front of room b",  
    "links": {
      "self": "http://foo/buildings/:id/rooms/:id/devices/10",
      "children": "http://foo//buildings/:id/rooms/:id/devices/10/data"
    }  
  }
]
```
## Get a Device
`/buildings/:id/rooms/:id/devices/:id`

***
# Data

## Retrieve a List of Data
`/buildings/:id/rooms/:id/devices/:id/data`
| Syntax      | Data Type   | Description                |
| :---        | :---        |:---                        |
| ID          | Int         | Primary Key                |
| Date        | Date        | Date and time of reading   |
| CO2         | Float       | Amount of CO2              |

```json
[
  {
    "id": 0,
    "date": "2021-02-19T19:46:49.9080048",
    "co2": 31
  },
  {
    "id": 1,
    "date": "2021-02-19T19:41:49.9080048",
    "co2": 0
  }
]
```
## Get a Datum
`/buildings/:id/rooms/:id/devices/:id/data/??`
***