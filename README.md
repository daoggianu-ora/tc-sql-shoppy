# tc-sql-shoppy
Challenge


Proyecto del **Team Challenge · Sprint 06 (SQL)** del bootcamp de Data Science con IA (The Bridge), desarrollado de forma individual.

## Estructura del proyecto

- `01_Murder_Mystery.ipynb`: investigación en SQLite sobre el caso *SQL Murder Mystery*.
- `02_Modelo_Shoppy.ipynb`: diseño del modelo relacional, esquema SQLite, datos sintéticos y tests de calidad.
- `03_Shoppy_BigQuery.ipynb`: migración, vistas, consultas de negocio y análisis de costes en Google BigQuery.
- `data/`: bases de datos SQLite (`sql-murder-mystery.db` y `shoppy.db`).
- `sql/`: scripts SQL del esquema, tests de calidad y consultas de BigQuery.
- `docs/`: documentación y diagrama entidad-relación (`modelo_shoppy.png`).
- `AI_LOG.md`: registro transparente del uso de herramientas de IA durante el desarrollo.
- `README.md`: documentación general del proyecto, guía de reproducción e ID del proyecto de BigQuery.
- `pyproject.toml` y `uv.lock`: configuración del entorno y bloqueo de dependencias gestionadas con `uv`.

## Configuración del entorno

```bash
git clone [https://github.com/daoggianu-ora/tc-sql-shoppy.git](https://github.com/daoggianu-ora/tc-sql-shoppy.git)
cd tc-sql-shoppy
uv sync
