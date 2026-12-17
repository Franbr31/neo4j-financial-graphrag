# ANALISIS.md — Estado del proyecto y plan (Fase 1)

Fecha: 2026-12-17 · Rama: `claude/lucid-darwin-kykdqh` · Estado: **pendiente de aprobación**.
En esta fase solo se ha creado este archivo. No se ha modificado código, dependencias ni datos.

---

## 1. Hallazgo principal: el repositorio no está "a medio hacer", está vacío

El repositorio tiene un único commit (`5cc1704 Initial commit`, 2025-07-27) con dos archivos:

| Archivo | Contenido |
|---|---|
| `README.md` | Una línea: `# neo4j-financial-graphrag` |
| `.gitignore` | Plantilla estándar de Python (209 líneas) |

- No hay código, ni dependencias (`requirements.txt`/`pyproject.toml`), ni tests, ni datos, ni Cypher, ni configuración.
- Solo existen las ramas `main` y `claude/lucid-darwin-kykdqh`, y ambas apuntan al mismo commit. No hay stashes ni historial que recuperar.
- Si tenías trabajo en local sin subir, **no está aquí**. Si existe, súbelo o pásamelo antes de aprobar el plan, porque cambiaría el análisis ("respetar el stack actual").

Comprobado con: `git log --all --stat`, `git branch -a`, `git stash list`, `find`.

## 2. Arquitectura y stack actuales

- Arquitectura: ninguna. Stack: ninguno definido (solo la plantilla de Python en `.gitignore`, que sugiere Python).
- Por tanto, **no hay stack que respetar**. En el plan propongo uno (sección 6) y necesito tu confirmación.

## 3. Estado de cada punto del objetivo

| # | Punto del objetivo | Estado | Archivos | Cómo lo comprobé |
|---|---|---|---|---|
| 1 | Ingesta de 10-K, 10-Q y 8-K desde SEC EDGAR | **No existe** | — | Repo vacío |
| 2 | Modelo de grafo financiero en Neo4j | **No existe** | — | Repo vacío |
| 3 | Búsqueda vectorial de fragmentos | **No existe** | — | Repo vacío |
| 4 | Recuperación por grafo (seguir relaciones) | **No existe** | — | Repo vacío |
| 5 | Búsqueda híbrida + LLM con citas | **No existe** | — | Repo vacío |

## 4. Errores, problemas de diseño y credenciales

- **Errores de código:** ninguno (no hay código).
- **Credenciales expuestas:** ninguna encontrada. El único historial es el commit inicial y no contiene claves. `.gitignore` ya excluye `.env`, `.envrc` y `.venv` (líneas 138-145). Faltan por añadir: `data/`, `.neo4j/` y cachés de modelos.
- **Problema de diseño a vigilar:** ninguno existente. Los riesgos del futuro diseño están en la sección 7.

## 5. Entorno de ejecución: qué se puede probar aquí

Comprobado sin modificar el repositorio:

| Elemento | Resultado |
|---|---|
| Python 3.13, pip, pytest, requests, lxml, bs4, numpy | Disponibles |
| Driver `neo4j` (PyPI) | No instalado, pero PyPI es accesible (última versión 6.4.1) |
| **Docker** | CLI instalada, pero **el demonio no corre** (`/var/run/docker.sock` no existe). No se puede usar `docker run neo4j`. |
| Java | OpenJDK 21 instalado → se puede ejecutar Neo4j **sin Docker** desde el tarball. Neo4j 5.x admite Java 17 y 21. |
| `data.sec.gov` (API de submissions y XBRL) | **OK** (HTTP 200) tras permitir el host |
| `www.sec.gov/Archives/...` (el documento del informe) | **Bloqueado por la SEC (403)** con un User-Agent genérico. La página devuelve "Your Request Originates from an Undeclared Automated Tool". Necesita un User-Agent real con contacto (ver decisión D1). |
| Tarball de Neo4j (`dist.neo4j.org`) | Accesible tras permitir el host |
| Hugging Face (modelos de embeddings) | Accesible (redirección 307) tras permitir el host |
| Claves: `NEO4J_*`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `SEC_*` | **Ninguna definida** |

