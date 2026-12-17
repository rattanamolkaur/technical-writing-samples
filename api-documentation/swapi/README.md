# Star Wars API Documentation

[Original reviewed assignment (PDF)](Star_Wars_API_Documentation_Reviewed.pdf)

## API Overview

The Star Wars API (SWAPI) provides information about people, films, starships, vehicles, species, and planets in the
Star Wars universe.
You can use these APIs to display Star Wars information in your applications.
The People resource helps retrieving details about a specific character. Character details include name, birth year,
physical characteristics, and links to related resources.

### Base URL

https://swapi.py4e.com/api/

### Authentication

SWAPI is a public API, hence no authentication or API key is required to retrieve data.

### Request and response format

You can send requests over HTTPS. Responses use JSON by default.

### Getting started

In Postman, create a GET request and enter https://swapi.py4e.com/api/people/1/. On the Authorization tab,
select No Auth, then select Send. A successful request returns 200 OK and the character details.

### Rate limits

The Star Wars API allows up to 10,000 requests per day per IP address.

## People resource

People resource represents a character in the Star Wars universe, including their name, physical characteristics,
home planet, and more.

### API methods

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/people/` | Retrieve a list of people. |
| GET | `/people/{id}/` | Retrieve information of a specific person by ID. |

## API Reference - Get all people
### Introduction

Retrieves a list of people and their information from the People resource.

### Method

GET

### Base URL

https://swapi.py4e.com/api/

### Request URL

https://swapi.py4e.com/api/people/

### Example URL

https://swapi.py4e.com/api/people/

### Response / Example JSON

```json
{
  "count": 87,
  "next": "https://swapi.py4e.com/api/people/?page=2",
  "previous": null,
  "results": [
    {
      "name": "Luke Skywalker",
      "height": "172",
      "mass": "77",
      "hair_color": "blond",
      "skin_color": "fair",
      "eye_color": "blue",
      "birth_year": "19BBY",
      "gender": "male",
      "homeworld": "https://swapi.py4e.com/api/planets/1/",
      "films": [
        "https://swapi.py4e.com/api/films/1/",
        "https://swapi.py4e.com/api/films/2/",
        "https://swapi.py4e.com/api/films/3/",
        "https://swapi.py4e.com/api/films/6/",
        "https://swapi.py4e.com/api/films/7/"
      ],
      "species": [
        "https://swapi.py4e.com/api/species/1/"
      ],
      "vehicles": [
        "https://swapi.py4e.com/api/vehicles/14/",
        "https://swapi.py4e.com/api/vehicles/30/"
      ],
      "starships": [
        "https://swapi.py4e.com/api/starships/12/",
        "https://swapi.py4e.com/api/starships/22/"
      ],
      "created": "2014-12-09T13:50:51.644000Z",
      "edited": "2014-12-20T21:17:56.891000Z",
      "url": "https://swapi.py4e.com/api/people/1/"
    },
    {
      "name": "Leia Organa",
      "height": "150",
      "mass": "49",
      "hair_color": "brown",
      "skin_color": "light",
      "eye_color": "brown",
      "birth_year": "19BBY",
      "gender": "female",
      "homeworld": "https://swapi.py4e.com/api/planets/2/",
      "films": [
        "https://swapi.py4e.com/api/films/1/",
        "https://swapi.py4e.com/api/films/2/",
        "https://swapi.py4e.com/api/films/3/",
        "https://swapi.py4e.com/api/films/6/",
        "https://swapi.py4e.com/api/films/7/"
      ],
      "species": [
        "https://swapi.py4e.com/api/species/1/"
      ],
      "vehicles": [
        "https://swapi.py4e.com/api/vehicles/30/"
      ],
      "starships": [],
      "created": "2014-12-10T15:20:09.791000Z",
      "edited": "2014-12-20T21:17:50.315000Z",
      "url": "https://swapi.py4e.com/api/people/5/"
    },
    {
      "name": "Owen Lars",
      "height": "178",
      "mass": "120",
      "hair_color": "brown, grey",
      "skin_color": "light",
      "eye_color": "blue",
      "birth_year": "52BBY",
      "gender": "male",
      "homeworld": "https://swapi.py4e.com/api/planets/1/",
      "films": [
        "https://swapi.py4e.com/api/films/1/",
        "https://swapi.py4e.com/api/films/5/",
        "https://swapi.py4e.com/api/films/6/"
      ],
      "species": [
        "https://swapi.py4e.com/api/species/1/"
      ],
      "vehicles": [],
      "starships": [],
      "created": "2014-12-10T15:52:14.024000Z",
      "edited": "2014-12-20T21:17:50.317000Z",
      "url": "https://swapi.py4e.com/api/people/6/"
    }
  ]
}
```

### Response parameter table

| Parameter | Child Parameter | Required/Optional | Data Type | Description of the parameters |
|---|---|---|---|---|
| count |  | Required | Int64 | Total number of people across all pages. Example: 87. |
| next |  | Optional | String or null | URL of the next page. Example: https://swapi.py4e.com/api/people/?page=2. |
| previous |  | Optional | String or null | URL of the previous page. Example: Null. |
| results | name | Required | String | Name of the person or character. Example: Luke Skywalker. |
|  | height | Optional | Int64 | Height in centimetres. Example: 172. |
|  | Mass | Optional | Int64 | Weight in kilograms. Example: 77. |
|  | hair_color | Optional | String | Hair color of the charater. Example: blond. |
|  | skin_color | Optional | String | Skin color of the character. Example: fair. |
|  | eye_color | Optional | String | Eye color of the character. Example: blue. |
|  | birth_year |  | String | Birth year of the character. BBY means Before the Battle of Yavin and ABY means After the Battle of Yavin. Example: 19BBY. |
|  | gender | Required | String | Gender of the character. Example: male. |
|  | homeworld | Required | String | URL of the planet the character was born on or inhabits. Example: https://swapi.py4e.com/api/planets/1/. |
|  | films | Optional | Array of strings | URLs of films featuring the character. Example: https://swapi.py4e.com/api/films/1/. |
|  | species | Required | Array of strings | URLs of species the character belongs to. Example: https://swapi.py4e.com/api/species/1/. |
|  | vehicles | Optional | Array of strings | URLs of vehicles the character has piloted. Example: https://swapi.py4e.com/api/vehicles/14/. |
|  | starships | Optional | Array of strings | URLs of starships the character has piloted. Example: https://swapi.py4e.com/api/starships/12/. |
|  | created | Required | String | Resource creation timestamp in ISO 8601 format. Example: 2014-12-09T13:50:51.644000Z. |
|  | edited | Required | String | Last update timestamp in ISO 8601 format. Example: 2014-12-20T21:17:56.891000Z. |
|  | Url | Required | String | URL of the person resource. Example: https://swapi.py4e.com/api/people/1/. |

### Postman test screenshot

GET - Retrieve star wars character information from people resource | Result: 200 OK

![Postman GET people response showing 200 OK](images/get-all-people.jpg)

## API Reference - Get a specific character
### Introduction

Retrieves a specific Star Wars character details based on their id.

### Method

GET

### Base URL

https://swapi.py4e.com/api/

### Request URL

https://swapi.py4e.com/api/people/:id/

### Example URL

https://swapi.py4e.com/api/people/1/

### Response / Example JSON

```json
{
  "name": "Luke Skywalker",
  "height": "172",
  "mass": "77",
  "hair_color": "blond",
  "skin_color": "fair",
  "eye_color": "blue",
  "birth_year": "19BBY",
  "gender": "male",
  "homeworld": "https://swapi.py4e.com/api/planets/1/",
  "films": [
    "https://swapi.py4e.com/api/films/1/",
    "https://swapi.py4e.com/api/films/2/",
    "https://swapi.py4e.com/api/films/3/",
    "https://swapi.py4e.com/api/films/6/",
    "https://swapi.py4e.com/api/films/7/"
  ],
  "species": [
    "https://swapi.py4e.com/api/species/1/"
  ],
  "vehicles": [
    "https://swapi.py4e.com/api/vehicles/14/",
    "https://swapi.py4e.com/api/vehicles/30/"
  ],
  "starships": [
    "https://swapi.py4e.com/api/starships/12/",
    "https://swapi.py4e.com/api/starships/22/"
  ],
  "created": "2014-12-09T13:50:51.644000Z",
  "edited": "2014-12-20T21:17:56.891000Z",
  "url": "https://swapi.py4e.com/api/people/1/"
}
```

### Response parameter table

| Parameter | Required/Optional | Data Type | Description of the parameters |
|---|---|---|---|
| name | Required | String | Name of the person or character. Example: Luke Skywalker. |
| height | Optional | Int64 | Height in centimetres. Example: 172. |
| Mass | Optional | Int64 | Weight in kilograms. Example: 77. |
| hair_color | Optional | String | Hair color of the charater. Example: blond. |
| skin_color | Optional | String | Skin color of the character. Example: fair. |
| eye_color | Optional | String | Eye color of the character. Example: blue. |
| birth_year |  | String | Birth year of the character. BBY means Before the Battle of Yavin and ABY means After the Battle of Yavin. Example: 19BBY. |
| gender | Required | String | Gender of the character. Example: male. |
| homeworld | Required | String | URL of the planet the character was born on or inhabits. Example: https://swapi.py4e.com/api/planets/1/. |
| films | Optional | Array of strings | URLs of films featuring the character. Example: https://swapi.py4e.com/api/films/1/. |
| species | Required | Array of strings | URLs of species the character belongs to. Example: https://swapi.py4e.com/api/species/1/. |
| vehicles | Optional | Array of strings | URLs of vehicles the character has piloted. Example: https://swapi.py4e.com/api/vehicles/14/. |
| starships | Optional | Array of strings | URLs of starships the character has piloted. Example: https://swapi.py4e.com/api/starships/12/. |
| created | Required | String | Resource creation timestamp in ISO 8601 format. Example: 2014-12-09T13:50:51.644000Z. |
| edited | Required | String | Last update timestamp in ISO 8601 format. Example: 2014-12-20T21:17:56.891000Z. |
| Url | Required | String | URL of the person resource. Example: https://swapi.py4e.com/api/people/1/. |

### Postman test screenshot

GET - Find details of character 1 | Result: 200 OK

![Postman GET person response showing 200 OK](images/get-specific-character.jpg)
