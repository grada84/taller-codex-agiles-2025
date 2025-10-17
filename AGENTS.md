# 📦 InboxSphere — AGENTS.md (Next.js + Vercel + PostgreSQL)

## 🌐 Descripción general

**InboxSphere** convierte archivos Pipermail (`.mbox`) en una experiencia social construida sobre **Next.js 15**, desplegada en **Vercel** y con datos persistidos en **PostgreSQL** a través de **Prisma ORM**.  
Cada agente encapsula una parte del flujo: descubrimiento y descarga del archivo, parseo y construcción de hilos, sincronización con la base de datos, renderizado en React Server Components y acciones sociales (comentarios y reacciones). El almacenamiento temporal se resuelve con **Vercel KV**; en desarrollo existe un fallback en memoria (`lib/db/kv.ts`).

## 📚 Documentos relacionados

- `docs/ARCHITECTURE.md` — vista completa de la arquitectura vigente, dependencias y runtime.
- `docs/BACKLOG.md` — backlog funcional agrupado por dominios (ingesta, reacciones, sincronización, etc.).
- `docs/DEV_METHODOLOGY_SCRUM.md` — guía del ciclo Scrum adaptativo que rige la colaboración con Codex.
- `docs/SPRINT1.md` — objetivo y criterios del Sprint 1 centrado en ingesta IMAP y modelo unificado.

## ⚙️ Arquitectura por capas

| Capa | Rol | Entry points destacados | Ubicación principal |
|------|-----|------------------------|---------------------|
| **Ingesta y procesamiento** | Descubrimiento, descarga, cache y normalización de Pipermail | `GET /api/discovery`, `POST /api/fetch`, `POST /api/parse`, `buildThreadsAction` | `app/api/*`, `app/actions/buildThreads.ts`, `lib/mail/*` |
| **Persistencia y cache** | Upsert de hilos/mensajes, cache distribuida y resumen anual | `persistThreadForest`, `cacheThread`, `persistFeed` | `lib/stateSync.ts`, `lib/db/*`, `lib/data/feed.ts`, `prisma/*` |
| **Presentación (RSC + datos)** | Render de feeds/hilos, loaders y catálogo de fuentes | `FeedPage`, `ThreadPage`, `listSources`, `getThreadById` | `app/feed/*`, `app/thread/*`, `components/*`, `lib/data/*` |
| **Interacción y social** | Comentarios de usuarios, reacciones y autenticación | `interactAction`, `ReactionPanel`, `CommentForm`, NextAuth (pendiente) | `app/actions/interact.ts`, `components/*`, `lib/reactions.ts` |

## 🧠 Agentes principales

### 1. Ingesta y procesamiento

- **ArchiveDiscoveryAgent** (`GET /api/discovery`, runtime Edge, `app/api/discovery/route.ts`)  
  Recibe `?index=` con la URL del índice Pipermail, usa `discoverArchiveMonths` (`lib/mail/discovery.ts`) y devuelve `ArchiveMonth[]` ordenados. Identifica enlaces `.mbox` e infiere año/mes desde texto u `href`.

- **ArchiveFetchAgent** (`POST /api/fetch`, runtime Edge, `app/api/fetch/route.ts`)  
  Descarga los `.mbox` solicitados y los almacena en KV mediante `cacheMboxBlob` (`lib/mail/fetcher.ts`). El payload soporta múltiples meses y responde con clave de cache + tamaño en bytes.

- **EmailParserAgent** (`POST /api/parse`, runtime Node.js, `app/api/parse/route.ts`)  
  Carga el blob previamente cacheado (`loadMboxFromCache`) y ejecuta `parseMboxPayload` (`lib/mail/parser.ts`). La función descomprime si detecta GZip, usa `mailparser` y limpia citas/quotes para armar `RawMessage[]`.

- **ThreadBuilderAgent** (`buildThreadsAction`, Server Action, `app/actions/buildThreads.ts`)  
  Normaliza los IDs de mensaje con `encodeMessageId`, arma el bosque de hilos con `buildThreadForest` (`lib/mail/threadBuilder.ts`) y delega en `persistThreadForest` para cachear y sincronizar. Invoca `revalidatePath` para `/` y `/feed/[source]/[year]`.

- **ReactionDetectorAgent** (`lib/reactions.ts`)  
  Clasifica correos con tono social mediante patrones y keywords multilingües. `buildThreadForest` agrega estas reacciones sintetizadas por mensaje (`ReactionSummary`) respetando la prioridad por timestamp.

### 2. Persistencia, cache y catálogo

- **CacheAgent** (`lib/db/kv.ts`, `cacheThread` en `lib/stateSync.ts`)  
  Usa Vercel KV en producción y un Map en memoria en desarrollo. Las claves `thread:v2` caducan a las 12 h; los feeds (`feed:v2`) expiran a las 6 h.

- **DBAgent** (`persistThreadForest` + Prisma)  
  Upserta `Thread`, `Message` y `Reaction` garantizando relaciones padre-hijo y subject raíz. El `schema.prisma` define `Feed`, `Reaction` (enum `ReactionKind`) y `User` para compatibilidad con NextAuth.

