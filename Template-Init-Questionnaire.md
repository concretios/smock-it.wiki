This interactive setup page helps you build powerful, reusable data templates for generating Salesforce records quickly and accurately.

This page makes it easier to:
 
✅ Define what kind of data you need   
✅ Set your output format (CSV, JSON, or DI – Direct Insertion into Salesforce)   
✅ Specify the test data count   
✅ Define the root object for data generation  
✅ Configure related sObjects to generate and manage child/parent data hierarchies  
* Generate child records (e.g., Account → Contacts → Opportunities)   
* Control record counts and relationships per related sObject  

✅ Apply filters or constraints on both root and related sObjects  
✅ Choose which fields to include or exclude at each object level  


---
## Template Questionnaire


The questions in the data template below act as a blueprint for how Smock-It generates test records. Review these questions to gain a deeper understanding of the various use cases outlined in [Usecase Page](https://github.com/concretios/smock-it/wiki/Data-Generation-Use-Cases).


### 1️⃣ Provide a template name (e.g. account\_creation): `CreateAccount`


Name the template data file something intuitive, such as `CreateAccount.json`, `InsertLead.json`.




### 2️⃣ Exclude namespace(s) (comma-separated, e.g. mynamespaceA, mynamespaceB): `testGen`


In Salesforce orgs with managed packages, excluding unnecessary namespaces prevents irrelevant fields from being included in test data. For example, by excluding the `'testGen'` namespace, Smock-It will ignore fields prefixed with `testGen__`, focusing only on standard and custom objects.


>  Quick Tip 💡 To exclude multiple namespaces, use comma-separated values such as: mynamespaceA, mynamespaceB


### 3️⃣ Select output format \[CSV, JSON, DI (Direct Insertion)\]: `csv, json, di`


 Specify the format in which generated test records should be outputted. Currently, Smock-It can generate output in `CSV, JSON, and DI` formats, where **DI** means Directly inserts records into Salesforce Org.  


> Quick Tip 💡 To select multiple output formats, use the **spacebar** key.


### 4️⃣ Specify test data count (default: 1): `200`


Specify the number of records to generate. This is a global test data count that applies to all SObjects within the template unless a specific count is defined at the SObject level.


### 5️⃣ List Objects(API names) for data creation (default: Lead): `account`


Provide comma-separated Salesforce object API names (e.g., `Account, Contact`) to specify which objects to generate test data for.


>  Quick Tip 💡 If no SObject (Salesforce Object) is selected, by default Smock-It will take the `lead` as an SObject.


### 6️⃣ Customize settings for individual SObjects? (Y/n): `Y`


Customize settings per SObject instead of relying on global settings for more flexible and object-specific data generation.          


To customize the object level settings, reply with `Y`, and refer to [Object Customization Questionnaire](https://github.com/concretios/smock-it/wiki/Template-Init-Questionnaire#object-customization-questionnaire) section below.


> Note: As a result, the list of provided SObjects will be returned.


### 7️⃣ Override global settings for another Object(API name)? (Y/n) (default: n): `n`


Finished customizing one object but wish to make adjustments for another object as well? Simply select: `Y`


If no additional customizations are needed, respond with: `n`


### 8️⃣ Validate the added sObjects and their fields from your org?(Y/n) : `n`


If validation is skipped on template creation, Smock-It automatically performs it during data generation.


## Object Customization Questionnaire


Smock-It lets you customize settings per Salesforce object, giving you the flexibility to tailor data generation to each object’s specific needs.    


**1️⃣ Override global settings for which object? :** `account`


By default, Smock-It applies global settings to all objects, but you can override them for specific objects.


> Quick Tip 💡: Use object-level overrides for more precise control over your test data.


**2️⃣ \[account \- count\] Set number of records:** `50`


Account−Count → Sets the number of records to generate for the Account object.


**3️⃣ \[account \- fieldsToExclude\] List fields (API names) to exclude:** `fax`


List all the fields that should be excluded from test data generation for a specific Salesforce object.


**Additional points:**


* Exclude multiple fields using commas (e.g., phone, address, website).
* Mandatory fields (like Name in Account) cannot be fully excluded. Even if listed, Smock-It will still generate values to maintain data integrity.
* Optional fields like Phone will be excluded as expected.


**4️⃣ \[account \- fieldsToConsider\] List fields (API names) to include:** `name, email`


Only the Name and Email fields will be populated. Other fields will be excluded unless **pickLeftFields = true**, in which case Smock-It will auto-generate values for them.


***Important ⚠️***


**I\. Custom Values for User-Defined Fields:**
To specify custom values, use:
`name: [Mark, John], email: [marketing@concret.io]`
Here, name will have predefined values (Mark, John), and email will have a fixed value (smock-it@concret.io).


**II\. Random Values:**
For random value generation, use:
`name, email`
Smock-It will generate random, unique values for both fields.


**III\. Dependent Picklist Fields:**
Maintain field order. For example:
`country__c: [USA], state__c: [California]`
state__c will only take values like California if country__c is set to USA.


**IV\. Custom + Random Values Combined:**
Combine custom and random values in one input:
`name: [Mark, John], email, phone, country__c: [USA], state__c: [California]`
Here, name has predefined values, email and phone are randomly generated, and country__c and state__c are fixed based on the dependent relationship.


**5️⃣ \[account \- pickLeftFields\] Generate Data for Unspecified Fields? (true/false):** `true`


The pickLeftFields setting controls whether Smock-It should auto-generate values for fields that are neither explicitly included in fieldsToConsider nor excluded in fieldsToExclude.


>If pickLeftFields = true


* Smock-It automatically populates all remaining fields, except those explicitly listed in fieldsToExclude (e.g., phone).  
* If a required field is mistakenly included in fieldsToExclude, Smock-It still generates data for it to maintain data integrity.  
* Fields from excluded namespaces will not be generated, even if they fall under pickLeftFields.


>If pickLeftFields = false


* Only the fields listed in fieldsToConsider will have data generated.  
* All other fields will remain empty unless they are required. In such cases, Smock-It will provide the necessary values.


**6️⃣ \[account \- relatedSObjects\] Add a related (child) SObject? (Y/n):** `Y`


The 'Add a related (child) SObject' setting allows users to generate hierarchical Salesforce data by defining parent–child relationships within a single template.


>If relatedSObjects= Y


* You are prompted to enter the child SObject API name (e.g., Contact).  
* The same customization questionnaire is displayed for the child object.  
* Child records are automatically linked to their parent using Salesforce relationship fields.
* The child record count is applied per parent record.


>If relatedSObjects= n


* No child SObject is added at the current level.  
* Smock-It exits the child-creation flow for that object.  
* Child records are automatically linked to their parent using Salesforce relationship fields.
* The process continues to:
  * Ask for another related SObject under the same parent, or
  * Move to the next configuration step in the template.


---


## Generated Template JSON


**This template is automatically generated based on the above selections.** It can be reused and modified as needed, eliminating the need to build a new template from scratch.


```json
{    
  "namespaceToExclude": ["testGen"],  
  "outputFormat": [  
    "di",  
    "csv",  
    "json"  
  ],  
  "count": 200,  
  "sObjects": [  
    {  
       "account": {  
        "count": 50,  
        "fieldsToExclude": ["fax"],  
        "fieldsToConsider": {  
          "name": [],  
          "email": [],  
          "country__c": ["USA"],  
          "state__c": ["California"]  
        },  
        "relatedSObjects": [  
          {  
            "contact": {}  
          }  
        ]  
        "pickLeftFields": true  
      }  
    }  
  ]  
}
```
---
## Smock-It Use Case Documentation
In addition to the default use cases, which provides a detailed walkthrough of the `init` questionnaire, we have 14 well-documented use cases available in [Usecase Page](https://github.com/concretios/smock-it/wiki/Data-Generation-Use-Cases).