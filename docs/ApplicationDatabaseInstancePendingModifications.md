# ApplicationDatabaseInstancePendingModifications

A resize RDS has accepted but not applied yet. Absent when there is none.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instance_class** | **str** |  | [optional] 
**storage_gb** | **int** |  | [optional] 
**multi_az** | **bool** |  | [optional] 

## Example

```python
from quantcdn.models.application_database_instance_pending_modifications import ApplicationDatabaseInstancePendingModifications

# TODO update the JSON string below
json = "{}"
# create an instance of ApplicationDatabaseInstancePendingModifications from a JSON string
application_database_instance_pending_modifications_instance = ApplicationDatabaseInstancePendingModifications.from_json(json)
# print the JSON string representation of the object
print(ApplicationDatabaseInstancePendingModifications.to_json())

# convert the object into a dict
application_database_instance_pending_modifications_dict = application_database_instance_pending_modifications_instance.to_dict()
# create an instance of ApplicationDatabaseInstancePendingModifications from a dict
application_database_instance_pending_modifications_from_dict = ApplicationDatabaseInstancePendingModifications.from_dict(application_database_instance_pending_modifications_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


