# API Page

1. [Buildings](#buildings)
2. [Rooms](#rooms)
3. [Devices](#devices)
4. [Data](#data)

***
# Test Table

| Syntax      | Data Type   | Description   |
| :---        |    :----:   |          ---: |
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
      "children": "http://foo/buildings/0/children"
    },
  },
  {
    "id": 1,
    "name": "Queens",
    "links": {
      "self": "http://foo/buildings/1",
      "children": "http://foo/buildings/1/rooms"
    },
  }
]
```
## Get a Building
`/buildings/:id`

***
# Rooms

***
# Devices

***
# Data





