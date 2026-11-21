Telecom Italia publicó para su *Big Data Challenge* la actividad de su red móvil en Milán y en la provincia de
Trento. Este trabajo usa el conjunto **«Telecommunications - SMS, Call, Internet - MI»** de Harvard Dataverse
([doi:10.7910/DVN/EGZHFV](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/EGZHFV)), que
cubre del 1 de noviembre de 2013 al 1 de enero de 2014.

## La cuadrícula

Como los datos proceden de antenas con coberturas irregulares, se reparten en una **cuadrícula de 100 × 100 celdas**
de unos 235 × 235 m. Cada celda tiene un \`cellid\` de 1 a 10.000; su fila y columna son \`(cellid − 1) // 100\` y
\`(cellid − 1) % 100\`.

## Un registro

Cada línea de los ficheros \`.txt\` diarios, separada por tabuladores:

| Campo | Significado |
| --- | --- |
| \`cellid\` | celda de la cuadrícula |
| \`time\` | inicio del intervalo de **10 minutos**, en milisegundos desde 1970 (UTC) |
| \`countrycode\` | prefijo telefónico del otro extremo (39 = Italia; 0 = desconocido) |
| \`smsin\` · \`smsout\` | SMS recibidos y enviados |
| \`callin\` · \`callout\` | llamadas recibidas y realizadas |
| \`internet\` | conexiones a internet (sin otro extremo: según la documentación, por la nacionalidad de la SIM) |

> [!NOTE]
> Los valores **no son recuentos**: tras la anonimización de Telecom Italia son proporcionales al número de eventos,
> pero solo tienen sentido comparados entre sí. Muchos países pequeños suman exactamente 3,14, 6,28 o 9,42: un evento
> parece pesar alrededor de π.

Los campos vacíos significan que no hubo actividad de ese tipo en ese intervalo.

## La semana elegida

\`\`\`mermaid
gantt
    title Semana analizada
    dateFormat YYYY-MM-DD
    axisFormat %a %d
    section Laborables
    Lunes a viernes            :2013-12-02, 5d
    section Fin de semana especial
    Sant'Ambrogio (patrón de Milán) :crit, 2013-12-07, 1d
    Inmaculada (fiesta nacional)    :crit, 2013-12-08, 1d
\`\`\`

**Lunes 2 a domingo 8 de diciembre de 2013**: una semana laborable normal seguida de un fin de semana con dos
festivos, lo que hace muy visibles las diferencias entre barrios de trabajo, de estudio, de ocio y residenciales.

## Licencia

Datos bajo [ODbL 1.0](http://opendatacommons.org/licenses/odbl/1-0/), "from BigDataChallenge contest" (Telecom
Italia). Los ficheros originales no se incluyen en el repositorio: \`milan-cdr download\` los descarga (Dataverse pide
un email en su formulario de *guestbook*).
