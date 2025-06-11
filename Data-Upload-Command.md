The data upload command is designed to automate the process of uploading data into multiple Salesforce orgs using either JSON or CSV files. This command ensures that all required fields, including references and picklists, are correctly populated, and handles parent-child relationships by creating necessary parent records if they do not exist

## How Does It Work?
The upload command reads a JSON or CSV file containing records for a specified Salesforce object (sObject), validates and enhances the data, and inserts the records into one or multiple Salesforce orgs. It automatically handles references, picklists, and parent record dependencies, and saves the created record IDs for future use.

* **File Validation:**
The command checks the provided file (via the -u or --uploadFile flag) for correct format and existence. Only .json and .csv files are supported.
* **Salesforce Connection:**
Establishes a connection to the Salesforce org using the provided alias or username (-a or --alias).
* **Metadata Fetching:**
Retrieves metadata for the target sObject to identify required fields, references, and picklists.
* **Parent Record Handling:**
For reference fields, the command checks if parent records exist. If not, it creates them recursively up to a safe depth.
* **Record Insertion:**
Inserts the processed records into Salesforce. If any records fail to insert, an error is thrown.
* **Result Saving:**
Saves the IDs of successfully created records to a JSON file in the output directory for tracking and future use.


## Using Upload Command

 **Prerequisites**

- It is mandatory to have a JSON or CSV file in the `data_gen > output` folder.
- All fields in the JSON must exist in the target org.
- Extra fields in the target org (not in JSON) are fine if they are not required.
- If a required field is missing from the JSON, the operation should fail.
- If the JSON includes a field not present in the target org, the operation should fail.

**Command Execution Format:**
```bash
sf smockit data upload -u <fileName> -s <sObject> -a <orgAliasOrUserName>
```

## Flags Supported
| Flag         | Shorthand | Required | Description                                                                                 |
|--------------|-------|----------|---------------------------------------------------------------------------------------------|
| `uploadFile`| `-u`  |  Yes   | Path to the upload file (.json or .csv)         |
| `alias or Username` | `-a`  |  Yes   | The Salesforce org alias or username to use for data Upload.                                |
| `sObject`| `-s`  |  Yes   | Salesforce sObject API name to insert records into        |

## Example : 
I have a JSON file located in the `data_gen/output` folder, and I want to insert its data into the target org.

**Before Executing the `upload` command** - home__c_2025-04-29_11-16-32-206Z.json

```json Data
[
  {
    "Name": "Joe Brown",
    "abcd__c": "10% off with student ID",
    "def__c": "Pro Plus",
    "check__c": "Review project budget variances",
    "Account__c": "001NS00001FGq1YYAT",
    "ref__c": "a1SNS000003s6go2AA"
  },
  {
    "Name": "Chris Jones",
    "abcd__c": "5% off on all online orders",
    "def__c": "Basic Exclusive",
    "check__c": "Update project approval process",
    "Account__c": "001NS00001FHCgLYAX",
    "ref__c": "a1SNS000003s6go2AA"
  }
]
```

**Executing upload Command**

```bash
sf smockit data upload -u home__c_2025-04-29_11-16-32-206Z.json -s home__c -a myOrg
```

**After executing the upload command:** -  A new JSON file containing the IDs of the created records is generated in the data_gen/output folder.

```json
{
  "Account": [
    "001GA000050yJ20YAE"
  ],
  "ref__c": [
    "a1RGA00000VmRwM2AV"
  ],
  "home__c": [
    "a1SGA0000088k9q2AA",
    "a1SGA0000088k9r2AA"
  ]
}
```
## 📘 Read More
- To create template [Init Command](https://github.com/concretios/smock-it/wiki/Template-Init-Command )
- To Generate JSON or CSV [Generate Command](https://github.com/concretios/smock-it/wiki/Data-Generate-Command)
