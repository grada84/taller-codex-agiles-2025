# 📐 Arquitectura de InboxSphere

Documento que describe la solución actual, tecnologías empleadas, dependencias clave y la segmentación por capas del proyecto.

## 1. Panorama general

InboxSphere transforma correos electrónicos históricos (archivos Pipermail en formato mbox) en una experiencia estilo red social desplegada en Vercel. El procesamiento se ejecuta mediante agentes serverless que descargan, parsean y estructuran los mensajes en hilos, almacenándolos en PostgreSQL y cacheándolos en Vercel KV para servirlos a una interfaz basada en React Server Components.

Principales características:
- Arquitectura modular basada en agentes (API Routes + Server Actions) que operan de manera serverless.
- Persistencia híbrida: PostgreSQL para datos duraderos y Vercel KV para cache de baja latencia (con fallback en memoria en local).
- UI optimizada con Next.js App Router, React Server Components, Suspense y rutas ISR generadas por año/fuente.

## 2. Stack tecnológico y versiones

| Capa | Tecnología | Versión / Detalle |
|------|------------|-------------------|
| Framework web | Next.js | `15.5.4` |
| Renderizado | React / React DOM | `19.2.0` |
| Lenguaje | TypeScript | `5.9.3` (strict por tsconfig base de Next) |
| Runtime serverless | Edge Functions + Node.js Functions (Vercel) | Selección declarativa por ruta |
| ORM | Prisma | `6.17.1` (`@prisma/client` runtime) |
| Base de datos | PostgreSQL | Compatible con Neon/Supabase (configurable vía `DATABASE_URL`) |
| Cache distribuida | Vercel KV | SDK `@vercel/kv@^3.0.0` con fallback en memoria |
| Autenticación | next-auth + @auth/core | `next-auth@4.24.11` + `@auth/core@0.34.2`, adaptador PostgreSQL |
| Parsing de correos | mailparser | `3.7.5` |
| HTML parsing | cheerio | `1.0.0-rc.12` |
| Validación | zod | `3.23.8` |
| Linter | eslint + eslint-config-next | `8.57.0` / `15.5.4` |

> **Node.js objetivo:** Vercel recomienda `>=18.18` (idealmente Node 20 LTS) para proyectos Next.js 15. El runtime local hereda de la versión instalada por el equipo.

## 3. Dependencias destacadas

- `@prisma/client` / `prisma`: Generan y consumen el cliente tipado para PostgreSQL; definen el esquema declarativo en `prisma/schema.prisma`. Desde la serie 6.x se aprovechan mejoras en engines (`schema-engine`) y soporte extendido para métricas.
- `@vercel/kv`: Abstrae el acceso a la cache distribuida; `lib/db/kv.ts` aporta un modo en memoria si faltan las credenciales (`KV_REST_API_URL`, `KV_REST_API_TOKEN`).
- `mailparser`: Convierte blobs mbox en estructuras `RawMessage`, gestionado por `lib/mail/parser.ts`.
- `cheerio`: Extrae enlaces y metadatos desde HTML Pipermail (`lib/mail/discovery.ts`).
- `next-auth` + `@auth/core`: Gestionan autenticación vía OAuth/email (`/app/api/auth` y server actions derivadas) usando el núcleo estable compartido con Auth.js.
- Utilidades internas (`lib/utils/*`, `lib/types/mail`) tipan los diferentes agentes y normalizan IDs por origen.

## 4. Arquitectura por capas

### 4.1 Ingesta y procesamiento (`/app/api/*`, `/app/actions/*`, `/lib/mail/*`)

- **ArchiveDiscoveryAgent** (`GET /api/discovery`, runtime Edge): analiza un índice HTML de Pipermail y devuelve los meses disponibles usando Cheerio.
- **ArchiveFetchAgent** (`POST /api/fetch`, runtime Edge): descarga archivos `.mbox` por mes y los cachea temporalmente en KV mediante `cacheMboxBlob`.
- **EmailParserAgent** (`POST /api/parse`, runtime Node.js): transforma blobs mbox cacheados en objetos `RawMessage` con `mailparser`.
- **ThreadBuilderAgent** (`/app/actions/buildThreads.ts`, Server Action): agrupa mensajes en forestas de hilos con `buildThreadForest`, detecta reacciones y activa la persistencia en DB + KV mediante `persistThreadForest`.
- **ReactionDetectorAgent** (`/lib/reactions.ts`): determina reacciones sociales por patrones lingüísticos; produce resúmenes `ReactionSummary`.

### 4.2 Persistencia y sincronización (`/lib/db/*`, `/lib/stateSync.ts`, `prisma/schema.prisma`)

- **Prisma ORM** (`lib/db/prisma.ts`): gestiona conexiones reutilizables con logging adaptado a `NODE_ENV`.
- **CacheAgent** (`lib/db/kv.ts` + `lib/stateSync.ts`): escribe hilos serializados en KV (12 h TTL) y provee fallback in-memory para desarrollo.
- **DBAgent** (`persistThreadForest`): upsert recursivo de threads, mensajes y reacciones en PostgreSQL según el esquema Prisma (`User`, `Thread`, `Message`, `Reaction`, `Feed`).
- **StateSyncAgent** (`lib/stateSync.ts`): sincroniza reacciones, actualiza relaciones padre-hijo y consolida resúmenes en `Feed`.

