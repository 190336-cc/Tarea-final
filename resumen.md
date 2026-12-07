# Algoritmos Genéticos
## Resumen teórico

## 1. Introducción

Los algoritmos genéticos (AG) son una técnica de optimización y búsqueda inspirada en los principios de la evolución biológica y la selección natural. Forman parte de los algoritmos evolutivos y se utilizan para encontrar soluciones aproximadas a problemas complejos en los que existen múltiples posibilidades.

Su funcionamiento se basa en una población de soluciones candidatas que evolucionan a través de distintas generaciones. Durante este proceso, las soluciones se evalúan mediante una función de aptitud o fitness, se seleccionan aquellas con mejores características y se generan nuevos individuos mediante operaciones de cruzamiento y mutación.

El objetivo de un algoritmo genético es mejorar progresivamente la calidad de las soluciones, buscando una solución óptima o suficientemente buena para el problema planteado.

A diferencia de los métodos tradicionales que pueden explorar soluciones de manera determinista, los algoritmos genéticos utilizan mecanismos probabilísticos que les permiten explorar diferentes regiones del espacio de búsqueda.

### 1.1. Inspiración biológica

Los algoritmos genéticos toman como referencia los siguientes procesos de la naturaleza:

- **Selección natural:** los individuos mejor adaptados tienen mayores posibilidades de sobrevivir y reproducirse.
- **Herencia genética:** los descendientes reciben características de sus progenitores.
- **Variación genética:** las mutaciones y recombinaciones generan diversidad entre los individuos.
- **Evolución:** las características de una población cambian a través de las generaciones.

Estos principios se trasladan al ámbito computacional para generar y mejorar soluciones a un problema.

## 2. Conceptos teóricos fundamentales

### 2.1. Población

La población es el conjunto de individuos o soluciones candidatas que existen en una generación del algoritmo genético.

Cada individuo representa una posible solución al problema. Una población está formada por varios individuos que pueden tener características diferentes.

La diversidad de la población es importante porque permite explorar distintas alternativas y evita que el algoritmo se limite demasiado pronto a una sola solución.

**Ejemplo:**

Una población de cuatro individuos, donde cada individuo representa un vector de seis pesos:

- Individuo 1: [1.2, 2.3, 0.5, 1.8, 3.0, 0.7]
- Individuo 2: [0.9, 1.5, 2.1, 0.4, 2.6, 1.3]
- Individuo 3: [2.0, 0.8, 1.4, 2.5, 0.6, 1.1]
- Individuo 4: [1.7, 2.2, 0.9, 1.0, 1.8, 0.3]

Cada vector representa una solución candidata diferente.

### 2.2. Individuo o cromosoma

Un individuo, también llamado cromosoma, es una solución completa al problema que se intenta resolver.

En un algoritmo genético, el cromosoma se representa mediante una estructura de datos que contiene los valores de las variables de la solución.

La representación puede ser:

- Binaria: cadenas de ceros y unos.
- Numérica: vectores de números enteros o reales.
- Simbólica: secuencias de símbolos.
- Permutacional: ordenamientos de elementos.

**Ejemplo:**

Si un problema utiliza seis variables de peso, un cromosoma puede representarse como:

`[1.2, 2.3, 0.5, 1.8, 3.0, 0.7]`

Este vector constituye un individuo completo.

### 2.3. Gen

Un gen es cada una de las variables o posiciones que componen un cromosoma.

Cada gen representa una característica específica de la solución.

**Ejemplo:**

En el cromosoma:

`[1.2, 2.3, 0.5, 1.8, 3.0, 0.7]`

Existen seis genes:

- Gen 1: w1
- Gen 2: w2
- Gen 3: w3
- Gen 4: w4
- Gen 5: w5
- Gen 6: w6

Cada gen corresponde a un peso diferente.

### 2.4. Alelo

El alelo es el valor concreto que toma un gen dentro de un individuo.

En los algoritmos genéticos que utilizan variables numéricas, los alelos pueden ser números enteros o reales.

**Ejemplo:**

Si el gen corresponde a w1, y su valor es 2.3, entonces:

- Gen: w1
- Alelo: 2.3

El alelo indica el valor específico de una característica dentro de una solución.

### 2.5. Generación

Una generación es una iteración completa del proceso evolutivo del algoritmo genético.

