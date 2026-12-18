# ApplicationDeploymentInformationInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deployment_id** | **str** | Deprecated: not returned | [optional] 
**task_definition_arn** | **str** | Deprecated: not returned | [optional] 
**created_at** | **datetime** | Deployment creation timestamp | [optional] 
**updated_at** | **datetime** | Last change to the deployment | [optional] 
**status** | **str** | Deployment status: PRIMARY, ACTIVE or INACTIVE | [optional] 
**rollout_state** | **str** | IN_PROGRESS, COMPLETED or FAILED | [optional] 
**rollout_state_reason** | **str** | Why the rollout is in its state | [optional] 
**desired_count** | **int** | Tasks the deployment wants | [optional] 
**pending_count** | **int** | Tasks that are starting | [optional] 
**running_count** | **int** | Tasks that run | [optional] 
**failed_tasks** | **int** | Tasks that failed to start | [optional] 
**image_tag** | **str** | Deprecated: not returned | [optional] 

## Example

```python
from quantcdn.models.application_deployment_information_inner import ApplicationDeploymentInformationInner

# TODO update the JSON string below
json = "{}"
# create an instance of ApplicationDeploymentInformationInner from a JSON string
application_deployment_information_inner_instance = ApplicationDeploymentInformationInner.from_json(json)
# print the JSON string representation of the object
print(ApplicationDeploymentInformationInner.to_json())

# convert the object into a dict
application_deployment_information_inner_dict = application_deployment_information_inner_instance.to_dict()
# create an instance of ApplicationDeploymentInformationInner from a dict
application_deployment_information_inner_from_dict = ApplicationDeploymentInformationInner.from_dict(application_deployment_information_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


