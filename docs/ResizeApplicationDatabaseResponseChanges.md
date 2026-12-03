# ResizeApplicationDatabaseResponseChanges

The fields that change: only those that differ from the live instance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instance_class** | **str** |  | [optional] 
**storage_gb** | **int** |  | [optional] 
**multi_az** | **bool** |  | [optional] 

## Example

```python
from quantcdn.models.resize_application_database_response_changes import ResizeApplicationDatabaseResponseChanges

# TODO update the JSON string below
json = "{}"
# create an instance of ResizeApplicationDatabaseResponseChanges from a JSON string
resize_application_database_response_changes_instance = ResizeApplicationDatabaseResponseChanges.from_json(json)
# print the JSON string representation of the object
print(ResizeApplicationDatabaseResponseChanges.to_json())

# convert the object into a dict
resize_application_database_response_changes_dict = resize_application_database_response_changes_instance.to_dict()
# create an instance of ResizeApplicationDatabaseResponseChanges from a dict
resize_application_database_response_changes_from_dict = ResizeApplicationDatabaseResponseChanges.from_dict(resize_application_database_response_changes_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


