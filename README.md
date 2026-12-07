# Inspecciones sanitarias de restaurantes – NYC 2025

**Tópicos de Big Data · Proyecto 3er Parcial · Universidad La Salle Bajío · Ago–Dic 2026**

**Integrantes:** Litza Fernanda Ladrilleros Torres · Diana Paola Andrade Guevara
**Docente:** María Lizette López Muñoz

## Problema
¿Cómo se distribuyeron las inspecciones y las infracciones sanitarias de restaurantes de Nueva York durante 2025?

## Fuentes de datos
| Fuente | Enlace | Periodo |
|---|---|---|
| DOHMH New York City Restaurant Inspection Results | https://data.cityofnewyork.us/d/43nn-pn8j | inspecciones del 01/01/2025 al 31/12/2025 |
| 311 Service Requests (Food Establishment) | https://data.cityofnewyork.us/d/erm2-nwe9 | quejas del 01/01/2025 al 31/12/2025 |

## Arquitectura
```
NYC Open Data (API Socrata)
   └─► Databricks
         ├─ Volume raw            (CSV originales)
         ├─ Bronze  (Delta)       datos crudos
         ├─ Silver  (Delta)       datos limpios e integrados
         ├─ Gold    (Delta)       tablas analíticas
         └─ Volume exports        (CSV para Tableau)
                └─► Tableau (dashboard con 4 visualizaciones)
```

## Visualizaciones
1. Inspecciones mensuales
2. Infracciones por distrito
3. Tipos de infracción
4. Comparación distrital de inspecciones y quejas 311

## Estructura del repositorio
```
notebooks/   notebook de Databricks (con resultados) y versión local
data/exports/ CSV de las tablas gold usadas en Tableau
tableau/     libro de Tableau (.twbx)
docs/        presentación del proyecto
```

## Cómo ejecutar
**Databricks (versión oficial)**
1. Workspace → Create → Git folder → URL de este repositorio (o Import del archivo `.ipynb`).
2. Conectar a cómputo serverless y ejecutar *Run all*.
3. Descargar los CSV desde Catalog → workspace → inspecciones_nyc → Volumes → exports.

**Local (VS Code, solo pruebas)**
```
python -m venv .venv
.venv\Scripts\activate          # Windows  (Mac/Linux: source .venv/bin/activate)
pip install -r requirements.txt
```
Abrir `notebooks/Inspecciones_Restaurantes_NYC_2025_LOCAL.ipynb`, elegir el kernel `.venv` y ejecutar todo. Requiere Java 17 y, en Windows, `HADOOP_HOME` con `winutils.exe` y `hadoop.dll`.

## Dashboard
[Enlace a Tableau Public]
