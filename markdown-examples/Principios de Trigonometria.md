

# Principios de Trigonometría

<div style="text-align:center; font-size:0.95em; color:#666;">
Miguel Ortiz · 28 de febrero de 2026
</div>

## Un poco de historia

Si el álgebra nació de la necesidad de "reorganizar" números para encontrar lo que nos falta, la trigonometría nació de un problema mucho más físico y colosal: **¿Cómo mides algo que no puedes alcanzar?**

Imagina que estás en el antiguo Egipto, alrededor del año 600 A.C. Te encuentras frente a la Gran Pirámide de Guiza. Quieres saber exactamente qué tan alta es, pero obviamente no tienes una cinta métrica gigante, y escalar la pirámide para soltar una cuerda desde la punta es peligroso e impráctico.

Ese fue el problema al que se enfrentó el filósofo y matemático griego **Tales de Mileto**.

En lugar de intentar medir la pirámide directamente, Tales usó la cabeza y el sol. Se dio cuenta de que la longitud de las sombras cambiaba a lo largo del día. Su razonamiento fue brillante y revolucionario:

<p align="center"> <em>"Si espero al momento exacto del día en que mi sombra mida exactamente lo mismo que mi altura, entonces la sombra de la pirámide también medirá exactamente lo mismo que su altura."</em></p>

Para un alumno moderno, esto se explica fácilmente con algo llamado **semejanza de triángulos** y **proporciones**. Planteado algebraicamente, Tales descubrió que la relación (o división) entre la altura de un objeto y su sombra es constante para todos los objetos en el mismo momento del día:

$$\begin{align}
\frac{\text{Altura de Tales}}{\text{Sombra de Tales}} &= \frac{\text{Altura de la Pirámide}}{\text{Sombra de la Pirámide}}
\end{align}$$

Si la altura de Tales era igual a su sombra, esa división daba **1**. Por lo tanto, la altura de la pirámide dividida entre su sombra también debía dar **1**, lo que significaba que ambas medidas eran iguales. ¡Acababa de medir una pirámide gigante usando solo un bastón, el sol y su intelecto!

> La palabra **trigonometría** proviene del griego *trigōnon* (que significa *“triángulo”*) y *metron* (que significa *“medida”*). Históricamente, es el estudio de las relaciones entre los lados y los ángulos de un triángulo.

Mientras que Tales usó proporciones básicas, astrónomos posteriores como **Hiparco de Nicea** (considerado el padre de la trigonometría) necesitaban medir la distancia entre las estrellas y los planetas. Como no podían medir "sombras" en el espacio, empezaron a relacionar los **ángulos** de visión con las distancias de los lados de un triángulo imaginario.

**Aquí es donde la geometría y el álgebra se dan la mano:** la trigonometría nos permite traducir formas geométricas (ángulos y líneas) a números y ecuaciones algebraicas con las que podemos operar, usando funciones como el seno, el coseno y la tangente.

---
## La relación entre ángulos y lados
El primer hayazgo importante de la trigonometría es el de darnos cuenta que en un triángulo rectángulo, un ángulo define completamente la relación entre sus lados, es facil darse cuenta que si un ángulo abre cierto grado, entonces la forma del triángulo se vuelve única, es decir, no importa el tamaño del triángulo, si el ángulo es el mismo, entonces la relación entre sus lados también lo será, esto se puede visualizar de mejor manera  si dejamos fija la hipotenusa, entonces la medida de los catetos se puede determinar en función del ángulo, la manera mas sencilla de representarla es con un radio de una circunferencia, que al ser constante, podemos ver como varía el tamaño de los catetos a medida que el ángulo cambia, esto se puede visualizar con la siguiente imagen:

