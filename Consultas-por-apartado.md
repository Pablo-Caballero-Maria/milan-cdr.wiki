Todos los pipelines son **funciones puras** en [`pipelines.py`](https://github.com/Pablo-Caballero-Maria/milan-cdr/blob/main/src/milan_cdr/pipelines.py) que devuelven listas
de diccionarios con la misma sintaxis que `mongosh`, así que los de la memoria se ejecutan tal cual en la *shell* de
MongoDB. Se necesita MongoDB ≥ 7.0 por `$median`, `$topN`, `$dateTrunc` y `$setWindowFields`.

```bash
uv run milan-cdr run 2      # un apartado
uv run milan-cdr report     # todos: results/ en JSON, Markdown y figuras
```

## Apartados 2 y 3 · Países

Agrupar por `countrycode` da **305 códigos**, que la biblioteca `phonenumbers` y los nombres de CLDR convierten en
**218 países** (algunos códigos añaden dígitos de área al prefijo +1, como 1416 para Canadá). El apartado 3 repite el
*ranking* sin Italia (39) ni el código desconocido (0), por actividad total y por SMS + llamadas.

```javascript
db.Milan_CDR_c.aggregate([
  {$match: {countrycode: {$nin: [0, 39]}}},
  {$group: {_id: "$countrycode", smsin: {$sum: "$smsin"}, smsout: {$sum: "$smsout"},
            callin: {$sum: "$callin"}, callout: {$sum: "$callout"}, internet: {$sum: "$internet"}}},
  {$addFields: {total: {$add: ["$smsin", "$smsout", "$callin", "$callout", "$internet"]}}},
  {$sort: {total: -1}}, {$limit: 10}
])
```

## Apartado 4 · Celdas con más actividad con el extranjero

El mismo *ranking*, agrupado por `cellid` tras quedarse con los países extranjeros. Las diez primeras están juntas en
el centro histórico.

## Apartado 5 · La celda con más actividad de cada tipo

En lugar de seis consultas, **un solo `$group` por celda** alimenta un **`$facet`** que ordena en paralelo las 9.998
celdas por cada campo:

```javascript
db.Milan_CDR_c.aggregate([
  {$group: {_id: "$cellid", smsin: {$sum: "$smsin"}, /* … */ internet: {$sum: "$internet"}}},
  {$addFields: {total: {$add: ["$smsin", "$smsout", "$callin", "$callout", "$internet"]}}},
  {$facet: {
    smsin: [{$sort: {smsin: -1}}, {$limit: 5}],
    smsout: [{$sort: {smsout: -1}}, {$limit: 5}]
    // … y lo mismo para callin, callout, internet y total
  }}
], {allowDiskUse: true})
```

## Apartados 6 y 7 · Colecciones derivadas

| Colección | Pipeline | Documentos | Tiempo |
| --- | --- | ---: | ---: |
| `Milan_CDR_celdas` | `$group` por celda + sumas, registros, número de países, actividad extranjera, fila y columna + `$out` | 9.998 | ≈ 24 s |
| `Milan_CDR_celda_hora` | `$group` por celda y **`$dateTrunc` a la hora en Europe/Rome** + fecha, día ISO y hora del día + `$out` | 1.679.556 | ≈ 33 s |

Faltan las celdas 5239 y 5339, que no aparecen en toda la semana; y la segunda colección tiene 108 documentos menos que
el máximo teórico de 9.998 × 168.

## Apartado 8 · Ocho celdas

Sobre las colecciones derivadas, que hacen el resto instantáneo ([`study.py`](https://github.com/Pablo-Caballero-Maria/milan-cdr/blob/main/src/milan_cdr/study.py)):

| Métrica | Técnica |
| --- | --- |
| Volumen y puesto en el *ranking* | `$setWindowFields` con `$rank` |
| Comparación con la ciudad | media y `$median` de cada métrica por celda |
| Mezcla de SMS, llamadas e internet y peso del extranjero | sumas por tipo |
| Tres países extranjeros principales | `$topN` |
| Perfil horario medio, laborables frente a fin de semana | `$group` por hora del día y tipo de día |
| Fin de semana / laborables, pico / valle, actividad nocturna | métricas sobre los perfiles |

| Celda | Zona |
| ---: | --- |
| 4259 | Universidad Bocconi |
| 4456 | Navigli (ocio nocturno) |
| 5060 | Duomo |
| 1419 | Terreno agrícola |
| 2436 | Área industrial |
| 4990 | Aeropuerto de Linate |
| 945 | Residencial aislado |
| 5048 | Residencial céntrico |

Los resultados están en [Resultados](Resultados).
