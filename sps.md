This wiki page is part of the [usage documentation](usage-documentation) of the [`tng-vnv-platform-mngr`](https://github.com/sonata-nfv/tng-vnv-platform-mngr) module.

# Context
These are the operations for the service platforms management of the VnV Platform Manager


## tng-vnv-platform-adapter/service_platforms


* GET
  This will give the full list of registered service platforms for the VnV Platform Manager
  An example of the result of this command is the following:
```shell
[
  {
    "name": "sonata-1",
    "host": "http://4.4.4.4:5845",
    "type": "sonata",
    "username": "admin",
    "password": "admin",
    "project_name": "admin",
    "service_token": "service_token",
    "monitoring_urls": "http://1.1.1.1:8585"
  },
  {
    "name": "osm-1",
    "host": "http://6.6.6.6:3232",
    "type": "sonata",
    "username": "admin",
    "password": "admin",
    "project_name": "admin",
    "service_token": "service_token",
    "monitoring_urls": "monitoring_urls"
  }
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
        "monitoring_urls":http://1.1.1.1:8585”  (OPTIONAL)
    }
```


## tng-vnv-platform-adapter/service_platforms/<:name>

* GET

  This will give the info of a registered SP for the VnV Platform Manager
    An example of the result of this command is the following:
```shell
{
  "name": "sonata-baaaacn",
  "host": "http://qual-sp-bcn.5gtango.eu",
  "type": "sonata",
  "username": "admin",
  "password": "admin",
  "project_name": "admin",
  "service_token": "service_token",
  "monitoring_urls": "http://1.1.1.1:8585"
}
```

* DELETE

  This will delete a registered SP for the VnV Platform Manager

* PATCH

  Change the info about a registered SP.

```shell
{
  "host": "http://qual-sp-bcn.5gtango.eu",
  "type": "sonata",
  "username": "admin",
  "password": "admin",
  "project_name": "admin",
  "service_token": "service_token",
  "monitoring_urls": "http://1.1.1.1:8585"
}
```




