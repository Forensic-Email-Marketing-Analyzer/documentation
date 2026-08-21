# Bitácora Semanal — Proyecto ETI (Email Trust Index)

**Práctica I — UDP · 210 hrs · 8 semanas**  
**Inicio:** 15/06/2026 · **Hoy:** 07/07/2026 (Semana 4)  
**Repositorio raíz:** `Email-Trust/`

> Esta bitácora registra el avance real semana a semana.  
> `[x]` = completado | `[ ]` = pendiente | `[/]` = en progreso | `[-]` = descartado

---

## Semana 1 (15/06–21/06) — Definición y fuentes [COMPLETADA]

**Objetivo:** Estado del arte, selección de datasets, esquema de datos, creación de repos.

- [x] Revisión RFC 5321 (protocolo SMTP), RFC 5322 (formato de mensajes)
- [x] Revisión políticas anti-spam Google/Yahoo 2024 (DKIM/SPF obligatorio)
- [x] Selección de datasets: Enron Corpus + Kaggle phishing
- [x] Definir esquema JSON de intercambio entre `data-curator` y `core-framework`
- [x] Crear los 6 repositorios en la organización GitHub
- [x] Estructura de carpetas y READMEs iniciales

**Notas:** El enfoque central es la caracterización forense de infraestructura, no detección de spam tradicional. La hipótesis diferenciadora es que Banca/Retail chileno usa infraestructura diferenciada por segmento (Premium vs. Estándar).

---

## Semana 2 (22/06–28/06) — Arranque de curación y parsers [COMPLETADA]

**Objetivo:** Primer pipeline de ingesta, esqueleto de traceroute.

- [x] `data-curator`: parser de `.eml`/`.mbox` a estructura intermedia
- [x] `data-curator`: primer pase de hashing de PII (SHA-256 + salt)
- [x] `core-framework`: esqueleto del módulo `traceroute/`
- [x] Integración de Enron Corpus como set de calibración inicial

---

## Semana 3 (29/06–05/07) — Consolidación parsers y anonimización [COMPLETADA]

**Objetivo:** Cerrar pipeline de anonimización, completar traceroute.

- [x] Pipeline de anonimización cerrado (Ley 19.628: cero body, hashing consistente)
- [x] `traceroute/`: reconstrucción cronológica completa
- [x] Detección de saltos faltantes/anómalos implementada
- [x] Inicio de recolección de muestra local sectorial (pendiente acceso real)

---

## Semana 4 (06/07–12/07) — Infraestructura completa + Data curator v1 [EN PROGRESO]

**Objetivo:** Dejar ambos repos core operativos con tests.

### `core-framework` — COMPLETADO
- [x] Scaffold completo: `pyproject.toml`, estructura `src/`, `uv` configurado
- [x] `models.py` — Contratos Pydantic: `Hop`, `EmailHeaders`, `TrustScore`, `AuthResult`, `ScoreBreakdown`
- [x] `traceroute/parser.py` — Parser `Received:` tolerante (Google, Yahoo, Outlook, Amazon SES, Postfix)
- [x] `traceroute/ordering.py` — Ordenamiento cronológico + detección hops huérfanos
- [x] `auth/spf_dkim_dmarc.py` — Parser `Authentication-Results` (SPF/DKIM/DMARC)
- [x] `enrichment/cache.py` — Cache SQLite local con TTL configurable
- [x] `enrichment/asn_lookup.py` — Mapa de ASNs conocidos (Google, Microsoft, Amazon SES, Sendgrid)
- [x] `enrichment/rdap_client.py` — Cliente RDAP/WHOIS con retry exponencial
- [x] `msgid/extractor.py` — Extractor de componentes sintácticos de `Message-ID`
- [x] `msgid/signature.py` — `OrgSignature`: firma de organización y scoring de similitud
- [x] `scoring/eti.py` — Algoritmo ETI v1 (suma ponderada + penalizaciones, `weights.yaml`)
- [x] `cli.py` — CLI `eti analyze <correo.eml>` con output Rich
- [x] `api.py` — FastAPI `POST /analyze` (para thunderbird-validator)
- [x] `weights.yaml` — Pesos configurables sin tocar código
- [x] `tests/` — 24/24 tests pasando (traceroute, auth, scoring + integración)

### `data-curator` — COMPLETADO
- [x] Scaffold: `pyproject.toml`, estructura `src/`, `uv` configurado
- [x] `schema.py` — `CuratedEmail`: esquema de salida JSONL (sincronizado con `eti_core.models`)
- [x] `anonymize.py` — SHA-256 + `ETI_SALT`, dominio sin hashear, política IP conservadora
- [x] `ingest.py` — Filtro por keywords/dominio/fecha, `iter_eml_directory`, `iter_mbox`, `export_jsonl`
- [x] `sources/enron.py` — Loader Enron Corpus (maildir/)
- [x] `sources/kaggle.py` — Loader Kaggle CSV (columnas configurables)
- [x] `cli.py` — Comandos `curate ingest`, `curate stats`, `curate sample`
- [x] `.gitignore` agresivo: `data/`, `*.jsonl`, `*.mbox`, `*.csv` excluidos
- [x] `.env.example` — Plantilla para `ETI_SALT`
- [x] Smoke test CLI pasando

