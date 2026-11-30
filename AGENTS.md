# AGENTS.md — FluxDev Blog

## 1. Visión general

**FluxDev Blog** es una plataforma web moderna y estática (SSG) con capacidades dinámicas en el edge, diseñada para la divulgación de artículos técnicos, guías y contenido sobre desarrollo de software, frontend, backend y productividad.

- **Propósito:** ofrecer una experiencia de lectura ultrarrápida, accesible y multilingüe (español e inglés), con búsqueda de texto completo del lado del cliente vía WebAssembly (Pagefind), sistema interactivo de comentarios serverless respaldado por SQLite en el edge y protección anti-bots mediante Cloudflare Turnstile.
- **Dominio en producción:** [https://fluxdev.liuma.app/](https://fluxdev.liuma.app/)
- **Repositorio:** [https://github.com/ivndv/fluxdev-blog](https://github.com/ivndv/fluxdev-blog)

## 2. Antes de tocar código

- Lee `docs/diseno-y-arquitectura.md`: capas, contenido, flujos, seguridad y despliegue.
- Lee `docs/MODELO.md`: contenido, comentarios D1 y claves KV.
- Lee `docs/API.md`: contrato del API de comentarios.

**CodeGraph** (índice de símbolos del repo): usa `codegraph_explore` (`query`, `maxFiles`, `projectPath`) antes de un grep masivo o de leer varios archivos; devuelve fuente verbatim, rutas de llamada e impacto.

- `codegraph sync /home/ivan/software-dev/fluxdev-blog` tras editar, pull o cambiar de rama (incremental, uso normal).
- `codegraph index /home/ivan/software-dev/fluxdev-blog` solo al crear el índice, tras `codegraph upgrade` o si `status` avisa `built by vX` (rebuild completo).
- `codegraph status /home/ivan/software-dev/fluxdev-blog` para comprobar el estado.

## 3. Stack tecnológico

| Capa | Tecnología | Versión / Detalle |
| :--- | :--- | :--- |
| **Runtime y gestor** | **Bun** | `v1.3.x` (`bun.lock`) |
| **Lenguaje** | **TypeScript** | `^7.0.2` (modo estricto con `tsconfig.json`) |
| **Frontend y framework** | **Astro 7** + **React 19** | `astro ^7.3.2`, `@astrojs/react ^6.0.5`, `react ^19.2.8` |
| **Estilos y UI** | **Tailwind CSS 4** | `@tailwindcss/vite ^4.3.3`, `@tailwindcss/typography ^0.5.20`, `@iconify/tailwind4 ^1.2.3` |
| **Fuentes** | **Fontsource Outfit** | `@fontsource/outfit ^5.3.0` (autoalojada) |
| **Estado global** | **Zustand 5** | `zustand ^5.0.15` (gestión de comentarios y UI en `src/store/`) |
| **Motor de búsqueda** | **Pagefind** | `pagefind ^1.5.2` (indexación estática post-build, búsqueda WASM cliente) |
| **Backend / Edge API** | **Hono 4** en Cloudflare Pages Functions | `hono ^4.13.7` (enrutamiento ligero en `functions/api/[[route]].ts`) |
| **Base de datos** | **Cloudflare D1 (SQLite)** | Base de datos distribuida en el edge (`blog-comments`) |
| **Caché y rate limit** | **Cloudflare Workers KV** | KV namespace para caché de comentarios (TTL 300s) y límite de peticiones |
| **Anti-bot / captcha** | **Cloudflare Turnstile** | Validación server-side en Pages Function y widget cliente |
| **Validación de datos** | **Zod 4** | `zod ^4.6.2` (esquema de validación en `functions/_shared/schema.ts`) |
| **Sanitización HTML** | **sanitize-html** | `sanitize-html ^2.17.7` (limpieza estricta de comentarios) |
| **SEO y RSS** | **Astro Sitemap & RSS** | `@astrojs/sitemap ^3.7.4`, `@astrojs/rss ^4.0.19`, Schema.org JSON-LD |
| **Internacionalización (i18n)** | **Astro i18n nativo** | Rutas `/` (español) y `/en/` (inglés), diccionarios en `src/i18n/ui.ts` |
| **Linter y formatter** | **Biome 2** | `@biomejs/biome ^2.5.13` (`biome.jsonc` con preset `recommended`) |
| **Pruebas unitarias** | **Vitest 5** | `vitest ^5.0.0` con entorno `jsdom` (8 tests de utilidades e i18n) |
| **CDN y assets** | **Cloudflare R2** | Bucket unificado `assets-mgdc`, dominio `https://assets.liuma.app/fluxdevblog/` |
| **Infraestructura edge** | **Cloudflare Pages** | Despliegue estático global con Pages Functions integradas |

## 4. Estructura del código

```
fluxdev-blog/
├── functions/                     → Backend Edge (Cloudflare Pages Functions)
│   ├── api/[[route]].ts           → Entry point Hono: GET/POST /api/comments/:slug
│   ├── _controllers/              → Orquestación de casos de uso
│   │   ├── commentsController.ts  → Controlador con inyección de dependencias
│   │   └── commentsController.test.ts
│   ├── _services/                 → Integraciones con servicios externos
│   │   ├── cacheService.ts        → Caché de comentarios en KV (TTL 300s, X-Cache HIT/MISS)
│   │   ├── dbService.ts           → Consultas SQL a Cloudflare D1 (getComments, insertComment)
│   │   ├── rateLimiter.ts         → Control de tasa por IP en KV (5 intentos / 15 min)
│   │   ├── rateLimiter.test.ts
│   │   ├── turnstileValidator.ts  → Verificación de token captcha (timeout 5s)
│   │   └── turnstileValidator.test.ts
│   └── _shared/                   → Contratos y validación compartida
│       ├── schema.ts              → Esquema de validación Zod (CommentSchema)
│       ├── schema.test.ts
│       └── types.ts               → Tipos Env, Comment y ApiResponse
├── public/                        → Assets estáticos públicos directos
│   ├── _headers                   → Reglas de seguridad (CSP, HSTS) y caché por extensión
│   ├── favicon.svg                → Favicon vectorial primario
│   ├── llms.txt                   → Contexto estructurado para modelos de lenguaje
│   ├── manifest.json              → Manifiesto PWA de la aplicación
│   ├── robots.txt                 → Directivas para motores de búsqueda y rastreadores
│   └── sw.js                      → Service Worker de la aplicación
├── src/                           → Código fuente de la aplicación Astro + React
│   ├── components/                → Componentes modulares
│   │   ├── analytics/             → Integración de telemetría (UmamiAnalytics.astro)
│   │   ├── blog/                  → Componentes interactivos de comentarios (React)
│   │   │   ├── CommentCard.jsx    → Tarjeta visual con iniciales del autor y fecha
│   │   │   ├── CommentForm.jsx    → Formulario con validación y widget Turnstile
│   │   │   └── Comments.jsx       → Contenedor orquestador conectado a Zustand
│   │   ├── layout/                → Elementos de navegación y estructura
│   │   │   ├── BaseHead.astro     → Metadatos generales, fuentes y Open Graph
│   │   │   ├── LanguagePicker.jsx → Selector de idioma reactivo (ES / EN)
│   │   │   ├── MobileMenu.jsx     → Menú desplegable para dispositivos móviles
│   │   │   ├── MobileMenuToggle.jsx → Toggle de apertura y cierre del menú móvil
│   │   │   ├── Search.jsx         → Interfaz modal de búsqueda con Pagefind
│   │   │   ├── ShareButtons.jsx   → Botones para compartir artículos en redes
│   │   │   └── ThemeToggle.jsx    → Selector de tema (claro / oscuro / sistema)
│   │   └── seo/                   → Componentes de optimización SEO y JSON-LD
│   │       ├── JsonLd.astro       → Marcado semántico estructurado Schema.org
│   │       ├── MetaBase.astro     → Metatags canónicos, robots y viewport
│   │       ├── SeoValidator.ts    → Validador de consistencia de metadatos en desarrollo
│   │       └── SocialCards.astro  → Generación de Twitter Cards y Open Graph tags
│   ├── content/blog/              → Artículos en español y subdirectorio /en/ en inglés
│   ├── hooks/                     → Hooks reutilizables (useTurnstile.js)
│   ├── i18n/                      → Diccionarios y utilidades de traducción (ui.ts, ui.test.ts)
│   ├── layouts/                   → Layouts base (Layout.astro, BlogPost.astro)
│   ├── pages/                     → Enrutamiento estático de Astro
│   │   ├── [...page].astro        → Página de inicio paginada (español)
│   │   ├── blog/[slug].astro      → Vista de detalle de artículo individual (español)
│   │   ├── etiquetas/[tag].astro  → Artículos filtrados por etiqueta (español)
│   │   ├── about.astro            → Página "Acerca de"
│   │   ├── rss.xml.js             → Feed RSS principal
│   │   ├── legal/                 → Términos y política de privacidad
│   │   └── en/                    → Rutas localizadas para inglés ([...page], blog, tags, about)
│   ├── store/                     → Gestión de estado global con Zustand
│   │   ├── store.js               → Store unificado con persistencia
│   │   └── slices/                → Slices del store
│   │       ├── commentsSlice.js   → fetch, submit y estados de carga de comentarios
│   │       └── preferencesSlice.js → Tema (light/dark) e idioma (es/en)
│   ├── styles/                    → Estilos globales (global.css con Tailwind 4)
│   ├── test/                      → Configuración de pruebas (setup.ts para Vitest)
│   └── utils/                     → Funciones de utilidad (date, path, posts, string)
├── astro.config.mjs               → Configuración de Astro, Tailwind Vite, i18n y plugins Remark
├── biome.jsonc                    → Configuración del linter y formateador Biome 2
├── bun.lock                       → Lockfile oficial de dependencias de Bun
├── package.json                   → Definición de scripts y dependencias del proyecto
├── vitest.config.ts               → Configuración de pruebas unitarias con Vitest
└── wrangler.jsonc                 → Configuración de Cloudflare Pages, D1 Database y KV Bindings
```

## 5. Arquitectura y flujo de datos

| Dimensión | Valor |
| :--- | :--- |
| **Tipo de aplicación** | Sitio estático (Astro SSG) + Edge Functions (Hono) + D1/KV |
| **Arquitectura** | SSG + Edge (Hono) + caché KV |
| **Modelo de datos** | D1 (comentarios) + KV (caché) + contenido estático |
| **Renderizado** | SSG (Astro) + islas |
| **Estado** | Zustand (tema/idioma) |
| **i18n** | Astro i18n (`es`/`en`) |
| **Auth** | No aplica (comentarios públicos) |
| **Rate limiting** | 5/15 min por IP (KV) |
| **Validación** | Zod |
| **Migraciones** | D1: `db/schema.sql` + `wrangler d1` (sin versionadas) |

```
[ Usuario en Navegador ]
        │
        ├── Carga de Páginas / Artículos: Servido desde CDN Edge (HTML estático + CSS + JS)
        ├── Búsqueda de Texto: Pagefind (WASM + Índices estáticos en /dist/pagefind/)
        ├── Lectura de Comentarios: GET /api/comments/:slug
        │        ├── 1. Cache: lee la clave comments:<slug> en KV (TTL 300s)
        │        ├── 2. Cache HIT: responde con header X-Cache: HIT
        │        ├── 3. Cache MISS: consulta Cloudflare D1 (ORDER BY created_at DESC)
        │        └── 4. Guarda en KV y responde con header X-Cache: MISS
        └── Envío de Comentarios: POST /api/comments/:slug → [ commentsController (Hono 4 en Pages Functions) ]
                 ├── 1. Validación: CommentSchema con Zod (author, content, token)
                 ├── 2. Rate limit: 5 intentos / 15 min por CF-Connecting-IP (KV, TTL 900s)
                 ├── 3. Sanitización: sanitize-html sin tags ni atributos permitidos
                 ├── 4. Anti-bot: verificación del token contra Turnstile siteverify
                 ├── 5. Persistencia: INSERT en Cloudflare D1 (SQLite)
                 └── 6. Invalidación: borra la clave comments:<slug> de KV
```

Respuestas del endpoint de escritura:

| Código | Situación |
| :--- | :--- |
| `201` | Comentario creado |
| `400` | Cuerpo inválido según `CommentSchema` |
| `403` | Token de Turnstile inválido |
| `429` | Límite de 5 comentarios por 15 minutos excedido |
| `500` | Error de D1 o fallo interno |

## 6. Variables de entorno

### 6.1 Frontend (build y cliente)

Configuradas en `.env` (local) o en variables de entorno de Cloudflare Pages:

| Variable | Tipo | Descripción |
| :--- | :--- | :--- |
| `PUBLIC_TURNSTILE_SITE_KEY` | Pública | Clave pública del widget de Cloudflare Turnstile en el formulario de comentarios. |

### 6.2 Backend edge (Cloudflare Pages Functions)

Configuradas en `.dev.vars` (desarrollo local) o en secrets de Cloudflare Pages (producción):

| Binding / Variable | Tipo | Descripción |
| :--- | :--- | :--- |
| `DB` | D1 Binding | Conexión a la base de datos D1 `blog-comments` (ID: `744a94e3-069c-4f0e-8e2a-40358b2dc74b`). |
| `KV` | KV Binding | Namespace de Workers KV para caché de comentarios y control de tasa (ID: `9b86fe89e24443fb892f1e2b91383d12`). |
| `TURNSTILE_SECRET_KEY` | Secreto | Clave secreta para la verificación server-side de tokens contra la API de Cloudflare. |

## 7. Comandos

Todos los comandos deben ejecutarse con **Bun**:

```bash
# Desarrollo Frontend (Servidor Astro dev en puerto 4321)
bun run dev
# Desarrollo Fullstack (Build estático + emulación de Pages Functions con D1 y KV locales)
bun run dev:full
# Compilación de producción (Astro build + indexación de búsqueda con Pagefind)
bun run build
# Previsualización del build estático generado en dist/
bun run preview
# Diagnóstico y corrección automática con Biome
bun run check
# Ejecutar linter con Biome
bun run lint
# Formatear archivos con Biome
bun run format
# Ejecución de pruebas unitarias con Vitest
bun run test
# Sincronización de Base de Datos D1 (export remoto -> import local)
bun run sync:db
```

## 8. Convenciones y reglas críticas

### 8.1 Gestor de paquetes exclusivo

- **Utiliza siempre `bun`.** Queda terminantemente prohibido el uso de `npm`, `yarn` o `pnpm`.

### 8.2 Regla de oro en ejecución de pruebas

- **No ejecutar comandos de test de forma reactiva tras cada pequeño cambio.** Realizar todos los cambios de código primero y correr las suites de pruebas únicamente al final, cuando todo el conjunto esté listo y verificado.

### 8.3 Centralización de assets en R2

- Todos los assets estáticos del blog (favicons pesados, logos de proyectos, imágenes Open Graph) deben residir en el bucket centralizado `assets-mgdc` bajo la ruta `/fluxdevblog/` y servirse mediante `https://assets.liuma.app/fluxdevblog/<archivo>`.
- No agregar imágenes estáticas pesadas al directorio `public/` local si superan unos pocos kilobytes.

### 8.4 Estilo de código y comentarios

- **Idioma:** todo el código, comentarios y documentación deben redactarse en **español**.
- **Comentarios concisos:** comentarios de una sola línea, directos y explicativos del *por qué*, sin bloques redundantes ni explicaciones obvias.
- **Tipado estricto:** prohibido el uso de `any` en TypeScript; tipar rigurosamente props, respuestas de API y esquemas.

## 9. Flujo de Git y despliegue

- **Commits y push:** prohibido realizar commits o push sin la aprobación explícita del usuario.
- **Flujo de ramas:** todo desarrollo se realiza en la rama `develop` y se mergea hacia `main` mediante fast-forward una vez validado y aprobado.
- **Mensajes de commit:** seguir la especificación *Conventional Commits* en minúsculas y español (`feat: ...`, `fix: ...`, `chore: ...`, `docs: ...`). Estrictamente una sola línea de título, sin cuerpo, saltos de línea ni viñetas adicionales.
- **Despliegue:** Cloudflare Pages sirve el sitio estático y las Pages Functions, con D1 (`DB`) y KV (`KV`) como bindings de producción.

## 10. CI/CD

- **Disparadores:** `push` y `pull_request` a `main`/`develop`; `concurrency` con cancelación de ejecuciones previas.
- **Jobs (`.github/workflows/ci-cd.yml`):** `lint` → `types` → `test` → `deploy`.
  - `deploy` publica en **Cloudflare Pages** (`wrangler pages deploy dist/ --project-name=fluxdev-blog --branch=main`) solo en `push` a `main` y con todo verde.
- **Escaneo de secretos:** `gitleaks` (workflow reutilizable `ivndv/.github`).
