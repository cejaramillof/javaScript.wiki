# Variables
Las variables son contenedores en los que puedes almacenar valores.
**Javascript:**
- Es case sensitivity. 
- Es débilmente tipado (weakly typed).
```javascript
var nombreVariable;
let nombreVariableBloque;
const NOMBRE_CONSTANTE_O_MAGIC_NUMBER;
```

## Strings
Los strings son cadenas de texto. se declaran con comillas simples, dobles o invertidas (TemplateString).
[ver métodos](https://www.w3schools.com/jsref/jsref_obj_string.asp)

```javascript
var nombre = 'Carlos', apellido = 'Jaramillo'.toLowerCase();

var nombreConcatenado = `${nombre.toUpperCase()} ${apellido}`; // TemplateString o TemplateLiterals.
var nombreConcatenado3 = nombre.toUpperCase() + " " + apellido;
```


Algunos métodos muy usados con strings:

## Numbers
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