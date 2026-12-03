# DeleteApplicationDatabaseResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** |  | [optional] 
**org_name** | **str** |  | [optional] 
**app_name** | **str** |  | [optional] 
**instance_id** | **str** |  | [optional] 
**status** | **str** |  | [optional] 
**note** | **str** | No final snapshot was taken. | [optional] 

## Example

```python
from quantcdn.models.delete_application_database_response import DeleteApplicationDatabaseResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DeleteApplicationDatabaseResponse from a JSON string
delete_application_database_response_instance = DeleteApplicationDatabaseResponse.from_json(json)
# print the JSON string representation of the object
print(DeleteApplicationDatabaseResponse.to_json())

# convert the object into a dict
delete_application_database_response_dict = delete_application_database_response_instance.to_dict()
# create an instance of DeleteApplicationDatabaseResponse from a dict
delete_application_database_response_from_dict = DeleteApplicationDatabaseResponse.from_dict(delete_application_database_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


