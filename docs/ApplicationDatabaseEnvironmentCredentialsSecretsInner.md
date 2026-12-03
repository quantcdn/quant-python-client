# ApplicationDatabaseEnvironmentCredentialsSecretsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**environment** | **str** |  | [optional] 
**secret_name** | **str** |  | [optional] 

## Example

```python
from quantcdn.models.application_database_environment_credentials_secrets_inner import ApplicationDatabaseEnvironmentCredentialsSecretsInner

# TODO update the JSON string below
json = "{}"
# create an instance of ApplicationDatabaseEnvironmentCredentialsSecretsInner from a JSON string
application_database_environment_credentials_secrets_inner_instance = ApplicationDatabaseEnvironmentCredentialsSecretsInner.from_json(json)
# print the JSON string representation of the object
print(ApplicationDatabaseEnvironmentCredentialsSecretsInner.to_json())

# convert the object into a dict
application_database_environment_credentials_secrets_inner_dict = application_database_environment_credentials_secrets_inner_instance.to_dict()
# create an instance of ApplicationDatabaseEnvironmentCredentialsSecretsInner from a dict
application_database_environment_credentials_secrets_inner_from_dict = ApplicationDatabaseEnvironmentCredentialsSecretsInner.from_dict(application_database_environment_credentials_secrets_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


