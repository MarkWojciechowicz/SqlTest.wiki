## CreateFakeTableShell Method
Used to create a copy of a table as a fake for unit testing.  When a table is faked, the original table is renamed to \<table name>_Faked.  The fake table is a copy of the original, but it does not have indexes and all of the columns are made nullable.  Default constraints are retained and renamed \<constraint name>_Faked.  The identity column can optionally be retained as well.  

The purpose of a fake table in unit testing is to make setup easier so that you can quickly get to the point of a test.  With a fake, columns that are not part of the test do not need data inserted in them and foreign key relationships do not need to be managed.  This can help to avoid inserting data into several related tables that are not directly involved in the test. 

    CreateFakeTableShell(string schemaAndTableName, Boolean keepIdentity = false)

 - _schemaAndTableName_: a string that is the table to be faked.  This can be in any of the following forms:
     - [dbo].[MyTable]
     - dbo.MyTable
     - [MyTable]
     - MyTable
    If the schema is not specified, 'dbo' is used.
 - _keepIdentity_: an optional boolean value specifying whether to keep an identity attribute.  

**Exceptions**  

 - _Exception_: if target table does not exist, an exception is thrown.  Also, if there is a failure to rename or create the fake.  If the table has already been faked, the fake will be dropped and the fake will be renamed first.

**Example**  

The following example renames the table MyTable to MyTable_Faked and creates a copy.

    SqlTestTarget dataWarehouseDb = new SqlTestTarget("DataWarehouse");
    dataWarehouseDb.CreateFakeTableShell("dbo.MyTable");

The following example creates a fake table which retains the identity column.  The choice of keeping the identity specification lies in whether the table is going to depend on the identity value being added on insert or whether the test should insert a specific value into that column.

    SqlTestTarget dataWarehouseDb = new SqlTestTarget("DataWarehouse");
    dataWarehouseDb.CreateFakeTableShell("dbo.MyTable", true);