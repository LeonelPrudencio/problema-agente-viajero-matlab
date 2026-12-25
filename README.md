# Problema del Agente Viajero: Fuerza Bruta y Held-Karp

## Descripción

Este proyecto desarrolla y compara dos algoritmos exactos para resolver el **Problema del Agente Viajero (PAV)**, también conocido como *Traveling Salesperson Problem (TSP)*, mediante MATLAB.

El estudio considera un grafo ponderado de ocho nodos que representa un escenario de distribución logística. El objetivo consiste en encontrar un recorrido de distancia mínima que permita partir del nodo 1, visitar exactamente una vez los siete nodos restantes y regresar al punto de origen.

Se implementa el método de Fuerza Bruta y se utiliza el algoritmo de Held-Karp, basado en programación dinámica, para comparar sus resultados y características computacionales.

## Algoritmos implementados

### 1. Método de Fuerza Bruta

Se implementa una solución basada en la generación y evaluación de todas las permutaciones posibles de los nodos que deben visitarse.

El algoritmo:

- Genera los posibles órdenes de visita.
- Construye los recorridos completos desde el nodo inicial.
- Verifica la existencia de conexiones entre nodos.
- Calcula la distancia total de cada recorrido válido.
- Identifica el recorrido de distancia mínima.

Su complejidad temporal es factorial, expresada asintóticamente como \(O(n!)\).

### 2. Algoritmo de Held-Karp

Se utiliza el algoritmo de Held-Karp, basado en programación dinámica, para resolver el Problema del Agente Viajero.

Esta estrategia permite reducir el número de cálculos mediante el almacenamiento y reutilización de soluciones de subproblemas.

Su complejidad temporal es \(O(n^2 2^n)\), lo que representa una mejora asintótica respecto al método de Fuerza Bruta.

## Visualización del grafo y recorridos

Se implementan herramientas de visualización en MATLAB para representar:

- El grafo ponderado y sus conexiones.
- Los pesos asociados a las aristas.
- El recorrido óptimo encontrado por cada algoritmo.
- El nodo de inicio y la distancia total del recorrido.

## Comparación computacional

Se analizan los resultados de ambos métodos considerando:

- Distancia mínima obtenida.
- Tiempo de ejecución.
- Número de iteraciones.
- Complejidad computacional.

Para el caso estudiado, ambos algoritmos encuentran una distancia óptima de 22.

Los resultados muestran que Fuerza Bruta presenta un menor tiempo de ejecución para el grafo pequeño considerado, mientras que Held-Karp requiere menos iteraciones y posee una mejor complejidad asintótica.

Esto permite observar la diferencia entre el rendimiento práctico en instancias pequeñas y la eficiencia algorítmica para problemas de mayor tamaño.

## Tecnologías utilizadas

- MATLAB.
- MATLAB Live Editor.
- Teoría de grafos.
- Permutaciones y programación dinámica.
- Análisis de complejidad algorítmica.

## Estructura del proyecto

```text
problema-agente-viajero-matlab/
├── README.md
├── LICENSE
├── src/
│   ├── problema_agente_viajero.mlx
│   └── HeldKarp_gen.m
└── docs/
    └── informe_problema_agente_viajero.pdf
```

## Ejecución

1. Descargar o clonar el repositorio.
2. Abrir MATLAB.
3. Ubicar los archivos de la carpeta `src` en el directorio de trabajo o agregarlos al MATLAB Path.
4. Abrir y ejecutar `problema_agente_viajero.mlx`.
5. Verificar que `HeldKarp_gen.m` esté disponible para su ejecución desde el Live Script.

El informe PDF incluido en `docs` presenta el desarrollo metodológico, los resultados experimentales y el análisis comparativo.

## Autor

Leonel Antonio Prudencio Castro

## Licencia

Este proyecto se distribuye bajo la licencia MIT, siempre que todos los componentes incluidos sean compatibles con dicha licencia.

