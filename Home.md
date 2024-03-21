# ¿Qué tipo de bucles hay en JS?
En JavaScript, existen varios tipos de bucles que nos permiten repetir la ejecución de un bloque de código de manera eficiente. Los bucles son una herramienta fundamental en la programación para realizar tareas repetitivas. A continuación, exploraremos los principales tipos de bucles en JavaScript, junto con ejemplos, explicaciones sobre su uso y sintaxis, así como enlaces a recursos adicionales para ampliar el conocimiento.
## 1. Bucle for:
El bucle for es uno de los bucles más comunes y versátiles en JavaScript. Se utiliza cuando conocemos de antemano cuántas veces queremos ejecutar el bloque de código. Su sintaxis es la siguiente:

for (inicialización; condición; incremento/decremento) {

  // bloque de código a ejecutar

}



### Ejemplo:
`for (let i = 0; i < 5; i++) {`

  `console.log(i);`

`}`

La inicialización define el valor inicial de la variable de control (i en el ejemplo).
La condición es evaluada antes de cada iteración. Si es verdadera, el bucle continúa; de lo contrario, termina.
El incremento/decremento se ejecuta después de cada iteración.
### Uso: 
El bucle for se utiliza cuando se requiere un control más preciso sobre el número de iteraciones y el incremento/decremento en cada paso.

Para qué se utiliza: Se utiliza para recorrer arreglos, generar secuencias numéricas, realizar operaciones matemáticas repetitivas, entre otros.

### Para saber más:
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for

## 2. Bucle while:

El bucle while se utiliza cuando no conocemos de antemano cuántas veces queremos ejecutar el bloque de código, pero tenemos una condición que debe ser verdadera para continuar. Su sintaxis es la siguiente:

`while (condición) {`

  `// bloque de código a ejecutar`

`}`

### Ejemplo:
`let i = 0;`

`while (i < 5) {`

  `console.log(i);`

  `i++;`

`}`

La condición se evalúa antes de cada iteración. Si es verdadera (i < 5), el bucle (imprimir el valor de i) continúa; de lo contrario, termina.

### Uso: 

Se utiliza cuando la cantidad de iteraciones no es conocida de antemano y depende de una condición.

### Para qué se utiliza: 

Ideal para procesar datos mientras se cumple una condición, como leer líneas de un archivo, recibir entradas del usuario, etc.

### Para saber más:
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/while

## 3. Bucle do...while:

El bucle do...while es similar al bucle while, pero garantiza que el bloque de código se ejecutará al menos una vez, incluso si la condición es falsa desde el principio. Su sintaxis es la siguiente:

`do {`

  `// bloque de código a ejecutar`

`} while (condición);`

Ejemplo:

`let i = 0;`

`do {`

  `console.log(i);`

  `i++;`

`} while (i < 5);`

El bloque de código se ejecuta una vez antes de verificar por primera vez la condición.
A continuación la condición se evalúa después de cada iteración. Si es verdadera, el bucle continúa; de lo contrario, termina.

### Uso: 
Se utiliza cuando queremos que el bloque de código se ejecute al menos una vez, independientemente de la condición.

### Para qué se utiliza: 
Útil cuando necesitamos ejecutar una acción al menos una vez y luego repetirla mientras se cumpla una condición.

Para saber más:
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/do...while

## 4. Bucles for para trabajar con arrays:

Los bucles for son una estructura fundamental en JavaScript y se utilizan para recorrer elementos en un array de manera iterativa. Permiten ejecutar un bloque de código repetidamente, una vez para cada elemento del array. Este tipo de bucle es muy útil cuando se necesita realizar una operación sobre cada elemento de un array, como sumarlos, multiplicarlos, o realizar algún tipo de procesamiento.

### Sintaxis:
La sintaxis básica de un bucle for en JavaScript es la siguiente:

`for (inicialización; condición; actualización) {`

  `// Código a ejecutar en cada iteración`

`}`

* inicialización: Se ejecuta una vez antes de comenzar el bucle. Se utiliza generalmente para inicializar una variable de control.
* condición: Se evalúa antes de cada iteración. Si es true, el bucle continúa; si es false, el bucle termina.
* actualización: Se ejecuta después de cada iteración. Se utiliza generalmente para actualizar la variable de control.

### ¿Por qué se utilizan los bucles for para arrays?

* Iteración controlada: Permiten ejecutar un bloque de código un número específico de veces, lo que resulta útil para trabajar con arrays y realizar operaciones repetitivas.
* Eficiencia: Son más eficientes en términos de rendimiento que los bucles while o do-while cuando se trabaja con arrays, ya que la longitud del array se evalúa una sola vez.
* Flexibilidad: Se pueden utilizar para realizar una variedad de tareas, desde la suma de elementos hasta la búsqueda de un valor específico en un array.