En cada generación se realiza, generalmente, la evaluación de los individuos, selección de padres, cruzamiento, mutación y creación de una nueva población.

A medida que transcurren las generaciones, el algoritmo busca producir individuos con mejores valores de aptitud.

**Ejemplo:**

- Generación 0: población inicial aleatoria.
- Generación 1: población formada por descendientes de la población inicial.
- Generación 2: nuevas soluciones generadas a partir de la generación anterior.
- Generación 3: soluciones que continúan evolucionando.

La primera generación suele ser la población inicial y no necesariamente ha pasado por operaciones evolutivas.

### 2.6. Fitness o función de aptitud

El fitness, también conocido como aptitud, es una medida numérica que indica qué tan buena es una solución respecto al problema que se desea resolver.

Se calcula mediante una función de evaluación que asigna un valor a cada individuo.

El fitness permite comparar las soluciones y determinar cuáles tienen mayores posibilidades de ser seleccionadas para reproducirse.

La función de fitness depende del objetivo del problema:

- En problemas de maximización, se busca aumentar el valor del fitness.
- En problemas de minimización, se busca disminuir el valor de la función objetivo, o transformar el resultado para que un fitness mayor represente una solución mejor.

**Ejemplo ilustrativo:**

| Individuo | Fitness |
|---|---:|
| Individuo 1 | 25 |
| Individuo 2 | 40 |
| Individuo 3 | 15 |
| Individuo 4 | 35 |

Si el problema es de maximización, el individuo 2 sería el más apto, porque tiene el mayor fitness.

La función de aptitud es uno de los componentes más importantes del algoritmo genético, ya que determina qué significa una buena solución.

### 2.7. Selección natural

La selección natural es el proceso mediante el cual se eligen los individuos que participarán en la reproducción.

Los individuos con mayor aptitud suelen tener una mayor probabilidad de ser seleccionados, aunque esto depende del método de selección utilizado.

Su objetivo es favorecer las características que contribuyen a mejorar las soluciones.

Algunos métodos de selección son:

**Selección por ruleta:** cada individuo tiene una probabilidad de selección proporcional a su aptitud. Los individuos con mayor fitness tienen más posibilidades de ser elegidos.

**Selección por torneo:** se eligen aleatoriamente varios individuos y se selecciona al que presenta mejor aptitud dentro del grupo.

**Selección por ranking:** los individuos se ordenan según su aptitud y se asignan probabilidades de selección de acuerdo con su posición.

La selección natural favorece la evolución de la población, pero no garantiza que siempre se elija al mejor individuo.

### 2.8. Herencia

La herencia es el principio por el cual los descendientes reciben características de sus padres.

En los algoritmos genéticos, esto ocurre principalmente mediante el cruzamiento o crossover.

Los nuevos individuos combinan información genética de dos o más soluciones seleccionadas, lo que permite conservar características útiles y generar nuevas combinaciones.

**Ejemplo:**

Padre 1:

`[1.0, 2.0, 3.0, 4.0, 5.0, 6.0]`

Padre 2:

`[6.0, 5.0, 4.0, 3.0, 2.0, 1.0]`

Un hijo podría recibir los primeros tres genes del padre 1 y los últimos tres del padre 2:

`[1.0, 2.0, 3.0, 3.0, 2.0, 1.0]`

El hijo hereda características de ambos padres.

### 2.9. Variación genética

La variación genética es el proceso mediante el cual se generan diferencias entre los individuos de una población.

En los algoritmos genéticos se obtiene principalmente mediante dos mecanismos:

- Cruzamiento o crossover.
- Mutación.

La variación es necesaria para explorar nuevas soluciones y evitar que toda la población se vuelva demasiado similar.

Sin variación, el algoritmo podría quedarse estancado en una solución que no sea la óptima.

### 2.10. Cruzamiento o crossover

El cruzamiento es una operación genética que combina los cromosomas de dos padres para producir uno o varios hijos.

Su finalidad es generar nuevas soluciones a partir de características existentes.

Existen diferentes tipos de cruzamiento:

**Cruzamiento de un punto:** se selecciona una posición del cromosoma y se intercambian los segmentos posteriores entre los padres.

**Cruzamiento de dos puntos:** se seleccionan dos posiciones y se intercambia el segmento comprendido entre ellas.

**Cruzamiento uniforme:** cada gen del hijo se obtiene de uno de los padres, de acuerdo con una probabilidad.

