This command (`sf smockit template init`) is used to create a template for generating test data. It asks you a set of questions to help customize the template based on your test data requirements. Once the questions are answered, a JSON template is generated, and folders are created where the template will be saved.
The template includes questions related to the objects and fields you want to include, exclude, or keep as default (with pre-defined values).


## How Does It Work?
* **Creates Folder Structure:**
It creates a `data_gen` folder in the current directory, along with `output` and `templates` subfolders. If any of these folders already exist, their creation is skipped.
* **Interactive Setup:**
It walks you through a series of questions to configure the template. It ask questions like template name, excluded namespaces, output formats (CSV, JSON, or DI), record counts, sObjects and fields.
* **Object-Level Customization:**
You can select which Salesforce objects to generate data for and can customize settings like fields, and record count per object.
*  **Validation(optional):**
Once the template setup is complete, it saves the config to a JSON file. You can optionally validate it against a Salesforce org to ensure everything matches your metadata.
* **Confirmation:**
After saving, it shows a success message and the location of the template file.


## Using Init Command
**Prerequisites**
- Smock-it is installed.  

**Command Execution Format**
```bash
sf smockit template init
```
> After running this command, it asks a series of setup questions to help customize the template.

## Flag Supported


| Flag            |Shorthand   | Required | Description                                          |
|------------------|--|---|---------------------------------------------------|
| `--default`       | `-`| No|Creates a template with predefined configuration.                  |


## Example :
In this example, we create a default template called `default_data_template.json`, which defines the structure for generating `Account`, `Contact`, and `Lead` records, with customizations for the `Lead` object such as generating 5 records, excluding `fax` and `website`, and including specific values for `email` and `phone`.


**Executing default init Command**
```bash
sf smockit template init --default
```
**After executing the default init command:** - default_data_template.json will be created at `data_gen > templates`
```json
{
  "namespaceToExclude": [],
  "outputFormat": ["csv", "json"],
  "count": 1,
  "sObjects": [
    {"account": {}},
    {"contact": {}},
    {
      "lead": {
        "count": 5,
        "fieldsToExclude": ["fax", "website"],
        "fieldsToConsider": {
          "email": ["smockit@gmail.com"],
          "phone": ["9090909090","6788899990"]
        },
        "pickLeftFields": true
      }
    }
  ]
}
   
```
For the complete question guide, refer to  [Init Questionnaire Guide](https://github.com/concretios/smock-it/wiki/).


## 📘 Read More


* [Init Questionnaire Guide](https://github.com/concretios/smock-it/wiki/Template-Init-Questionnaire).
* [Common Template Use Cases](https://github.com/concretios/smock-it/wiki/Common-Template-Use-Cases).
* [Data Generate](https://github.com/concretios/smock-it/wiki/Data-Generate-Command).