### Ejemplos de uso:

Suma de elementos de un array:

`const numeros = [1, 2, 3, 4, 5];`

`let suma = 0;`

`for (let i = 0; i < numeros.length; i++) {`

  `suma += numeros[i];`

`}`

`console.log('La suma de los números es:', suma); // La suma de los números es: 15`

Impresión de elementos de un array:


`const colores = ['rojo', 'verde', 'azul'];`

`for (let i = 0; i < colores.length; i++) {`

  `console.log(colores[i]);`

`}`

`// rojo`

`// verde`

`// azul`

Búsqueda de un elemento en un array:


`const frutas = ['manzana', 'naranja', 'banana'];`

`const buscar = 'naranja';`

`let encontrado = false;`

`for (let i = 0; i < frutas.length; i++) {`

  `if (frutas[i] === buscar) {`

    `encontrado = true;`

    `break; // Se sale del bucle si se encuentra la fruta buscada`

  `}`
`}`

`console.log(encontrado); // true`

Este código busca si la fruta 'naranja' está presente en el array frutas.

* Se inicializa una variable encontrado como false para indicar que aún no se ha encontrado la fruta.
* Luego, se recorre el array frutas utilizando un bucle for, que itera sobre cada elemento del array.
* Dentro del bucle, se compara cada elemento del array con la fruta que estamos buscando ('naranja'). Si se encuentra una coincidencia, se establece la variable encontrado como true y se utiliza la instrucción break para salir del bucle, ya que no es necesario continuar buscando.
* Después del bucle, se imprime el valor de la variable encontrado en la consola, que será true si se encontró la fruta 'naranja' en el array frutas, o false si no se encontró.

Este código es un ejemplo de búsqueda lineal o búsqueda secuencial, que es un enfoque común para buscar elementos en un array cuando no se conoce su posición exacta. La instrucción break permite salir del bucle tan pronto como se encuentre el elemento buscado, lo que ahorra tiempo y mejora la eficiencia del algoritmo.

### Para saber más:

https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/for


# ¿Cuáles son las diferencias entre const, let y var?
Primeramente vamos a describir las características de cada una de las variables.
## 1. var
var es la forma tradicional de declarar variables en JavaScript antes de la llegada de let y const. Algunas de sus características son:

### Alcance de función: 

Las variables declaradas con var tienen un alcance de función. Esto significa que están disponibles en todo el ámbito de la función en la que se declaran, pero no fuera de ella.

Por ejemplo, considera el siguiente código:

`function ejemplo() {`

  `var x = 10;`

  `console.log(x);`

`}`

`ejemplo(); // Output: 10`

`console.log(x); // Error: x is not defined`

En este caso, la variable x está declarada dentro de la función ejemplo() utilizando var. Por lo tanto, x es una variable local de esa función y solo es accesible dentro de ella. Si intentamos acceder a x fuera de la función, obtendremos un error indicando que la variable no está definida.

Este comportamiento es útil para evitar la contaminación del espacio de nombres global y para mantener el código más modular y organizado. Las variables declaradas con var en funciones diferentes no entran en conflicto entre sí, ya que cada función tiene su propio ámbito de variables.


### Hoisting: 

El hoisting es un comportamiento en JavaScript donde las declaraciones de variables (pero no las asignaciones) son "elevadas" o movidas al principio de su ámbito de función o script. Esto significa que puedes utilizar una variable antes de que se declare formalmente en el código, aunque en realidad la declaración de la variable se mueva al principio del ámbito de la función o script durante la fase de compilación.

Las declaraciones var son "levantadas" al principio de su ámbito de función, lo que significa que pueden ser utilizadas antes de que se declaren formalmente en el código.

### Reasignación y redeclaración:
 Las variables var pueden ser reasignadas y redeclaradas sin lanzar errores. Ejemplo:

`var y = 10;`

`y = 20; // Reasignación válida`

`var y = 30; // Redeclaración válida`

## Para saber más:

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/var

## 2. let
let es una forma más moderna de declarar variables introducida en ECMAScript 6. Algunas de sus características son:

### Alcance de bloque: 
Las variables declaradas con let tienen un alcance de bloque. Esto significa que solo están disponibles dentro del bloque en el que se declaran.

### No hoisting: 
A diferencia de var, las declaraciones let no son izadas (hoisted) al principio de su ámbito. Intentar acceder a una variable let antes de su declaración resultará en un error de referencia.
Ejemplo:

