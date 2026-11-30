# Métodos de Búsqueda en Java: Búsqueda Secuencial y Búsqueda Binaria

Implementación en Java de dos algoritmos clásicos de búsqueda sobre arreglos de enteros. `PracticaBusquedaSecuencial.busquedaSecuencial` recorre el arreglo de izquierda a derecha, compara cada elemento con la clave y regresa el índice donde la encuentra o `-1` si no existe. `PracticaBusquedaBinaria.busquedaBinaria` trabaja sobre un arreglo **previamente ordenado** y, en cada iteración, descarta la mitad del espacio de búsqueda comparando la clave con el elemento central.

**Autor:** Marco Antonio Pavia Flores
**Materia:** AED-1026 Estructura de Datos — Unidad 6: Métodos de Búsqueda 
**Docente:** Víctor Hugo Vásquez Herrera
**Institución:** Instituto Tecnológico Superior de Xalapa

## Lenguaje de programación

**Java** (JDK 8 o superior; se recomienda JDK 17 o superior). No requiere librerías externas: solo clases nativas del lenguaje.

## Estructura del proyecto

```text
BusquedaSecuencial-Binaria/
├── src/
│   ├── PracticaBusquedaSecuencial.java
│   └── PracticaBusquedaBinaria.java
└── README.md
```

| Archivo | Descripción |
|---|---|
| `PracticaBusquedaSecuencial.java` | Método `busquedaSecuencial(int[] arr, int clave)` y un `main` que lo prueba con el arreglo de calificaciones `{78, 92, 65, 88, 95, 70}`. |
| `PracticaBusquedaBinaria.java` | Método `busquedaBinaria(int[] arr, int clave)` y un `main` que lo prueba con el arreglo ordenado de folios `{102, 115, 128, 140, 156, 173, 190, 205}`. |

Ambas clases están en el paquete por defecto (sin `package`), por lo que se compilan y ejecutan directamente desde la carpeta `src/`. La carpeta `out/` y las carpetas del IDE (`.idea/`) son locales y no es necesario subirlas al repositorio.

## Fundamento teórico

### Búsqueda secuencial

Recorre el arreglo posición por posición hasta encontrar la clave o agotar los elementos. No necesita que los datos estén ordenados.

```text
para i = 0 hasta arr.length - 1:
    si arr[i] == clave → regresar i
regresar -1
```

### Búsqueda binaria

Requiere un arreglo **ordenado**. Mantiene dos límites (`izq`, `der`), calcula el punto medio y compara:

| Caso | Acción |
|---|---|
| `arr[mid] == clave` | Se regresa `mid` (encontrado). |
| `arr[mid] < clave` | La clave está a la derecha: `izq = mid + 1`. |
| `arr[mid] > clave` | La clave está a la izquierda: `der = mid - 1`. |

El ciclo continúa mientras `izq <= der`; si los límites se cruzan, la clave no existe y se regresa `-1`.

### Complejidad temporal

| Caso | Búsqueda Secuencial | Búsqueda Binaria |
|---|---|---|
| Mejor | O(1) (clave en la primera posición) | O(1) (clave en el punto medio inicial) |
| Promedio | O(n) | O(log n) |
| Peor | O(n) (clave al final o inexistente) | O(log n) |
| Memoria adicional | O(1) | O(1) (versión iterativa) |

### Comparativa

| Criterio | Búsqueda Secuencial | Búsqueda Binaria |
|---|---|---|
| ¿Requiere datos ordenados? | No | Sí |
| Si la clave no existe | Revisa los n elementos y regresa `-1` | Reduce el rango hasta que `izq > der` y regresa `-1` |
| Comparaciones con 8 datos (peor caso) | 8 | 4 |
| Comparaciones con 1,000,000 de datos (peor caso) | 1,000,000 | ≈ 20 |
| Ventaja principal | Simple; funciona con cualquier arreglo | Muy rápida en arreglos grandes |
| Desventaja principal | Lenta con muchos datos | Exige mantener el arreglo ordenado |

### Código completado

**Práctica 1: búsqueda secuencial**

| TODO | Código |
|---|---|
| 1 | `i < arr.length` |
| 2 | `arr[i] == clave` |
| 3 | `i` |
| 4 | `-1` |

**Práctica 2: búsqueda binaria**

| TODO | Código |
|---|---|
| 1 | `arr.length - 1` |
| 2 | `izq <= der` |
| 3 | `izq + (der - izq) / 2` |
| 4 | `mid + 1` |
| 5 | `mid - 1` |
| 6 | `-1` |

### Detalles importantes de la lógica

