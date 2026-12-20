---
layout: unidad
slug: unidad-2
title: Elementos de un programa informático
description: Tipos de datos, variables, operadores.
asignatura: programacion
orden: 2
ras: [1]
---

# Ejecución de un programa

Cuando un programa se ejecuta, las instrucciones que lo componen se procesan, por lo general, de manera secuencial, es decir, siguiendo un orden establecido. El programa comienza ejecutando la primera instrucción y, una vez finalizada, pasa a la siguiente, continuando así hasta llegar al final del programa o hasta que se encuentre una instrucción que altere el flujo de ejecución.

Este proceso puede entenderse como una lectura de arriba hacia abajo, en la que cada instrucción se ejecuta en el orden en que ha sido escrita, salvo que existan estructuras de control que modifiquen dicho orden, como condicionales, bucles o llamadas a funciones.

# Elementos básicos de un programa
## Las variables

Las variables son espacios de memoria donde se va a almacenar información. Podemos entenderlas como cajones etiquetados. Cada variable tiene un tipo de dato, un nombre y el dato.

El nombre de la variable es arbitrario, sin embargo es recomendable utilizar nombres descriptivos que nos permitan saber qué información es almacenada en ellas.

{% capture codigo %}
int x = 20; // Nombre no descriptivo, no sabemos qué información se quiere almacenar en "x"
int edad = 20; // Nombre descriptivo, sabemos que la variable "edad" almacena un número que hace referencia a una edad{% endcapture %}

{% include editor-fijo.html
   archivo="ejemplo_variables.java"
   codigo=codigo
%}


## Tipos de datos

La información de un programa es procesada por el mismo dependiendo de su tipo. Cada tipo de dato necesita un espacio en memoria y debe comportarse de cierta forma. Podremos multiplicar dos número `3 * 5 = 15` ✅ pero no podremos multiplicar dos textos `casa * juan` ❌. Para indicar al ordenador qué tipo de dato es almacenado en una variable

| Tipo de dato | Tamaño      | Descripción                           | Ejemplo                      |
| ------------ | ----------- | ------------------------------------- | ---------------------------- |
| `byte`       | 8 bits      | Enteros pequeños (-128 a 127).        | `byte edad = 25;`            |
| `short`      | 16 bits     | Números enteros cortos.               | `short num = 1000;`          |
| `int`        | 32 bits     | Números enteros.                      | `int edad = 30;`             |
| `long`       | 64 bits     | Números enteros grandes.              | `long poblacion = 8000000L;` |
| `float`      | 32 bits     | Números decimales (precisión simple). | `float precio = 9.5f;`       |
| `double`     | 64 bits     | Números decimales (doble precisión).  | `double altura = 1.75;`      |
| `char`       | 16 bits     | Un único carácter Unicode.            | `char letra = 'A';`          |
| `boolean`    | 1 bit       | Valor lógico: verdadero o falso.      | `boolean activo = true;`     |


## Operaciones básicas

| Tipo de operación | Símbolo      | Descripción                                               | Ejemplo |
| ----------------- | ------------ | --------------------------------------------------------- | ------- |
| Asignación        | `=`          | Asigna el valor a la derecha del símbolo a la variable    | ``x = 10``  |
| Suma              | `+`          | Suma dos valores numéricos o de texto                     | `10 + 10` 20 `'Hola' + 'mundo!'` Holamundo! |
| Resta             | `-`          | Resta dos valores numéricos                               | `10 - 5` 5|
| Multiplicación    | `*`          | Multiplica dos valores numéricos                          | `10 * 5` 50 |
| División          | `/`          | Divide dos valores numéricos                              | `10 / 5` 2 |
| Módulo            | `%`          | Obtiene el resto de la división de dos valores numéricos  | `11 % 5` 1 |
| Y (and)           | `&&`         | Operación lógica *and* entre dos valores booleanos        | `true && false` false |
| O (or)            | `||`         | Operación lógica *or* entre dos valores booleanos         | `true || false` true |
| Negación (not)    | `!`          | Operación lógica *not* entre dos valores booleanos        | `!true` false |
| Igual             | `==`         | Comprueba si dos valores son iguales entre si             | `10 == 10` true |
| Diferente         | `!=`         | Comprueba si dos valores son diferentes entre si          | `10 != 8` true |
| Mayor que         | `>`          | Comprueba si el valor izquierdo es mayor que el derecho   | `5 > 3` true |
| Mayor o igual que | `>=`         | Comprueba si el valor izquierdo es mayor o igual que el derecho        | `5 >= 3` true `5 >= 5` true|
| Menor que         | `<`          | Comprueba si el valor izquierdo es menor que el derecho        | `5 < 3` false |
| Menor o igual que | `<=`         | Comprueba si el valor izquierdo es menor o igual que el derecho        | `5 <= 3` false `5 <= 5` true|

## Comentarios

Los comentarios son líneas de texto en el código que muestran información. Nunca se ejecutarán.

{% capture codigo %}

// Esto es un comentario de una línea

/* 
Esto es un comentario de bloque
Puede abarcar varias líneas
*/{% endcapture %}

{% include editor-fijo.html
   archivo="ejemplo_comentarios.java"
   codigo=codigo
%}

# Estructuras de control

Las estructuras de control nos permiten manejar y alterar el flujo de ejecución del programa. Podremos ejecutar líneas de código de forma condicional o incluso repetir dichas ejecuciones.

