## GetActual Method
Fetches a scalar value for testing a unit test result

    GetActual(string sql)

 - _sql_: a string that is the SQL to be executed to fetch the result.  

> Note: this uses the [OleDbCommand.ExecuteScalar](https://msdn.microsoft.com/en-us/library/system.data.oledb.oledbcommand.executescalar(v=vs.110).aspx) method, which states: "The first column of the first row in the result set, or a null reference if the result set is empty."  Be careful for how the sql statement is constructed if multiple rows can be returned.  It would be advised to do `Top(1) MyColumn ... Order by MyColumn` and force the order by to return the incorrect result if two are possible.  See [Examples](#Examples) below.  
 
**Return Value**
Type: System.Object
This holds the actual result from the query.

**Exceptions**  

 - _Exception_: throws any SQL exceptions with context

<a name="Examples">**Examples**</a>  

The following example tests a customer loading proc.  First it sets up the test by creating a clean version of the customer tables.  Then it inserts test data.  Finally, it calls a proc and then checks the result.  Top and Order By are used to force the old value to be returned if the proc was working incorrectly and just inserted a new row.

    //Arrange
    SqlTestTarget dataWarehouseDb = new SqlTestTarget("DataWarehouse");
    dataWarehouseDb.CreateFakeTableShell("dbo.Customer");
    dataWarehouseDb.CreateFakeTableShell("stage.Customer");
    dataWarehouseDb.ExecuteAdHoc("Insert INTO dbo.Customer(Id, Name) Values(1, 'Old Name')");
    dataWarehouseDb.ExecuteAdHoc("Insert INTO stage.Customer(Id, Name) Values(1, 'New Name')");

    //Act
    dataWarehouseDb.ExecuteAdHoc("exec dbo.Load_Customer");
    
    //Assert
    var actual = dataWarehouseDb.GetActual("SELECT Top(1) Name FROM dbo.Customer Order by Name Desc");
    Assert.That(actual, Is.EqualTo("New Name"));
