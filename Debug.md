## Debugging Dev Tools
Debugging es el proceso de encontrar y resolver defectos o problemas dentro de un programa (software) que impide el funcionamiento correcto del programa o sistema.

### Elements
Muestra el HTML, con command + F, puedo buscar aquí. Con dobleClick puedes modificar el código.
Con los punticos de la izquierda, podemos arrastrar la posición de los elementos. En los 3 puntos de la derecha, podemos ver los shortcuts

#### Animaciones
3 puntos superiores -> more tools -> animations (deben estar las animaciones ya inicializadas al menos.

#### Styles (subsección), 
podemos ver y modificar los estilos, adicionalmente al desplegar :hover, si señalamos algun estado, nos marcará en elements con una bolita naranja, todos los elementos que tienen ese estado.
Debajo de cada clase, o tag, le damos click a los 3 puntitos y podremos ver una lista de atajos rápidos, como cambiar el color del texto, fondo, o hasta helpers para sombras de textos o box-shadow.
En colores, si le damos click a un color, abrirá un color-picker de chrome, adicionalmente en la sección inferior, podemos ver los colores recomendados en la paleta material. u otros colores que usemos en el sitio.

### Performance
3 puntos superiores -> more tools -> Coverage. (red code not used / green code used)

Performance -> settings icon -> podemos  cambiar velocidad internet o probar offline, o de la CPU

### DOM
Si en Elements seleccionamos un elemento, vamos a console y escribimos `$0`, nos traerá ese elemento. o `$1` el elemento anterior

Si damos click derecho, copy, js-path, nos mostrará la forma de accederlo en javascript

## DevTools como IDE
Sources -> (subseccion) Filesystem -> add Folder, seleccionamos la carpeta y le damos permisos. A hoy soporta sass

## Responsive
Toggle Device Toolbar, Es mejor testear el responsive aquí ya que trae unas medidas estandares, además podemos ver en móviles en especifico. edit -> Podemos cargar medidas personalizadas, o celulares extra.
3 puntos -> add device type
3 puntos -> Show device frame, para ver una imagen del dispositivo (No todos los celulares tienen foto)
3 puntos -> Show MediaQueries

También en la opción online, podemos personaliza la velocidad del internet

## Manejo Sensores
3 puntos -> More tools -> Sensors -> Modify Geolocation, orientation
