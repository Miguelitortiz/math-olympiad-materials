# Temario de Álgebra — Olimpiadas de Matemáticas

> **Correspondencia con el sistema de entrenamiento:**
> - **Iniciación** → Período 1, primer año (Dificultad 1)
> - **Desarrollo** → Período 1 Desarrollo / Período 2 Iniciación (Dificultad 2–4)
> - **Competencia** → Período 1 Competencia / Período 2 Desarrollo–Competencia (Dificultad 3–6)
> - **Internacional** → Preselección IMO / IMO (Dificultad 7) — *Referencia selectiva*

---

## Nivel Iniciación
*Primer año. Formalización del lenguaje algebraico, manipulación elemental y primeros problemas olímpicos.*

### 1. Aritmética algebraica
- Operaciones con enteros y racionales
- Valor absoluto: $|a|$ y desigualdad triangular $|a+b| \leq |a|+|b|$
- Potencias y raíces: propiedades de $a^m \cdot a^n = a^{m+n}$, $(ab)^n = a^n b^n$
- Notación de sumatorias: $\displaystyle\sum_{i=1}^{n} a_i$

### 2. Expresiones algebraicas y factorización
- Productos notables: $(a+b)^2$, $(a-b)^2$, $(a+b)(a-b)$
- Factorización básica: factor común, diferencia de cuadrados, trinomio cuadrado perfecto
- Identidad de Sophie Germain: $a^4 + 4b^4 = (a^2+2b^2+2ab)(a^2+2b^2-2ab)$
- División de polinomios y algoritmo de Euclides para polinomios

### 3. Ecuaciones e inecuaciones lineales
- Ecuaciones lineales en una y dos variables
- Sistemas de ecuaciones $2\times 2$ y $3\times 3$: método de sustitución y eliminación
- Inecuaciones lineales y representación en la recta numérica
- Valor absoluto en ecuaciones: $|ax+b| = c$

### 4. Ecuaciones cuadráticas
- Fórmula general: $x = \dfrac{-b \pm \sqrt{b^2-4ac}}{2a}$
- Relaciones de Vieta: $x_1 + x_2 = -\dfrac{b}{a}$, $x_1 x_2 = \dfrac{c}{a}$
- Discriminante $\Delta = b^2 - 4ac$ y naturaleza de las raíces
- Completar el cuadrado

### 5. Razones, proporciones y variación
- Razón directa e inversa
- Regla de tres
- Porcentajes y mezclas

---

## Nivel Desarrollo
*Segundo y tercer año. Herramientas de manipulación algebraica y primeras desigualdades.*

### 6. Polinomios
- Teorema del factor y del residuo
- Raíces racionales y enteras de polinomios con coeficientes enteros
- Polinomios simétricos elementales: $e_1, e_2, \ldots, e_n$
- Identidades de Newton: relación entre sumas de potencias $p_k = \sum x_i^k$ y los $e_i$
- Interpolación de Lagrange

### 7. Funciones elementales
- Definición formal de función, dominio, codominio, imagen
- Inyectividad, sobreyectividad, biyectividad
- Función compuesta $f \circ g$ e inversa $f^{-1}$
- Funciones afines, cuadráticas, raíz cuadrada, valor absoluto, parte entera $\lfloor x \rfloor$
- Paridad e imparidad: $f(-x) = f(x)$ vs $f(-x) = -f(x)$
- Periodicidad: $f(x+T) = f(x)$

### 8. Inecuaciones
- Inecuaciones cuadráticas: análisis de signo
- Inecuaciones con valor absoluto: $|f(x)| < g(x)$
- Inecuaciones con fracciones: cuidado con el signo del denominador
- Método de intervalos (tabla de signos)

### 9. Desigualdades clásicas — Nivel I
- Desigualdad AM-GM para $2$ y $3$ variables:
  $$\frac{a+b}{2} \geq \sqrt{ab}, \quad \frac{a+b+c}{3} \geq \sqrt[3]{abc}$$
- Desigualdad de Cauchy-Schwarz (forma suma):
  $$(a_1^2+\cdots+a_n^2)(b_1^2+\cdots+b_n^2) \geq (a_1b_1+\cdots+a_nb_n)^2$$
- Cauchy-Schwarz en forma de Engel (Titu): $\displaystyle\sum_{i=1}^n \frac{a_i^2}{b_i} \geq \frac{\left(\sum a_i\right)^2}{\sum b_i}$
- Desigualdad triangular generalizada
- Desigualdad de Bernoulli: $(1+x)^n \geq 1+nx$ para $x \geq -1$, $n \in \mathbb{N}$

### 10. Sucesiones y series
- Progresiones aritméticas: $a_n = a_1 + (n-1)d$, $S_n = \dfrac{n(a_1+a_n)}{2}$
- Progresiones geométricas: $a_n = a_1 r^{n-1}$, $S_n = \dfrac{a_1(r^n-1)}{r-1}$
- Series telescópicas: $\displaystyle\sum_{k=1}^{n}(f(k+1)-f(k)) = f(n+1)-f(1)$
- Sumas de potencias: $\sum k$, $\sum k^2$, $\sum k^3$

