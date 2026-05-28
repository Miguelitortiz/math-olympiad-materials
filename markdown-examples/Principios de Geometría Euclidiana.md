------

# Principios de Geometría Euclidiana

<div style="text-align:center; font-size:0.95em; color:#666;">
  Miguel  Ortiz  · 21 de febrero de 2026
</div>

## Un poco de historia: El orden del caos

Si el álgebra es el lenguaje para "recomponer" números, la **geometría** es el lenguaje para entender el espacio. Aunque los babilonios y egipcios ya usaban la geometría para medir terrenos tras las inundaciones del Nilo, fue un griego llamado **Euclides** (aprox. 300 A.C.) quien cambió las reglas del juego para siempre.

Antes de él, la geometría eran "recetas" sueltas. Euclides escribió ***Los Elementos***, un libro que no solo recopilaba el saber de su época, sino que lo organizaba con una lógica implacable. Partió de solo **5 postulados** (verdades tan obvias que no necesitan prueba) y, a partir de ellos, construyó todo el edificio de las matemáticas.

> Se dice que cuando el Rey Ptolomeo le preguntó si había un camino más corto para aprender geometría que leer sus trece libros, Euclides respondió: **"No hay caminos reales (para reyes) hacia la geometría"**. Aquí, todos somos iguales ante la regla y el compás.

------
Entendido. Tienes una base sólida aquí para trabajar **Geometría Plana**, específicamente los fundamentos de ángulos en paralelas y criterios de semejanza/congruencia de triángulos.

Dado que estás armando el material para el entrenamiento de la Olimpiada de Matemáticas, he organizado esta teoría en un formato limpio y estructurado que puedes usar para tus hojas de trabajo o presentaciones.

---

## 1. Ángulos entre Paralelas

Cuando dos rectas paralelas $l$ y $m$ son cortadas por una transversal, se establecen relaciones de igualdad fundamentales que permiten "trasladar" información de un vértice a otro:

* **Opuestos por el vértice:** Son iguales ($\angle 1 = \angle 2$).
* **Alternos internos:** Están entre las paralelas, en lados opuestos de la transversal; son iguales ($\angle 1 = \angle 3$).
* **Correspondientes:** Ocupan la misma posición relativa en cada intersección; son iguales ($\angle 1 = \angle 4$).
* **Alternos externos:** Están fuera de las paralelas, en lados opuestos de la transversal; son iguales ($\angle 2 = \angle 4$).
* **Suplementarios:** Los ángulos que forman una línea recta suman **180°** (como $\angle 4 + \angle 5$).

---

## 2. Semejanza de Triángulos ($\sim$)

Dos triángulos son semejantes si tienen la **misma forma**, aunque no necesariamente el mismo tamaño. Esto implica que sus ángulos son iguales y sus lados son proporcionales.

### Criterios de Semejanza

Para demostrar que dos triángulos son semejantes, basta con cumplir uno de estos:

1. **AAA (Ángulo-Ángulo-Ángulo):** Sus tres ángulos correspondientes son iguales. (En la práctica, con dos ángulos basta, ya que el tercero se deduce).
2. **LLL (Lado-Lado-Lado):** Sus tres lados correspondientes son proporcionales.
3. **LAL (Lado-Ángulo-Lado):** Tienen dos lados proporcionales y el ángulo comprendido entre ellos es igual.

---

## 3. Congruencia de Triángulos ($\cong$)

La congruencia es un caso especial de semejanza donde la razón de proporcionalidad es **1**. Es decir, tienen la misma forma y el **mismo tamaño**.

### Criterios de Congruencia

1. **LLL (Lado-Lado-Lado):** Sus tres lados correspondientes son exactamente iguales.
2. **LAL (Lado-Ángulo-Lado):** Tienen dos lados iguales y el ángulo entre ellos es igual.
3. **ALA (Ángulo-Lado-Ángulo):** Tienen dos ángulos iguales y el lado compartido entre ellos es igual.

---

Siguiendo la misma línea clara y directa para tus materiales de la Olimpiada, aquí tienes la sección del **Teorema de Pitágoras**. Este es, probablemente, el resultado más famoso de la geometría plana y la base para resolver una infinidad de problemas métricos.

------

## 4.El Teorema de Pitágoras

Este teorema establece una relación fundamental entre los lados de un **triángulo rectángulo** (aquel que posee un ángulo de 90°).

En todo triángulo rectángulo, el cuadrado de la hipotenusa es igual a la suma de los cuadrados de los catetos. Si denotamos a los catetos como $a$ y $b$, y a la hipotenusa (el lado opuesto al ángulo recto) como $c$, la relación se expresa como:
$$
a^2 + b^2 = c^2
$$




### Elementos clave:

- **Hipotenusa ($c$):** Es siempre el lado más largo del triángulo y se encuentra frente al ángulo de 90°.
- **Catetos ($a, b$):** Son los dos lados que forman el ángulo recto.

------

Aquí están todos los ejercicios **numerados consecutivamente**:

---
Aquí están todos los ejercicios **numerados consecutivamente**:

------

### **1.**

En el triángulo $ \triangle ABC $,
$ \angle CAB + \angle ABC = 110^\circ $, y $ D $ es un punto sobre el segmento $ AB $ tal que $ CD = CB $ y $ \angle DCA = 10^\circ $.

Calcula el valor del ángulo $ \angle CAB $.

------
## Problemas
### **2.**

Encuentra cuánto vale el ángulo $x$ en la siguiente figura.

![image-20260220192839410](/home/moi/.config/Typora/typora-user-images/image-20260220192839410.png)

------

### **3.**

El trapecio isósceles $ ABCD $ es tal que
$ AD = AB = BC = 1 $ y $ DC = 2 $, donde $ AB $ es paralelo a $ DC $.

¿Cuánto mide el ángulo $ \angle CAD $?

![image-20260220192917725](/home/moi/.config/Typora/typora-user-images/image-20260220192917725.png)

------

### **4.**

Sea $ P $ un punto en el interior del rectángulo $ ABCD $.
Si $ PA = 3 $, $ PC = 5 $ y $ PD = 4 $, encuentra el valor de $ PB $.

![image-20260220193120411](/home/moi/.config/Typora/typora-user-images/image-20260220193120411.png)

------

### **5.**

$ K $ es el punto medio del lado $ AD $ del rectángulo $ ABCD $.

Hallar el ángulo entre $ BK $ y la diagonal $ AC $, si sabemos que
$ AD : AB = \sqrt{2} $.

------

### **6.**

Sean $ AB $ y $ CD $ dos cuerdas perpendiculares en una circunferencia de radio $ R $.

Demuestra que:

$$
AC^2 + BD^2 = 4R^2.
$$

------

### **7.**

Determina la altura de un triángulo equilátero de lado $ a $.

------

### **8.**

Determina la longitud de la diagonal de un cuadrado de lado $ a $.

------

