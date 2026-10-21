# Manual de Usuario — Extensión WebExtension (thunderbird-validator / webmail)

## Descripción

La extensión **ETI - Email Trust Index Validator** (ubicada en el repositorio `thunderbird-validator/`) es una extensión compatible con navegadores Chromium (Chrome, Edge, Brave) y Mozilla Firefox/Thunderbird basada en **Manifest V3**. Su propósito es inspeccionar en tiempo real los metadatos de enrutamiento y autenticación criptográfica de los correos abiertos en interfaces Webmail (Gmail y Outlook Web), enviándolos a la API local de inferencia (`POST http://localhost:8000/analyze`) y desplegando una insignia visual (*badge*) interactiva con el puntaje ETI y el desglose de sus tres vectores.

---

## Arquitectura y Componentes

1. **Content Script (`content.js` & `main-world.js`):**
   - Inyectado en `mail.google.com` y `outlook.live.com`.
   - Intercepta la estructura DOM del mensaje visualizado para capturar el menú de cabeceras completas (*"Mostrar original"* / *"Ver origen del mensaje"*).
   - Inyecta un indicador de confianza visual en la cabecera del correo con código de colores según el estrato:
     - 🟢 **Confiable ($\text{ETI} \ge 70$):** Verde esmeralda.
     - 🟡 **Precaución ($40 \le \text{ETI} < 70$):** Amarillo ámbar.
     - 🔴 **Crítico ($\text{ETI} < 40$):** Rojo carmesí.

2. **Background Service Worker (`background.js`):**
   - Coordina el almacenamiento de estado efímero y la comunicación entre el content script y el popup.
   - Emite notificaciones de sistema ante correos clasificados en nivel Crítico con alta probabilidad de suplantación.

3. **Panel Popup (`popup/popup.html` & `popup.js`):**
   - Despliega un velocímetro/indicador circular con el score ETI global $[0, 100]$.
   - Muestra el desglose analítico de los 3 vectores:
     - **Topología de Red (ASN):** Saltos detectados, ESPs verificados y porcentaje de coherencia.
     - **Huella de Message-ID:** Formato sintáctico observado frente al perfil institucional $\mathcal{S}_{\text{org}}$.
     - **Alineación Criptográfica:** Estado de validación SPF, DKIM y DMARC.
   - Lista explicable de penalizaciones o advertencias aplicadas.

---

## Requisitos Previos

1. **API Local de Inferencia Activa:**
   La extensión consume el backend `core-framework` en el puerto 8000.
   ```bash
   cd core-framework
   uv run uvicorn eti_core.api:app --reload --port 8000
   ```
   Verifica en tu navegador que `http://localhost:8000/` responda:
   ```json
   {"service":"eti-core","version":"1.0.0","status":"healthy"}
   ```

---

## Instalación en Navegadores

### Google Chrome / Chromium / Edge / Brave

1. Abre el navegador y dirígete a `chrome://extensions/` (o `edge://extensions/`).
2. Activa el interruptor **"Modo de desarrollador"** (*Developer mode*) en la esquina superior derecha.
3. Haz clic en el botón **"Cargar descomprimida"** (*Load unpacked*).
4. Selecciona el directorio `Email-Trust/thunderbird-validator/`.
5. La extensión quedará instalada y visible en la barra de herramientas del navegador.

### Mozilla Firefox / Thunderbird

1. En Firefox, ingresa a `about:debugging#/runtime/this-firefox`.
2. Haz clic en **"Cargar complemento temporal..."** (*Load Temporary Add-on...*).
3. Selecciona el archivo `thunderbird-validator/manifest.json`.

---

## Flujo de Uso

1. Inicia sesión en tu cuenta de correo corporativa o personal en **Gmail** o **Outlook Web**.
2. Abre cualquier correo en la bandeja de entrada.
3. La extensión detectará automáticamente la apertura del mensaje y realizará la consulta a `http://localhost:8000/analyze`.
4. Observarás la tarjeta o insignia ETI incrustada junto a los datos del remitente:
   - Haz clic sobre la insignia o sobre el ícono de la extensión en la barra del navegador para desplegar el modal interactivo con el desglose forense detallado.
