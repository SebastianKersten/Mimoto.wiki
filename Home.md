# Mimoto
An ultra fast, fluid & realtime data management microframework by _Sebastian Kersten_ 

# Index

1. [Managing data](https://github.com/SebastianKersten/Mimoto/wiki/Managing-data)
2. [Selections](https://github.com/SebastianKersten/Mimoto/wiki/Selections)


# Notes archive (to cleanup)

This project uses **Aimless**, an _Entity Oriented Programming_ protocol, for creating a live updating interface (with the help of Pusher).




##### onUpdate

* mls_id
* mls_template
* mls_value

##### onCreated

* mls_contains
* mls_filter
* mls_template


## Actions


    {
        "trigger": "project.updated",
        "service": "Aimless",
        "request": "dataUpdate",
        "type": "async",
        "config":
        {
            "properties":
            [
                "name", 
                "description",

                "client.name", 
                "agency.name", 
                "projectmanager.name",

                "subprojects"
            ]
        }
    }


## Configurating Mimoto.Aimless.js

Custom events

```javascript
var sEvent = 'project.*.added';
Mimoto.Aimless.subscribe(sEvent, doSomethingOnAdd);

function doSomethingOnAdd(data)
{
    // do something custom
}
```


## Mimoto's modules

[Mimoto.modules.Tabmenu](https://github.com/SebastianKersten/Mimoto.Aimless/wiki/Mimoto.modules.Tabmenu)