### `documentation` — EN PROGRESO
- [x] Bitácora semanal (este archivo)
- [x] `tasks.md` — Lista completa de tareas
- [x] `referencias/` — Referencias bibliográficas y datasets
- [ ] Bitácora de curación: qué datasets, cuántos correos, tasa de anonimización
- [ ] Avance metodológico semana 4

---

## Semana 5 (13/07–19/07) — Enriquecimiento + Message-ID firmas [COMPLETADA]

**Objetivo:** Enriquecimiento RDAP con datos reales, mapa de ASNs ampliado y firmas de organizaciones chilenas.

- [x] Probar `enrichment/rdap_client.py` con muestra de correos reales
- [x] Construir `OrgSignature` y catálogo de 30+ organizaciones (Gmail, Outlook, Amazon SES, BancoEstado, Banco de Chile, Santander, BCI, Falabella, Ripley, etc.)
- [x] `enrichment/`: mapa extendido de ASNs chilenos (Entel, Telefónica, GTD, Claro, VTR, Mundo, Banco de Chile, Santander, BancoEstado, BCI, Falabella)
- [x] `msgid/`: extractor robusto con soporte de UUID, timestamp compacto, epoch, hex block y prefijos
- [x] `msgid/`: suite completa de pruebas unitarias (`test_msgid.py` y `test_enrichment.py`)
- [x] Parser `Authentication-Results` validado con variantes de formato reales (Postfix, Exchange Online, Google)
- [x] `documentation`: metodología de caracterización y perfilamiento estadístico de Message-ID documentada
- [x] Tests unitarios y de integración de `data-curator` implementados y pasando (100%)

---

## Semana 6 (20/07–26/07) — Caracterización + Scoring v2 + API [COMPLETADA]

**Objetivo:** Línea base por organización, ETI ponderado v2, CLI con auto-detección y API REST con soporte de baselines.

- [x] Análisis consolidado: 31 firmas de línea base compiladas y estructuradas en `core-framework/data/baselines/`
- [x] `scoring/`: algoritmo ETI calibrado con desglose explicable y discriminación de anomalías estructurales
- [x] CLI `eti analyze`: auto-detección inteligente de la firma según el dominio del remitente y nuevo comando `eti build-signature`
- [x] API FastAPI (`POST /analyze`): mapeo dinámico de organizaciones a sus firmas base
- [x] `thunderbird-validator`: extensión WebExtension (Manifest V3) estructurada con inyección en webmails y consumo de `/analyze`
- [x] Pruebas de regresión: 35/35 tests en `core-framework` y 8/8 tests en `data-curator` pasando exitosamente
- [x] `documentation`: actualización del informe de avance y sincronización con el anteproyecto LaTeX

---

## Semana 7 (27/07–02/08) — Validación + Integración visible

**Objetivo:** ETI validado contra Ground Truth, extensión Thunderbird conectada al API.

- [ ] Validar ETI contra Ground Truth: medir falsos positivos/negativos
- [ ] Ajustar pesos del algoritmo tras validación
- [ ] Conectar `thunderbird-validator` al `core-framework` (via `POST /analyze`)
- [ ] UI de la extensión: badge Trust Score + breakdown de componentes
- [ ] `documentation`: redactar hallazgos — patrones encontrados, limitaciones, casos donde ETI falla

---

## Semana 8 (03/08–09/08) — Cierre e informe final

**Objetivo:** Congelar versiones, demo end-to-end, informe académico.

- [ ] Tag/release `core-framework` v1.0 y `data-curator` v1.0
- [ ] Pulir demo end-to-end: correo → extensión Thunderbird → Trust Score visible
- [ ] `web-email-validator-priv`: landing con resultados agregados (gráficos ETI por sector)
- [ ] Informe final en LaTeX (`documentation/informe-final/main.tex`)
- [ ] Preparar defensa/presentación oral

---

## Métricas del proyecto

| Semana | Hrs estimadas | Hitos clave |
|--------|--------------|-------------|
| 1-3 | ~70 hrs (ya invertidas) | Repos, datasets, parsers base |
| 4 | ~25 hrs | `core-framework` + `data-curator` completos |
| 5 | ~25 hrs | RDAP + firmas de organización |
| 6 | ~25 hrs | ETI ajustado, línea base real |
| 7 | ~30 hrs | Validación + thunderbird-validator |
| 8 | ~35 hrs | Demo + informe final + defensa |

## Riesgos activos

| Riesgo | Estado | Mitigación |
|--------|--------|-----------|
| Sin muestra local real (Banca/Retail) | Sin resolver | Dejar explícito en informe si no se consigue |
| Rate limits RDAP/WHOIS | Mitigado | Cache SQLite TTL 7 días implementado |
| Message-ID regex muy específico | Pendiente validar | OrgSignature basada en features, no regex cruda |
