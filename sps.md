This wiki page is part of the [usage documentation](usage-documentation) of the [`tng-vnv-platform-mngr`](https://github.com/sonata-nfv/tng-vnv-platform-mngr) module.

# Context
These are the operations for the service platforms management of the VnV Platform Manager

```shell
$ curl tng-vnv-platform-mngr/sps
```

* GET
  This will give the full list of registered service platforms for the VnV Platform Manager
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

* POST
  This will register a new SP for the VnV Platform Manager
  An example of the json you can send for this operation is the following:
```shell
    { 
        "name":"son1", 
        "host":"son1-url", 
        "type":"sonata",
        "service_token":"aaaaaaaaaaaa" 
    }
```

```shell
$ curl tng-vnv-platform-mngr/sps/<name>
```
* GET
  This will give the info of a registered SP for the VnV Platform Manager
    An example of the result of this command is the following:
```shell
    [
        [
            "son1", 
            "son1-url", 
            "sonata", 
            "aaaaaaaaaaaa"
        ]
    ]
```

```shell
$ curl tng-vnv-platform-mngr/sps/type/<type>
```
* GET
  This will give the info of a registered SP of type <type> for the VnV Platform Manager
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
$ curl tng-vnv-platform-mngr/sps/<name>/token
```
* GET
  This will give the service token of a registered SP of name <name> for the VnV Platform Manager
    An example of the result of this command is the following:
```shell
    [
        [
            "aaaaaaaaaaaa"
        ]
    ]
```




