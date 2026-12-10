# CreateOrchestrationRequestRetryPolicy


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**max_retries** | **int** | Maximum retry attempts per item for agent and tool items (retries 408, 429, 5xx and timeouts) | [optional] [default to 3]
**backoff_ms** | **int** | Base backoff in milliseconds; doubles per retry with jitter, capped at 30 seconds | [optional] [default to 1000]

## Example

```python
from quantcdn.models.create_orchestration_request_retry_policy import CreateOrchestrationRequestRetryPolicy

# TODO update the JSON string below
json = "{}"
# create an instance of CreateOrchestrationRequestRetryPolicy from a JSON string
create_orchestration_request_retry_policy_instance = CreateOrchestrationRequestRetryPolicy.from_json(json)
# print the JSON string representation of the object
print(CreateOrchestrationRequestRetryPolicy.to_json())

# convert the object into a dict
create_orchestration_request_retry_policy_dict = create_orchestration_request_retry_policy_instance.to_dict()
# create an instance of CreateOrchestrationRequestRetryPolicy from a dict
create_orchestration_request_retry_policy_from_dict = CreateOrchestrationRequestRetryPolicy.from_dict(create_orchestration_request_retry_policy_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