En cromosomas de valores reales también existen técnicas como el cruzamiento aritmético.

### 2.11. Mutación

La mutación es una operación que modifica aleatoriamente uno o varios genes de un individuo.

Su objetivo es introducir nuevas características en la población y mantener la diversidad genética.

La mutación generalmente se aplica con una probabilidad baja para evitar modificar excesivamente las soluciones.

**Ejemplo:**

Cromosoma original:

`[1.2, 2.3, 0.5, 1.8, 3.0, 0.7]`

Después de una mutación en el tercer gen:

`[1.2, 2.3, 1.4, 1.8, 3.0, 0.7]`

El valor del tercer gen cambió de 0.5 a 1.4.

En problemas con variables reales, la mutación puede consistir en sumar una perturbación aleatoria a un gen.

### 2.12. Elitismo

El elitismo es una estrategia que consiste en conservar directamente uno o varios de los mejores individuos de una generación para la siguiente.

Su propósito es evitar que las mejores soluciones encontradas se pierdan durante el cruzamiento o la mutación.

El elitismo puede ayudar a mejorar la estabilidad del algoritmo, aunque un elitismo excesivo puede reducir la diversidad de la población.

### 2.13. Probabilidad de cruzamiento

La probabilidad de cruzamiento, representada comúnmente como Pc, indica la posibilidad de que dos padres seleccionados realicen la operación de crossover.

Una probabilidad elevada favorece la recombinación de características.

Una probabilidad baja hace que algunos individuos pasen a la siguiente generación sin cruzamiento.

Su valor depende del problema y de los parámetros establecidos en el algoritmo.

### 2.14. Probabilidad de mutación

La probabilidad de mutación, representada como Pm, indica la posibilidad de que un gen o individuo sea modificado mediante mutación.

Una probabilidad muy baja puede limitar la exploración de nuevas soluciones.

Una probabilidad demasiado elevada puede alterar excesivamente las soluciones y dificultar la conservación de características útiles.

Por ello, debe establecerse un equilibrio entre exploración y aprovechamiento de las soluciones existentes.

### 2.15. Convergencia

La convergencia ocurre cuando la población comienza a presentar soluciones muy similares o cuando el fitness deja de mejorar significativamente a través de las generaciones.

Puede indicar que el algoritmo encontró una solución adecuada.

Sin embargo, también puede representar una convergencia prematura hacia un óptimo local.

Un óptimo local es una solución que es mejor que las soluciones cercanas, pero que no necesariamente es la mejor de todo el espacio de búsqueda.

### 2.16. Criterio de terminación

El criterio de terminación determina cuándo debe detenerse el algoritmo genético.

Algunos criterios comunes son:

- Alcanzar un número máximo de generaciones.
- Encontrar una solución con un fitness objetivo.
- No presentar mejoras durante un número determinado de generaciones.
- Alcanzar un límite de tiempo o de recursos computacionales.

Cuando se cumple el criterio de terminación, el algoritmo devuelve la mejor solución encontrada.

## 3. Funcionamiento general de un algoritmo genético

El algoritmo genético sigue un ciclo evolutivo que se repite durante varias generaciones.

### Etapas principales

**1. Inicialización de la población**

Se generan individuos de manera aleatoria o mediante alguna estrategia inicial. Cada individuo representa una solución candidata.

**2. Evaluación de la aptitud**

Se calcula el fitness de cada individuo utilizando la función de evaluación del problema.

**3. Selección de padres**

Se eligen individuos que participarán en la reproducción, favoreciendo generalmente a los que tienen mejor aptitud.

**4. Cruzamiento**

Se combinan los genes de los padres para generar nuevos individuos.

**5. Mutación**

Se modifican aleatoriamente algunos genes para introducir diversidad.

**6. Formación de la nueva generación**

Los hijos forman la nueva población, posiblemente conservando algunos individuos mediante elitismo.

**7. Verificación del criterio de terminación**

Se determina si el algoritmo debe continuar o detenerse.

**8. Obtención de la mejor solución**

Al finalizar, se devuelve el individuo que presenta la mejor aptitud encontrada.

### Representación del ciclo evolutivo

