# M4C8

## ¿Qué tipo de bucles hay en JS?

Los bucles ofrecen una forma rápida y sencilla de hacer algo repetidamente. Este capítulo de la Guía de JavaScript presenta las diferentes declaraciones de iteración disponibles para JavaScript.

Puedes pensar en un bucle como una versión computarizada del juego en la que le dices a alguien que dé X pasos en una dirección y luego Y pasos en otra. Por ejemplo, la idea "Ve cinco pasos hacia el este" se podría expresar de esta manera como un bucle:

```javascript
for (let step = 0; step < 5; step++) {
  // Se ejecuta 5 veces, con valores del paso 0 al 4.
  console.log("Camina un paso hacia el este");
}
```

Hay muchos diferentes tipos de bucles, pero esencialmente, todos hacen lo mismo: repiten una acción varias veces. (¡Ten en cuenta que es posible que ese número sea cero!).

Los diversos mecanismos de bucle ofrecen diferentes formas de determinar los puntos de inicio y terminación del bucle. Hay varias situaciones que son fácilmente atendidas por un tipo de bucle que por otros.

Las declaraciones para bucles proporcionadas en JavaScript son:

- Declaración for
- Declaración do...while
- Declaración while
- Declaración labeled
- Declaración break
- Declaración continue
- Declaración for...in
- Declaración for...of

### Declaración for

Un ciclo for se repite hasta que una condición especificada se evalúe como false. El bucle for de JavaScript es similar al bucle for de Java y C.

Una declaración for tiene el siguiente aspecto:

```javascript
for ([expresiónInicial]; [expresiónCondicional]; [expresiónDeActualización])
  instrucción
```

Cuando se ejecuta un bucle for, ocurre lo siguiente:

    Se ejecuta la expresión de iniciación expresiónInicial, si existe. Esta expresión normalmente inicia uno o más contadores de bucle, pero la sintaxis permite una expresión de cualquier grado de complejidad. Esta expresión también puede declarar variables.
    Se evalúa la expresión expresiónCondicional. Si el valor de expresiónCondicional es verdadero, se ejecutan las instrucciones del bucle. Si el valor de condición es falso, el bucle for termina. (Si la expresión condición se omite por completo, se supone que la condición es verdadera).
    Se ejecuta la instrucción. Para ejecutar varias instrucciones, usa una declaración de bloque ({ ... }) para agrupar esas declaraciones.
    Si está presente, se ejecuta la expresión de actualización expresiónDeActualización.
    El control regresa al paso 2.

Ejemplo

En el siguiente ejemplo, la función contiene una instrucción for que cuenta el número de opciones seleccionadas en una lista de desplazamiento (el elemento `<select>` de HTML representa un control que proporciona un menú de opciones que permite múltiples selecciones). La instrucción for declara la variable i y la inicia a 0. Comprueba que i es menor que el número de opciones en el elemento `<select>`, realiza la siguiente instrucción if e incrementa i después de cada pasada por el bucle.

```html
<form name="selectForm">
  <p>
    <label for="musicTypes"
      >Elija algunos tipos de música, luego haga clic en el botón de
      abajo:</label
    >
    <select id="musicTypes" name="musicTypes" multiple="multiple">
      <option selected="selected">R&B</option>
      <option>Jazz</option>
      <option>Blues</option>
      <option>New Age</option>
      <option>Classical</option>
      <option>Opera</option>
    </select>
  </p>
  <p><input id="btn" type="button" value="¿Cuántos están seleccionados?" /></p>
</form>

<script>
  function howMany(selectObject) {
    let numberSelected = 0;
    for (let i = 0; i < selectObject.options.length; i++) {
      if (selectObject.options[i].selected) {
        numberSelected++;
      }
    }
    return numberSelected;
  }

  let btn = document.getElementById("btn");
  btn.addEventListener("click", function () {
    alert(
      "Número de opciones seleccionadas: " +
        howMany(document.selectForm.musicTypes),
    );
  });
</script>
```

### Declaración do...while

La instrucción do...while se repite hasta que una condición especificada se evalúe como falsa.

Una declaración do...while tiene el siguiente aspecto:

```javascript
do
  expresión
while (condición);
```

exposición siempre se ejecuta una vez antes de que se verifique la condición. (Para ejecutar varias instrucciones, usa una declaración de bloque ({ ... }) para agrupar esas declaraciones).

Si condición es true, la declaración se ejecuta de nuevo. Al final de cada ejecución, se comprueba la condición. Cuando la condición es false, la ejecución se detiene y el control pasa a la declaración que sigue a do...while.
Ejemplo

En el siguiente ejemplo, el bucle do itera al menos una vez y se repite hasta que i ya no sea menor que 5.

```javascript
let i = 0; do { i += 1; console.log(i); } while (i < 5);
Declaración while

Una declaración while ejecuta sus instrucciones siempre que una condición especificada se evalúe como true. Una instrucción while tiene el siguiente aspecto:

while (condición)
  expresión
```

Si la condición se vuelve false, la instrucción dentro del bucle se deja de ejecutar y el control pasa a la instrucción que sigue al bucle.

La prueba de condición ocurre antes de que se ejecute la expresión en el bucle. Si la condición devuelve true, se ejecuta la expresión y la condición se prueba de nuevo. Si la condición devuelve false, la ejecución se detiene y el control se pasa a la instrucción que sigue a while.

Para ejecutar varias instrucciones, usa una declaración de bloque ({ ... }) para agrupar esas declaraciones.
Ejemplo 1

El siguiente ciclo del while se repite siempre que n sea menor que 3:

```javascript
let n = 0;
let x = 0;
while (n < 3) {
  n++;
  x += n;
}
```

Con cada iteración, el bucle incrementa n y agrega ese valor a x. Por lo tanto, x y n toman los siguientes valores:

- Después de la primera pasada: n = 1 y x = 1
- Después de la segunda pasada: n = 2 y x = 3
- Después de la tercera pasada: n = 3 y x = 6

Después de completar la tercera pasada, la condición n < 3 ya no es true, por lo que el bucle termina.Ejemplo 2

Evita los bucles infinitos. Asegúrate de que la condición en un bucle eventualmente se convierta en false; de lo contrario, el bucle nunca terminará. Las declaraciones en el siguiente bucle while se ejecutan indefinidamente porque la condición nunca se vuelve false:

```javascript
// ¡Los bucles infinitos son malos!
while (true) {
  console.log("¡Hola, mundo!");
}
```

### Declaración labeled

Una label proporciona una instrucción con un identificador que te permite hacer referencia a ella en otra parte de tu programa. Por ejemplo, puedes usar una etiqueta para identificar un bucle y luego usar las declaraciones break o continue para indicar si un programa debe interrumpir el bucle o continuar su ejecución.La sintaxis de la instrucción etiquetada es similar a la siguiente:label : instrucción

El valor de label puede ser cualquier identificador de JavaScript que no sea una palabra reservada. La declaración que identifica a una etiqueta puede ser cualquier enunciado.
Ejemplo

En este ejemplo, la etiqueta markLoop identifica un bucle while.

```javascript
markLoop: while (theMark === true) { doSomething(); }
```

### Declaración break

Usa la instrucción break para terminar un bucle, switch o junto con una declaración etiquetada.

   - Cuando usas break sin una etiqueta, inmediatamente termina el while, do-while, for o switch y transfiere el control a la siguiente declaración.
   - Cuando usas break con una etiqueta, termina la declaración etiquetada especificada.

La sintaxis de la instrucción break se ve así:

break;
break [label];

    La primera forma de la sintaxis termina el bucle envolvente más interno o el switch.
    La segunda forma de la sintaxis termina la instrucción etiquetada específica.

Ejemplo 1

El siguiente ejemplo recorre en iteración los elementos de un arreglo hasta que encuentra el índice de un elemento cuyo valor es theValue:

```javascript
for (let i = 0; i < a.length; i++) {
  if (a[i] === theValue) {
    break;
  }
}
```

Ejemplo 2: romper una etiqueta

```javascript
let x = 0;
let z = 0;
labelCancelLoops: while (true) {
  console.log("Bucles externos: " + x);
  x += 1;
  z = 1;
  while (true) {
    console.log("Bucles internos: " + z);
    z += 1;
    if (z === 10 && x === 10) {
      break labelCancelLoops;
    } else if (z === 10) {
      break;
    }
  }
}
```

### Declaración continue

La instrucción continue se puede usar para reiniciar un while, do-while, for, o declaración label.

Cuando utilizas continue sin una etiqueta, finaliza la iteración actual del while, do-while o for y continúa la ejecución del bucle con la siguiente iteración.
A diferencia de la instrucción break, continue no termina la ejecución del bucle por completo. En un bucle while, vuelve a la condición. En un bucle for, salta a la expresión-incremento.
Cuando usas continue con una etiqueta, se aplica a la declaración de bucle identificada con esa etiqueta.

La sintaxis de la instrucción continue se parece a la siguiente:

