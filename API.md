
# API Page

1. [Building](#building)
2. [Room](#room)
3. [Sensor](#sensor)
4. [Reading](#reading)

***
# Building

| Syntax      | Data Type   | Description                |
| :---        | :---        |:---                        |
| ID          | Long        | Primary Key                |
| Name        | String      | Name of building           |
| Links       | Object      | links to self and children |

## GET:

### Retrieve a List of Buildings
`GET: url/api/v1/buildings/list`

```json
[
  {
    "id": 0,
    "name": "MVB",
    "links": {
      "self": "http://foo/api/v1/buildings/0",
      "children": "http://foo/api/v1/buildings/0/rooms"
    }
  },
  {
    "id": 1,
    "name": "Queens",
    "links": {
      "self": "http://foo/api/v1/buildings/1",
      "children": "http://foo/api/v1/buildings/1/rooms"
    }
  }
]
```
### Get a Building
`GET: url/api/v1/buildings/:id`

```json
{
    "id": 1,
    "links": {
        "self": "http://foo/api/v1/buildings/1",
        "child": "http://foo/api/v1/buildings/1/rooms"
    },
    "name": "MVB"
}
```

#### Show all kids
`/?kids=true`

will return the whole tree for the building including readings

## POST
Add a building

`curl -X POST url/api/v1/buildings -H 'Content-type:application/json' -d '{"name": "foo"}'`

returns the newly created building
`{"id":3,"links":{"self":"","child":""},"name":"testy"}`

## PUT
Edit a building

`$ curl -X PUT url/api/v1/buildings/1 -H 'Content-type:application/json' -d '{"name": "bar"}'`

returns the edited building
`{"id":3,"links":{"child":"","self":""},"name":"bar"}`

***
# Room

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
# Sensor

## Retrieve a List of Devices
`/buildings/:id/rooms/:id/sensors`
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
      "self": "http://foo/buildings/:id/rooms/:id/sensors/10",
      "children": "http://foo//buildings/:id/rooms/:id/sensors/10/data"
    }  
  },  
  {  
    "id": 11,  
    "description": "Front of room b",  
    "links": {
      "self": "http://foo/buildings/:id/rooms/:id/sensors/10",
      "children": "http://foo//buildings/:id/rooms/:id/sensors/10/data"
    }  
  }
]
```
## Get a Sensor
`/buildings/:id/rooms/:id/sensors/:id`

***
# Reading

## Retrieve a List of Readings
`/buildings/:id/rooms/:id/sensors/:id/readings`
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
## Get a Reading
`/buildings/:id/rooms/:id/sensors/:id/reading/??`
***