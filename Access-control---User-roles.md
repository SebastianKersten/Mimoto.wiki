Mimoto has the built in feature to create and manage user roles. 

to include in this chapter
- screenshot of admin screen
- some background info on ACL and user roles
- user groups?

# Twig

Check if the user was assigned the built in `superuser` role:
```
{% if Mimoto.user.hasRole('superuser') %}
    // show or do things only a superuser is allowed to
{% endif %}
```

Example: checking multiple custom user roles at once:
```
{% if Mimoto.user.hasRole('author', 'editor') %}
    // show or do things only authors and editors are allowed to
{% endif %}
```

# PHP

Check if the user was assigned the built in `superuser` role:
```
<?php

    if (Mimoto::user()->hasRole('superuser'))
    {
        // show or do things only a superuser is allowed to
    }
?>
```

Example: checking multiple custom user roles at once:
```
<?php
    if (Mimoto::user()->hasRole('author', 'editor')
    {
        // show or do things only authors and editors are allowed to
    }
?>
```