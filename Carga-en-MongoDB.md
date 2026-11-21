El apartado 1 pide cargar la semana en la colección `Milan_CDR_c` de la base de datos `Milan_CDR_db`. Son
**36.362.524 líneas** en siete ficheros diarios.

## De línea a documento

```python
def parse_line(line):
    cellid, ms, country, *activity = line.rstrip("\r\n").split("\t")
    doc = {"cellid": int(cellid), "time": EPOCH + timedelta(milliseconds=int(ms)),
           "countrycode": int(country)}
    doc |= {f: float(v) for f, v in zip(ACTIVITY_FIELDS, activity) if v}
    return doc
```

| Decisión | Por qué |
| --- | --- |
| `time` como **fecha BSON** y no como milisegundos | los operadores de fecha (`$dateTrunc`, `$hour`, `$isoDayOfWeek`) trabajan en la zona horaria **Europe/Rome** |
| Los campos de actividad **vacíos se omiten** | `$sum` ignora los campos ausentes: el resultado es el mismo y la colección ocupa menos |
| Un documento por línea, sin agrupar | es lo que pide el enunciado y conserva el detalle de 10 minutos |

## Carga en paralelo

```mermaid
flowchart LR
    subgraph Procesos["ProcessPoolExecutor · un proceso por fichero"]
        F1["2 dic"] & F2["3 dic"] & F3["4 dic"] & F4["5 dic"] & F5["6 dic"] & F6["7 dic"] & F7["8 dic"]
    end
    F1 & F2 & F3 & F4 & F5 & F6 & F7 -- "insert_many(ordered=False)<br/>lotes de 20 000" --> M[("Milan_CDR_c")]
    M --> I["Índices al final<br/>(cellid, time) · countrycode"]
```

- **Un proceso por fichero** (siete en paralelo): el parseo de texto en Python es el cuello de botella, y varios
  procesos aprovechan todos los núcleos mientras MongoDB absorbe las inserciones concurrentes.
- **Lotes de 20 000 documentos** con `insert_many(ordered=False)`, la forma más eficiente de carga masiva con PyMongo.
- **Índices al final**: mantenerlos durante la carga la ralentizaría.

| Resultado | Valor |
| --- | ---: |
| Documentos | 36.362.524 |
| Tiempo de carga | **≈ 95 s** |
| Índices | `cellid_time` (cellid, time) y `countrycode` |

> [!TIP]
> En `mongosh` se comprueba con `db.Milan_CDR_c.countDocuments()` y con `db.Milan_CDR_c.findOne()`, que muestra
> `time` como `ISODate`.

## Uso

```bash
uv run milan-cdr download --email tu@correo.es   # Harvard Dataverse (guestbook + URL firmada)
uv run milan-cdr load                            # carga y crea los índices
```

Código: [`parsing.py`](https://github.com/Pablo-Caballero-Maria/milan-cdr/blob/main/src/milan_cdr/parsing.py) · [`loader.py`](https://github.com/Pablo-Caballero-Maria/milan-cdr/blob/main/src/milan_cdr/loader.py) ·
[`dataverse.py`](https://github.com/Pablo-Caballero-Maria/milan-cdr/blob/main/src/milan_cdr/dataverse.py).
