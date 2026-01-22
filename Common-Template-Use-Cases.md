**🚀 Smock-It Use Case Guide**
Welcome to the Data Generate Use Case Guide 👋
This page will help you understand how to effectively use Smock-It data template to generate test data for Salesforce with flexible configurations.


🎯 With the use cases below, you'll learn how to:


✅ Configure data template to generate test data for Salesforce.    
✅ Include or exclude specific fields for specific object(s) using fieldsToConsider and fieldsToExclude.  
✅ Include or Exclude left fields using pickLeftFields. (Fields not defined in fieldsToConsider or fieldsToExclude)  
✅ Set the number of records, use predefined field values.                        
✅ Define output formats like CSV, JSON, or direct insert (DI) into Salesforce.  
✅ Auto-fill reference fields and maintain child-parent relationships (e.g., Contact → Account) upto 2-level.  
✅ Generate data for `static dependent picklist values` using the fieldsToConsider property.                 
✅ Upload same data to multiple Salesforce orgs.  
✅ Generate hierarchical parent-to-child data using the relatedSObjects key (e.g., Account → Contact → Opportunity).


***

### Important
1. This page uses shorthand versions of the actual questionnaires to keep it concise. For detailed information on data template, please refer to the "Init Questionnaire" page.
2. Once the data template is configured as per requirements, use the data generate command with the template name and alias/username `sf smockit data generate -t templateName -a alias/username`
3. If validation is skipped on template creation, Smock-It automatically performs it during data generation.
4. For a clearer understanding of **How data template JSON is generated from Questionnaires**, follow Use Cases in order, starting from Use Case 1.
5. A `-` in the questionnaire response signifies that the input for specific question is being intentionally skipped.


***


### Initial step


1. Run the following command in your terminal:

   ```bash
   sf smockit template init
   ```


### Use Cases


***

#### 1️⃣ Generate 10 `Account` records in csv and json format.

2. Answer the interactive questionnaire as shown below:


| Questionnaire                                  | Input                            |
|------------------------------------------------|----------------------------------|
| Template Name                                  | `createAccounts`                  |
| Exclude namespace(s)                           | -                                |
| Output Format \[csv, di, json\]                | `csv, json`                             |
| Default record count                                | `10`                             |
| List Objects (API names)                       | `account`                        |
| Customize settings per sObject? (Y/n)          | `n`                              |
| Validate sObjects and fields from your org? (Y/n)   | `n`                              |




**Output: Generated Template JSON**


```json
{
  "namespaceToExclude": [],
  "outputFormat": ["csv", "json"],
  "count": 10,
  "sObjects": [
    {
      "account": {}
    }
  ]
}
```

***

#### 2️⃣ Insert 10 `Account` records directly into connected salesforce org.


2. Answer the interactive questionnaire as shown below:


| Questionnaire                                         | Input                            |
|------------------------------------------------|----------------------------------|
| Template Name                                  | `insertAccounts`            |
| Exclude namespace(s)                           | -                                |
| Output Format \[csv, di, json\]                | `di`                             |
| Default record count                                | `10`                             |
| List Objects (API names)                       | `account`                        |
| Customize settings per sObject? (Y/n)          | `n`                              |
| Validate sObjects and fields from your org? (Y/n)   | `n`                              |




**Output: Generated Template JSON**


```json
{
  "namespaceToExclude": [],
  "outputFormat": ["di"],
  "count": 10,
  "sObjects": [
    {
      "account": {}
    }
  ]
}
```



***

#### 3️⃣ Generate 10 `Account` and `Contact` records using single data template.


2. Answer the interactive questionnaire as shown below:


| Questionnaire                                                                                 | Input                            |
|----------------------------------------------------------------------------------------|----------------------------------|
| Template Name                                                                          | `insert_account_contact`       |
| Exclude namespace(s)                                                                   | -                            |
| Output Format \[csv, di, json\]                                                        | `di, csv, json`                             |
| Test Data Count                                                                        | `10`                             |
| List Objects (API names)                                                              | `account, contact`               |
| Customize settings for individual sObjects? (Y/n)                                            | `n`                              |
| Validate added sObjects and fields from your org? (Y/n)                                     | `n`                              |


**Output: Generated Template JSON**


```json
{
  "namespaceToExclude": [],
  "outputFormat": ["di", "csv", "json"],
  "count": 10,
  "sObjects": [
    {
      "account": {}
    },
    {
      "contact": {}
    }
  ]
}
```
> Important ⚠️ If Contact has a parent relationship with Account and the account exists in the org, it will be automatically mapped to the Contact. If no matching account is found, a new Account will be created and mapped to the Contact.  


