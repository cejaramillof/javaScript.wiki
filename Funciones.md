## Funciones (functions)
Son fracciones de código re-utilizables. Recibe parámetros delimitados en paréntesis separados por comas `(p1, p2)` por referencia o valor, son opcionales (porque javascript es interpretado es decir intenta ejecutar el código sin importar los argumentos). Y pueden retornar un valor. El cuerpo de la función se delimita con llaves `{ }`
    
```javascript
function nombreFuncion(params) {
    // Cuerpo
    return "finish";// Valor retornado
}
```
Si una función no tiene nombre, es una **función anónima**.
Una función se puede asignar a una variable.

```javascript
const esMayorEdad = function (persona) {
    return persona.edad >= MAYORIA_EDAD
}

String.prototype.capitalize = function() {
    return this.charAt(0).toUpperCase() + this.slice(1).toLowerCase();
}
```
### Enviar función como parametro
```javascript

class Desarrollador extends Persona {
    constructor(nombre, apellido, altura) {
        // llamar constructor clase padre (necesario para usar this)
        super(nombre, apellido, altura);
        /*
        this.nombre = nombre;
        this.apellido = apellido;
        this.altura = altura;
        */
    }
    
    saludar(fn) {
        var {nombre, apellido} = this;
        console.log(`Hola, me llamo ${nombre} y soy dev!`);            
        if (fn) {
            fn(nombre, apellido, true)
        }
    }
}
function responderSaludo(nombre, apellido, esEstudiante){
  console.log(`buenas tardes ${nombre}${apellido}`)
  if(esEstudiante){
    console.log(`Ah, no sabie que eres estudiante.`)
  }
}

carlos.saludar(responderSaludo);
```

## Funciones Flecha (Arrow Function) 
Se le quita la palabra function, y se agrega =>, y si solo recibe un parámetro, podemos obviar los paréntesis. Una característica especial de estas funciones es que no generan un nuevo contexto (this) entonces toman el de su padre.
```javascript
const ES_MAYOR_EDAD = persona => { 
    return persona.edad >= MAYORIA_EDAD
}
```
Si solo retorna algo, podemos borrar el return y las { llaves }
```javascript
const ES_MAYOR_EDAD = persona => persona.edad >= MAYORIA_EDAD
```
## Daño Colateral (Side Effect)
Ocurre cuando al ejecutar una función, ella modifica variables que no están definidas dentro de ella.
```javascript
//Evitar Side Effect
function cumpleanos(persona) {
    // Retorna un objeto nuevo con la edad modificada 
    return {...persona, edad: persona.edad + 1}
    //(... Spread Operator) clona un objeto o array
}
```