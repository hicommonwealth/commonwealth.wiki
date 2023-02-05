```{
  "$schema": "https://json-schema.org/draft/2019-09/schema",
  "type": "object",
  "definitions": {
    "template": {
      "type": "object",
      "properties": {
        "field_name": {
          "type": "string"
        },
        "field_label": {
          "type": "string",
          "optional": true
        },
        "field_type": {
          "type": "string",
          "enum": [
            "input",
            "divider",
            "h1",
            "h2"
          ]
        },
        "field_ref": {
          "type": "string",
          "optional": true
        },
        "field_value": {
          "type": "string",
          "optional": true
        },
        "formatter": {
          "type": "string",
          "optional": true,
          "enum": [
            "string",
            "address",
            "token"
          ]
        }
      },
      "required": [
        "field_name",
        "field_type",
      ]
    }
  },
  "properties": {
    "form_fields": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/template"
      }
    },
    "tx_template": {
      "type": "object",
      "properties": {
        "method": {
          "type": "string"
        },
        "args": {
          "type": "object",
          "properties": {
            "target": {
              "type": "array",
              "items": {
                "type": "string"
              }
            },
            "calldata": {
              "type": "array",
              "items": {
                "type": "string"
              }
            },
            "values": {
              "type": "array",
              "items": {
                "type": "array",
                "items": {
                  "type": "string"
                }
              }
            },
            "description": {
              "type": "string",
              "optional": true
            }
          },
          "required": [
            "target",
            "calldata",
            "values"
          ]
        }
      },
      "required": [
        "method",
        "args"
      ]
    }
  },
  "required": [
    "form_fields",
    "tx_template"
  ]
}
```