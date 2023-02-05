```// Define interfaces for form fields and tx template
interface FormField {
  field_name: string;
  field_label?: string;
  field_type: string;
  field_value?: string;
  field_ref: string;
  formatter?: string;
}

interface TxTemplate {
  method: string;
  args: {
    target: string[];
    calldata: string[];
    values: (string | number)[][];
    description?: string;
  };
}

// Define the JSON schema
const schema = {
  type: "object",
  properties: {
    form_fields: {
      type: "array",
      items: {
        type: "object",
        properties: {
          field_name: { type: "string" },
          field_label: { type: "string" },
          field_type: { type: "string" },
          field_value: { type: "string" },
          field_ref: { type: "string" },
          formatter: { type: "string" },
        },
        required: ["field_name", "field_type", "field_ref"],
      },
    },
    tx_template: {
      type: "object",
      properties: {
        method: { type: "string" },
        args: {
          type: "object",
          properties: {
            target: {
              type: "array",
              items: { type: "string" },
            },
            calldata: {
              type: "array",
              items: { type: "string" },
            },
            values: {
              type: "array",
              items: {
                type: "array",
                items: { type: "string" },
              },
            },
            description: { type: "string" },
          },
          required: ["target", "calldata", "values"],
        },
      },
      required: ["method", "args"],
    },
  },
  required: ["form_fields", "tx_template"],
};

// Define a function to parse the JSON payload and validate against the schema
function parseTemplate(json: any): { formFields: FormField[]; txTemplate: TxTemplate } {
  const valid = validate(json, schema);
  if (!valid) {
    throw new Error("JSON payload is invalid");
  }

  const formFields = json.form_fields as FormField[];
  const txTemplate = json.tx_template as TxTemplate;

 
```