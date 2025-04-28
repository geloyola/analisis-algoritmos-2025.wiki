
## Capítulo 2: Algoritmia Elemental

### 1. Introducción
El capítulo establece los fundamentos para analizar algoritmos, centrándose en su eficiencia y correctitud.  
Introduce la idea de que no basta con que un algoritmo sea correcto; también debe ser eficiente en tiempo y espacio.

### 2. Problemas y Ejemplares
- **Problema computacional**: Descripción general de una tarea a resolver (ejemplo: ordenar una lista de números).
- **Ejemplar (instancia)**: Caso concreto de un problema (ejemplo: la lista [5, 2, 9] es un ejemplar del problema de ordenación).  
Se enfatiza que un algoritmo debe funcionar correctamente para todos los ejemplares válidos del problema.

### 3. Eficiencia de los Algoritmos
La eficiencia se mide en términos de:
- **Tiempo de ejecución** (número de operaciones básicas).
- **Espacio en memoria** (cantidad de almacenamiento requerido).

Se introduce la idea de que la eficiencia depende del tamaño del ejemplar (ejemplo: ordenar 10 números vs. 10,000 números).

### 4. Análisis de "Caso Medio" y "Caso Peor"
- **Caso peor**: El peor escenario posible para un algoritmo (ejemplo: en una búsqueda lineal, cuando el elemento no está en la lista).
- **Caso medio**: Rendimiento promedio en condiciones normales (requiere suposiciones sobre la distribución de las entradas).  
Se menciona que el caso peor es más común en el análisis teórico porque garantiza un límite superior seguro.

### 5. ¿Qué es una Operación Elemental?
Operaciones básicas que se consideran constantes en tiempo (ejemplos: asignaciones, comparaciones, sumas).  
Ejemplo: En un algoritmo de búsqueda, cada comparación cuenta como una operación elemental.  
El análisis se enfoca en contar estas operaciones para estimar la eficiencia.

### 6. ¿Por qué Buscar la Eficiencia?
Argumentos clave:
- Problemas grandes requieren algoritmos eficientes para ser resolubles en tiempo práctico.
- Aplicaciones críticas (como sistemas de control aéreo o medicina) no toleran algoritmos lentos.
- Los recursos computacionales (CPU, memoria) son limitados.

### 7. Ejemplos de Algoritmos Clásicos
El capítulo analiza varios algoritmos para ilustrar los conceptos:

a) **Cálculo de Determinantes**  
Método recursivo basado en la expansión por cofactores.  
Se discute su complejidad (factorial en el peor caso, ineficiente para matrices grandes).

b) **Algoritmos de Ordenación**  
- Ordenación por selección: Compara todos los elementos en cada paso (complejidad \( O(n^2) \)).
- Ordenación por inserción: Inserta cada elemento en su posición correcta (eficiente para listas casi ordenadas).

c) **Multiplicación de Enteros Grandes**  
Compara el método clásico (\( O(n^2) \)) con técnicas más eficientes como el algoritmo de Karatsuba (\( O(n^{1.585}) \)).

d) **Algoritmo de Euclides (MCD)**  
Método eficiente para calcular el máximo común divisor usando divisiones sucesivas.  
Su complejidad es \( O(\log n) \), mucho mejor que una implementación ingenua.

e) **Sucesión de Fibonacci**  
Compara un enfoque recursivo (ineficiente, \( O(2^n) \)) con uno iterativo (\( O(n) \)).  
Introduce la idea de memoización para optimizar.

f) **Transformada de Fourier**  
Breve mención a su importancia en procesamiento de señales y su versión rápida (FFT).

### 8. ¿Cuándo está Especificado un Algoritmo?
Un algoritmo está bien definido si:
- Sus entradas y salidas están claramente especificadas.
- Cada paso es no ambiguo y ejecutable.
- Termina en un número finito de pasos.  
**Ejemplo**: El pseudocódigo de Euclides cumple estos requisitos.

### 9. Problemas y Referencias
El capítulo termina con ejercicios prácticos para reforzar los conceptos, como:
- Implementar y comparar algoritmos de ordenación.
- Analizar la complejidad de variantes de Fibonacci.

Incluye referencias a libros avanzados para profundizar en temas como la teoría de la complejidad.

---

### Conclusión del Capítulo
El Capítulo 2 es fundamental porque:
- Introduce el análisis riguroso de algoritmos (tiempo, espacio, casos peor/medio).
- Presenta ejemplos clásicos que serán la base para técnicas más avanzadas (divide y vencerás, programación dinámica).
- Enfatiza que la elección del algoritmo depende del problema y los recursos disponibles.
