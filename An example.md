# An example

Now we will look at an example showcasing the power of the `.lkv` syntax. Let's suppose we have the following `LeKVar` file:

```ini
[database]
host = postgres
user = my_laptop
database > db1 = fantastic_db
database > db2 = extraordinary_db
database > db3 = incredible_db

[service]
api_key = 123456789

[service.ml]
model = spam-egg-v2
threshold = 0.42

[service.pipeline]
pl_name = floppy-pipeline
arguments = --arg 0.7 --brg 1.3

[other_ml_service]
INCLUDE service.ml.model
api_key = 987654321
```

This is the eqivalent to saying the following in the standard `.ini` syntax:

```ini
[database]
host = postgres
user = my_laptop

[database.db1]
host = postgres
user = my_laptop
database = fantastic_db

[database.db2]
host = postgres
user = my_laptop
database = extraordinary_db

[database.db3]
host = postgres
user = my_laptop
database = incredible_db

[service]
api_key = 123456789

[service.ml]
api_key = 123456789
model = spam-egg-v2
threshold = 0.42

[service.pipeline]
api_key = 123456789
pl_name = floppy-pipeline
arguments = --arg 0.7 --brg 1.3

[other_ml_service]
model = spam-egg-v2
api_key = 987654321
```

From this example it is clear, that there is a lot of redundancy being handled by the inheritance.

> Note, that this could of course be handled by not defining `host` and `user` for example in the `database` subsections, and reading those parameters from the `database` section. However writing it this way allows us to use the `**config['database.db1']` syntax to get all 3 values, while keeping the code clear. The purpose of this package is to achieve this kind of clear config-querying.  

## Demonstration of keywords

To fully demonstrate the keywords, take the following file as an example: 

```ini
[service]
api_key = 123456789
arguments = --arg1 0.7
model = amazing-model

[service_wrapper : service]
RENAME api_key TO service_api_key 
threshold = 0.9

[other_service : service]
ONLY model, arguments
api_key_other = 987654321

[service.params]
AVOID model

[random_section]
INCLUDE service.arguments AS args 
```

This is the eqivalent to saying the following in the standard `.ini` syntax:

```ini
[service]
api_key = 123456789
arguments = --arg1 0.7
model = spam-egg-v2

[service_wrapper]
service_api_key = 123456789
arguments = --arg1 0.7
model = spam-egg-v2
threshold = 0.9

[other_service]
arguments = --arg1 0.7
model = spam-egg-v2
api_key_other = 987654321

[service.params]
api_key = 123456789
arguments = --arg1 0.7

[random_section]
args = --arg1 0.7
```

This example in itself is of course not very useful. However it hopefully demonstrates the purpose and usage of these keywords, and highlights the redundancy that can be saved using them. 