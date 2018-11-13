This wiki page is part of the [usage documentation](usage-documentation) of the [`tng-vnv-platform-mngr`](https://github.com/sonata-nfv/tng-vnv-platform-mngr) module.

# Context
These are simple operation to check some info and the connectivity with the application.

# Check connectivity

```shell
$ curl tng-vnv-platform-mngr/pings
```
An example of the result of this command is the following:
```shell
{
  "alive_since": "2018-07-18 10:00:00 UTC"
}
```



# Platform Manager description

```shell
$ curl tng-vnv-platform-mngr/pm
```
An example of the result of this command is the following:
```shell
{
  "Description": "VnV Platform Manager"
}
```
