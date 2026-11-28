# Guía de uso local de OpenSearch y Dashboards

Esta guía recorre un flujo de trabajo habitual con OpenSearch y OpenSearch Dashboards en local: iniciar los servicios con Docker Compose, cargar datos de ejemplo, explorar y visualizar esos datos, y agregar documentos propios.

---

## 1. Iniciar OpenSearch y Dashboards con Docker Compose

1. **Preparar el directorio de trabajo:**
   Crea una carpeta para el proyecto (por ejemplo, `opensearch-lab/`) y guarda en ella el archivo `docker-compose.yml` de la documentación oficial de OpenSearch.
2. **Definir las credenciales:**
   Guarda la contraseña inicial del administrador en un archivo `.env`, dentro de la misma carpeta que `docker-compose.yml`. Así no es necesario incluirla directamente en el archivo de Compose:
   ```env
   OPENSEARCH_INITIAL_ADMIN_PASSWORD=<tu_contraseña_segura>
   ```
   Si usas Git, agrega `.env` a `.gitignore` para no incluir las credenciales en el repositorio.
3. **Iniciar los contenedores:**
   Desde la carpeta donde están los archivos, ejecuta:
   ```bash
   docker compose up -d
   ```
   Con la configuración habitual, se inician dos nodos de OpenSearch (`opensearch-node1` y `opensearch-node2`) en la red interna `opensearch-net`, además del servicio web `opensearch-dashboards`. Los nodos forman un clúster y permiten distribuir shards y mantener la disponibilidad de los datos.
4. **Abrir Dashboards:**
   Visita `http://localhost:5601` e inicia sesión con el usuario `admin` y la contraseña definida en `.env`.

---

## 2. Ingesta de Datos de Ejemplo (`Sample Data`)

OpenSearch almacena documentos **JSON** en **índices**. Un índice agrupa documentos relacionados y cada documento tiene un identificador `_id`.

1. **Cargar los datos de muestra:**
   En la página inicial de OpenSearch Dashboards, abre **Home -> Add sample data** y selecciona **Add data** en la tarjeta **Sample web logs**. Se creará el índice `opensearch_dashboards_sample_data_logs` con los datos de ejemplo.
2. **Crear un patrón de índice:**
   * Abre **Dashboards Management -> Index Patterns** o entra desde **Discover**.
   * Escribe el nombre del índice que quieres consultar. Para los datos de muestra, usa `opensearch_dashboards_sample_data_logs`. Si necesitas consultar varios índices relacionados, puedes usar el comodín `*`; por ejemplo, `logs_miproyecto_*` agrupa índices como `logs_miproyecto_auth` y `logs_miproyecto_pagos`.
   * En *Select a primary time field for use with the global time filter*, selecciona el campo de fecha, normalmente `@timestamp` o `timestamp`. Esto permite filtrar los datos por tiempo.
   * Selecciona **Create index pattern**.

---

## 3. Creación de Visualizaciones y Dashboard

1. **Crear visualizaciones:**
   Abre **Visualize -> Create visualization** y selecciona el índice `opensearch_dashboards_sample_data_logs`. A partir de ahí, puedes explorar distintas formas de representar los datos. Por ejemplo:
   * **Gráfico de líneas (*Line*) — Volumen de logs en el tiempo:**
     * **Metrics (Y-axis):** selecciona `Count` para contar los documentos.
     * **Buckets -> X-axis:** selecciona la agregación `Date Histogram` y elige el campo temporal, como `@timestamp`.
     * Si no aparecen datos, revisa el selector de tiempo en la esquina superior derecha. Puede que las fechas de muestra estén fuera del rango seleccionado.
   * **Gráfico de barras (*Vertical Bar*) — Distribución por categoría:**
     * **Metrics (Y-axis):** `Count`.
     * **Buckets -> X-axis:** selecciona la agregación `Terms` y agrupa por un campo categórico, como el código de respuesta HTTP (`response.keyword`), el país de origen (`geo.src.keyword`) o el sistema operativo (`machine.os.keyword`).
   * **Métrica (*Metric*) — Indicador clave:**
     * Muestra el total de eventos (`Count`) o una métrica agregada, como el promedio de `bytes`.
   * Guarda cada visualización con **Save**, en la esquina superior derecha, y asígnale un nombre que permita reconocerla.

2. **Reunirlas en un dashboard:**
   * Abre **Dashboards -> Create dashboard**.
   * Selecciona **Add** en la barra superior, elige las visualizaciones guardadas y acomódalas en el panel.
   * Guarda el dashboard con **Save**.

---

## 4. Búsqueda Facetada (*Faceted Search*)

Con el dashboard abierto, puedes combinar filtros para explorar los datos por distintas dimensiones:

1. Haz clic en **`+ Add filter`**.
2. Selecciona un campo y un valor; por ejemplo, `geo.src.keyword` `is` `US` o `CO`.
3. Si quieres acotar más los resultados, añade otro filtro, como `response.keyword` `is` `200`.
4. Cambia el rango de fechas en el selector global para ver los resultados correspondientes a ese período. Las visualizaciones se actualizan con los filtros activos.

---

## 5. Ingesta de Datos Propios y Carga Manual

OpenSearch recibe documentos JSON a través de su API REST. Los datos en formatos tabulares, como CSV, deben convertirse a JSON antes de enviarlos.

* **Formas de cargar datos:**
  * **Dev Tools o `curl`:** prácticos para enviar documentos individuales y probar la estructura.
  * **Para cargas grandes o automatizadas:** puedes usar la **API `_bulk`**, scripts (por ejemplo, en Python o Node.js) o pipelines de ingestión como **OpenSearch Data Prepper** y **Logstash**.

* **Agregar un documento manualmente:**
  1. Abre **Dev Tools** en el menú lateral de OpenSearch Dashboards (o usa `curl` apuntando a `https://localhost:9200`).
  2. Consulta un documento existente con `GET opensearch_dashboards_sample_data_logs/_search?size=1` para revisar los nombres y tipos de los campos en `_source`.
  3. Envía una petición `POST` a `/opensearch_dashboards_sample_data_logs/_doc` con el JSON del nuevo documento. Puedes confirmar que se agregó consultando el índice en Dev Tools o aplicando un filtro en el dashboard.