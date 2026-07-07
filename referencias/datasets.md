# Referencias — Datasets

## Datasets usados en el proyecto

---

### 1. Enron Corpus

| Campo | Detalle |
|-------|---------|
| **Descripción** | ~500,000 correos corporativos reales de empleados de Enron Energy (2001) |
| **Tipo** | `.eml` sin extensión, organizados en `maildir/usuario/carpeta/` |
| **Tamaño** | ~2.6 GB comprimido |
| **Etiqueta** | `legitimate` (correos corporativos reales) |
| **Uso en ETI** | Calibración del parser de headers, construcción de firmas de Message-ID |
| **Limitación** | Correos del año 2001 — infraestructura de red muy diferente a la actual |

**Descarga:**
```bash
wget https://www.cs.cmu.edu/~enron/enron_mail_20150507.tar.gz
tar -xzf enron_mail_20150507.tar.gz
# Resultado: enron_mail_20150507/maildir/
```

**Ingesta con data-curator:**
```bash
ETI_SALT=mi_secreto uv run curate ingest \
 --source enron \
 --input /ruta/enron_mail_20150507/ \
 --max 10000 \
 --out data/enron.jsonl
```

---

### 2. Phishing Email Dataset (Kaggle)

| Campo | Detalle |
|-------|---------|
| **Descripción** | ~18,000 correos etiquetados (Safe Email / Phishing Email) |
| **Tipo** | CSV con columnas `Email Type` y `Email Text` |
| **Tamaño** | ~30 MB |
| **Etiqueta** | `phishing` / `legitimate` |
| **URL** | https://www.kaggle.com/datasets/subhajournal/phishingemails |
| **Uso en ETI** | Ground truth para validar el algoritmo ETI |
| **Limitación** | Solo body de correo, sin headers SMTP reales → útil para etiquetas, no para traceroute |

**Descarga:**
```bash
# Requiere cuenta Kaggle + API key
pip install kaggle
kaggle datasets download -d subhajournal/phishingemails
unzip phishingemails.zip
```

**Ingesta con data-curator:**
```bash
ETI_SALT=mi_secreto uv run curate ingest \
 --source kaggle \
 --input Phishing_Email.csv \
 --csv-text-col "Email Text" \
 --csv-label-col "Email Type" \
 --out data/kaggle.jsonl
```

---

### 3. SpamAssassin Public Corpus

| Campo | Detalle |
|-------|---------|
| **Descripción** | ~6,000 correos etiquetados (spam/ham) con headers SMTP completos |
| **Tipo** | Archivos `.eml` individuales |
| **Tamaño** | ~60 MB |
| **Etiqueta** | `spam` / `legitimate` |
| **URL** | https://spamassassin.apache.org/old/publiccorpus/ |
| **Uso en ETI** | **Preferido** — tiene headers Received: reales para análisis de traceroute |

**Descarga:**
```bash
wget https://spamassassin.apache.org/old/publiccorpus/20030228_easy_ham.tar.bz2
wget https://spamassassin.apache.org/old/publiccorpus/20030228_spam.tar.bz2
tar -xjf 20030228_easy_ham.tar.bz2
tar -xjf 20030228_spam.tar.bz2
```

**Ingesta con data-curator:**
```bash
# Ham (legítimo)
ETI_SALT=mi_secreto uv run curate ingest \
 --input easy_ham/ --label legitimate --out data/spamassassin.jsonl

# Spam
ETI_SALT=mi_secreto uv run curate ingest \
 --input spam/ --label phishing --out data/spamassassin.jsonl --append
```

---

### 4. Muestra local sectorial (Banca/Retail chileno)

| Campo | Detalle |
|-------|---------|
| **Descripción** | Correos transaccionales reales de banca/retail chileno |
| **Tipo** | `.eml` exportados de cliente de correo |
| **Etiqueta** | `legitimate` (correos transaccionales reales) |
| **Estado** | **Pendiente** — acceso aún no confirmado |
| **Privacidad** | Requiere consentimiento + aplicar anonimización completa antes de cualquier procesamiento |

> [!IMPORTANT]
> Si se consigue muestra local: aplicar **inmediatamente** `curate ingest` con `ETI_SALT` para anonimizar. 
> **NUNCA** almacenar los `.eml` originales en el repositorio ni en ningún sistema compartido.

---

## Recomendación de prioridad

Para el objetivo de la tesis (caracterización de infraestructura):

1. **SpamAssassin** — primero, por tener headers SMTP reales
2. **Enron** — segundo, para calibrar parsers con volumen alto
3. **Kaggle phishing** — para ground truth de etiquetas
4. **Muestra local** — si se consigue, aporta la dimensión chilena que diferencia la tesis