- **StateSyncAgent** (`lib/stateSync.ts`)  
  Gestiona la coherencia entre KV y PostgreSQL: serializa hilos, sincroniza reacciones (`ReactionDetectorAgent` + usuarios reales), invalida cache (`evictThreadCache`) y delega en `persistFeed`.

- **FeedCatalogAgent** (`lib/data/feed.ts`)  
  Expone `getFeedByYear` y `getAvailableYears` memoizados con `cache()`. Sincroniza índices de años en KV (`sadd`) y aplica fallback a consulta directa en Prisma cuando KV no responde.

- **SourceRegistryAgent** (`lib/data/sources.ts`)  
  Mantiene un catálogo de orígenes procesados. `listSources` consume KV, `upsertSource` fusiona años/meses e incorpora `lastIngestedAt`; usado por la UI para poblar sidebars y métricas.

### 3. Presentación (UI + datos)

- **FeedPage** (`app/feed/[source]/[year]/page.tsx`)  
  React Server Component con `generateStaticParams` precomputado. Combina `getFeedByYear`, `getAvailableYears` y `listSources` para renderizar el listado anual con fallback UI cuando no hay datos.

- **ThreadPage** (`app/thread/[id]/page.tsx`, `fetchCache = "force-cache"`)  
  Recupera primero de KV (`getThreadById` → `getCachedThread`), degrada a Prisma si no existe y ordena mensajes hijos recursivamente. Renderiza `MessageInteractions` en cada nodo.

- **MessageInteractions / ReactionPanel / CommentForm** (`components/*`)  
  Client components que consumen `ReactionSummary[]`, muestran el catálogo de `REACTION_DEFINITIONS` y llaman a `interactAction`. `CommentForm` soporta modo inline con `useTransition`.

- **Loader/Skeletons** (`app/feed/[source]/[year]/loading.tsx`)  
  Dan feedback optimista en el App Router mientras Next.js resuelve datos server-side.

### 4. Interacción y autenticación

- **InteractionAgent** (`app/actions/interact.ts`)  
  Administra comentarios (`type: "comment"`) y reacciones (`type: "reaction"`). Usa Prisma para crear mensajes o upsert de reacciones, invalida cache (`evictThreadCache`) y revalida rutas involucradas.

- **AuthAgent** (`next-auth`)  
  Previsto para sesiones OAuth/email con adaptador Prisma. La tabla `User` ya existe en el esquema para integrar autenticación en el siguiente sprint social.

- **Agentes futuros**  
  `IMAPConnectorAgent` y `SMTPAgent` continúan en backlog para ingesta en vivo y envío de respuestas, siguiendo las metas de `docs/BACKLOG.md`.

## 🧭 Flujo de orquestación

```
UI (home) → listSources() / upsertSource()
  ↓
GET /api/discovery → discoverArchiveMonths(indexUrl)
  ↓
POST /api/fetch → cacheMboxBlob(label, mboxUrl) en KV (base64)
  ↓
POST /api/parse → parseMboxPayload(base64) => RawMessage[]
  ↓
buildThreadsAction() → buildThreadForest() + ReactionDetectorAgent
  ↓
persistThreadForest() → cacheThread() + Prisma (Thread/Message/Reaction) + persistFeed()
  ↓
getFeedByYear() / getThreadById() → UI (FeedPage, ThreadPage) + MessageInteractions
```

## ☁️ Despliegue y operación

- **Runtimes**: `app/api/discovery` y `app/api/fetch` corren en Edge; `app/api/parse` y las Server Actions (p.ej. `buildThreadsAction`, `interactAction`) usan runtime Node.js.
- **Node.js**: se recomienda `>=18.18` (ideal Node 20 LTS) para compatibilidad con Next.js 15 y React 19.
- **Cache**: KV expira threads en 12 h y feeds en 6 h; el fallback local muestra un `console.warn` cuando faltan `KV_REST_API_URL` o `KV_REST_API_TOKEN`.
- **Migraciones**: ejecutar `npm run prisma:migrate` en desarrollo y `prisma migrate deploy` en producción antes de `next build`.
- **Revalidación**: `buildThreadsAction` e `interactAction` invocan `revalidatePath` para refrescar home, feeds e hilos tras cada operación de escritura.

## 🚀 Roadmap y sprints

- **Backlog activo** (`docs/BACKLOG.md`): abarca ingesta IMAP, envío SMTP, deduplicación multicanal, configuración de credenciales y mejoras UI/UX.
- **Sprint 1** (`docs/SPRINT1.md`): objetivo en curso para incorporar lectura IMAP, unificar el modelo de datos y evitar duplicados entre canales.
- **Metodología** (`docs/DEV_METHODOLOGY_SCRUM.md`): ciclo iterativo Sprint → Relevamiento → Nuevo Sprint, con reportes de avance y priorización compartida.

## ✅ Ventajas de esta arquitectura

- Escala horizontal en Vercel con Edge Functions para tareas ligeras y Node Functions para cómputo intensivo.
- React Server Components + ISR ofrecen respuesta veloz y precarga óptima.
- Persistencia robusta en PostgreSQL con Prisma y caché distribuida en KV; fallback local facilita el desarrollo offline.
- Los agentes están modulados por responsabilidad, lo que simplifica extender ingestores (IMAP/SMTP) o capas sociales futuras sin romper la base actual.