***

#### 4️⃣ Generate & Insert 10 `Account` and 20 `Contact` records using single data template.

2. Answer the interactive questionnaire as shown below:


| Questionnaire                                                                                 | Input                            |
|----------------------------------------------------------------------------------------|----------------------------------|
| Template Name                                                                          | `generateAccountAndContact`           |
| Exclude namespace(s)                                                                   | `-`                            |
| Output Format \[csv, di, json\]                                                        | `di, json, csv`                       |
| Test Data Count                                                                        | `10`                            |
| List Objects (API names)                                                               | `account, contact`               |
| Customize settings for individual sObjects? (Y/n)                                      | `Y`                              |
| Override the global settings for object                                                | `account`                        |
| [account - count] Set number of records                                                | `10`                             |
| [account - fieldsToExclude] List fields to exclude                                     | -                            |
| [account - fieldsToConsider] List fields to include                                    | -                            |
| [account - pickLeftFields] Generate for remaining fields?                              | `true`                           |
| Override the global settings for another object (API name)? (Y/n)                             | `Y`                        |
| Override the global settings for Object                                           | `contact`                       |
| [contact - count] Set number of records                                                   | `20`                             |
| [contact - fieldsToExclude] List fields to exclude                                        | -                            |
| [contact - fieldsToConsider] List fields to include                                       | -                            |
| [contact - pickLeftFields] Generate for remaining fields?                                 | `true`                           |
| Override global settings for another object? (Y/n)                                        | `n`                              |
| Validate added sObjects and fields from your org?                                      | `n`                              |

**Output: Generated Template JSON**

```json
{
  "namespaceToExclude": [],
  "outputFormat": ["di", "json", "csv"],
  "count": 10,
  "sObjects": [
    {
      "account": {
        "count": 10,      
        "pickLeftFields": true
      }
    },
    {
      "contact": {
        "count": 20,      
        "pickLeftFields": true
      }
    }
  ]
}
```

***

#### 5️⃣ Generate 10 Account records with `phone, email, fax, and city` fields only.


2. Answer the interactive questionnaire as shown below:


| Questionnaire                                                                                 | Input                            |
|----------------------------------------------------------------------------------------|----------------------------------|
| Template Name                                                                          | `account_with_fixedFields`                |
| Exclude namespace(s)                                                                   | `-`                            |
| Output Format \[csv, di, json\]                                                        | `di, json, csv`                       |
| Test Data Count                                                                        | `10`                             |
| List Objects (API names)                                                               | `account`                        |
| Customize settings for individual sObjects? (Y/n)                                         | `Y`                              |
| Override the global settings for sObjects:                                            | `account`                        |
| [account - count] Set number of records                                                | `-`                            |
| [account - fieldsToExclude] List fields to exclude                                     | `-`                            |
| [account - fieldsToConsider] List fields to include                                    | `phone, email, fax, city`        |
| [account - pickLeftFields] Generate for remaining fields?  | `false`     |
| Override global settings for another object? (Y/n)                                        | `n`                              |
| Validate added sObjects and fields from your org? (Y/n)                                        | `n`                              |




**Output: Generated Template JSON**


```json
{
  "namespaceToExclude": [],
  "outputFormat": ["di", "json", "csv"],
  "count": 10,
  "sObjects": [
    {
      "account": {
        "fieldsToConsider": {
          "phone": [],
          "email": [],
          "fax": [],
          "city": []
        },
        "pickLeftFields": false
      }
    }
  ]
}
```

***

#### 6️⃣ Generate 10 Account records, assigning `names` from `Lorem Ltd` and `Concret.io`, and fill all remaining fields with randomly generated values.

2. Answer the interactive questionnaire as shown below:


| Questionnaire                                                                                 | Input                              |
|----------------------------------------------------------------------------------------|------------------------------------|
| Template Name                                                                          | `accountTemplateWithFixedName`     |
| Exclude namespace(s)                                                                   | `-`                              |
| Output Format \[csv, di, json\]                                                        | `di, json, csv`                    |
| Test Data Count                                                                        | `10`                               |
| List Objects (API names)                                                               | `account`                          |
| Customize settings for individual sObjects? (Y/n)                                               | `Y`                                |
| Override the global settings for sObjects                                              | `account`                          |
| [account - count] Set number of records                                            | `-`                              |
| [account - fieldsToExclude] List fields to exclude                                 | `-`                              |
| [account - fieldsToConsider] List fields to include                                | `Name: [Lorem ltd, Concret.io]`               |
| [account - pickLeftFields] Generate for remaining fields?              | `true`                             |
| Override global settings for another object? (Y/n)                                           | `n`                                |
| Validate added sObjects and fields from your org? (Y/n)                                        | `n`                                |




