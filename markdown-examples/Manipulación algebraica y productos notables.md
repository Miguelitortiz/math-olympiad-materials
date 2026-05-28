# Manipulación algebraica y productos notables

<div style="text-align:center; font-size:0.95em; color:#666;">
  Miguel  Ortiz  · 7 de febrero de 2026
</div>

## Un poco de historia

El álgebra es una herramienta la cual fue inventada para poder trabajar con la **forma** de los números, por ejemplo, uno de los primeros problemas algebraicos de la historia ,  ==Egipto 3500 A.C.==, es el siguiente:

<p align="center"> <em>Un montón y su cuarta parte suman 15</em></p>

Un alumno promedio de secundaria debería de ser capaz de resolver esto en pocos segundos de la siguiente manera:
$$
\begin{align}
x + \frac{x}{4} &= 15 \\
4 \cdot (x + \frac{x}{4}) &= 4 \cdot 15 \\
4x + x &= 60\\
5x &= 60 \\
\frac{1}{5} \cdot 5x &= \frac{1}{5} \cdot 60\\
x &= 12
\end{align}
$$
Pero estos métodos no se habían inventado desde entonces, para entonces se hacía algo así:
<p align="center"> <em>Probando con el número 4, tenemos que su cuarta parte es 1, entonces el "montón" mas su cuarta parte es 5, así seguiremos probando con 8 y su cuarta parte 2, entonces da 10, al ser el doble el número que probamos y tambien el resultado, entonces podemos probar con el triple, ya que el triple de 5 es 15, probando con el triple de 4, que sería 12, entonces tenemos que 12 más su cuarta parte la cual es 3, da 15, justo lo que buscabamos</em></p>

Podemos notar que el método moderno es mucho más sencillo, pero se necesitaron al rededor de **4300 años** para que este método exista.

> La palabra **álgebra** proviene del árabe *al-jabr*, que significa *“recomponer”* o *“restaurar”*. El término aparece en una obra del matemático Al-Juarismi (siglo IX) y describía la idea de **reorganizar las partes de un problema para encontrar lo que falta**, exactamente el espíritu del álgebra que usamos hoy.

------
## Expresiones algebraicas
Su nombre lo dice, es la manera de expresar mediante álgebra alguna idea, por ejemplo en vez de decir "el doble de la diferencia de dos números es 20", podemos escribir $2 \cdot (x-y) = 20 $, ahora estos dos números están representados por $x$ y $y$, una expresión algebraica, está compuesta por **términos**, los cuales son cada de las partes separadas por sumas o restas, , por ejemplo en $2x + 6x^3 - 2y + 3xy$ , sus términos son:
- $2x$
- 6x^3
- 2y
- 3xy

## La magia de las ecuaciones

Las ecuaciones simplemente nos dice que ***una cosa*** es exactamente igual a ***otra cosa***, entonces se les puede aplicar cualquier operación a tu gusto, buscando darle la **forma** que te interese, por ejemplo tenemos el siguiente problema:



Mario tiene una cantidad inicial de monedas y decide repartirlas entre tres niños siguiendo este orden:

- **Al primer niño:** Le entrega la **mitad** de sus monedas más **dos** monedas adicionales.

- **Al segundo niño:** De lo que le sobró, le entrega la **mitad** más **tres** monedas adicionales.

- **Al tercer niño:** De lo que quedaba después del segundo reparto, le entrega la **mitad** más **cuatro** monedas adicionales.

Si al finalizar los repartos a Mario le quedan exactamente **2 monedas**, ¿cuántas monedas recibió el **segundo niño**?

Para solucionarlo podemos plantear la siguiente ecuación:

$$
\begin{align}
{\color{green}\frac{\color {blue}{(\frac{\color{red}{(\frac{x}{2}- 2)}}{2} - 3)}}{2} - 4 }= 2
\end{align}
$$

Ahora debemos de preguntarnos que necesita para resolver, ¿Realmente necesitamos calcular $x$ ? Pues no, lo que necesitamos es $ \frac{(\frac{x}{2}) - 2}{2} + 3 $ ya que es la cantidad de monedas que le tocan al segundo niño, se resuelve de la siguiente manera:
$$
\begin{align}
{
\color{green}\frac{\color {blue}{(\frac{\color{red}{(\frac{x}{2}- 2)}}{2} - 3)}}{2} - 4 }&= 2\\
\color{green}\frac{\color {blue}{(\frac{\color{red}{(\frac{x}{2}- 2)}}{2} - 3)}}{2} &= 6\\
\frac{(\frac{x}{2}- 2)}{2} - 3 &= 12\\
\frac{(\frac{x}{2}- 2)}{2} + 3 &= 18\\
\end{align}
$$

------

##Productos Notables

Esta es la parte *teórica* de este entrenamiento, aunque realmente no es mucho, los productos notables, básicamente te dicen que si una expresión algebraica tiene una **forma**, puede expresarse como el producto de otras expresiones algebraicas

<blockquote style="text-align: center;   margin: 1.5em auto;">
Producto es otra manera de llamarle a la multiplicación, de ahí la frase: <br>
<em>"El orden de los factores no altera al producto"*</em><br>
Expresado algebraicamente:<br>
    a·b = b·a
</blockquote>

En este caso solo vamos a listar unos cuantos muy importantes

- Binomio al cuadrado
  - $a^2 + 2ab + b^2 = (a+b)^2$
  
