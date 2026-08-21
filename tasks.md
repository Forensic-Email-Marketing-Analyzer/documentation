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

- [ ] `manifest.json` — Manifest v2 (Thunderbird 102+)
- [ ] `background.js` — escucha correo abierto, extrae headers con `messenger.messages.getFull()`
- [ ] `src/api_client.js` — `POST` al endpoint FastAPI local
- [ ] `popup/popup.html` + `popup/popup.js` — UI del Trust Score
- [ ] Badge visual: verde/amarillo/rojo según ETI
- [ ] Breakdown de componentes en el popup
- [ ] Documentar instalación en Thunderbird (modo desarrollador)
- [ ] Tests manuales con correos reales en Thunderbird
- [ ] README con instrucciones de instalación

---

## `web-email-validator-priv` — Landing (AL FINAL)

- [ ] Diseño de landing estática
- [ ] Sección: problema/solución ETI
- [ ] Sección: métricas agregadas (ETI promedio por sector — estático desde resultados)
- [ ] Gráfico ETI por sector (generado desde `core-framework`, no en vivo)
- [ ] Enlace a instalación de `thunderbird-validator`
- [ ] README del proyecto

---

## `documentation` — Documentación académica

- [x] `bitacora-semanal.md` — bitácora con avance semanal
- [x] `tasks.md` — este archivo
- [x] `referencias/datasets.md` — datasets usados y cómo descargarlos
- [x] `referencias/papers-rfcs.md` — papers, RFCs y consideraciones Ley 19.628
- [x] `manual-usuario/cli.md` — cómo instalar y usar `core-framework` por CLI
- [ ] `manual-usuario/extension.md` — cómo instalar `thunderbird-validator`
- [x] `diagramas/arquitectura.md` — diagrama ASCII de flujo de datos entre repos
- [ ] `informe-final/main.tex` — informe final en LaTeX (semana 8)
- [ ] Bitácora de curación: qué datasets, cuántos correos, tasa de anonimización

---

## `.github` — Organización

- [ ] `profile/README.md` — README de la organización PternaSec
- [ ] `ISSUE_TEMPLATE/bug_report.md`
- [ ] `ISSUE_TEMPLATE/feature_request.md`
- [ ] `PULL_REQUEST_TEMPLATE.md`
- [ ] `workflows/ci.yml` — lint (ruff) + pytest en cada push

---

## Análisis y resultados (transversal)

- [ ] Ejecutar pipeline completo sobre Enron (semana 5): curar → analizar → ETI
- [ ] Ejecutar pipeline completo sobre Kaggle phishing (semana 5)
- [ ] Construir línea base de organizaciones internacionales (Google, Microsoft, Amazon) (semana 6)
- [ ] Construir línea base de organizaciones chilenas (si hay muestra) (semana 6)
- [ ] Tabla comparativa: ETI por sector/organización (semana 6)
- [ ] Análisis de falsos positivos/negativos (semana 7)
- [ ] Documentar casos donde el ETI falla (semana 7)

---

## Conteo de tareas

| Estado | Count |
|--------|-------|
| Completadas `[x]` | ~65 |
| Pendientes `[ ]` | ~55 |
| **Total** | **~120** |
