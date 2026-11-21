<details>
<summary><b>¿Por qué la descarga pide un email?</b></summary>

Harvard Dataverse obliga a rellenar un formulario (*guestbook*) antes de dar la URL firmada de cada fichero.
`milan-cdr download --email …` lo hace por ti; el email solo se envía a Dataverse.

</details>

<details>
<summary><b>¿Puedo analizar otra semana?</b></summary>

Sí: `MILAN_CDR_WEEK_START` cambia el lunes de inicio (los datos van del 1 de noviembre de 2013 al 1 de enero de 2014).
Las cifras de la memoria y de `results/` son de la semana del 2 al 8 de diciembre.

</details>

<details>
<summary><b>¿Qué significan los valores de actividad?</b></summary>

No son recuentos: tras la anonimización son proporcionales al número de eventos y solo tienen sentido comparados
entre sí. Un evento parece pesar alrededor de π.

</details>

<details>
<summary><b>¿Por qué MongoDB ≥ 7.0?</b></summary>

Los apartados usan `$median`, `$topN`, `$dateTrunc` y `$setWindowFields`. Está probado con MongoDB 8.3, y la CI usa la
imagen `mongo:8`.

</details>

<details>
<summary><b>Los tests de integración se saltan</b></summary>

Necesitan un servidor MongoDB en `localhost:27017` (o en `MILAN_CDR_TEST_URI`). Sin él, pytest los marca como
*skipped* y ejecuta el resto.

</details>

<details>
<summary><b>Exportar las figuras falla</b></summary>

Kaleido necesita Chrome o Chromium. Si no hay ninguno, `uv run plotly_get_chrome` descarga uno.

</details>
