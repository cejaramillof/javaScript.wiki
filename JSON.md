 ## Objetos (JSON)
 Se declara con `{ claveKey: 'valorValue' }` la clave puede ser un número o un string y el valor  puede ser una función, número, decimal, booleano, string, etc..
 - Los Objetos que se pasen por parametro a una función, se pasan por referencia 
(si los modificamos adentro de la función, se va ver afectado el objeto afuera también) - Side Effect
 
```javascript
var carlos = {
    nombre: 'Carlos',
    apellido: 'Jaramillo',
    edad: 22        
} 
    
function imprimirNombre(persona) {
    console.log(persona.nombre.toUpperCase());
}
imprimirNombre(carlos);
```

## Destructuring 
Solo se usa cuando un atributo siempre se envía
```javascript
function imprimirNombre(persona) {
    // var nombre = persona.nombre;
    var { nombre } = persona; // Desestructurar Objetos
    console.log(nombre.toUpperCase());
}

imprimirNombre(carlos);
``` 
```javascript
function imprimirNombre({ nombre }) { 
    console.log(nombre.toUpperCase());
}
 
imprimirNombre(carlos);
imprimirNombre({ nombre: 'Pepito' });
``` 

## Spread Operator
Clona un objeto o array, usualmente usado para evitar el side effect
```javascript
function nombreMayusculas(persona) {
    var { nombre } = persona; // Desestructurar Objetos
    return {...persona, nombre: nombre.toUpperCase()}
}
``` 