### 4.3 Presentación (`/app/feed/*`, `/app/thread/*`, `/components/*`)

- **FeedPage** (`app/feed/[source]/[year]/page.tsx`): React Server Component que consume `getFeedByYear` y `listSources`, utiliza `generateStaticParams` para ISR.
- **ThreadPage** (`app/thread/[id]/page.tsx`): rehidrata un hilo completo, priorizando la cache (`getCachedThread`) y degradando a DB si es necesario.
- **Componentes cliente** (`components/*`): formularios y paneles interactivos (`ReactionPanel`, `CommentForm`) que invocan server actions.
- **Skeletons / Suspense**: se usan para precarga optimista durante la hidratación de hilos y feeds.

### 4.4 Interacción y autenticación (`/app/actions/interact.ts`, `next-auth`)

- **InteractionAgent**: server actions que recibirán comentarios/reacciones de usuarios autenticados, orquestando writes en DB y invalidaciones de cache.
- **AuthAgent**: integración con `next-auth` + adaptador Prisma garantiza sesiones almacenadas en PostgreSQL compatibles con la futura capa social.
- **Futuros agentes**: `IMAPConnectorAgent` y `SMTPAgent` previstos para ingesta en vivo y envío de respuestas desde la plataforma.

## 5. Modelo de datos (PostgreSQL)

- `User`: usuarios autenticados; relaciona con `Message` (autoría) y `Reaction`.
- `Message`: representa correos individuales con enlaces a hilos y relaciones padre-hijo para replicar la estructura de correo.
- `Thread`: identifica la conversación raíz (`rootMessageId`) y agrega metadata (año, fuente) con índices compuestos `source+year`.
- `Reaction`: almacena reacciones detectadas automáticamente o declaradas por usuarios (`ReactionKind` enum).
- `Feed`: snapshots agregados por año/fuente con payload JSON preprocesado para el feed.

## 6. Flujo de datos

1. **Descubrimiento**: `discovery` consume índices Pipermail y retorna metadatos de meses.
2. **Descarga**: `fetch` obtiene los `.mbox` seleccionados y los guarda en KV (clave `mbox:<label>`).
3. **Parseo**: `parse` convierte los blobs en `RawMessage[]`.
4. **Construcción de hilos**: `buildThreadsAction` normaliza IDs por `source`, arma el bosque de threads con `buildThreadForest` y detecta reacciones.
5. **Persistencia**: `persistThreadForest` cachea cada hilo (`kv.set`) y lo persiste mediante Prisma; genera el resumen anual (`Feed`) para consultas rápidas.
6. **Presentación**: la UI (ISR + RSC) consulta `getFeedByYear` y `getCachedThread`, sirviendo contenido cacheado a la vez que mantiene sincronización con la base de datos.

## 7. Despliegue y configuración

- **Hosting**: Vercel, usando Edge Runtime para rutas ligeras (`discovery`, `fetch`) y Node.js Functions para procesos CPU-intensivos (`parse`, server actions).
- **Build**: `next build`; la carpeta `.next` se genera durante CI/CD.
- **Variables de entorno obligatorias**:
  - `DATABASE_URL` (PostgreSQL)
  - `KV_REST_API_URL`, `KV_REST_API_TOKEN`
  - `NEXTAUTH_SECRET`, `NEXTAUTH_URL`
- **Migrations**: Prisma (`npm run prisma:migrate`) durante despliegue; `prisma migrate deploy` en producción.
- **Cache invalidation**: `buildThreadsAction` ejecuta `revalidatePath` para `/` y `/feed/[source]/[year]`.

## 8. Consideraciones operativas

- **Local development**: si faltan las credenciales de KV, el adaptador usa un Map en memoria (warning en consola). Permite pruebas sin dependencias externas.
- **Escalabilidad**: separar rutas lean (Edge) de procesos pesados (Node) evita timeouts y mantiene latencias bajas.
- **Observabilidad**: Prisma está configurado para loggear consultas en desarrollo. Se recomienda integrar Vercel Observability o un servicio externo en fases posteriores.
- **Extensibilidad**: nuevos agentes pueden añadirse como rutas API o server actions; el esquema Prisma admite nuevas entidades (ej. métricas, etiquetas) sin romper la capa actual.
- **React 19 y Next.js 15**: las utilidades `draftMode()`, `cookies()` y `headers()` son ahora async. Asegura usar `await` y evitar su uso dentro de renderizaciones sincronas.
- **Tooling**: mantener sincronizados `@types/*` con React 19, y ejecutar `npm run lint` tras upgrades — `next lint` se deprecará en Next.js 16, por lo que conviene migrar al CLI estándar de ESLint en la siguiente iteración.