## If Else

La estructura de control más común es `if else`, en caso de darse como cierta una condición, todo el código que se englobe en el contexto del `if` será ejecutado. Podemos añadir un contexto `else` para que se ejecute únicamente si la condición no se cumple.

{% capture codigo %}if (condicion) {
   // Código a ejecutar si condicion == true
} else { // El bloque else es opcional
   // Código a ejecutar si condicion == false
}{% endcapture %}
{% include editor-fijo.html
   archivo="snippet_ifelse.java"
   codigo=codigo
%}

{% capture codigo %}if (x > 10) {
   System.out.println("El valor X es mayor que 10");
} else {
   System.out.println("El valor X NO es mayor que 10");
}{% endcapture %}
{% include editor-fijo.html
   archivo="ejemplo_ifelse.java"
   codigo=codigo
%}

## Switch

La estructura `switch` cumple el trabajo de seleccionar un bloque de código en función de un valor.

{% capture codigo %}switch (valor) {
   case "A":
      // Código a ejecutar si valor == "A"
      break; // Finalizamos el contexto y salimos de la estructura de control
   case "B":
   case "C":
      // Código a ejecutar si valor == "B" o valor == "C"
      // Como no existe un `break` entre ambos `case` la estructura de control continúa su ejecución
      break;
   default:
      // Código a ejecutar si valor no cumple ninguno de los `case`
}{% endcapture %}
{% include editor-fijo.html
   archivo="snippet_switch.java"
   codigo=codigo
%}

 Por ejemplo podríamos querer añadir un suplemento de precio de un restaurante en función del día de la semana.

 {% capture codigo %}float precio = 10.5f;
 String dia = "viernes";
 
 switch (dia) {
   case "viernes":
      precio = precio * 1.1f;
      break;
   case "sabado":
      precio = precio * 1.2f;
      break;
   case "domingo":
      precio = precio * 0.9f;
      break;
}{% endcapture %}
{% include editor-fijo.html
   archivo="ejemplo_switch.java"
   codigo=codigo
%}

## While

La estructura `while` nos permite repetir la ejecución de un bloque de código siempre y cuando la condición de repetición se cumpla.
Debido a la posibilidad de que se generen bucles infinitos, debemos definir una condición de escape.

{% capture codigo %}while(condicion) {
   // Código que se ejecutara mientras la condicion sea `true`
}{% endcapture %}
{% include editor-fijo.html
   archivo="snippet_while.java"
   codigo=codigo
%}

En el siguiente ejemplo vamos a mostrar el valor de `contador` por consola siempre que su valor sea inferior a 10.

{% capture codigo %}int contador = 0;
while(contador < 10) {
   System.out.println(contador);

   // Incrementamos el valor de contador
   contador = contador + 1;
}{% endcapture %}
{% include editor-fijo.html
   archivo="ejemplo_while.java"
   codigo=codigo
%}


### Do while

La estructura `do while` es similar a `while` con la única diferencia de que al menos nos aseguramos que el bloque de código se ejecuta, por lo menos, una vez.
{% capture codigo %}do {
   // Código que se ejecutara mientras la condicion sea `true`
} while(condicion);{% endcapture %}
{% include editor-fijo.html
   archivo="snippet_dowhile.java"
   codigo=codigo
%}

## For

La estructura de control `for` nos permite crear bucles en el programa de forma similar a `while`. Sin embargo su construcción es más compacta.
El bucle `for` cuenta con tres partes en su definicion:
- **Sentencia inicial:** Código que se ejecutará antes de la primera iteración del bucle.
- **Condición:** Condición que ha de cumplirse para que se ejecute el bloque de código definido.
- **Sentencia final:** Código que se ejecutará al final de cada iteración del bucle, justo antes de evaluar la `condicion`.

{% capture codigo %}for(/* sentencia inicial */; /* condicion */; /* sentencia final */) {
   // Código que se ejecutara mientras la condicion sea `true`
}{% endcapture %}
{% include editor-fijo.html
   archivo="snippet_for.java"
   codigo=codigo
%}

Podemos crear el mismo código contador que hemos creado con la estructura `while` pero con la estructura `for`:
{% capture codigo %}for(int contador = 0; contador < 10; contador++) {
   System.out.println(contador);
}{% endcapture %}
{% include editor-fijo.html
   archivo="ejemplo_for.java"
   codigo=codigo
%}


### Comparación de While y For
<div style="display: flex; flex-wrap: wrap; align-items: stretch; gap: 1em;">
   <div style="flex: 1 1 300px;">
      <h2>Ejemplo con While</h2>
{% capture codigo %}int contador = 0;
while(contador < 10) {
   System.out.println(contador);

   // Incrementamos el valor de contador
   contador = contador + 1;
}{% endcapture %}
{% include editor-fijo.html
   archivo="ejemplo_while.java"
   codigo=codigo
%}
   </div>

   <div style="flex: 1 1 300px;">
      <h2>Ejemplo con For</h2>
{% capture codigo %}for(int contador = 0; contador < 10; contador++) {
   System.out.println(contador);
}{% endcapture %}
{% include editor-fijo.html
   archivo="ejemplo_for.java"
   codigo=codigo
%}
   </div>

</div>



# Tipos de datos Array

- Array[], Matrix[][]