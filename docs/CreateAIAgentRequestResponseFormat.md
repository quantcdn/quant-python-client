# CreateAIAgentRequestResponseFormat

Item output schema for orchestration runs: {type: json, jsonSchema}. Unknown keys are rejected. On update, null removes it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | 
**json_schema** | **object** | A JSON Schema object | 

## Example

```python
from quantcdn.models.create_ai_agent_request_response_format import CreateAIAgentRequestResponseFormat

# TODO update the JSON string below
json = "{}"
# create an instance of CreateAIAgentRequestResponseFormat from a JSON string
create_ai_agent_request_response_format_instance = CreateAIAgentRequestResponseFormat.from_json(json)
# print the JSON string representation of the object
print(CreateAIAgentRequestResponseFormat.to_json())

# convert the object into a dict
create_ai_agent_request_response_format_dict = create_ai_agent_request_response_format_instance.to_dict()
# create an instance of CreateAIAgentRequestResponseFormat from a dict
create_ai_agent_request_response_format_from_dict = CreateAIAgentRequestResponseFormat.from_dict(create_ai_agent_request_response_format_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