**Output: Generated Template JSON**


```json
{  
  "namespaceToExclude": [],  
  "outputFormat": ["di", "json", "csv"],  
  "count": 10,  
  "sObjects": [  
    {  
      "account": {  
        "fieldsToConsider": {
          "name": ["Lorem ltd", "Concret.io"]
        },
        "pickLeftFields": true  
      }  
    }  
  ]  
}
```

***

#### 7️⃣ Generate 10 Account records with the `Name` set to `Concret.io` and the `Phone` number set to `9999999999` and Populate remaining fields with random data.


2. Answer the interactive questionnaire as shown below:


| Questionnaire                                                                                 | Input                              |
|----------------------------------------------------------------------------------------|------------------------------------|
| Template Name                                                                          | `accountWithFixedNameAndPhone`            |
| Exclude namespace(s)                                                                   | `-`                              |
| Output Format \[csv, di, json\]                                                        | `di, json, csv`                    |
| Test Data Count                                                                        | `10`                               |
| List Objects (API names)                                                               | `account`                          |
| Customize settings for individual sObjects? (Y/n)                                              | `Y`                                |
| Override the global settings for sObjects                                              | `account`                          |
| [account - count] Set number of records                                            | `-`                              |
| [account - fieldsToExclude] List fields to exclude                                 | `-`                              |
| [account - fieldsToConsider] List fields to include                                | `Name: [Concret.io], Phone: [9999999999]`              |
| [account - pickLeftFields] Generate for remaining fields?              | `true`                             |
| Override global settings for another object? (Y/n)                                             | `n`                                |
| Validate added sObjects and fields from your org? (Y/n)                                         | `n`                                |




**Output: Generated Template JSON**


```json
{    
  "namespaceToExclude": [],  
  "outputFormat": ["di", "json", "csv"],  
  "count": 10,  
  "sObjects": [  
    {  
      "account": {  
        "fieldsToConsider": {
          "name": ["Concret.io"],
          "phone": ["999999999"]
        },
        "pickLeftFields": true  
      }  
    }  
  ]  
}
```


***

#### 8️⃣ Generate 10 Account records by excluding the `Phone` field from data generation, while populating all other fields with random values.


2. Answer the interactive questionnaire as shown below:


| Questionnaire                                                                                 | Input                                |
|----------------------------------------------------------------------------------------|--------------------------------------|
| Template Name                                                                          | `account_exclude_phone`      |
| Exclude namespace(s)                                                                   | `-`                                |
| Output Format \[csv, di, json\]                                                        | `di, json, csv`                      |
| Test Data Count                                                                        | `10`                                  |
| List Objects (API names)                                                               | `account`                            |
| Customize settings for individual sObjects? (Y/n)                                            | `Y`                                  |
| \[account - count\] Set number of records                                              | `-`                                |
| \[account - fieldsToExclude\] List fields to exclude (comma-separated)                 | `Phone`                              |
| \[account - fieldsToConsider\] List fields to include                                  | `-`                                |
| \[account - pickLeftFields\] Generate for remaining fields?                | `true`                               |
| Override global settings for another object? (Y/n)                                               | `n`                                  |
| Validate added sObjects and fields from your org? (Y/n)                                          | `n`                                  |




**Output: Generated Template JSON**


```json
{
  "namespaceToExclude": [],
  "outputFormat": ["di", "json", "csv"],
  "count": 10,
  "sObjects": [
    {
      "account": {
        "fieldsToExclude": ["phone"],
        "pickLeftFields": true
      }
    }
  ]
}
```


***

#### 9️⃣ Generate 10 Account records with random data, exclude `Industry` field, and set `Phone` to `123-456-7890, 987-654-3210, or 555-555-5555`.


2. Answer the interactive questionnaire as shown below:


