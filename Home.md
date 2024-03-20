# ¿Qué tipo de bucles hay en JS?
En JavaScript, existen varios tipos de bucles que nos permiten repetir la ejecución de un bloque de código de manera eficiente. Los bucles son una herramienta fundamental en la programación para realizar tareas repetitivas. A continuación, exploraremos los principales tipos de bucles en JavaScript, junto con ejemplos, explicaciones sobre su uso y sintaxis, así como enlaces a recursos adicionales para ampliar el conocimiento.
## 1. Bucle for:
El bucle for es uno de los bucles más comunes y versátiles en JavaScript. Se utiliza cuando conocemos de antemano cuántas veces queremos ejecutar el bloque de código. Su sintaxis es la siguiente:

for (inicialización; condición; incremento/decremento) {

  // bloque de código a ejecutar

}



### Ejemplo:
for (let i = 0; i < 5; i++) {

  console.log(i);

}

La inicialización define el valor inicial de la variable de control (i en el ejemplo).
La condición es evaluada antes de cada iteración. Si es verdadera, el bucle continúa; de lo contrario, termina.
El incremento/decremento se ejecuta después de cada iteración.
### Uso: 
El bucle for se utiliza cuando se requiere un control más preciso sobre el número de iteraciones y el incremento/decremento en cada paso.

Para qué se utiliza: Se utiliza para recorrer arreglos, generar secuencias numéricas, realizar operaciones matemáticas repetitivas, entre otros.

### Para saber más:
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for