Acciones que hice sobre el entorno (no sobre el repositorio): con tu aprobación en las tarjetas, añadí a la lista de hosts permitidos de esta sesión `www.sec.gov`, `data.sec.gov`, `neo4j.com`, `huggingface.co` y `dist.neo4j.org`. Hice 8 peticiones de sondeo a la SEC en total, con un User-Agent genérico y sin tu contacto.

## 6. Plan de cambios por pasos (Fase 2, solo tras tu aprobación)

**Stack propuesto** (al no haber uno): Python 3.11+, paquete `finrag/` con `src` layout, `neo4j` (driver oficial), `requests` + `lxml`/`beautifulsoup4` para EDGAR y HTML, `pytest`, `pydantic-settings` o `python-dotenv` para configuración, Neo4j Community 5.x con **índice vectorial nativo** y SDK de `anthropic` para el LLM. Sin LangChain ni LlamaIndex, para que el flujo sea legible y defendible en una entrevista.

Cada paso termina con sus tests ejecutados y un commit en la rama de desarrollo. No hago push a otra rama ni abro PR sin que lo pidas.

| Paso | Qué se hace | Archivos afectados | Cómo lo pruebas tú |
|---|---|---|---|
| 0 | Andamiaje: `pyproject.toml`, `.env.example` (sin valores reales), ampliar `.gitignore`, configuración por entorno, script para arrancar Neo4j local desde tarball y un `docker-compose.yml` para tu máquina | `pyproject.toml`, `.env.example`, `.gitignore`, `src/finrag/config.py`, `scripts/start_neo4j.sh`, `docker-compose.yml` | `pip install -e .`, `pytest -q` y `cypher-shell "RETURN 1"` |
| 1 | Cliente EDGAR: User-Agent desde `SEC_USER_AGENT`, limitador (por defecto 5 req/s, máximo 10), reintentos con backoff, caché en disco, listado de filings (10-K, 10-Q, 8-K) por CIK vía `data.sec.gov/submissions`, descarga del documento principal | `src/finrag/edgar/client.py`, `src/finrag/edgar/filings.py`, `tests/test_edgar_client.py` | Tests con respuestas simuladas (límite de ritmo, cabecera, filtrado de formularios) más una prueba real con `AAPL`, `MSFT`, `JPM` y 2-3 filings cada una |
| 2 | Parseo: HTML → texto limpio, detección de secciones (Item 1A, 7, etc.; en 8-K, ítems como 2.02) y troceado con solapamiento, conservando metadatos (accession, sección, posición) | `src/finrag/parsing/html.py`, `src/finrag/parsing/chunking.py`, `tests/test_parsing.py` | Tests con fixtures HTML pequeñas, y un informe real inspeccionado a mano |
| 3 | Modelo de grafo y esquema: restricciones de unicidad e índices | `src/finrag/graph/schema.cypher`, `src/finrag/graph/store.py`, `tests/test_graph_store.py` | Aplicar el esquema dos veces sin error y `SHOW CONSTRAINTS` |
| 4 | Embeddings e índice vectorial de Neo4j sobre los `Chunk` | `src/finrag/embeddings.py`, `src/finrag/vector/index.py`, `tests/test_vector.py` | Pregunta de prueba y comprobación de que los trozos devueltos son del informe esperado |
| 5 | Extracción de entidades y relaciones (ver D3) para poblar `Entity` y `MENTIONS` | `src/finrag/extract/*.py`, `tests/test_extract.py` | Tests de extracción con fixtures y revisión manual de una muestra |
| 6 | Ingesta idempotente de extremo a extremo (CLI `finrag ingest --tickers AAPL,MSFT --forms 10-K,10-Q,8-K --limit 2`), con `MERGE` por claves naturales y *hash* de contenido en los trozos | `src/finrag/cli.py`, `src/finrag/pipeline.py`, `tests/test_ingest_idempotent.py` | Ejecutar la ingesta dos veces y comparar el recuento de nodos y relaciones (no debe cambiar) |
| 7 | Recuperación vectorial y por grafo (expansión de 1-2 saltos desde las entidades de los trozos) | `src/finrag/retrieval/vector.py`, `src/finrag/retrieval/graph.py`, `tests/test_retrieval.py` | Tests con grafo semilla en Neo4j real |
| 8 | Recuperación híbrida: fusión de resultados (RRF), contexto con identificadores de fuente y llamada al LLM con citas `[accession §sección]` | `src/finrag/retrieval/hybrid.py`, `src/finrag/answer.py`, `tests/test_hybrid.py` | Tests con LLM simulado que verifican que se citan fuentes que existen; ejecución real si hay clave |
| 9 | Entrega: README (arquitectura, ejecución, 3 preguntas con respuesta real), comparación vectorial frente a híbrida, tabla de cumplimiento y explicación de decisiones (`docs/DECISIONES.md`) | `README.md`, `docs/DECISIONES.md`, `docs/COMPARACION.md` | Leer y reproducir los comandos |

