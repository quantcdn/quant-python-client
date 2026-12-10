# ResizeApplicationDatabaseRequest

At least one sizing field: instanceClass, storageGb, multiAz for an RDS instance; minAcu, maxAcu, secondsUntilAutoPause for an Aurora Serverless cluster (`class: aurora-serverless`). The fields of the other class answer 400.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instance_class** | **str** |  | [optional] 
**storage_gb** | **int** | Grows only, by at least 10 %. | [optional] 
**multi_az** | **bool** |  | [optional] 
**apply_immediately** | **bool** | false: in the next maintenance window. Ignored for aurora-serverless (always now). | [optional] [default to True]
**min_acu** | **float** | aurora-serverless only. Steps of 0.5; 0 lets the cluster pause. | [optional] 
**max_acu** | **float** | aurora-serverless only. Steps of 0.5. | [optional] 
**seconds_until_auto_pause** | **int** | aurora-serverless only: idle time before a 0-ACU cluster pauses. | [optional] 

## Example

```python
from quantcdn.models.resize_application_database_request import ResizeApplicationDatabaseRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ResizeApplicationDatabaseRequest from a JSON string
resize_application_database_request_instance = ResizeApplicationDatabaseRequest.from_json(json)
# print the JSON string representation of the object
print(ResizeApplicationDatabaseRequest.to_json())

# convert the object into a dict
resize_application_database_request_dict = resize_application_database_request_instance.to_dict()
# create an instance of ResizeApplicationDatabaseRequest from a dict
resize_application_database_request_from_dict = ResizeApplicationDatabaseRequest.from_dict(resize_application_database_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


