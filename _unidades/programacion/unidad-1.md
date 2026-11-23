---
layout: unidad
slug: unidad-1
title: Introducción a la programación
description: Introducción a programas informáticos
asignatura: programacion
orden: 1
ras: []
---

# Unidad {{page.order}}. {{page.title}}

## 1. Introducción

Un programa de computadora (o programa informático) es un conjunto de instrucciones ordenadas y escritas en un lenguaje de programación que le indica a la máquina qué tareas debe realizar y cómo resolver un problema específico.

La programación busca la solución automatizada a los diversos problemas subyacentes en el mundo real. Para lograr tal fin se siguien los siguientes pasos:

- **Análisis:** Estudio y compresión del problema que queremos solucionar.
- **Diseño:** Esquematización y creación de los pasos necesarios para solucionar el problema.
- **Implementación:** Desarrollo de la solución en un sistema informático.
- **Pruebas:** Reafirmación de que el resultado cumple los requisitos esperados.


### 1.1. Ejemplo práctico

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