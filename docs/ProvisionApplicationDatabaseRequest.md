# ProvisionApplicationDatabaseRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**engine** | **str** |  | 
**instance_class** | **str** |  | [optional] [default to 'db.t4g.micro']
**storage_gb** | **int** | Allocated storage in GiB. Storage autoscaling is on, up to 1000. | [optional] [default to 20]
**multi_az** | **bool** |  | [optional] [default to False]

## Example

```python
from quantcdn.models.provision_application_database_request import ProvisionApplicationDatabaseRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ProvisionApplicationDatabaseRequest from a JSON string
provision_application_database_request_instance = ProvisionApplicationDatabaseRequest.from_json(json)
# print the JSON string representation of the object
print(ProvisionApplicationDatabaseRequest.to_json())

# convert the object into a dict
provision_application_database_request_dict = provision_application_database_request_instance.to_dict()
# create an instance of ProvisionApplicationDatabaseRequest from a dict
provision_application_database_request_from_dict = ProvisionApplicationDatabaseRequest.from_dict(provision_application_database_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