`console.log(z); // ReferenceError: Cannot access 'z' before initialization`

`let z = 15;`

### No redeclaración, pero sí reasignación: 
Las variables let no pueden ser redeclaradas en el mismo ámbito, pero sí pueden ser reasignadas.
Ejemplo:

`let w = 25;`

`w = 35; // Reasignación válida`

`let w = 45; // Error: Identifier 'w' has already been declared`

## Para saber más:

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let

## 3. const:

const se utiliza para declarar variables que no cambiarán de valor después de su inicialización. Algunas de sus características son:

## Alcance de bloque:
 Al igual que let, las variables const tienen un alcance de bloque.

## No hoisting: 
Las declaraciones const no son izadas al principio de su ámbito.

## Inmutabilidad: 
Una vez que se asigna un valor a una variable const, no se puede reasignar. Sin embargo, los objetos y arreglos declarados con const todavía pueden tener sus propiedades o elementos modificados.

Ejemplo:

`const PI = 3.14159;`

`PI = 3; // Error: Assignment to constant variable`

## Declaración obligatoria: 

Al declarar una variable con const, es obligatorio asignarle un valor en el mismo momento de la declaración.

## Para saber más:

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/var

## Uso común y recomendaciones:

Usa const para valores que no cambiarán después de su inicialización, como constantes matemáticas o referencias a elementos DOM.

Si sabes que una variable cambiará de valor, pero no necesariamente será redeclarada, utiliza let.

Evita usar var en código moderno, ya que puede tener efectos no deseados debido a su hoisting y alcance de función.

En general, se recomienda priorizar const siempre que sea posible, y solo utilizar let cuando sea necesario reasignar valores.

Con estas diferencias en mente, puedes elegir la opción más adecuada para tus necesidades en cada situación.

# ¿Qué es una función de flecha?

Una función de flecha es una característica introducida en ECMAScript 6 (también conocido como ES6) que proporciona una sintaxis más concisa y clara para definir funciones en JavaScript. Estas funciones se denominan "flechas" debido a la sintaxis de flecha => utilizada para definirlas.

## Sintaxis
La sintaxis básica de una función de flecha es la siguiente:

`const myFunction = (param1, param2) => {`

  `// Cuerpo de la función`

  `return result;`

`};`

* myFunction: Es el nombre de la función.

* (param1, param2): Parámetros de entrada de la función.

* =>: Operador de flecha que separa los parámetros de la función del cuerpo de la misma.

* {}: Cuerpo de la función, donde se realiza el procesamiento y se retorna un resultado opcional.

## Ventajas de las funciones de flecha:

* Sintaxis concisa: Las funciones de flecha eliminan la necesidad de escribir la palabra clave function, lo que hace que el código sea más limpio y legible.

* this vinculado léxicamente: En las funciones de flecha, la palabra clave this se vincula léxicamente al contexto en el que se define la función, lo que significa que hereda el valor de this del ámbito contenedor (ver abajo el ejemplo 3).

* No hoisting: Las funciones de flecha no tienen su propio objeto arguments ni pueden ser usadas como constructores, lo que simplifica el comportamiento de las funciones y evita algunos errores comunes.

## Ejemplos de uso
### Ejemplo 1: Función de flecha básica

`const greet = () => {`

  `return 'Hello, world!';`

`};`

`console.log(greet()); // Output: Hello, world!`

### Ejemplo 2: Función de flecha con parámetros

`const add = (a, b) => {`

  `return a + b;`

`};`

`console.log(add(5, 3)); // Output: 8`


### Ejemplo 3: Uso de funciones de flecha en métodos de objetos

`const person = {`

  `name: 'John',`

  `greet: () => {`

    `return `Hello, my name is ${this.name}`; // 'this' se refiere al ámbito global, no al objeto 'person'`

  `}`

`};`

`console.log(person.greet()); // Output: Hello, my name is undefined`

Explicación:
* Person es un objeto con una propiedad name que tiene el valor 'John' y un método greet que se define como una función de flecha (() => {...}). Sin embargo, hay un problema con el uso de la función de flecha en este contexto.

* Cuando se define una función de flecha dentro de un objeto, this en el cuerpo de la función no se refiere al objeto en sí, sino al ámbito léxico circundante en el que se definió la función. En este caso, la función de flecha se define dentro del objeto person, pero debido a que las funciones de flecha no tienen su propio contexto this, this se refiere al ámbito global en lugar del objeto person.

* Entonces, cuando la función greet intenta acceder a this.name, this se refiere al ámbito global, donde no hay una propiedad name, lo que resulta en undefined.

