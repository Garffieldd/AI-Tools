# 🧠 Plantilla Maestra de Briefs para Proyectos IA

> **Instrucciones de uso:** Copia este archivo, renómbralo con el nombre de tu tarea (ej. `brief-scraper-leads.md`) y completa cada sección. Elimina los comentarios en cursiva antes de enviar a la IA.

---

## 📌 1. Título de la Tarea

**Nombre del proyecto / módulo:**
`[Ej: Pipeline de ingesta de leads desde formulario web hacia CRM]`

**Tipo de tarea:**
- [ ] Nuevo desarrollo
- [ ] Extensión de funcionalidad existente
- [ ] Refactor / optimización
- [ ] Integración entre servicios
- [ ] Automatización de proceso
- [ ] Investigación / prototipo

**Prioridad:**
- [ ] 🔴 Alta (bloqueante)
- [ ] 🟡 Media
- [ ] 🟢 Baja / exploratoria

---

## 🗺️ 2. Contexto

> *Explica el entorno actual y el problema. La IA debe entender el "por qué" antes del "cómo".*

### Sistema actual
```
Describe aquí qué existe hoy:
¿Arrancas de cero? ¿Hay sistema legacy? ¿Hay código, base de datos, o servicios que respetar? ¿Hay algo en Lovable que vas a migrar?
```

### Problema a resolver
```
Describe el dolor concreto:
- ¿Porque se neceita esto?
- ¿Qué falla, es lento, es manual o está roto?
- ¿Cuál es el impacto si no se resuelve?
```

### Objetivo de la tarea
```
Una sola frase que resuma el resultado esperado.
Ej: "Automatizar el envío de leads desde Typeform a Supabase y disparar un email de bienvenida vía n8n."
```

---

## ⚙️ 3. Requerimientos Técnicos

> *Primero define qué tipo de aplicación es, luego completa solo las capas que aplican. Elimina las que no uses.*

### 3.0 Tipo de aplicación

> *Marca UNO. Esto define qué secciones de stack son relevantes más abajo.*

- [ ] 🖥️ **Frontend** — Interfaz de usuario (web, móvil, dashboard)
- [ ] ⚙️ **Backend** — API, servicio, microservicio
- [ ] 🔄 **Full-stack** — Frontend + Backend en un mismo proyecto
- [ ] 🤖 **Automatización / Workflow** — Flujos sin interfaz de usuario directa
- [ ] 📊 **Análisis de datos / ML** — Notebooks, pipelines, modelos, reportes
- [ ] 🔌 **Integración entre servicios** — Conector entre plataformas externas

---

### 3.1 Lenguaje y entorno de ejecución
- **Lenguaje principal:** `[Python / TypeScript / JavaScript / otro]`
- **Versión mínima:** `[ej. Python 3.11+ / Node 20+]`
- **Entorno:** `[Serverless / Docker / Edge / local / Notebook]`

---

### 3.2 Frontend *(omitir si el tipo es Backend, Automatización, Análisis o Integración pura)*

| Opción              | Cuándo usarla                                              |
|---------------------|------------------------------------------------------------|
| **Next.js**         | Apps web fullstack, SSR, API routes integradas             |
| **React + Vite**    | SPA rápidas, dashboards internos sin SSR                   |
| **Remix**           | Formularios complejos, UX progresiva, data loaders         |
| **Astro**           | Sitios de contenido, landing pages, blogs                  |
| **React Native / Expo** | Apps móviles iOS y Android desde un solo código        |
| **v0 + shadcn/ui**  | Prototipado rápido de UI con componentes ya estilizados    |

```
Especifica aquí:
Ej: "Next.js 14 con App Router. UI con shadcn/ui y Tailwind.
     Autenticación manejada por Supabase Auth en el cliente."
```

**Gestor de estado:** `[Zustand / Jotai / Redux Toolkit / Context API / sin preferencia]`  
**Estilos:** `[Tailwind CSS / CSS Modules / styled-components / sin preferencia]`

---

### 3.3 Backend y base de datos *(omitir si es Frontend puro)*

