# Introducción a la Teoría de Números

<div style="text-align:center; font-size:0.95em; color:#666;">
  Miguel Ortiz · 27 de mayo de 2026
</div>
## Un poco de historia 

La teoría de números es una de las ramas más antiguas y hermosas de las matemáticas. A menudo es descrita de forma poética debido a la simplicidad de sus preguntas y la elegancia de sus respuestas.

> *"La matemática es la reina de las ciencias y la teoría de números es la reina de las matemáticas."*
> — Carl Friedrich Gauss

A lo largo de los siglos, el estudio de los números enteros ha cautivado a las mentes más brillantes de la historia. Su origen formal se remonta a los antiguos griegos, quienes no solo veían utilidad práctica en los números, sino también una fuente inmensa de patrones por descubrir.

> La palabra **aritmética** proviene del griego *arithmetikḗ (téchne)*, que significa *"el arte de los números"* (derivado de *arithmós*, "número"). Es la rama que se encarga del estudio de los números y las operaciones básicas que realizamos con ellos. En el camino de la olimpiada, la aritmética representa los cimientos sobre los cuales construimos todo nuestro razonamiento matemático.

<blockquote style="text-align: center; margin: 1.5em auto;">
  <strong>Dato Curioso:</strong><br>
  A Leonhard Euler, uno de los matemáticos más grandes de la historia, no le caía bien a Federico el Grande, rey de Prusia, quien lo apodó <em>“El cíclope matemático”</em> debido a que Euler perdió la vista de su ojo derecho a los 30 años. A pesar de esto, Euler continuó haciendo descubrimientos increíbles en la teoría de números.
</blockquote>

------

## El conjunto de los números naturales ($\mathbb{N}$)

Para iniciar nuestro viaje por la teoría de números, debemos conocer con quiénes vamos a jugar. La teoría de números se concentra principalmente en los números enteros, pero su base son los números que usamos en el día a día para contar cosas en la naturaleza.

El conjunto de los **números naturales** es:
$$
\mathbb{N} = \{1, 2, 3, 4, 5, 6, 7, \dots\}
$$

> **Nota sobre el Cero ($0$):** En el contexto de la Olimpiada Mexicana de Matemáticas (OMM), consideramos que los naturales comienzan en $1$. Si en algún problema necesitamos incluir al cero, nos referiremos a ellos como *enteros no negativos* o usaremos el conjunto $\{0, 1, 2, 3, \dots\}$.

------

## Números Primos y Compuestos

Para comprender cómo se construyen los números naturales, primero debemos definir de forma muy sencilla qué es un **divisor**.

> Decimos que un número natural $a$ **divide** a otro número natural $b$ (o que $a$ es **divisor** de $b$) si al hacer la división de $b$ entre $a$ no sobra nada, es decir, la división es exacta. 
> 
> En otras palabras, podemos escribir a $b$ como la multiplicación de $a$ por algún otro número entero:
> $$ b = a \cdot k $$
> *Por ejemplo, $3$ es divisor de $12$ porque $12 = 3 \cdot 4$.*

Utilizando esta idea de divisores, podemos clasificar a todos los números naturales mayores que 1 en dos grandes grupos:

### 1. Números Primos
Un número natural es **primo** si es mayor que $1$ y tiene **exactamente dos divisores**: el $1$ y él mismo.
- **Ejemplos:** $2, 3, 5, 7, 11, 13, 17, 19, 23, \dots$
- **El número 2** es muy especial porque es el **único** número primo que es par. Todos los demás números primos son impares.

### 2. Números Compuestos
Un número natural es **compuesto** si es mayor que $1$ y tiene **más de dos divisores**. Esto significa que podemos "descomponerlo" y escribirlo como la multiplicación de dos números más pequeños (ambos mayores que 1).
- **Ejemplos:** $4$ (sus divisores son $1, 2$ y $4$), $6$ (sus divisores son $1, 2, 3$ y $6$), $8, 9, 10, 12, \dots$

### ==El caso especial del 1==
El número $1$ es el "solitario" de la aritmética. Posee un solo divisor (él mismo). Por lo tanto:
- **No es primo** (no tiene dos divisores distintos).
- **No es compuesto** (no tiene más de dos divisores).
El $1$ es simplemente la unidad.

### ¿Cómo identificar números primos?

Cuando trabajamos con números más grandes, a veces es difícil saber a simple vista si un número es primo o compuesto. Afortunadamente, existen métodos sumamente eficientes y sencillos para averiguarlo.

