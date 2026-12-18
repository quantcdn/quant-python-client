# Application

An application. The fields depend on the route: the list returns appName, organisation, metadata and environments; the single read returns the state of the production environment; create returns the create result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**app_name** | **str** | Application name | 
**organisation** | **str** | Organisation machine name | 
**database** | [**ApplicationDatabase**](ApplicationDatabase.md) |  | [optional] 
**database_endpoint** | **str** | Single read: the endpoint address of the active database instance. Absent when the application has no database. | [optional] [readonly] 
**filesystem** | [**ApplicationFilesystem**](ApplicationFilesystem.md) |  | [optional] 
**filesystem_id** | **str** | Single read: the shared filesystem ID. Absent or null when the application has no filesystem. | [optional] [readonly] 
**cache** | [**ApplicationCache**](ApplicationCache.md) |  | [optional] 
**compose_definition** | [**Compose**](Compose.md) |  | [optional] 
**metadata** | **Dict[str, str]** | Free-form key/value metadata. Maximum 50 pairs. Keys are 1-128 characters, values 0-256 characters. Letters, digits, space and + - &#x3D; . _ : / @ only. Keys starting with &#39;quant:&#39; are reserved. | [optional] 
**metadata_available** | **bool** | Present on the detail response; false when metadata could not be read | [optional] [readonly] 
**status** | **str** | Single read: the status of the production service (for example ACTIVE), or CREATING or FAILED while the application is created. | [optional] [readonly] 
**deployment_status** | **str** | Single read: the state of the latest production deployment. | [optional] [readonly] 
**creation_status** | **str** | Single read: present while the application is created, and after a failed create. | [optional] [readonly] 
**current_step** | **str** | Single read: the create step in progress, while creationStatus is creating. | [optional] [readonly] 
**completed_steps** | **List[str]** | Single read: the create steps that are complete. | [optional] [readonly] 
**error_message** | **str** | Single read: why the create failed, when creationStatus is failed. | [optional] [readonly] 
**deployment_information** | [**List[ApplicationDeploymentInformationInner]**](ApplicationDeploymentInformationInner.md) | Single read: the deployments of the production service, newest first | [optional] [readonly] 
**image_reference** | [**ApplicationImageReference**](ApplicationImageReference.md) |  | [optional] 
**spot_configuration** | [**SpotConfiguration**](SpotConfiguration.md) |  | [optional] 
**container_names** | **List[str]** | List of container names | [optional] [readonly] 
**min_capacity** | **int** | Deprecated: the API does not return this value here. Read minCapacity on the environment. | [optional] 
**max_capacity** | **int** | Deprecated: the API does not return this value here. Read maxCapacity on the environment. | [optional] 
**desired_count** | **int** | Single read: desired task count of the production service | [optional] 
**running_count** | **int** | Single read: running task count of the production service | [optional] 
**environment_names** | **List[str]** | Deprecated: the API does not return this list. Read environments on the list response. | [optional] [readonly] 
**environments** | [**List[ApplicationEnvironmentsInner]**](ApplicationEnvironmentsInner.md) | List response: a summary of each environment | [optional] [readonly] 

## Example

```python
from quantcdn.models.application import Application

# TODO update the JSON string below
json = "{}"
# create an instance of Application from a JSON string
application_instance = Application.from_json(json)
# print the JSON string representation of the object
print(Application.to_json())

# convert the object into a dict
application_dict = application_instance.to_dict()
# create an instance of Application from a dict
application_from_dict = Application.from_dict(application_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


