<p align="center">
  <a href="https://github.com/Pablo-Caballero-Maria/milan-cdr/actions/workflows/ci.yml"><img src="https://github.com/Pablo-Caballero-Maria/milan-cdr/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/Pablo-Caballero-Maria/milan-cdr/releases"><img src="https://img.shields.io/github/v/release/Pablo-Caballero-Maria/milan-cdr?label=versi%C3%B3n" alt="Versión"></a>
  <a href="https://github.com/Pablo-Caballero-Maria/milan-cdr/blob/main/memoria/memoria.pdf"><img src="https://img.shields.io/badge/memoria-PDF-2160c4" alt="Memoria"></a>
  <a href="https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/EGZHFV"><img src="https://img.shields.io/badge/datos-doi%3A10.7910%2FDVN%2FEGZHFV-blue" alt="DOI del dataset"></a>
</p>

Bienvenido a la wiki de **milan-cdr** 📶: la carga en MongoDB de una semana de actividad de la red móvil de Milán
(36,4 millones de registros de Telecom Italia) y su análisis con pipelines de agregación. El
[README](https://github.com/Pablo-Caballero-Maria/milan-cdr#readme) explica cómo usarlo; aquí está el porqué de cada
decisión y lo que dicen los datos.

![Actividad total por celda](https://raw.githubusercontent.com/Pablo-Caballero-Maria/milan-cdr/main/results/figuras/mapa_celdas.png)

## Páginas

| | Página | De qué trata |
| :---: | --- | --- |
| 🗺️ | [El conjunto de datos](El-conjunto-de-datos) | qué mide cada campo, la cuadrícula, la anonimización y la semana elegida |
| ⚡ | [Carga en MongoDB](Carga-en-MongoDB) | parseo, carga en paralelo, índices y tiempos |
| 🔎 | [Consultas por apartado](Consultas-por-apartado) | los pipelines de los apartados 2 a 8 |
| 📊 | [Resultados](Resultados) | países, celdas y los ocho barrios |
| 🛠️ | [Desarrollo y pruebas](Desarrollo-y-pruebas) | entorno, tests, cobertura, CI y versiones |
| ❓ | [Preguntas frecuentes](Preguntas-frecuentes) | dudas habituales |

## En cifras

| | |
| --- | --- |
| Semana | lunes 2 – domingo 8 de diciembre de 2013 |
| Registros | **36.362.524**, cargados en unos **95 s** |
| Códigos de país | 305, que corresponden a **218 países** (217 extranjeros) |
| Celdas con datos | **9.998** de 10.000 |
| Documentos por celda y hora | **1.679.556** |
| Tests | **87** (unitarios, *doctests* e integración contra MongoDB) |

```mermaid
pie showData
    title Actividad total de la semana por tipo (celda media)
    "Internet" : 81.95
    "SMS" : 9.19
    "Llamadas" : 8.87
```

Resumen en inglés en mi [portfolio](https://pablo-portfolio-woad.vercel.app/projects/milan-cdr).