![Circunferencia de radio unitario y generación de las funciones seno-coseno  – GeoGebra](https://www.geogebra.org/resource/sez3shus/N8ngbexfCcPaLUbf/material-sez3shus.png)

En esta imagen se puede ver como a medida que el ángulo aumenta, el cateto opuesto (que es el seno) también aumenta, mientras que el cateto adyacente (que es el coseno) disminuye, esto se debe a que el seno representa la altura del triángulo, mientras que el coseno representa la base, por lo tanto, a medida que el ángulo se abre, la altura aumenta y la base disminuye.

Estas son las primeras dos funciones trigonométricas, las cuales se definen como:
$$\begin{align}
\sin(\theta) &= \frac{\text{Cateto Opuesto}}{\text{Hipotenusa}} \\
\cos(\theta) &= \frac{\text{Cateto Adyacente}}{\text{Hipotenusa}}
\end{align}$$
A partir de estas dos, podemos definir otras cuatro funciones trigonométricas, que son:
$$\begin{align}
\tan(\theta) &= \frac{\text{Cateto Opuesto}}{\text{Cateto Adyacente}} \\
\cot(\theta) &= \frac{\text{Cateto Adyacente}}{\text{Cateto Opuesto}} \\
\sec(\theta) &= \frac{\text{Hipotenusa}}{\text{Cateto Adyacente}} \\
\csc(\theta) &= \frac{\text{Hipotenusa}}{\text{Cateto Opuesto}}
\end{align}$$   

Realmente con las primeras dos es suficiente para resolver cualquier problema trigonométrico, pero las otras cuatro funciones son útiles para simplificar ciertas expresiones y para resolver problemas específicos.

---

### Identidades trigonométricas
Las identidades trigonométricas son ecuaciones que relacionan las funciones trigonométricas entre sí, estas identidades son muy útiles para simplificar expresiones y para resolver problemas trigonométricos, algunas de las identidades trigonométricas más importantes son:


$$\begin{align}
\tan(\theta) &= \frac{\sin(\theta)}{\cos(\theta)} \\
\cot(\theta) &= \frac{\cos(\theta)}{\sin(\theta)} \\
\sec(\theta) &= \frac{1}{\cos(\theta)} \\
\csc(\theta) &= \frac{1}{\sin(\theta)}
\end{align}$$

A estas se les llama identidades recíprocas, ya que relacionan las funciones trigonométricas con sus recíprocos, es decir, con las funciones que se obtienen al invertir la relación entre los lados del triángulo.


$$\begin{align}
\sin^2(\theta) + \cos^2(\theta) &= 1 \\
1 + \tan^2(\theta) &= \sec^2(\theta) \\
1 + \cot^2(\theta) &= \csc^2(\theta)
\end{align}$$

A estas se les llama identidades pitagóricas, ya que se derivan del teorema de Pitágoras aplicado a un triángulo rectángulo. Estas identidades son fundamentales para resolver problemas trigonométricos y para simplificar expresiones que involucran funciones trigonométricas.

---
Tambien tenemos las identidades de suma y diferencia de ángulos, que son:
$$\begin{align}
\sin(a \pm b) &= \sin(a)\cos(b) \pm \cos(a)\sin(b) \\
\cos(a \pm b) &= \cos(a)\cos(b) \mp \sin(a)\sin(b) \\
\end{align}$$

A partir de estas identidades, podemos derivar otras identidades como las de ángulo doble, ángulo medio, etc. Estas identidades son muy útiles para resolver problemas trigonométricos que involucran la suma o diferencia de ángulos.

Por último, dos teoremas fundamentales que implican directamente trigonometría, el teorema del seno y el teorema del coseno, que son:
#### Teorema del seno

$$
\frac{a}{\sin(A)} = \frac{b}{\sin(B)} &= \frac{c}{\sin(C)} = 2R \\
$$
#### Teorema del coseno

$$
c^2 = a^2 + b^2 - 2ab\cos(C)
$$

Estos teoremas son fundamentales para resolver problemas de triángulos no rectángulos, ya que nos permiten relacionar los lados y los ángulos de un triángulo de manera directa, sin necesidad de descomponerlo en triángulos rectángulos.

## Problemas

- Los catetos de un triángulo $ABC$, rectángulo en $A$, miden $60$ y $80$ unidades y su hipotenusa $100$. Un punto $D$ en $BC$ es tal que los triángulos $ABD$ y $CAD$ tienen el mismo perímetro. Calcular $AD$.
  
- Sean $ABC$ y $DEF$ dos triángulos con $AB = DE$ , $\angle BAC = \angle EDF = 60^\circ$ y $\angle ABC + \angle DEF = 180^\circ$. Muestra que:
   $$
   \frac{1}{AB} = \frac{1}{AC} + \frac{1}{DF} 
   $$
   
- Un triángulo de lados $a,b$ y $c$ tiene el ángulo opuesto al lado $c$ igual al doble del opuesto a $a$. Demuestra que

$$
c^2 = a(a+b) 
$$.
    
- Calcular el área de un triángulo $ABC$ sabiendo que su ángulo en $A$ es de $45$ grados y, si el pie de la altura de $A$ es $D$, $BD = 3$ y $DC = 2$.

