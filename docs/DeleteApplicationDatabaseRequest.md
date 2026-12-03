# DeleteApplicationDatabaseRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**acknowledge_dataloss** | **bool** | Must be true: the database and its automated backups are deleted with no final snapshot. | 

## Example

```python
from quantcdn.models.delete_application_database_request import DeleteApplicationDatabaseRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DeleteApplicationDatabaseRequest from a JSON string
delete_application_database_request_instance = DeleteApplicationDatabaseRequest.from_json(json)
# print the JSON string representation of the object
print(DeleteApplicationDatabaseRequest.to_json())

# convert the object into a dict
delete_application_database_request_dict = delete_application_database_request_instance.to_dict()
# create an instance of DeleteApplicationDatabaseRequest from a dict
delete_application_database_request_from_dict = DeleteApplicationDatabaseRequest.from_dict(delete_application_database_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


