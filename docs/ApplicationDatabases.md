# ApplicationDatabases


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**org_name** | **str** |  | [optional] 
**app_name** | **str** |  | [optional] 
**active** | [**ApplicationDatabaseInstance**](ApplicationDatabaseInstance.md) |  | [optional] 
**next** | [**ApplicationDatabaseInstance**](ApplicationDatabaseInstance.md) |  | [optional] 
**previous** | [**ApplicationDatabaseInstance**](ApplicationDatabaseInstance.md) |  | [optional] 

## Example

```python
from quantcdn.models.application_databases import ApplicationDatabases

# TODO update the JSON string below
json = "{}"
# create an instance of ApplicationDatabases from a JSON string
application_databases_instance = ApplicationDatabases.from_json(json)
# print the JSON string representation of the object
print(ApplicationDatabases.to_json())

# convert the object into a dict
application_databases_dict = application_databases_instance.to_dict()
# create an instance of ApplicationDatabases from a dict
application_databases_from_dict = ApplicationDatabases.from_dict(application_databases_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


