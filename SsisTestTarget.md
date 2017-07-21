# SsiTestTarget Class
Interfaces with SSIS to execute packages for unit tests

**Constructor**   

    SsisTestTarget(string ssisServerAppSetting, string packageFolder, string projectName, bool useEnvironment, string environmentFolder = "", string environmentName = "")

 - _ssisServerAppSetting_: a string which identifies the name of a appSetting in the app.config file.  
 - _packageFolder_: a string identifying the folder where the package resides in the SSIS catalog
 - _projectName_: a string identifying the name of the SSIS project
 - _useEnvironment_: a boolean value indicating whether to use an environment
 - _environmentFolder_: (optional) a string identifying the folder in which the environment resides
 - _environmentName_: (optional) a string identifying the name of the environment

**Exceptions**
 - _NullReferenceException_:  thrown if the configuration is not found.

**Methods**  

 - [[ExecutePackage(FileInfo packagePath)|ExecutePackage_FromFileSystem]]
 - [[ExecutePackage(string packageName, bool failOnWarning = true)|ExecutePackage_FromCatalog]]

**Example**

The following example instantiates an instance of SsisTestTarget which has an environment:

    ssisServer = new SsisTestTarget(
                    ssisServerAppSetting: "ssisServer"
                    , packageFolder: "ETL"
                    , projectName: "DataWarehouse"
                    , useEnvironment: true
                    , environmentFolder: "ETL"
                    , environmentName: "DataWarehouse");

The following example instantiates an instance of SsisTestTarget which does not have an environment:

    ssisServer = new SsisTestTarget(
                    ssisServerAppSetting: "ssisServer"
                    , packageFolder: "ETL"
                    , projectName: "DataWarehouse"
                    , useEnvironment: false);
