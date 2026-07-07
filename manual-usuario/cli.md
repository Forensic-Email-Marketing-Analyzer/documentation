# Manual de Usuario — CLI `eti` (core-framework)

## Requisitos previos

- Python 3.11 o superior
- `uv` instalado:
 ```bash
 curl -LsSf https://astral.sh/uv/install.sh | sh
 source $HOME/.local/bin/env
 ```

---

## Instalación

```bash
cd core-framework
uv sync
```

Verifica que funciona:
```bash
uv run eti version
# eti-core v0.1.0
```

---

## Comando: `eti analyze`

Analiza un archivo `.eml` y calcula el Email Trust Index.

### Uso básico

```bash
uv run eti analyze correo.eml
```

### Opciones disponibles

| Opción | Default | Descripción |
|--------|---------|-------------|
| `--enrich / --no-enrich` | `--enrich` | Consultar RDAP para identificar ASNs. Sin esto, el score ASN será 0. |
| `--json` | desactivado | Output en formato JSON en lugar de tabla Rich |
| `--verbose` / `-v` | desactivado | Mostrar lista detallada de razones del score |
| `--org <id>` | ninguno | ID de organización para comparar con su firma de Message-ID |
| `--sigs <dir>` | ninguno | Directorio donde están los archivos `.json` de firmas de organización |

### Ejemplos

```bash
# Análisis rápido sin RDAP (instantáneo):
uv run eti analyze correo.eml --no-enrich

# Análisis completo con RDAP (tarda unos segundos por consultas de red):
uv run eti analyze correo.eml

# Output JSON (útil para scripts):
uv run eti analyze correo.eml --json > resultado.json

# Con razones detalladas:
uv run eti analyze correo.eml --no-enrich --verbose

# Comparar con firma de organización:
uv run eti analyze correo.eml --org bancochile --sigs ./firmas/
```

### Interpretar el output

```
 Email Trust Index 
 ETI: 82.5 / 100 ← Score final
 Status: TRUSTED ← trusted / suspicious / anomalous
 Message-ID: <abc@domain.cl> ← Identificador del correo
 Dominio: domain.cl ← Dominio del remitente


 Componente Score Peso
 
 ASN / Infraestructura 0.90 40% ← ¿La red es conocida?
 Message-ID Match 0.75 30% ← ¿El MsgID coincide con la firma?
 Auth SPF/DKIM/DMARC 1.00 30% ← ¿Autenticación correcta?

Hops: 3 total | 0 anómalos | 2 ESPs conocidos
```

**Rangos del ETI:**
- **70–100 (trusted):** Infraestructura consistente, autenticación correcta
- **40–69 (suspicious):** Algunas señales de advertencia
- **0–39 (anomalous):** Infraestructura sospechosa o autenticación fallida

---

## Comando: `eti cache-stats`

Muestra estadísticas del cache RDAP local.

```bash
uv run eti cache-stats
```

Output:
```
 Cache RDAP
 Stat Valor
 
 total_entries 245
 expired_entries 12
 valid_entries 233
 db_path /home/usuario/.eti_cache/rdap.db
```

---

## Iniciar la API REST

Para usar con la extensión de Thunderbird o scripts externos:

```bash
uv run uvicorn eti_core.api:app --host 127.0.0.1 --port 8000

# Documentación interactiva en:
# http://localhost:8000/docs
```

### Llamada de ejemplo

```bash
curl -X POST http://localhost:8000/analyze \
 -H "Content-Type: application/json" \
 -d '{
 "headers": {
 "message-id": "<abc@bancochile.cl>",
 "from": "notificaciones@bancochile.cl",
 "received": [
 "from smtp.bancochile.cl by mx.google.com with ESMTPS; Mon, 1 Jan 2024 12:00:00 +0000"
 ],
 "authentication-results": "mx.google.com; dkim=pass; spf=pass; dmarc=pass"
 }
 }'
```

---

## Ajustar pesos del ETI

Edita `weights.yaml` en la raíz del repo:

```yaml
weights:
 asn_consistency: 0.40 # Infraestructura de red
 msgid_match: 0.30 # Message-ID vs firma
 auth_validity: 0.30 # SPF/DKIM/DMARC

thresholds:
 trusted: 70 # ETI >= 70 → trusted
 suspicious: 40 # ETI 40-69 → suspicious

penalties:
 anomalous_hop_per_hop: 5.0 # Penalización por hop anómalo
 no_auth_results_header: 10.0 # Sin header Authentication-Results
 all_unknown_asns: 15.0 # Todos los ASNs desconocidos
```

---

## Ejecutar los tests

```bash
uv run pytest tests/ -v
# Resultado esperado: 24/24 tests pasando
```
