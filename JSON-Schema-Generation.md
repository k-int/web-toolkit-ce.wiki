JSON Schema for each Domain class is published at:
`/config/schema/{domainName}`
i.e. /config/schema/book
The generated config looks should look something like the below:
``` JSON
{
  "$schema": "http://json-schema.org/schema#",
  "id": "http://localhost:8080/config/schema/Book",
  "title": "Book",
  "type": "object",
  "properties": {
    "authors": {
      "$ref": "http://localhost:8080/config/schema/Author"
    },
    "id": {
      "type": "integer"
    },
    "publisher": {
      "anyOf": [
        {
          "$ref": "http://localhost:8080/config/schema/Publisher"
        },
        {
          "type": "null"
        }
      ]
    },
    "subTitle": {
      "type": "string",
      "minLength": 0
    },
    "title": {
      "type": "string",
      "maxLength": 10,
      "minLength": 1
    },
    "version": {
      "type": "integer"
    }
  }
}
```
By default related schemas are referenced by URL:
``` JSON
{
  "$ref": "http://localhost:8080/config/schema/Publisher"
}
```
If you wish to embed the related schemas, you can instead visit:
`/config/schema/embedded/{domainName}`
You will then see something that looks like the below:
``` JSON
{
  "$schema": "http://json-schema.org/schema#",
  "id": "http://localhost:8080/config/schema/embedded//Book",
  "title": "Book",
  "type": "object",
  "properties": {
    "authors": {
      "$ref": "#/references/Author"
    },
    "id": {
      "type": "integer"
    },
    "publisher": {
      "anyOf": [
        {
          "$ref": "#/references/Publisher"
        },
        {
          "type": "null"
        }
      ]
    },
    "subTitle": {
      "type": "string",
      "minLength": 0
    },
    "title": {
      "type": "string",
      "maxLength": 10,
      "minLength": 1
    },
    "version": {
      "type": "integer"
    }
  },
  "references": {
    "Author": {
      "type": "object",
      "properties": {
        "age": {
          "type": "integer",
          "minimum": 16
        },
        "firstName": {
          "type": "string",
          "minLength": 0
        },
        "id": {
          "type": "integer"
        },
        "middleNames": {
          "type": "string",
          "minLength": 0
        },
        "surname": {
          "type": "string",
          "minLength": 0
        },
        "version": {
          "type": "integer"
        },
        "works": {
          "type": "array",
          "items": {
            "$ref": "#/"
          }
        }
      }
    },
    "Publisher": {
      "type": "object",
      "properties": {
        "id": {
          "type": "integer"
        },
        "identifier": {
          "type": "string",
          "minLength": 0
        },
        "name": {
          "type": "string",
          "minLength": 0
        },
        "publishedWorks": {
          "type": "array",
          "items": {
            "$ref": "#/"
          }
        },
        "version": {
          "type": "integer"
        }
      }
    }
  }
}
```