| Questionnaire                                                                                 | Input                                |
|----------------------------------------------------------------------------------------|--------------------------------------|
| Template Name                                                                          | `account_without_industry`                            |
| Exclude namespace(s)                                                                   | `-`                                |
| Output Format \[csv, di, json\]                                                        | `di, json, csv`                      |
| Test Data Count                                                                        | `10`                                  |
| List Objects (API names)                                                               | `account`                            |
| Customize settings for individual sObjects? (Y/n)                                           | `Y`                                  |
| \[account - count\] Set number of records                                              | `-`                                |
| \[account - fieldsToExclude\] List fields to exclude                                   | `industry`                           |
| \[account - fieldsToConsider\] List fields to include                                  | `phone: [123-456-7890, 987-654-3210, 555-555-5555]`                |
| \[account - pickLeftFields\] Generate for remaining fields?              | `true`                               |
| Override global settings for another object? (Y/n)                                              | `n`                                  |
| Validate added sObjects and fields from your org? (Y/n)                                        | `n`                                  |


     
**Output: Generated Template JSON**


```json
{
  "namespaceToExclude": [],
  "outputFormat": ["di", "json", "csv"],
  "count": 10,
  "sObjects": [
    {
      "account": {
        "fieldsToExclude": ["industry"],
        "fieldsToConsider": {
          "phone": ["123-456-7890", "987-654-3210", "555-555-5555"]
        },
        "pickLeftFields": true
      }
    }
  ]
}
```

***

#### 🔟 Generate 10 Contact records with `Account ID` as a mandatory field, and auto-populate all other fields.


2. Answer the interactive questionnaire as shown below:


| Questionnaire                                                                                 | Input                                |
|----------------------------------------------------------------------------------------|--------------------------------------|
| Template Name                                                                          | `contact_with_parent`                |
| Exclude namespace(s)                                                                   | `-`                                |
| Output Format \[csv, di, json\]                                                        | `di, json, csv`                      |
| Test Data Count                                                                        | `10`                                  |
| List Objects (API names)                                                               | `contact`                            |
| Customize settings for individual sObjects? (Y/n)                                            | `Y`                                  |
| \[contact - count\] Set number of records                                              | `-`                                |
| \[contact - fieldsToExclude\] List fields to exclude                                   | `-`                                |
| \[contact - fieldsToConsider\] List fields to include                                  | `-`                                |
| \[contact - pickLeftFields\] Generate for remaining fields?                 | `true`                               |
| Override global settings for another object? (Y/n)                                               | `n`                                  |
| Validate added sObjects and fields from your org? (Y/n)                                          | `n`                                  |




**Output: Generated Template JSON**


```json
{
  "namespaceToExclude": [],
  "outputFormat": ["di", "json", "csv"],
  "count": 10,
  "sObjects": [
    {
      "contact": {
        "pickLeftFields": true
      }
    }
  ]
}
```


> Important ⚠️ Smock-It will automatically find and link the parent record from the org if it exists. If no parent is found, it will create a new parent record (up to 2 levels) and link it to the 5 new Contacts. Note: To map up to 2 levels, the Grandparent field must be a required field.


***



#### 1️⃣1️⃣ Generate 10 Contact records without last name.


2. Answer the interactive questionnaire as shown below:


| Questionnaire                                                                                 | Input                                |
|----------------------------------------------------------------------------------------|--------------------------------------|
| Template Name                                                                          | `contact_without_lastName`                |
| Exclude namespace(s)                                                                   | `-`                                |
| Output Format \[csv, di, json\]                                                        | `di, json, csv`                      |
| Test Data Count                                                                        | `10`                                  |
| List Objects (API names)                                                               | `contact`                            |
| Customize settings for individual sObjects? (Y/n)                                           | `Y`                                  |
| \[contact - count\] Set number of records                                              | `-`                                |
| \[contact - fieldsToExclude\] List fields to exclude                                   | `lastname`                           |
| \[contact - fieldsToConsider\] List fields to include                                  | `-`                                |
| \[contact - pickLeftFields\] Generate for remaining fields?                 | `true`                               |
| Override global settings for another object? (Y/n)                                               | `n`                                  |
| Validate added sObjects and fields from your org? (Y/n)                                          | `n`                                  |




**Output: Generated Template JSON**


```json
{
  "namespaceToExclude": [],
  "outputFormat": ["di", "json", "csv"],
  "count": 10,
  "sObjects": [
    {
      "contact": {
        "fieldsToExclude": ["lastname"],
        "pickLeftFields": true
      }
    }
  ]
}
```


> Important ⚠️: If any required fields are missing or excluded, Smock-It will automatically generate them to ensure smooth data creation. If required fields are provided, they will be used as-is.**


***


#### 1️⃣2️⃣ Generate 5 Contact records with static values for the dependent picklist fields `Country, State and City` using the provided inputs.


2. Answer the interactive questionnaire as shown below:


