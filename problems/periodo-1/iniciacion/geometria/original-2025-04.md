## Problema

En la figura, $\triangle ABC$ y $\triangle CDE$ son dos triángulos equiláteros congruentes. Si $\angle ACD = 80^\circ$, ¿cuánto mide $\angle ABD$?

![dos triángulos equiláteros compartiendo vértice $C$](figures/sesion4-triangulos.png)

```latex
\begin{tikzpicture}[scale=1.2]
  \coordinate (B) at (0,0);
  \coordinate (C) at (2.5,0);
  \coordinate (A) at (1.25,2.17);
  \coordinate (D) at (4.25,1.5);
  \coordinate (E) at (3.5,-0.5);
  \draw (A)--(B)--(C)--cycle;
  \draw (C)--(D)--(E)--cycle;
  \draw[dashed] (A)--(D) (B)--(D);
  \node[above] at (A) {$A$}; \node[left] at (B) {$B$}; \node[below] at (C) {$C$};
  \node[right] at (D) {$D$}; \node[right] at (E) {$E$};
  \node at (2.2,0.4) {$80^\circ$};
  \node at (0.9,0.3) {$x$};
\end{tikzpicture}
```

**Período:** Período 1 (OMMEB+OMM)
**Competencia:** OMMEB
**Etapa:** Municipal
**Año:** 2025
**Dificultad:** 1
**Experiencia:** Iniciación
**Tema:** Geometría
**Técnicas:** Triángulos equiláteros, ángulos en triángulos, suma de ángulos
