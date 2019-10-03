## Primitivos
Javascript tiene seis tipos primitivos: 
- Nulo (null) es un objeto, pero no es una instancia de Object
- Sin definir (undefined)
- Lógicos (boolean)
- Numérico (number)
- Cadena (string)
- Símbolo (symbol)

Todos los demás tipos son objetos (Object): Array, Date, Promise, etc.
## Texto (Strings)

Los strings son cadenas de texto. se declaran con comillas simples, dobles o invertidas (TemplateString).
[Ver métodos](https://www.w3schools.com/jsref/jsref_obj_string.asp)

```javascript
var nombre = 'Carlos', apellido = 'Jaramillo'.toLowerCase();
var a, b;

var nConcated = nombre.toUpperCase() + " " + apellido;

// TemplateString o TemplateLiterals.
var nConcat= `${nombre.toUpperCase()} ${apellido}`; 
```

## Números (Numbers)
Se declara similar a los strings, pero sin comillas.
[Ver métodos](https://www.w3schools.com/jsref/jsref_obj_number.asp)

Los operadores matemáticos más comunes son:
- suma ( + )
- resta ( - )
- multiplicación ( * )
- división ( / )
- modulo - residuo ( % )
- suma especial ( += )
- sumar uno ( ++ )

JavaScript no es muy preciso con decimales. Porque destina una cantidad de bytes en la ram, para asignarle un decimal.
```javascript
var precio = 200.3;
var precioFixed = precio * 100 * 3 / 100; // Solo funciona con 1 decimal.
var priceFixed = Math.round(precio * 100 * 3) / 100; // es un poco más exacta.

var totalStr = priceFixed.toFixed(3); // Convertir a string y cantidad de decimales.
var totalNum = parseFloat(totalStr); // Convertir a número float.
```

## Fechas (date obj)
Es un objeto (Date) de JavaScript que se usa para almacenar fechas, se pueden realizar operaciones de suma y resta. Pero su resultado se obtiene en milisegundos. 
[Ver métodos](https://www.w3schools.com/jsref/jsref_obj_date.asp)
- Los meses inician en 0.
```javascript
function diasEntreFechas(fecha1, fecha2) {
    // 1000 milisegundos, 60 segundos, 60 minutos, 24 horas
    const UN_DIA = 1000 * 60 * 60 * 24;
    const DIFERENCIA = Math.abs(fecha1 - fecha2);

    return Math.floor(DIFERENCIA / UN_DIA);
}

const HOY = new Date();
// en javascript los meses inician en cero
const NACIMIENTO = new Date(1996, 8, 4);
```

## Booleano (boolean)
No es igual el objeto al primitivo, Si se omite el valor o es 0, -0, null, false, NaN, undefined, o la cadena vacía (""), el objeto tiene un valor inicial de false
```javascript
x = new Boolean(false);
if (x) // es verdadero
```

```javascript
x = false;
if (x) // es falso
```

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

### Destructuring 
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
### Spread Operator
Clona un objeto o array, usualmente usado para evitar el side effect
```javascript
function nombreMayusculas(persona) {
    var { nombre } = persona; // Desestructurar Objetos
    return {...persona, nombre: nombre.toUpperCase()}
}
``` 

## Arrays o Arreglos
Estructura de datos, que nos permite agrupar dato, pueden ser números, strings, booleanos, objetos, etc. para realizar ciertas operaciónes sobre esa colección.
[Principales métodos](https://developer.mozilla.org/es/docs/Web/JavaScript/Referencia/Objetos_globales/Array)

```javascript
// se declara con corchetes
var personas = [];

var numeros = [1, 2, 3, 4];
var vocales = ['a', 'e', 'i', 'o', 'u'];

// para acceder a una posición
vocales[1];

personas[0].altura;
personas[0]['altura'];
```

### Filtrar elementos en un array (filter)
```javascript
const numeroPar = numero => numero % 2 === 0;

// la condición en filter debe ser una función
var numerosFiltrados = numeros.filter(numeroPar);
// retorna un nuevo array

// con función anonima
var numerosFiltrados = numeros.filter(function (numero) {
    return numero % 2 === 0;
});

```

### Transformar un array (map)
Itera sobre los elementos de un array, en el orden de inserción y retorna un array nuevo con los elementos modificados.
```javascript

const multiplicarPorDos = numero => numero * 2;
var numerosMultiplicados = numeros.map(multiplicarPorDos)

// también puede ser llamado con una función anonima
var numerosMultiplicados = numeros.map(function (numero) {
    return numero => numero * 2;
});

const pasarAlturaAcms = persona => {
    // personal.altura *= 100;
    // return persona;

    // retornar nuevo objeto, para no modificar la persona inicial
    return {
        ...persona,
        altura: persona.altura * 100
    }
}

// para retornar simplemente un objeto
const pasarAlturaAcms = persona => ({
    ...persona,
    altura: persona.altura * 100
})
```


### Reducir un array a un valor
```javascript
/*
var acum = 0
for (var i = 0; i < personas.length; i++) {
    acum = acum + personas[i].cantidadDeLibros
}
console.log(`En total todos tienen ${acum} libros`)
*/
// (una función, y el valor inicial del acumulador)

// acumulador y cada uno de los elementos elementos
const reducer = (acum, {cantidadDeLibros}) => acum + cantidadDeLibros;

var totalDeLibros = personas.reduce(reducer, 0)
```

