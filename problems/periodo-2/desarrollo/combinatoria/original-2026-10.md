## Problema

En la figura se muestran $7$ puntos: los $6$ vértices de un hexágono regular y su centro. ¿Cuántos triángulos se pueden formar eligiendo $3$ de esos puntos como vértices?

![Figura: hexágono regular con centro](figures/original-2026-10.png)

```latex
\begin{tikzpicture}[scale=1.2]
  % Vértices del hexágono regular (vértice superior a 90°)
  \foreach \a in {90, 150, 210, 270, 330, 30} {
    \fill (\a:1.8cm) circle (3.5pt);
  }
  % Centro
  \fill (0,0) circle (3.5pt);
\end{tikzpicture}
```

**Período:** Período 2 (ONMAPS+Femenil)  
**Competencia:** OMM Femenil  
**Etapa:** Nacional  
**Año:** 2026  
**Dificultad:** 5  
**Experiencia:** Desarrollo  
**Tema:** Combinatoria  
**Técnicas:** Combinaciones $\binom{n}{3}$, exclusión de puntos colineales, configuraciones de hexágono regular
