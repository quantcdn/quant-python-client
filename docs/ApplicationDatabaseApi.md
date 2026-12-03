# quantcdn.ApplicationDatabaseApi

All URIs are relative to *https://dashboard.quantcdn.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete_application_database**](ApplicationDatabaseApi.md#delete_application_database) | **DELETE** /api/v3/organizations/{organisation}/applications/{application}/database/{instanceId} | Delete a database of an application
[**get_application_database**](ApplicationDatabaseApi.md#get_application_database) | **GET** /api/v3/organizations/{organisation}/applications/{application}/database/{instanceId} | Get one database of an application
[**get_application_databases**](ApplicationDatabaseApi.md#get_application_databases) | **GET** /api/v3/organizations/{organisation}/applications/{application}/database | Get the databases of an application
[**promote_application_database**](ApplicationDatabaseApi.md#promote_application_database) | **POST** /api/v3/organizations/{organisation}/applications/{application}/database/{instanceId}/promote | Make a database the database of an application
[**provision_application_database**](ApplicationDatabaseApi.md#provision_application_database) | **POST** /api/v3/organizations/{organisation}/applications/{application}/database | Add a database to an application
[**resize_application_database**](ApplicationDatabaseApi.md#resize_application_database) | **PATCH** /api/v3/organizations/{organisation}/applications/{application}/database/{instanceId} | Resize a database of an application


# **delete_application_database**
> DeleteApplicationDatabaseResponse delete_application_database(organisation, application, instance_id, delete_application_database_request)

Delete a database of an application

Deletes the pending or previous database. No final snapshot is taken and its automated backups are deleted with it, so the body must set acknowledgeDataloss to true (422 otherwise, nothing is deleted). Take a backup before promoting: a retired database is not reachable through the backups API after the promote. The active database cannot be deleted (409), nor can one while another database operation (including its own provision) holds the application's lock. Needs the delete_applications permission and the cloud:delete scope.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import quantcdn
from quantcdn.models.delete_application_database_request import DeleteApplicationDatabaseRequest
from quantcdn.models.delete_application_database_response import DeleteApplicationDatabaseResponse
from quantcdn.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://dashboard.quantcdn.io
# See configuration.py for a list of all supported configuration parameters.
configuration = quantcdn.Configuration(
    host = "https://dashboard.quantcdn.io"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = quantcdn.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with quantcdn.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = quantcdn.ApplicationDatabaseApi(api_client)
    organisation = 'organisation_example' # str | The organisation ID
    application = 'application_example' # str | The application ID
    instance_id = 'instance_id_example' # str | The database instance identifier
    delete_application_database_request = quantcdn.DeleteApplicationDatabaseRequest() # DeleteApplicationDatabaseRequest | 

    try:
        # Delete a database of an application
        api_response = api_instance.delete_application_database(organisation, application, instance_id, delete_application_database_request)
        print("The response of ApplicationDatabaseApi->delete_application_database:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ApplicationDatabaseApi->delete_application_database: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organisation** | **str**| The organisation ID | 
 **application** | **str**| The application ID | 
 **instance_id** | **str**| The database instance identifier | 
 **delete_application_database_request** | [**DeleteApplicationDatabaseRequest**](DeleteApplicationDatabaseRequest.md)|  | 

### Return type

[**DeleteApplicationDatabaseResponse**](DeleteApplicationDatabaseResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Deletion started, or the instance was already gone |  -  |
**422** | acknowledgeDataloss is missing or not true |  -  |
**400** | The platform refused the body |  -  |
**404** | The application or the database was not found |  -  |
**409** | The database is the active one, another database operation holds the lock (including its own provision), it belongs to another stack, or an environment still needs it (environments lists them: a pending database&#39;s DB_NEXT_* could not yet be withdrawn, or a running revision still uses a previous database). Repeat the request once they are redeployed |  -  |
**500** | The instance is being deleted but clean-up failed part-way. Repeat the request. |  -  |
**502** | The platform could not complete the request |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_application_database**
> ApplicationDatabaseInstance get_application_database(organisation, application, instance_id)

Get one database of an application

Poll this for a database being added: status is provisioning, ready or failed.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import quantcdn
from quantcdn.models.application_database_instance import ApplicationDatabaseInstance
from quantcdn.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://dashboard.quantcdn.io
# See configuration.py for a list of all supported configuration parameters.
configuration = quantcdn.Configuration(
    host = "https://dashboard.quantcdn.io"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = quantcdn.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with quantcdn.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = quantcdn.ApplicationDatabaseApi(api_client)
    organisation = 'organisation_example' # str | The organisation ID
    application = 'application_example' # str | The application ID
    instance_id = 'instance_id_example' # str | The database instance identifier, as returned by the list

    try:
        # Get one database of an application
        api_response = api_instance.get_application_database(organisation, application, instance_id)
        print("The response of ApplicationDatabaseApi->get_application_database:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ApplicationDatabaseApi->get_application_database: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organisation** | **str**| The organisation ID | 
 **application** | **str**| The application ID | 
 **instance_id** | **str**| The database instance identifier, as returned by the list | 

### Return type

[**ApplicationDatabaseInstance**](ApplicationDatabaseInstance.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The database |  -  |
**404** | The application or the database was not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_application_databases**
> ApplicationDatabases get_application_databases(organisation, application)

Get the databases of an application

The active database, the one being added next to it (next) and the one the last promote replaced (previous). Each is null when there is none. No credential value is returned. The application must exist (404 otherwise).

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import quantcdn
from quantcdn.models.application_databases import ApplicationDatabases
from quantcdn.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://dashboard.quantcdn.io
# See configuration.py for a list of all supported configuration parameters.
configuration = quantcdn.Configuration(
    host = "https://dashboard.quantcdn.io"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = quantcdn.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with quantcdn.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = quantcdn.ApplicationDatabaseApi(api_client)
    organisation = 'organisation_example' # str | The organisation ID
    application = 'application_example' # str | The application ID

    try:
        # Get the databases of an application
        api_response = api_instance.get_application_databases(organisation, application)
        print("The response of ApplicationDatabaseApi->get_application_databases:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ApplicationDatabaseApi->get_application_databases: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organisation** | **str**| The organisation ID | 
 **application** | **str**| The application ID | 

### Return type

[**ApplicationDatabases**](ApplicationDatabases.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The databases |  -  |
**404** | The application was not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **promote_application_database**
> PromoteApplicationDatabaseResponse promote_application_database(organisation, application, instance_id)

Make a database the database of an application

Makes the ready database the one every environment, backup, restore and new environment uses, and redeploys each environment onto it (a brief interruption per environment). The previous database is kept, so promoting it again is the rollback. Take a backup before promoting: the retired database is not reachable through the backups API afterwards. Environments are redeployed within about 15 seconds of the call: redeployed, redeployQueued (not done yet), redeployFailed (with a reason) and upToDate list the outcome, and redeployRequired is failed plus queued. Repeating the request only touches environments not yet on the new revision. Refused with 409, changing nothing, when another database operation holds the application's lock, when the database is not ready, when a previous database is still kept (delete it first), when an environment has no user on it or its credentials cannot be read (environments lists them), or when it has no endpoint yet. Needs the delete_applications permission and the cloud:delete scope.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import quantcdn
from quantcdn.models.promote_application_database_response import PromoteApplicationDatabaseResponse
from quantcdn.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://dashboard.quantcdn.io
# See configuration.py for a list of all supported configuration parameters.
configuration = quantcdn.Configuration(
    host = "https://dashboard.quantcdn.io"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = quantcdn.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with quantcdn.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = quantcdn.ApplicationDatabaseApi(api_client)
    organisation = 'organisation_example' # str | The organisation ID
    application = 'application_example' # str | The application ID
    instance_id = 'instance_id_example' # str | The database instance identifier

    try:
        # Make a database the database of an application
        api_response = api_instance.promote_application_database(organisation, application, instance_id)
        print("The response of ApplicationDatabaseApi->promote_application_database:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ApplicationDatabaseApi->promote_application_database: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organisation** | **str**| The organisation ID | 
 **application** | **str**| The application ID | 
 **instance_id** | **str**| The database instance identifier | 

### Return type

[**PromoteApplicationDatabaseResponse**](PromoteApplicationDatabaseResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The database is now the active database |  -  |
**404** | The application or the database was not found |  -  |
**409** | Another database operation holds the lock, not ready, a previous database is still kept, or an environment has no user (or unreadable credentials) on it |  -  |
**502** | The platform could not complete the request |  -  |
**504** | The promote did not answer in time and may have completed. Read the databases, or repeat the promote (it is idempotent) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **provision_application_database**
> ProvisionApplicationDatabaseAccepted provision_application_database(organisation, application, provision_application_database_request)

Add a database to an application

Provisions a second database next to the one the application has and sets up every environment on it. Nothing the running environments use changes: DB_NEXT_HOST, DB_NEXT_PORT, DB_NEXT_DATABASE and DB_NEXT_ENGINE are added, and the existing DB_USERNAME and DB_PASSWORD are valid on both. It answers 202 at once; poll the status URL until status is ready or failed. The new database has its own user and password per environment: the application connects to the old one with DB_* and to the new one with DB_NEXT_* (DB_NEXT_USERNAME and DB_NEXT_PASSWORD are secret references). Take a backup before promoting. Repeating the request after the worker has finished resumes it, or adds an environment created since. Only one database operation runs per application at a time: a second provision, promote or delete answers 409 while one holds the lock, including a repeat of the same provision while its worker is still running. Needs the write_applications permission and the cloud:write scope.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import quantcdn
from quantcdn.models.provision_application_database_accepted import ProvisionApplicationDatabaseAccepted
from quantcdn.models.provision_application_database_request import ProvisionApplicationDatabaseRequest
from quantcdn.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://dashboard.quantcdn.io
# See configuration.py for a list of all supported configuration parameters.
configuration = quantcdn.Configuration(
    host = "https://dashboard.quantcdn.io"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = quantcdn.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with quantcdn.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = quantcdn.ApplicationDatabaseApi(api_client)
    organisation = 'organisation_example' # str | The organisation ID
    application = 'application_example' # str | The application ID
    provision_application_database_request = quantcdn.ProvisionApplicationDatabaseRequest() # ProvisionApplicationDatabaseRequest | 

    try:
        # Add a database to an application
        api_response = api_instance.provision_application_database(organisation, application, provision_application_database_request)
        print("The response of ApplicationDatabaseApi->provision_application_database:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ApplicationDatabaseApi->provision_application_database: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organisation** | **str**| The organisation ID | 
 **application** | **str**| The application ID | 
 **provision_application_database_request** | [**ProvisionApplicationDatabaseRequest**](ProvisionApplicationDatabaseRequest.md)|  | 

### Return type

[**ProvisionApplicationDatabaseAccepted**](ProvisionApplicationDatabaseAccepted.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Provisioning started, resumed, or already in progress |  -  |
**404** | The application was not found |  -  |
**409** | Another database operation holds the application&#39;s lock (operation says which; for a provision in flight the body has instanceId and statusUrl), a different database is already pending, a previous database is still kept, or the identifier is taken. Nothing was changed |  -  |
**422** | The body is invalid |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **resize_application_database**
> ResizeApplicationDatabaseResponse resize_application_database(organisation, application, instance_id, resize_application_database_request)

Resize a database of an application

Changes the instance class, the storage or Multi-AZ of the active, pending (once ready) or previous database. Only fields that differ change; the class and Multi-AZ compare with the value the instance will have (live, or pending for the maintenance window), so the live value withdraws a pending change. A class change restarts the instance (a few minutes without the database, about a minute of failover with Multi-AZ). Storage only grows, by at least 10 %, and can change again only after 6 hours; to make a database smaller, provision a smaller one and promote it. applyImmediately false leaves the change for the maintenance window. RDS applies every pending change with an immediate one, so an immediate request is a 409 while a pending change it does not name exists. Needs the write_applications permission and the cloud:write scope.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import quantcdn
from quantcdn.models.resize_application_database_request import ResizeApplicationDatabaseRequest
from quantcdn.models.resize_application_database_response import ResizeApplicationDatabaseResponse
from quantcdn.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://dashboard.quantcdn.io
# See configuration.py for a list of all supported configuration parameters.
configuration = quantcdn.Configuration(
    host = "https://dashboard.quantcdn.io"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = quantcdn.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with quantcdn.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = quantcdn.ApplicationDatabaseApi(api_client)
    organisation = 'organisation_example' # str | The organisation ID
    application = 'application_example' # str | The application ID
    instance_id = 'instance_id_example' # str | The database instance identifier
    resize_application_database_request = quantcdn.ResizeApplicationDatabaseRequest() # ResizeApplicationDatabaseRequest | 

    try:
        # Resize a database of an application
        api_response = api_instance.resize_application_database(organisation, application, instance_id, resize_application_database_request)
        print("The response of ApplicationDatabaseApi->resize_application_database:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ApplicationDatabaseApi->resize_application_database: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organisation** | **str**| The organisation ID | 
 **application** | **str**| The application ID | 
 **instance_id** | **str**| The database instance identifier | 
 **resize_application_database_request** | [**ResizeApplicationDatabaseRequest**](ResizeApplicationDatabaseRequest.md)|  | 

### Return type

[**ResizeApplicationDatabaseResponse**](ResizeApplicationDatabaseResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The database already has that size. Nothing changed |  -  |
**202** | RDS accepted the change. Poll the database: rdsStatus is modifying until it is done |  -  |
**400** | A shrink, or a storage increase under 10 % |  -  |
**404** | The application or the database was not found |  -  |
**409** | Another database operation holds the lock, the pending database is not ready, the instance is not available, or an immediate request does not name a pending change |  -  |
**422** | The body is invalid |  -  |
**502** | The platform could not complete the request |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

