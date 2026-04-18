# Temario de Combinatoria — Olimpiadas de Matemáticas

> **Correspondencia con el sistema de entrenamiento:**
> - **Iniciación** → Período 1, primer año (Dificultad 1)
> - **Desarrollo** → Período 1 Desarrollo / Período 2 Iniciación (Dificultad 2–4)
> - **Competencia** → Período 1 Competencia / Período 2 Desarrollo–Competencia (Dificultad 3–6)
> - **Internacional** → Preselección IMO / IMO (Dificultad 7) — *Referencia selectiva*

---

## Nivel Iniciación
*Primer año. Principios básicos de conteo, combinatoria elemental y primeras técnicas de razonamiento olímpico.*

### 1. Principios fundamentales de conteo
- Principio de adición: si $A$ y $B$ son disjuntos, $|A \cup B| = |A| + |B|$
- Principio de multiplicación: $|A \times B| = |A| \cdot |B|$
- Principio del complemento: $|A^c| = |U| - |A|$
- Principio de la biyección: $|A| = |B|$ si existe una biyección $f: A \to B$

### 2. Permutaciones y combinaciones
- Permutaciones de $n$ elementos: $n! = n(n-1)\cdots 1$
- Permutaciones de $k$ elementos de $n$: $P(n,k) = \dfrac{n!}{(n-k)!}$
- Combinaciones: $\dbinom{n}{k} = \dfrac{n!}{k!(n-k)!}$
- Identidades básicas: $\dbinom{n}{k} = \dbinom{n}{n-k}$, $\dbinom{n}{0}=\dbinom{n}{n}=1$
- Triángulo de Pascal: $\dbinom{n}{k} = \dbinom{n-1}{k-1}+\dbinom{n-1}{k}$

### 3. Principio del palomar (Pigeonhole)
- Versión básica: si $n+1$ objetos se distribuyen en $n$ cajas, alguna tiene $\geq 2$ objetos
- Versión generalizada: con $kn+1$ objetos en $n$ cajas, alguna tiene $\geq k+1$
- Problemas de existencia con palomar

### 4. Binomio de Newton
- $(a+b)^n = \displaystyle\sum_{k=0}^{n}\dbinom{n}{k}a^k b^{n-k}$
- Casos especiales: $(1+1)^n = 2^n$, $(1-1)^n = 0$
- Coeficiente central: $\dbinom{2n}{n}$

### 5. Combinatoria en problemas de lógica
- Principio de inclusión-exclusión para $2$ y $3$ conjuntos:
  $$|A \cup B| = |A|+|B|-|A\cap B|$$
  $$|A\cup B\cup C| = |A|+|B|+|C|-|A\cap B|-|A\cap C|-|B\cap C|+|A\cap B\cap C|$$
- Diagramas de Venn

### 6. Invariantes, monovariantes y principio extremal
- **Invariante**: cantidad que no cambia bajo las operaciones del problema; útil para demostrar imposibilidad
- **Monovariante**: cantidad que cambia monótonamente (solo sube o solo baja); útil para demostrar terminación
- **Principio extremal**: considerar el elemento máximo o mínimo; lleva a contradicciones estructurales
- Paridad como invariante implícita
- Tableros de ajedrez y coloraciones como invariantes

### 7. Estrategias de juego y construcción
- Juegos de dos jugadores: estrategia de "espejo" o "robarse la estrategia"
- Construcción de ejemplos que satisfacen condiciones
- Construcción de contraejemplos para refutar conjeturas
- Prueba por casos exhaustivos cuando el espacio es finito

---

## Nivel Desarrollo
*Segundo y tercer año. Técnicas de conteo más sofisticadas y primeras estructuras discretas.*

### 6. Inclusión-exclusión general
- $\left|\bigcup_{i=1}^{n}A_i\right| = \sum|A_i| - \sum|A_i\cap A_j| + \cdots + (-1)^{n+1}|A_1\cap\cdots\cap A_n|$
- Fórmula de Euler para número de enteros en $[1,n]$ coprimos con $n$:
  $$\phi(n) = n\prod_{p\mid n}\left(1-\frac{1}{p}\right)$$
- Problemas de derangements: $D_n = n!\displaystyle\sum_{k=0}^{n}\frac{(-1)^k}{k!}$

### 7. Combinatoria con repetición
- Combinaciones con repetición: $\dbinom{n+k-1}{k}$ formas de elegir $k$ de $n$ tipos
- Distribuciones de bolas en cajas distinguibles/indistinguibles
- Estrellas y barras (stars and bars)
- Particiones de un entero: introducción

### 8. Inducción y recurrencias en combinatoria
- Principio de inducción matemática (fuerte y débil)
- Recurrencias simples: $a_n = a_{n-1} + f(n)$, $a_n = c \cdot a_{n-1}$
- Recurrencia de Fibonacci: $F_n = F_{n-1}+F_{n-2}$; identidades $F_m F_{n+1} - F_{m+1}F_n = (-1)^n F_{m-n}$
- Números de Catalan: $C_n = \dfrac{1}{n+1}\dbinom{2n}{n}$; aplicaciones a caminos y paréntesis

### 9. Grafos — introducción
- Definición: grafo $G = (V,E)$, vértices, aristas
- Grado de un vértice, lema del apretón de manos: $\sum \deg(v) = 2|E|$
- Caminos, ciclos, conexidad
- Árboles: $|E| = |V|-1$, existencia de hoja
- Bipartición y grafos bipartitos

