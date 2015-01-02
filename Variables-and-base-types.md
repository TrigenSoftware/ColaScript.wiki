#### Variables definition

You can define vars with any type (yet without checking).

```JavaScript
var num = 1;               // valid JavaScript
int i, j = 3;
String str = "someString"; // yes, you can use ` quotes
```

Exists possibility to define object's property: 

```JavaScript
num myProfile.age = 19;
``` 

Also you can mark definition with `modificators`:

```JavaScript
const myProfile.age = 10;
```

list of `modificators`:
- `const` to define constant
- `covert` to define unenumerable property (not var)
- `export` to export var or property from module

#### Variables assignment 

In ColaScript you can use follow syntax to reduce object filling:

```JavaScript
String name = "Felix";
int age = 3;
String about = "Black'n'white sly cat.";
	
Object info = { name, age, about };
```

Also you can use `destructuring assignment`:

```JavaScript
int a = 2, b = 3;
		
[a, b] = [b, a];                                      // swap
{ name, age, about, friends : [firstFriend] } = info; // with object
[firstSkill, ..., lastSkill] = skills;                // with array
```

#### Boolean aliases
In ColaScript, like in CoffeScript, exists boolean aliases:

```JavaScript
yes == true && on  == true;
no == false && off == false;	
```