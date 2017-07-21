## DropFakeView Method
Drops a faked view.  This drops the table that was the fake and renames the faked view back to it's original name

    DropFakeView(string schemaAndView)

 - _schemaAndView_: a string that is the view which was faked.  This can be in any of the following forms:
     - [dbo].[MyView]
     - dbo.MyView
     - [MyView]
     - MyView
    If the schema is not specified, 'dbo' is used. 

**Exceptions**  

 - _NullReferenceException_:  thrown if the fake does not exist (the table which is a copy of the view)
 - _Exception_: all other exceptions are throw which may arise from permissions or other sql errors.

**Example**  

The following example drops the table MyView and renames the view MyTable_Faked to MyTable.

    SqlTestTarget dataWarehouseDb = new SqlTestTarget("DataWarehouse");
    dataWarehouseDb.DropFakeView("dbo.MyView");

