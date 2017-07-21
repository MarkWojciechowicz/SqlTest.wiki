## CreateFakeView Method
Renames the target view as \<view name>_faked and creates a table based off of the metadata of the view.  All columns are nullable.  Faking a view in a unit test is a quick setup method to avoid inserting rows into all the participating tables.  This makes sense when your view is a data source and not the subject of the test.

    CreateFakeView(string schemaAndVew)

 - schemaAndView: a string that is the view to be faked. This can be in any of the following forms:
   - [dbo].[MyView]
   - dbo.MyView
   - [MyView]
   - MyView If the schema is not specified, 'dbo' is used.

**Exceptions**
 - Exception: if target view does not exist, an exception is thrown. Also, if there is a failure to rename or create the fake. If the view has already been faked, the fake will be dropped and a new fake will be created.

**Example**

The following example renames the table MyView to MyView_Faked and creates a copy.

    SqlTestTarget dataWarehouseDb = new SqlTestTarget("DataWarehouse");
    dataWarehouseDb.CreateFakeView("dbo.MyTable");
