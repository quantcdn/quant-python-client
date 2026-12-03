# CreateEnvironmentRequestDatabaseCopyFrom

Optional. Copy an existing environment's database into the new environment's database. The copy is a database sync that starts once the new database exists; follow it with GET .../sync/database. Needs the trigger_sync permission (and trigger_prod_sync with a write token when the new environment is production), else 403.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_environment** | **str** | The environment to copy the database from. Must exist and must not be the new environment. | 
**mtk_config** | **str** | Optional. Base64 MTK YAML, as the database sync endpoint takes. | [optional] 

## Example

```python
from quantcdn.models.create_environment_request_database_copy_from import CreateEnvironmentRequestDatabaseCopyFrom

# TODO update the JSON string below
json = "{}"
# create an instance of CreateEnvironmentRequestDatabaseCopyFrom from a JSON string
create_environment_request_database_copy_from_instance = CreateEnvironmentRequestDatabaseCopyFrom.from_json(json)
# print the JSON string representation of the object
print(CreateEnvironmentRequestDatabaseCopyFrom.to_json())

# convert the object into a dict
create_environment_request_database_copy_from_dict = create_environment_request_database_copy_from_instance.to_dict()
# create an instance of CreateEnvironmentRequestDatabaseCopyFrom from a dict
create_environment_request_database_copy_from_from_dict = CreateEnvironmentRequestDatabaseCopyFrom.from_dict(create_environment_request_database_copy_from_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


