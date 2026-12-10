# ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | [optional] 
**output** | **object** | The item&#39;s result. Present when &#x60;status&#x60; is &#x60;succeeded&#x60;. | [optional] 
**error** | [**ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcomeError**](ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcomeError.md) |  | [optional] 

## Example

```python
from quantcdn.models.list_orchestration_batches200_response_batches_inner_results_inner_outcome import ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome

# TODO update the JSON string below
json = "{}"
# create an instance of ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome from a JSON string
list_orchestration_batches200_response_batches_inner_results_inner_outcome_instance = ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome.from_json(json)
# print the JSON string representation of the object
print(ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome.to_json())

# convert the object into a dict
list_orchestration_batches200_response_batches_inner_results_inner_outcome_dict = list_orchestration_batches200_response_batches_inner_results_inner_outcome_instance.to_dict()
# create an instance of ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome from a dict
list_orchestration_batches200_response_batches_inner_results_inner_outcome_from_dict = ListOrchestrationBatches200ResponseBatchesInnerResultsInnerOutcome.from_dict(list_orchestration_batches200_response_batches_inner_results_inner_outcome_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


