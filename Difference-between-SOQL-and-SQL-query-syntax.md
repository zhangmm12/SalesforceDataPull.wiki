SOQL is the Salesforce Object Query Language which could help your organization search Salesforce data for specific information.

When copying data from Salesforce, you can use either SOQL query or SQL query. Note that these two has different syntax and functionality support, do not mix it. You are suggested to use the SOQL query which is natively supported by Salesforce. The following table lists the main differences:

Syntax
1. Column selection	
* SOQL Mode: Need to enumerate the fields to be copied in the query, e.g. SELECT field1, filed2 FROM objectname	
* SQL Mode: SELECT * is supported in addition to column selection.
2. Quotation marks	
* SOQL Mode: Filed/object names cannot be quoted.	
* SQL Mode: Field/object names can be quoted, e.g. SELECT "id" FROM "Account"
3. Datetime format	
* SOQL Mode: Refer to details here and samples in next section.	
* SQL Mode: Refer to details here and samples in next section.
4. Boolean values	
* SOQL Mode: Represented as False and True, e.g. SELECT … WHERE IsDeleted=True.	
* SQL Mode: Represented as 0 or 1, e.g. SELECT … WHERE IsDeleted=1.
5. Column renaming	
* SOQL Mode: Not supported.	
* SQL Mode: Supported, e.g.: SELECT a AS b FROM ….
6. Relationship	
* SOQL Mode: Supported, e.g. Account_vod__r.nvs_Country__c.	
* SQL Mode: Not supported.

Source: [docs from Microsoft](https://docs.microsoft.com/en-us/azure/data-factory/connector-salesforce)