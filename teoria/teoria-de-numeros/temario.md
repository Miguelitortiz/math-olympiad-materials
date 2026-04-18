# Temario de Teoría de Números — Olimpiadas de Matemáticas

> **Correspondencia con el sistema de entrenamiento:**
> - **Iniciación** → Período 1, primer año (Dificultad 1)
> - **Desarrollo** → Período 1 Desarrollo / Período 2 Iniciación (Dificultad 2–4)
> - **Competencia** → Período 1 Competencia / Período 2 Desarrollo–Competencia (Dificultad 3–6)
> - **Internacional** → Preselección IMO / IMO (Dificultad 7) — *Referencia selectiva*

---

## Nivel Iniciación
*Primer año. Divisibilidad elemental, primos y aritmética modular básica.*

### 1. Paridad
- Números pares e impares: $n$ par $\Leftrightarrow$ $2 \mid n$
- Suma, diferencia y producto de pares e impares
- Paridad en problemas de coloración e invariantes
- Argumentos de paridad para demostrar imposibilidad

### 2. Divisibilidad
- Definición: $a \mid b \Leftrightarrow \exists k \in \mathbb{Z}: b = ka$
- Propiedades: $a\mid b$ y $a\mid c \Rightarrow a\mid (bx+cy)$ para todo $x,y \in \mathbb{Z}$
- Criterios de divisibilidad por $2, 3, 4, 5, 6, 7, 8, 9, 10, 11$
- División euclidiana: $a = bq + r$, $0 \leq r < b$

### 3. Máximo común divisor y mínimo común múltiplo
- $\gcd(a,b)$: definición y propiedades
- Algoritmo de Euclides: $\gcd(a,b) = \gcd(b, a \bmod b)$
- Identidad de Bézout: $\exists x,y \in \mathbb{Z}: ax+by = \gcd(a,b)$
- $\text{lcm}(a,b) = \dfrac{ab}{\gcd(a,b)}$
- $\gcd(a,b)=1$ (coprimos): $a\mid bc \Rightarrow a\mid c$

### 3. Números primos
- Definición y ejemplos: $2, 3, 5, 7, 11, 13, \ldots$
- Criba de Eratóstenes
- Teorema fundamental de la aritmética: factorización única
- Infinitud de los primos (demostración de Euclides)
- Primos gemelos, de Mersenne: motivación

### 4. Aritmética modular básica
- Congruencias: $a \equiv b \pmod{n} \Leftrightarrow n \mid (a-b)$
- Suma, resta y multiplicación de congruencias
- Residuos: $\{0, 1, \ldots, n-1\}$
- Sistemas de residuos completos
- Divisibilidad por congruencias: dígitos y sus residuos

---

## Nivel Desarrollo
*Segundo y tercer año. Teoremas clásicos y ecuaciones diofánticas lineales.*

### 5. Teoremas fundamentales de la aritmética modular
- Pequeño Teorema de Fermat: $a^{p-1} \equiv 1 \pmod{p}$ si $\gcd(a,p)=1$
- Teorema de Euler: $a^{\phi(n)} \equiv 1 \pmod{n}$ si $\gcd(a,n)=1$
- Función de Euler $\phi(n)$: $\phi(p^k) = p^{k-1}(p-1)$, $\phi$ multiplicativa
- Teorema de Wilson: $(p-1)! \equiv -1 \pmod{p}$

### 6. Ecuaciones diofánticas lineales
- $ax + by = c$ tiene solución entera $\Leftrightarrow \gcd(a,b) \mid c$
- Solución general a partir de una solución particular
- Sistemas de ecuaciones lineales módulo $n$
- Teorema Chino del Resto (TCR):
  Si $\gcd(m_i, m_j)=1$, el sistema $x \equiv a_i \pmod{m_i}$ tiene solución única mód $\prod m_i$

### 7. Representación de enteros
- Base $b$: todo $n = \sum_{k} d_k b^k$, $0 \leq d_k < b$
- Operaciones en otras bases
- Suma de dígitos y sus propiedades mod $9$ y mod $3$

### 8. Funciones multiplicativas
- Definición: $f(mn) = f(m)f(n)$ cuando $\gcd(m,n)=1$
- $\phi(n)$, $d(n)$ (número de divisores), $\sigma(n)$ (suma de divisores)
- Fórmulas: $d(p_1^{a_1}\cdots p_k^{a_k}) = (a_1+1)\cdots(a_k+1)$
- Fórmula de inversión de Möbius: $g(n) = \sum_{d\mid n}f(d) \Leftrightarrow f(n) = \sum_{d\mid n}\mu(d)g(n/d)$
- Función de Möbius $\mu$

### 9. Residuos cuadráticos básicos
- Cuadrados perfectos y sus residuos mod $n$
- Símbolo de Legendre $\left(\dfrac{a}{p}\right)$: $+1$ si $a$ es residuo cuadrático mod $p$, $-1$ si no
- Criterio de Euler: $\left(\dfrac{a}{p}\right) \equiv a^{(p-1)/2} \pmod{p}$

---

## Nivel Competencia
*Técnicas olímpicas de profundidad ONMAPS, OMM nacional.*

