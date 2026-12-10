# Portafolio de Mineria de Datos

Este repositorio documenta las practicas del curso de **Mineria de Datos** durante el semestre:
introduccion al analisis de datos, limpieza, geometria, modelado multidimensional, OLAP,
feature engineering, reglas de asociacion, clusterizacion y analisis de grafos.

## Contenido

- [Competencia final](#competencia-final)
- [Examenes](#examenes)
- [Practicas por semana](#practicas-por-semana)
- [Stack tecnologico](#stack-tecnologico)
- [Reproduccion](#reproduccion)

## Competencia final

- [Etapa 1](Examen%20Ultimo%20Parcial/Etapa%201%20Limpieza%20y%20Auditoria)
  - `Operacion_Cazadores_Bots.ipynb`
  - `raw_perfiles_usuarios.csv`, `raw_actividad_logs.json`
  - `sample_submission_p1.csv`, `validador_p1.py`
- [Etapa 2](Examen%20Ultimo%20Parcial/Etapa%202)
  - `parte2_data_mining.ipynb`, `caja_negra_p2.py`
  - `train_p2.csv`, `test_p2.csv`
  - `sample_submission_p2.csv`, `submission_p2.csv`
- [Etapa 3](Examen%20Ultimo%20Parcial/Etapa%203)
  - `analisis_grafos.ipynb`, `simulador_negocio_p3.py`
  - `perfiles_p3.csv`, `interacciones_p3.csv`
  - `sample_submission_p3.csv`, `submission_p3.csv`

## Examenes

- [Examen 2do parcial](Examen%202do%20parcial):
  `plantilla-reto-fyp-empieza-aqu.ipynb`, `train.csv`, `test.csv`.
- [Examen ultimo parcial](Examen%20Ultimo%20Parcial):
  reto completo de auditoria, clasificacion y grafos descrito en [Competencia final](#competencia-final).

## Practicas por semana

| Carpeta | Contenido |
|---|---|
| [Semana 33](Semana%2033) | `Primer caso de uso.pdf`: introduccion a casos de uso de mineria de datos. |
| [Semana 34](Semana%2034) | Muestreo en `FoodExpress (muestreo).txt` y analisis de `Netflix Userbase Dataset.txt`. |
| [Semana 35](Semana%2035) | `02-DirtyWork.ipynb`, lectura de CSV, resumen estadistico, interrogatorio de datos y prueba del entorno. |
| [Semana 36](Semana%2036) | Parsing avanzado, quirófano de datos y limpieza de Play Store; incluye [ElPerser](Semana%2036/ElPerser). |
| [Semana 37](Semana%2037) | Geometria de datos con dos ejercicios y notebooks separados; datos limpios de Play Store en ambas carpetas. |
| [Semana 39](Semana%2039) | Modelo multidimensional, escalamiento, vectores semanticos y scouting geometrico de futbol. |
| [Semana 40](Semana%2040) | Data Warehouse, arquitectura OLAP y ETL aplicado al futbol. |
| [Semana 41](Semana%2041) | Operaciones OLAP limpias y de ejercicio, feature engineering y presentacion del curso. |
| [Semana 42](Semana%2042) | Reglas de asociacion sobre datos de Spotify y analisis de reglas dirigidas. |
| [Semana 43](Semana%2043) | Restricciones en reglas de asociacion: clase y practica. |
| [Semana 45](Semana%2045) | Exposicion y notebook sobre metodos de clusterizacion; practica de logistica en Baja California. |
| [Semana 46](Semana%2046) | Grafos: ejemplo introductorio, analisis de vuelos, choque de memoria y motor de recomendacion. |
| [Semana 47](Semana%2047) | Deteccion de falsos influencers y desmantelamiento de una granja de trolls en una red multiplex. |

### Archivos destacados por semana

- **Semana 35:** [02-DirtyWork.ipynb](Semana%2035/02-DirtyWork.ipynb), [Leyendo el primer CSV](Semana%2035/Leyendo_el%20primer_CSV.ipynb), [Otras técnicas de sumarizacion](Semana%2035/Otras_tecnicas_de_sumarizacion.ipynb), [interrogatorio a los datos](Semana%2035/interrogatorio_a_los_datos.ipynb), `test_entorno.ipynb`.
- **Semana 36:** [El Perser Avanzado](Semana%2036/El_Perser_Avanzado.ipynb), [Quirofano de datos](Semana%2036/Quirofano_de_datos.ipynb), `clase2sep.ipynb`, [El Parser](Semana%2036/ElPerser/El_Parser.ipynb), `playstore_limpio.csv`.
- **Semana 37:** [05-DataGeometry_1.ipynb](Semana%2037/05-DataGeometry_1.ipynb), [06-DataGeometry-1.ipynb](Semana%2037/06-DataGeometry-1.ipynb), notebooks y CSV dentro de ambas carpetas de geometria.
- **Semana 39:** [vectoresSemanticos.ipynb](Semana%2039/vectoresSemanticos.ipynb), PDFs sobre modelo multidimensional y vectores; notebooks y datos de escalamiento y scouting.
- **Semana 40:** [02-DataWarehouse_homework.ipynb](Semana%2040/02-DataWarehouse_homework.ipynb), notebook y diagrama de arquitecturas, ETL con datos de futbol.
- **Semana 41:** notebooks de operaciones OLAP y feature engineering, junto con `Presentacion_DATA_MININGs.pdf`.
- **Semana 42:** `01-Association_rules_spotify.ipynb`, `02-Assoc_rules_direction_classwork.ipynb`.
- **Semana 43:** `03-Constraints_class.ipynb`, `03-Constraints_workclass.ipynb`.
- **Semana 45:** presentacion PDF y notebook de metodos de clusterizacion; `logistica_bc.ipynb` y su CSV.
- **Semana 46:** notebooks de vuelos, memoria y recomendacion, ademas de sus datos CSV.
- **Semana 47:** notebook de falso influencer y granja de trolls con sus archivos CSV/JSON.

## Stack tecnologico

- Python y Jupyter Notebook
- Pandas y NumPy
- Scikit-Learn
- NetworkX
- Matplotlib y Seaborn
- Archivos CSV, JSON, TXT y PDF

## Reproduccion

```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install pandas numpy scikit-learn networkx matplotlib seaborn jupyter
jupyter notebook
```

Abrir cada notebook desde su carpeta correspondiente, ya que varios notebooks utilizan rutas relativas
a CSV, JSON o módulos locales. Los notebooks de la competencia deben ejecutarse dentro de sus
respectivas carpetas `Etapa 1 Limpieza y Auditoria`, `Etapa 2` y `Etapa 3`.
