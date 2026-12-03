# ResizeApplicationDatabaseResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** |  | [optional] 
**org_name** | **str** |  | [optional] 
**app_name** | **str** |  | [optional] 
**instance_id** | **str** |  | [optional] 
**role** | **str** |  | [optional] 
**apply_immediately** | **bool** |  | [optional] 
**changes** | [**ResizeApplicationDatabaseResponseChanges**](ResizeApplicationDatabaseResponseChanges.md) |  | [optional] 
**status_url** | **str** | The API path to poll. | [optional] 
**note** | **str** |  | [optional] 

## Example

```python
from quantcdn.models.resize_application_database_response import ResizeApplicationDatabaseResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ResizeApplicationDatabaseResponse from a JSON string
resize_application_database_response_instance = ResizeApplicationDatabaseResponse.from_json(json)
# print the JSON string representation of the object
print(ResizeApplicationDatabaseResponse.to_json())

# convert the object into a dict
resize_application_database_response_dict = resize_application_database_response_instance.to_dict()
# create an instance of ResizeApplicationDatabaseResponse from a dict
resize_application_database_response_from_dict = ResizeApplicationDatabaseResponse.from_dict(resize_application_database_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


