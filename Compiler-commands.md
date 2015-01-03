- `@require` pushes required code to front

```JavaScript
@require "./library/jquery.js" "./library/underscore.js" 
```
		
- `@include` inserts included code at `@include` place

```JavaScript		
@include "./app/my.js"
```
		
- `@use` enables one of mods

```JavaScript
@use strict
@use asm
@use closure
```
		
`@use closure` wrapping code in closure:

```JavaScript	
// cola
		
@use closure
		
var app = angular.module('app', []);
		
// js
		
(function(){
    var app = angular.module('app', []);
})(); 
```

Also you can use multiple closures in one file:

```JavaScript
@use closure {
    int a = 123;
}
		
@use closure {
    int a = 321;
}
```

- `@use client` and `@use server` commands to separate code
- `@import` and `@export` commands to work with CommonJS modules ([read more](https://github.com/TrigenSoftware/ColaScript/wiki/Modules))