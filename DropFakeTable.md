## DropFakeTable Method
Drops a fake fable and renames the faked table back to it's original name. Optionally, it will retrieve a scalar value from the fake before dropping it. Returns an object with that value.

    DropFakeTable(string schemaAndTableName, string getActualSql = "")

 - _schemaAndTableName_: a string that is the table which was faked.  This can be in any of the following forms:
     - [dbo].[MyTable]
     - dbo.MyTable
     - [MyTable]
     - MyTable
    If the schema is not specified, 'dbo' is used.
 - _getActualSql_: an optional string value containing the scalar result from a query against the fake table.  

**Exceptions**  

 - _Exception_: Possible exceptions are permissions for dropping and renaming or that the fake does not exist.  All exceptions are rethrown with context.

**Example**  

The following example drops the table MyTable if it exists and renames the table MyTable_Faked to MyTable.

    SqlTestTarget dataWarehouseDb = new SqlTestTarget("DataWarehouse");
    dataWarehouseDb.DropFakeTable("dbo.MyTable");

The following example queries the fake for a row count before dropping the fake

    SqlTestTarget dataWarehouseDb = new SqlTestTarget("DataWarehouse");
    var actual = dataWarehouseDb.DropFakeTable("dbo.MyTable", "Select Count(*) FROM dbo.MyTable");