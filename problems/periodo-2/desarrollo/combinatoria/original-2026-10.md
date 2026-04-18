## Problema

En la figura se muestran $7$ puntos: los $6$ vértices de un hexágono regular y su centro. ¿Cuántos triángulos se pueden formar eligiendo $3$ de esos puntos como vértices?

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" width="200" height="200" viewBox="0 0 200 200">
  <!-- Lados del hexágono -->
  <polygon points="100,20 31,60 31,140 100,180 169,140 169,60"
           fill="none" stroke="#333" stroke-width="1.5"/>
  <!-- Diagonales al centro (opcionales, para referencia visual) -->
  <!-- Vértices del hexágono -->
  <circle cx="100" cy="20"  r="5" fill="#222"/>
  <circle cx="31"  cy="60"  r="5" fill="#222"/>
  <circle cx="31"  cy="140" r="5" fill="#222"/>
  <circle cx="100" cy="180" r="5" fill="#222"/>
  <circle cx="169" cy="140" r="5" fill="#222"/>
  <circle cx="169" cy="60"  r="5" fill="#222"/>
  <!-- Centro -->
  <circle cx="100" cy="100" r="5" fill="#222"/>
</svg>
</div>

**Período:** Período 2 (ONMAPS+Femenil)  
**Competencia:** OMM Femenil  
**Etapa:** Nacional  
**Año:** 2026  
**Dificultad:** 5  
**Experiencia:** Desarrollo  
**Tema:** Combinatoria  
**Técnicas:** Combinaciones $\binom{n}{3}$, exclusión de puntos colineales, configuraciones de hexágono regular
