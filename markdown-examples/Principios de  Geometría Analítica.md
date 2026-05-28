#Principios de  Geometría Analítica

<div style="text-align:center; font-size:0.95em; color:#666;">
  Miguel  Ortiz  · 7 de marzo  de 2026
</div>

## Un poco de historia

Durante siglos, la **geometría** (el estudio de las formas) y el **álgebra** (el estudio de los números y sus relaciones) fueron reinos separados. No fue sino hasta el ==siglo XVII== que dos mentes brillantes decidieron construir un puente entre ambos mundos: **René Descartes** y **Pierre de Fermat**.

Aunque solemos llamar al plano "Cartesiano" en honor a Descartes, Fermat llegó a conclusiones similares casi al mismo tiempo, aunque no las publicó con la misma rapidez. La idea revolucionaria fue simple pero poderosa: **Cualquier punto en un plano puede ser localizado mediante un par de números $(x, y)$, y cualquier ecuación algebraica puede ser representada como una figura geométrica.**

> Antes de esto, si querías estudiar una parábola, tenías que dibujarla y medirla. Después de Descartes y Fermat, podías simplemente analizar la ecuación $y = x^2$ y conocer todas sus propiedades sin necesidad de usar una regla.

---

## La Recta: La relación más simple

Una recta representa una relación de cambio constante. Matemáticamente, la formalizamos a través de su **pendiente** ($m$), que nos dice qué tan "inclinada" está.

La forma más común de representar una recta es la **ecuación pendiente-ordenada al origen**:

$$y = mx + b$$

Donde:

* **$m$**: Es la pendiente (el cambio en $y$ dividido por el cambio en $x$).
* **$b$**: Es el punto donde la recta corta al eje $y$.

Si conocemos dos puntos $(x_1, y_1)$ y $(x_2, y_2)$, podemos encontrar la pendiente con la fórmula:


$$m = \frac{y_2 - y_1}{x_2 - x_1}$$

- **Ejercicio 1**
  Dada la recta $2x - 3y + 6 = 0$, despeja $y$ para encontrar su pendiente ($m$) y su intersección con el eje $y$ ($b$).
- **Ejercicio 2**
  Escribe la ecuación de la recta que pasa por el punto $(1, 2)$ y tiene una pendiente $m = -3$.
- **Ejercicio 3**
   Encuentra la ecuación de una recta que sea paralela a $y = 4x - 5$ y que pase por el origen $(0,0)$.


---

## Las Cónicas: Cortando el cono

Las figuras que siguen (circunferencia, parábola, elipse e hipérbola) se conocen como **secciones cónicas**, porque se obtienen al realizar cortes con diferentes ángulos en un cono doble.

### 1. La Circunferencia

Es el lugar geométrico de todos los puntos que están a una misma distancia (radio $r$) de un punto fijo llamado centro $(h, k)$. Su ecuación es una extensión directa del **Teorema de Pitágoras**:

$$(x - h)^2 + (y - k)^2 = r^2$$

- **Ejercicio 1**
  Identifica el centro y el radio de la circunferencia con ecuación $(x + 4)^2 + (y - 7)^2 = 64$.
- **Ejercicio 2**
  Si un círculo tiene su centro en el punto $(-1, -1)$ y un radio de $\sqrt{5}$, ¿cuál es su ecuación estándar?
- **Ejercicio 3** 
  Encuentra el centro y el radio de la circunferencia dada por la  ecuación general $x^2 + y^2 - 6x + 4y - 3 = 0$
- **Ejercicio 4**
  Encuentra la ecuación de la circunferencia que pasa por los puntos $A = (2,1), B=(1, 1+ \sqrt{3}), C=(3, 1+ \sqrt{3}) $

### 2. La Parábola

Una parábola es el conjunto de puntos que están a la misma distancia de un punto fijo (foco) y una recta fija (directriz). Su forma general (vertical) es:

$$y = a(x - h)^2 + k$$

O en su forma cuadrática estándar: $y = ax^2 + bx + c$. Aquí, el valor de $a$ determina si la parábola abre hacia arriba o hacia abajo.

- **Ejercicio 1**
  Encuentra el vértice de la parábola $y = (x - 5)^2 + 3$. ¿Hacia dónde abre?
- **Ejercicio 2**
  Determina en qué puntos la parábola $y = x^2 - 9$ corta al eje $x$.
- **Ejercicio 3** 
  Dada la ecuación $y = x^2 + 8x + 10$, utiliza el truco de "sumar cero" para llevarla a la forma $y = a(x - h)^2 + k$.

### 3. La Elipse

Imagina un círculo "estirado". En una elipse, la suma de las distancias de cualquier punto a dos puntos fijos (focos) es siempre constante. Su ecuación centrada en el origen $(0,0)$ es:

$$\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$$

Donde $a$ y $b$ son las longitudes de los semiejes. Si $a = b$, ¡felicidades, tienes un círculo!

- **Ejercicio1**
  En la elipse $\frac{x^2}{49} + \frac{y^2}{25} = 1$, determina la longitud del semieje mayor ($a$) y del semieje menor ($b$).
- **Ejercicio 2**
  Si $a=5$ y $b=3$, utiliza la relación $c^2 = a^2 - b^2$ para encontrar la distancia del centro a los focos. 
- **Ejercicio 3**
  ¿Qué sucede con la forma de la elipse $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ si los valores de $a$ y $b$ se vuelven iguales?

---



## Problemas de entrenamiento

* Encuentra la ecuación de la recta que pasa por los puntos $A(2, 3)$ y $B(4, 7)$. ¿En qué punto corta al eje $x$?
* Una circunferencia tiene su centro en $(3, -2)$ y pasa por el punto $(6, 2)$. Escribe su ecuación estándar y calcula su área.
* Determina el vértice y el foco de la parábola cuya ecuación es $y = x^2 - 4x + 7$. 
* ¿Cuál es la distancia mínima entre el centro de la circunferencia $x^2 + y^2 = 9$ y la recta $y = x + 5$?
* **Desafío:** Una elipse tiene focos en $(-3, 0)$ y $(3, 0)$. Si la suma de las distancias de cualquier punto de la elipse a los focos es $10$, encuentra su ecuación.
