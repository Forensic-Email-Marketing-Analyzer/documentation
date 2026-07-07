# Diagrama de Arquitectura — Email Trust Index (ETI)

## Flujo de datos completo

```
┌─────────────────────────────────────────────────────────────────────┐
│                         FUENTES DE DATOS                           │
├──────────────┬──────────────────┬──────────────────────────────────┤
│ Enron Corpus │ Kaggle Phishing  │  Correos locales (Banca/Retail)  │
│  (.mbox)     │    (.csv)        │      (.eml)                      │
└──────┬───────┴────────┬─────────┴──────────────┬───────────────────┘
       │                │                         │
       └────────────────┼─────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    data-curator                                     │
│                                                                     │
│  ┌─────────────┐   ┌──────────────┐   ┌───────────────────────┐   │
│  │  ingest.py  │   │anonymize.py  │   │    schema.py          │   │
│  │             │──►│              │──►│                       │   │
│  │ Lee .eml/   │   │ Hashea PII   │   │ CuratedEmail (Pydantic)   │
│  │ .mbox/.csv  │   │ SHA-256+salt │   │ - from_hash           │   │
│  │             │   │ Descarta body│   │ - sender_domain       │   │
│  │ Filtros:    │   │              │   │ - received_hops[]     │   │
│  │ keywords ✓  │   │ ETI_SALT=env │   │ - auth_results_raw    │   │
│  │ dominio ✓   │   │              │   │ - label (si existe)   │   │
│  │ fecha ✓     │   │              │   │                       │   │
│  └─────────────┘   └──────────────┘   └───────────┬───────────┘   │
│                                                    │               │
│                                         export_jsonl()             │
└────────────────────────────────────────────────────┼───────────────┘
                                                     │
                                              JSONL (una línea por correo)
                                              data/out.jsonl
                                                     │
                                                     ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    core-framework                                   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                       models.py                             │   │
│  │  Hop · AuthResult · EmailHeaders · TrustScore · Breakdown  │   │
│  └──────────────────────────────────────────────────────────── ┘   │
│                              ▲                                     │
│              ┌───────────────┼──────────────────┐                  │
│              │               │                  │                  │
│  ┌───────────┴──┐  ┌────────┴──────┐  ┌────────┴──────────────┐   │
│  │ traceroute/  │  │    auth/      │  │      msgid/           │   │
│  │              │  │               │  │                       │   │
│  │ parser.py    │  │spf_dkim_      │  │ extractor.py          │   │
│  │ Parsea cada  │  │dmarc.py       │  │ Descompone MsgID      │   │
│  │ Received:    │  │               │  │                       │   │
│  │              │  │ Lee           │  │ signature.py          │   │
│  │ ordering.py  │  │ Authentication│  │ Firma por org         │   │
│  │ Ordena hops  │  │ -Results      │  │ Score de similitud    │   │
│  │ Detecta      │  │               │  │                       │   │
│  │ anomalías    │  │ sub-score     │  │ sub-score             │   │
│  │              │  │ auth 0–1      │  │ msgid 0–1             │   │
│  └──────┬───────┘  └──────┬────────┘  └────────┬──────────────┘   │
│         │                 │                     │                  │
│         │  enrichment/    │                     │                  │
│         │  ┌──────────────┴──┐                  │                  │
│         │  │ rdap_client.py  │                  │                  │
│         ├─►│ IP → ASN → org  │                  │                  │
│         │  │ + cache.py      │                  │                  │
│         │  │ + asn_lookup.py │                  │                  │
│         │  └─────────────────┘                  │                  │
│         │      sub-score asn 0–1                │                  │
│         └──────────────────┬────────────────────┘                  │
│                            │                                        │
│                            ▼                                        │
│              ┌─────────────────────────┐                           │
│              │      scoring/eti.py     │                           │
│              │                         │                           │
│              │ ETI = asn×0.4 +         │                           │
│              │       msgid×0.3 +       │                           │
│              │       auth×0.3          │                           │
│              │                         │                           │
│              │ - penalizaciones        │                           │
│              │ - pesos desde YAML      │                           │
│              └───────────┬─────────────┘                           │
│                          │ TrustScore                              │
│                 ┌────────┴────────┐                                │
│                 │                 │                                 │
│              cli.py           api.py                               │
│           (terminal)       (FastAPI REST)                          │
└─────────────────────────────────────────────────────────────────────┘
                                 │
                    ┌────────────┴───────────────┐
                    │                            │
                    ▼                            ▼
        ┌─────────────────────┐      ┌──────────────────────┐
        │ thunderbird-validator│      │ web-email-validator  │
        │  (extensión)        │      │  (landing)           │
        │                     │      │                      │
        │ - Lee headers del   │      │ - Muestra ETI        │
        │   correo abierto    │      │   promedio por sector│
        │ - POST /analyze     │      │ - Gráficos estáticos │
        │ - Badge ETI visible │      │ - Sin análisis en    │
        │                     │      │   tiempo real        │
        └─────────────────────┘      └──────────────────────┘
```

---

## Secuencia de análisis de un correo

```
1. Usuario tiene correo.eml
       │
2. data-curator procesa: lee headers, descarta body, hashea PII
       │ CuratedEmail JSONL
3. core-framework lee CuratedEmail
       │
4. traceroute/parser.py:  Received: → [Hop, Hop, Hop]
       │
5. traceroute/ordering.py: ordena cronológicamente, detecta anomalías
       │
6. enrichment/rdap_client.py: cada IP → ASN (con cache)
       │
7. enrichment/asn_lookup.py: ASN → clasificación (KNOWN_ESP / UNKNOWN)
       │
8. auth/spf_dkim_dmarc.py: Authentication-Results → AuthResult
       │
9. msgid/extractor.py + signature.py: Message-ID → score vs firma org
       │
10. scoring/eti.py: combina sub-scores → ETI final (0–100) + breakdown
       │
11. Output: cli.py (tabla Rich) o api.py (JSON)
```

---

## Mapa de dependencias entre archivos

```
cli.py, api.py
    └── scoring/eti.py
            ├── models.py (TrustScore, ScoreBreakdown)
            ├── auth/spf_dkim_dmarc.py (auth_score)
            │       └── models.py (AuthResult, AuthStatus)
            ├── traceroute/ (compute_asn_score)
            │       ├── parser.py
            │       │       └── models.py (Hop)
            │       └── ordering.py
            │               └── models.py (HopClassification)
            ├── enrichment/ (enrich_hops)
            │       ├── rdap_client.py
            │       │       ├── cache.py
            │       │       └── asn_lookup.py
            │       └── models.py (HopClassification)
            └── msgid/ (score_against_signature)
                    ├── extractor.py
                    └── signature.py (OrgSignature)
```
