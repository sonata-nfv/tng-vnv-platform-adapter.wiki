This wiki page is part of the [usage documentation](usage-documentation) of the [`tng-vnv-platform-mngr`](https://github.com/sonata-nfv/tng-vnv-platform-mngr) module.

# Context
These are the operations for the users management of the VnV Platform Manager


```shell
$ curl tng-vnv-platform-mngr/users
```

* GET
  This will give the full list of registered users for the VnV Platform Manager
  An example of the result of this command is the following:
```shell
    [
        [
            "user1", 
            "user1-password", 
            "user1-serviceplatform"
        ], 
        [
            "user2", 
            "user2-password", 
            "user2-serviceplatform"
        ]
    ]
```

* POST
  This will register a new users for the VnV Platform Manager
  An example of the json you can send for this operation is the following:
```shell
    { 
        "username":"paco", 
        "password":"paco-password", 
        "service_platform":"son1" 
    }
```

```shell
$ curl tng-vnv-platform-mngr/users/username
```
* GET
  This will give the info of a registered user for the VnV Platform Manager
    An example of the result of this command is the following:
```shell
    { 
        "username":"paco", 
        "password":"paco-password", 
        "service_platform":"son1" 
    }
```