- Binomio al cubo
  - $a^3 + 3a^¨2b + 3 ab^2 + b^3 =  (a+b)^3$ 

- Diferencia de cuadrados
  - a^2 - b^2 = (a-b)(a+b)
- Diferencia de cubos
  - $a^3 - b^3 =  (a-b)(a^2 + ab + b^2)
- Suma de cubos
  - $a^3 + b^3 = (a+b)(a^2-ab + b^2)



- Factorización de Simons (versión fácil)
 ==Esta no se usa tanto, pero es súper potente==
  - $ ab + a + b + 1 = (a+1)(b+1) $

Estos productos notables, no son ni de cerca todos, pero si los mas comunes, ademas todos estos tienen una forma general para exponentes mas grandes o mas términos en los productos, pero es su tarea encontrarlos



### Unos cuantos truquitos algebraicos

Estos "trucos" son la base del razonamiento matemático avanzado. En lugar de ver las ecuaciones como algo estático, estos métodos te permiten transformar una expresión en algo más útil sin alterar su valor original.

Aquí tienes el desglose de cada uno:

------

### El Truco de "Sumar Cero" (Suma y Resta)

Este truco consiste en sumar y restar la misma cantidad. Como $x - x = 0$, el valor de la expresión no cambia, pero te permite agrupar términos de forma conveniente.

- **Ejemplo:** Imagina que tienes $x^2 + 2x$ y quieres que se parezca a un trinomio cuadrado perfecto.

- **Aplicación:** Sumamos $1$ y restamos $1$.

  $$x^2 + 2x + 1 - 1$$

- **Resultado:** Ahora los primeros tres términos son $(x+1)^2$, por lo que la expresión queda como $(x+1)^2 - 1$. Esto es vital para integrar o para encontrar el vértice de una parábola.

------

### Multiplicar por un "Uno Inteligente"

Cualquier cosa multiplicada por $1$ se queda igual. El truco está en escribir ese $1$ como una fracción donde el numerador y el denominador sean iguales ($\frac{a}{a} = 1$).

- **Ejemplo:** Quieres quitar la raíz del denominador en $\frac{3}{\sqrt{2}}$ (Racionalizar).

- **Aplicación:** Multiplicamos por $\frac{\sqrt{2}}{\sqrt{2}}$.

  $$\frac{3}{\sqrt{2}} \cdot \frac{\sqrt{2}}{\sqrt{2}} = \frac{3\sqrt{2}}{\sqrt{2} \cdot \sqrt{2}}$$

- **Resultado:** $\frac{3\sqrt{2}}{2}$. Hemos transformado la expresión a una forma mucho más fácil de operar.

------

### Completar el Producto Notable

Este es un caso específico de "sumar cero", enfocado en crear un **Trinomio Cuadrado Perfecto (TCP)** para poder factorizarlo como un binomio al cuadrado.

- **Regla general:** Si tienes $x^2 + bx$, el número "mágico" que debes sumar (y restar) es $(\frac{b}{2})^2$.

- **Ejemplo:** $x^2 + 6x$. Aquí $b = 6$.

- **Aplicación:** La mitad de $6$ es $3$, y $3^2$ es $9$. Sumamos y restamos $9$:

  $$x^2 + 6x + 9 - 9$$

- **Resultado:** $(x + 3)^2 - 9$.

------

###  Cambio de Variable

Este truco sirve para simplificar la "vista" de un problema. Sustituimos una parte compleja por una sola letra (usualmente $u$ o $t$) para que la estructura sea más clara.

- **Ejemplo:** Tienes la ecuación $x^4 - 5x^2 + 4 = 0$.

- **Aplicación:** Nota que $x^4$ es $(x^2)^2$. Podemos decir que $u = x^2$.

- **Transformación:** La ecuación ahora se ve como una simple cuadrática:

  $$u^2 - 5u + 4 = 0$$

- **Resolución:** Factorizas fácilmente como $(u-4)(u-1) = 0$. Al final, solo recuerdas que $u = x^2$ y regresas a la variable original para encontrar que $x^2 = 4$ y $x^2 = 1$.

------

## Problemas

- ¿Cuántas soluciones reales tiene la ecuación $(x - 2)^2 + (x + 2)^2 = 0$?

- Encuentra todos los enteros $x,y$ tales que:
    $$
    \begin{align}
    x^2 + y + x - y^2 &= 1042\\
    \end{align}
    $$
    
- Determina todos los valores de las incógnitas en el siguiente sistema:

    $$
    \begin{align}
    a+b+c &= 1 \\
    b+c+d &= 2 \\
    c+d+e &= 3 \\
    d+e+f &= 4 \\
    e+f+g &= 5 \\
    f+g+a &= 6 \\
    g+a+b &= 7 \\
    \end{align}
    $$
    
- Llamaremos $R(m)$ al número formado por $m$ números uno, por ejemplo $R(1) = 1$, $R(2) = 11$, $R(5) = 11111$, encuentra el número de ceros resultantes al dividir $R(144)$ entre el número $R(4)$.

- Encuentra $a$, $b$ y $c$ reales que satisfacen:
  $$
  \begin{align}
  \frac{a}{c} &= b - \sqrt{b} + c\\
  \sqrt{\frac{a}{c}} &= \sqrt{b} + 1 \\
  \sqrt[4]{\frac{a}{c}} &= \sqrt[3]{b} - 1
  \end{align}
  $$