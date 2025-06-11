This command (`sf smockit template upsert`) lets you easily add or update settings in a template file. You can choose things like the Salesforce object, how many records to include, which fields to exclude, which ones to include, and which to pick as default.  
 > If the object isn’t already in the template, the command will ask if you want to add it, making the process smooth and simple.

## How Does It Work?
The command reads an existing template JSON file, updates its configuration based on the provided flags, and save the changes. It supports both global and object-specific settings, ensuring flexibility for different data generation scenarios.
* **Flag Validation and File Loading:**
It checks if required flags like --templateName are provided and loads the template from data_gen/templates. If the file or folder is missing, it shows an error.
* **Scope Handling (Global or Object-specific):**
If --sObject is given, the command updates settings for that object; otherwise, it updates global settings. If the object doesn't exist, it asks for confirmation before adding it.
* **Input Parsing and Validation:**
It supports both single and multiple (comma-separated) inputs for fields like fieldsToExclude, fieldsToConsider and outputFormat.
* **Template Update:**
It updates either the specified object's settings or the global template settings, depending on the input.
*  **Save and Feedback:**
After updating, it saves the template and logs a success message with the file location.

## Using Upsert Command

**Prerequisites**
- A properly formatted template JSON file

**Command Execution Format:**

```bash
 sf smockit template upsert -t <templateFileName> [-s <sObject>] [-c <recordCount>] [-x <namespaceToExclude>] [-f <outputFormat>] [-e <fieldsToExclude>] [-i <fieldsToConsider>] [-p <pickLeftFields>]
```
> Note: Parameters in square brackets [ ] are optional.
## Flag Supported

| Flag                  | Shorthand | Required | Description                                        |
|-----------------------|-------|----------|----------------------------------------------------|
| --sObject             | -s    | No       | Salesforce object name that needs to be configured |
| --templateName        | -t    | Yes      | Name of the template JSON file                    |
| --count               | -c    | No       | Number of records to generate                     |
| --namespaceToExclude  | -x    | No       | Namespaces to exclude during the generation       |
| --outputFormat        | -f    | No       | Format for the generated data output              |
| --fieldsToExclude     | -e    | No       | Fields that should be excluded from the generation |
| --fieldsToConsider    | -i    | No       | Fields to specifically include or configure       |
| --pickleftfields      | -p    | No       | Remaining fields to either include or exclude     |

## Example :

In this example, using the `lead_creation.json` template, we update the `count` value to 20, add `"email"` to the list of fields to exclude, include `lastName: ["sanyam"]` in the fields to consider, and update the value of pick left field.  

**Before Executing the `upsert` command** - lead_creation.json
```json
{
  "namespaceToExclude": [
    "testgen"
  ],
  "outputFormat": [
    "di",
    "csv"
  ],
  "count": 100,
  "sObjects": [
    {
      "lead": {
        "count": 10,
        "fieldsToExclude": [
          "fax"
        ],
        "fieldsToConsider": {
          "company": []
        },
        "pickLeftFields": true
      }
    }
  ]
}
```
**Executing upsert Command**
```bash
sf smockit template upsert -t lead_creation.json -f json -s lead -c 20 -e email -i "lastName: [sanyam]" -p
```

**After executing the upsert command:** - lead_creation.json will get updated as shown below.

```Json
{
  "namespaceToExclude": [
    "testgen"
  ],
  "outputFormat": [
    "di",
    "csv",
    "json"
  ],
  "count": 100,
  "sObjects": [
    {
      "lead": {
        "count": 20,
        "fieldsToExclude": [
          "fax",
          "email"
        ],
        "fieldsToConsider": {
          "company": [],
          "lastname": [
            "sanyam"
          ]
        },
        "pickLeftFields": false
      }
    }
  ]
}
```
## 📘 Read More
- To create template [Init Command](https://github.com/concretios/smock-it/wiki/Template-Init-Command )