| Opción                   | Cuándo usarla                                              |
|--------------------------|------------------------------------------------------------|
| **Supabase**             | Auth, PostgreSQL, storage, realtime y edge functions       |
| **Firebase / Firestore** | Apps móviles, sync offline, prototipado rápido             |
| **Neon / PlanetScale**   | PostgreSQL serverless con escala automática                |
| **Redis / Upstash**      | Cache, colas, rate limiting, sesiones                      |
| **MongoDB Atlas**        | Esquemas flexibles, datos no estructurados                 |
| **Prisma / Drizzle**     | ORM con type-safety para cualquier base relacional         |

```
Especifica aquí cuál usar y por qué:
Ej: "Supabase como BaaS principal. RLS habilitado en todas las tablas.
     Edge Functions para lógica serverless. Tablas: profiles, orders, events."
```

**Framework de API:** `[Express / Fastify / Hono / FastAPI / NestJS / sin preferencia]`  
**¿Necesita vector store?:** `[Sí → pgvector / Pinecone / Qdrant / Weaviate | No]`

---

### 3.4 Automatización y workflows *(omitir si no hay flujos automáticos)*

| Herramienta           | Cuándo usarla                                              |
|-----------------------|------------------------------------------------------------|
| **n8n**               | Flujos visuales self-hosted, 400+ integraciones nativas    |
| **Make (Integromat)** | Automatizaciones low-code en la nube, fácil de mantener    |
| **Zapier**            | Conectores rápidos sin configuración de infra              |
| **Temporal**          | Workflows de larga duración con estado y reintentos        |
| **BullMQ**            | Colas en background dentro de un proyecto Node/TS          |
| **Airflow / Prefect** | Pipelines de datos y ETL a gran escala                     |

```
Especifica aquí:
Ej: "n8n self-hosted en Railway. Trigger: webhook de Stripe.
     Flujo: validar pago → crear usuario en Supabase → enviar email con Resend → notificar Slack."
```

---

### 3.5 IA / LLM *(omitir si no hay componente de inteligencia artificial)*

| Herramienta               | Uso recomendado                                            |
|---------------------------|------------------------------------------------------------|
| **OpenAI API**            | GPT-4o: razonamiento, visión, function calling             |
| **Anthropic Claude API**  | Análisis de textos largos, instrucciones complejas         |
| **Google Gemini API**     | Multimodal, integración con ecosistema Google              |
| **Ollama**                | Modelos locales (privacidad total, sin costo por token)    |
| **LangChain / LangGraph** | Cadenas, agentes con memoria, flujos multi-paso            |
| **LlamaIndex**            | RAG, indexación y consulta de documentos                   |
| **Vercel AI SDK**         | Streaming de respuestas LLM directamente en Next.js        |
| **Embeddings + pgvector** | Búsqueda semántica sobre Supabase sin servicios externos   |

```
Especifica aquí:
Ej: "Claude Sonnet para clasificar el tono de mensajes de soporte.
     Embeddings con text-embedding-3-small almacenados en pgvector.
     No usar LangChain: llamadas directas al SDK de Anthropic."
```

---

### 3.6 Análisis de datos / ML *(omitir si no aplica)*

| Herramienta            | Cuándo usarla                                              |
|------------------------|------------------------------------------------------------|
| **Pandas / Polars**    | Manipulación y limpieza de datos tabulares                 |
| **scikit-learn**       | Modelos clásicos de ML (clasificación, regresión)          |
| **PyTorch / HuggingFace** | Fine-tuning y uso de modelos pre-entrenados             |
| **Jupyter / Marimo**   | Exploración interactiva, prototipado, reportes             |
| **dbt**                | Transformación de datos sobre warehouse (Snowflake, BQ)    |
| **Metabase / Superset**| Dashboards BI sobre datos existentes                       |

```
Especifica aquí:
Ej: "Análisis en Jupyter con Polars. Visualizaciones con Plotly.
     Exportar resultado como CSV y subir a Supabase Storage."
```

---

### 3.7 Infraestructura y despliegue