| Questionnaire                                                                                 | Input                                |
|----------------------------------------------------------------------------------------|--------------------------------------|
| Template Name                                                                          | `create_contact_with_dependentPicklist`                |
| Exclude namespace(s)                                                                   | -                               |
| Output Format \[csv, di, json\]                                                        | `di, json, csv`                      |
| Test Data Count                                                                        | `5`                                  |
| List Objects (API names)                                                               | `contact`                            |
| Customize settings for individual sObjects? (Y/n)                                           | `Y`                                  |
| \[contact - count\] Set number of records                                              | `-`                                |
| \[contact - fieldsToExclude\] List fields to exclude                                   | `-`                                |
| \[contact - fieldsToConsider\] List fields to include                                  | `country: [India], State: [Rajasthan], City: [Jaipur]`                           |
| \[contact - pickLeftFields\] Generate for remaining fields?                 | `true`                              |
| Override global settings for another object? (Y/n)                                              | `n`                                  |
| Validate added sObjects and fields from your org? (Y/n)                                          | `n`                                  |




**Output: Generated Template JSON**


```json
{
  "namespaceToExclude": [],
  "outputFormat": ["di", "json", "csv"],
  "count": 5,
  "sObjects": [
    {
      "contact": {
       "fieldsToConsider": {
          "country": [
            "India"
          ],
          "state": [
            "Rajasthan"
          ],
           "city": [
            "Jaipur"
          ]
        },
        "pickLeftFields": true
      }
    }
  ]
}
```
> Important ⚠️  
> 1. Controller fields must not be excluded when dependent fields are used.
> 2. Dependent fields require controller fields when pickLeftFields = false.
> 3. Maintain logical field hierarchy when defining dependent picklists.


***



#### 1️⃣3️⃣ Generate 1 lead, 10 Account, 15 Contact & 5 Opportunity with the below info using single template:


**Lead**


Generate 1 lead record with static dependent picklist values for fields Country: 'India', state: 'Rajasthan', city: 'Jaipur'.


**Account**


Generate 10 Account records with random data, using one of these Account Names: 'Concretio', 'ABC Corporation', or 'Ursa Major' and exclude 'Fax' field.


**Contact**


Generate 15 Contact records, automatically linking to an existing Account from the org. Only generate data for the following fields: LastName (choose from 'John', 'Sam', or 'Mark'), Fax, Email, City, AccountId and Phone.


**Opportunity**


Generate 5 Opportunity records with data populated for all fields.


------------------




2. Answer the interactive questionnaire as shown below:


| Questionnaire                                                                                 | Input                                |
|----------------------------------------------------------------------------------------|--------------------------------------|
| Template Name                                                                          | `lead_account_contact_opportunity`        |
| Exclude namespace(s)                                                                   | `-`                                |
| Output Format \[csv, di, json\]                                                        | `di, json, csv`                      |
| Test Data Count                                                                        | `5`                                  |
| List Objects (API names)                                                               | `lead, account, contact, opportunity`      |
| Customize settings for individual sObjects? (Y/n)                                            | `Y`                                  |
| \[lead - count\] Set number of records                                              | `1`                                 |
| \[lead - fieldsToExclude\] List fields to exclude                                   | `-`                                |
| \[lead - fieldsToConsider\] List fields to include                                  |  `dp-country: [India], dp-State: [Rajasthan], dp-City: [Jaipur]`  |
| \[lead - pickLeftFields\] Generate for remaining fields?                 | `true`                               |
| Override global settings for another object? (Y/n)                                           | `Y`                                  |
| Override the global settings for object                                               | `account`                             |
| Customize settings for individual sObjects? (Y/n)                                            | `Y`                                  |
| \[account - count\] Set number of records                                              | `10`                                 |
| \[account - fieldsToExclude\] List fields to exclude                                   | `fax`                                |
| \[account - fieldsToConsider\] List fields to include                                  | `name: [concretio, ABC Corporation, Ursa Major]` |
| \[account - pickLeftFields\] Generate for remaining fields?                 | `true`                               |
| Override global settings for another object? (Y/n)                                           | `Y`                                  |
| Override the global settings for object                                               | `contact`                             |
| \[contact - count\] Set number of records                                              | `15`                                 |
| \[contact - fieldsToExclude\] List fields to exclude                                   | `-`                                |
| \[contact - fieldsToConsider\] List fields to include                                  | `lastname: [John, Sam, Mark], fax, email, city, AccountId, phone` |
| \[contact - pickLeftFields\] Generate for remaining fields?                 | `false`                              |
| Override global settings for another object? (Y/n)                                           | `Y`                                  |
| Override the global settings for object                                               | `opportunity`                         |
| \[opportunity - count\] Set number of records                                          | `5`                                  |
| \[opportunity - fieldsToExclude\] List fields to exclude                               | `-`                                |
| \[opportunity - fieldsToConsider\] List fields to include                              | `-`                                |
| \[opportunity - pickLeftFields\] Generate for remaining fields?             | `true`                               |
| Override global settings for another object? (Y/n)                                               | `n`                                  |
| Validate added sObjects and fields from your org? (Y/n)                                          | `n`                                  |




