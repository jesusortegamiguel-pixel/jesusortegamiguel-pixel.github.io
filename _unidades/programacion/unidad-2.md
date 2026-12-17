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
   archivo="ejemplo_variables.java"
   codigo=codigo
%}

# Estructuras de control

- If, For, Switch, While

# Tipos de datos Array

- Array[], Matrix[][]