### Modelo de grafo propuesto

```
(:Company {cik, ticker, name})
   -[:FILED]->        (:Filing {accession, form, filingDate, periodOfReport, url})
(:Filing) -[:HAS_CHUNK]-> (:Chunk {id, text, section, position, hash, embedding})
(:Chunk)  -[:MENTIONS]->  (:Entity {name, type, key})
(:Entity) -[:RELATED_TO {type, evidence_chunk}]-> (:Entity)    // p. ej. SUPPLIER_OF, COMPETES_WITH, SUBSIDIARY_OF
(:Chunk)  -[:NEXT]->      (:Chunk)                              // continuidad del texto
```

Las claves únicas son `cik`, `accession`, `Chunk.id = accession + posición` y `Entity.key`. Con ellas, `MERGE` hace la ingesta repetible.

## 7. Riesgos y problemas de diseño previsibles

1. **User-Agent de la SEC:** sin contacto real, la SEC bloquea (ya lo he visto). El contacto va en variable de entorno y nunca se sube.
2. **Calidad de las entidades:** la extracción es la parte más débil de cualquier GraphRAG. Un grafo con ruido empeora la respuesta. Por eso propongo empezar con entidades de alta precisión.
3. **Neo4j Community:** el índice vectorial funciona, pero la versión Community tiene límites (una sola base de datos de usuario). Es suficiente aquí.
4. **Pruebas de recuperación sin clave del LLM:** los tests usarán un LLM simulado. Las respuestas reales del README requieren tu clave.
5. **Tamaño:** un 10-K ronda las 100.000 palabras. Con 3 empresas × 2-3 informes ya son cientos de trozos. Es manejable para embeddings locales.

## 8. Decisiones que necesito de ti

- **D0. ¿Tienes código previo?** El repositorio está vacío. ¿Hay trabajo local sin subir que deba tener en cuenta?
- **D1. Contacto para el User-Agent de la SEC.** Necesito un nombre y email (o el que prefieras) que irá solo en `SEC_USER_AGENT` en tu `.env`. No lo he usado y no lo escribiré en el repositorio. Para las pruebas reales aquí me lo darás tú.
- **D2. LLM y embeddings.**
  - LLM: propongo la API de Anthropic (hay `ANTHROPIC_BASE_URL` en este entorno, pero **no hay clave**). ¿Me das una clave para ejecutar las respuestas reales o prefieres otro proveedor?
  - Embeddings: propongo un modelo local pequeño (`BAAI/bge-small-en-v1.5`, vía ONNX/`fastembed`, sin torch ni clave). Alternativa: embeddings de pago por API.
- **D3. Extracción de entidades.**
  - Opción A (recomendada para empezar): reglas + datos estructurados (empresas por CIK, ejecutivos y tickers en 8-K, nombres de la sección de filiales en 10-K), reproducible y gratis.
  - Opción B: extracción con LLM de relaciones (proveedor, competidor, filial) sobre cada trozo; más rico, pero cuesta y exige clave.
  - Opción C: A primero y B como mejora opcional.
- **D4. Cómo ejecuto Neo4j.** Aquí no hay Docker, así que usaré el tarball de Neo4j Community 5.x en el directorio de trabajo de la sesión, fuera del repositorio. Para ti incluyo `docker-compose.yml`. ¿Estás de acuerdo?
- **D5. Empresas y alcance inicial.** Propongo `AAPL`, `MSFT` y `JPM`, con los 2 informes más recientes por tipo (10-K, 10-Q, 8-K). ¿Te sirven u otras?
- **D6. Idioma de las respuestas del LLM.** Los informes están en inglés. ¿Respondo en español?
- **D7. Licencia y nombre del paquete.** Sin licencia por defecto. ¿Quieres añadir una?

---

**Siguiente paso:** dime si apruebas el plan (o qué cambiar) y tus decisiones D0-D7. No hago nada más hasta entonces.