### Ejemplo 4: uso de función flecha con this:

`function Invoice(subTotal) {`

  `this.taxRate = 0.06;`

  `this.subTotal = subTotal;`

  `this.total = setInterval(() => {`

    `console.log((this.taxRate * this.subTotal) + this.subTotal);`

  `}, 2000);`

`}`

`const inv = new Invoice(200);`

Explicación:

* Se define una función constructora Invoice que se utiliza para crear objetos de factura. La función toma un parámetro subTotal, que representa el subtotal de la factura.

* Dentro de la función constructora, se inicializan las propiedades taxRate y subTotal del objeto factura con los valores proporcionados. Además, se define una propiedad total, que se establece utilizando setInterval. Esto significa que cada 2000 milisegundos (2 segundos), se ejecutará una función de flecha que calcula el total de la factura y lo imprime en la consola.

* La función de flecha utiliza el contexto léxico de la función Invoice, por lo que this dentro de la función de flecha se refiere al objeto de factura creado por new Invoice(). Por lo tanto, puede acceder a las propiedades taxRate y subTotal del objeto de factura y calcular el total correctamente.

* Finalmente, se crea un objeto de factura inv con un subtotal de 200. Esto iniciará el proceso de intervalo, y cada 2 segundos se imprimirá el total de la factura en la consola.

* Es importante tener en cuenta que, debido al uso de setInterval, el proceso de impresión del total de la factura continuará indefinidamente hasta que se limpie el intervalo o se cierre la aplicación.


## Recomendaciones de uso:

* Utiliza funciones de flecha para funciones simples y expresiones de función en línea.
* Evita usar funciones de flecha en métodos de objetos si necesitas acceder al valor de this, ya que this se vincula léxicamente al ámbito circundante.
* Ten en cuenta que las funciones de flecha no son adecuadas para todos los escenarios, especialmente cuando necesitas el comportamiento específico de this.

## Para saber más:

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions

# ¿Qué es la deconstrucción de variables?
La deconstrucción de variables es una característica introducida en ECMAScript 6 (también conocido como ES6) que permite extraer valores de objetos y matrices de una manera más concisa y legible. Esta característica proporciona una sintaxis más elegante para asignar variables a los valores de propiedades de objetos o elementos de matrices.

## Sintaxis

La sintaxis básica de la deconstrucción de variables se puede dividir en dos casos principales: deconstrucción de objetos y deconstrucción de matrices.
En los ejemplos que siguen se puede ver fácilmente en que consiste la deconstrucción de variables.

### Ejemplo de deconstrucción de objetos:

`const persona = { nombre: 'Juan', edad: 30, ciudad: 'Madrid' };`

`const { nombre, edad } = persona;`

`console.log(nombre); // Output: Juan`

`console.log(edad);   // Output: 30`


### Ejemplo de deconstrucción de matrices:

`const numeros = [1, 2, 3, 4, 5];`

`const [ primero, segundo ] = numeros;`

`console.log(primero); // Output: 1`

`console.log(segundo); // Output: 2`

## Ejemplo de deconstrucción con valores predeterminados:

`const { nombre = 'Anónimo', edad = 0 } = {};`

`console.log(nombre); // Output: Anónimo`

`console.log(edad);   // Output: 0`


## Ventajas de la deconstrucción de variables:

* Sintaxis más limpia y legible: La deconstrucción de variables permite asignar múltiples valores en una sola línea, lo que hace que el código sea más fácil de entender y mantener.

* Mayor expresividad: Permite expresar de manera más clara la intención del código al descomponer objetos y matrices en sus componentes individuales.

* Menos código repetitivo: Reduce la necesidad de escribir múltiples líneas de código para asignar valores a variables individuales.

## Casos de uso comunes:

* Procesamiento de datos de API: Al recibir datos de una API, es común utilizar la deconstrucción de variables para extraer solo la información necesaria.
* Pasando argumentos de funciones: Al pasar objetos como argumentos de funciones, puedes extraer los valores relevantes utilizando la deconstrucción de variables.
* Iteración de matrices de objetos: Al iterar sobre una matriz de objetos, puedes desestructurar cada objeto en sus propiedades individuales para facilitar el acceso.

## Recomendaciones de uso:

* Utiliza la deconstrucción de variables cuando necesites acceder a propiedades de objetos o elementos de matrices de manera más concisa.
* Evita la deconstrucción excesiva, ya que puede hacer que el código sea menos legible si se utiliza en exceso.
* Ten en cuenta que la deconstrucción de variables es una característica de ES6 y puede no ser compatible con todas las versiones anteriores de JavaScript.

## Para saber más:

