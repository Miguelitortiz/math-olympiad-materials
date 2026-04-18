# Instrucciones Personalizadas de GitHub Copilot

## Descripción del Proyecto
Este repositorio contiene material para olimpiadas de matemáticas: problemas, soluciones y guías de estudio organizados por tema y dificultad. Cubre contenido desde primaria hasta bachillerato, con niveles desde OMMEB hasta IMO.

## Sistema Multi-Agente

Este repositorio usa tres agentes especializados. Delega las tareas según corresponda:

| Agente | Archivo | Responsabilidad |
|---|---|---|
| `problem-analyzer` | `.github/agents/problem-analyzer.md` | Ingresar problemas de fuentes externas, traducirlos, clasificarlos y almacenarlos |
| `problem-generator` | `.github/agents/problem-generator.md` | Crear problemas originales y redactar soluciones completas |
| `training-curator` | `.github/agents/training-curator.md` | Analizar el banco de problemas y construir material teórico y guías de entrenamiento progresivas |

## Reglas de Idioma
- **Todo** el contenido del repositorio debe redactarse en **español** — sin excepciones.
- Las expresiones matemáticas siempre deben usar LaTeX, independientemente del contexto.

## Comportamiento de los Agentes
- Priorizar la precisión y el rigor matemático al generar o revisar contenido.
- **Siempre usar LaTeX** para toda notación matemática en problemas y soluciones — ningún número, variable o fórmula en texto plano.
- Al crear problemas, asegurarse de que sean apropiados para el nivel de competencia objetivo.
- Las soluciones deben ser claras, paso a paso y rigurosamente justificadas, con cada expresión matemática en LaTeX.
- Organizar el material por nivel escolar (Primaria, Secundaria, Bachillerato) y tema.

## Requisitos de LaTeX
- **Todos** los números, variables, expresiones, ecuaciones y fórmulas deben escribirse en LaTeX — nunca como texto plano.
- Usar `$...$` para matemática en línea (p. ej., `$x^2 + y^2 = z^2$`).
- Usar `$$...$$` para ecuaciones en bloque (p. ej., ecuaciones aisladas, demostraciones alineadas).
- Usar `\begin{align*} ... \end{align*}` para derivaciones o demostraciones de varios pasos.
- Usar `\frac{}{}` para fracciones, `\binom{}{}` para coeficientes binomiales, `\sum`, `\prod`, `\int` para sumatorias, productos e integrales.
- Usar `\mathbb{Z}`, `\mathbb{Q}`, `\mathbb{R}`, `\mathbb{N}` para conjuntos numéricos.
- Usar `\mid` para divisibilidad (p. ej., `$a \mid b$`), `\equiv` para congruencias (p. ej., `$a \equiv b \pmod{n}$`).
- Usar `\angle`, `\triangle`, `\overline{}`, `\overrightarrow{}` para notación geométrica.
- Alinear los pasos de la solución con `\begin{align*}` para mejorar la legibilidad.

### Plantilla de Problema
Todo archivo de problema debe seguir esta estructura:

```markdown
## Problema

<Enunciado en español con toda la notación matemática en LaTeX>

**Período:** <Período 1 (OMMEB+OMM) | Período 2 (ONMAPS+Femenil) | Internacional>  
**Competencia:** <OMMEB | ONMAPS | OMM | OMM Femenil | IMO | Original>  
**Etapa:** <Municipal | Estatal | Regional | Nacional | Internacional>  
**Año:** <XXXX>  
**Dificultad:** <1–7>  
**Experiencia:** <Iniciación | Desarrollo | Competencia>  
**Tema:** <Aritmética | Álgebra | Geometría | Teoría de Números | Combinatoria>  
**Técnicas:** <Lista de técnicas relevantes>  
```

### Plantilla de Solución
Todo archivo de solución debe seguir esta estructura:

```markdown
## Solución

**Problema:** <Replanteamiento breve del problema en español con LaTeX>

### Enfoque
<Descripción concisa de la estrategia a seguir>

### Demostración / Desarrollo

$$
<Ecuación principal o clave>
$$

<Desarrollo paso a paso con toda la matemática en LaTeX>

### Conclusión

Por lo tanto, $<respuesta o resultado final>$. $\blacksquare$
```

## Estructura de Archivos

```
problems/
  periodo-1/              # OMMEB + OMM (entrenamiento simultáneo)
    iniciacion/           # 1er año en la competencia
      aritmetica/         # Problemas de aritmética elemental y word problems
      algebra/
      geometria/
      combinatoria/
    desarrollo/           # 2do–3er año
      aritmetica/ algebra/ geometria/ combinatoria/ teoria-de-numeros/
    competencia/          # 3+ años, nivel nacional
      algebra/ geometria/ teoria-de-numeros/ combinatoria/
  periodo-2/              # ONMAPS + OMM Femenil (entrenamiento simultáneo)
    iniciacion/ desarrollo/ competencia/   # misma estructura que periodo-1
  internacional/          # Preselección IMO / IMO
    algebra/ geometria/ teoria-de-numeros/ combinatoria/
solutions/               # Espejo exacto de problems/
teoria/                  # Material teórico por materia (4 materias)
  algebra/ geometria/ teoria-de-numeros/ combinatoria/
guides/                  # Guías de estudio por período y nivel de experiencia
.github/agents/          # Instrucciones de los agentes
```

## Nomenclatura de Archivos

### Problemas de competencia (fuente externa)
```
<fuente>-<etapa>-<año>-<número>.md
```
- `fuente`: `ommeb`, `onmaps`, `omm`, `femenil`, `imo`
- `etapa`: `municipal`, `estatal`, `regional`, `nacional`, `internacional`
- Ejemplos: `omm-nacional-2023-03.md`, `ommeb-estatal-2022-05.md`

### Problemas generados por agente
```
original-<año>-<número>.md
```
- Ejemplo: `original-2024-01.md`

## Escala de Dificultad (1–7)

Cada nivel combina un **período de entrenamiento** con un **nivel de experiencia**:

| Nivel | Período | Experiencia | Etapa típica |
|---|---|---|---|
| 1 | Período 1 (OMMEB+OMM) | Iniciación | Municipal básico |
| 2 | Período 1 (OMMEB+OMM) | Desarrollo | Estatal |
| 3 | Período 1 (OMMEB+OMM) | Competencia | Nacional |
| 4 | Período 2 (ONMAPS+Femenil) | Iniciación | Primer examen |
| 5 | Período 2 (ONMAPS+Femenil) | Desarrollo | Estatal |
| 6 | Período 2 (ONMAPS+Femenil) | Competencia | Nacional |
| 7 | Internacional | — | Preselección IMO / IMO |

## Tono y Estilo
- Ser conciso y preciso.
- Evitar lenguaje informal en los enunciados de problemas.
- Preferir soluciones elegantes sobre enfoques de fuerza bruta.
- Todo el contenido del repositorio debe redactarse en **español**.
