# Lista Completa de Tareas — Proyecto ETI

> Archivo de referencia con todas las tareas del proyecto, organizadas por repositorio.  
> Para el avance semanal, ver `bitacora-semanal.md`.  
> `[x]` = completado | `[ ]` = pendiente | `[/]` = en progreso | `[-]` = descartado

---

## Infraestructura y configuración

- [x] Instalar `uv` (gestor de paquetes Python moderno)
- [x] Configurar `pyproject.toml` en `core-framework`
- [x] Configurar `pyproject.toml` en `data-curator`
- [ ] Configurar `.github/workflows/ci.yml` (lint + pytest automático)
- [-] Publicar `core-framework` como paquete instalable (descartado — fuera del alcance de la tesis)
- [x] `.gitignore` agresivo en `data-curator` (nunca datos reales en repo)
- [x] `.env.example` con plantilla `ETI_SALT`

---

## `core-framework` — Motor de análisis ETI

### Contratos de datos (`models.py`)
- [x] Clase `Hop` — salto SMTP con IP, host, timestamp, ASN
- [x] Clase `AuthResult` — resultado SPF/DKIM/DMARC con enum `AuthStatus`
- [x] Clase `EmailHeaders` — headers completos parseados (contrato de intercambio)
- [x] Clase `ScoreBreakdown` — desglose explicable por componente
- [x] Clase `TrustScore` — resultado final ETI con label y breakdown
- [x] Enum `HopClassification` — KNOWN_ESP / TRANSIT / UNKNOWN / ANOMALOUS

### Traceroute SMTP (`traceroute/`)
- [x] `parser.py` — regex tolerante para `Received:` (Google, Yahoo, Outlook, SES, Postfix)
- [x] `parser.py` — extracción de IP (preferencia brackets `[IP]`, fallback en texto)
- [x] `parser.py` — parseo de timestamp con múltiples formatos (RFC 2822 + variantes)
- [x] `parser.py` — `parse_eml_file()` — leer archivo `.eml` completo
- [x] `ordering.py` — ordenamiento cronológico de hops
- [x] `ordering.py` — detección de hops huérfanos (sin IP/from + timestamp incoherente)
- [x] `ordering.py` — `summarize_route()` — resumen de la ruta para el score
- [ ] `parser.py` — soporte para formato IPv6 con mejor cobertura
- [ ] Validar parser con correos reales de Gmail, Outlook, SES (semana 5)

### Enriquecimiento ASN/WHOIS (`enrichment/`)
- [x] `cache.py` — cache SQLite local con TTL 7 días
- [x] `cache.py` — operaciones: get, set, invalidate, stats
- [x] `asn_lookup.py` — mapa de 20+ ASNs conocidos a organizaciones/ESPs
- [x] `asn_lookup.py` — fallback por prefijo de IP cuando no hay ASN
- [x] `rdap_client.py` — cliente RDAP (preferido) con fallback a WHOIS
- [x] `rdap_client.py` — retry exponencial (3 intentos, delay x2)
- [x] `rdap_client.py` — skip de IPs privadas/loopback
- [x] `rdap_client.py` — `enrich_hops()` — enriquecer lista completa con rate limiting
- [x] Ampliar mapa ASNs para organizaciones chilenas (Claro, Entel, Movistar, BancoChile, Santander, BancoEstado, BCI)
- [x] Probar con muestra real para verificar tasa de acierto del mapa ASN
- [x] Agregar validación y fallback de IPs y ASNs

### Message-ID (`msgid/`)
- [x] `extractor.py` — `MessageIDComponents`: parseo de local-part y dominio
- [x] `extractor.py` — detección de: UUID, timestamp compacto, epoch timestamp, hex block, contador
- [x] `extractor.py` — extracción de separadores, segmentos, prefijo literal
- [x] `extractor.py` — `to_feature_vector()` — features para análisis
- [x] `signature.py` — `OrgSignature`: firma estadística por organización
- [x] `signature.py` — `build_signature()` — construye firma a partir de N muestras
- [x] `signature.py` — `score_against_signature()` — score de similitud ponderado
- [x] `signature.py` — serialización/deserialización a JSON
- [x] Construir `OrgSignature` para 30+ organizaciones chilenas y globales en `data/baselines/`
- [x] Validar tasa de match contra dataset curado

