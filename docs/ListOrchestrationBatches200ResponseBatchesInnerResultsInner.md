# ListOrchestrationBatches200ResponseBatchesInnerResultsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**item_key** | **str** | The item&#39;s key (caller-chosen, or &#x60;item-&lt;position&gt;&#x60;) | [optional] 
**outcome** | [**ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome**](ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome.md) |  | [optional] 

## Example

```python
from quantcdn.models.list_orchestration_batches200_response_batches_inner_results_inner import ListOrchestrationBatches200ResponseBatchesInnerResultsInner

# TODO update the JSON string below
json = "{}"
# create an instance of ListOrchestrationBatches200ResponseBatchesInnerResultsInner from a JSON string
list_orchestration_batches200_response_batches_inner_results_inner_instance = ListOrchestrationBatches200ResponseBatchesInnerResultsInner.from_json(json)
# print the JSON string representation of the object
print(ListOrchestrationBatches200ResponseBatchesInnerResultsInner.to_json())

# convert the object into a dict
list_orchestration_batches200_response_batches_inner_results_inner_dict = list_orchestration_batches200_response_batches_inner_results_inner_instance.to_dict()
# create an instance of ListOrchestrationBatches200ResponseBatchesInnerResultsInner from a dict
list_orchestration_batches200_response_batches_inner_results_inner_from_dict = ListOrchestrationBatches200ResponseBatchesInnerResultsInner.from_dict(list_orchestration_batches200_response_batches_inner_results_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


