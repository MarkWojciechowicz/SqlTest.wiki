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

 - [ExecuteAdhoc(string sql)](https://github.com/MarkWojciechowicz/SqlTest/wiki/SqlTestTarget.ExecuteAdhoc)
 - GetActual(string sql)
 - InsertOneRow(string dbName, string schemaAndTable) _Not yet implemented_
 - CreateFakeTableShell(string schemaAndTableName, Boolean keepIdentity = false)
 - DropFakeTable(string schemaAndTableName, string getActualSql = "")
 - CreateFakeView(string schemaAndVew)
 - DropFakeView(string schemaAndView)

**Example**

    SqlTestTarget dataWarehouseDb = new SqlTestTarget("DataWarehouse");