```text
        INICIO
          |
          v
 Inicializar población
          |
          v
 Evaluar fitness
          |
          v
 Seleccionar padres
          |
          v
      Cruzamiento
          |
          v
       Mutación
          |
          v
 Crear nueva población
          |
          v
 ¿Se cumple el criterio
   de terminación?
      /       \
    NO         SÍ
    |           |
    v           v
 Evaluar     Obtener mejor
 nueva       solución
 población       |
    |            v
    └───>      FIN
```

## 4. Parámetros principales de un algoritmo genético

Los parámetros controlan la manera en que el algoritmo evoluciona.

| Parámetro | Descripción |
|---|---|
| Tamaño de población | Cantidad de individuos que conforman cada generación. |
| Número de generaciones | Cantidad máxima de iteraciones evolutivas. |
| Probabilidad de cruzamiento | Posibilidad de combinar los cromosomas de los padres. |
| Probabilidad de mutación | Posibilidad de modificar genes de manera aleatoria. |
| Función de fitness | Medida utilizada para evaluar la calidad de las soluciones. |
| Método de selección | Procedimiento para elegir los padres. |
| Estrategia de elitismo | Cantidad de mejores individuos que se conservan. |
| Representación cromosómica | Forma en que se codifican las soluciones. |

La elección de estos parámetros depende del problema. No existe una configuración única que funcione de manera óptima para todos los casos.

## 5. Ventajas de los algoritmos genéticos

- Permiten explorar espacios de búsqueda grandes y complejos.
- No requieren necesariamente una función diferenciable.
- Pueden trabajar con diferentes tipos de representación de soluciones.
- Exploran múltiples soluciones de forma simultánea.
- Tienen capacidad para encontrar soluciones aproximadas a problemas difíciles.
- Pueden adaptarse a diferentes problemas de optimización.
- Utilizan mecanismos de diversidad que permiten explorar nuevas alternativas.

## 6. Desventajas de los algoritmos genéticos

- No garantizan encontrar el óptimo global.
- Pueden requerir un alto costo computacional.
- Su rendimiento depende de la configuración de parámetros.
- Pueden converger prematuramente hacia soluciones subóptimas.
- La función de fitness debe diseñarse adecuadamente.
- La implementación puede ser compleja dependiendo del problema.

## 7. Aplicaciones de los algoritmos genéticos

Los algoritmos genéticos se utilizan en diferentes áreas para resolver problemas de búsqueda, optimización y toma de decisiones.

### Ingeniería

- Optimización de diseños.
- Ajuste de parámetros de sistemas.
- Diseño de estructuras.

### Inteligencia artificial

- Optimización de modelos.
- Selección de características.
- Ajuste de hiperparámetros.

### Logística

- Planeación de rutas.
- Distribución de recursos.
- Programación de horarios.

### Informática

- Optimización de redes.
- Generación de soluciones a problemas combinatorios.
- Optimización de pesos en modelos computacionales.

### Finanzas

- Optimización de portafolios.
- Análisis de estrategias de inversión.

## 8. Diferencia entre algoritmos genéticos y métodos tradicionales

Los algoritmos genéticos se diferencian de los métodos tradicionales de optimización en la manera en que buscan las soluciones.

| Característica | Algoritmos genéticos | Métodos tradicionales |
|---|---|---|
| Estrategia de búsqueda | Evolutiva y probabilística | Puede ser determinista o probabilística |
| Soluciones exploradas | Múltiples individuos | Puede trabajar con una o varias soluciones |
| Inspiración | Evolución biológica | Métodos matemáticos y numéricos |
| Uso de derivadas | No necesariamente | Algunos métodos las requieren |
| Diversidad | Se mantiene mediante variación | Depende del método |
| Resultado | Generalmente una solución aproximada | Puede ser exacto o aproximado |

## 9. Conclusión

Los algoritmos genéticos son herramientas de optimización inspiradas en la evolución biológica. Su funcionamiento se basa en la creación de una población de soluciones candidatas que evolucionan mediante selección, cruzamiento y mutación.

Los conceptos de población, individuo, gen, alelo, generación y fitness permiten comprender la estructura del algoritmo, mientras que los mecanismos de herencia y variación explican cómo se generan nuevas soluciones.

La efectividad de un algoritmo genético depende de una adecuada representación de los individuos, una función de aptitud bien definida y una configuración apropiada de sus parámetros.

Aunque no garantizan encontrar la solución óptima global, constituyen una alternativa útil para resolver problemas complejos en los que los métodos convencionales pueden resultar difíciles de aplicar.
