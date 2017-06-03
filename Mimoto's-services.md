For programming your own application logic using Mimoto it offers the following services:

*  Data service
*  Output service
*  Selection service

# The data service

Handling data ...

```
$eNewEntity = Mimoto::service('data')->create($sYourCustomEntityName)

Mimoto::service('data')->get($sYourCustomEntityName, $nEntityId)
```

Storing data
```Mimoto::service('data')->store($eEntity)```
