# GetAIAgent200ResponseAgent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**agent_id** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**group** | **str** |  | [optional] 
**system_prompt** | **str** |  | [optional] 
**model_id** | **str** |  | [optional] 
**temperature** | **float** |  | [optional] 
**max_tokens** | **int** |  | [optional] 
**allowed_tools** | **List[str]** |  | [optional] 
**allowed_collections** | **List[str]** |  | [optional] 
**assigned_skills** | **List[str]** |  | [optional] 
**long_context** | **bool** | Whether 1M context window is enabled | [optional] 
**reasoning_effort** | **str** | Reasoning effort (Anthropic effort). Must be one of the levels the model lists in capabilities.effortLevels. Unset uses the caller or model default. | [optional] 
**guardrail_preset** | **str** | Guardrail preset name | [optional] 
**filter_policies** | **List[str]** | Filter policy IDs applied to this agent&#39;s requests (organisation agents) | [optional] 
**mcp_servers** | [**List[ListAIAgents200ResponseAgentsInnerMcpServersInner]**](ListAIAgents200ResponseAgentsInnerMcpServersInner.md) | Attached MCP servers. A platform agent shows its organisation overlay&#39;s attachments. | [optional] 
**response_format** | [**ListAIAgents200ResponseAgentsInnerResponseFormat**](ListAIAgents200ResponseAgentsInnerResponseFormat.md) |  | [optional] 
**is_global** | **bool** | Whether this is a platform-managed global agent | [optional] 
**has_overlay** | **bool** | Whether the requesting org has a per-org overlay for this global agent | [optional] 
**created_by** | **str** |  | [optional] 
**created_at** | **datetime** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 

## Example

```python
from quantcdn.models.get_ai_agent200_response_agent import GetAIAgent200ResponseAgent

# TODO update the JSON string below
json = "{}"
# create an instance of GetAIAgent200ResponseAgent from a JSON string
get_ai_agent200_response_agent_instance = GetAIAgent200ResponseAgent.from_json(json)
# print the JSON string representation of the object
print(GetAIAgent200ResponseAgent.to_json())

# convert the object into a dict
get_ai_agent200_response_agent_dict = get_ai_agent200_response_agent_instance.to_dict()
# create an instance of GetAIAgent200ResponseAgent from a dict
get_ai_agent200_response_agent_from_dict = GetAIAgent200ResponseAgent.from_dict(get_ai_agent200_response_agent_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