https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment

# ¿Qué hace el operador de extensión en JS?

El operador de extensión, también conocido como "spread operator", es una característica introducida en ECMAScript 6 (ES6) que permite expandir elementos de una matriz o propiedades de un objeto en lugares donde se esperan múltiples argumentos o elementos.

## Sintaxis
El operador de extensión se representa con tres puntos suspensivos .... Puede usarse tanto con matrices como con objetos.

Para matrices: `const newArray = [...array];`
Para objetos:  `const newObject = { ...oldObject };`

## ¿Por qué se utiliza el operador de extensión?

El operador de extensión se utiliza por varias razones:

* Clonación de matrices y objetos: Permite crear copias independientes de matrices y objetos, evitando así los efectos secundarios de la mutación de datos.

* Combinación de matrices y objetos: Facilita la combinación de elementos de matrices y propiedades de objetos en nuevos arrays y objetos.

* Paso de argumentos de funciones: Permite pasar múltiples argumentos a una función de manera más concisa y legible.

* Desestructuración de arrays y objetos: Se utiliza en la desestructuración de arrays y objetos para extraer elementos o propiedades específicas.

## Ejemplos de uso:

### Clonación de matrices y objetos:

`const originalArray = [1, 2, 3];`

`const cloneArray = [...originalArray];`

`const originalObject = { a: 1, b: 2 };`

`const cloneObject = { ...originalObject };`

### Ejemplo 2: Combinación de matrices y objetos:

`const array1 = [1, 2, 3];`

`const array2 = [4, 5, 6];`

`const combinedArray = [...array1, ...array2];`

`const object1 = { a: 1, b: 2 };`

`const object2 = { c: 3, d: 4 };`

`const combinedObject = { ...object1, ...object2 };`

### Ejemplo 3: Paso de argumentos de funciones:

`const numbers = [1, 2, 3];`

`const sum = (a, b, c) => a + b + c;`

`console.log(sum(...numbers)); // Output: 6`

En este ejemplo, numbers es una matriz que contiene los elementos [1, 2, 3]. La función sum toma tres argumentos y devuelve su suma. Utilizando el operador de extensión ..., pasamos los elementos de la matriz numbers como argumentos individuales a la función sum. Así, sum(...numbers) es equivalente a sum(1, 2, 3), y la suma de estos números es 6.

### Ejemplo 4: Desestructuración de arrays y objetos:

`const numbers = [1, 2, 3];`

`const [first, ...rest] = numbers;`

`console.log(first); // Output: 1`

`console.log(rest);  // Output: [2, 3]`

En este ejemplo, numbers es una matriz que contiene los elementos [1, 2, 3]. Utilizando la sintaxis de desestructuración con el operador de extensión ..., extraemos el primer elemento de la matriz en la variable first, y el resto de los elementos se agrupan en una nueva matriz llamada rest. Por lo tanto, first contendrá 1 y rest contendrá [2, 3].

`const person = { name: 'John', age: 30, city: 'New York' };`

`const { name, ...details } = person;`

`console.log(name);    // Output: John`

`console.log(details); // Output: { age: 30, city: 'New York' }`

En este caso, person es un objeto con las propiedades { name: 'John', age: 30, city: 'New York' }. Al usar la desestructuración de objetos con el operador de extensión {...}, extraemos la propiedad name en la variable name, y el resto de las propiedades se agrupan en un nuevo objeto llamado details. Así, name contendrá 'John' y details contendrá `{ age: 30, city: 'New York' }.

Para saber más:

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax

# ¿Qué es la programación orientada a objetos?

La programación orientada a objetos (POO) en JavaScript es un paradigma de programación que se basa en el concepto de "objetos" para estructurar y organizar el código. Un objeto en JavaScript es una entidad que agrupa datos (propiedades) y comportamientos (métodos) relacionados. Este enfoque permite modelar el mundo real de manera más precisa y facilita la reutilización del código.

## ¿Por qué se utiliza la programación orientada a objetos en JavaScript?

La POO se utiliza en JavaScript por varias razones:

* Organización del código: La POO permite organizar el código de manera más estructurada y modular, lo que facilita su mantenimiento y escalabilidad.

* Reutilización del código: Al encapsular datos y comportamientos en objetos, es posible reutilizar y compartir código de manera eficiente en diferentes partes de una aplicación.

* Abstracción: La POO permite abstraer conceptos complejos del mundo real en objetos simples y manejables, lo que facilita el diseño y la implementación de sistemas de software.

* Herencia y polimorfismo: La POO permite la creación de jerarquías de clases y la herencia de propiedades y métodos, lo que facilita la creación de código más modular y flexible.

## Sintaxis en JavaScript

En JavaScript, la sintaxis para crear objetos y definir clases ha evolucionado con el tiempo. A continuación a través de ejemplos se muestran algunas de las características clave de la sintaxis de POO en JavaScript:

## Ejemplo 1: Objeto Literal.

En este ejemplo, creamos un objeto utilizando la sintaxis de objeto literal. El objeto persona tiene dos propiedades (nombre y edad) y un método (saludar). 

`const persona = {`

  `nombre: 'Juan',`

  `edad: 30,`

  `saludar() {`

    `console.log(`Hola, mi nombre es ${this.nombre}`);`

  `}`
`};`

`persona.saludar(); // Output: Hola, mi nombre es Juan`