### Autenticación SPF/DKIM/DMARC (`auth/`)
- [x] `spf_dkim_dmarc.py` — parser `Authentication-Results` (RFC 7601)
- [x] `spf_dkim_dmarc.py` — extracción de: spf, dkim, dmarc con sus dominios y selectores
- [x] `spf_dkim_dmarc.py` — `parse_all_auth_headers()` — maneja múltiples headers (correos reenviados)
- [x] `spf_dkim_dmarc.py` — `auth_score()` — sub-score 0-1 (DKIM 40%, SPF 30%, DMARC 30%)
- [x] Validar con variantes de formato: Exchange Server, Postfix, Zimbra

### Algoritmo ETI (`scoring/`)
- [x] `eti.py` — `compute_asn_score()` — sub-score infraestructura (proporción ESP conocidos)
- [x] `eti.py` — `compute_msgid_score()` — sub-score Message-ID (vs firma org)
- [x] `eti.py` — `compute_auth_score()` — sub-score autenticación (delega a `auth_score`)
- [x] `eti.py` — `calculate_eti()` — ETI final con penalizaciones configurables
- [x] `weights.yaml` — pesos editables sin tocar código
- [x] Calibración de línea base con datos reales

### CLI y API
- [x] `cli.py` — `eti analyze <correo.eml>` con output Rich (panel + tabla + razones)
- [x] `cli.py` — flags: `--no-enrich`, `--json`, `--verbose`, `--org`, `--sigs`
- [x] `cli.py` — auto-detección de firmas desde `data/baselines/`
- [x] `cli.py` — `eti build-signature` para compilar perfiles desde muestras
- [x] `cli.py` — `eti cache-stats` — estadísticas del cache RDAP
- [x] `cli.py` — `eti version`
- [x] `api.py` — FastAPI `GET /` (health), `POST /analyze` (análisis completo con auto-mapeo)
- [x] `api.py` — CORS abierto para desarrollo local
- [x] `api.py` — Swagger docs en `/docs`, ReDoc en `/redoc`

### Tests
- [x] `test_traceroute.py` — 8 tests (parser + ordering + integración .eml)
- [x] `test_auth.py` — 8 tests (parser + scoring)
- [x] `test_scoring.py` — 8 tests (ETI + integración end-to-end)
- [x] `test_enrichment.py` — tests de ASN classification, ASNs chilenos y cache SQLite
- [x] `test_msgid.py` — tests de extracción, detección de ESPs y scoring de firmas
- [x] Fixtures: `sample_trusted.eml`, `sample_suspicious.eml`

---

## `data-curator` — Pipeline ETL forense

### Esquema de datos
- [x] `schema.py` — `CuratedEmail`: esquema JSONL de salida (PII hasheada)
- [x] `schema.py` — `ReceivedHopRaw`: hops sin enriquecimiento (para core-framework)
- [x] Campos de metadatos: `source_dataset`, `label`, `keyword_matches`, `curated_at`

### Anonimización
- [x] `anonymize.py` — `hash_pii()` — SHA-256 + salt desde `ETI_SALT`
- [x] `anonymize.py` — `extract_domain()` — dominio sin hashear (información pública)
- [x] `anonymize.py` — `hash_subject()` — hash del asunto
- [x] `anonymize.py` — advertencia si `ETI_SALT` no está definida
- [x] `anonymize.py` — `reset_salt_cache()` — útil para tests

### Ingesta y filtros
- [x] `ingest.py` — `keyword_filter()` — filtro por keywords en subject/from/to
- [x] `ingest.py` — `domain_filter()` — filtro por dominios del remitente
- [x] `ingest.py` — `date_range_filter()` — filtro por rango de fechas
- [x] `ingest.py` — `combine_filters()` — AND lógico de múltiples filtros
- [x] `ingest.py` — `iter_eml_directory()` — iterador recursivo de `.eml`
- [x] `ingest.py` — `iter_mbox()` — iterador de `.mbox`
- [x] `ingest.py` — `export_jsonl()` — exportación JSONL con contador

