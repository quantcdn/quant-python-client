# PromoteApplicationDatabaseResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** |  | [optional] 
**org_name** | **str** |  | [optional] 
**app_name** | **str** |  | [optional] 
**active** | **str** | The database now in use. | [optional] 
**previous** | **str** | The database kept for rollback. Absent when there was none. | [optional] 
**environments** | **List[str]** | Every environment that uses the database. | [optional] 
**redeployed** | **List[str]** | Environments whose service was updated onto a new task definition revision with a forced new deployment. | [optional] 
**redeploy_queued** | **List[str]** | Environments whose redeploy did not fit the request&#39;s time budget and was queued. Not done yet; a failure is only logged. | [optional] 
**redeploy_failed** | [**List[PromoteApplicationDatabaseResponseRedeployFailedInner]**](PromoteApplicationDatabaseResponseRedeployFailedInner.md) | Environments whose redeploy could not be started. The switch is done; they still run the previous revision, which still works. | [optional] 
**up_to_date** | **List[str]** | Environments that needed no redeploy: already on the new revision, or without a running service. | [optional] 
**redeploy_required** | **List[str]** | redeployFailed plus redeployQueued: the environments that still run the previous task definition. | [optional] 
**warnings** | **List[str]** | Environments whose variables could not be updated. Repeat the request. | [optional] 
**note** | **str** |  | [optional] 

## Example

```python
from quantcdn.models.promote_application_database_response import PromoteApplicationDatabaseResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PromoteApplicationDatabaseResponse from a JSON string
promote_application_database_response_instance = PromoteApplicationDatabaseResponse.from_json(json)
# print the JSON string representation of the object
print(PromoteApplicationDatabaseResponse.to_json())

# convert the object into a dict
promote_application_database_response_dict = promote_application_database_response_instance.to_dict()
# create an instance of PromoteApplicationDatabaseResponse from a dict
promote_application_database_response_from_dict = PromoteApplicationDatabaseResponse.from_dict(promote_application_database_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


