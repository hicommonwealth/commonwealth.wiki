```
// Just a stub / mock handler for the create proposal form handler 

// do we want to use document ready for this? 
$(document).ready(function() {
  $("#createProposalForm").submit(function(event) {
    event.preventDefault();

// or handle it in a function? (preferred, tbh) 
async function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
  event.preventDefault();

  const form = event.currentTarget;

  const formData = new FormData(form);
  const name = formData.get("name-ref");
  const description = formData.get("description-ref");
  const address = formData.get("address-ref");
  const amount = formData.get("amount-ref");

  const txTemplate = JSON.parse(formData.get("tx_template") as string);
  const method = txTemplate.method;
  const args = txTemplate.args;
  args.values[0][0] = address;
  args.values[0][1] = amount;
  args.description = description;

    // Get form data
    const formData = {};
    $(this).serializeArray().forEach(field => {
      formData[field.name] = field.value;
    });

    // Prepare the calldata for the smart contract method(s)
    const calldata = prepareCalldata(formData);

  try {
    // Call the smart contract method with the updated arguments
    const response = await contract.methods[method](args).send();
    console.log("Transaction successful:", response);
  } catch (error) {
    console.error("Transaction failed:", error);
  }
}

    // We don't make an AJAX request to the createContract route
    $.ajax({
      type: "POST",
      url: "/createContract",
      data: JSON.stringify(calldata),
      contentType: "application/json; charset=utf-8",
      dataType: "json",
      success: function(response) {
        console.log("Success:", response);
      },
      error: function(xhr, status, error) {
        console.error("Error:", error);
      }
    });
  });

  function prepareCalldata(formData) {
    // Prepare the calldata for txTemplate method(s) here
    // This takes the contracts and methods that Ivy has defined in the create new proposal form and after validating the form, marshalls the values together to be able to create a new proposal contract on chain. 

    return calldata;
  }
});
```