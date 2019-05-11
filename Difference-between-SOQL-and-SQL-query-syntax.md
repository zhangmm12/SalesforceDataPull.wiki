SOQL is the Salesforce Object Query Language which could help your organization search Salesforce data for specific information.

When copying data from Salesforce, you can use either SOQL query or SQL query. Note that these two has different syntax and functionality support, do not mix it. You are suggested to use the SOQL query which is natively supported by Salesforce. The following table lists the main differences:

**Syntax**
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

For an example, **Retrieve data by using a where clause on the DateTime column**.
When you specify the SOQL or SQL query, pay attention to the DateTime format difference. For example:

* SOQL sample: SELECT Id, Name, BillingCity FROM Account WHERE LastModifiedDate >= @{formatDateTime(pipeline().parameters.StartTime,'yyyy-MM-ddTHH:mm:ssZ')} AND LastModifiedDate < @{formatDateTime(pipeline().parameters.EndTime,'yyyy-MM-ddTHH:mm:ssZ')}
* SQL sample: SELECT * FROM Account WHERE LastModifiedDate >= {ts'@{formatDateTime(pipeline().parameters.StartTime,'yyyy-MM-dd HH:mm:ss')}'} AND LastModifiedDate < {ts'@{formatDateTime(pipeline().parameters.EndTime,'yyyy-MM-dd HH:mm:ss')}'}
Error of MALFORMED_QUERY:Truncated
If you hit error of "MALFORMED_QUERY: Truncated", normally it's due to you have JunctionIdList type column in data and Salesforce has limitation on supporting such data with large number of rows. To mitigate, try to exclude JunctionIdList column or limit the number of rows to copy (you can partition to multiple copy activity runs).

Source: [docs from Microsoft](https://docs.microsoft.com/en-us/azure/data-factory/connector-salesforce)