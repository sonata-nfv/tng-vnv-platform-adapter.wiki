This wiki page is part of the [usage documentation](usage-documentation) of the [`tng-vnv-platform-mngr`](https://github.com/sonata-nfv/tng-vnv-platform-mngr) module.

# Context
These are the operations for the service platforms management of the VnV Platform Manager


## tng-vnv-platform-adapter/service_platforms


* GET
  This will give the full list of registered service platforms for the VnV Platform Manager
  An example of the result of this command is the following:
```shell
    [
      [
        "osm1",
        "http://192.168.137.48",
        "osm",
        "admin",
        "admin",
        "admin",
        "aaaaaaaaaaaa"
      ],
      [
        "sonata1",
        "http://192.168.137.44",
        "sonata",
        "sonata",
        "sonata",
        "sonata",
        "aaaaaaaaaaaa"
      ]
    ]
```

* POST

  This will register a new SP for the VnV Platform Manager
  An example of the json you can send for this operation is the following:
```shell
    { 
        "name":"sonata3", 
        "host":"http://192.168.137.44", 
        "type":"sonata",
        "username":"sonata",
        "password":"sonata",
        "project_name": "sonata",
        "service_token":"aaaaaaaaaaaa" 
    }
```


## tng-vnv-platform-adapter/service_platforms/<:name>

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





