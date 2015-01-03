ColaScript supports exits CommonJS modules and have syntax to create them.

With `@import` command you can import modules:

```JavaScript
@import 'sugar' // import into root scope
@import 'fs' as fs
@import dirname from 'path'
@import print as echo, prompt as ask, test from 'mylib'
		
String code = fs.readFileSync(dirname(filePath) + "/main.cola", "utf8");
echo("hello!");
```

With `@export` command you can export and re-export components:

```JavaScript		
Object hash = {};
Array users = [];
		
@export hash as _, users
@export each as forEach from "underscore"
@export "mylib" // re-export all
```