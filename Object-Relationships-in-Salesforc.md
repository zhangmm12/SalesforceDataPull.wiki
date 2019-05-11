**Relationships in SalesForce**
A relationship is a two-way association between two objects. Relationships associate objects with other objects. Create relationships to link objects with each other, so that when your users view records, they can also see related data. You can define different types of relationships by creating custom relationship fields on an object.
Even without relationships, we could build out as many custom objects as we wish, but they’d have no way of linking to one another.
With relationships, we can make such a connection and we can also display data about other related objects & records on a particular record’s detail page.
Relationship: dependency of values

**Why we need it?**
To derive values and to eliminate repetition and inconsistency

**Introducing Relationship Custom Fields:**

We can define a relationship between two objects through the use of common fields on the platform; we can define relationships between objects by creating a relationship custom field that associates one object with another.
A relationship field is a custom field on an object record that contains a link to another record. When we place a relationship custom field on an object, we are effectively creating a many-to-one relationship between the object on which the relationship field is placed. Fortunately for us, many-to-many relationships allow for greater flexibility.
There are different types of relationship fields, each with different implication, those four types are:
1. Hierarchical relationship → 1:1
2. Look-up relationship → 1:M
3. Master-details relationship → 1:M
4. Many-to-many relationship → M:M


**LookUp Relationship:**
One to Many relationship links one record to another record.
Can link standard to custom objects and vice versa, or link to the same object type (parent account, for instance).
The field of objects gets its values from record of objects, if the record in object1 gets deleted the field becomes empty in objects2. In a 1-to-many relationship, if we delete the parent record, the child record will not get deleted.

![LookUp Relationship](https://mindmajix.com/blogs/images/Screenshot_1611-460x150.png)

**Creating look-up relationship:**

![Creating look-up relationship:](https://mindmajix.com/blogs/images/Screenshot_162-460x447.png)


[Source: Good blog about Object Relationships of Salesforce](https://mindmajix.com/salesforce/object-relationships-overview-cloud-computing)