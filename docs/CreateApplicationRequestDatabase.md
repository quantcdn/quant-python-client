# CreateApplicationRequestDatabase

Optional database configuration. class rds-instance (default): an RDS instance sized by instanceClass, storageGb, multiAz. class aurora-serverless: one Aurora Serverless v2 cluster shared by all the application's environments; it scales from 0 ACU (pauses after 300 s idle) to maxAcu, and instanceClass, storageGb and multiAz do not apply. The first connection after a pause takes some seconds: the app must retry it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_class** | **str** | The database class. | [optional] [default to 'rds-instance']
**max_acu** | **float** | aurora-serverless only: the capacity ceiling in ACUs, in steps of 0.5. | [optional] [default to 4]
**engine** | **str** | Database engine type (MySQL 8.4, Postgres) | [optional] [default to 'mysql']
**instance_class** | **str** | Database instance class. Burstable db.t4g.micro to db.t4g.2xlarge, or dedicated-CPU db.m7g.large, db.m7g.xlarge, db.m7g.2xlarge. | [optional] [default to 'db.t4g.micro']
**storage_gb** | **int** | Allocated storage in GiB. Storage autoscaling is on, up to 1000. | [optional] [default to 20]
**multi_az** | **bool** | Enable Multi-AZ deployment (higher availability and cost) | [optional] [default to False]

## Example

```python
from quantcdn.models.create_application_request_database import CreateApplicationRequestDatabase

# TODO update the JSON string below
json = "{}"
# create an instance of CreateApplicationRequestDatabase from a JSON string
create_application_request_database_instance = CreateApplicationRequestDatabase.from_json(json)
# print the JSON string representation of the object
print(CreateApplicationRequestDatabase.to_json())

# convert the object into a dict
create_application_request_database_dict = create_application_request_database_instance.to_dict()
# create an instance of CreateApplicationRequestDatabase from a dict
create_application_request_database_from_dict = CreateApplicationRequestDatabase.from_dict(create_application_request_database_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


