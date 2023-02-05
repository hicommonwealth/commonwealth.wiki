```
$(document).ready(function() {
  $("#createProposalForm").submit(function(event) {
    event.preventDefault();

    // Get form data
    const formData = {};
    $(this).serializeArray().forEach(field => {
      formData[field.name] = field.value;
    });

    // Prepare the calldata for the smart contract method(s)
    const calldata = prepareCalldata(formData);

    // Make an AJAX request to the createContract route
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