# Selecting all entities of a certain type
```
// init
$selection = Mimoto::service('selection')->create();

// setup
$selection->setType('article')

// load
$aEntities = Mimoto::service('data')->select($selection);
```

# Selecting an entity wit a certain id
```
// init
$selection = Mimoto::service('selection')->create();

// setup
$selection->setType('article');
$selection->setId(3);

// load
$aEntities = Mimoto::service('data')->select($selection);
```
_This is basically the same as `Mimoto::service('data')->get(..., ...)` but the result will be an array with the requested entity._

