# ApplicationDatabaseInstance


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instance_id** | **str** |  | [optional] 
**role** | **str** |  | [optional] 
**status** | **str** | Poll this for a database being added. | [optional] 
**status_message** | **str** | Why a database failed. | [optional] 
**engine** | **str** |  | [optional] 
**var_class** | **str** | Present for an Aurora Serverless cluster only. Absent: an RDS instance. A serverless database has minAcu, maxAcu and secondsUntilAutoPause and no instanceClass, storageGb, multiAz or pendingModifications; rdsStatus is the cluster status. | [optional] 
**min_acu** | **float** | aurora-serverless only. | [optional] 
**max_acu** | **float** | aurora-serverless only. | [optional] 
**seconds_until_auto_pause** | **int** | aurora-serverless only. | [optional] 
**rds_status** | **str** | The live instance status. Absent when it could not be read. | [optional] 
**endpoint** | **str** |  | [optional] 
**port** | **int** |  | [optional] 
**instance_class** | **str** |  | [optional] 
**storage_gb** | **int** |  | [optional] 
**multi_az** | **bool** |  | [optional] 
**pending_modifications** | [**ApplicationDatabaseInstancePendingModifications**](ApplicationDatabaseInstancePendingModifications.md) |  | [optional] 
**created_at** | **int** | Unix epoch milliseconds. | [optional] 
**retired_at** | **int** | previous only: when it stopped being the active database. | [optional] 
**environments** | **List[str]** | next only: the environments that have a user on this instance. | [optional] 
**environment_credentials_secrets** | [**List[ApplicationDatabaseInstanceEnvironmentCredentialsSecretsInner]**](ApplicationDatabaseInstanceEnvironmentCredentialsSecretsInner.md) | next only: the names of the secrets that hold each environment&#39;s credentials for this instance. Names, never values. | [optional] 
**environment_variables** | **List[str]** | next only: DB_NEXT_HOST, DB_NEXT_PORT, DB_NEXT_DATABASE, DB_NEXT_ENGINE. | [optional] 
**environment_secret_references** | **List[str]** | next only: DB_NEXT_USERNAME and DB_NEXT_PASSWORD, secret references to the per-environment secrets above. Never values. | [optional] 

## Example

```python
from quantcdn.models.application_database_instance import ApplicationDatabaseInstance

# TODO update the JSON string below
json = "{}"
# create an instance of ApplicationDatabaseInstance from a JSON string
application_database_instance_instance = ApplicationDatabaseInstance.from_json(json)
# print the JSON string representation of the object
print(ApplicationDatabaseInstance.to_json())

# convert the object into a dict
application_database_instance_dict = application_database_instance_instance.to_dict()
# create an instance of ApplicationDatabaseInstance from a dict
application_database_instance_from_dict = ApplicationDatabaseInstance.from_dict(application_database_instance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


