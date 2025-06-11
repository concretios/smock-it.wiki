The validate command in the smock-it Salesforce plugin validates a data template JSON file before data generation. It checks that all referenced Salesforce objects (SObjects) and fields exist and are accessible in the target Salesforce org, preventing misconfigurations and runtime errors for a smoother process.


##  How Does It Work?


- **Reads the Template**: The command loads a specified JSON template file containing SObject and field configurations.
- **Connects to Salesforce**: It establishes a connection to the Salesforce org using a provided user alias.
- **Validates SObjects**: Checks if all SObjects listed in the template exist in the org.
- **Validates Fields**: For each SObject, it verifies that all specified fields (including those to consider or exclude) exist and are accessible.
- **Checks for Conflicts**: Ensures that the same field is not present in both fieldsToConsider and fieldsToExclude.
- **Reports Issues**: Warns or errors out if any SObjects or fields are invalid, missing, or misconfigured.
- **Success Message**: If everything is valid, it confirms successful validation.


##  Using Validate Command


 **Prerequisites**


-  Valid Salesforce org and user alias.
-  Properly formatted template JSON file.


 **Command Execution Format**
```bash
sf smockit template validate -t <yourTemplate.json> -a <orgAliasorusername>
```


## Flag Supported


| Flag         | Shorthand | Required | Description                                                                                 |
|--------------|-------|----------|---------------------------------------------------------------------------------------------|
| -- templateName| -t  |  Yes   | The name of the template JSON file to validate (with or without `.json` extension).         |
| -- alias or Username | -a  |  Yes   | The Salesforce org alias or username to use for validation.                                |


## Example :
To ensure the `case.json` data generation template is correctly configured, use the sf smockit template validate command. This command checks the provided template to ensure all referenced Salesforce objects and fields exist in the target org, preventing errors during data generation.


 **Before executing the validate command** - case.json


```json
{
  "namespaceToExclude": [],
  "outputFormat": [
    "json"
  ],
  "language": "en",
  "count": 2000,
  "sObjects": [
    {
      "Case": {
        "count": 2000,
        "pickLeftFields": true
      }
    }
  ]
}


```


To validate  the sObjects and fields of the case.json template, run:


**Executing validate command**


```bash
sf smockit template validate -t case.json -a test-z1z3nrh9wmws@example.com
```


 **After executing the command** 


 ![Generated Output](https://i.imgur.com/Pu8RA2C.png )






## 📘 Read More


 * [To create template (Template Init Command)](https://github.com/concretios/smock-it/wiki/Template-Init-Command)


 * [To generate test data (Data Generate Command)](https://github.com/concretios/smock-it/wiki/Data-Generate-Command)