#### 1. La prueba de la raíz cuadrada ($\sqrt{n}$)
Si queremos saber si un número natural $n$ es primo, no es necesario intentar dividirlo entre todos los números menores que él. Basta con probar la divisibilidad únicamente con los **números primos que sean menores o iguales a $\sqrt{n}$**.

**¿Por qué funciona esto?**
Si un número $n$ es compuesto, se puede escribir como el producto de dos factores: $n = a \cdot b$. Si ambos factores fueran mayores que la raíz cuadrada de $n$ (es decir, $a > \sqrt{n}$ y $b > \sqrt{n}$), entonces su multiplicación $a \cdot b$ sería mayor que $\sqrt{n} \cdot \sqrt{n} = n$, lo cual es imposible. 
Por lo tanto, al menos uno de los factores debe ser menor o igual a $\sqrt{n}$. Si ese factor es compuesto, a su vez tendrá un divisor primo que también será menor o igual a $\sqrt{n}$.
En consecuencia, **si ningún número primo menor o igual a $\sqrt{n}$ divide de forma exacta a $n$, entonces podemos asegurar que $n$ es un número primo.**

*Ejemplo:* Averigüemos si el número $101$ es primo.
- La raíz cuadrada de $101$ es un poco más de $10$ (ya que $10^2 = 100$).
- Los números primos menores o iguales a $10$ son: $2, 3, 5$ y $7$.
- Como ninguno de estos números primos divide de forma exacta a $101$, concluimos que $101$ es primo.

#### 2. La Criba de Eratóstenes
Si lo que deseamos es encontrar **todos los números primos** en un rango determinado (por ejemplo, del $1$ al $100$), el método clásico más eficiente es la **Criba de Eratóstenes**, nombrada en honor al sabio astrónomo y matemático griego Eratóstenes de Cirene.

El método funciona como un "filtro" que va tachando los números compuestos paso a paso:
1. Escribimos la lista de números desde el $2$ hasta nuestro número límite $N$ (por ejemplo, $100$).
2. Tomamos el primer número no tachado, el $2$ (que es primo), y tachamos todos sus múltiplos en la lista ($4, 6, 8, 10, \dots$).
3. Pasamos al siguiente número no tachado, el $3$ (que es primo), y tachamos todos sus múltiplos ($6, 9, 12, 15, \dots$).
4. Pasamos al siguiente número no tachado, el $5$ (que es primo), y tachamos todos sus múltiplos.
5. Repetimos este procedimiento. Gracias a la propiedad de la raíz cuadrada, **solo necesitamos hacer esto para los números primos menores o iguales a $\sqrt{N}$**. Para nuestro límite de $100$, una vez que terminamos de tachar los múltiplos de $7$ (ya que el siguiente primo es $11$, que es mayor que $\sqrt{100} = 10$), ¡hemos finalizado!
6. Todos los números que queden sin tachar en la lista son, de manera garantizada, los números primos en ese rango.

------

## El Teorema Fundamental de la Aritmética (FTA)

Los números primos son a las matemáticas lo que los átomos son a la materia física: **los bloques de construcción de todos los demás números**. Cualquier número compuesto se puede "desarmar" en una multiplicación exclusiva de números primos.

Este hecho es tan importante que se le conoce como:

> ### Teorema Fundamental de la Aritmética
> Todo número entero positivo mayor que 1 se puede expresar de forma **única** (sin importar el orden de los factores) como una multiplicación de números primos.

#### Ejemplo
Tomemos el número $360$. Si lo dividimos sucesivamente entre números primos, obtenemos:
$$
\begin{align*}
360 &= 2 \cdot 180 \\
&= 2 \cdot 2 \cdot 90 \\
&= 2 \cdot 2 \cdot 2 \cdot 45 \\
&= 2 \cdot 2 \cdot 2 \cdot 3 \cdot 15 \\
&= 2 \cdot 2 \cdot 2 \cdot 3 \cdot 3 \cdot 5 \\
&= 2^3 \cdot 3^2 \cdot 5
\end{align*}
$$
El teorema nos asegura que **no existe** ninguna otra combinación de números primos cuyo producto sea $360$. La única variación permitida es cambiar el orden de la multiplicación (por ejemplo, escribir $3 \cdot 5 \cdot 2 \cdot 3 \cdot 2 \cdot 2$), pero los bloques siempre serán exactamente tres $2$, dos $3$ y un $5$.