Explicación:

* Creación del objeto: Utilizamos la sintaxis de objeto literal para crear el objeto persona con las propiedades nombre y edad, y el método saludar.

* Método saludar(): Este método es una función que imprime un mensaje de saludo con el nombre de la persona. Utilizamos la palabra clave this para referirnos al objeto actual (persona), lo que nos permite acceder a sus propiedades dentro del método.

## Ejemplo 2: Función Constructora

En este ejemplo, creamos un objeto utilizando una función constructora. La función Persona actúa como un molde para crear objetos Persona con propiedades y métodos específicos.

`function Persona(nombre, edad) {`

  `this.nombre = nombre;`

  `this.edad = edad;`

  `this.saludar = function() {`

    `console.log(`Hola, mi nombre es ${this.nombre}`);`

  `};`
`}`

`const juan = new Persona('Juan', 30);`

`juan.saludar(); // Output: Hola, mi nombre es Juan`


Explicación:

* Función Constructora: Definimos la función Persona, que acepta parámetros nombre y edad. Dentro de la función, asignamos estos parámetros a las propiedades nombre y edad del objeto utilizando this.

* Instanciación de objetos: Creamos una nueva instancia de Persona utilizando la palabra clave new, pasando los valores 'Juan' y 30 como argumentos. Esto crea un nuevo objeto con las propiedades y métodos definidos en la función constructora.

## Ejemplo 3: Clases:

En este ejemplo, creamos un objeto utilizando la sintaxis de clases. La clase Persona actúa como un modelo para crear objetos Persona con propiedades y métodos específicos. 

`class Persona {`

  `constructor(nombre, edad) {`

    `this.nombre = nombre;`

    `this.edad = edad;`

  `}`
  
  `saludar() {`

    `console.log(`Hola, mi nombre es ${this.nombre}`);`

  `}`
`}`

`const juan = new Persona('Juan', 30);`

`juan.saludar(); // Output: Hola, mi nombre es Juan`

Explicación:

* Definición de Clase: Utilizamos la palabra clave class para definir la clase Persona, que tiene un constructor y un método saludar().

* Constructor: El constructor es un método especial que se llama automáticamente cuando se crea una nueva instancia de la clase. Aquí, inicializamos las propiedades nombre y edad del objeto utilizando this.

* Método saludar(): Este método es una función que imprime un mensaje de saludo con el nombre de la persona, similar al ejemplo anterior.

## Conclusión:
Estos tres ejemplos muestran diferentes formas de implementar la programación orientada a objetos en JavaScript. Cada enfoque tiene sus propias ventajas y se puede utilizar según las necesidades específicas del proyecto. La sintaxis de clases es la más moderna y recomendada, ya que ofrece una sintaxis más clara y concisa para definir clases y crear objetos.

## Para saber más:

https://developer.mozilla.org/es/docs/Web/JavaScript/Introduction_to_Object-Oriented_JavaScript

# ¿Qué es una promesa en JS?

Una promesa en JavaScript es como una promesa en la vida real. Piensa en cuando alguien te promete hacer algo por ti en el futuro, pero no sabes exactamente cuándo lo harán. Pueden cumplir su promesa y hacer lo que dijeron, o pueden no cumplirla.
Las promesas se usan en JavaScript para manejar tareas que pueden llevar tiempo, como cargar una imagen grande o hacer una solicitud a un servidor. En lugar de bloquear el programa mientras espera que se complete la tarea, puedes decir "prometo hacer esto y, cuando termine, haré algo más".

## ¿Cómo se usa una promesa?
Para usar una promesa, primero creas una con el constructor Promise. Luego, dentro de la promesa, colocas la tarea que quieres realizar. Puedes decidir si la tarea se completa con éxito (resuelta) o si ocurre un problema (rechazada).

Luego, puedes encadenar métodos como then() y catch() para manejar lo que sucede cuando la promesa se cumple o se rechaza.

