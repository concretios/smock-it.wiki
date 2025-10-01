Welcome to the **Smock-it Promptify Use Cases** guide 👋. This page demonstrates how to quickly generate Salesforce test data using Smock-it’s **new promptify command**, which combines template creation and data generation into a single, streamlined workflow, all through plain English prompts.

With Promptify, there’s no need to navigate the template init questionnaire or run multiple steps. Simply describe the data you need in natural language, and Smock-it handles the rest, generating both the template and test data automatically.

-------------

## Initial Steps


1.  Run the Promptify command: `sf smockit promptify`
    
2.  Enter **Registered Email** (one-time): Provide the email you used to sign up for Smock-it. If you’re not registered, Smock-it will give a sign-up link.
    
3.  Enter **OpenAI API Key** (one-time for first-time users): Required for generating JSON templates from natural language prompts. Once entered, it’s saved in your environment variables.


**For first-time users, providing the registered email and OpenAI API key is required only once. For all subsequent uses, these steps are not needed, and the workflow remains the same.**

### 1️⃣ Generate 5 Account Records in CSV and JSON Formats Using Promptify (Instant Generation)

**Step-by-Step Process:**

1.  **Execute Command:** `sf smockit promptify`
    
2.  **Enter Prompt:** `Generate 5 Account records in CSV and JSON format`
    
3.  **Provide Salesforce Alias or Username:** Enter the target org alias or username `(e.g., testOrg).`
    
4.  **Select Output Format(s):** `CSV, JSON`
    
5.  **Generate Data Now (Optional):** `Y`


**Generated Template JSON:**

```json
{
  "namespaceToExclude": [],
  "outputFormat": ["csv", "json"],
  "count": 5,
  "sObjects": [
    {
      "account": {}
    }
  ]
}
```

### 2️⃣Generate and Insert 20 Account Records Directly into Salesforce Org

**Step-by-Step Process:**

1.  **Execute Command:** `sf smockit promptify`
    
2.  **Enter Prompt:** `Generate 20 Account records and insert directly into my Salesforce org`
    
3.  **Provide Salesforce Alias or Username:** Enter the target org alias or username `(e.g., testOrg)`.
    
4.  **Select Output Format(s):** `DI`
    
5.  **Generate Data Now (Optional):** `Y `


**Generated Template JSON:**

```json
{
  "namespaceToExclude": [],
  "outputFormat": ["di"],
  "count": 20,
  "sObjects": [
    {
      "account": {}
    }
  ]
}
```

### 3️⃣ Generate and Insert Data for Two SObjects Using a Single Template

**Step-by-Step Process:**

1.  **Execute Command:** `sf smockit promptify`
    
2.  **Enter Prompt:** `Generate 20 Account records and Contact records in CSV, JSON, and DI format`
    
3.  **Provide Salesforce Alias or Username:** Enter the target org alias or username `(e.g., testOrg)`.
    
4.  **Select Output Format(s):** `CSV, JSON, DI`
    
5.  **Generate Data Now (Optional):** `Y`


**Generated Template JSON:**