### ¿Por qué el 1 no es Primo?
Ahora podemos ver de forma muy clara por qué excluimos al $1$ de los números primos. Si el $1$ fuera considerado primo, la descomposición de los números ya no sería única. Por ejemplo, podríamos escribir el número $6$ de infinitas formas diferentes:
$$
\begin{align*}
6 &= 2 \cdot 3 \\
&= 1 \cdot 2 \cdot 3 \\
&= 1 \cdot 1 \cdot 2 \cdot 3 \\
&= 1^5 \cdot 2 \cdot 3
\end{align*}
$$
Para mantener la belleza y la propiedad de que cada número tiene una única "huella digital" prima, dejamos al $1$ fuera de la lista de los primos.

------

## Máximo Común Divisor (MCD) y Mínimo Común Múltiplo (MCM)

Cuando trabajamos con dos o más números, suele ser muy útil comparar sus divisores o sus múltiplos.

### Máximo Común Divisor (MCD)
El **Máximo Común Divisor** de dos números $a$ y $b$ es el divisor más grande que comparten.
- **Notación:** Se escribe $\text{MCD}(a, b)$ o simplemente $(a, b)$.

### Mínimo Común Múltiplo (MCM)
El **Mínimo Común Múltiplo** de dos números $a$ y $b$ es el múltiplo más pequeño (mayor que 0) que comparten.
- **Notación:** Se escribe $\text{MCM}(a, b)$ o simplemente $[a, b]$.

---

### ¿Cómo encontrarlos usando la descomposición prima?

El Teorema Fundamental de la Aritmética nos da una forma directa e intuitiva de calcular el MCD y el MCM:

1. **Para el MCD,** nos quedamos únicamente con los factores primos que **aparecen en ambos números**, y los elevamos al **menor** exponente con el que aparezcan.
2. **Para el MCM,** tomamos **todos los factores primos** que aparezcan en alguno de los números, y los elevamos al **mayor** exponente con el que aparezcan.

#### Ejemplo Práctico
Encuentra el MCD y el MCM de $120$ y $90$.
Primero, escribimos sus descomposiciones primas:
$$
\begin{align*}
120 &= 2^3 \cdot 3^1 \cdot 5^1 \\
90 &= 2^1 \cdot 3^2 \cdot 5^1
\end{align*}
$$

- **Máximo Común Divisor (MCD):**
  Miramos los exponentes más pequeños para cada primo común ($2, 3$ y $5$):
  $$ \text{MCD}(120, 90) = 2^1 \cdot 3^1 \cdot 5^1 = 30 $$

- **Mínimo Común Múltiplo (MCM):**
  Miramos los exponentes más grandes para cada primo ($2, 3$ y $5$):
  $$ \text{MCM}(120, 90) = 2^3 \cdot 3^2 \cdot 5^1 = 8 \cdot 9 \cdot 5 = 360 $$

---

### Primos Relativos (o Coprimos)
Decimos que dos números $a$ y $b$ son **primos relativos** (o coprimos) si no comparten **ningún factor primo en común**. 
Esto significa que su único divisor común es el $1$, por lo que:
$$ \text{MCD}(a, b) = 1 $$

*Ejemplo:* Los números $8$ y $15$ son compuestos por separado ($8 = 2^3$ y $15 = 3 \cdot 5$). Sin embargo, no comparten ningún factor primo. Por lo tanto, $8$ y $15$ **son primos relativos** entre sí, y su $\text{MCD}(8, 15) = 1$.

---

### La Relación entre el MCD y el MCM
Para cualesquiera dos números naturales $a$ y $b$, siempre se cumple la siguiente propiedad:
$$
\text{MCD}(a, b) \cdot \text{MCM}(a, b) = a \cdot b
$$

La razón detrás de esto es muy bonita: si elegimos cualquier primo de las factorizaciones, su exponente en el MCD es el más pequeño de los dos, y en el MCM es el más grande. Al multiplicarlos, sus exponentes se suman (ya que el más pequeño más el más grande es igual a la suma de ambos exponentes), lo cual da exactamente la suma de los exponentes originales. Esto hace que el producto del MCD y el MCM sea idéntico al producto de los números originales.

------

## Ejercicios

Estos ejercicios tienen como objetivo consolidar los conceptos básicos (divisores, números primos, descomposición canónica, MCD y MCM) mediante cálculos directos y razonamientos sencillos. Son excelentes para familiarizarse por primera vez con el comportamiento de los números.

1. Encuentra la descomposición en factores primos del número $2026$ y del número $1000$.

2. Determina si los siguientes números son primos o compuestos: $91$, $101$, $119$, $127$ y $2017$.

