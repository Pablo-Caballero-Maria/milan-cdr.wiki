Todas las tablas están en [`results/informe.md`](https://github.com/Pablo-Caballero-Maria/milan-cdr/blob/main/results/informe.md) y en la [memoria](https://github.com/Pablo-Caballero-Maria/milan-cdr/blob/main/memoria/memoria.pdf); las
figuras interactivas, en [`results/figuras/`](https://github.com/Pablo-Caballero-Maria/milan-cdr/tree/main/results/figuras).

## ¿Con quién habla Milán?

Qué país extranjero encabeza la lista depende de qué se cuente:

| País | SMS + llamadas | Internet | Total |
| --- | ---: | ---: | ---: |
| 🇫🇷 Francia | 220.572 | 253.595 | **474.168** |
| 🇬🇧 Reino Unido | 248.574 | 192.967 | 441.540 |
| 🇩🇪 Alemania | 131.212 | **306.345** | 437.557 |
| 🇨🇭 Suiza | 224.736 | 109.119 | 333.856 |
| 🇪🇬 Egipto | **264.659** | 2.176 | 266.835 |

- **Francia** lidera la actividad total, sobre todo por internet: según la documentación del conjunto de datos, ese
  tráfico procede de tarjetas SIM extranjeras, así que son visitantes en *roaming*.
- **Egipto** lidera la comunicación entre personas: el 85 % de su actividad son llamadas salientes y casi no hay
  internet, es decir, gente que vive en Milán y llama a casa. Bangladés, Ucrania, Filipinas, Sri Lanka y Senegal
  siguen el mismo patrón.

## Las celdas más activas

| Campo | Celda líder | Valor |
| --- | ---: | ---: |
| SMS recibidos | 5059 | 150.247 |
| SMS enviados | **4756** | 112.923 |
| Llamadas recibidas | 5059 | 91.964 |
| Llamadas realizadas | 5059 | 113.138 |
| Internet | 5161 | 1.622.999 |
| **Total** | **5161** | **1.979.973** |
| Con el extranjero | 5161 | 44.329 |

La **5161** toca en diagonal la celda del Duomo (5060), y la 5061 y la 5059 son sus vecinas al este y al oeste. La
excepción es la **4756**, donde los SMS enviados triplican a los recibidos cuando en el conjunto de la ciudad se
reciben casi el doble de los que se envían: apunta a algún emisor masivo.

![Volumen de las celdas](https://raw.githubusercontent.com/Pablo-Caballero-Maria/milan-cdr/main/results/figuras/volumen_celdas.png)

## Ocho barrios, ocho ritmos

| Celda | Zona | × celda media | Pico laborable | Fin de semana / laborables | Extranjero |
| ---: | --- | ---: | :---: | ---: | ---: |
| 4259 | Bocconi | 4,83 | 12 h | 0,41 | 0,49 % |
| 4456 | Navigli | 10,45 | 20 h | 0,94 | 0,48 % |
| 5060 | Duomo | 9,65 | 13 h | 0,96 | 1,77 % |
| 4990 | Linate | 2,23 | 16 h | 0,52 | **4,33 %** |
| 5048 | Residencial céntrico | 6,51 | 18 h | 0,87 | 0,56 % |
| 945 | Residencial aislado | 0,36 | 18 h | 0,90 | 0,25 % |
| 2436 | Área industrial | 0,61 | 17 h | 0,77 | 0,53 % |
| 1419 | Terreno agrícola | 0,09 | 16 h | 0,78 | 0,65 % |

- **Bocconi** sigue la semana académica: un pico a mediodía como un horario de clases, un 87 % de internet, y el fin
  de semana cae al 41 % de un día laborable.
- **Navigli** es la única celda cuyo pico laborable es de noche (20 h), con un 22 % de su actividad diaria entre las
  20 h y la medianoche, frente al 17 % de la ciudad.
- **El Duomo** es diurno e internacional (1,77 % de tráfico extranjero, encabezado por Reino Unido, Estados Unidos y
  Francia); el sábado 7, Sant'Ambrogio, tuvo más actividad que cualquier día laborable.
- **Linate** vive al ritmo de los vuelos: casi en silencio de medianoche a las 5 h, un salto a las 6 h, la mayor
  relación pico/valle del grupo (22,8) y el mayor tráfico extranjero (4,3 %, casi siete veces el de la ciudad).

<p align="center">
  <img src="https://raw.githubusercontent.com/Pablo-Caballero-Maria/milan-cdr/main/results/figuras/perfiles_horarios.png" alt="Perfiles horarios de las ocho celdas" width="49%">
  <img src="https://raw.githubusercontent.com/Pablo-Caballero-Maria/milan-cdr/main/results/figuras/mapa_calor_diario.png" alt="Actividad diaria de cada celda respecto a su media laborable" width="49%">
</p>

<details>
<summary><b>Más figuras</b></summary>

![Serie horaria de la ciudad](https://raw.githubusercontent.com/Pablo-Caballero-Maria/milan-cdr/main/results/figuras/serie_ciudad.png)
![Series semanales de las ocho celdas](https://raw.githubusercontent.com/Pablo-Caballero-Maria/milan-cdr/main/results/figuras/series_semanales.png)
![Mezcla de actividad por celda](https://raw.githubusercontent.com/Pablo-Caballero-Maria/milan-cdr/main/results/figuras/mezcla_actividad.png)

</details>
