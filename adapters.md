This wiki page is part of the [usage documentation](usage-documentation) of the [`tng-vnv-platform-mngr`](https://github.com/sonata-nfv/tng-vnv-platform-mngr) module.

# Context
These are the operations for the OSM adapter of the VnV Platform Manager

```shell
tng-vnv-platform-mngr/adapters/<service_platform>/get_type
```
* GET

This gives the type of a service platform.

```shell
tng-vnv-platform-mngr/adapters/<service_platform>/get_host
```
* GET

This gives the host of a service platform.



```shell
tng-vnv-platform-mngradapters/<service_platform>/services
```
* GET

This give the list of the network services of that SP.

* POST

Upload a network service for a OSM SP.

```
    {
        "username":"admin", 
        "password":"admin", 
        "project_id":"admin",
        "service" : "/media/sf_compartida/test_nsd.tar.gz"
    }
```


```shell
tng-vnv-platform-mngr/adapters/<service_platform>/functions'
```
* GET

This give the list of the functions of that SP.


* POST

Upload a function for a OSM SP.

```
    {
        "username":"test", 
        "password":"test", 
        "project_id":"test",
        "function" : "/media/sf_compartida/test_vnfd.tar.gz"
    }
```



```shell
tng-vnv-platform-mngr/adapters/<service_platform>/services/<name>/<vendor>/<version>
```
* GET

Gives the info about a Service in a Sonata SP


```shell
tng-vnv-platform-mngr/adapters/<service_platform>/services/<name>/<vendor>/<version>/id
```
* GET

Gives the 'id' of a Service in a Sonata SP

```shell
tng-vnv-platform-mngr/adapters/<service_platform>/services/<name>/<vendor>/<version>/instantiations
```
* GET

List the instances of a Service in a Sonata SP



```shell
tng-vnv-platform-mngr/adapters/<service_platform>/packages
```
* GET

Gives the packages info from a Sonata SP

* POST

Upload a new package to a Sonata SP
```
    {
        "file" = "/home/luis/Desktop/repos/tng-y1-demo/tango/eu.5gtango.ns-squid.0.1.tgo"
    }
```


```shell
tng-vnv-platform-mngr/adapters/<service_platform>/packages/<name>/<vendor>/<version>
```
* GET

Gives the info from that package from a Sonata SP

* DELETE

Delete from catalog that package from a Sonata SP

```shell
 tng-vnv-platform-mngr/adapters/<service_platform>/packages/<name>/<vendor>/<version>/id
```
* GET

Gives the 'id' from that package from a Sonata SP



```shell
tng-vnv-platform-mngr/adapters/<service_platform>/instantiations/status
```

Gives the info about a deployed Services in OSM SP's

* POST

For OSM
```
    {
        "username":"admin", 
        "password":"admin", 
        "project_id":"admin",
        "ns_id" : "04b8dabf-6cd5-48e2-84d1-793bdf7d07ba"
    }
```



```shell
tng-vnv-platform-mngr/adapters/<service_platform>/instantiations
```
* GET

Gives the instances of that SP

* POST

Instantiate a Service for that SP

For Sonata
```
    {
        "service_uuid":"86970b5e-0064-457e-b145-22ff13e08f65"
    }
```

For OSM
```
    {
        "username":"test", 
        "password":"test", 
        "project_id":"test",
        "nsd_name" : "test_nsd",
        "ns_name" : "test_ns",
        "vim_account" : "OS127"
    }
```

* DELETE

DELETE a Instance for that SP

For Sonata
```
    {
        "instance_uuid":"86970b5e-0064-457e-b145-22ff13e08f65",
        request_type: "TERMINATE_SERVICE"
    }

```

For OSM
```
    {
        "username":"admin", 
        "password":"admin", 
        "project_id":"admin",
        "ns_id" : "3af19e7c-9e64-43c6-af66-795686d96294"
    }
```


```shell
tng-vnv-platform-mngr/adapters/<service_platform>/vims
```

* GET

Gives the info of all Vims for that OSM SP

```shell
tng-vnv-platform-mngr/adapters/<service_platform>/vims/<vim_name>
```

* GET

Gives the info of that Vim for that OSM SP


```shell
tng-vnv-platform-mngr/adapters/<service_platform>/get_token
```

* POST

This gives the service token of an OSM type SP. Also update that SP's service token in the DB,

```
    {
        "username":"admin", 
        "password":"admin", 
        "project_id":"admin"
    }
```
