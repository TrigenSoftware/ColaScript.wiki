You have possibility to declarate functions without `function` keyword, with type and modificators:

```JavaScript
function f1() {
    return "classic js function definition";	
}
	
export void f2() {
    console.log("void function");	
}
	
covert window.f3() {
    console.log("dynamic function");
}
```

list of `modificators`:
- `covert` to define unenumerable property (not function)
- `export` to export function or property from module ([read more](https://github.com/TrigenSoftware/ColaScript/wiki/Modules))
- `async` to async using with Promises ([read more](https://github.com/TrigenSoftware/ColaScript/wiki/Asynchrony))
	
From Dart we have borrowed arrow-functions:

```JavaScript
String helloString(name) => "Hello @name!";
```	

You can define getters and setters by this way:

```JavaScript
covert int get Math.rand() => 123;
covert int set Math.rand(int val) => console.log(val);
```

Arguments have `positional` or `named` types and can have default value:

```JavaScript
hello(String name:) => console.log("Hello @name!");
hello(name: 'dangreen');                             // Hello dangreen!
		
hello(name: "World") => console.log("Hello @name!"); // Hello World!
hello();                                             // Error

// or

hello(String name = "World") => console.log("Hello @name!");
hello('dangreen');                                   // Hello dangreen!
hello();                                             // Hello World!
```

As in CoffeScript we can declare `splated` argument

```JavaScript
info(name, skills...) {
    console.log("My name is @name, my skills:");
    skills.forEach((skill) => console.log("@skill,"));
}
````

With operator `?` you can sign an argument as not-required

```JavaScript
int sqr(int x) => x ** 2;
		
sqr(2); // 4
sqr();  // Exception
		
int sqrt(int x?) => x ** 2;
sqr();  // NaN
```

All `main` functions in root namespace will be called on start:

```JavaScript
// lib.cola
main() {
    console.log('Hello World from lib.cola!');
}

// main.cola
@require "lib.cola";
		
main() {
    console.log('Hello World!');
}
```