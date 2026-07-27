# MediAssist — Agente de IA Hospitalario

Agente conversacional que responde preguntas sobre información hospitalaria (médicos, especialidades, estudios, precios y preguntas frecuentes) a partir de una base de datos en Excel, usando un modelo de lenguaje (Gemini) orquestado con n8n, con backend en FastAPI desplegado en la nube (Render) y frontend en React.

## Descripción general

MediAssist es un asistente virtual para un hospital ficticio. El usuario conversa de forma natural (vía un chat en React) y el agente responde usando información real extraída de un archivo Excel con datos de médicos, estudios, costos y preguntas frecuentes. El agente puede:

- Responder preguntas sobre estudios médicos (precio, preparación, ayuno, duración).
- Buscar médicos disponibles por especialidad.
- Consultar precios de servicios.
- Responder preguntas frecuentes del hospital (horarios, pagos, políticas de visita).
- Agendar, consultar y cancelar citas médicas de forma conversacional.
- Mantener el contexto de la conversación (memoria) y tolerar errores de escritura o ambigüedad, pidiendo confirmación cuando es necesario.

## Arquitectura
React (Frontend)
│
▼
FastAPI (Backend, desplegado en Render)
│ lee datos de un Excel (médicos, estudios, costos, FAQ)
│ expone endpoints REST (/api/estudios, /api/medicos, /api/precios, /api/faq/buscar, /api/citas)
▼
n8n Cloud (Webhook → AI Agent)
│ AI Agent con:
│ - Modelo: Google Gemini
│ - Memory: memoria conversacional por sesión (session_id)
│ - Tools: llaman a los endpoints de FastAPI según la intención detectada por Gemini
▼
Respuesta natural al usuario


**Decisión de diseño clave:** en vez de un router de reglas fijas en Python que intenta adivinar la intención del usuario antes de llamar al modelo, la detección de intención y el manejo de contexto conversacional se delegan al propio AI Agent de n8n (Gemini + Memory + Tools). Esto permite que el agente entienda preguntas con errores de escritura, cambios de tema, y pida confirmación cuando hay ambigüedad — comportándose como un asistente conversacional real en vez de un sistema de reglas rígidas.

## Tecnologías utilizadas

- **Python / FastAPI** — backend y exposición de endpoints REST sobre los datos del hospital.
- **Pandas / OpenPyXL** — lectura y procesamiento del archivo Excel con la base de datos del hospital.
> Los datos del hospital se procesan con **pandas**, la misma librería estándar para leer tanto Excel como CSV. En `data/` se incluyen tanto el archivo Excel original como una exportación en **CSV** de cada tabla (`medicos.csv`, `costos.csv`, `estudios.csv`, `preguntas_frecuentes.csv`), para dejar disponible el formato de documento explícitamente solicitado por el reto.
- **n8n Cloud** — orquestación del agente (AI Agent, memoria conversacional, Tools).
- **Google Gemini** — modelo de lenguaje que interpreta la intención del usuario y genera las respuestas.
- **React + Vite** — interfaz de usuario del chat y del formulario de citas.
- **Render** — despliegue del backend en la nube (Web Service, plan gratuito).
- **python-dotenv** — manejo de variables de entorno / configuración sensible.

## Instrucciones para ejecutar el proyecto

### Requisitos previos
- Python 3.11+
- Node.js 18+
- Cuenta de n8n Cloud con un workflow configurado (Webhook + AI Agent + Gemini + Tools)
- API Key de Google Gemini (desde [aistudio.google.com](https://aistudio.google.com))

### 1. Clonar el repositorio
```bash
git clone https://github.com/Andreihvz/mediassist-agente-hospitalario.git
cd mediassist-agente-hospitalario
```

### 2. Backend (FastAPI)
```bash
python -m venv venv
venv\Scripts\Activate.ps1        # Windows
pip install -r requirements.txt
```

Crea un archivo `.env` en la raíz (usa `.env.example` como referencia) con tus propias URLs de webhooks de n8n:

URL_CHAT=https://tu-instancia.n8n.cloud/webhook/tu-webhook-chat
URL_GUARDAR_CITA=https://tu-instancia.n8n.cloud/webhook/tu-webhook-cita
URL_CONSULTAR_CITA=https://tu-instancia.n8n.cloud/webhook/tu-webhook-consulta


Corre el servidor:
```bash
uvicorn backend.main:app --reload
```

Documentación interactiva disponible en `http://127.0.0.1:8000/docs`.

### 3. Frontend (React)
```bash
cd frontend
npm install
npm run dev
```

Disponible en `http://localhost:5173`.

### 4. n8n
El workflow de n8n necesita:
- Un nodo **Webhook** que reciba `{ "mensaje": "...", "sesion_id": "..." }`.
- Un nodo **AI Agent** conectado a un modelo **Google Gemini Chat Model**.
- Un nodo de **Memory** (Simple Memory / Window Buffer) usando `sesion_id` como clave de sesión.
- **Tools** tipo HTTP Request apuntando a los endpoints del backend:
  - `GET /api/estudios`
  - `GET /api/medicos?especialidad=`
  - `GET /api/precios?servicio=`
  - `GET /api/faq/buscar?query=`
  - `POST /api/citas`
  - `GET /api/citas/{folio}`
  - `PUT /api/citas/{folio}/cancelar`

## Ejemplos de preguntas y respuestas

**Pregunta:** ¿Cuánto cuesta una resonancia magnética?
**Respuesta:** El agente consulta el precio real en la base de datos y responde con el costo exacto, la duración y si requiere ayuno o preparación previa.

**Pregunta:** Electroradiograma (con error de escritura)
**Respuesta:** El agente detecta la similitud con "electrocardiograma", pregunta para confirmar en vez de asumir, y una vez confirmado da el precio real.

**Pregunta:** ¿Tienen cardiólogos disponibles?
**Respuesta:** Devuelve los médicos de cardiología disponibles con su consultorio, tomado directamente del Excel.

**Pregunta:** ¿Cuál es el horario de visitas?
**Respuesta:** Combina información de horario del hospital y política de acompañantes desde las preguntas frecuentes, en una respuesta natural.

**Pregunta:** Quiero agendar una cita con cardiología
**Respuesta:** El agente pide de forma conversacional los datos necesarios (nombre, teléfono, médico, fecha, hora) y al confirmar registra la cita, devolviendo un folio real.

**Pregunta:** Quiero cancelar mi cita, folio CIT-XXXXXXXXXXXXXX
**Respuesta:** Verifica el folio contra los registros y confirma la cancelación, o informa si no lo encuentra.

## Despliegue en la nube

El backend está desplegado en **Render** y disponible públicamente en:

**https://mediassist-agente-hospitalario.onrender.com**

Documentación interactiva en vivo: **https://mediassist-agente-hospitalario.onrender.com/docs**

![Backend desplegado en Render](docs/deploy-render.png)

> Nota: el plan gratuito de Render puede "dormir" el servicio tras inactividad; la primera solicitud después de un periodo sin uso puede tardar unos segundos en responder mientras el servicio despierta.

## Notas adicionales

El repositorio también incluye un prototipo adicional (`app/app.py`) construido con Streamlit como interfaz alternativa de chat, desarrollado como parte del proceso de exploración del proyecto, no forma parte de la arquitectura principal evaluada.