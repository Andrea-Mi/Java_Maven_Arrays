4.1 ¿Cómo se declara un arreglo en Java?
Un arreglo es una estructura de datos que permite almacenar múltiples valores del mismo tipo en una sola variable.
Forma 1: Declaración y creación con tamaño definido
// Se declara un arreglo de enteros con tamaño 5
int[] numeros = new int[5];
Explicacion:
int[] → Tipo del arreglo
new int[5] → Se reservan 5 espacios en memoria
Los valores se inicializan automáticamente en 0
Forma 2: Declaración e inicialización directa
// Se declara e inicializa con valores definidos
int[] valores = {1, 2, 3, 4, 5};
Explicacion:
Aquí Java asigna automáticamente el tamaño según la cantidad de elementos.

4.2 Métodos y utilidades principales de java.util.Arrays
La clase Arrays pertenece al paquete: import java.util.Arrays; Permite manipular arreglos fácilmente.

1 Arrays.sort()

Ordena los elementos del arreglo.
int[] valores = {5, 2, 8, 1};
Arrays.sort(valores);
System.out.println(Arrays.toString(valores));
Salida:
[1, 2, 5, 8]

2 Arrays.binarySearch()

Busca un elemento (el arreglo debe estar ordenado).
int posicion = Arrays.binarySearch(valores, 5);
System.out.println("Posición: " + posicion);

3️ Arrays.copyOf()

Copia un arreglo a uno nuevo.
int[] copia = Arrays.copyOf(valores, valores.length);
System.out.println(Arrays.toString(copia));

4️ Arrays.fill()

Llena todo el arreglo con un valor específico.
int[] datos = new int[4];
Arrays.fill(datos, 10);
System.out.println(Arrays.toString(datos));
Salida:
[10, 10, 10, 10]

5️ Arrays.equals()

Compara si dos arreglos son iguales.
int[] a = {1, 2, 3};
int[] b = {1, 2, 3};
System.out.println(Arrays.equals(a, b));
Salida:
true

6️ Arrays.toString()

Convierte el arreglo en texto legible.
System.out.println(Arrays.toString(a));

7️ Arrays.stream()

Permite usar programación funcional.
Arrays.stream(a).forEach(System.out::println);

4.3 ¿Cómo se recorren los arreglos en Java?

1️ For tradicional: Permite usar índices.
int[] valores = {1, 2, 3, 4};
for (int i = 0; i < valores.length; i++) {
    System.out.println(valores[i]);
}

2️ For-each: Más simple cuando no necesitas el índice.

for (int numero : valores) {
    System.out.println(numero);
}

3️ Streams: Forma moderna (Java 8+).

Arrays.stream(valores).forEach(System.out::println);

4.4 Diferencias entre Arreglos y ArrayList
1️ Tamaño
Arreglos: Tamaño fijo y no se puede cambiar después de creado

ArrayList: Tamaño dinámico y se puede agregar o eliminar elementos

-Ejemplo arreglo:

int[] numeros = new int[3];

-Ejemplo ArrayList:

import java.util.ArrayList;
ArrayList<Integer> lista = new ArrayList<>();
lista.add(10);
lista.add(20);

 2️ Tipos primitivos

Arreglos pueden usar primitivos:
int[] numeros = {1, 2, 3};


ArrayList usa clases envolventes:
ArrayList<Integer> lista = new ArrayList<>();

No se puede usar int, debe ser Integer.

3️ Métodos disponibles

-ArrayList tiene métodos como:

lista.add(30);
lista.remove(0);
lista.size();
lista.get(1);

-Los arreglos no tienen esos métodos, solo usan .length.

4️ Rendimiento

Arreglos son más rápidos.
ArrayList usa más memoria.

Para estructuras simples y tamaño fijo → usar arreglos.
Para listas dinámicas → usar ArrayList.

5️ ¿Cuándo usar cada uno?

✔ Usar arreglo cuando:

El tamaño es fijo
Se requiere mayor rendimiento
Se trabaja con datos simples

✔ Usar ArrayList cuando:

El tamaño cambia
Se agregan y eliminan elementos
Se necesita mayor flexibilidad