| Opción              | Cuándo usarla                                              |
|---------------------|------------------------------------------------------------|
| **Vercel**          | Deploy de Next.js, Astro, edge functions                   |
| **Railway**         | Backend Node/Python, n8n, servicios con Docker             |
| **Fly.io**          | Contenedores con baja latencia y múltiples regiones        |
| **Docker Compose**  | Entorno local reproducible con múltiples servicios         |
| **GitHub Actions**  | CI/CD, tests automáticos, deploy al merge                  |
| **Cloudflare Workers** | Edge computing global, sin servidor propio              |

```
Especifica aquí o escribe "No definido todavía":
Ej: "Frontend en Vercel. Backend en Railway con Docker. n8n también en Railway.
     GitHub Actions para correr tests antes de cada merge a main."
```

**Variables de entorno requeridas** *(solo los nombres, nunca los valores)*:
```
Ej:
- SUPABASE_URL
- SUPABASE_ANON_KEY
- OPENAI_API_KEY
- N8N_WEBHOOK_SECRET
```

---

### 3.8 Integraciones externas

```
Lista los servicios externos que el sistema debe conectar:
Formato → Servicio: tipo de integración (entrada / salida / bidireccional)

Ej:
- Typeform: webhook de entrada al recibir formulario
- Supabase: persistencia y auth
- Resend: envío de emails transaccionales (salida)
- Slack: notificaciones internas (salida)
- Stripe: webhook de eventos de pago (entrada)
```

---

### 3.9 Estructura de Input / Output

**Input esperado:**
```json
{
  "campo_1": "tipo y descripción",
  "campo_2": "tipo y descripción"
}
```

**Output esperado:**
```json
{
  "campo_resultado": "tipo y descripción",
  "status": "ok | error"
}
```

---

### 3.10 Arquitectura del sistema

> *Define cómo se conectan las piezas. Esta sección evita que la IA asuma integraciones que no existen o proponga estructuras que ya fueron descartadas.*

[Por ejemplo, este podria ser un diagrama simple en texto]
```
[Usuario] → [Frontend (Next.js / Vercel)]
                ↓
          [API / Endpoints]
                ↓
    ┌───────────┼───────────┐
    ↓           ↓           ↓
[Servicio A] [Servicio B] [Servicio C]
    ↓           ↓           ↓
         [Supabase (PostgreSQL)]
                ↓
          [n8n Workflows]
                ↓
    ┌───────────┼───────────┐
    ↓           ↓           ↓
[Twilio]   [Claude API]  [Meta CAPI]
```

[Adapta: borra lo que no aplique, agrega lo que falte.]

#### 3.10.1 Diagrama de flujo (texto)

```
Describe el flujo principal de datos o acciones en orden:

Ej (automatización de leads):
[Usuario] 
  → llena formulario en Typeform
  → Typeform dispara webhook a n8n
  → n8n valida y transforma el payload
  → n8n hace upsert en tabla `leads` de Supabase
  → Supabase trigger llama Edge Function
  → Edge Function clasifica el lead con Claude API
  → n8n envía email de bienvenida con Resend
  → n8n notifica canal #leads en Slack
```

---

#### 3.10.2 Capas del sistema

> *Describe brevemente qué hace cada capa. Elimina las filas que no apliquen al tipo de aplicación elegido en 3.0.*

| Capa              | Tecnología elegida | Responsabilidad                        |
|-------------------|--------------------|----------------------------------------|
| **Presentación**  | `[ej. Next.js]`    | `[ej. Dashboard para ver leads]`       |
| **Lógica**        | `[ej. Edge Fn]`    | `[ej. Clasificación y validación]`     |
| **Datos**         | `[ej. Supabase]`   | `[ej. Persistencia y autenticación]`   |
| **Automatización**| `[ej. n8n]`        | `[ej. Orquestación del flujo]`         |
| **IA**            | `[ej. Claude API]` | `[ej. Clasificación del lead]`         |
| **Notificaciones**| `[ej. Resend]`     | `[ej. Emails transaccionales]`         |

---

#### 3.10.3 Modelo de datos principal *(si aplica)*

```
Describe las entidades clave y sus relaciones. No necesita ser SQL exacto.

Ej:
- users: id, email, created_at, role
- leads: id, user_id (FK), nombre, empresa, score, clasificacion, created_at
- events: id, lead_id (FK), tipo, payload (json), timestamp

Relaciones:
- Un user puede tener muchos leads
- Cada lead tiene múltiples events de tracking
```