### 11. Sistemas no lineales y sustitución
- Sustitución simétrica: $s = x+y$, $p = xy$
- Sistemas homogéneos
- Sustitución trigonométrica en expresiones del tipo $\sqrt{a^2-x^2}$

---

## Nivel Competencia
*Tercer año en adelante. Técnicas de profundidad olímpica para ONMAPS, OMM y similares.*

### 12. Desigualdades clásicas — Nivel II
- AM-GM generalizado para $n$ variables con pesos:
  $$w_1 a_1 + \cdots + w_n a_n \geq a_1^{w_1}\cdots a_n^{w_n}, \quad \sum w_i = 1$$
- Desigualdad de la potencia media (QM-AM-GM-HM):
  $$\sqrt{\frac{\sum a_i^2}{n}} \geq \frac{\sum a_i}{n} \geq \sqrt[n]{\prod a_i} \geq \frac{n}{\sum \frac{1}{a_i}}$$
- Desigualdad de Chebyshev
- Desigualdad de Jensen para funciones convexas: $f\!\left(\frac{\sum a_i}{n}\right) \leq \frac{\sum f(a_i)}{n}$
- Desigualdad de Schur: $a^t(a-b)(a-c)+b^t(b-a)(b-c)+c^t(c-a)(c-b) \geq 0$
- Desigualdad de Muirhead y majorización

### 13. Ecuaciones funcionales
- Estrategias: sustituciones $x=0$, $y=0$, $x=y$, $y=-x$, $y=1/x$
- Funciones aditivas: $f(x+y) = f(x)+f(y)$ → $f(x) = cx$ (con regularidad)
- Funciones multiplicativas: $f(xy) = f(x)f(y)$
- Ecuación de Cauchy y sus variantes
- Funciones involutivas: $f(f(x)) = x$

### 14. Polinomios — Nivel avanzado
- Polinomios cíclicos y simétricos
- Teorema fundamental de las funciones simétricas
- Resultante y discriminante de polinomios
- Polinomios de Chebyshev $T_n(\cos\theta) = \cos(n\theta)$

### 15. Optimización algebraica
- Máximos y mínimos sin cálculo: completar cuadrados, AM-GM
- Técnica de homogenización: convertir desigualdades con restricción $a+b+c=1$ ó $abc=1$ a forma homogénea
- Lagrange elemental: optimización restringida con desigualdades
- Problemas de extremos en variables discretas

### 16. Inducción y recursiones
- Principio de inducción fuerte
- Relaciones de recurrencia lineales con coeficientes constantes
- Método de la función generatriz elemental
- Recursiones no lineales: sustitución para linealizar

---

## Nivel Internacional
*Preselección IMO / IMO — Referencia selectiva para estudiantes avanzados.*

### 17. Desigualdades — Nivel olímpico internacional
- Técnica SOS (Sum of Squares): escribir $f(a,b,c) = \sum \lambda_{ij}(a_i-a_j)^2$
- Método de tangent line trick (tangentes a convexas)
- Desigualdades con restricciones adicionales ($abc=1$, $a+b+c=1$, etc.)
- Substitución de Ravi para triángulos: $a = y+z$, $b = x+z$, $c = x+y$

### 18. Ecuaciones funcionales — Nivel IMO
- Ecuaciones funcionales en dominios especiales ($\mathbb{Q}$, $\mathbb{Z}$, $\mathbb{R}^+$)
- Determinación de todas las soluciones vs. verificación de existencia
- Funciones con condiciones de monotonía o acotación
- Reducción a la ecuación de Cauchy con hipótesis adicionales

### 19. Polinomios — Nivel IMO
- Polinomios con raíces de unidad: $\omega^n = 1$
- Filtros de paridad con raíces de unidad: $\sum_{k \text{ par}} a_k = \frac{P(1)+P(-1)}{2}$
- Polinomios enteros: $P(n) \in \mathbb{Z}$ para todo $n \in \mathbb{Z}$
- Polinomios irreducibles sobre $\mathbb{Z}$: criterios de Eisenstein y reducción modular

### 20. Inducción y recursiones — Nivel IMO
- Relaciones de recurrencia lineales con coeficientes constantes: solución general
- Método de la función generatriz para recursiones
- Inducción fuerte en problemas de construcción y existencia
- Invariantes algebraicos en sucesiones definidas recursivamente

---

## Mapa de Técnicas por Nivel

| Técnica | Iniciación | Desarrollo | Competencia | Internacional |
|---|:---:|:---:|:---:|:---:|
| Factorización y productos notables | ✓ | ✓ | ✓ | ✓ |
| Vieta y polinomios | | ✓ | ✓ | ✓ |
| AM-GM | | ✓ | ✓ | ✓ |
| Cauchy-Schwarz | | ✓ | ✓ | ✓ |
| Jensen / convexidad | | | ✓ | ✓ |
| Schur / Muirhead | | | ✓ | ✓ |
| SOS | | | | ✓ |
| Ecuaciones funcionales | | | ✓ | ✓ |
| Funciones generatrices | | | ✓ | ✓ |
| Raíces de unidad | | | | ✓ |
