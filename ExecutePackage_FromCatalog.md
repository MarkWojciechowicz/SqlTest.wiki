## ExecutePackage Method
Executes an SSIS package from the catalog

    ExecutePackage(string packageName, bool failOnWarning = true)

 - _packageName_: a string representing the name of the package, this can optionally contain the extension `.dtsx`
 - _failOnWarning_: a boolean value indicating if the method should treat warnings as error messages.  The default is true.

**Exceptions**  

 - _Exception_: throws an exception if the status of the package is not success or if there are any error messages.  The parameters and error messages are returned in the error.

<a name="Examples">**Examples**</a>  

The following example executes a package without any setup and checks for warnings and errors.

     SsisTestTarget ssisServer;
     SqlTestTarget staging;

        [SetUp]
        public void Setup()
        {
            ssisServer = new SsisTestTarget(
                    ssisServerAppSetting: "ssisServer"
                    , packageFolder: "ETL"
                    , projectName: "DW"
                    , useEnvironment: true
                    , environmentFolder: "ETL"
                    , environmentName: "DW");

            staging = new SqlTestTarget("Staging");
        }

        [Test]
        public void DwMyPackage_RunPackage_ExecutesWithoutWarningsOrErrors()
        {
            Assert.DoesNotThrow(delegate { ssisServer.ExecutePackage("MyPackage"); });
        }


The following example sets up test data, executes the package and checks that the audit count is being logged correctly.

     SsisTestTarget ssisServer;
     SqlTestTarget staging;

        [SetUp]
        public void Setup()
        {
            ssisServer = new SsisTestTarget(
                    ssisServerAppSetting: "ssisServer"
                    , packageFolder: "ETL"
                    , projectName: "DW"
                    , useEnvironment: true
                    , environmentFolder: "ETL"
                    , environmentName: "DW");

            staging = new SqlTestTarget("Staging");
        }

        [Test]
        public void DwMyPackage_RunPackage_AuditHasCorrectInsertRowCount()
        {
            //Arrange
            staging.ExecuteAdhoc($@"Truncate table etl.Audit;
                                Delete [dbo].[Client];
                                Insert into [dbo].[Client](ClientId, ClientName)
                                    VALUES (1, 'MyTest');");
            //act
            ssisServer.ExecutePackage("MyPackage");

            //Assert
            var result =  staging.GetActual("SELECT InsertRowCount FROM etl.audit where PackageName = 'MyPackage' and TableName = 'Client';");
            Assert.That(result, Is.EqualTo(1));

        }
