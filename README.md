# Material para Olimpiadas Matemáticas

Repositorio de problemas, soluciones y material teórico para olimpiadas de matemáticas mexicanas e internacionales. Organizado por período de entrenamiento, nivel de experiencia y tema.

## Estructura

```
problems/               # Banco de problemas
  periodo-1/            # OMMEB + OMM (entrenamiento simultáneo)
    iniciacion/         # 1er año — aritmetica/ algebra/ geometria/ combinatoria/
    desarrollo/         # 2do–3er año — + teoria-de-numeros/
    competencia/        # 3+ años — algebra/ geometria/ teoria-de-numeros/ combinatoria/
  periodo-2/            # ONMAPS + OMM Femenil (entrenamiento simultáneo)
    iniciacion/ desarrollo/ competencia/   # misma estructura que periodo-1
  internacional/        # Preselección IMO / IMO — algebra/ geometria/ teoria-de-numeros/ combinatoria/
solutions/              # Espejo exacto de problems/
teoria/                 # Temarios y material teórico por materia
  algebra/ geometria/ teoria-de-numeros/ combinatoria/
guides/                 # Guías de estudio por período y nivel
.github/agents/         # Instrucciones de los agentes de Copilot
```

## Períodos y Competencias

| Período | Competencias | Etapas | Dificultad |
|---|---|---|---|
| **Período 1** | OMMEB + OMM | Municipal → Estatal → Regional → Nacional | 1–3 |
| **Período 2** | ONMAPS + OMM Femenil | Municipal → Estatal → Nacional | 4–6 |
| **Internacional** | IMO | Internacional | 7 |

> El grado escolar no determina el nivel. Un estudiante de 1er año en OMM es Iniciación aunque esté en bachillerato.

## Niveles de Experiencia

| Nivel | Descripción | Etapa típica |
|---|---|---|
| **Iniciación** | Primer año en la competencia | Municipal / primer examen |
| **Desarrollo** | 2do–3er año, consolida técnicas | Estatal |
| **Competencia** | 3+ años, apunta al nacional | Nacional / Regional |

## Temas por Nivel

| Nivel | Aritmética | Álgebra | Geometría | Combinatoria | TN |
|---|---|---|---|---|---|
| **Iniciación** | ✓ | ✓ | ✓ | ✓ | — |
| **Desarrollo** | ✓ | ✓ | ✓ | ✓ | intro |
| **Competencia** | — | ✓ | ✓ | ✓ | ✓ |
| **Internacional** | — | ✓ | ✓ | ✓ | ✓ |

> Los temas de la carpeta `aritmetica/` en Iniciación/Desarrollo incluyen: operaciones, fracciones, proporciones, divisibilidad elemental, MCD/MCM, paridad y word problems (velocidad, trabajo, mezclas). La teoría correspondiente vive en `teoria/algebra/` (§5 Razones) y `teoria/teoria-de-numeros/` (Iniciación).

## Nomenclatura de Archivos

```
<fuente>-<etapa>-<año>-<número>.md   →   omm-nacional-2023-03.md
original-<año>-<número>.md           →   original-2024-01.md
```

| Campo | Valores |
|---|---|
| `fuente` | `ommeb` · `omm` · `onmaps` · `femenil` · `imo` · `original` |
| `etapa` | `municipal` · `estatal` · `regional` · `nacional` · `internacional` |

## Material Teórico (`teoria/`)

Cada materia tiene un `temario.md` con cuatro niveles: **Iniciación → Desarrollo → Competencia → Internacional**. Los archivos de desarrollo teórico siguen la convención `<tema>-<nivel>.md` (p. ej. `desigualdades-desarrollo.md`). Las plantillas de estos archivos están en `.github/agents/training-curator.md`.

## Agentes

| Agente | Archivo | Responsabilidad |
|---|---|---|
| `problem-analyzer` | `.github/agents/problem-analyzer.md` | Ingresa problemas externos, los traduce y clasifica |
| `problem-generator` | `.github/agents/problem-generator.md` | Crea problemas originales y soluciones completas |
| `training-curator` | `.github/agents/training-curator.md` | Construye material teórico y guías de entrenamiento |

Todo el contenido usa Markdown con LaTeX — `$...$` en línea, `$$...$$` en bloque.
