# Teoría de Polinomios: Raíces, Coeficientes y Restricciones

<div style="text-align:center; font-size:0.95em; color:#666;">
 Miguel Ortiz · 14 de febrero de 2026
</div>
## Un poco de historia

Si bien el álgebra avanzó por siglos, el siglo XVI fue su época más "explosiva". Mientras que hoy usamos fórmulas mecánicamente, en el Renacimiento italiano los matemáticos se retaban a **duelos públicos**. El perdedor no solo perdía su honor, sino a menudo su sustento.

- **El inicio:** **Scipione del Ferro** fue el primero en hallar una solución para ecuaciones cúbicas de la forma $x^3 + ax = b$. Lo mantuvo en secreto para usarlo como su "arma" en los desafíos.
- **El secreto:** Antes de morir, Del Ferro confió el truco a su alumno, **Antonio María del Fiore**, quien creyó que sería invencible. Sin embargo, en un duelo contra **Niccolò Tartaglia**, este último logró redescubrir el método y humilló a **Del Fiore** resolviendo todos los problemas en tiempo récord.
- **La traición:** **Gerolamo Cardano** convenció a **Tartaglia** de revelarle el secreto bajo juramento de silencio. Pero al enterarse de que Del Ferro ya lo conocía, **Cardano** sintió que el juramento no valía y publicó la solución en su famoso libro ***Ars Magna***.

Esta "guerra de egos" permitió que hoy, en lugar de esconder fórmulas, las usemos para entender la estructura misma de los números.

------

##  El Teorema Fundamental del Álgebra (TFA)

Antes de manipular las raíces, debemos saber cuántas existen. El TFA establece que:

> Todo polinomio de grado $n \ge 1$ con  coeficientes complejos tiene exactamente **$n$ raíces** en el conjunto de los números complejos (contando multiplicidad).

Esto significa que un polinomio de la forma $P(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_0$  siempre puede factorizarse como el producto de $n$  factores lineales:

$$P(x) = a_n(x - r_1)(x - r_2) \dots (x - r_n)$$

donde $r_1, r_2, \dots, r_n$ son sus raíces.

---

## Fórmulas de Vieta: El puente entre raíces y coeficientes

No siempre necesitamos calcular las raíces individualmente para conocer su comportamiento. Las fórmulas d4e Vieta nos permiten obtener información directamente de los coeficientes.

### El caso del Polinomio Mónico

Para facilitar el cálculo, solemos trabajar con polinomios mónicos ($a_n = 1$). Si el polinomio no es mónico, simplemente dividimos todos los términos entre $a_n$.

**1. Ecuación Cuadrática ($x^2 + px + q = 0$):**
 Si las raíces son $a$ y $b$, entonces:

  - Suma: $a + b = -p$ 
  - Producto: $ab = q$ 

**2. Ecuación Cúbica ($x^3 + px^2 + qx + r = 0$):**
Si las raíces son $a, b$ y $c$, comparando la expansión $(x-a)(x-b)(x-c)$ obtenemos:

  - **Suma simple: $a + b + c = -p$ **  


  -  **Suma de productos dobles: $ab + bc + ca = q$**  

  - **Producto total: $abc = -r$**  



### Forma General

Para un polinomio de grado $n$, el coeficiente del término $x^{n-j}$ está relacionado con la suma de los productos de las raíces tomadas de $j$ en $j$, multiplicado por $(-1)^j$.

---

## Radicales y sus Restricciones

En el trabajo con polinomios, frecuentemente nos encontramos con raíces (radicales) como soluciones. Es vital recordar que estas no siempre están definidas para todos los números reales:

- Índice Par ($\sqrt{x}, \sqrt[4]{x}, \dots$):

  - **Restricción:** El radicando debe ser mayor o igual a cero ($x \ge 0$) para existir en los números reales.

  - **Resultado:** La raíz principal de un índice par siempre se considera positiva o cero.

- Índice Impar ($\sqrt[3]{x}, \sqrt[5]{x}, \dots$):

  - **Restricción:** No tienen restricciones de signo; pueden procesar números negativos y el resultado mantendrá ese signo.

### Racionalización (El "Uno Inteligente")

Como mencionamos en los trucos algebraicos, si tienes un radical en el denominador como $\frac{1}{\sqrt{a} - \sqrt{b}}$, usamos el **conjugado** aprovechando el producto notable de diferencia de cuadrados:

$$\frac{1}{\sqrt{a} - \sqrt{b}} \cdot \frac{\sqrt{a} + \sqrt{b}}{\sqrt{a} + \sqrt{b}} = \frac{\sqrt{a} + \sqrt{b}}{a - b}$$


---

## Problemas

1. Sea $r_1, r_2, r_3$ las raíces de la cúbica $x^3 + 3x^2 + 4x - 4$. Encuentre el valor de $r_1 r_2 + r_1 r_3 + r_2 r_3$.

1. Sean $r_1, r_2, r_3$ las raíces del polinomio $x^3 + 3x^2 - 7x + 1$. Encuentra el valor de $r_1^2 + r_2^2 + r_3^2$.

1. Sean $a$ y $b$ las raíces de la ecuación $x^2 - 6x + 5 = 0$, encuentre $(a + 1)(b + 1)$.

1. Suponga que el polinomio $5x^3 + 4x^2 - 8x + 6$ tiene tres raíces naturales $a, b$ y $c$. Encuentre el valor de $a(1 + b + c) + b(1 + a + c) + c(1 + a + b)$.

1. Sean $m$ y $n$ las raíces de la ecuación cuadrática $4x^2 + 5x + 3 = 0$. Encuentre $(m + 7)(n + 7)$.

1. Sea $f(x)$ un polinomio cúbico con raíces $r_1, r_2, r_3$ tales que

  $$\frac{f\left(\frac{1}{2}\right) + f\left(-\frac{1}{2}\right)}{f(0)} = 997$$

  Encuentre

  $$\frac{1}{r_1 r_2} + \frac{1}{r_2 r_3} + \frac{1}{r_3 r_1}$$


---