### 10. Ecuaciones diofánticas no lineales
- Ecuación de Pell: $x^2 - Dy^2 = 1$; solución mediante fracciones continuas
- Descenso infinito de Fermat (ejemplos: $x^4 + y^4 = z^2$ no tiene solución)
- Ternas pitagóricas: $a = m^2-n^2$, $b = 2mn$, $c = m^2+n^2$
- Ecuaciones $x^2 \equiv a \pmod{p^k}$ y levantamiento de Hensel

### 11. Lema de levantamiento del exponente (LTE)
- Para $p$ impar, $p \mid a-b$, $p \nmid a$, $p \nmid b$:
  $$v_p(a^n - b^n) = v_p(a-b) + v_p(n)$$
- Caso $p = 2$: condiciones y fórmula ajustada
- Aplicaciones en divisibilidad con potencias

### 12. Orden multiplicativo y raíces primitivas
- Orden de $a$ módulo $n$: $\text{ord}_n(a)$ = mínimo $k$ con $a^k \equiv 1$
- El orden divide a $\phi(n)$
- Raíz primitiva módulo $p$: existe para todo primo $p$
- Existencia de raíces primitivas módulo $p^k$ y $2p^k$
- Logaritmos discretos: $g^x \equiv a \pmod{p}$

### 13. Residuos cuadráticos avanzados
- Reciprocidad cuadrática de Gauss:
  $$\left(\frac{p}{q}\right)\left(\frac{q}{p}\right) = (-1)^{\frac{p-1}{2}\cdot\frac{q-1}{2}}$$
- Símbolo de Jacobi
- Sumas de dos cuadrados: $p = a^2+b^2 \Leftrightarrow p = 2$ ó $p \equiv 1 \pmod{4}$
- Representación por cuatro cuadrados (Teorema de Lagrange)

### 14. p-valuación y exponente de primo en factorial
- $v_p(n!)$ = fórmula de Legendre: $\displaystyle v_p(n!) = \sum_{k=1}^{\infty}\left\lfloor\frac{n}{p^k}\right\rfloor$
- Aplicaciones a coeficientes binomiales: $v_p\!\binom{m+n}{n}$

---

## Nivel Internacional
*Preselección IMO / IMO — Referencia selectiva para estudiantes avanzados.*

### 15. Polinomios sobre enteros
- $P \in \mathbb{Z}[x]$: si $a \equiv b \pmod{n}$, entonces $P(a) \equiv P(b) \pmod{n}$
- Número de raíces de $P \pmod{p}$: a lo más $\deg P$ (Teorema de Lagrange modular)
- Polinomios de valor entero: $\dbinom{x}{k}$ como base de $\mathbb{Z}$-módulo
- Irreducibilidad sobre $\mathbb{Z}$: criterios de Eisenstein y reducción modular

### 16. Congruencias avanzadas
- Levantamiento de soluciones con el Lema de Hensel: de $p$ a $p^k$
- Ecuaciones de congruencia de grado alto: conteo de soluciones mod $p^k$
- Congruencias combinadas con CRT y valuaciones

### 17. Teoremas de primos en olimpiadas
- Teorema de Bertrand-Chebyshev: entre $n$ y $2n$ siempre hay un primo
- Consecuencias: acotación de factoriales, estimaciones de $\dbinom{2n}{n}$
- Uso en problemas de divisibilidad y construcción de sucesiones
- Teorema de Dirichlet (enunciado): infinitos primos en $an+b$ con $\gcd(a,b)=1$

### 18. Aritmética de los enteros de Gauss $\mathbb{Z}[i]$
- Definición: $a+bi$ con $a,b \in \mathbb{Z}$; norma $N(a+bi) = a^2+b^2$
- Primos en $\mathbb{Z}[i]$ y su relación con primos ordinarios
- Factorización: $p = a^2+b^2$ $\Leftrightarrow$ $p = 2$ ó $p \equiv 1 \pmod{4}$
- Aplicaciones a representación de enteros como sumas de cuadrados

### 19. Problemas de profundidad con valuaciones y congruencias
- Combinación de $v_p$, LTE y congruencias en un mismo problema
- Inducción y descenso en contextos de divisibilidad fina
- Problemas con $\gcd$ y $\text{lcm}$ en sucesiones recursivas
- Estimaciones con la fórmula de Legendre: $v_p(n!) = \sum_{k\geq 1}\lfloor n/p^k\rfloor$

---

## Mapa de Técnicas por Nivel

| Técnica | Iniciación | Desarrollo | Competencia | Internacional |
|---|:---:|:---:|:---:|:---:|
| Divisibilidad y criba | ✓ | ✓ | ✓ | ✓ |
| Algoritmo de Euclides y Bézout | ✓ | ✓ | ✓ | ✓ |
| Aritmética modular | ✓ | ✓ | ✓ | ✓ |
| Fermat / Euler / Wilson | | ✓ | ✓ | ✓ |
| TCR | | ✓ | ✓ | ✓ |
| Funciones multiplicativas | | ✓ | ✓ | ✓ |
| LTE | | | ✓ | ✓ |
| Orden y raíces primitivas | | | ✓ | ✓ |
| Reciprocidad cuadrática | | | ✓ | ✓ |
| Levantamiento de Hensel | | | ✓ | ✓ |
| Enteros de Gauss | | | | ✓ |
| Sumas de Gauss | | | | ✓ |
