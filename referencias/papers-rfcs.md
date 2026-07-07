# Referencias — Papers, RFCs y Estándares

## RFCs (Request for Comments) — Estándares de correo

| RFC | Título | Relevancia para ETI |
|-----|--------|---------------------|
| **RFC 5321** | Simple Mail Transfer Protocol (SMTP) | Define el protocolo de transferencia. La cadena de `Received:` es el corazón del traceroute. |
| **RFC 5322** | Internet Message Format | Define el formato de los headers. Explica `Message-ID`, `From`, `Date`, etc. |
| **RFC 7208** | Sender Policy Framework (SPF) | Cómo funciona SPF. Necesario para entender los resultados del parser. |
| **RFC 6376** | DomainKeys Identified Mail (DKIM) | Firma criptográfica de correos. El parser extrae el resultado pre-calculado. |
| **RFC 7489** | Domain-based Message Authentication (DMARC) | Política de qué hacer con fallos de SPF/DKIM. |
| **RFC 7601** | Message Header Field for Indicating Message Authentication Status | Define el header `Authentication-Results` que parsea `auth/spf_dkim_dmarc.py`. |
| **RFC 8617** | Authenticated Received Chain (ARC) | Extensión para correos reenviados. Semana 6 — `ARC-Authentication-Results`. |

**Lectura recomendada para el informe:**
- RFC 5321 §4.4 — Trace Information (la sección específica de `Received:`)
- RFC 7601 §2.7 — Syntax of the Header Field

---

## Papers académicos

### Spoofing y detección de phishing por headers

**[1] Lara Díaz et al. — Message-ID Fingerprinting**
- Metodología base para la firma de Message-ID por organización
- Clave: el local-part del Message-ID tiene estructura determinista por organización
- Usado en: `msgid/extractor.py`, `msgid/signature.py`

**[2] Anti-Phishing Working Group (APWG) — Phishing Activity Trends Reports**
- URL: https://apwg.org/resources/apwg-reports/
- Datos estadísticos de phishing para contextualizar la hipótesis
- Reportes trimestrales gratuitos

**[3] Google / Yahoo 2024 — Email Sender Requirements**
- Google: https://support.google.com/mail/answer/81126
- Yahoo: https://senders.yahooinc.com/
- **Contexto crítico**: desde Feb 2024, DKIM + SPF + DMARC son obligatorios para enviar a Gmail/Yahoo
- Impacto en el ETI: correos legítimos actuales deberían tener auth perfecta

**[4] Jakobsson & Myers — Phishing and Countermeasures (Wiley, 2006)**
- Libro de referencia sobre técnicas de spoofing histórico
- Relevante para el marco teórico del anteproyecto

---

## Políticas de proveedores (ESP)

| Proveedor | Política | URL |
|-----------|----------|-----|
| Google/Gmail | DKIM + SPF + DMARC obligatorio (>5000 mails/día) | https://support.google.com/mail/answer/81126 |
| Yahoo/AOL | Ídem | https://senders.yahooinc.com/ |
| Microsoft 365 | Configuración recomendada | https://learn.microsoft.com/en-us/microsoft-365/security/office-365-security/email-authentication-about |
| Amazon SES | Guía de autenticación | https://docs.aws.amazon.com/ses/latest/dg/email-authentication-methods.html |

---

## Herramientas y servicios usados

| Herramienta | Uso | URL |
|-------------|-----|-----|
| `ipwhois` (Python) | Consulta RDAP/WHOIS para resolución IP→ASN | https://pypi.org/project/ipwhois/ |
| `pydantic` | Validación de datos y contratos entre módulos | https://docs.pydantic.dev/ |
| `typer` | Framework CLI | https://typer.tiangolo.com/ |
| `fastapi` | Framework API REST | https://fastapi.tiangolo.com/ |
| `uv` | Gestor de paquetes Python moderno | https://docs.astral.sh/uv/ |
| bgp.he.net | Verificación manual de ASNs | https://bgp.he.net/ |
| MXToolbox | Verificación SPF/DKIM/DMARC | https://mxtoolbox.com/ |
| Mail Header Analyzer | Análisis de headers | https://mxtoolbox.com/EmailHeaders.aspx |

---

## Ley 19.628 — Protección de datos personales (Chile)

**Contexto:** El proyecto maneja correos electrónicos que contienen datos personales (nombres, emails, IPs).

**Principios aplicados:**
1. **Finalidad**: solo se procesan para investigación forense de infraestructura, no para análisis de contenido.
2. **Minimización**: el body del correo se descarta inmediatamente al leer el archivo.
3. **Seguridad**: PII hasheada con SHA-256 + salt antes de cualquier almacenamiento.
4. **No transferencia**: ningún correo real sale del entorno de desarrollo local.

**Referencia:** https://www.bcn.cl/leychile/navegar?idNorma=141599