## Sintaxis de una promesa
La sintaxis básica de una promesa en JavaScript es la siguiente:

`const miPromesa = new Promise((resolve, reject) => {`

  `// Operación asíncrona`

  `if (operacionExitosa) {`

    `resolve(resultado); // Se cumple la promesa`

  `} else {`

    `reject(error); // Se rechaza la promesa`
  `}`
`});`

Explicación:

* Creación de la promesa: Se crea una nueva instancia de Promise, que toma una función de ejecutor como argumento. Esta función de ejecutor toma dos parámetros, resolve y reject, que son funciones proporcionadas por JavaScript para manejar el resultado de la operación asíncrona.

* Operación asíncrona: Dentro de la función de ejecutor, se realiza alguna operación asíncrona. Esto puede ser cualquier tarea que lleve tiempo, como hacer una solicitud HTTP a un servidor, leer un archivo del sistema de archivos, etc.

* Resolución de la promesa: Si la operación asíncrona se completa con éxito, se llama a la función resolve() con el resultado deseado como argumento. Esto cumple la promesa y pasa el resultado al siguiente manejador then() en la cadena de promesas.

* Rechazo de la promesa: Si la operación asíncrona no se puede completar o se produce un error, se llama a la función reject() con un error como argumento. Esto rechaza la promesa y pasa el error al siguiente manejador catch() en la cadena de promesas.

## Ejemplo:
Imagina que le pides a un amigo que te traiga un libro de la biblioteca. No sabes exactamente cuándo lo traerá, pero confías en que lo hará. El código simula la situación de pedirle a un amigo que traiga un libro de la biblioteca utilizando una promesa en JavaScript para manejar el resultado de manera asincrónica. Esto es útil cuando se trabaja con operaciones que llevan tiempo, como hacer solicitudes a servidores o cargar archivos grandes.

`const traerLibro = new Promise((resolve, reject) => {`

  `// Aquí le pides a tu amigo que traiga el libro`

  `setTimeout(() => {`

    `const libro = 'Harry Potter';`

    `if (libro) {`

      `resolve(libro); // Tu amigo trajo el libro con éxito`

    `} else {`

      `reject('Lo siento, no pudo encontrar el libro'); // Tu amigo no pudo encontrar el libro`

    `}`

  `}, 3000);`
`});`

`traerLibro.then(libro => {`

  `console.log('¡Tu amigo trajo el libro:', libro);`

`}).catch(error => {`

  `console.log('¡Hubo un problema:', error);`

`});`

Explicación:

* Creación de la promesa: En la primera parte del código, se crea una promesa utilizando el constructor Promise. Dentro de esta promesa, se especifica la tarea que se realizará en el futuro. En este caso, la tarea es simular que un amigo traiga un libro de la biblioteca. La función dentro de la promesa toma dos argumentos, resolve y reject, que son funciones que se llaman cuando la tarea se completa con éxito o si ocurre un error, respectivamente.

* Simulación de la tarea asincrónica: Dentro de la función de la promesa, se utiliza setTimeout para simular una tarea que lleva tiempo. En este caso, se simula que el amigo busca el libro en la biblioteca y tarda 3 segundos en encontrarlo. Luego, se decide si la tarea se completa con éxito (resuelta) o si ocurre un error (rechazada).

* Manejo del resultado: Después de crear la promesa, se encadena el método then() para manejar el resultado cuando la promesa se cumple (es decir, cuando el libro se trae con éxito). Dentro de este método, se especifica una función que se ejecutará cuando la promesa se cumpla. En este caso, se imprime un mensaje indicando que el amigo trajo el libro.

* Manejo de errores: También se encadena el método catch() para manejar cualquier error que pueda ocurrir durante la ejecución de la promesa. Dentro de este método, se especifica una función que se ejecutará si la promesa se rechaza (es decir, si ocurre un error durante la búsqueda del libro). En este caso, se imprime un mensaje indicando que hubo un problema.

* Ejecución de la promesa: Finalmente, se ejecuta la promesa llamando al método then() y catch() encadenados. La promesa comienza a ejecutarse tan pronto como se crea, pero el resultado se maneja de manera asincrónica, lo que significa que el programa no se bloquea mientras espera que se complete la tarea.1. 

# ¿Qué hacen async y await por nosotros?

