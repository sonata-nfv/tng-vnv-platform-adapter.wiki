This wiki page is part of the [usage documentation](usage-documentation) of the [`tng-vnv-platform-mngr`](https://github.com/sonata-nfv/tng-vnv-platform-mngr) module.

# Context
These are the operations for the sonata adapter of the VnV Platform Manager

```shell
$ curl tng-vnv-platform-mngr/adapters/sonata/users
```
* GET
  This will give the full list of registered users that have access to SP of 'Sonata' type for the VnV Platform Manager
  An example of the result of this command is the following:
```shell
    [
        [
            "luis",
            "luis",
            "son1"
        ],
        [
            "luis2",
            "luis2",
            "son2"
        ]
    ]
```

```shell
$ curl tng-vnv-platform-mngr/adapters/sonata/sps
```
* GET
  This will give the full list of registered SPs of 'Sonata' type for the VnV Platform Manager
  An example of the result of this command is the following:
```shell
    [
        [
            "son1",
            "son1-url",
            "sonata",
            "aaaaaaaaaaaa"
        ],
        [
            "son2",
            "son2-url",
            "sonata",
            "bbbbbbb"
        ]
    ]
```


```shell
$ curl tng-vnv-platform-mngr/adapters/sonata/<name>/services
```
* GET
  This will give the full list of services of 'Sonata' type SP for the VnV Platform Manager
  An example of the result of this command is the following:
```shell
    [

    ]
```

```shell
$ curl tng-vnv-platform-mngr/adapters/sonata/<name>/packages
```
* GET
  This will give the full list of services of 'Sonata' type SP for the VnV Platform Manager
  An example of the result of this command is the following:
```shell
    [

    ]
```