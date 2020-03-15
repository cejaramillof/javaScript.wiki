### Default params
```javascript
function newFunction(name, age, country) {
  var name = name || 'carlos';
  console.log(name);
}

// ES6
function newFunction(name = 'carlos', age = '23', country = 'USA') {
  console.log(name);
}

newFunction();
newFunction('José', '24', 'CO');
```

### Template Literals
```javascript
let hello = "Hello";
let world = "World";
// past
let epicPhrase = hello + ' ' + world;
// es6
let epicPhrase2 = `${hello} ${world}`
```
#### Multi Line
```javascript
// past
let lorem = "line 1 \n"
+ "line 2";
// es6
let lorem2 = `Line 1
Line 2`
```

### Destructuring
```javascript
let person = {
    'name': 'Antonio',
    'age': '28',
    'country': 'Ambato'
};
console.log(person.name, person.age, person.country);

// es6
let {name, age, country} = person
console.log(name, age, country);
```

### Spread Operator
```javascript
let team1 =['Oscar', 'Julian', 'Ricardo'];
let team2 = ['Valeria', 'Yessenia', 'Camila'];

// es6
let education = ['David', ...team1, ...team2];
```

### **var** vs **let** vs **const**
```javascript
{
    var globalVar = "Globarl var";
}

{
    let globalLet = 'Global let'
    const AA = 'xd'; // cannot be reassigned
    console.log(globalLet);
    console.log(AA);
}
console.log(AA); // not exist
console.log(globalLet); // not exist
console.log(globalVar);
```

###
``` javascript

```