**Output: Generated Template JSON**


```json
{
  "namespaceToExclude": [],
  "outputFormat": ["di", "json", "csv"],
  "count": 10,
  "sObjects": [
       {
      "lead": {
        "count": 1,
        "fieldsToConsider": {
           "dp-country": [
            "India"
          ],
          "dp-state": [
            "Rajasthan"
          ],
           "dp-city": [
            "Jaipur"
          ]
        },      
        "pickLeftFields": true
      }
    },
    {
      "account": {
        "count": 10,
        "fieldsToExclude": ["fax"],
        "fieldsToConsider": {
          "name": ["Concretio", "ABC Corporation", "Ursa Major"]
        },
        "pickLeftFields": true
      }
    },
    {
      "contact": {
        "count": 15,
        "fieldsToConsider": {
          "lastname": ["John", "Sam", "Mark"],
          "fax": [],
          "email": [],
          "city": [],
          "accountid": [],
          "phone": []
        },
        "pickLeftFields": false
      }
    },
    {
      "opportunity": {
        "count": 5,
        "pickLeftFields": true
      }
    }
  ]
}
```

***


#### 1️⃣4️⃣ Upload same data to multiple salesforce orgs.


**Steps to Execute**


1. Configure a template with csv or json format using `sf smockit template init`
2. Execute `sf smockit data upload -u fileName -s sObjectName - a orgAliasOrUserName`


> Important ⚠️  
>1. All fields defined in the JSON or CSV must exist in the target org — missing fields will result in failure.
2. Additional non-required fields present in the target org are ignored during processing.
3. Omission of required fields in the JSON or CSV will lead to insertion failure.
4. Data must be generated using the template command in CSV or JSON format and placed in the data_gen/output directory.

***


#### 1️⃣5️⃣ Generate 10 account having 1 contact on each account.

2. Answer the interactive questionnaire as shown below:


| Questionnaire                                                                                 | Input                                |
|----------------------------------------------------------------------------------------|--------------------------------------|
| Enter a template name                                                                          | `accounts_with_contact`        |
| Namespace(s) to exclude                                                                | `-`      |
| Select output format                                                                        | `DI, JSON, CSV`      |
| Default record count                                                                         | `1`      |
| Enter Objects (API names) to Generate                                                                         | `Account`      |
| Customize settings per SObjects? (Y/n)                                                                         | `y`      |
| Select SObject to customize                                                                         | `account`      |
| [account - Count] Set number of records                                                                         | `10`      |
| [account - fieldsToExclude] Enter fields to exclude                                                                         | `-`      |
| [account - fieldsToConsider] Enter fields to include                                                                         | `-`      |
| [account - pickLeftFields] Generate data for remaining fields                                                                         | `true`      |
| [account] Add a related (child) SObject? (Y/n)                                                                         | `y`      |
| [account -> Child] Enter child SObject API name                                                                         | `Contact`      |
| [Contact - Count] Set number of records                                                                         | `1`      |
| [Contact - fieldsToExclude] Enter fields to exclude                                                                         | `-`      |
| [Contact - pickLeftFields] Generate data for remaining fields                                                                  | `true`      |
| [Contact] Add a related (child) SObject? (Y/n)                                                                         | `n`      |
| [account] Add a related (child) SObject? (Y/n)                                                                         | `n`      |
| Validate selected SObjects and fields against your Salesforce org? (Y/n)                                                          | `n`     |


**Output: Generated Template JSON**


```json
{
  "namespaceToExclude": [],
  "outputFormat": [
    "di",
    "json",
    "csv"
  ],
  "count": 1,
  "sObjects": [
    {
      "account": {
        "count": 10,
        "pickLeftFields": true,
        "relatedSObjects": [
          {
            "Contact": {
              "count": 1,
              "pickLeftFields": true
            }
          }
        ]
      }
    }
  ]
}
```


***




