# Proyecto-BI-Stands

### ETL (ExpoEventos)
Encuentra los artefactos iniciales para los procesos ETL en la carpeta `etl/`.

- [`etl/README_ETL.md`](etl/README_ETL.md): instrucciones y pasos rápidos para ejecutar los jobs.
- [`etl/kettle.properties.example`](etl/kettle.properties.example): plantilla de variables de conexión para Kettle.

#### Configuración inicial de variables
Copia la plantilla antes de ejecutar los jobs en Pentaho/Spoon (el archivo `etl/kettle.properties` está ignorado en `.gitignore` para no exponer credenciales reales):

```bash
cp etl/kettle.properties.example etl/kettle.properties
```

Sigue [`etl/README_ETL.md`](etl/README_ETL.md) para continuar la implementación y ejecutar los jobs de ejemplo.

## Base de datos

El esquema relacional y dimensional del proyecto se encuentra en [`AlquilerStands-DB.sql`](AlquilerStands-DB.sql). Las transformaciones activas de Pentaho/Kettle están en `etl/`; la antigua carpeta `copia/` con versiones obsoletas de las transformaciones fue eliminada para evitar duplicados.

## Licencia

Este proyecto se distribuye bajo la licencia [MIT](LICENSE).
