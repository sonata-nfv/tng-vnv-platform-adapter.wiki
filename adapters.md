This wiki page is part of the [usage documentation](usage-documentation) of the [`tng-vnv-platform-adapter`](https://github.com/sonata-nfv/tng-vnv-platform-adapter) module.

# Context
These are the operations for the adapters of the VnV Platform Adapter


#### tng-vnv-platform-mngr/adapters/<service_platform>/get_type

* GET

This gives the type of a service platform.


#### tng-vnv-platform-mngr/adapters/<service_platform>/get_host

* GET

This gives the host of a service platform.




#### tng-vnv-platform-mngr/adapters/<service_platform>/services

* GET

This give the list of the network services of that SP.

* POST

Upload a network service descriptor for an OSM SP.

```
    {
        "service" : "/media/sf_compartida/test_nsd.yaml",
        "callback": "http://localhost:7000" (OPTIONAL)
    }
```
If the param 'callback' exists, after launching the upload service descriptor, the Platform-Adapter will continue checking for the status of the upload and once it is 'ONBOARDED', it will send a message to the url specified.


#### tng-vnv-platform-mngr/adapters/<service_platform>/functions'

* GET

This give the list of the functions of that SP.


* POST

Upload a function for a OSM SP.

```
    {
        "function" : "/media/sf_compartida/test_vnfd.yaml",
        "callback": "http://localhost:7000" (OPTIONAL)
    }
```
If the param 'callback' exists, after launching the upload function descriptor, the Platform-Adapter will continue checking for the status of the upload and once it is 'ONBOARDED', it will send a message to the url specified.



#### tng-vnv-platform-mngr/adapters/<service_platform>/services/<:name>/<:vendor>/<:version>

* GET

Gives the info about a Service in a Sonata SP



#### tng-vnv-platform-mngr/adapters/<service_platform>/services/<:name>/<:vendor>/<:version>/id

* GET

Gives the 'id' of a Service in a Sonata SP




#### tng-vnv-platform-mngr/adapters/<service_platform>/services/<:name>/<:vendor>/<:version>/instantiations

* GET

List the instances of a Service in a Sonata SP




#### tng-vnv-platform-mngr/adapters/<service_platform>/packages

* GET

Gives the packages info from a Sonata SP

* POST

Upload a new package to a Sonata SP
```
    {
        "package": "/home/luis/Desktop/repos/tng-y1-demo/tango/eu.5gtango.ns-squid.0.1.tgo"
    }
```



#### tng-vnv-platform-mngr/adapters/<service_platform>/packages/<:name>/<:vendor>/<:version>

* GET

Gives the info from that package from a Sonata SP

* DELETE

Delete from catalog that package from a Sonata SP


#### tng-vnv-platform-mngr/adapters/<service_platform>/packages/<:name>/<:vendor>/<:version>/id

* GET

Gives the 'id' from that package from a Sonata SP




#### tng-vnv-platform-mngr/adapters/<service_platform>/instantiations/status


Gives the info about a deployed Services in OSM SP's

* POST

For OSM
```
    {
        "ns_id" : "04b8dabf-6cd5-48e2-84d1-793bdf7d07ba"
    }
```




#### tng-vnv-platform-mngr/adapters/<service_platform>/instantiations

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
        "nsd_name" : "test_nsd",
        "ns_name" : "test_ns",
        "vim_account" : "OS127",
        "callback": "http://my_callback_url:6666" (OPTIONAL)
    }
```

If the param 'callback' exists, after launching the instantiation, the Platform-Adapter will continue checking for the status of the Service, and once it is 'ACTIVE', it will send a message to the url specified.


#### tng-vnv-platform-mngr/adapters/<service_platform>/instantiations/terminate

* POST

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
        "ns_id" : "3af19e7c-9e64-43c6-af66-795686d96294",
        "callback": "http://my_callback_url:6666" (OPTIONAL)
    }
```

If the param 'callback' exists, after launching the termination, the Platform-Adapter will continue checking for the status of the Service, and once it finished, it will send a message to the url specified.



#### tng-vnv-platform-mngr/adapters/<service_platform>/vims


* GET

Gives the info of all Vims for that OSM SP


#### tng-vnv-platform-mngr/adapters/<service_platform>/vims/<:vim_name>


* GET

Gives the info of that Vim for that OSM SP



#### tng-vnv-platform-mngr/adapters/<service_platform>/get_token


* POST

This gives the service token of an OSM type SP. Also update that SP's service token in the DB,

```
    {
        "username":"admin", 
        "password":"admin", 
        "project_id":"admin"
    }
```

#### tng-vnv-platform-mngr/adapters/packages/<package_id>/download

* GET
  
Download the .tgo package from the VnV Catalog

#### tng-vnv-platform-mngr/adapters/packages/unzip-package'

* POST

Unzip a .tgo package. In this example it will be downloaded to '/app/packages/file'.

```
    {
        "package":"/app/packages/file.tgo" 
    }
```

#### tng-vnv-platform-mngr/adapters/<service_platform>/instantiations/< id >/monitoring

* GET

Retrieve the instance's info needed by the monitoring manager.


#### tng-vnv-platform-mngr/adapters/<service_platform>/instantiations/< id >/ips'

* GET

Retrieve and OSM instance's  IPs



