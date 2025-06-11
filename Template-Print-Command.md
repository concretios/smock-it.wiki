The print command in smock-it displays the contents of a Salesforce data generation template stored in the data_gen/templates/ directory. It helps users quickly review template configurations (SObjects, fields, rules) without manually opening files, ensuring accuracy before data generation.


##  How Does It Work?


- **Template Validation**:
  Checks if the specified template file exists in `data_gen/templates/`.  
- **File Reading**:
    Loads the JSON template using Node.js file system operations.  
- **Content Display**:
    Prints the template's raw JSON content to the terminal in magenta for easy visibility.


##  Using Print Command


 **Prerequisites**


-  Properly formatted template JSON file.




**Command Execution Format**
```bash
sf smockit template print -t <templateFileName>
```
This command displays the contents of a specified template for review before data generation.






##  Flag Supported


| Flag             | Shorthand | Required | Description                                                                                 |
|------------------|-------|----------|---------------------------------------------------------------------------------------------|
|--templateName | -t  |  Yes   | The name of the template JSON file to validate (with or without `.json` extension).         |




## Example : 


Let's take an example where you want to review the configuration of the `account.json` template before generating data. The sf smockit template print command helps you quickly display the contents of your Salesforce data generation template, ensuring that all configurations, field rules, and predefined values are correct.


 **Before executing print command Template** - account.json


```json
{
  "namespaceToExclude": [],
  "outputFormat": [
    "json"
  ],
  "language": "en",
  "count": 2,
  "sObjects": [
    {
      "Account": {
        "count": 2,
        "pickLeftFields": true
      }
    }
  ]
}


```


To view the contents of the account.json template and ensure its accuracy, run:


**Executing print command**


```bash
sf smockit template print -t account.json
```


 **After executing the command**


 ![Generated Output](https://i.imgur.com/SCnes2W.png )


 
## 📘 Read More


 * [To create template (Template Init Command)](https://github.com/concretios/smock-it/wiki/Template-Init-Command )


 * [To generate test data (Data Generate Command) ](https://github.com/concretios/smock-it/wiki/Data-Generate-Command )





