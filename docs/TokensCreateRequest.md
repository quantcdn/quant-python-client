# TokensCreateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Name for the token | 
**preset** | **str** | Preset scope bundle | [optional] 
**scopes** | **List[str]** | Individual scopes (mutually exclusive with preset) | [optional] 
**projects** | **List[int]** | Project IDs to restrict this token to | [optional] 
**applications** | **List[str]** | Quant Cloud application names to restrict this token to. The token can then reach only these applications and their environments. Each application must exist in the organization. | [optional] 
**expires_in** | **str** | Token expiration period | [optional] 

## Example

```python
from quantcdn.models.tokens_create_request import TokensCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of TokensCreateRequest from a JSON string
tokens_create_request_instance = TokensCreateRequest.from_json(json)
# print the JSON string representation of the object
print(TokensCreateRequest.to_json())

# convert the object into a dict
tokens_create_request_dict = tokens_create_request_instance.to_dict()
# create an instance of TokensCreateRequest from a dict
tokens_create_request_from_dict = TokensCreateRequest.from_dict(tokens_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


