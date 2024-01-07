# Home

Welcome to  the LeKVar documentation

LeKVar is a simple configuration parsing library extending on convetional `.ini` syntax with inheritance. It builds on the `configparser` library. 

## Features
- Supports standard `configparser` syntax.
- Allows to express complex inheritance

## Example usage

Let's look at the following example `config.lkv` file:

```ini
[connection]
user = admin
password = admin

[connection.db1]
database_name = example_database_1

[connection.db2]
database_name = example_database_2
```

We can now load this config file with the usual configparser syntax:

```python
>>> config = Lekvar()
>>> config.read("config.lkv")
```

For the basic querying of the config data, we refer to the [`configparser` documentation](https://docs.python.org/3/library/configparser.html). The main added benefit over using `configparser` is, that now we can query the `user` attribute of `connection.db1`:

```python
>>> config["connection.db1"]["user"]
'admin'
```

Furthermore, since `Section`s now contain the inherited variables, they show up when unpacking the section, which means a function like this:

```python
def connect(user, password, database_name):
    # some connection handling
    return database_connection
```
may be used with the following, more concise syntax:
```python
>>> conn_db1 = connect(**config["connection.db1"])
>>> conn_db2 = connect(**config["connection.db2"])
```

For more syntactic features we refer to the [`.lkv` specification]('.lkv'%20specification.md) part of the wiki

## Known problems, TODOs

Currently, Lekvar is meant to be used in a read-only fashion, meaning values should not be modified, and the variable cannot be written to a file. Most places, these are enforced by raising a `NotImplementedError`.

Advanced `configparser` features, such as converters or interpolation is not yet supported.