```javascript
continue [label];
```

Ejemplo 1

El siguiente ejemplo muestra un bucle while con una instrucción continue que se ejecuta cuando el valor de i es 3. Por lo tanto, n toma los valores 1, 3, 7 y 12.

```javascript
let i = 0;
let n = 0;
while (i < 5) {
  i++;
  if (i === 3) {
    continue;
  }
  n += i;
  console.log(n);
}
//1,3,7,12

let i = 0;
let n = 0;
while (i < 5) {
  i++;
  if (i === 3) {
    // continue;
  }
  n += i;
  console.log(n);
}
// 1,3,6,10,15
```

Ejemplo 2

Una declaración etiquetada checkiandj contiene una declaración etiquetada checkj. Si se encuentra continue, el programa termina la iteración actual de checkj y comienza la siguiente iteración. Cada vez que se encuentra continue, checkj reitera hasta que su condición devuelve false. Cuando se devuelve false, el resto de la instrucción checkiandj se completa y checkiandj reitera hasta que su condición devuelve false. Cuando se devuelve false, el programa continúa en la declaración que sigue a checkiandj.

Si continue tuviera una etiqueta de checkiandj, el programa continuaría en la parte superior de la declaración checkiandj.

```javascript
let i = 0; let j = 10; checkiandj: while (i < 4) { console.log(i); i += 1; checkj: while (j > 4) { console.log(j); j -= 1; if ((j % 2) === 0) { continue checkj; } console.log(j + 'es impar.'); } console.log('i = ' + i); console.log('j = ' + j); }
Declaración for...in
```

La instrucción for...in itera una variable especificada sobre todas las propiedades enumerables de un objeto. Para cada propiedad distinta, JavaScript ejecuta las instrucciones especificadas. Una declaración for...in tiene el siguiente aspecto:

```javascript
for (variable in objeto)
  instrucción
```

Ejemplo

La siguiente función toma como argumento un objeto y el nombre del objeto. Luego itera sobre todas las propiedades del objeto y devuelve una cadena que enumera los nombres de las propiedades y sus valores.

```javascript
function dump_props(obj, obj_name) {
  let result = "";
  for (let i in obj) {
    result += obj_name + "." + i + " = " + obj[i] + "<br>";
  }
  result += "<hr>";
  return result;
}
```

Para un objeto car con propiedades make y model, result sería:

```javascript
car.make = Ford;
car.model = Mustang;
```

### Arrays

Aunque puede ser tentador usar esto como una forma de iterar sobre los elementos Array, la instrucción for...in devolverá el nombre de sus propiedades definidas por el usuario además de los índices numéricos.

Por lo tanto, es mejor usar un bucle for tradicional con un índice numérico cuando se itera sobre arreglos, porque la instrucción for...in itera sobre las propiedades definidas por el usuario además de los elementos del arreglo, si modificas el objeto Array (tal como agregar propiedades o métodos personalizados).

### Declaración for...of

La declaración for...of crea un bucle que se repite sobre objetos iterables (incluidos Array, Map, Set, objetos arguments y así sucesivamente), invocando un bucle de iteración personalizado con declaraciones que se ejecutarán para el valor de cada distinta propiedad.

for (variable of objeto)
  expresión

El siguiente ejemplo muestra la diferencia entre un bucle for...of y un bucle for...in. Mientras que for...in itera sobre los nombres de propiedad, for...of itera sobre los valores de propiedad:

```javascript
const arr = [3, 5, 7];
arr.foo = "hola";

for (let i in arr) {
  console.log(i); // logs "0", "1", "2", "foo"
}

for (let i of arr) {
  console.log(i); // logs 3, 5, 7
}
```

