## MockData Method

** **Please note that this is not yet implemented... and I think I'll rename it too** **

Inserts a row into a table with filler test data for each column.  This is useful in order to quickly prime a row during setup.  The following are the default values based on types:
 - Numeric: 1
 - String: 'X' for the length of the string
 - bit: 0
 - date: 2015-01-01
 - time: 12:00 AM


    MockData(string schemaAndTable)

 - _schemaAndTable_: a string that is the table to be inserted into.  Valid forms are with or without brackets.  Schema and Table are separated by a period.  If the schema is not specified, then 'dbo' will be used.  

**Exceptions**  

 - _Exception_: throws any SQL exceptions with context

<a name="Examples">**Examples**</a>  

In the following example, the table will be defined as:

>    Create Table dbo.Customer (
         ID int,
         Name varchar(20),
         Sales_Group varchar(10));

    SqlTestTarget dataWarehouseDb = new SqlTestTarget("DataWarehouse");
    dataWarehouseDb.MockData("dbo.Customer");

This will result in the following values:
 - ID: 1
 - Name = 'XXXXXXXXXXXXXXXXXXXX'
 - Sales_Group = 'XXXXXXXXXX'
    