Para entender lo que hacer async y await por nosotros primero hay que tener claro el concepto de asincronía. La asincronía es como esperar en fila en una cafetería ocupada. No sabes cuánto tiempo llevará obtener tu café porque puede haber muchas personas delante de ti. En JavaScript, cuando realizamos operaciones como cargar datos de un servidor o leer un archivo, también podemos tener que esperar un tiempo indefinido.
Para ayudar a lidiar con esta incertidumbre, JavaScript introdujo Async/Await, que es como tener un ayudante en la cafetería que te avisa cuando tu café está listo, para que no tengas que quedarte esperando en la fila.

La asincronía es fundamental en JavaScript, especialmente en operaciones como solicitudes a servidores, lecturas de archivos y otras tareas que pueden llevar tiempo. Anteriormente, manejar la asincronía en JavaScript solía ser complicado y conducía a un código difícil de entender y mantener. Sin embargo, con la introducción de las palabras clave async y await, la programación asincrónica se ha vuelto más fácil y legible.

Entonces async y await son características de JavaScript que permiten escribir código asincrónico de forma síncrona, sin bloquear el hilo de ejecución. Proporcionan una forma más limpia y legible de trabajar con promesas, que son una forma de manejar operaciones asíncronas en JavaScript.

## ¿Por qué se utilizan entonces Async/Await?

* Facilita la comprensión: Con Async/Await, el código asincrónico se ve más parecido al código síncrono regular que estamos acostumbrados a ver. Esto hace que sea mucho más fácil de entender, especialmente para quienes están aprendiendo.

* Hace que manejar errores sea más fácil: Con Async/Await, podemos usar bloques try/catch normales para manejar errores, en lugar de tener que usar devoluciones de llamada complicadas.

* Evita el "Callback Hell": Antes de Async/Await, teníamos que anidar múltiples devoluciones de llamada una dentro de otra, lo que dificultaba seguir el flujo del código. Con Async/Await, esto se simplifica.

## Sintaxis de Async/Await

La sintaxis de Async/Await es simple:

* async: Se coloca antes de una función para indicar que la función devuelve una promesa y puede contener operaciones asincrónicas. Esto hace que la función sea asíncrona.

* await: Se utiliza dentro de una función async para esperar la resolución de una promesa. Permite pausar la ejecución del código hasta que la promesa se resuelva, lo que hace que el código sea síncrono.

## Ejemplo de Uso:

Supongamos que queremos obtener datos de un servidor y luego mostrarlos en nuestra página web. Sin Async/Await, tendríamos que escribir mucho código complicado. Pero con Async/Await, el código es mucho más sencillo y fácil de entender:

`async function obtenerDatos() {`

  `try {`

    `const respuesta = await fetch('https://api.ejemplo.com/datos');`

    `const datos = await respuesta.json();`

    `console.log(datos);`

  `} catch (error) {`

    `console.error('Error al obtener datos:', error);`

  `}`
`}`

`obtenerDatos();`

Vamos a analizar el código paso a paso:
1.	Declaración de la función asincrónica: La función obtenerDatos está declarada con la palabra clave async, lo que indica que será una función asincrónica. Esto nos permite utilizar el operador await dentro de ella para esperar que las promesas se resuelvan antes de continuar con la ejecución del código.
2.	Bloque try-catch: Dentro de la función, tenemos un bloque try-catch. Esto nos permite manejar los errores de manera controlada. El bloque try contiene el código que puede generar errores, y el bloque catch se ejecuta si se produce un error durante la ejecución del código en el bloque try.
3.	Solicitud de datos: Dentro del bloque try, se hace una solicitud a una API utilizando la función fetch. Esta función devuelve una promesa que resuelve la respuesta HTTP de la solicitud.
4.	Parseo de la respuesta: Utilizamos el operador await para esperar a que la promesa devuelta por fetch se resuelva. Una vez que se resuelve, llamamos al método json() en la respuesta para obtener los datos en formato JSON. También utilizamos await aquí para esperar a que esta promesa se resuelva antes de continuar.
5.	Manejo de datos: Después de que la promesa se resuelve y obtenemos los datos, los mostramos en la consola utilizando console.log.
6.	Manejo de errores: Si ocurre algún error durante la solicitud de datos o el parseo de la respuesta, el control pasa al bloque catch. Aquí, imprimimos el error en la consola para depurar y manejar adecuadamente el problema.
7.	Llamada a la función: Finalmente, llamamos a la función obtenerDatos() para iniciar el proceso de obtener y mostrar los datos.
En resumen, este código utiliza funciones asincrónicas (async) y el operador await para manejar operaciones asíncronas de manera más fácil y legible, mientras controla los errores de manera efectiva con un bloque try-catch. Esto es útil cuando necesitas hacer solicitudes a APIs u operaciones asíncronas en JavaScript de manera ordenada y manejable.

## Para saber más:

https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/async_function














































