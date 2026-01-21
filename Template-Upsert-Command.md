This command (`sf smockit template upsert`) lets you easily add or update settings in a template file. At the `global level`, you can configure options such as namespaces to exclude, output formats, and the overall record count. At the `object level`, you can define the Salesforce sObject, the number of records to generate, which fields to exclude or include, how remaining fields are selected by default, and any related (child) sObjects.
 > If the object isn’t already in the template, the command will ask if you want to add it, making the process smooth and simple.

## How Does It Work?
The command reads an existing template JSON file, updates its configuration based on the provided flags, and save the changes. It supports both global and object-specific settings, ensuring flexibility for different data generation scenarios.
* **Flag Validation and File Loading:**
It checks if required flags like --templateName are provided and loads the template from data_gen/templates. If the file or folder is missing, it shows an error.
* **Scope Handling (Global or Object-specific):**
If --sObject is given, the command updates settings for that object; otherwise, it updates global settings. If the object doesn't exist, it asks for confirmation before adding it.
* **Input Parsing and Validation:**
It supports both single and multiple (comma-separated) inputs for fields like fieldsToExclude, fieldsToConsider, outputFormat and relatedSObjects.
* **Template Update:**
It updates either the specified object's settings or the global template settings, depending on the input.
*  **Save and Feedback:**
After updating, it saves the template and logs a success message with the file location.

## Using Upsert Command

**Prerequisites**
- A properly formatted template JSON file

**Command Execution Format:**

```bash
 sf smockit template upsert -t <templateFileName> [-s <sObject>] [-c <recordCount>] [-x <namespaceToExclude>] [-f <outputFormat>] [-e <fieldsToExclude>] [-i <fieldsToConsider>] [-p <pickLeftFields>] [-k <relatedSObjects>]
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
| --relatedSObjects      | -k    | No       | Specifies the child sObjects to be related to the current sObject     |

## Example :

In this example, the command uses the `account_creation.json` template to update Account configuration. it update the `count` value to 20, add `"phone"` to the list of fields to exclude, include `Name: ["Microsoft Corporation"]` in the fields to consider, update the value of pick left field, and add `contact` as a child.

**Before Executing the `upsert` command** - account_creation.json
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
      "account": {
        "count": 10,
        "fieldsToExclude": [
          "fax"
        ],
        "fieldsToConsider": {
          "industry": [
            "Technology"
          ]
        },
        "pickLeftFields": true
      }
    }
  ]
}
```
**Executing upsert Command**
```bash
sf smockit template upsert -t lead_creation.json -s account -c 20 -e phone -i "name: [Microsoft Corporation]" -p -k contact
```

**After executing the upsert command:** - lead_creation.json will get updated as shown below.

```Json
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
      "account": {
        "count": 20,
        "fieldsToExclude": [
          "fax",
          "phone"
        ],
        "fieldsToConsider": {
          "industry": [
            "Technology"
          ],
          "name": [
            "Microsoft Corporation"
          ]
        },
        "pickLeftFields": false,
        "relatedSObjects": [
          {
            "contact": {}
          }
        ]
      }
    }
  ]
}
```
## 📘 Read More
- To create template [Init Command](https://github.com/concretios/smock-it/wiki/Template-Init-Command )
