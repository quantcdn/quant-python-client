# CreateOrchestrationRequestInputSourceItemsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**item_key** | **str** | Caller-chosen item key, unique within the orchestration. Identifies the item in the batch results. Defaults to &#x60;item-&lt;position&gt;&#x60;. | [optional] 

## Example

```python
from quantcdn.models.create_orchestration_request_input_source_items_inner import CreateOrchestrationRequestInputSourceItemsInner

# TODO update the JSON string below
json = "{}"
# create an instance of CreateOrchestrationRequestInputSourceItemsInner from a JSON string
create_orchestration_request_input_source_items_inner_instance = CreateOrchestrationRequestInputSourceItemsInner.from_json(json)
# print the JSON string representation of the object
print(CreateOrchestrationRequestInputSourceItemsInner.to_json())

# convert the object into a dict
create_orchestration_request_input_source_items_inner_dict = create_orchestration_request_input_source_items_inner_instance.to_dict()
# create an instance of CreateOrchestrationRequestInputSourceItemsInner from a dict
create_orchestration_request_input_source_items_inner_from_dict = CreateOrchestrationRequestInputSourceItemsInner.from_dict(create_orchestration_request_input_source_items_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


