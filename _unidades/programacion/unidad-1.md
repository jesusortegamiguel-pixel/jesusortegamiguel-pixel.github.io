---
layout: unidad
slug: unidad-1
title: Introducción a la programación
description: Introducción a programas informáticos
asignatura: programacion
orden: 1
ras: [1,2,5]
---

# 1. Introducción

Un programa de computadora (o programa informático) es un conjunto de instrucciones ordenadas y escritas en un lenguaje de programación que le indica a la máquina qué tareas debe realizar y cómo resolver un problema específico.

La programación busca la solución automatizada a los diversos problemas subyacentes en el mundo real. Para lograr tal fin se siguien los siguientes pasos:

- **Análisis:** Estudio y compresión del problema que queremos solucionar.
- **Diseño:** Esquematización y creación de los pasos necesarios para solucionar el problema.
- **Implementación:** Desarrollo de la solución en un sistema informático.
- **Pruebas:** Reafirmación de que el resultado cumple los requisitos esperados.


## 1.1. Ejemplo práctico

Necesitamos un programa que calcule el consumo medio de un modelo de coche.

### Análisis

Estudiamos el problema para comprender qué necesitamos solucionar.

Queremos crear un programa que calcule el consumo medio de un modelo de coche a partir de los datos registrados de cientos de ellos. Para ello, necesitamos conocer los consumos y calcular el promedio en litros por 100 kilómetros l/100km.

### Diseño

Organizamos los pasos que debe seguir el programa para resolver el problema.

1. Registrar el consumo de un coche en l/100km.
2. Repetir el paso 1 hasta tener 3 registros.
3. Leer los registros almacenados.
4. Sumar el valor de los registros.
5. Dividir el resultado entre 3.
6. Mostrar el resultado.

### Implementación

Convertimos el procedimiento diseñado en código utilizando un lenguaje de programación

{% capture codigo %}
let muestra1 = 5;
let muestra2 = 6;
let muestra3 = 7;

let media = (muestra1 + muestra2 + muestra3) / 3;

console.log("El consumo medio es:", media, "l/100km");
{% endcapture %}

{% include consola-js.html
   titulo="Consumo promedio"
   codigo=codigo
%}

### Pruebas

Comprobamos que el programa funciona correctamente con los resultados esperados. Si introducimos los datos:

5, 6, 7 esperamos que el resultado sea 6. Ya que ``(5 + 6 + 7) / 3 = 6``.

# 2. La programación

Como hemos visto, gracias a los programas podemos solventar problemas del mundo real, sin embargo, comunicarse con un ordenador e indicarle que siga ciertas instrucciones no es tan imediato como parece.

Para poder dar instrucciones a un ordenador utilizamos diferentes lenguajes de programación que se compilan y traducen a un lenguaje más cercano al lenguaje que entiene del ordenador, 1s y 0s. Existen varios niveles de lenguajes en función de cuán cercanos están a este lenguaje máquina:

- **Lenguajes de Alto nivel:** Son los lenguajes de programación más comunes, utilizan un lenguaje y semántica similar a la del ser humano para ser comprendidos por nosotros.
- **Lenguajes de Bajo nivel:** Lenguajes más cercanos al lenguaje máquina, difíciles de comprender para el ser humano pero que permiten un manejo más preciso de las instrucciones enviadas al procesador.
- **Lenguaje máquina:** Código binario, secuencias de instrucciones incomprensibles para el ojo humano pero interpretables por los ordenadores.

<figure class="unidad-figure">
  <img
    src="{{ '/assets/images/programacion/unidad-1/lenguajes.svg' | relative_url }}"
    alt="Tipos de lenguajes"
  />
  <figcaption>
    Figura 1. Tipos de lenguajes.
  </figcaption>
</figure>

En este curso nos centraremos en los lenguajes de programación de alto nivel, usaremos Java y, en ocasiones, Javascript. Es importante conocer la diferencia entre ambos pues, Java es un lenguaje que debe ser compilado para su ejecución, Javascript por el contrario es un lenguaje interpretado que se ejecuta sin existir un proceso previo dedicado a la compilación. En kel navegador web haremos uso de éste último.

## 2.1 Sintaxis
### 2.1.1 Ejecución secuencial
### 2.1.2 Variables
### 2.1.3 Contexto de variables

## 2.2 
### 2.1.4 Input y output de datos
### 2.1.5 Ejecución