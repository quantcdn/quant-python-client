# ProvisionApplicationDatabaseAccepted


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** |  | [optional] 
**org_name** | **str** |  | [optional] 
**app_name** | **str** |  | [optional] 
**instance_id** | **str** |  | [optional] 
**engine** | **str** |  | [optional] 
**status** | **str** |  | [optional] 
**status_url** | **str** | The API path to poll. | [optional] 
**environment_variables** | **List[str]** |  | [optional] 
**environment_secret_references** | **List[str]** | DB_NEXT_USERNAME and DB_NEXT_PASSWORD: secret references into the new database&#39;s own credentials. Never values. | [optional] 
**note** | **str** |  | [optional] 

## Example

```python
from quantcdn.models.provision_application_database_accepted import ProvisionApplicationDatabaseAccepted

# TODO update the JSON string below
json = "{}"
# create an instance of ProvisionApplicationDatabaseAccepted from a JSON string
provision_application_database_accepted_instance = ProvisionApplicationDatabaseAccepted.from_json(json)
# print the JSON string representation of the object
print(ProvisionApplicationDatabaseAccepted.to_json())

# convert the object into a dict
provision_application_database_accepted_dict = provision_application_database_accepted_instance.to_dict()
# create an instance of ProvisionApplicationDatabaseAccepted from a dict
provision_application_database_accepted_from_dict = ProvisionApplicationDatabaseAccepted.from_dict(provision_application_database_accepted_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


