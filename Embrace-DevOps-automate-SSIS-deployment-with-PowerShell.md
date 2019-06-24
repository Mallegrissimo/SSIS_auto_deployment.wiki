Welcome to the SSIS_auto_deployment wiki!
# Problem
DevOps, see definition [wiki](https://en.wikipedia.org/wiki/DevOps) and [aws](https://aws.amazon.com/devops/what-is-devops/).
Often the Develop team(**Dev**) wants to deploy the code faster and get feedback of the testing sooner. However, Operation team(**Ops**) wants to have code release to next environment with minimum effort and less impact.


# Prerequisites:
This article assume readers have basic knowledge of [PowerShell](https://docs.microsoft.com/en-us/powershell/scripting/overview) and familiar with [SSIS Catalog](https://docs.microsoft.com/en-us/sql/integration-services/catalog/ssis-catalog) and [Project Depolyment Model](https://docs.microsoft.com/en-us/sql/integration-services/packages/deploy-integration-services-ssis-projects-and-packages?view=sql-server-2017), so I won't go into details of the syntax of PowerShell and SSIS catalog.







Configurable and automation deployment process:
* code should be parameterized driven development and environment ignorant.
* unit testing code should have minimum code coverage and testing data should be able to be moved across environments.




# Automation process solution
Below is the flow of the process:
1. set up Environment config as per environment
2. deploy_sql_script_var_config.ps1 
3. deploy_vars_config.ps1
4. helper functions for power shell
5. deploy DDL scripts for schema changes
6. deploy sql script to set up service account, credential and proxy
7. deploy permission sql script
8. deploy DML scripts 
9. deploy sql script to set up SSIS environment and create variables
10. deploy ISPAC file
11. link SSIS EnvVars to to the package params
12. set up sql agent job to orchestrate steps


## Folder structure for reference

```powershell
#Folder structure for reference
$lib_path        = "$PSScriptRoot/libs/"
$config_path     = "$PSScriptRoot/configs/"
$deployment_path = "$PSScriptRoot/Deployment/"
```
## Configure #1,#2,#3
```powershell
#Configure variables
. ./deploy_env_config.ps1
. $config_path"deploy_vars_config.ps1"
. $config_path"deploy_sql_script_var_config.ps1"
```

## #4 powershell helper functions
```powershell
#powershell helper functions
. $lib_path"deploy_helper_functions.ps1"
```
## 5~8 deploy ddl/dml scripts
```powershell
#deploy ddl/dml scripts
 Write-Host $($MyInvocation.MyCommand.Name) ": Deploying database level ddl scripts"
 execute_sql_script $database_sql_scripts $script_params
 Write-Host $($MyInvocation.MyCommand.Name) ": Deploying database level ddl scripts….Done."
 Write-Host $($MyInvocation.MyCommand.Name) ": Deploying application level ddl scripts"
 execute_sql_script $app_sql_scripts $script_params
 Write-Host $($MyInvocation.MyCommand.Name) ": Deploying application level ddl scripts….Done."
```
## 9 deploy sql script to set up SSIS environment and create variables
```powershell
#deploy sql script to set up SSIS environment and create variables
 Write-Host $($MyInvocation.MyCommand.Name) ": Creating environment and Env Vars ssis_folder_name = " $ssis_folder_name "ssis_folder_description = " $ssis_folder_description
 Write-Host $($MyInvocation.MyCommand.Name) ":"$script_params
 Invoke-Sqlcmd -verbose -AbortOnError -ServerInstance $ssis_srvr -Database $ssis_dbname -InputFile $lib_path"helper_CreateEnv.sql" -Variable $script_params 
 create_ssis_env_vars #This is a function found in deploy_helper_functions.ps1.
```
## 10 deploy ISPAC file
```powershell
#deploy ISPAC file
 $ispac_path=$ispac_filename
 Write-Host $($MyInvocation.MyCommand.Name) ": Deploying SSIS project from " $ispac_path
 Invoke-Sqlcmd -verbose -AbortOnError -ServerInstance $ssis_srvr -Database $ssis_dbname -InputFile $lib_path"helper_deploy_ispac_file.sql" -Variable $script_params
```
##11 Link SSIS EnvVars to to the package params
```powershell
#Link SSIS EnvVars to to the package params
 Write-Host $($MyInvocation.MyCommand.Name) ": Linking Env Vars to SSIS project/package params"
 Write-Host $($MyInvocation.MyCommand.Name) ": $script_params"
 Invoke-Sqlcmd -verbose -AbortOnError -ServerInstance $ssis_srvr -Database $ssis_dbname -InputFile $lib_path"helper_linkEnvVars.sql" -Variable $script_params
 link_params_to_env_vars #This is a function found in deploy_helper_functions.ps1
```
## 12 Create agent job
```powershell
#Create agent job
 Invoke-Sqlcmd -verbose -AbortOnError -ServerInstance $ssis_srvr -Database $ssis_dbname -InputFile $lib_path"helper_sql_job.sql"
 Write-Host $($MyInvocation.MyCommand.Name) ": Create Agent job"
 Invoke-Sqlcmd -verbose -AbortOnError -ServerInstance $ssis_srvr -Database $ssis_dbname -InputFile $lib_path"CreateAgentJob.sql" -Variable $script_params
 add_job_steps #This is a function found in deploy_helper_functions.ps1
```




# License
```
GPL 3.0
```