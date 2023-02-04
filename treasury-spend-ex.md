```{
  "form_fields": [
    {
      "field_name": "title",
      "field_type": "h1",
      "field_value": "Create a New Treasury Spend Proposal"
    },
		{
			"field_name": "name",
			"field_label": "Enter a name for your (beer related) proposal",
      "field_type": "input",
      "field_ref": "name-ref"
			"formatter": "string"
		},
    {
      "field_name": "description",
      "field_label": "Enter a short description for your proposal",
      "field_type": "input",
      "field_ref": "description-ref"
    },
    {
      "field_name": "divider",
      "field_type": "divider"
    },
    {
      "field_name": "subtitle",
      "field_type": "h2",
      "field_value": "Treasury Spend"
    },
    {
      "field_name": "address",
      "field_label": "Who's the recipient?",
      "field_type": "input",
      "field_ref": "address-ref",
      "formatter": "address"
    },
    {
      "field_name": "amount",
      "field_label": "How much are they getting for beer?",
      "field_type": "input",
      "field_ref": "amount-ref",
      "formatter": "token"
    }
  ],
  "tx_template": {
    "method": "propose", 
		"args" : { 
	    "target": ["0x0urdaotrez"],
			"calldata": ["sendTo"], // to, amount
			"values": [["$address-ref", "$amount-ref"]]
			"description": "$description-ref"
		}
	}
}```