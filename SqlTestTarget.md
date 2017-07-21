# SqlTestTarget Class
Represents a way to connect to an operate on a SQL database for testing.

**Constructor**   

    SqlTestTarget(string connectionStringConfigName)

 - _connectionStringConfigName_: a string which identifies the name of a connectionsting in the app.config file.  
 For example, "staging" would be used to identify the connectionstring below:

    \<connectionStrings>    
		\<add name="Staging" connectionString="Data Source=.;Initial Catalog=Staging;Provider=sqloledb;Integrated Security=SSPI;"/>    
	\</connectionStrings>    

**Exceptions**
 - _NullReferenceException_:  thrown if the configuration is not found.

**Methods**  

 - [CreateFakeTableShell(string schemaAndTableName, Boolean keepIdentity = false)](https://github.com/MarkWojciechowicz/SqlTest/wiki/CreateFakeTableShell)
 - [CreateFakeView(string schemaAndVew)](https://github.com/MarkWojciechowicz/SqlTest/wiki/CreateFakeView)
 - [DropFakeTable(string schemaAndTableName, string getActualSql = "")](https://github.com/MarkWojciechowicz/SqlTest/wiki/DropFakeTable)
 - [DropFakeView(string schemaAndView)](https://github.com/MarkWojciechowicz/SqlTest/wiki/DropFakeView)
 - [ExecuteAdhoc(string sql)](https://github.com/MarkWojciechowicz/SqlTest/wiki/ExecuteAdhoc)
 - [GetActual(string sql)](https://github.com/MarkWojciechowicz/SqlTest/wiki/GetActual)
 - InsertOneRow(string dbName, string schemaAndTable) _Not yet implemented_

**Example**

    SqlTestTarget dataWarehouseDb = new SqlTestTarget("DataWarehouse");