3. Calcula el Máximo Común Divisor ($\text{MCD}$) y el Mínimo Común Múltiplo ($\text{MCM}$) de las siguientes parejas de números utilizando su descomposición prima:
   a) $144$ y $180$
   b) $81$ y $125$
   c) $35$ y $42$

4. Escribe todos los divisores positivos del número $60$. ¿Cuántos de ellos son números primos?

5. Si sabemos que el Máximo Común Divisor de dos números es $\text{MCD}(a, b) = 15$, su Mínimo Común Múltiplo es $\text{MCM}(a, b) = 180$, y uno de los números es $a = 45$, encuentra el valor del otro número $b$.

6. Encuentra tres números enteros positivos distintos, todos mayores que $1$, tales que su producto sea exactamente $100$.

7. Determina si $15$ y $28$ son primos relativos (coprimos). Justifica tu respuesta comparando sus factores primos.

8. Si un número natural $n$ tiene como descomposición prima $n = 2^3 \cdot 3^2 \cdot 5^1$, ¿cuál es la cantidad total de divisores positivos que posee? 
   
9. Encuentra todos los números primos que son menores a $50$.

10. Encuentra el menor número natural que tenga exactamente $5$ divisores positivos.

11. ¿Cuál es el menor número entero positivo por el que hay que multiplicar a $180$ para que el resultado sea un cuadrado perfecto (un número de la forma $k^2$)?

12. Encuentra el menor número natural mayor que $1$ que sea simultáneamente un cuadrado perfecto y un cubo perfecto (es decir, de la forma $x^2$ y $y^3$ para algunos enteros positivos $x$ y $y$).

13. ¿Cuántas cifras (dígitos) tiene el número $2^{2009} \times 5^{2013}$?

14. ¿Es cierto que si un número natural es divisible entre $4$ y entre $6$, entonces también es divisible entre $24$? Si tu respuesta es sí, demuéstralo; si es no, proporciona un contraejemplo.

------

## Problemas

1. Demuestra que para cualquier número entero $n$, los números $n$ y $n+1$ son primos relativos (coprimos).

2. Demuestra que si $\text{MCD}(a, b) = 1$ y $c$ es un divisor de $a$, entonces $\text{MCD}(c, b) = 1$.

3. Si $a$ y $b$ son enteros tales que $\text{MCD}(a, b) = 1$, demuestra que $\text{MCD}(a^2, b^2) = 1$.

4. Demuestra que el producto de tres enteros consecutivos siempre es divisible entre 6.

5. Demuestra que para todo número primo $p$, $\sqrt{p}$ no es un número racional.

6. Demuestra que para todo entero positivo $n$, la fracción $\frac{21n+4}{14n+3}$ es irreducible (es decir, el máximo común divisor de su numerador y su denominador es 1).

7. Sean $a$ y $b$ enteros tales que $\text{MCD}(a, b) = 1$. Demuestra que $\text{MCD}(a + b, a^2 - ab + b^2)$ solo puede ser igual a 1 o 3.

8. Supón que $a, b, c$ son enteros positivos tales que $\text{MCD}(a, b, c) = 1$ y se cumple la relación:
   $$ \frac{ab}{a-b} = c $$
   Demuestra que $a-b$ es un cuadrado perfecto.

9. Determina todas las parejas de enteros positivos $(a, b)$ tales que el número:
   $$ \frac{a^2(b-a)}{b+a} $$
   sea el cuadrado de un número primo.

10. Sean $a$ y $b$ enteros positivos. Demuestra que:
    $$ \text{MCD}(2^a - 1, 2^b - 1) = 2^{\text{MCD}(a,b)} - 1 $$

11. En un pasillo largo hay $100$ focos numerados del $1$ al $100$, inicialmente todos apagados. Cien personas pasan una por una por el pasillo. La primera persona presiona el interruptor de todos los focos. La segunda persona altera el estado de los focos que están en posiciones múltiplos de $2$ (focos $2, 4, 6, \dots$). La tercera persona altera el estado de los focos que están en posiciones múltiplos de $3$. Este proceso continúa de modo que la persona $k$-ésima altera el estado de los focos en posiciones múltiplos de $k$, hasta que pasa la persona $100$. Al finalizar el recorrido de las $100$ personas, ¿qué focos se quedarán encendidos?

12. Demuestra que el producto de cuatro números enteros consecutivos siempre es divisible entre 24.

13. Encuentra la suma de los dígitos del número $10^{99} - 99$.

14. Encuentra el menor número entero positivo $a$ tal que la suma:
    $$ a + 2a + 3a + 4a + 5a + 6a + 7a + 8a + 9a $$
    sea un número que tiene todos sus dígitos iguales.
