Mimoto supports the following



**Mimoto.isEmpty**

Check if a property of the entity is empty
- sPropertyName = The name of the property

Example
```
<div class="button {% if Mimoto.isEmpty('label') %}button--empty{% endif %}">
    Go do it, now!
</div>
```


On page render and realtime

`When`

If a [collection](https://github.com/SebastianKersten/Mimoto.Aimless/wiki/Property-type:-collection) ...

```
Mimoto.showWhenEmpty(‘’)
Mimoto.hideWhenEmpty(‘’)

Mimoto.showWhenNotEmpty(‘’)
Mimoto.hideWhenNotEmpty(‘’)
```

--- Show example of explanation about startup info and actual data

Mimoto.showWhenEquals(‘type’, ‘regular’)
Mimoto.hideWhenEquals(‘type’, ‘regular’)

Mimoto.styleWhenEquals(‘type’, ‘regular’, ‘background-color:#ff9900’)
Mimoto.classWhenEquals(‘type’, ‘regular’, ‘your-bam-class’)

> Mimoto.styleWhenEquals(‘subprojects.{type=x}’, 2, ‘background-color:#ff9900’)

> Mimoto.styleWhenGreater




#subprojects = collection
	#subproject type = x
	#subproject type = y
	#subproject type = x



Mimoto.styleWhenEquals(‘parent, ‘regular’, ‘background-color:#ff9900’)


Mimoto.loadWhenEquals(‘type’, ‘explainer’, ‘/your/api/with/html/output’)

