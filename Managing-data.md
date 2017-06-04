For programming your own application logic using Mimoto it offers the following services:

*  Data service
*  Output service
*  Selection service


# The data service

Handling data ...

# Defining the entity
The examples on this page will create and manipulate an entity called `article` which was created on the `Data structure` of the CMS at `/mimoto.cms/entities`

[[https://github.com/SebastianKersten/Mimoto/blob/master/documentation/images/example_article_structure.png|alt=Example article structure]]

The following examples show the manipulation of data based on the `article` type:

## Creating an entity
Let's start with creating a new `article`
```
$eNewEntity = Mimoto::service('data')->create('article')
```

## Loading an entity
```
$eExistingEntity = Mimoto::service('data')->get('article', 3);
```

## Selecting entities

### Selection created using the CMS interface, section `selections`:
```
$aEntities = Mimoto::service('data')->select('all_my_articles');
```

### Selecting by using Mimoto's selection feature: 
```
// init
$selection = Mimoto::service('selection')->create();

// setup
$selection->setType('article')
$selection->setProperty('type', 'explainer')

// load
$aEntities = Mimoto::service('data')->select($selection);
```

### Selecting by passing the selection criteria:
```
$aEntities = Mimoto::service('data')->select( ['type' => 'article'] );
```

# Storing data
```
Mimoto::service('data')->store($eEntity)
```

# Deleting an entity
```
Mimoto::service('data')->delete($eEntity);
Mimoto::service('data')->delete('article', 3); (to be implemented)
Mimoto::service('data')->delete($selection); (to be implemented)
```
_Mimoto automatically garbage collects. Every child element data that was connected to this entity that doesn't have another parent entity will be removed as well._


# Publishing an entity (to be implemented)
For this function to e available, and entity will need to have the `hasDraft` property set
```
Mimoto::service('data')->publish($eEntity);
or
Mimoto::service('data')->publish('article', 3);
```