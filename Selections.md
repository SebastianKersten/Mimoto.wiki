The examples on this page use the `article` entity as described [here](https://github.com/SebastianKersten/Mimoto/wiki/Managing-data#defining-the-entity).

### Selecting all entities of a certain type
```
// init
$selection = Mimoto::service('selection')->create();

// setup
$selection->setType('article')

// load
$aEntities = Mimoto::service('data')->select($selection);
```

### Selecting an entity with a specific id
```
// init
$selection = Mimoto::service('selection')->create();

// setup
$selection->setType('article');
$selection->setId(3);

// load
$aEntities = Mimoto::service('data')->select($selection);
```
1) _This is basically the same as `Mimoto::service('data')->get(..., ...)` but the result will be an array with the requested entity._
2) NOTE - only setting the id and not the type results in an empty selection, because the resulting query `return all items with id=..` doesn't make any sense

### Selecting an the children of a property of an entity with a certain id
```
// init
$selection = Mimoto::service('selection')->create();

// setup
$selection->setType('article');
$selection->setId(3);
$selection->setParentProperty('authors');

// load
$aEntities = Mimoto::service('data')->select($selection);
```

### Selecting all entities with a specific property value
This example return alle entities of the type `article` when their property `type` is set to the value 'explainer' ('explainer' being one of it's possible options. Others options could for instance be: 'normal', 'storyOfTheDay', 'column', 'interview' etc .. this is all part of your specific project configuration)
```
// init
$selection = Mimoto::service('selection')->create();

// setup
$selection->setType('article');
$selection->setProperty('type', 'explainer');

// load
$aEntities = Mimoto::service('data')->select($selection);
```

# Using an entity as a source for a selection
The entity passed as a second parameter with the select method, will be used to extract a possibly missing entity `type` or entity `id`.
```
Mimoto::service('data')->select($selection, $entity);
```

# Combining rules
The following example uses two rules to combine two subsets into one selection. Rules behave like an OR in relation to each other (where properties within a rule behave like AND). The resulting array of this example contains entities of type `article` with either `type=explainer` or `type=column`.

todo - sorting options

```
// init
$selection = Mimoto::service('selection')->create();

// init
$rule1 = $selection->addRule();

// setup
$rule1->setType('article');
$rule1->setProperty('type', 'explainer');

// init
$rule2 = $selection->addRule();

// setup
$rule2->setType('article');
$rule2->setProperty('type', 'column');

// load
$aEntities = Mimoto::service('data')->select($selection);
```

When for instance referencing an entity name or property name, Mimoto supports both a human readable name as string, as well as the id of the specific entity or property. We recommend using the name as reference rather than the id to keep your code readable.