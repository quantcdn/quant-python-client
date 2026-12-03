# CreateEnvironmentRequestDatabase

Optional database settings for the new environment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**copy_from** | [**CreateEnvironmentRequestDatabaseCopyFrom**](CreateEnvironmentRequestDatabaseCopyFrom.md) |  | [optional] 

## Example

```python
from quantcdn.models.create_environment_request_database import CreateEnvironmentRequestDatabase

# TODO update the JSON string below
json = "{}"
# create an instance of CreateEnvironmentRequestDatabase from a JSON string
create_environment_request_database_instance = CreateEnvironmentRequestDatabase.from_json(json)
# print the JSON string representation of the object
print(CreateEnvironmentRequestDatabase.to_json())

# convert the object into a dict
create_environment_request_database_dict = create_environment_request_database_instance.to_dict()
# create an instance of CreateEnvironmentRequestDatabase from a dict
create_environment_request_database_from_dict = CreateEnvironmentRequestDatabase.from_dict(create_environment_request_database_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