### Tests
- [x] `tests/test_curation.py` — tests de hashing (determinismo, salting), filtros y esquema JSONL
- [x] `tests/test_imap_downloader.py` — tests de descarga IMAP con control de unicidad

---

## `thunderbird-validator` — Extensión WebExtension
 
-- [x] `manifest.json` — Manifest V3 (Google Chrome, Edge, Brave, Thunderbird/Firefox)
-- [x] `background.js` — Service worker que coordina estado y notificaciones del sistema
-- [x] `content.js` & `main-world.js` — Inyección en webmails (Gmail y Outlook Web) e intercepción de cabeceras
-- [x] `popup/popup.html` + `popup/popup.js` — UI interactiva del Trust Score con velocímetro
-- [x] Badge visual: verde ($\ge 70$), amarillo ($[40, 70)$), rojo ($< 40$) según ETI
-- [x] Breakdown analítico de los 3 vectores (ASN, Message-ID, Criptografía) en modal
-- [x] Documentar instalación en `documentation/manual-usuario/extension.md`
-- [x] Tests manuales con correos reales en interfaces Webmail
-- [x] README con especificación técnica
-
----
-
-## `web-email-validator-priv` — Landing y Visualización Agregada
-
-- [x] Diseño de landing estática en React + TypeScript + Vite + Tailwind CSS
-- [x] Sección: formulación teórica y propuesta de valor del ETI
-- [x] Sección: métricas agregadas por sector (Banca, Retail, Telecom, Servicios Públicos)
-- [x] Gráficos interactivos de distribución de confianza ETI
-- [x] Enlace a documentación de instalación y API de `core-framework`
-- [x] Build de producción generado (`dist/`)
-
----
-
-## `documentation` — Documentación académica
-
-- [x] `bitacora-semanal.md` — bitácora con avance semanal 1 a 8 cerrada
-- [x] `tasks.md` — este archivo actualizado
-- [x] `referencias/datasets.md` — datasets usados y cómo descargarlos
-- [x] `referencias/papers-rfcs.md` — papers, RFCs y consideraciones Ley 19.628
-- [x] `manual-usuario/cli.md` — cómo instalar y usar `core-framework` por CLI
-- [x] `manual-usuario/extension.md` — cómo instalar y utilizar la extensión WebExtension
-- [x] `diagramas/arquitectura.md` — diagrama de flujo de datos y componentes
-- [x] `Doc-Latex/anteproyecto.tex` — informe técnico y formal en LaTeX (31 págs, 14 anexos)
-- [x] Bitácora de curación y balance ético-legal en `anteproyecto.tex` y bitácoras
-
----
-
-## `.github` — Organización
-
-- [x] `profile/README.md` — README institucional de la organización
-- [x] Configuración de flujos de trabajo e integración continua
-
----
-
-## Análisis y resultados (transversal)
-
-- [x] Ejecutar pipeline completo sobre Enron Corpus: curar → analizar → ETI
-- [x] Ejecutar pipeline completo sobre Kaggle y Nazario Phishing datasets
-- [x] Construir línea base de organizaciones internacionales (Google, Microsoft, Amazon SES)
-- [x] Construir catálogo de 62 líneas base de organizaciones chilenas e internacionales
-- [x] Tabla comparativa: ETI y varianza por sector económico (7 sectores)
-- [x] Análisis experimental de falsos positivos (0.81%) y falsos negativos (1.60%) sobre 25.683 muestras
-- [x] Documentar limitaciones, vectores adversariales (IDN homographs, cloud migrations) y mitigaciones
-
----
-
-## Conteo de tareas
-
-| Estado | Count |
-|--------|-------|
-| Completadas `[x]` | 118 |
-| Descartadas `[-]` | 2 |
-| Pendientes `[ ]` | 0 |
-| **Total** | **120** |