### 10. Coloraciones y doble conteo
- Principio de coloración: uso de $2$ colores para encontrar estructura
- Paridad como coloración implícita
- Tableros de ajedrez y dominós: argumentos de coloración
- **Doble conteo**: contar el mismo conjunto de dos maneras distintas para obtener identidades

### 11. Doble conteo — técnicas
- Contar parejas $(x, S)$ donde $x \in S$: suma de tamaños $= \sum |\{S: x \in S\}|$
- Lema del apretón de manos revisitado con doble conteo
- Identidades de coeficientes binomiales por doble conteo: $\sum_k \dbinom{n}{k}^2 = \dbinom{2n}{n}$
- Conteo de caminos y estructuras en grafos

---

## Nivel Competencia
*Técnicas de profundidad olímpica nacional (OMM, ONMAPS).*

### 11. Principio del palomar — nivel avanzado
- Palomar con argumentos de área, distancia, módulo
- Lema de Erdős-Szekeres: toda sucesión de $mn+1$ términos distintos tiene una subsucesión monótona de longitud $\max(m,n)+1$
- Aplicaciones a problemas de geometría combinatoria

### 12. Funciones generatrices
- Función generatriz ordinaria (OGF): $F(x) = \sum_{n\geq 0}a_n x^n$
- Operaciones: suma, producto, derivada
- Solución de recurrencias con OGFs
- Función generatriz exponencial (EGF): $G(x) = \sum_{n\geq 0}\dfrac{a_n}{n!}x^n$
- Aplicaciones: conteo de permutaciones con restricciones

### 13. Combinatoria en grafos
- Coloraciones de grafos: número cromático $\chi(G)$
- Teorema de los cuatro colores (enunciado); teorema de los dos y tres colores
- Grafos de Turán: $ex(n, K_{r+1})$; Teorema de Turán
- Caminos hamiltonianos y eulerianos: criterios de Euler ($\deg$ par) y Dirac ($\delta \geq n/2$)
- Emparejamientos: Teorema de Hall (casamiento bipartito)

### 14. Combinatoria de conjuntos
- Familias de conjuntos de Sperner: $|F| \leq \dbinom{n}{\lfloor n/2\rfloor}$ (Teorema de Sperner)
- Sistemas de representantes distintos
- Familias intersectantes y Teorema de Erdős-Ko-Rado

### 15. Probabilidad elemental en olimpiadas
- Espacio muestral, eventos, probabilidad clásica
- Probabilidad condicional: $P(A\mid B) = \dfrac{P(A\cap B)}{P(B)}$
- Independencia de eventos
- Valor esperado y linealidad: $E[X+Y] = E[X]+E[Y]$
- Probabilidad como herramienta de existencia (método probabilístico)

### 16. Combinatoria geométrica
- Número de regiones en que $n$ rectas dividen el plano: $1 + n + \dbinom{n}{2}$
- Número de intersecciones de $n$ círculos
- Fórmula de Euler para grafos planos: $V - E + F = 2$
- Convex hulls y puntos en posición general

---

## Nivel Internacional
*Preselección IMO / IMO — Referencia selectiva para estudiantes avanzados.*

### 17. Método probabilístico
- Esperanza para mostrar existencia: si $E[X] > 0$, existe configuración con la propiedad deseada
- Segundo momento: $P(X \neq 0) \geq \dfrac{(E[X])^2}{E[X^2]}$
- Construcción aleatoria seguida de condicionamiento o derandomización
- Primeras aplicaciones en grafos y coloraciones

### 18. Combinatoria extremal
- Número de Ramsey $R(m,n)$: en $K_N$ hay $K_m$ rojo o $K_n$ azul
- Cotas: $R(m,n) \leq \dbinom{m+n-2}{m-1}$; casos pequeños $R(3,3)=6$
- Densidad y regularidad: uso del lema de regularidad (motivación)
- Teorema de Van der Waerden (enunciado): coloraciones y progresiones aritméticas

### 19. Teoría de grafos — nivel olímpico internacional
- Emparejamientos en grafos generales: Teorema de Tutte (condición necesaria y suficiente)
- Conectividad: vértice-conexidad y arista-conexidad
- Grafos bipartitos y el Teorema de König
- Coloraciones avanzadas en problemas de olimpiada

### 20. Técnicas algebraicas en combinatoria
- Matrices de adyacencia: conteo de caminos por traza y potencias
- Polinomio cromático: evaluación en puntos especiales
- Principio de inclusión-exclusión avanzado con función de Möbius combinatoria

---

## Mapa de Técnicas por Nivel

| Técnica | Iniciación | Desarrollo | Competencia | Internacional |
|---|:---:|:---:|:---:|:---:|
| Principio de multiplicación/adición | ✓ | ✓ | ✓ | ✓ |
| Binomio de Newton | ✓ | ✓ | ✓ | ✓ |
| Palomar básico | ✓ | ✓ | ✓ | ✓ |
| Invariantes y monovariantes | ✓ | ✓ | ✓ | ✓ |
| Principio extremal | ✓ | ✓ | ✓ | ✓ |
| Doble conteo | ✓ | ✓ | ✓ | ✓ |
| Inclusión-exclusión | | ✓ | ✓ | ✓ |
| Recurrencias / Catalan | | ✓ | ✓ | ✓ |
| Grafos elementales | | ✓ | ✓ | ✓ |
| Funciones generatrices | | | ✓ | ✓ |
| Teorema de Hall | | | ✓ | ✓ |
| Método probabilístico | | | ✓ | ✓ |
| Ramsey | | | | ✓ |
| Combinatoria algebraica | | | | ✓ |
