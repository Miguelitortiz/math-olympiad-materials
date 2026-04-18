## Problema

Calcula la suma de los ángulos internos en los vértices $A$, $B$, $C$, $D$ y $E$ de la estrella de cinco puntas mostrada en la figura.

![estrella de cinco puntas con vértices $A$, $B$, $C$, $D$, $E$](figures/sesion4-estrella.png)

```latex
\begin{tikzpicture}[scale=1.5]
  \foreach \i/\n in {90/C, 162/B, 234/A, 306/E, 18/D} {
    \coordinate (\n) at (\i:1.5cm);
  }
  \draw (C)--(A)--(D)--(B)--(E)--cycle;
  \foreach \n in {A,B,C,D,E} { \fill (\n) circle (1.5pt); }
  \node[above] at (C) {$C$};
  \node[left] at (B) {$B$};
  \node[below left] at (A) {$A$};
  \node[below right] at (E) {$E$};
  \node[right] at (D) {$D$};
\end{tikzpicture}
```

**Período:** Período 1 (OMMEB+OMM)
**Competencia:** OMMEB
**Etapa:** Municipal
**Año:** 2025
**Dificultad:** 1
**Experiencia:** Iniciación
**Tema:** Geometría
**Técnicas:** Ángulos en triángulos, ángulos exteriores, propiedades de pentagramas
