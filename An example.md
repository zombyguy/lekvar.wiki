# An example

Now we will look at an example showcasing the power of the `.lkv` syntax. Let's suppose we have the following `LeKVar` file:

```ini
[database]
host = db_host
user = db_user
database > db1 = db1_name
database > db2 = db2_name
database > db3 = db3_name

[service]
api_key = my_api_key

[service.ml]
model = super_ml_model_1
threshold = 0.42

[service.pipeline]
pl_name = my_pipeline
arguments = --arg 0.7 --brg 1.3

[other_ml_service]
INCLUDE service.ml.model
api_key = other_service_api_key
```

This is the eqivalent to saying the following in the standard `.ini` syntax:

```ini
[database]
host = db_host
user = db_user

[database.db1]
host = db_host
user = db_user
database = db1_name

[database.db2]
host = db_host
user = db_user
database = db2_name

[database.db3]
host = db_host
user = db_user
database = db3_name

[service]
api_key = my_api_key

[service.ml]
api_key = my_api_key
model = super_ml_model_1
threshold = 0.42

[service.pipeline]
api_key = my_api_key
pl_name = my_pipeline
arguments = --arg 0.7 --brg 1.3

[other_ml_service]
model = super_ml_model_1
api_key = other_service_api_key
```

From this example it is clear, that there is a lot of redundancy being handled by the inheritance.

> Note, that this could of course be handled by not defining `host` and `user` for example in the `database` subsections, and reading those parameters from the `database` section. However writing it this way allows us to use the `**config['database.db1']` syntax to get all 3 values, while keeping the code clear. The purpose of this package is to achieve this kind of clear config-querying.  