```json
{
  "namespaceToExclude": [],
  "outputFormat": ["csv", "json", "di"],
  "count": 20,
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

> **Important** ⚠️ If Contact has a parent relationship with Account and the account exists in the org, it will be automatically mapped to the Contact. If no matching account is found, a new Account will be created and mapped to the Contact.

### 4️⃣ Generate & Insert 10 Account and 40 Contact Records Using a Single Template

**Step-by-Step Process:**

1.  **Execute Command:** `sf smockit promptify`
    
2.  **Enter Prompt:** `Generate 10 Account records and 40 Contact records, and insert them into Salesforce in DI format`
    
3.  **Provide Salesforce Alias or Username:** Enter the target org alias or username `(e.g., testOrg)`.
    
4.  **Select Output Format(s):** `DI`
    
5.  **Generate Data Now (Optional):** `Y`


**Generated Template JSON:**

```json
{
  "namespaceToExclude": [],
  "outputFormat": ["di"],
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
        "count": 40,
        "pickLeftFields": true
      }
    }
  ]
}
```

### 5️⃣ Generate 15 Account Records With Phone, Email, Fax, and City Fields Only

**Step-by-Step Process:**

1.  **Execute Command:** `sf smockit promptify`
    
2.  **Enter Prompt:** `Generate 15 Account records with phone, email, fax, and billing city fields only`
    
3.  **Provide Salesforce Alias or Username:** Enter the target org alias or username `(e.g., testOrg).`
    
4.  **Select Output Format(s):** `CSV, JSON, DI`
    
5.  **Generate Data Now (Optional):** `N` (The template is saved, and you can generate the data anytime later using the data generation command.)


**Generated Template JSON:**

```json
{
  "namespaceToExclude": [],
  "outputFormat": ["csv", "json", "DI"],
  "count": 15,
  "sObjects": [
    {
      "account": {
        "count": 15,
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

### 6️⃣ Generate 10 Account records, assigning names from Lorem Ltd and Concret.io, and fill all remaining fields with randomly generated values.

**Step-by-Step Process:**

1.  **Execute Command:** `sf smockit promptify`
    
2.  **Enter Prompt:** `Generate 10 Account records with names from Lorem Ltd and Concret.io, and fill all remaining fields with random values`
    
3.  **Provide Salesforce Alias or Username:** Enter the target org alias or username `(e.g., testOrg)`.
    
4.  **Select Output Format(s):** `CSV, JSON, DI`
    
5.  **Generate Data Now (Optional):** `Y`


**Generated Template JSON:**

```json
{
  "namespaceToExclude": [],
  "outputFormat": ["csv", "json", "DI"],
  "count": 10,
  "sObjects": [
    {
      "account": {
        "count": 10,
        "fieldsToConsider": {
          "name": ["Lorem Ltd", "Concret.io"]
        },
        "pickLeftFields": true
      }
    }
  ]
}
```

### 7️⃣ Generate 10 Account records with the Name set to Concret.io and the Phone number set to 9999999999, and populate the remaining fields with random data.

**Step-by-Step Process:**

1.  **Execute Command:** `sf smockit promptify`
    
2.  **Enter Prompt:** `Generate 10 Account records with the Name set to Concret.io and the Phone number set to 9999999999, and populate all remaining fields with random values`
    
3.  **Provide Salesforce Alias or Username:** Enter the target org alias or username `(e.g., testOrg)`.
    
4.  **Select Output Format(s):** `CSV, JSON, DI`
    
5.  **Generate Data Now (Optional):** `Y`


**Generated Template JSON:**

```json
{
  "namespaceToExclude": [],
  "outputFormat": ["di", "json", "csv"],
  "count": 10,
  "sObjects": [
    {
      "account": {
        "count": 10,
        "fieldsToConsider": {
          "name": ["Concret.io"],
          "phone": ["9999999999"]
        },
        "pickLeftFields": true
      }
    }
  ]
}
```

### 8️⃣ Generate 10 Account records by excluding the Phone field from data generation, while populating all other fields with random values.

**Step-by-Step Process:**

1.  **Execute Command:** `sf smockit promptify`
    
2.  **Enter Prompt:** `Generate 10 Account records excluding the Phone field, and populate all other fields with random values`
    
3.  **Provide Salesforce Alias or Username:** Enter the target org alias or username `(e.g., testOrg)`.
    
4.  **Select Output Format(s):** `CSV, JSON, DI`
    
5.  **Generate Data Now (Optional):** `Y`


**Generated Template JSON:**

```json
{
  "namespaceToExclude": [],
  "outputFormat": ["di", "json", "csv"],
  "count": 10,
  "sObjects": [
    {
      "account": {
        "count": 10,
        "fieldsToExclude": ["phone"],
        "pickLeftFields": true
      }
    }
  ]
}
```

### 9️⃣ Generate 10 Account Records with Random Data, Excluding Industry, and Predefined Phone Numbers

**Step-by-Step Process:**

1.  **Execute Command:** `sf smockit promptify`
    
2.  **Enter Prompt:** `Generate 10 Account records with random data, exclude Industry field, and set Phone to 123-456-7890, 987-654-3210, or 555-555-5555`
    
3.  **Provide Salesforce Alias or Username:** Enter the target org alias or username `(e.g., testOrg)`.
    
4.  **Select Output Format(s):** `CSV, JSON, DI`
    
5.  **Generate Data Now (Optional):** `N` (The template is saved, and you can generate the data anytime later using the data generation command.)


**Generated Template JSON:**

```json
{
  "namespaceToExclude": [],
  "outputFormat": ["di", "json", "csv"],
  "count": 10,
  "sObjects": [
    {
      "account": {
        "count": 10,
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

### 🔟 Generate 10 Contact records with Account ID as a mandatory field, and auto-populate all other fields.

**Step-by-Step Process:**

1.  **Execute Command:** `sf smockit promptify`
    
2.  **Enter Prompt:** `Generate 10 Contact records with Account ID as a mandatory field, and auto-populate all other fields`
    
3.  **Provide Salesforce Alias or Username:** Enter the target org alias or username `(e.g., testOrg)`.
    
4.  **Select Output Format(s):** `CSV, JSON, DI`
    
5.  **Generate Data Now (Optional):** `Y`


**Generated Template JSON:**

```json
{
  "namespaceToExclude": [],
  "outputFormat": ["di", "json", "csv"],
  "count": 10,
  "sObjects": [
    {
      "contact": {
        "count": 10,
        "pickLeftFields": true
      }
    }
  ]
}
```

> **Important** ⚠️ Smock-It will automatically find and link the parent record from the org if it exists. If no parent is found, it will create a new parent record (up to 2 levels) and link it to the 5 new Contacts. Note: To map up to 2 levels, the Grandparent field must be a required field.

### 1️⃣1️⃣ Generate 5 Contact records with static values for the dependent picklist fields Country, State, and City

**Step-by-Step Process:**

1.  **Execute Command:** `sf smockit promptify`
    
2.  **Enter Prompt:** `Generate 5 Contact records with Country = USA, State = California, and City = San Francisco`
    
3.  **Provide Salesforce Alias or Username:** Enter the target org alias or username `(e.g., testOrg)`.
    
4.  **Select Output Format(s):** `CSV, JSON, DI`
    
5.  **Generate Data Now (Optional):** `N` (The template is saved, and you can generate the data anytime later using the data generation command.)
    

**Generated Template JSON:**

```json
{
  "namespaceToExclude": [],
  "outputFormat": ["di", "json", "csv"],
  "count": 5,
  "sObjects": [
    {
      "contact": {
       "fieldsToConsider": {
          "dp-country": [
            "USA"
          ],
          "dp-state": [
            "California"
          ],
           "dp-city": [
            "San Francisco"
          ]
        },
        "pickLeftFields": true
      }
    }
  ]
}
```

> **Important** ⚠️
>1.  Always prefix dependent picklist field names with dp-.
>2.  Ensure all dependent fields are listed in the correct hierarchical order.
>3.  Each dependent picklist field must have only one value in its value array.


### 1️⃣2️⃣ Generate 1 lead, 10 Account, 15 Contact & 5 Opportunity with the below info using single template:

**Lead**

Generate 1 lead record with static dependent picklist values for fields Country: 'India', state: 'Rajasthan', city: 'Jaipur'.

**Account**

Generate 10 Account records with random data, using one of these Account Names: 'Concretio', 'ABC Corporation', or 'Ursa Major' and exclude the 'Fax' field.

**Contact**

Generate 15 Contact records, automatically linking to an existing Account from the org. Only generate data for the following fields: LastName (choose from 'John', 'Sam', or 'Mark'), Fax, Email, City, AccountId and Phone.

**Opportunity**

Generate 5 Opportunity records with data populated for all fields.

**Step-by-Step Process:**

1.  **Execute Command:** `sf smockit promptify`
    
2.  **Enter Prompt:** `Generate 1 Lead with Country = India, State = Rajasthan, City = Jaipur; 10 Account records with Names = Concretio, ABC Corporation, Ursa Major and exclude Fax field; 15 Contact records linked to existing Accounts with LastName = John, Sam, Mark, and populate Fax, Email, City, AccountId, Phone; 5 Opportunity records with all fields populated.`
    
3.  **Provide Salesforce Alias or Username:** Enter the target org alias or username `(e.g., testOrg)`.
    
4.  **Select Output Format(s):** `CSV, JSON, DI`
    
5.  **Generate Data Now (Optional):** `N` (The template is saved, and you can generate the data anytime later using the data generation command.)


**Generated Template JSON:**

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