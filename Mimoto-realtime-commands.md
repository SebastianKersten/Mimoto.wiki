Mimoto supports the following

`When`

If a [collection](https://github.com/SebastianKersten/Mimoto.Aimless/wiki/Property-type:-collection)collection 

```
Mimoto.showWhenEmpty(‘’)
Mimoto.hideWhenEmpty(‘’)

Mimoto.showWhenNotEmpty(‘’)
Mimoto.hideWhenNotEmpty(‘’)
```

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