## 🚧 4. Constraints

> *Lo que la IA NO debe hacer o los estándares que SÍ debe respetar.*

### 4.1 Código
- [ ] Usar **type hints** en todo el código (Python) o **TypeScript estricto**
- [ ] Código debe pasar linter del proyecto (`eslint` / `ruff` / `black`)
- [ ] Sin lógica de negocio en el frontend (solo presentación y llamadas a API)
- [ ] Separar concerns: rutas, servicios, repositorios / controladores
- [ ] Comentarios solo donde la lógica no sea autoevidente

### 4.2 Seguridad
- [ ] **Variables de entorno** para todas las credenciales (nunca hardcoded)
- [ ] Validación y sanitización de inputs (ej. con `zod` / `pydantic`)
- [ ] **RLS (Row Level Security)** habilitado en Supabase si hay datos de usuarios
- [ ] Autenticación vía JWT / API Keys según el contexto, nunca por seguridad por oscuridad
- [ ] Rate limiting en endpoints públicos
- [ ] Nunca exponer mensajes de error internos al cliente
- [ ] CORS restringido a dominios permitidos

### 4.3 Librerías
```
Especifica restricciones:
Ej:
- Solo usar las dependencias ya en package.json, no agregar nuevas sin justificación
- No usar librerías con licencia GPL
- Preferir librerías con mantenimiento activo (último commit < 6 meses)
```

### 4.4 Otros constraints específicos del proyecto
```
Ej:
- No modificar la tabla `users` existente (solo leer)
- El workflow de n8n debe ser idempotente (reejecutarse sin duplicar datos)
- Tiempo de respuesta máximo del endpoint: 2 segundos
```

---

## ✅ 5. Definition of Done

> *La tarea está completa cuando TODO esto se cumple. Sin excepciones.*

### 5.1 Funcionalidad
- [ ] `[Criterio 1]` Ej: El webhook recibe el payload y persiste el lead en Supabase sin errores
- [ ] `[Criterio 2]` Ej: Si el email ya existe, actualiza el registro (upsert)
- [ ] `[Criterio 3]` Ej: Se envía email de bienvenida en menos de 30 segundos
- [ ] `[Criterio 4]` *(agrega los que necesites)*

### 5.2 Tests
- [ ] Tests unitarios para la lógica de transformación de datos
- [ ] Test de integración: flujo completo con datos reales o mock
- [ ] Cobertura mínima: `___%`
- [ ] Tests pasan en CI sin modificar configuración

### 5.3 Calidad
- [ ] No hay `console.log` / `print` sin propósito en producción
- [ ] No hay secretos en el código ni en el historial de git
- [ ] Linter pasa sin warnings
- [ ] Código revisado y sin TODOs pendientes bloqueantes

### 5.4 Documentación
- [ ] README actualizado con instrucciones de setup (si es nuevo módulo)
- [ ] Variables de entorno documentadas en `.env.example`
- [ ] Endpoints documentados (al menos con ejemplo de request/response)

### 5.5 Performance *(si aplica)*
```
Ej:
- Endpoint responde en < 500ms bajo carga normal
- Workflow de n8n completa en < 10s
- Consulta SQL no supera 100ms con índices correctos
```

---

## 📎 6. Recursos y Referencias

> *Opcional pero muy útil. Adjunta lo que la IA necesita para no inventar.*

- **Documentación relevante:** [URL o descripción]
- **Código de referencia / módulo similar:** [ruta del repo o descripción]
- **Esquema de base de datos actual:** [adjuntar o describir tablas]
- **Credenciales de entorno:** *No incluir aquí. Usar `.env` y referenciar por nombre de variable.*
- **Mockups o wireframes:** [URL o adjunto]

---

## 🗒️ 7. Notas adicionales y decisiones previas

> *Contexto extra que no encaja en otro lado. Decisiones ya tomadas que la IA debe respetar.*

```
Ej:
- Se decidió usar n8n en lugar de Zapier por costo y privacidad de datos.
- La tabla de leads ya tiene un trigger en Supabase que llama a una edge function.
- No migrar a TypeScript todavía; el proyecto está en JS puro por ahora.
```

---
