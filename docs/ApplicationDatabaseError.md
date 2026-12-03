# ApplicationDatabaseError


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** |  | [optional] 
**operation** | **str** | 409 only: the operation that holds the application&#39;s lock. | [optional] 
**requested** | **str** | 409 only: the operation that was refused. | [optional] 
**instance_id** | **str** | 409 only: the pending or previous database that blocks the request, or the provision in flight. | [optional] 
**status_url** | **str** | 409 only: for a provision in flight, the path to poll on the platform (this API serves it at the database route). | [optional] 
**environments** | **List[str]** | Promote 409 only: the environments that have no user, or unreadable credentials, on the instance. | [optional] 
**errors** | **List[str]** | Delete 500 only: what could not be cleaned up. | [optional] 

## Example

```python
from quantcdn.models.application_database_error import ApplicationDatabaseError

# TODO update the JSON string below
json = "{}"
# create an instance of ApplicationDatabaseError from a JSON string
application_database_error_instance = ApplicationDatabaseError.from_json(json)
# print the JSON string representation of the object
print(ApplicationDatabaseError.to_json())

# convert the object into a dict
application_database_error_dict = application_database_error_instance.to_dict()
# create an instance of ApplicationDatabaseError from a dict
application_database_error_from_dict = ApplicationDatabaseError.from_dict(application_database_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


