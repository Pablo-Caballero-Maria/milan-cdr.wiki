## Entorno

```bash
git clone https://github.com/Pablo-Caballero-Maria/milan-cdr.git
cd milan-cdr
uv sync                     # Python 3.14 y las dependencias (uv.lock)
```

Hace falta un MongoDB ≥ 7.0 en `localhost:27017` para cargar los datos y para los tests de integración, y Chrome o
Chromium para exportar las figuras a PNG (`uv run plotly_get_chrome` descarga uno).

## Comprobaciones

| Orden | Qué hace |
| --- | --- |
| `uv run ruff check .` · `uv run ruff format --check .` | lint y formato (reglas E, W, F, I, B, UP, SIM, C4, PT, RUF, N, D, PL, PTH, RET, ARG, TC, PERF y ANN: todas las firmas anotadas, tests incluidos) |
| `uv run ty check` | tipos con ty 1.1 y el perfil común a los proyectos con Python: reglas de serie más `missing-type-argument`, `possibly-missing-*`, `possibly-unresolved-reference` y `disjoint-cast`, avisos como errores (el paquete incluye `py.typed`) |
| `uv run pytest` | 87 tests y los *doctests* de `src/` |
| `uv run pytest --cov` | con cobertura de ramas |
| `uv run pytest -m "not mongo"` | solo los que no necesitan MongoDB |
| `uv build` | wheel y sdist en `dist/` |

## Los tests

| Fichero | Qué comprueba |
| --- | --- |
| `test_parsing.py` | línea → documento, fechas y campos vacíos |
| `test_pipelines.py` | la forma de cada pipeline |
| `test_documents.py` | el esquema tipado: los campos de cada documento y que cada etapa sea un solo operador conocido |
| `test_integration.py` | **contra MongoDB**: carga una semana sintética con el *loader* real, ejecuta cada pipeline y compara con la misma agregación hecha en Python; genera el informe y las 7 figuras |
| `test_countries.py` | prefijos → países |
| `test_dataverse.py` | descarga desde Dataverse (sin red) |
| `test_cli.py` | la CLI |
| `test_config.py` · `test_report_format.py` · `test_study_metrics.py` | configuración, formato del informe y métricas del apartado 8 |

La semana sintética ([`tests/synthetic.py`](https://github.com/Pablo-Caballero-Maria/milan-cdr/blob/main/tests/synthetic.py)) tiene 1.008 intervalos para tres celdas y cuatro
códigos de país, con valores deterministas que siguen un patrón diario y semanal. Los tests de integración usan una base
de datos temporal que se borra al terminar; `MILAN_CDR_TEST_URI` permite apuntar a otro servidor.

## Integración continua

```mermaid
flowchart LR
    P(["push / PR"]) --> L["Lint, formato y tipos"]
    P --> T["Tests y cobertura<br/>servicio mongo:8"]
    P --> B["uv build<br/>+ milan-cdr --help"]
    P --> C["CodeQL"]
    L & T & B --> I["Insignia de cobertura"]
```

[`ci.yml`](https://github.com/Pablo-Caballero-Maria/milan-cdr/blob/main/.github/workflows/ci.yml) deja en cada ejecución un resumen de la cobertura y los informes como
artefactos; [`codeql.yml`](https://github.com/Pablo-Caballero-Maria/milan-cdr/blob/main/.github/workflows/codeql.yml) analiza el código Python y los *workflows*; Dependabot
propone las actualizaciones de uv y de las Actions.

## Versiones

[Versionado semántico](https://semver.org/lang/es/) y [registro de cambios](https://github.com/Pablo-Caballero-Maria/milan-cdr/blob/main/CHANGELOG.md). Para publicar: mover
*Sin publicar* a una versión nueva, subir la versión en `pyproject.toml` y `CITATION.cff` (y `uv lock`), etiquetar
(`git tag -a vX.Y.Z`) y crear la *release*.

## Consultas tipadas

Cada colección se usa como un `Collection[...]` de PyMongo con el `TypedDict` de su documento
([`documents.py`](https://github.com/Pablo-Caballero-Maria/milan-cdr/blob/main/src/milan_cdr/documents.py)):
`CDRDocument` (los campos de actividad, opcionales), `CellDocument` y `CellHourDocument` (las colecciones de los
apartados 6 y 7). Cada etapa de un pipeline es un `TypedDict` de su operador (`Match`, `Group`, `Facet`, `Out`…,
en [`pipelines.py`](https://github.com/Pablo-Caballero-Maria/milan-cdr/blob/main/src/milan_cdr/pipelines.py)).
`ty` comprueba así los documentos que se insertan, los campos que se leen de los resultados y que ninguna etapa lleve
un operador mal escrito; los pipelines siguen siendo los mismos diccionarios que en `mongosh` y en la memoria
(versión 1.1.0).
