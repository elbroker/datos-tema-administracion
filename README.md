# Cuota de administración

**English:** Condominium (HOA) fees in Colombian rental listings

Datos abiertos (CC BY 4.0) de [Aptología](https://www.aptologia.com). Este repositorio copia el dataset tal como se publica en la página original:

**https://www.aptologia.com/estudios/temas/administracion**

32 CSV, 749 filas. Corte noviembre de 2026. Metodología: https://www.aptologia.com/datos/metodologia

Cita sugerida: Aptología (2026). Cuota de administración [dataset]. Aptología, Bogotá, Colombia. https://www.aptologia.com/estudios/temas/administracion. Licencia CC BY 4.0.

Contacto: mauro@aptologia.com

---

# Cuota de administración

**English:** Condominium (HOA) fees in Colombian rental listings

Datos abiertos publicados por [Aptología](https://www.aptologia.com) — servicio colombiano de búsqueda de vivienda. Página original del dataset: **[https://www.aptologia.com/estudios/temas/administracion](https://www.aptologia.com/estudios/temas/administracion)**

## Descripción (ES)
¿Cuánto cobran de administración? Avisos vigentes de arriendo que informan una cuota de administración (entre $20.000 y el 60 % del arriendo, para dejar fuera errores de digitación). Cobertura: país, ciudad, barrio. Fuente: Avisos recopilados por Aptología.

- Cobertura geográfica: Colombia
- Cobertura temporal / corte: 2026-11-14
- Archivos: 32 CSV (749 filas en total)
- Variables: `estudio`, `nivel`, `lugar`, `nombre`, `segmento`, `administracion_mediana`, `pct_arriendo`, `arriendo_mediano`, `avisos`

## Description (EN)
Condominium (HOA) fees in Colombian rental listings. Open data published by Aptología, a Colombian home-search service, built from the rental and for-sale listings it collects nightly from the main Colombian real-estate portals and agencies (deduplicated), and/or from official open cadastral data (UAECD Bogotá, IGAC and municipal cadastres). Figures are medians of **asking** prices, not signed contracts, and each row carries `n`, the number of listings or parcels behind it. Original page: https://www.aptologia.com/estudios/temas/administracion

## Metodología / Methodology
- Avisos de arriendo y venta recorridos cada noche en los principales portales e inmobiliarias de Colombia; un mismo inmueble publicado varias veces cuenta una sola vez (dirección, área, precio y huella de fotos).
- Es **precio pedido**, no precio firmado; el arriendo se toma sin administración cuando el aviso la separa. Se descartan precios o áreas imposibles.
- Se usa la **mediana**, no el promedio. Cada cifra trae `n`. Un lugar solo aparece con datos suficientes (15+ avisos por barrio; mínimos declarados en el catastro).
- Catastro: UAECD (Bogotá), IGAC (catastro multipropósito) y catastros de Medellín, Cartagena, Bucaramanga, Pereira y Floridablanca. Nunca se publican datos de un predio o propietario: solo agregados.
- No mide el precio final negociado, los inmuebles sin aviso en internet ni el estado de cada inmueble.
- Metodología completa: https://www.aptologia.com/datos/metodologia

## Archivos y fuente exacta / Files and exact source
| Archivo | URL de origen en aptologia.com | Nota de la fuente |
|---|---|---|
| `data/administracion.csv` | https://www.aptologia.com/estudios/temas/csv/administracion | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__armenia.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/armenia | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__atlantico.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/atlantico | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__barranquilla.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/barranquilla | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__bogota.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/bogota | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__bucaramanga.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/bucaramanga | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__cajica.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/cajica | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__cali.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/cali | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__cartagena.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/cartagena | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__chia.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/chia | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__cota.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/cota | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__cucuta.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/cucuta | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__cundinamarca.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/cundinamarca | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__el-retiro.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/el-retiro | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__envigado.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/envigado | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__floridablanca.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/floridablanca | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__ibague.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/ibague | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__la-calera.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/la-calera | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__madrid.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/madrid | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__manizales.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/manizales | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__medellin.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/medellin | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__mosquera.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/mosquera | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__pereira.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/pereira | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__piedecuesta.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/piedecuesta | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__puerto-colombia.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/puerto-colombia | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__rionegro.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/rionegro | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__sabaneta.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/sabaneta | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__santa-marta.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/santa-marta | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__soacha.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/soacha | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__sopo.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/sopo | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__tocancipa.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/tocancipa | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/administracion__zipaquira.csv` | https://www.aptologia.com/estudios/temas/csv/administracion/zipaquira | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |

## Licencia / License
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Úsalo citando «Fuente: Aptología» con enlace a https://www.aptologia.com/estudios/temas/administracion.

## Cita sugerida / Suggested citation
Aptología (2026). Cuota de administración [dataset]. Aptología, Bogotá, Colombia. https://www.aptologia.com/estudios/temas/administracion. Licencia CC BY 4.0.

## Enlaces / Links
- Dataset: https://www.aptologia.com/estudios/temas/administracion
- Centro de datos de Aptología: https://www.aptologia.com/datos
- Metodología: https://www.aptologia.com/datos/metodologia
- Contacto: mauro@aptologia.com