1. **Límite del ciclo secuencial:** se usa `i < arr.length` y no `<=`; con `<=` se leería `arr[arr.length]` y se lanzaría `ArrayIndexOutOfBoundsException`.
2. **Valor de retorno `-1`:** nunca es un índice válido, por lo que distingue sin ambigüedad el caso «no encontrado» (el índice `0` sí es una posición válida).
3. **Condición `izq <= der`:** con `<` se omitiría el caso en que ambos límites apuntan al mismo elemento y se podría declarar «no encontrado» una clave que sí existe.
4. **Punto medio:** `izq + (der - izq) / 2` equivale a `(izq + der) / 2`, pero evita el desbordamiento de `int` cuando `izq + der` supera `Integer.MAX_VALUE`.
5. **Descartar el punto medio:** se usa `mid + 1` y `mid - 1` (no `mid`); de lo contrario, el ciclo podría no avanzar nunca y quedar infinito.
6. **Precondición de la binaria:** si el arreglo no está ordenado, el resultado es incorrecto aunque el programa compile y termine sin errores.

## Consideraciones sobre los datos de entrada

- Los arreglos son de tipo `int[]`; los métodos no modifican el arreglo recibido.
- Si el arreglo contiene valores repetidos, ambos métodos regresan el índice de **una** coincidencia (la secuencial siempre la primera; la binaria, la que caiga en el punto medio).
- Los resultados son deterministas: los datos de prueba están fijos en `main`, por lo que la salida es siempre la misma.
- Para cambiar los datos de prueba, edita los arreglos y las claves en el `main` de cada clase y vuelve a compilar.

## Datos de prueba

| Práctica | Arreglo | Clave | Resultado esperado |
|---|---|---|---|
| 1 (secuencial) | `{78, 92, 65, 88, 95, 70}` | 88 | 3 |
| 1 (secuencial) | `{78, 92, 65, 88, 95, 70}` | 100 | -1 |
| 2 (binaria) | `{102, 115, 128, 140, 156, 173, 190, 205}` | 173 | 5 |
| 2 (binaria) | `{102, 115, 128, 140, 156, 173, 190, 205}` | 130 | -1 |

## Cómo clonar, compilar y ejecutar

### Desde la terminal

1. Clona el repositorio y entra a la carpeta (o descomprime el `.zip` y entra a `BusquedaSecuencial-Binaria/`):
   ```bash
   git clone https://github.com/Marco-Pavia/BusquedaSecuencial-Binaria
   cd BusquedaSecuencial-Binaria
   ```
2. Compila desde la carpeta raíz del proyecto (la que contiene `src/`):
   ```bash
   javac -d out src/*.java
   ```
3. Ejecuta cada práctica:
   ```bash
   java -cp out PracticaBusquedaSecuencial
   java -cp out PracticaBusquedaBinaria
   ```

En Windows (CMD o PowerShell) los mismos comandos funcionan sin cambios.

### Desde IntelliJ IDEA

1. Abre la carpeta del proyecto con *File → Open*.
2. Marca la carpeta `src` como *Sources Root* (clic derecho → *Mark Directory as → Sources Root*) y verifica el SDK en *File → Project Structure → Project SDK*.
3. Abre `PracticaBusquedaSecuencial.java` (o `PracticaBusquedaBinaria.java`) y presiona el botón verde ▶ junto al método `main`.
4. La salida aparece en la ventana *Run* de la parte inferior.

## Ejemplo de ejecución

**Salida de `java -cp out PracticaBusquedaSecuencial`:**

```text
Posicion de 88: 3
Posicion de 100: -1
```

**Salida de `java -cp out PracticaBusquedaBinaria`:**

```text
Indice de 173: 5
Indice de 130: -1
```

### Traza de la búsqueda secuencial

| Clave | Recorrido | Comparaciones | Resultado |
|---|---|---|---|
| 88 | `78 → 92 → 65 → 88` (encontrado en i = 3) | 4 | 3 |
| 100 | `78 → 92 → 65 → 88 → 95 → 70` (fin del arreglo) | 6 | -1 |

### Traza de la búsqueda binaria

Arreglo: `[102, 115, 128, 140, 156, 173, 190, 205]` (índices 0 a 7)

| Clave | Iteración | izq | der | mid | arr[mid] | Decisión |
|---|---|---|---|---|---|---|
| 173 | 1 | 0 | 7 | 3 | 140 | 140 < 173 → `izq = 4` |
| 173 | 2 | 4 | 7 | 5 | 173 | Encontrado → regresa 5 |
| 130 | 1 | 0 | 7 | 3 | 140 | 140 > 130 → `der = 2` |
| 130 | 2 | 0 | 2 | 1 | 115 | 115 < 130 → `izq = 2` |
| 130 | 3 | 2 | 2 | 2 | 128 | 128 < 130 → `izq = 3` |
| 130 | — | 3 | 2 | — | — | `izq > der` → regresa -1 |

**Si se ejecuta fuera de la carpeta raíz** (sin la carpeta `out` en el classpath):

```text
Error: Could not find or load main class PracticaBusquedaSecuencial
```

El texto exacto de este mensaje depende de la versión de Java.

## Resultados esperados

| Prueba | Resultado esperado | Comparaciones / iteraciones |
|---|---|---|
| Secuencial, clave 88 | Posición 3 | 4 comparaciones |
| Secuencial, clave 100 | -1 | 6 comparaciones |
| Binaria, clave 173 | Índice 5 | 2 iteraciones |
| Binaria, clave 130 | -1 | 3 iteraciones |
