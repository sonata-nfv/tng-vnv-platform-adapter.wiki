This wiki page is part of the [usage documentation](usage-documentation) of the [`tng-vnv-platform-adapter`](https://github.com/sonata-nfv/tng-vnv-platform-adapter) module.


These are the operations for the adapters of the VnV Platform Adapter with the Curator VnV Module

# Getting the package from the VnV catalog and uploading to the SP catalog

## Get the package id

#### tng-vnv-platform-mngr/adapters/packages/<:name>/<:vendor>/<:version>/id

* GET

Gives the 'id' from that package from a Sonata SP

## Download the package

#### tng-vnv-platform-mngr/adapters/packages/<package_id>/download

* GET
  
Download the .tgo package from the VnV Catalog. 

It will be download in /app/packages/<package_id>.tgo


## Opening the package

#### tng-vnv-platform-mngr/adapters/packages/unzip-package'


* POST

Unzip a .tgo package. In this example it will be downloaded to the folder '/app/packages/file'.

IMPORTANT: THIS STEP IS ONLY MANDATORY FOR OSM SP's, FOT EXTRACTING THE .yaml DESCRIPTORS FROM THE .tgo file.


```
    {
        "package":"/app/packages/file.tgo" 
    }
```

## Uploading the package to the Service Platform

For Sonata, the .tgo file can be uploaded directly. For OSM, the .yaml descriptos must be uploaded. First the Functions and later the Services

#### tng-vnv-platform-mngr/adapters/<service_platform>/packages

* POST

Upload a new package to a Sonata SP
```
    {
        "package": "/home/luis/Desktop/repos/tng-y1-demo/tango/eu.5gtango.ns-squid.0.1.tgo"
    }
```



#### tng-vnv-platform-mngr/adapters/<service_platform>/functions'

* POST

Upload a function for a OSM SP.

```
    {
        "function" : "/media/sf_compartida/test_vnfd.yaml",
        "callback": "http://localhost:7000" (OPTIONAL)
    }
```
If the param 'callback' exists, after launching the upload function descriptor, the Platform-Adapter will continue checking for the status of the upload and once it is 'ONBOARDED', it will send a message to the url specified.





#### tng-vnv-platform-mngr/adapters/<service_platform>/services

* POST

Upload a network service descriptor for an OSM SP.

```
    {
        "service" : "/media/sf_compartida/test_nsd.yaml",
        "callback": "http://localhost:7000" (OPTIONAL)
    }
```
If the param 'callback' exists, after launching the upload service descriptor, the Platform-Adapter will continue checking for the status of the upload and once it is 'ONBOARDED', it will send a message to the url specified.





# Instantiating and Terminating Services

After uploading the package, the SDK-Unpackager will put the the descriptors en the correct place. Then we need to retrieve the id of the Service to be able to instantiate it:


## Getting Service id

#### tng-vnv-platform-mngr/adapters/<service_platform>/services/<:name>/<:vendor>/<:version>

* GET

Gives the info about a Service in a Sonata SP



#### tng-vnv-platform-mngr/adapters/<service_platform>/services/<:name>/<:vendor>/<:version>/id

* GET

Gives the 'id' of a Service in a Sonata SP


## Instantiating


#### tng-vnv-platform-mngr/adapters/<service_platform>/instantiations

* POST

Instantiate a Service for that SP

For Sonata
```
    {
        "service_uuid":"86970b5e-0064-457e-b145-22ff13e08f65",
        "name": "instance name" (OPTIONAL)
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


## Terminating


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
        "ns_id" : "3af19e7c-9e64-43c6-af66-795686d96294",
        "callback": "http://my_callback_url:6666" (OPTIONAL)
    }
```

If the param 'callback' exists, after launching the termination, the Platform-Adapter will continue checking for the status of the Service, and once it finished, it will send a message to the url specified.