[Video en YouTube](https://www.youtube.com/watch?v=cEHDPYCRuaM)

## ¿Cuáles son las diferencias entre const, let y var?

![Diferencias](https://pbs.twimg.com/media/Fsh8Z0tWwAAG2UD.jpg)

JavaScript ES6 trajo como una de sus más grandes actualizaciones nuevas formas de declarar variables: let y const; veamos junto a var, cuales son sus diferencias y cuando utilizar cada una de ellas.
Básicos de variables var

Antes de ES6 la única forma de crear variables en JavaScript era con la palabra var

```javascript
var javascript = true;
```

JavaScript es lo que se conoce como un lenguaje dinámico, eso quiere decir (entre otras cosas) que las variables se crean conforme el programa se ejecuta y el tipo de dato de la variable es almacenada en el valor y no en la variable como tal, por lo tanto puedes crear variables que almacenen diferentes tipos de datos sin tener que declararlos de alguna forma en especial como en otros lenguajes tales como Java o C.

Algunos ejemplos,

```javascript
var javascript = true; // boolean
var edad = 18; // Entero
var precio = 9.99; // Float
var nombre = 'Juan'; // String
```

Puedes notar como utilizamos siempre la palabra var, seguida de un nombre y finalmente asignamos un valor, a diferencia de otros lenguajes no es necesario especificar un tipo de dato en JavaScript.

Con var también puedes crear una variable sin asignarle un valor al momento de crearla.

```javascript
var productos;  // se inicia vacia
```

Y asignar el valor después basado en alguna condición o asignar el valor dependiendo del resultado de una función.

```javascript
var productos;

productos = ['Producto 1', 'Producto 2'];   // la variable productos ya tendrá valores asociados a ella
```

También en var es posible asignar el valor a una variable y después re-escribirlo:

```javascript
var edad = 18;
edad = 19; // el valor ha sido re-asignado
```

De esta forma la variable edad fue creada con el valor 18, pero en algún otro lugar del código puede ser re-escrita o un valor nuevo asignado.
El problema de var (Scope)

Uno de los grandes problemas de las variables con var es lo que en JavaScript se conoce como Scope, el scope es básicamente en que parte de nuestro programa una variable y su valor son accesibles por otro código.

Veamos un ejemplo, si escribes el siguiente código en tu terminal:

```javascript
var nombre = 'Juan';

if(nombre) {
   var nombre = 'Pedro';
   console.log(nombre, ' dentro del IF');
}

console.log(nombre, ' fuera del IF');
```

Notarás que en ambos casos se imprime el valor de ‘Pedro’, si bien da la impresión de que estamos reescribiendo la variable nombre ( o creando una nueva variable) puedes notar que la que esta fuera del if (considerado un Scope Global) también muestra el valor de la que esta dentro, esto hacia que muchos desarrolladores que venian de otros lenguajes como C#, Java o C, consideraran a JavaScript un lenguaje mal diseñado.
Variables con let

Las diferencias entre var y let son mínimas. Ambas pueden guardar cualquier tipo de dato sin declarar que tipo de dato guardarán, el mismo código que utilizamos anteriormente puede ser utilizado con let:

```javascript
var javascript = true; // boolean
var edad = 18; // Entero
var precio = 9.99; // Float
var nombre = 'Juan'; // String
```

También en let, una variable puede ser creada sin tener un valor de inicio.

let productos; // se inicia vacia

y asignarlo más delante:

```javascript
let productos;

productos = ['Producto 1', 'Producto 2']; // la variable productos ya tendrá valores asociados a ella

Al igual que en var, se puede re-asignar un valor a a pesar de crear la variable con un valor previo.

let edad = 18;
edad = 19; // el valor ha sido re-asignado
```

Entonces, si var y let son muy similares ¿En qué se diferencían? El Scope.
Las variables let y el Scope

Utilizando let el Scope de las variables está definido por las llaves { } de un if o una función, utilizando el mismo código anterior pero ahora con let dentro del bloque:

```javascript
var nombre = 'Juan';

if(nombre) {
   let nombre = 'Pedro';
   console.log(nombre, ' dentro del IF');
}

console.log(nombre, ' fuera del IF');
```

Notarás que el resultado es: Pedro dentro del IF y Juan fuera del IF, por lo tanto puedes ver que a diferencia de var, cuando utilizas let el valor no se reescribe y se preserva el valor del bloque de código ( o función), lo cual es mucho mejor resultado y lo esperado.

Si en ambos casos utilizas let nombre tendrás un error, ya que estarás creando 2 variables con el mismo nombre – que también puede llegar a ser confuso y se puede considerar una contradicción – pero es normal tener un error si creas una variable global con un nombre y otra dentro de un bloque con el mismo nombre.
Variables con const

Finalmente tenemos las variables con const, hay diferencias muy claras con let.

El primero es: una variable con const debe tener un valor al ser creada:

```javascript
const nombre = 'Juan'; // Es necesario agregar un valor
```

Si creas una variable con const sin valor asignado, tendrás un error:

const productos;

La segunda diferencia es: No se pueden re-asignar los valores.

```javascript
const edad = 18;
edad = 19;
```

Si ejecutas el código anterior en la consola de tu navegador, notarás que tienes un error: Uncaught TypeError: Assignment to constant variable, esto es debido a que una variable con const no se puede re-asignar.
Las variables const y el Scope

En cuanto al scope, const funciona igual que let, el scope esta definido por las llaves `{ }` y su valor estará únicamente disponible dentro de un bloque de código (if o función).
Conclusión

Ya hoy en día se recomienda utilizar let y const únicamente, pudiste notar que prácticamente let y var son iguales, pero let tiene como gran ventaja tener un Scope y evitar mezclar los valores.

Sin embargo, si estas creando un proyecto que deberá funcionar en IE9 o un navegador anterior, debes tener en cuenta que let y const no son soportados por este navegador ( y nunca lo serán), para ello es recomendado utilizar un transpiler que te permitirá escribir código moderno de JavaScript pero será “compilado” a una versión que sea soportada por un navegador anterior, de esta forma ya podrás utilizar la nueva sintaxis en tus proyectos.

[Video en YouTube](https://www.youtube.com/watch?v=a8SJJPvkGIE)

## ¿Qué es una función de flecha?

![Flecha](https://edteam-media.s3.amazonaws.com/blogs/original/d7917c74-9eb9-495e-bd1f-2f9a2a6a3895.png)

Una expresión de función flecha es una alternativa compacta a una expresión de función tradicional, pero es limitada y no se puede utilizar en todas las situaciones.

Diferencias y limitaciones:

- No tiene sus propios enlaces a this o super y no se debe usar como métodos.
- No tiene argumentos o palabras clave new.target.
- No apta para los métodos call, apply y bind, que generalmente se basan en establecer un ámbito o alcance
- No se puede utilizar como constructor.
- No se puede utilizar yield dentro de su cuerpo.

Pruébalo

```javascript
JavaScript Demo: Functions =>
1
2
3
4
5
const materials = ["Hydrogen", "Helium", "Lithium", "Beryllium"];

console.log(materials.map((material) => material.length));
// Expected output: Array [8, 6, 7, 9]
```

Comparación de funciones tradicionales con funciones flecha

Observa, paso a paso, la descomposición de una "función tradicional" hasta la "función flecha" más simple: Nota: Cada paso a lo largo del camino es una "función flecha" válida

```javascript
// Función tradicional
function (a){
  return a + 100;
}

// Desglose de la función flecha

// 1. Elimina la palabra "function" y coloca la flecha entre el argumento y el corchete de apertura.
(a) => {
  return a + 100;
}

// 2. Quita los corchetes del cuerpo y la palabra "return" — el return está implícito.
(a) => a + 100;

// 3. Suprime los paréntesis de los argumentos
a => a + 100;
```

**Nota:** Como se muestra arriba, los { corchetes }, ( paréntesis ) y "return" son opcionales, pero pueden ser obligatorios.

Por ejemplo, si tienes varios argumentos o ningún argumento, deberás volver a introducir paréntesis alrededor de los argumentos:

```javascript
// Función tradicional
function (a, b){
  return a + b + 100;
}

// Función flecha
(a, b) => a + b + 100;

// Función tradicional (sin argumentos)
let a = 4;
let b = 2;
function (){
  return a + b + 100;
}

// Función flecha (sin argumentos)
let a = 4;
let b = 2;
() => a + b + 100;
```

Del mismo modo, si el cuerpo requiere líneas de procesamiento adicionales, deberás volver a introducir los corchetes Más el "return" (las funciones flecha no adivinan mágicamente qué o cuándo quieres "volver"):

```javascript
// Función tradicional
function (a, b){
  let chuck = 42;
  return a + b + chuck;
}

// Función flecha
(a, b) => {
  let chuck = 42;
  return a + b + chuck;
}
```

Y finalmente, en las funciones con nombre tratamos las expresiones de flecha como variables

```javascript
// Función tradicional
function bob(a) {
  return a + 100;
}

// Función flecha
let bob = (a) => a + 100;
```

Sintaxis básica

Un parámetro. Con una expresión simple no se necesita return:

```javascript
param => expression;
(param) => expression;
```

Varios parámetros requieren paréntesis. Con una expresión simple no se necesita return:

```javascript
(param1, paramN) => expression;
```

Las declaraciones de varias líneas requieren corchetes y return:

```javascript
(param) => {
  let a = 1;
  return a + b;
};
```

Varios parámetros requieren paréntesis. Las declaraciones de varias líneas requieren corchetes y return:

```javascript
(param1, paramN) => {
  let a = 1;
  return a + b;
};
```

Sintaxis avanzada

Para devolver una expresión de objeto literal, se requieren paréntesis alrededor de la expresión:

```javascript
(params) => ({ foo: "a" }); // devuelve el objeto {foo: "a"}
```

Los parámetros rest son compatibles:

```javascript
(a, b, ...r) => expression;
```

Se admiten los parámetros predeterminados:

```javascript
(a = 400, b = 20, c) => expression;
```

Desestructuración dentro de los parámetros admitidos:

```javascript
([a, b] = [10, 20]) => a + b; // el resultado es 30
({ a, b } = { a: 10, b: 20 }) => a + b; // resultado es 30
```

Descripción

Consulta también "ES6 en profundidad: funciones flecha" en hacks.mozilla.org.
"this" y funciones flecha

Una de las razones por las que se introdujeron las funciones flecha fue para eliminar complejidades del ámbito (this) y hacer que la ejecución de funciones sea mucho más intuitiva.

**Nota:** Si this es un misterio para ti, consulta este documento para obtener más información sobre cómo funciona this. Para resumir, this se refiere a la instancia. Las instancias se crean cuando se invoca la palabra clave new. De lo contrario, this se establecerá —de forma predeterminada— en el ámbito o alcance de window.

En las funciones tradicionales de manera predeterminada this está en el ámbito de window:

```javascript
window.age = 10; // <-- ¿me notas?
function Person() {
  this.age = 42; // <-- ¿me notas?
  setTimeout(function () {
    // <-- La función tradicional se está ejecutando en el ámbito de window
    console.log("this.age", this.age); // genera "10" porque la función se ejecuta en el ámbito de window
  }, 100);
}

var p = new Person();
```

Las funciones flecha no predeterminan this al ámbito o alcance de window, más bien se ejecutan en el ámbito o alcance en que se crean:

```javascript
window.age = 10; // <-- ¿me notas?
function Person() {
  this.age = 42; // <-- ¿me notas?
  setTimeout(() => {
    // <-- Función flecha ejecutándose en el ámbito de "p" (una instancia de Person)
    console.log("this.age", this.age); // genera "42" porque la función se ejecuta en el ámbito de Person
  }, 100);
}

var p = new Person();
```

En el ejemplo anterior, la función flecha no tiene su propio this. Se utiliza el valor this del ámbito léxico adjunto; las funciones flecha siguen las reglas normales de búsqueda de variables. Entonces, mientras busca this que no está presente en el ámbito actual, una función flecha termina encontrando el this de su ámbito adjunto.
Relación con el modo estricto

Dado que this proviene del contexto léxico circundante, en el modo estricto se ignoran las reglas con respecto a this.

```javascript
var f = () => {
  "use strict";
  return this;
};

f() === window; // o el objeto global
```

Todas las demás reglas del modo estricto se aplican normalmente.

Advertencia: Comprueba las notas sobre el modo estricto.
Funciones flecha utilizadas como métodos

Como se indicó anteriormente, las expresiones de función flecha son más adecuadas para funciones que no son métodos. Observa qué sucede cuando intentas usarlas como métodos:

```javascript
"use strict";

var obj = {
  // no crea un nuevo ámbito
  i: 10,
  b: () => console.log(this.i, this),
  c: function () {
    console.log(this.i, this);
  },
};

obj.b(); // imprime indefinido, Window {...} (o el objeto global)
obj.c(); // imprime 10, Object {...}
```

Las funciones flecha no tienen su propio this. Otro ejemplo que involucra Object.defineProperty():

```javascript
"use strict";

var obj = {
  a: 10,
};

Object.defineProperty(obj, "b", {
  get: () => {
    console.log(this.a, typeof this.a, this); // indefinida 'undefined' Window {...} (o el objeto global)
    return this.a + 10; // representa el objeto global 'Window', por lo tanto 'this.a' devuelve 'undefined'
  },
});
```

call, apply y bind

Los métodos call, apply y bind NO son adecuados para las funciones flecha, ya que fueron diseñados para permitir que los métodos se ejecuten dentro de diferentes ámbitos, porque las funciones flecha establecen "this" según el ámbito dentro del cual se define la función flecha.

Por ejemplo, call, apply y bind funcionan como se esperaba con las funciones tradicionales, porque establecen el ámbito para cada uno de los métodos:

```javascript
// ----------------------
// Ejemplo tradicional
// ----------------------
// Un objeto simplista con su propio "this".
var obj = {
  num: 100,
};

// Establece "num" en window para mostrar cómo NO se usa.
window.num = 2020; // ¡Ay!

// Una función tradicional simple para operar en "this"
var add = function (a, b, c) {
  return this.num + a + b + c;
};

// call
var result = add.call(obj, 1, 2, 3); // establece el ámbito como "obj"
console.log(result); // resultado 106

// apply
const arr = [1, 2, 3];
var result = add.apply(obj, arr); // establece el ámbito como "obj"
console.log(result); // resultado 106

// bind
var result = add.bind(obj); // estable el ámbito como "obj"
console.log(result(1, 2, 3)); // resultado 106
```

Con las funciones flecha, dado que la función add esencialmente se crea en el ámbito del window (global), asumirá que this es window.

```javascript
// ----------------------
// Ejemplo de flecha
// ----------------------

// Un objeto simplista con su propio "this".
var obj = {
  num: 100,
};

// Establecer "num" en window para mostrar cómo se recoge.
window.num = 2020; // ¡Ay!

// Función flecha
var add = (a, b, c) => this.num + a + b + c;

// call
console.log(add.call(obj, 1, 2, 3)); // resultado 2026

// apply
const arr = [1, 2, 3];
console.log(add.apply(obj, arr)); // resultado 2026

// bind
const bound = add.bind(obj);
console.log(bound(1, 2, 3)); // resultado 2026
```

Quizás el mayor beneficio de usar las funciones flecha es con los métodos a nivel del DOM (setTimeout, setInterval, addEventListener) que generalmente requieren algún tipo de cierre, llamada, aplicación o vinculación para garantizar que la función se ejecute en el ámbito adecuado.

Ejemplo tradicional:

```javascript
var obj = {
  count: 10,
  doSomethingLater: function () {
    setTimeout(function () {
      // la función se ejecuta en el ámbito de window
      this.count++;
      console.log(this.count);
    }, 300);
  },
};

obj.doSomethingLater(); // la consola imprime "NaN", porque la propiedad "count" no está en el ámbito de window.
```

Ejemplo de flecha:

```javascript
var obj = {
  count: 10,
  doSomethingLater: function () {
    // por supuesto, las funciones flecha no son adecuadas para métodos
    setTimeout(() => {
      // dado que la función flecha se creó dentro del "obj", asume el "this" del objeto
      this.count++;
      console.log(this.count);
    }, 300);
  },
};

obj.doSomethingLater();
```

Sin enlace de arguments

Las funciones flecha no tienen su propio objeto arguments. Por tanto, en este ejemplo, arguments simplemente es una referencia a los argumentos del ámbito adjunto:

```javascript
var arguments = [1, 2, 3];
var arr = () => arguments[0];

arr(); // 1

function foo(n) {
  var f = () => arguments[0] + n; // Los argumentos implícitos de foo son vinculantes. arguments[0] es n
  return f();
}

foo(3); // 6
```

En la mayoría de los casos, usar parámetros rest es una buena alternativa a usar un objeto arguments.

```javascript
function foo(n) {
  var f = (...args) => args[0] + n;
  return f(10);
}

foo(1); // 11
```

Uso del operador new

Las funciones flecha no se pueden usar como constructores y arrojarán un error cuando se usen con new.

```javascript
var Foo = () => {};
var foo = new Foo(); // TypeError: Foo no es un constructor
```

Uso de la propiedad prototype

Las funciones flecha no tienen una propiedad prototype.

```javascript
var Foo = () => {};
console.log(Foo.prototype); // undefined
```

Uso de la palabra clave yield

La palabra clave yield no se puede utilizar en el cuerpo de una función flecha (excepto cuando está permitido dentro de las funciones anidadas dentro de ella). Como consecuencia, las funciones flecha no se pueden utilizar como generadores.
Cuerpo de función

Las funciones flecha pueden tener un "cuerpo conciso" o el "cuerpo de bloque" habitual.

En un cuerpo conciso, solo se especifica una expresión, que se convierte en el valor de retorno implícito. En el cuerpo de un bloque, debes utilizar una instrucción return explícita.

```javascript
var func = (x) => x * x;
// sintaxis de cuerpo conciso, "return" implícito

var func = (x, y) => {
  return x + y;
};
// con cuerpo de bloque, se necesita un "return" explícito
```

Devolver objetos literales

Ten en cuenta que devolver objetos literales utilizando la sintaxis de cuerpo conciso params => {object: literal} no funcionará como se esperaba.

```javascript
var func = () => { foo: 1 };
// ¡Llamar a func() devuelve undefined!

var func = () => { foo: function() {} };
// SyntaxError: la declaración function requiere un nombre
```

Esto se debe a que el código entre llaves ({}) se procesa como una secuencia de declaraciones (es decir, foo se trata como una etiqueta, no como una clave en un objeto literal).

Debes envolver el objeto literal entre paréntesis:

```javascript
var func = () => ({ foo: 1 });
```

Saltos de línea

Una función flecha no puede contener un salto de línea entre sus parámetros y su flecha.

```javascript
var func = (a, b, c)
  => 1;
// SyntaxError: expresión esperada, obtuve '=>'
```

Sin embargo, esto se puede modificar colocando el salto de línea después de la flecha o usando paréntesis/llaves como se ve a continuación para garantizar que el código se mantenga bonito y esponjoso. También puedes poner saltos de línea entre argumentos.

```javascript
var func = (a, b, c) => 1;

var func = (a, b, c) => 1;

var func = (a, b, c) => {
  return 1;
};

var func = (a, b, c) => 1;

// no se lanza SyntaxError
```

Orden de procesamiento

Aunque la flecha en una función flecha no es un operador, las funciones flecha tienen reglas de procesamiento especiales que interactúan de manera diferente con prioridad de operadores en comparación con las funciones regulares.

```javascript
let callback;

callback = callback || function() {}; // ok

callback = callback || () => {};
// SyntaxError: argumentos de función flecha no válidos

callback = callback || (() => {});    // bien
```

Ejemplos
Uso básico

```javascript
// Una función flecha vacía devuelve undefinided
let empty = () => {};

(() => "foobar")();
// Devuelve "foobar"
// (esta es una expresión de función invocada inmediatamente)

var simple = (a) => (a > 15 ? 15 : a);
simple(16); // 15
simple(10); // 10

let max = (a, b) => (a > b ? a : b);

// Fácil filtrado de arreglos, mapeo, ...

var arr = [5, 6, 13, 0, 1, 18, 23];

var sum = arr.reduce((a, b) => a + b);
// 66

var even = arr.filter((v) => v % 2 == 0);
// [6, 0, 18]

var double = arr.map((v) => v * 2);
// [10, 12, 26, 0, 2, 36, 46]

// Cadenas de promesas más concisas
promise
  .then((a) => {
    // ...
  })
  .then((b) => {
    // ...
  });

// Funciones flecha sin parámetros que son visualmente más fáciles de procesar
setTimeout(() => {
  console.log("sucederá antes");
  setTimeout(() => {
    // código más profundo
    console.log("Sucederá más tarde");
  }, 1);
}, 1);
```

[Video en YouTube](https://www.youtube.com/watch?v=IpZqeGeIRRg)

## ¿Qué es la deconstrucción de variables?

La deconstrucción de objetos es una sintaxis que permite desempacar valores de arreglos o propiedades de objetos en variables distintas. Esto se hace utilizando una sintaxis similar a la de creación de objetos y arreglos. Veamos un ejemplo básico:

```javascript
const persona = {
  nombre: 'Juan',
  edad: 30,
  ciudad: 'Mazatlán'
};

const { nombre, edad, ciudad } = persona;

console.log(nombre); // Juan
console.log(edad);   // 30
console.log(ciudad); // Mazatlán
```

![Texto alternativo](https://www.wextensible.com/temas/javascript-destructuring/ejemplos/destructuring-object.png)

En este ejemplo, el objeto persona tiene tres propiedades: nombre, edad y ciudad. Utilizando la sintaxis de deconstrucción, creamos tres variables (nombre, edad y ciudad) y les asignamos los valores correspondientes del objeto persona.
Beneficios de la deconstrucción de objetos

    - Código más limpio y legible: La deconstrucción reduce la cantidad de líneas de código necesarias para extraer propiedades de un objeto.
    - Asignación simultánea: Permite asignar múltiples variables en una sola línea, haciendo el código más compacto.
    - Valores por defecto: La deconstrucción permite asignar valores por defecto a variables si la propiedad no existe en el objeto.
    - Renombrado de variables: Se pueden renombrar las variables al deconstruir, lo que es útil para evitar conflictos de nombres.

Características

Asignación de valores por defecto

Es posible asignar valores por defecto a las variables si la propiedad que se intenta deconstruir no existe en el objeto. Esto se hace utilizando el operador =.

```javascript
const persona = {
  nombre: 'Juan',
  edad: 30
};

const { nombre, edad, ciudad = 'Desconocida' } = persona;

console.log(ciudad); // Desconocida
```

En este ejemplo, la propiedad ciudad no existe en el objeto persona, por lo que la variable ciudad toma el valor por defecto 'Desconocida'.
Renombrado de variables

Es posible renombrar las variables mientras se deconstruye un objeto utilizando la sintaxis propiedad: nuevoNombre.

```javascript
const persona = {
  nombre: 'Juan',
  edad: 30
};

const { nombre: nombreCompleto, edad: años } = persona;

console.log(nombreCompleto); // Juan
console.log(años);           // 30
```

En este ejemplo, la propiedad nombre se deconstruye en la variable nombreCompleto y edad en años.
Deconstrucción anidada

La deconstrucción también puede ser utilizada en objetos anidados, permitiendo extraer propiedades de objetos dentro de otros objetos.

```javascript
const persona = {
  nombre: 'Juan',
  direccion: {
    ciudad: 'Mazatlán',
    pais: 'México'
  }
};

const { nombre, direccion: { ciudad, pais } } = persona;

console.log(ciudad); // Mazatlán
console.log(pais);   // México
```

En este ejemplo, extraemos ciudad y pais del objeto direccion que está anidado dentro del objeto persona.
Deconstrucción con parámetros de función

La deconstrucción de objetos es especialmente útil cuando se trabaja con parámetros de funciones, permitiendo pasar objetos completos y deconstruir sus propiedades directamente en la firma de la función.

```javascript
function mostrarInformacion({ nombre, edad, ciudad }) {
  console.log(`Nombre: ${nombre}`);
  console.log(`Edad: ${edad}`);
  console.log(`Ciudad: ${ciudad}`);
}

const persona = {
  nombre: 'Juan',
  edad: 30,
  ciudad: 'Mazatlán'
};

mostrarInformacion(persona);
```

En este ejemplo, la función mostrarInformacion recibe un objeto y deconstruye sus propiedades directamente en los parámetros.
Intercambio de Variables

```javascript
let a = 1, b = 2;
[a, b] = [b, a];

console.log(a); // 2
console.log(b); // 1
```

Deconstrucción en la Importación de Módulos

Otro uso práctico de la deconstrucción es en la importación de módulos. Cuando importamos varios elementos de un módulo, podemos deconstruirlos directamente en la declaración de importación.

```javascript
import { useState, useEffect } from 'react';

// Uso de useState y useEffect
```

En este ejemplo, deconstruimos useState y useEffect directamente desde el módulo 'react'.
Deconstrucción en Ciclos

La deconstrucción puede ser utilizada en ciclos para iterar sobre arreglos de objetos y extraer sus propiedades de manera concisa.

```javascript
const personas = [
  { nombre: 'Juan', edad: 30 },
  { nombre: 'Ana', edad: 25 },
  { nombre: 'Luis', edad: 28 }
];

for (const { nombre, edad } of personas) {
  console.log(`Nombre: ${nombre}, Edad: ${edad}`);
}
```

En este ejemplo, iteramos sobre un arreglo de objetos personas y deconstruimos nombre y edad directamente en el ciclo for...of.
Deconstrucción y Rest Operator

La deconstrucción se puede combinar con el operador rest (...) para capturar el resto de las propiedades de un objeto en una nueva variable.

```javascript
const persona = {
  nombre: 'Juan',
  edad: 30,
  ciudad: 'Mazatlán',
  profesion: 'Ingeniero'
};

const { nombre, edad, ...resto } = persona;

console.log(nombre); // Juan
console.log(edad);   // 30
console.log(resto);  // { ciudad: 'Mazatlán', profesion: 'Ingeniero' }
```

En este ejemplo, nombre y edad se extraen del objeto persona, y el resto de las propiedades (ciudad y profesion) se agrupan en el objeto resto.
Deconstrucción de Arrays

Aunque este artículo se centra en objetos, es importante mencionar que la deconstrucción también funciona con arrays:

```javascript
const [primero, segundo, ...resto] = [1, 2, 3, 4, 5];
console.log(primero); // 1
console.log(segundo); // 2 console.log(resto);   // [3, 4, 5]
```

Casos prácticos
Manipulación de objetos en APIs

Cuando se trabaja con datos provenientes de APIs, la deconstrucción puede simplificar la manipulación de los datos. Por ejemplo:

```javascript
fetch('https://api.example.com/persona/1')
  .then(response => response.json())
  .then(({ nombre, edad, ciudad }) => {
    console.log(`Nombre: ${nombre}`);
    console.log(`Edad: ${edad}`);
    console.log(`Ciudad: ${ciudad}`);
  });
```

Estado en React

En React, la deconstrucción se usa frecuentemente al trabajar con el estado y las propiedades de los componentes.

```jsx
function Componente({ nombre, edad, ciudad }) {
  return (
    <div>
      <h1>{nombre}</h1>
      <p>Edad: {edad}</p>
      <p>Ciudad: {ciudad}</p>
    </div>
  );
}

const persona = {
  nombre: 'Juan',
  edad: 30,
  ciudad: 'Mazatlán'
};

<Componente {...persona} />;
```

En este ejemplo, se pasa un objeto persona al componente Componente y se deconstruyen las propiedades directamente en los parámetros de la función.
Validación y Limpieza de Datos

La deconstrucción también es útil para la validación y limpieza de datos al recibir objetos con múltiples propiedades.

```jsx
function procesarUsuario({ nombre, edad, email }) {
  if (!nombre) {
    throw new Error('El nombre es requerido');
  }
  if (!email.includes('@')) {
    throw new Error('Email no válido');
  }
  // Procesar usuario
}

const usuario = {
  nombre: 'Juan',
  edad: 30,
  email: 'juan@example.com'
};

procesarUsuario(usuario);
```

En este ejemplo, se deconstruyen las propiedades nombre, edad y email del objeto usuario para realizar validaciones antes de procesar los datos.
Conclusión

La deconstrucción de objetos en JavaScript es una característica poderosa que mejora la legibilidad y eficiencia del código. Permite extraer propiedades de objetos de manera concisa, asignar valores por defecto, renombrar variables y trabajar con objetos anidados y parámetros de funciones. Su uso adecuado puede simplificar considerablemente la manipulación de datos, especialmente en aplicaciones complejas y al trabajar con APIs.

En resumen, la deconstrucción es una herramienta esencial en el arsenal de cualquier desarrollador de JavaScript moderno, facilitando un código más claro, conciso y mantenible. Si aún no la has incorporado en tus proyectos, es un buen momento para empezar a hacerlo y aprovechar sus beneficios.

[Video en YouTube](https://www.youtube.com/watch?v=vVZJWPxMuFY)

## ¿Qué hace el operador de extensión en JS?

El operador de extensión (spread operator) se representa con tres puntos (...) y se utiliza para expandir elementos de iterables (como arrays o strings) en lugares donde se esperan cero o más argumentos (en llamadas a funciones) o elementos (en arrays literales) o propiedades (en objetos literales).

El operador de extensión es una herramienta poderosa que facilita la manipulación de arrays y objetos, nos permite clonarlos, combinarlos y pasar sus elementos como argumentos de una función facilmente.

Usos del operador de extensión:

### En arrays

Clonar un array:

```javascript
const arr1 = [1, 2, 3];
const arr2 = [...arr1];
console.log(arr2); // [1, 2, 3]
```

Combinar arrays:

```javascript
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const combined = [...arr1, ...arr2];
console.log(combined); // [1, 2, 3, 4, 5, 6]
```

### En objetos

Clonar un objeto:

```javascript
const obj1 = { a: 1, b: 2 };
const obj2 = { ...obj1 };
console.log(obj2); // { a: 1, b: 2 }
```

Combinar objetos:

```javascript
const obj1 = { a: 1, b: 2 };
const obj2 = { c: 3, d: 4 };
const combined = { ...obj1, ...obj2 };
console.log(combined); // { a: 1, b: 2, c: 3, d: 4 }
```

### En funciones

Pasar un array como argumentos individuales

```javascript
const numbers = [1, 2, 3];
function add(x, y, z) {
return x + y + z;
}
console.log(add(...numbers)); // 6
```

Ejemplos:

Clonar y combinar arrays.

```javascript
const fruits = ['apple', 'banana'];
const moreFruits = ['orange', 'grape'];
const allFruits = [...fruits, ...moreFruits];
console.log(allFruits); // ['apple', 'banana', 'orange', 'grape']
```

Clonar y combinar objetos.

```javascript
const person = { name: 'John', age: 30 };
const job = { title: 'Developer', company: 'XYZ' };
const employee = { ...person, ...job };
console.log(employee); // { name: 'John', age: 30, title: 'Developer', company: 'XYZ' }
```

Pasar elementos de un array como argumentos de una función

```javascript
const numbers = [5, 10, 15];
function multiply(a, b, c) {
 return a * b * c;
}
console.log(multiply(...numbers)); // 750
```

[Video en YouTube](https://www.youtube.com/watch?v=aBcYXgtlH4E)

## ¿Qué es la programación orientada a objetos?

La Programación Orientada a Objetos (POO) es un paradigma de programación, es decir, un modelo o un estilo de programación que nos da unas guías sobre cómo trabajar con él. Se basa en el concepto de clases y objetos. Este tipo de programación se utiliza para estructurar un programa de software en piezas simples y reutilizables de planos de código (clases) para crear instancias individuales de objetos.

A lo largo de la historia, han ido apareciendo diferentes paradigmas de programación. Lenguajes secuenciales como COBOL o procedimentales como Basic o C, se centraban más en la lógica que en los datos. Otros más modernos como Java, C# y Python, utilizan paradigmas para definir los programas, siendo la Programación Orientada a Objetos la más popular.

Con el paradigma de Programación Orientado a Objetos lo que buscamos es dejar de centrarnos en la lógica pura de los programas, para empezar a pensar en objetos, lo que constituye la base de este paradigma. Esto nos ayuda muchísimo en sistemas grandes, ya que en vez de pensar en funciones, pensamos en las relaciones o interacciones de los diferentes componentes del sistema.

![Texto alternativo](https://profile.es/wp-content/media/POO.jpg)

Un programador diseña un programa de software organizando piezas de información y comportamientos relacionados en una plantilla llamada clase. Luego, se crean objetos individuales a partir de la plantilla de clase. Todo el programa de software se ejecuta haciendo que varios objetos interactúen entre sí para crear un programa más grande.
Claves de la Programación Orientada a Objetos

La POO se inspira en la forma en que percibimos y entendemos el mundo que nos rodea. Imagina que estás construyendo un sistema de gestión de una biblioteca. En lugar de pensar en términos de algoritmos y estructuras de datos, la POO te invita a considerar las entidades que existen en el contexto de la biblioteca, como libros, bibliotecarios y usuarios.

En este enfoque, cada una de estas entidades se convierte en un objeto, con propiedades (datos) y comportamientos (funcionalidades). Por ejemplo, un objeto «Libro» puede tener atributos como el título, el autor y el año de publicación, así como métodos para obtener información sobre el libro, prestarlo o devolverlo a la biblioteca.

La clave de la POO radica en la interacción entre estos objetos. Pueden comunicarse entre sí enviándose mensajes y colaborando para lograr un objetivo común. Por ejemplo, un objeto «Usuario» podría enviar un mensaje al objeto «Libro» para solicitar su préstamo, y este último respondería actualizando su estado interno.

### ¿Por qué POO?

La Programación Orientada a objetos permite que el código sea reutilizable, organizado y fácil de mantener. Sigue el principio de desarrollo de software utilizado por muchos programadores DRY (Don’t Repeat Yourself), para evitar duplicar el código y crear de esta manera programas eficientes. Además, evita el acceso no deseado a los datos o la exposición de código propietario mediante la encapsulación y la abstracción, de la que hablaremos en detalle más adelante.
Clases, objetos e instancias

### ¿Cómo se crean los programas orientados a objetos?

Resumiendo mucho, consistiría en hacer clases y crear objetos a partir de estas clases. Las clases forman el modelo a partir del que se estructuran los datos y los comportamientos.

El primer y más importante concepto de la POO es la distinción entre clase y objeto.

Una clase es una plantilla. Define de manera genérica cómo van a ser los objetos de un determinado tipo. Por ejemplo, una clase para representar a animales puede llamarse ‘animal’ y tener una serie de atributos, como ‘nombre’ o ‘edad’ (que normalmente son propiedades), y una serie con los comportamientos que estos pueden tener, como caminar o comer, y que a su vez se implementan como métodos de la clase (funciones).

Un ejemplo sencillo de un objeto, como decíamos antes, podría ser un animal. Un animal tiene una edad, por lo que creamos un nuevo atributo de ‘edad’ y, además, puede envejecer, por lo que definimos un nuevo método. Datos y lógica. Esto es lo que se define en muchos programas como la definición de una clase, que es la definición global y genérica de muchos objetos.
Programación Orientada a Objetos

Con la clase se pueden crear instancias de un objeto, cada uno de ellos con sus atributos definidos de forma independiente. Con esto podríamos crear un gato llamado Paco, con 3 años de edad, y otro animal, este tipo perro y llamado Pancho, con una de edad de 4 años. Los dos están definidos por la clase animal, pero son dos instancias distintas. Por lo tanto, llamar a sus métodos puede tener resultados diferentes. Los dos comparten la lógica, pero cada uno tiene su estado de forma independiente.

Todo esto, junto con los principios que vamos a ver a continuación, son herramientas que nos pueden ayudar a escribir un código mejor, más limpio y reutilizable.
4 Principios de la Programación Orientada a Objetos

### La encapsulación

La encapsulación contiene toda la información importante de un objeto dentro del mismo y solo expone la información seleccionada al mundo exterior.
Esta propiedad permite asegurar que la información de un objeto esté oculta para el mundo exterior, agrupando en una Clase las características o atributos que cuentan con un acceso privado, y los comportamientos o métodos que presentan un acceso público.

La encapsulación de cada objeto es responsable de su propia información y de su propio estado. La única forma en la que este se puede modificar es mediante los propios métodos del objeto. Por lo tanto, los atributos internos de un objeto deberían ser inaccesibles desde fuera, pudiéndose modificar sólo llamando a las funciones correspondientes. Con esto conseguimos mantener el estado a salvo de usos indebidos o que puedan resultar inesperados.

Usamos de ejemplo un coche para explicar la encapsulación. El coche comparte información pública a través de las luces de freno o intermitentes para indicar los giros (interfaz pública). Por el contrario, tenemos la interfaz interna, que sería el mecanismo propulsor del coche, que está oculto bajo el capó. Cuando se conduce un automóvil es necesario indicar a otros conductores tus movimientos, pero no exponer datos privados sobre el tipo de carburante o la temperatura del motor, ya que son muchos datos, lo que confundiría al resto de conductores.

### La abstracción

La abstracción es cuando el usuario interactúa solo con los atributos y métodos seleccionados de un objeto, utilizando herramientas simplificadas de alto nivel para acceder a un objeto complejo.

En la programación orientada a objetos, los programas suelen ser muy grandes y los objetos se comunican mucho entre sí. El concepto de abstracción facilita el mantenimiento de un código de gran tamaño, donde a lo largo del tiempo pueden surgir diferentes cambios.

Así, la abstracción se basa en usar cosas simples para representar la complejidad. Los objetos y las clases representan código subyacente, ocultando los detalles complejos al usuario. Por consiguiente, supone una extensión de la encapsulación. Siguiendo con el ejemplo del coche, no es necesario que conozcas todos los detalles de cómo funciona el motor para poder conducirlo.

### La herencia

La herencia define relaciones jerárquicas entre clases, de forma que atributos y métodos comunes puedan ser reutilizados. Las clases principales extienden atributos y comportamientos a las clases secundarias. A través de la definición en una clase de los atributos y comportamientos básicos, se pueden crear clases secundarias, ampliando así la funcionalidad de la clase principal y agregando atributos y comportamientos adicionales.

Volviendo al ejemplo de los animales, se puede usar una sola clase de animal y agregar un atributo de tipo de animal que especifique el tipo de animal. Los diferentes tipos de animales necesitarán diferentes métodos, por ejemplo, las aves deben poder poner huevos y los peces, nadan. Incluso cuando los animales tienen un método en común, como moverse, la implementación necesitaría muchas declaraciones «si» para garantizar el comportamiento de movimiento correcto. Por ejemplo, las ranas saltan, mientras que las serpientes se deslizan. El principio de herencia nos permite solucionar este problema.

### El polimorfismo

El polimorfismo consiste en diseñar objetos para compartir comportamientos, lo que nos permite procesar objetos de diferentes maneras. Es la capacidad de presentar la misma interfaz para diferentes formas subyacentes o tipos de datos. Al utilizar la herencia, los objetos pueden anular los comportamientos principales compartidos, con comportamientos secundarios específicos. El polimorfismo permite que el mismo método ejecute diferentes comportamientos de dos formas: anulación de método y sobrecarga de método.

Alrededor de estos principios de la programación orientada a objetos se construyen muchas cosas. Por ejemplo, los Principios SOLID, o los Patrones de diseño, que son recetas que se aplican a problemas recurrentes que se han encontrado y se repiten en varios proyectos.
Beneficios de Programación Orientada a Objetos

    Reutilización del código.
    Convierte cosas complejas en estructuras simples reproducibles.
    Evita la duplicación de código.
    Permite trabajar en equipo gracias al encapsulamiento ya que minimiza la posibilidad de duplicar funciones cuando varias personas trabajan sobre un mismo objeto al mismo tiempo.
    Al estar la clase bien estructurada permite la corrección de errores en varios lugares del código.
    Protege la información a través de la encapsulación, ya que solo se puede acceder a los datos del objeto a través de propiedades y métodos privados.
    La abstracción nos permite construir sistemas más complejos y de una forma más sencilla y organizada.

Implementar POO en diferentes lenguajes

Implementar la Programación Orientada a Objetos (POO) en diferentes lenguajes implica utilizar las características y sintaxis específicas de cada uno. A continuación, te indicamos una breve descripción de cómo realizarlo en algunos lenguajes populares y cómo aprovechar sus ventajas para construir aplicaciones sólidas y flexibles:

- Java:
        Define clases utilizando la palabra clave «class» y especifica atributos y métodos dentro de ellas.
        Utiliza la herencia con la palabra clave «extends» para crear subclases que hereden características de una clase base.
        Aprovecha las interfaces para definir contratos que las clases deben implementar.
        Aprovecha el polimorfismo para tratar objetos de diferentes clases de manera uniforme, utilizando métodos con la misma firma en diferentes clases.
        Utiliza la encapsulación para ocultar los detalles internos de los objetos y proporcionar una interfaz pública para interactuar con ellos.
- C++:
        Define clases utilizando la palabra clave «class» y especifica atributos y métodos dentro de ellas.
        Utiliza la herencia con los operadores de acceso «public», «private» y «protected» para establecer la visibilidad de los miembros heredados.
        Aprovecha las funciones virtuales y la herencia múltiple para lograr polimorfismo.
        Utiliza la encapsulación con los modificadores de acceso «public», «private» y «protected» para controlar el acceso a los miembros de una clase.
- Python:
        Define clases utilizando la palabra clave «class» y especifica atributos y métodos dentro de ellas.
        Aprovecha la herencia utilizando la clase base entre paréntesis al definir una clase.
        Utiliza la herencia múltiple y el polimorfismo de manera natural, ya que Python lo permite.
        Aprovecha las propiedades y los decoradores para implementar la encapsulación y controlar el acceso a los atributos de una clase.
- C#:
        Define clases utilizando la palabra clave «class» y especifica atributos y métodos dentro de ellas.
        Utiliza la herencia con los operadores de acceso «public» y «protected» para establecer la visibilidad de los miembros heredados.
        Aprovecha las interfaces para definir contratos que las clases deben implementar.
        Utiliza el polimorfismo utilizando la palabra clave «virtual» para los métodos en la clase base y «override» en las subclases.
        Utiliza los modificadores de acceso «public», «private» y «protected» para lograr encapsulación y controlar el acceso a los miembros de una clase.

Al aprovechar las ventajas de la POO en estos lenguajes, puedes construir aplicaciones sólidas y flexibles:

    Reutilización de código: Puedes crear y reutilizar clases y objetos en diferentes partes de tu aplicación, evitando la duplicación de código y mejorando la eficiencia.
    Modularidad: Al dividir tu aplicación en módulos o clases independientes, puedes mejorar la organización y facilitar el mantenimiento y la actualización del código.
    Flexibilidad y escalabilidad: La POO te permite extender y modificar fácilmente el comportamiento de tus objetos a medida que evolucionan los requisitos de tu aplicación.
    Mantenibilidad: La estructura y la organización de la POO hacen que el código sea

Conclusión

La Programación Orientada a Objetos es actualmente el paradigma que más se utiliza para diseñar aplicaciones y programas informáticos. Son muchas sus ventajas, principalmente cuando necesitas resolver desafíos de programación complejos. Permite una mejor estructura de datos y reutilización del código, lo que facilita el ahorro de tiempo a largo plazo. Eso sí, para ello se requiere pensar bien en la estructura del programa, planificar al comienzo de la codificación, así como analizar los requisitos en clases simples y reutilizables que se pueden usar para diseñar instancias de objetos.

[Video en YouTube](https://www.youtube.com/watch?v=tTPeP5dVuA4)

## ¿Qué es una promesa en JS?

Las promesas en JavaScript no solo representan el resultado de una operación asincrónica, sino que también proporcionan métodos que facilitan el manejo y la manipulación de los datos una vez que la promesa se resuelve.

Una promesa es un objeto que representa un valor que puede que esté disponible «ahora», en un «futuro» o que «nunca» lo esté. Como no se sabe cuándo va a estar disponible, todas las operaciones dependientes de ese valor, tendrán que posponerse en el tiempo.
Métodos de las promesas en JavaScript

![Promesa](https://lenguajejs.com/asincronia/promesas/que-son/promises.png)

Aquí están algunos de los métodos más comunes que puedes utilizar:

- `.then()`: Este método se utiliza para manejar el resultado exitoso de una promesa. Recibe una función que se ejecutará cuando la promesa se resuelva con éxito y puede recibir el resultado como argumento.
- `.catch()`: Se utiliza para manejar errores que puedan ocurrir durante la ejecución de la promesa. Puedes encadenar .catch() después de .then() para manejar errores específicos.
- `.finally()`: Este método se utiliza para ejecutar una función después de que la promesa se resuelva o se rechace, independientemente del resultado. Es útil para realizar tareas de limpieza o acciones que deben ocurrir sin importar el resultado de la promesa.
- `Promise.all(iterable)`: Este método permite manejar múltiples promesas al mismo tiempo y resuelve una promesa una vez que todas las promesas del iterable se hayan resuelto o alguna de ellas se haya rechazado.
- `Promise.race(iterable)`: Este método resuelve una promesa tan pronto como una de las promesas en el iterable se resuelva o se rechace. Es útil cuando deseas obtener el resultado más rápido de múltiples promesas.

Estados de las promesas en JavaScript

Una promesa puede estar en los siguientes tres estados:

    Pendiente (pending). Es el estado inicial al crear una promesa.
    Resuelta con éxito (fulfilled). Estará resuelta en el momento que llamemos a resolve y, a continuación, se ejecutará la función que pasamos al método .then. Debemos de tener en cuenta que, una vez resuelta, no podremos modificar el valor de la promesa, aunque sí podríamos correr la misma instrucción para obtener un valor distinto y hacerlo las veces que deseemos.
    Rechazada (rejected). También puede ocurrir que se complete pero sea rechazada por un error, pasando a continuación a ejecutar la función que pasamos a .catch.

### Cómo se crea una promesa en JavaScript

Se puede crear una promesa con el constructor promise y pasándole una función con dos parámetros: resolve y reject, que nos deja decirle si ha sido resuelta o rechazada.

```javascript
const promise = new Promise((resolve, reject) => {
                const number = Math.floor(Math.random() * 12);
                setTimeout(
                               () => number > 4
                                               ? resolve(number)
                                               : reject(new Error('Menor a 4')),
                               2000
                );
});

promise
                .then(number => console.log(number))
                .catch(error => console.error(error));
```

En el ejemplo, hemos creado una promesa que se completará en 2 segundos. Si el número aleatorio que hemos generado es mayor a 4, se resolverá; en caso contrario, se rechaza y se muestra un error.
Promesas en JavaScript en cadena (Chaining)

En ocasiones, necesitamos ejecutar varias operaciones asíncronas una tras otra, o lo que es lo mismo, después de una operación ejecutada con éxito, comienza la siguiente. Esto tiene fácil resolución utilizando una secuencia de promesas en cadena.

El archivo, que vamos a llamar texto.txt, devuelve una cadena con la ubicación de otro archivo y seguido de esto, queremos leer ese segundo archivo. Utilizando promesas, quedaría así:

```javascript
readFile('./texto.txt')
                .then(readFile)
                .then(data => console.log(data))
                .catch(error => console.error(error));
```

Lo que hacemos es leer texto.txt.

- Si ocurre un error, la promesa se rechaza y mostramos el error con console.error.
- Si lo lee, ejecutamos su lectura en el primer .then y corremos un nuevo readFile.

Este segundo readFile devuelve una nueva promesa.

- Si hay un error, ejecuta el .catch
- Si no, se ejecuta el segundo .then, que recibe el contenido del segundo archivo y lo muestra en consola.

Podremos encadenar tantos .then como necesitemos y ejecutar funciones que devuelvan promesas.
Ejemplo de promesa en cadena

```javascript
import { resolve } from 'path';
readFile('./texto.txt.')
                .then(resolve)
                .then(readFile)
                .then(data => console.log(data))
                .catch(error => console.error(error));
```

### Conclusiones sobre las promesas en JavaScript

Las promesas en JavaScript son una herramienta que nos ayuda a manejar operaciones asincrónicas de manera eficiente. Por ello, usarlas de manera adecuada es fundamental para el correcto desarrollo de aplicaciones web, ya que son acciones que se resolverán a futuro (cuando se pueda) y que sabremos si se llevaron a cabo con éxito o no.

Así, las promesas son un componente importante dentro de la programación y su dominio es una habilidad valiosa para cualquier desarrollador. Además, su importancia se extiende hasta el ámbito del hosting web y los dominios, donde las operaciones asincrónicas y la eficiencia en la ejecución son clave para el funcionamiento óptimo de sitios web.

[Video en YouTube](https://www.youtube.com/watch?v=rKK1q7nFt7M)

## ¿Qué hacen async y await por nosotros?

Existe una sintaxis especial para trabajar con promesas de una forma más confortable, llamada “async/await”. Es sorprendentemente fácil de entender y usar.
Funciones async

Comencemos con la palabra clave async. Puede ser ubicada delante de una función como aquí:

```javascript
async function f() {
  return 1;
}
```

La palabra “async” ante una función significa solamente una cosa: que la función siempre devolverá una promesa. Otros valores serán envueltos y resueltos en una promesa automáticamente.

Por ejemplo, esta función devuelve una promesa resuelta con el resultado de 1; Probémosla:

```javascript
async function f() {
  return 1;
}

f().then(alert); // 1
```

…Podríamos explícitamente devolver una promesa, lo cual sería lo mismo:

```javascript
async function f() {
  return Promise.resolve(1);
}

f().then(alert); // 1
```

Entonces, async se asegura de que la función devuelva una promesa, o envuelve las no promesas y las transforma en una. Bastante simple, ¿correcto? Pero no solo eso. Hay otra palabra, await, que solo trabaja dentro de funciones async y es muy interesante.
Await

La sintaxis:

```javascript
// funciona solamente dentro de funciones async
let value = await promise;
```

await hace que JavaScript espere hasta que la promesa responda y devuelve su resultado.

Aquí hay un ejemplo con una promesa que resuelve en 1 segundo:

```javascript
async function f() {

  let promise = new Promise((resolve, reject) => {
    setTimeout(() => resolve("¡Hecho!"), 1000)
  });

  let result = await promise; // espera hasta que la promesa se resuelva (*)
  alert(result); // "¡Hecho!"
}
f();
```

La ejecución de la función es pausada en la línea (*) y se reanuda cuando la promesa responde, con result volviéndose su resultado. Entonces el código arriba muestra “¡Hecho!” en un segundo.

Enfaticemos: await literalmente suspende la ejecución de la función hasta que se establezca la promesa, y luego la reanuda con el resultado de la promesa. Eso no cuesta ningún recurso de CPU, porque el motor de JavaScript puede hacer otros trabajos mientras tanto: ejecutar otros scripts, manejar eventos, etc.

Es simplemente una sintaxis más elegante para tener el resultado de una promesa que promise.then, es más fácil de leer y de escribir.
No se puede usar await en funciones comunes

Si tratamos de usar await en una función no async, tendremos un error de sintaxis:

```javascript
function f() {
  let promise = Promise.resolve(1);
  let result = await promise; // Syntax error
}
```

Es posible que obtengamos este error si olvidamos poner async antes de una función. Como se dijo, “await” solo funciona dentro de una función async.

Tomemos el ejemplo showAvatar() del capítulo Encadenamiento de promesas y rescribámoslo usando async/await:

- Necesitaremos reemplazar los llamados .then con await.
- También debemos hacer que la función sea async para que aquellos funcionen.

```javascript
async function showAvatar() {

  // leer nuestro JSON
  let response = await fetch('/article/promise-chaining/user.json');
  let user = await response.json();

  // leer usuario github
  let githubResponse = await fetch(`https://api.github.com/users/${user.name}`);
  let githubUser = await githubResponse.json();

  // muestra el avatar
  let img = document.createElement('img');
  img.src = githubUser.avatar_url;
  img.className = "promise-avatar-example";
  document.body.append(img);

  // espera 3 segundos
  await new Promise((resolve, reject) => setTimeout(resolve, 3000));
  img.remove();
  return githubUser;
}

showAvatar();
```

Bien limpio y fácil de leer, ¿no es cierto? Mucho mejor que antes.
Los navegadores modernos permiten await en el nivel superior de los módulos

En los navegadores modernos, await de nivel superior funciona, siempre que estamos dentro de un módulo. Cubriremos módulos en el artículo Módulos, introducción.

Por ejemplo:

```javascript
// asumimos que este código se ejecuta en el nivel superior dentro de un módulo
let response = await fetch('/article/promise-chaining/user.json');
let user = await response.json();

console.log(user);
```

Si no estamos usando módulos, o necesitamos soportar navegadores antiguos, tenemos una receta universal: envolverlos en una función async anónima.

Así:

```javascript
(async () => {
  let response = await fetch('/article/promise-chaining/user.json');
  let user = await response.json();
  ...
})();

await acepta “thenables”
```

Tal como promise.then, await nos permite el uso de objetos “thenable” (aquellos con el método then). La idea es que un objeto de terceras partes pueda no ser una promesa, sino compatible con una: si soporta .then, es suficiente para el uso con await.

Aquí hay una demostración de la clase Thenable; el await debajo acepta sus instancias:

```javascript
class Thenable {
  constructor(num) {
    this.num = num;
  }
  then(resolve, reject) {
    alert(resolve);
    // resuelve con this.num*2 después de 1000ms
    setTimeout(() => resolve(this.num * 2), 1000); // (*)
  }
}

async function f() {
  // espera durante 1 segundo, entonces el resultado se vuelve 2
  let result = await new Thenable(1);
  alert(result);
}

f();
```

Si await obtiene un objeto no-promesa con .then, llama tal método proveyéndole con las funciones incorporadas resolve y reject como argumentos (exactamente como lo hace con ejecutores Promise regulares). Entonce await espera hasta que une de ellos es llamado (en el ejemplo previo esto pasa en la línea (*)) y entonces procede con el resultado.
Métodos de clase Async

Para declarar un método de clase async, simplemente se le antepone async:

```javascript
class Waiter {
  async wait() {
    return await Promise.resolve(1);
  }
}

new Waiter()
  .wait()
  .then(alert); // 1 (lo mismo que (result => alert(result)))
```

El significado es el mismo: Asegura que el valor devuelto es una promesa y habilita await.
Manejo de Error

Si una promesa se resuelve normalmente, entonces await promise devuelve el resultado. Pero en caso de rechazo, dispara un error, tal como si hubiera una instrucción throw en aquella línea.

Este código:

```javascript
async function f() {
  await Promise.reject(new Error("Whoops!"));
}
```

…es lo mismo que esto:

```javascript
async function f() {
  throw new Error("Whoops!");
}
```

En situaciones reales, la promesa tomará algún tiempo antes del rechazo. En tal caso habrá un retardo antes de que await dispare un error.

Podemos atrapar tal error usando try..catch, de la misma manera que con un throw normal:

```javascript
async function f() {

  try {
    let response = await fetch('http://no-such-url');
  } catch(err) {
    alert(err); // TypeError: failed to fetch
  }
}

f();
```

En el caso de un error, el control salta al bloque catch. Podemos también envolver múltiples líneas:

```javascript
async function f() {

  try {
    let response = await fetch('/no-user-here');
    let user = await response.json();
  } catch(err) {
    // atrapa errores tanto en fetch como en response.json
    alert(err);
  }
}

f();
```

Si no tenemos try..catch, entonces la promesa generada por el llamado de la función async f() se vuelve rechazada. Podemos añadir .catch para manejarlo:

```javascript
async function f() {
  let response = await fetch('http://no-such-url');
}

// f() se vuelve una promesa rechazada
f().catch(alert); // TypeError: failed to fetch // (*)
```

Si olvidamos añadir .catch allí, obtendremos un error de promesa no manejado (visible en consola). Podemos atrapar tales errores usando un manejador de evento global unhandledrejection como está descrito en el capítulo Manejo de errores con promesas.
async/await y promise.then/catch

Cuando usamos async/await, raramente necesitamos .then, porque await maneja la espera por nosotros. Y podemos usar un try..catch normal en lugar de .catch. Esto usualmente (no siempre) es más conveniente.

Pero en el nivel superior del código, cuando estamos fuera de cualquier función async, no estamos sintácticamente habilitados para usar await, entonces es práctica común agregar .then/catch para manejar el resultado final o errores que caigan a través, como en la línea (*) del ejemplo arriba.
async/await funciona bien con Promise.all

Cuando necesitamos esperar por múltiples promesas, podemos envolverlas en un Promise.all y luego await:

```javascript
// espera por el array de resultados
let results = await Promise.all([
  fetch(url1),
  fetch(url2),
  ...
]);
```

En caso de error, se propaga como es usual, desde la promesa que falla a Promise.all, y entonces se vuelve una excepción que podemos atrapar usando try..catch alrededor del llamado.
Resumen

El comando async antes de una función tiene dos efectos:

- Hace que siempre devuelva una promesa.
- Permite que sea usado await dentro de ella.

El comando await antes de una promesa hace que JavaScript espere hasta que la promesa responda. Entonces:

- Si es un error, la excepción es generada — lo mismo que si throw error fuera llamado en ese mismo lugar.
- De otro modo, devuelve el resultado.

Juntos proveen un excelente marco para escribir código asincrónico que es fácil de leer y escribir.

Con async/await raramente necesitamos escribir promise.then/catch, pero aún no deberíamos olvidar que están basados en promesas porque a veces (ej. como en el nivel superior de código) tenemos que usar esos métodos. También Promise.all es adecuado cuando esperamos por varias tareas simultáneas.

[Video en YouTube](https://www.youtube.com/watch?v=X5IJMskNG10)

