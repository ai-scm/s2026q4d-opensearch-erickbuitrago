# Operaciones CRUD en OpenSearch con `curl`

Ejemplos prácticos sobre el índice **`opensearch_dashboards_sample_data_logs`**.

> **Nota sobre la estructura de respuesta de OpenSearch:**
> - **Índice (`_index`):** Representa la "familia" o colección lógica de documentos JSON.
> - **ID (`_id`):** Identificador único de cada documento JSON individual dentro del índice.
> - **Hits (`hits.hits`):** Arreglo donde cada elemento representa un documento JSON encontrado, cuyo contenido real reside dentro de la clave `_source`.
> - **Parámetro `size`:** Define cuántos documentos (`hits`) devuelve la consulta (`size: 0` devuelve únicamente el conteo total sin listar documentos; `size: 1` devuelve el primer documento coincidente).

### Tabla Resumen de Endpoints

| Operación | Verbo HTTP | Endpoint | Descripción |
| :--- | :--- | :--- | :--- |
| **Create (ID automático)** | `POST` | `/<indice>/_doc` | Inserta un nuevo JSON y OpenSearch genera automáticamente su `_id`. |
| **Create / Replace (ID propio)** | `PUT` | `/<indice>/_doc/<id>` | Crea un JSON con el `<id>` indicado o lo sobrescribe si ya existe. |
| **Read (por ID)** | `GET` | `/<indice>/_doc/<id>` | Obtiene un documento JSON puntual mediante su `_id`. |
| **Read / Search (consultas)** | `POST` | `/<indice>/_search` | Busca documentos aplicando filtros complejos, ordenamiento y selección de campos. |
| **Update (parcial)** | `POST` | `/<indice>/_update/<id>` | Actualiza únicamente los campos especificados dentro de un documento existente. |
| **Delete (por ID)** | `DELETE` | `/<indice>/_doc/<id>` | Elimina un documento JSON específico del índice. |

---

## 1. Create — Insertar un documento con ID automático (`POST`)

Crea un nuevo registro de log respetando la estructura de campos del dataset (`_source`):

```bash
curl -k -u admin:TuPasswordSegura123! \
  -X POST "https://localhost:9200/opensearch_dashboards_sample_data_logs/_doc" \
  -H "Content-Type: application/json" \
  -d '{
    "timestamp": "2026-11-27T18:50:00.000Z",
    "utc_time": "2026-11-27T18:50:00.000Z",
    "clientip": "190.24.10.15",
    "ip": "190.24.10.15",
    "host": "api.semillero-blend.local",
    "request": "/api/v1/proyectos/arquitectura",
    "url": "https://api.semillero-blend.local/api/v1/proyectos/arquitectura",
    "extension": "json",
    "response": 200,
    "bytes": 4520,
    "agent": "Mozilla/5.0 (X11; Linux x86_64) Chrome/130.0",
    "geo": {
      "src": "CO",
      "dest": "US",
      "srcdest": "CO:US",
      "coordinates": {
        "lat": 4.5794,
        "lon": -74.2168
      }
    },
    "machine": {
      "os": "linux",
      "ram": 8589934592
    },
    "tags": ["info", "semillero"],
    "event": {
      "dataset": "sample_web_logs"
    }
  }'
```

---

## 2. Create / Replace — Insertar con ID explícito (`PUT`)

Permite asignar un `_id` controlado (`log-semillero-001`) para facilitar consultas, actualizaciones o eliminaciones posteriores:

```bash
curl -k -u admin:TuPasswordSegura123! \
  -X PUT "https://localhost:9200/opensearch_dashboards_sample_data_logs/_doc/log-semillero-001" \
  -H "Content-Type: application/json" \
  -d '{
    "timestamp": "2026-11-27T18:55:00.000Z",
    "utc_time": "2026-11-27T18:55:00.000Z",
    "clientip": "181.50.32.10",
    "ip": "181.50.32.10",
    "host": "api.semillero-blend.local",
    "request": "/api/v1/cloud/deploy",
    "url": "https://api.semillero-blend.local/api/v1/cloud/deploy",
    "extension": "json",
    "response": 201,
    "bytes": 12800,
    "agent": "curl/8.5.0",
    "geo": {
      "src": "CO",
      "dest": "CO",
      "srcdest": "CO:CO",
      "coordinates": {
        "lat": 4.5794,
        "lon": -74.2168
      }
    },
    "machine": {
      "os": "linux",
      "ram": 17179869184
    },
    "tags": ["info", "deploy"],
    "event": {
      "dataset": "sample_web_logs"
    }
  }'
```

---

## 3. Read — Obtener un documento puntual por ID (`GET`)

Recupera directamente el documento JSON identificado por `log-semillero-001`:

```bash
curl -k -u admin:TuPasswordSegura123! \
  -X GET "https://localhost:9200/opensearch_dashboards_sample_data_logs/_doc/log-semillero-001"
```

---

## 4. Read / Search — Consulta avanzada con filtros booleanos, rangos y agregaciones (`POST`)

Esta consulta combina varias condiciones usando `bool` (`must`, `filter`, `must_not`), selecciona únicamente campos específicos con `_source`, limita el resultado a los 5 documentos más pesados (`size: 5`, `sort`) y calcula métricas agregadas por código de respuesta (`aggs`):

```bash
curl -k -u admin:TuPasswordSegura123! \
  -X POST "https://localhost:9200/opensearch_dashboards_sample_data_logs/_search" \
  -H "Content-Type: application/json" \
  -d '{
    "size": 5,
    "_source": ["timestamp", "clientip", "request", "response", "bytes", "geo.src", "machine.os", "tags"],
    "query": {
      "bool": {
        "must": [
          {
            "match": {
              "tags": "info"
            }
          }
        ],
        "filter": [
          {
            "terms": {
              "geo.src.keyword": ["CO", "US"]
            }
          },
          {
            "range": {
              "bytes": {
                "gte": 4000,
                "lte": 50000
              }
            }
          },
          {
            "range": {
              "timestamp": {
                "gte": "2026-01-01T00:00:00.000Z"
              }
            }
          }
        ],
        "must_not": [
          {
            "term": {
              "response": 404
            }
          }
        ]
      }
    },
    "sort": [
      {
        "bytes": {
          "order": "desc"
        }
      }
    ],
    "aggs": {
      "resumen_por_codigo_http": {
        "terms": {
          "field": "response"
        },
        "aggs": {
          "promedio_bytes": {
            "avg": {
              "field": "bytes"
            }
          }
        }
      }
    }
  }'
```

---

## 5. Update — Actualización parcial de campos (`POST`)

Modifica únicamente el código de respuesta (`response`), la cantidad de `bytes` y agrega una nueva etiqueta en `tags` del documento `log-semillero-001`, sin tener que reenviar todo el JSON:

```bash
curl -k -u admin:TuPasswordSegura123! \
  -X POST "https://localhost:9200/opensearch_dashboards_sample_data_logs/_update/log-semillero-001" \
  -H "Content-Type: application/json" \
  -d '{
    "doc": {
      "response": 200,
      "bytes": 15400,
      "tags": ["info", "deploy", "verificado"]
    }
  }'
```

---

## 6. Delete — Eliminar un documento por ID (`DELETE`)

Elimina el registro `log-semillero-001` del índice:

```bash
curl -k -u admin:TuPasswordSegura123! \
  -X DELETE "https://localhost:9200/opensearch_dashboards_sample_data_logs/_doc/log-semillero-001"
```