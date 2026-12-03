# ResizeApplicationDatabaseRequest

At least one of instanceClass, storageGb, multiAz.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instance_class** | **str** |  | [optional] 
**storage_gb** | **int** | Grows only, by at least 10 %. | [optional] 
**multi_az** | **bool** |  | [optional] 
**apply_immediately** | **bool** | false: in the next maintenance window. | [optional] [default to True]

## Example

```python
from quantcdn.models.resize_application_database_request import ResizeApplicationDatabaseRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ResizeApplicationDatabaseRequest from a JSON string
resize_application_database_request_instance = ResizeApplicationDatabaseRequest.from_json(json)
# print the JSON string representation of the object
print(ResizeApplicationDatabaseRequest.to_json())

# convert the object into a dict
resize_application_database_request_dict = resize_application_database_request_instance.to_dict()
# create an instance of ResizeApplicationDatabaseRequest from a dict
resize_application_database_request_from_dict = ResizeApplicationDatabaseRequest.from_dict(resize_application_database_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


