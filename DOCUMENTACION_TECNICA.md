---

# DOCUMENTACIÓN TÉCNICA DE FRONT END

## CHAMO IMPORT S.R.L.

> **Documento interno · Propiedad exclusiva de CHAMO IMPORT S.R.L. · Uso restringido**
>
> Catálogo web mayorista y panel administrativo — Frontend construido con Next.js 16, React 19 y TypeScript.

| Dato | Valor |
| --- | --- |
| Propietario | **CHAMO IMPORT S.R.L.** — Lima, Perú |
| Título | **Documentación Técnica de Front End — CHAMO IMPORT** |
| Tipo de documento | Documento técnico único / handoff para desarrolladores |
| Versión | 1.0 |
| **Fecha de redacción** | **Lunes 16 de noviembre de 2026** (lunes de la semana pasada) |
| Última validación técnica | 27 de noviembre de 2026 |
| Rama documentada | `main` @ `dec844b` (sincronizada con `origin/main`) |
| Repositorio | `https://github.com/chamodevsrl-cell/frontchamo.git` |
| Ruta local | `C:\Users\rosver\frontchamo` |
| Destinatarios | Área de **Desarrollo de Software** de CHAMO IMPORT S.R.L. y personal autorizado de carreras técnicas afines (Desarrollo de Software, Ingeniería de Sistemas o equivalentes) |
| Estado general | Frontend terminado y compilable; **backend, CMS y sesiones aún en mock/localStorage** |
| Próximo gran cambio | Integración por API con un **ERP/POS de ventas de tercero** (stock y ventas web) |

---

## Advertencia legal y uso restringido

**Este documento y el código que describe son propiedad de CHAMO IMPORT S.R.L.** Su consulta está permitida únicamente al personal autorizado del área de Desarrollo de Software de la empresa, o a personas de carreras técnicas afines **expresamente autorizadas** por la empresa para fines de formación, mantenimiento o continuación del proyecto.

**ESTÁ PROHIBIDO:**

- El **uso malicioso** del documento o del sistema: sabotaje, manipulación de datos, suplantación de identidad, evasión de permisos o explotación de vulnerabilidades.
- Copiar, distribuir, publicar, vender, ceder o compartir este documento o su contenido con terceros **sin autorización escrita** de la empresa.
- Introducir código malicioso, puertas traseras, mineros, ransomware o cualquier artefacto que ponga en riesgo la información de la empresa o de sus clientes.
- Usar las credenciales de demostración (§8.3) para acceder a sistemas reales, ni reutilizarlas en producción.
- Extraer, modificar o borrar información de clientes, precios, stock o pedidos sin una tarea autorizada.
- Realizar ingeniería inversa, auditorías de seguridad o pruebas de carga sobre entornos productivos sin permiso formal.
- Modificar las zonas protegidas (ver “No tocar si no se sabe”) sin revisión del responsable técnico.

El incumplimiento puede generar **responsabilidad administrativa, civil y penal**, además de la baja inmediata del acceso al repositorio. Cualquier uso indebido debe reportarse al responsable del área de Desarrollo de Software de CHAMO IMPORT S.R.L.

> Nota: los datos de ejemplo, credenciales demo y textos provisionales que aparecen en este documento **no son información oficial de la empresa** y no deben salir del entorno de desarrollo.

---

## Índice general y pautas por sección

Cada fila indica **para qué sirve** la sección y **cuándo debe cambiarla**. Si tu tarea no encaja en ninguna fila, pregunta antes de editar.

| # | Sección | Uso (para qué sirve) | Sugerencia de cambio (cuándo actualizarla) | Quién la toca |
| --- | --- | --- | --- | --- |
| Portada | Identidad, fecha, destinatarios | Saber de quién es el documento y para quién es | Solo por decisión de la empresa o cambio de versión | Coordinación / empresa |
| Legal | Reglas de uso y prohibiciones | Evitar uso malicioso o no autorizado | Solo por Gerencia/Legal; nunca por un dev suelto | Gerencia / Legal |
| Índice | Mapa y pautas de cada sección | Encontrar qué leer y qué actualizar | Al agregar, quitar o renombrar una sección | Desarrollo |
| No tocar | Zonas protegidas y reglas de oro | Evitar cambios en código crítico sin saber | Al cambiar permisos, criticidad o responsables | Líder técnico |
| 0 | Cómo usar este documento | Precedencia, regla de update y comandos de auditoría | Cuando cambien las reglas de documentación o los scripts | Desarrollo |
| 1 | Resumen ejecutivo | Foto rápida del estado del proyecto | Cuando cambie el estado general o el próximo hito | Líder técnico |
| 2 | Stack y entorno | Versiones, scripts, configuración y marca | Al actualizar `package.json`, `next.config.ts` o tokens | Desarrollo |
| 3 | Puesta en marcha | Instalar, levantar y verificar el proyecto | Cuando cambien scripts, requisitos o datos demo | Desarrollo |
| 4 | Mapa del código | Dónde vive cada archivo | Al crear, mover o borrar archivos/carpetas | Desarrollo |
| 5 | Arquitectura en runtime | Providers, composición del home y rutas | Al tocar `app/layout.tsx`, `app/page.tsx` o rutas | Desarrollo |
| 6 | Modelos de datos | Tipos de tienda, panel, CMS y sesión | Al cambiar `types/admin.ts`, `data/products.ts` o `lib/cms.ts` | Desarrollo / Backend |
| 7 | Estado de la persistencia | Qué está en localStorage, memoria o cookie | Cada vez que se migra una pieza a backend | Desarrollo / Backend |
| 8 | Autenticación y permisos | Sesiones, cookie, roles y credenciales demo | Al cambiar login, cookie, roles o permisos | Seguridad / Desarrollo |
| 9 | Contrato HTTP | Endpoints, convenciones y namespace | Al crear o modificar cualquier endpoint | Backend + Front |
| 10 | Los 42 TODO Backend | Puntos exactos de integración y su orden | Cada vez que se resuelve o reclasifica un TODO | Backend + Front |
| 11 | Deuda y riesgos | Riesgos actuales y mitigación | Al cerrar un riesgo o abrir uno nuevo | Líder técnico |
| 12 | Integración ERP/POS | Diseño de la futura conexión con el ERP | A medida que se defina con el proveedor | Arquitectura / Negocio |
| 13 | Manual operativo corto | Qué puede hacer hoy el negocio | Cuando cambie algo visible para el usuario | Producto / Negocio |
| 14 | Checklist de producción | Requisitos antes del despliegue / cutover | Antes de cada release o corte a backend real | Release |
| 15 | Apéndice | Ramas, verificación y glosario | Al cambiar de rama o ejecutar una verificación | Desarrollo |

---

## No tocar si no se sabe — zonas protegidas

**Regla principal: si no entiendes qué hace algo, no lo cambies.** Pregunta al responsable del área de Desarrollo de Software. "No tocar" no es desconfianza: es control de cambios.

### Zonas que requieren revisión explícita

| Zona | Por qué no tocarla “a ojo” | Qué hacer antes |
| --- | --- | --- |
| `app/admin/actions.ts`, `lib/auth.ts` | Manejan la cookie del panel y la verificación de sesión. Un error abre o cierra el acceso al panel | Leer §8 y §9.2; validar con `npm run build` |
| `lib/auth-local.ts` (`hashPassword`) | Cambiar el hash rompe cuentas ya guardadas y puede debilitar la seguridad | Leer §6.4 y §11.2; no reutilizar en backend |
| `services/adminApi.ts` | Es el mock con el que se prueban los 31 tests; su firma es el contrato del panel | Leer §9.2; mantener firma y tipo de retorno |
| `types/admin.ts` | Es el contrato TS que consume todo el panel | Leer §6.2/§6.3; avisar a Backend |
| `app/globals.css` (tokens `brand-*`) | Afecta a todo el sitio (navbar, footer, cards, dark mode) | Confirmar con diseño/negocio |
| `components/AuthProvider.tsx`, `ContentProvider.tsx`, `CartProvider.tsx`, `FavoritesProvider.tsx`, `CompareProvider.tsx` | Providers globales: un error rompe todas las páginas | Leer §5.1 y §7; probar las 5 rutas principales |
| `next.config.ts` y variables de entorno | Pueden exponer dominios de imágenes o secretos al bundle | Nunca usar `NEXT_PUBLIC_*` para secretos del ERP |
| `data/contact.ts`, `data/legal.ts`, `data/company.ts` | Contienen datos oficiales y textos legales | Confirmar con el cliente antes de editar |
| Ramas `cursor/*` y cualquier merge | La rama divergente borra secciones completas (§15.1) | Revisar diff con el líder técnico; nunca hacer fast-forward |
| `DOCUMENTACION_TECNICA.md` | Es la fuente única de verdad | Seguir §0.2: actualizar en el mismo commit y con la sección correcta |

### Reglas de oro

1. Lee primero la fila correspondiente del **índice** y la sección indicada.
2. Si ves un `// TODO Backend`, **respeta el contrato de §9**; no lo reemplaces “a ojo” ni cambies la firma de la función.
3. No mezcles `FeaturedProduct` (tienda) con `Product` (panel), ni la sesión de tienda con la del panel (§6).
4. No cambies el orden de los providers en `app/layout.tsx` (§5.1).
5. No subas secretos, credenciales reales ni imágenes en base64 al repositorio (§9.4).
6. No borres las notas históricas de `docs/cambios/`; son la bitácora.
7. Todo cambio termina con `npm run build`, `npm test`, `npm run lint` y la actualización de este documento.
8. **Si tu cambio necesita tocar tres o más zonas protegidas a la vez, detente y pide revisión.**

---

## 0. Cómo usar este documento

### 0.1 Precedencia

Este archivo **absorbe y reemplaza** como referencia técnica a:

- `README.md`
- `FRONTEND_DOCUMENTATION.md`
- `API_CONTRACT.md`
- `API_CONTRACT_TIENDA.md`
- `CLAUDE.md` / `AGENTS.md` (memoria de agentes)
- `docs/MANUAL.md`
- `docs/README.md`
- `docs/backend-handoff/README.md` y `docs/backend-handoff/MAPA-CONEXION.md`
- `docs/SUGERENCIAS.md`

Los archivos anteriores se conservan en el repo **solo como bitácora histórica** (`docs/cambios/`) o referencia legacy. Si hay contradicción entre este documento y cualquiera de ellos, **manda este documento**. No se eliminaron archivos para no perder historial; si se decide limpiar el repo, convertirlos en stubs que apunten aquí.

### 0.2 Regla de actualización

Todo cambio de código, texto o imagen debe actualizar **este único archivo** en el mismo commit. Específicamente:

| Si cambia… | Actualizar sección |
| --- | --- |
| dependencias / scripts | §2, §3 |
| rutas o componentes | §4, §5 |
| tipos o modelos | §6 |
| persistencia / auth | §7, §8 |
| endpoints | §9 |
| integración backend/ERP | §10, §12 |
| comportamiento visible | §13 |
| antes de producción | §14 |

### 0.3 Comandos de auditoría rápida

```powershell
# Puntos exactos de integración pendiente (debe dar 42 hoy)
$files = Get-ChildItem . -Recurse -File -Include *.ts,*.tsx |
  Where-Object { $_.FullName -notmatch '\\(node_modules|\.next)\\' }
(Select-String -Path $files.FullName -SimpleMatch 'TODO Backend').Count

# Verificación completa
npm run build
npm test
npm run lint
```

---

## 1. Resumen ejecutivo

**Qué es:** catálogo web mayorista de **Chamo Import S.R.L.** (ferretería e importaciones, Lima — Perú). Incluye tienda pública y panel de administración con roles/permisos.

**Stack:** Next.js 16 (App Router) + React 19 + TypeScript strict + Tailwind CSS v4 + Lucide + Framer Motion + Vitest.

**Tamaño observado:** ~45 archivos `.tsx` en `app/`, ~82 en `components/`, **70 rutas** en el build de producción (22 fichas de producto pregeneradas con `generateStaticParams`).

**Verificación de esta versión ejecutada el 27 de noviembre de 2026 (la redacción original es del lunes 16 de noviembre de 2026):**

| Comando | Resultado |
| --- | --- |
| `npm run build` | ✅ Compila, pasa TypeScript, genera 70/70 páginas |
| `npm test` | ✅ 31/31 tests (1 archivo: `tests/smoke.test.ts`) |
| `npm run lint` | ⚠️ 0 errores, 2 warnings (imports sin usar en `components/CategoriesGrid.tsx`) |

**Conclusión técnica:** es un frontend sólido, documentado y desplegable, pero **todavía no es un sistema de producción**: el catálogo es un array estático, el CMS y las cuentas viven en `localStorage`, el panel usa un mock en memoria, y las credenciales de demo están escritas en el código. El siguiente hito es conectar un backend real y, después, el ERP/POS (§12).

**Riesgo de Git:** existe una rama remota `origin/cursor/ejecutar-pendientes-1bc3` con **172 archivos modificados (+3.383 / −10.844 líneas)** que elimina grandes secciones actuales. No fusionar sin revisión; ver §15.1.

---

## 2. Stack y entorno

### 2.1 Versiones (`package.json`)

| Paquete | Versión | Uso |
| --- | --- | --- |
| `next` | 16.3.4 | Framework / App Router / Turbopack |
| `react`, `react-dom` | 19.2.8 | UI |
| `typescript` | ^5 | `strict: true` (`tsconfig.json`) |
| `tailwindcss`, `@tailwindcss/postcss` | ^4 | Estilos; tokens en `app/globals.css`, sin `tailwind.config` |
| `lucide-react` | ^1.42.0 | Iconografía |
| `framer-motion` | ^13.3.0 | Preloader / loader |
| `eslint`, `eslint-config-next` | ^9 / 16.3.4 | Lint |
| `vitest`, `@vitejs/plugin-react`, `vite-tsconfig-paths` | ^3.2.7 / ^6.1.1 / ^6.1.1 | Tests unitarios |

Requisito: **Node.js 20+** y npm.

> ⚠️ `AGENTS.md` advierte que esta instalación de Next.js 16 puede tener breaking changes frente al Next "clásico". Antes de usar APIs nuevas, revisar `node_modules/next/dist/docs/`.

### 2.2 Scripts

```bash
npm run dev     # next dev → http://localhost:3000
npm run build   # next build (incluye type-check completo)
npm run start   # next start (build de producción)
npm run lint    # eslint
npm test        # vitest run
```

### 2.3 Configuración

- `next.config.ts`:
  - `allowedDevOrigins`: `localhost`, `127.0.0.1` y los de la variable de entorno `ALLOWED_DEV_ORIGINS` (separada por comas) para probar por IP de LAN.
  - `images.remotePatterns`: solo `https://images.unsplash.com/**` (fotos de ejemplo de productos).
- `tsconfig.json`: `strict: true`, `noEmit`, `moduleResolution: "bundler"`, alias `@/* → ./*`.
- `vitest.config.mts`: `environment: "node"`, incluye solo `tests/**/*.test.ts`.
- Fuentes: Barlow (cuerpo, `--font-barlow`) y Barlow Semi Condensed (titulares/precios, `--font-barlow-semi-condensed`) cargadas con `next/font/google` en `app/layout.tsx`.
- Idioma base: `<html lang="es">`.

### 2.4 Identidad visual y datos oficiales

| Token | Hex | Uso |
| --- | --- | --- |
| `brand-dark` | `#0B3554` | Barra superior, footer, botón de categorías |
| `brand-primary` | `#127EC9` | Navbar, CTAs, bordes, acentos |
| `brand-gold` | `#E4B714` | Badges Oferta/Nuevo, separadores, activo del nav |
| `brand-gray` | `#F4F4F4` | Fondos suaves |
| `brand-whatsapp` | `#25D366` | CTA flotante |

- Razón social: **Chamo Import S.R.L.**
- Teléfono: **+51 959 723 602**
- WhatsApp de cotización: **+51 936 608 583** → `https://wa.me/51936608583`
- Correo `ventas@chamoimport.com`: **provisional, confirmar con el cliente**.
- Maps: `https://maps.app.goo.gl/mrh3WueTJErXS2sg6`
- Datos centralizados en `data/contact.ts`; cifras oficiales de empresa en `data/company.ts`.
- `CATALOG_PDF_SRC` (`data/media.ts`) está **vacío**: el botón flotante del PDF no tiene archivo todavía.

---

## 3. Puesta en marcha y verificación

```powershell
cd C:\Users\rosver\frontchamo
npm install
npm run dev
```

Checklist de verificación antes de cualquier commit importante:

1. `npm run build` — debe pasar TypeScript y generar las 70 rutas.
2. `npm test` — 31 tests de smoke/contratos.
3. `npm run lint` — 0 errores (los 2 warnings actuales son deuda menor).
4. Revisar que los `// TODO Backend` tocados sigan teniendo contrato en §9.
5. Actualizar este documento (§0.2).

**Estado de ejemplos/demo que NO son datos oficiales:**

- 22 SKUs de ejemplo en `data/products.ts` (imágenes de Unsplash).
- 3 slides reales en `public/images/slider/baner-1..3.png`.
- 7 categorías en `data/home.ts`: Ferretería, Electricidad (`slug: electricos`), Seguridad, Hogar, Herramientas, Construcción, Pinturas.
- Credenciales de demo del panel en `services/adminApi.ts` (§8.3). **Borrar antes de producción.**

---

## 4. Mapa del código

```text
app/                         App Router: páginas, layouts, Server Actions y API
  layout.tsx                 Root layout: fuentes, providers globales, Footer, CTAs, cursor
  globals.css                Tokens de marca + Tailwind v4 + animaciones
  page.tsx                   Home
  api/productos/route.ts     Única API pública hoy: GET ?q=&category=&brand=
  loading.tsx                Skeleton de carga
  producto/[id]/             Ficha pública a pantalla completa
  catalogo/, ofertas/, categorias/, carrito/, favoritos/, comparar/, cuenta/
  login/, contacto/, cotizar/, nosotros/, terminos/, privacidad/
  admin/actions.ts           Server Actions (cookies + llamadas al mock)
  admin/(panel)/             Panel protegido por cookie (14 secciones)

components/                  UI reutilizable (82 .tsx)
  providers/ (en raíz)       AuthProvider, ContentProvider, CartProvider,
                             FavoritesProvider, CompareProvider
  Navbar.tsx                 Header de 3 niveles + drawer móvil
  ProductDetail.tsx          Ficha: galería, tipo de compra, specs, relacionados
  ProductCatalog.tsx, ProductCard.tsx, CatalogFilters.tsx, CatalogPagination.tsx
  HeroSlider.tsx, BrandsCarousel.tsx, CategoriesGrid.tsx, FeaturedOffers.tsx
  Footer.tsx, WhatsAppFloat.tsx, CatalogPdfFloat.tsx, LegalModal.tsx
  Preloader.tsx, BrandLoader.tsx, IntroSplash.tsx, Reveal.tsx, WrenchCursor.tsx
  admin/                     AdminShell, tablas/cartas, formularios del wizard, CMS

data/                        Contenido estático tipado
  products.ts                FeaturedProduct[] + searchCatalog/getProductById/getRelatedProducts
  home.ts                    mainCategories, trustItems, distributorBrands
  contact.ts, company.ts, legal.ts, media.ts, page-banners.ts, team.ts,
  testimonials.ts, admin.ts  (admin.ts = gráfica/ranking demo)

lib/                         Lógica compartida
  auth.ts                    Sesión del panel (cookie + localStorage)
  auth-local.ts              Cuentas de la tienda (localStorage + SHA-256)
  admin-permissions.ts       Mapa ruta → permiso
  cms.ts                     Tipo CmsState, merge con valores de fábrica
  cms-image.ts               Archivo → data URL base64
  image.ts, format.ts, admin-hero.ts

services/
  adminApi.ts                Cliente MOCK del panel (300 ms de latencia artificial)

types/admin.ts               Contrato TS del panel (Product, Order, AuthSession…)
tests/smoke.test.ts          31 tests (datos + contrato del mock)
public/images/               Slider, logo, categorías, marcas
docs/cambios/                Bitácora histórica (no es documentación técnica)
```

---

## 5. Arquitectura en runtime

### 5.1 Árbol de providers (`app/layout.tsx`)

```text
<html lang="es">
  <body>
    <Preloader />
    <AuthProvider>            ← cuentas de tienda + verificación de sesión de panel
      <ContentProvider>       ← CMS local (localStorage)
        <CartProvider>        ← carrito/cotización
          <FavoritesProvider>
            <CompareProvider>
              <WrenchCursor />
              <IntroSplash />
              {children}
              <Footer />
              <CatalogPdfFloat /> + <WhatsAppFloat />
              <AuthModal />
```

Consecuencia: cualquier cambio en un provider afecta a **todas** las páginas. Son client components.

### 5.2 Composición del home (`app/page.tsx`)

```text
Navbar → HeroSlider → BrandsCarousel → TrustInfoBar
       → main: CategoriesGrid → FeaturedOffers → Testimonials
       → CompanyStats (unido al footer con separador brand-gold)
```

Cada bloque envuelto en `Reveal` (fade/slide al entrar en viewport, respeta `prefers-reduced-motion`).

### 5.3 Inventario de rutas

| Grupo | Rutas | Modo de render |
| --- | --- | --- |
| Públicas estáticas | `/`, `/carrito`, `/categorias`, `/comparar`, `/contacto`, `/cotizar`, `/cuenta*`, `/favoritos`, `/login`, `/nosotros`, `/privacidad`, `/terminos` | `○` prerenderizadas |
| Públicas dinámicas | `/catalogo`, `/categorias/[slug]`, `/ofertas` | `ƒ` bajo demanda (lean `searchParams`) |
| Fichas | `/producto/[id]` (22 ids) | `●` SSG vía `generateStaticParams` |
| API | `GET /api/productos` | `ƒ` route handler |
| Panel | `/admin`, `/admin/productos` (alta, edición, unidades), `/admin/pedidos`, `/admin/usuarios`, `/admin/roles`, `/admin/categorias`, `/admin/marcas`, `/admin/clientes`, `/admin/inventario`, `/admin/ofertas`, `/admin/banners`, `/admin/equipo`, `/admin/ajustes[/footer|canales]`, `/admin/configuracion`, `/admin/reportes` | `ƒ` protegidas por cookie |
| Login del panel | `/admin/login` | Redirige: con sesión → `/admin`; sin sesión → `/login` |

> Nota: `app/admin/(panel)/layout.tsx` redirige a **`/login`** cuando no hay sesión (el comentario histórico decía `/admin/login`; la ruta `/admin/login` es solo un redirector). El modal de "Mi cuenta" es la puerta de entrada real del staff.

### 5.4 Protección del panel

`app/admin/(panel)/layout.tsx` llama a `getAdminSession()` en servidor (lee cookie, sin latency del mock) y redirige si es `null`. El sidebar filtra secciones con `hasAdminPermission()` (`lib/admin-permissions.ts`).

---

## 6. Modelos de datos

**Regla de oro:** hay **tres dominios distintos**. No mezclarlos.

| Dominio | Tipo | Archivo | Consumidor |
| --- | --- | --- | --- |
| Tienda pública | `FeaturedProduct` | `data/products.ts` | Home, catálogo, ficha, carrito, favoritos, comparar |
| Panel admin | `Product` | `types/admin.ts` | `/admin/productos`, KPIs, ofertas del panel |
| Cuentas de tienda | `AuthUser` / `StoredAccount` | `lib/auth-local.ts` | Navbar, `/cuenta` |
| Sesión del panel | `AuthSession` | `types/admin.ts` | `/admin`, "Administrar" en el navbar |
| CMS | `CmsState` | `lib/cms.ts` | Toda la tienda vía `useSiteContent()` |

### 6.1 `FeaturedProduct` (tienda)

```ts
type FeaturedProduct = {
  id: string; name: string; brand: string; sku: string;
  category: string;          // slug; determina "relacionados"
  categoryLabel: string;     // denormalizado
  price: number; oldPrice: number; wholesalePrice: number;
  discountPercent?: number;  // 0–100, NO un monto
  badge: "oferta" | "destacado";
  stock: number;
  images: string[];          // images[0] = principal; no hay campo `image`
  description: string; features: string[];
  specs: { label: string; value: string }[];
  packaging: { unidad: string; docena: string; caja: string };
  warning: string;
};
```

`packaging` aquí es un objeto fijo de 3 claves, mientras que en el panel (`Product.packaging`) es un **array libre** de `{ unit, content }`. Esa diferencia es una de las deudas a unificar (§11.4).

### 6.2 `Product` (panel)

```ts
interface Product {
  id: string; sku: string; name: string; brand: string;
  categoryId: string; subcategoryId: string;
  price: number; stock: number; minStock: number;
  status: "active" | "draft" | "archived";
  images: string[];
  descriptionShort: string; descriptionFull: string;
  isFeatured: boolean; isOnOffer: boolean;
  oldPrice: number | null; discountPercent: number | null;
  packaging: { unit: string; content: string }[];
  specs: { label: string; value: string }[];
  createdAt: string; // ISO-8601
}
```

`seedProducts()` en `services/adminApi.ts` convierte cada `FeaturedProduct` en un `Product`: `minStock = 10`, `stock = 4` cada 7º SKU, `status: "draft"` para ofertas con índice > 18. Es solo relleno de demo.

Otros tipos del panel: `Category`, `MeasurementUnit`, `PanelRole`, `PanelUser`, `Order`, `OrderItem`, `DashboardKPIs`, `AdminPermission`. Fuente: `types/admin.ts`.

### 6.3 Sesión y permisos del panel

```ts
interface AuthSession {
  id: string; name: string; email: string;
  role: "admin" | "editor";     // permiso grosero
  token: string;
  roleId: string;               // roleIds[0], compatibilidad
  roleIds: string[];            // un usuario puede tener varios roles
  permissions: AdminPermission[]; // UNIÓN de los permisos de todos sus roles
}
```

`AdminPermission` (13 valores): `dashboard`, `productos`, `categorias`, `marcas`, `pedidos`, `clientes`, `inventario`, `ofertas`, `banners`, `reportes`, `usuarios`, `roles`, `configuracion`. Coincide 1:1 con el sidebar.

Mapeo ruta → permiso (`lib/admin-permissions.ts`):

| Ruta | Permiso |
| --- | --- |
| `/admin` | `dashboard` |
| `/admin/productos`, `/admin/productos/nuevo`, `/admin/productos/unidades` | `productos` |
| `/admin/categorias` | `categorias` |
| `/admin/marcas` | `marcas` |
| `/admin/pedidos` | `pedidos` |
| `/admin/clientes` | `clientes` |
| `/admin/inventario` | `inventario` |
| `/admin/ofertas` | `ofertas` |
| `/admin/banners` | `banners` |
| `/admin/equipo`, `/admin/ajustes`, `/admin/configuracion` | `configuracion` |
| `/admin/reportes` | `reportes` |
| `/admin/usuarios` | `usuarios` |
| `/admin/roles` | `roles` |

### 6.4 Cuentas de la tienda

```ts
type StoredAccount = {
  id: string; name: string; email: string;
  salt: string; passwordHash: string;
  role: "customer" | "admin";
  phone: string; photo: string; company: string; ruc: string;
  bio: string; banner: string;
};
type AuthUser = Omit<StoredAccount, "salt" | "passwordHash">;
```

Contraseña: `SHA-256(salt + ":" + password)` calculada **en el navegador** (`hashPassword()` en `lib/auth-local.ts`). Regla de demo: la primera cuenta creada en el navegador queda con `role: "admin"` de la tienda. **No trasladar a producción** (§11.2).

### 6.5 `CmsState` (contenido editable)

```ts
type CmsState = {
  slides: CmsSlideOverride[];
  categories: CmsCategoryOverride[];
  customCategories: CmsCustomCategory[];
  footer: CmsFooter;                // tagline, dirección, mapa, horario,
                                    // whatsapp, teléfono, correo, redes, pagos
  pageBanners: CmsPageBannerOverride[];
  team: CmsTeamMember[];
  offerBanner: CmsOfferBannerTile[]; // siempre 4 secciones en /ofertas
  brands: CmsBrand[];                // orden del carrusel; hidden: true oculta
};
```

`emptyCmsState` + las funciones `mergeSlides`, `mergeCategories`, `mergePageBanners`, `visibleTeam`, `visibleBrands` hacen que el sitio caiga a valores de fábrica (`data/home.ts`, `data/media.ts`, `data/page-banners.ts`, `data/team.ts`) cuando no hay override.

`CmsOfferBannerTile`: `{ id, image, alt, productId, url, label }`. Si `url` tiene contenido, gana sobre `productId` (que apunta a un `FeaturedProduct.id`, no a un `Product` del panel).

### 6.6 Carrito, favoritos y comparar

```ts
CartLine[]      // { productId, quantity, unitPrice, wholesaleUnitPrice }
string[]        // favoritos: ids de FeaturedProduct
string[]        // comparar: máx. 3 ids (COMPARE_LIMIT)
```

Guardan solo ids; los providers resuelven el producto con `getProductById()` y omiten silenciosamente las líneas cuyo id ya no existe. **Mantener ese comportamiento** con un eventual `404` del backend.

---

## 7. Estado real de la persistencia

| Pieza | Dónde vive hoy | Clave / mecanismo | Alcance |
| --- | --- | --- | --- |
| Catálogo público | `data/products.ts` | Array estático en código | Igual para todos; no editable sin deploy |
| Ficha y relacionados | `data/products.ts` | `getProductById` / `getRelatedProducts` en cliente | Sin HTTP |
| CMS del panel | `ContentProvider.tsx` + `lib/cms.ts` | `localStorage: chamo-cms-v1` | **Solo el navegador que edita** |
| Cuentas de tienda | `lib/auth-local.ts` | `chamo-accounts-v1` | Por navegador/dispositivo |
| Sesión de tienda | `AuthProvider.tsx` | `chamo-session-v1` | Por navegador |
| Perfil (foto, etc.) | `AuthProvider.tsx` | `chamo-profiles-v1` | Por navegador; foto en base64 |
| Carrito | `CartProvider.tsx` | `chamo-cart-v1` | Por navegador |
| Favoritos | `FavoritesProvider.tsx` | `chamo-favorites-v1` | Por navegador |
| Comparar | `CompareProvider.tsx` | `chamo-compare-v1` | Por navegador |
| Sesión del panel | `lib/auth.ts` + Server Actions | Cookie `chamo_admin_session` + `chamo-admin-session-v1` | Por navegador |
| Productos/pedidos/KPIs del panel | `services/adminApi.ts` | Memoria del proceso (latencia 300 ms) | Se resetea al reiniciar el server |
| Gráfica 7 días / ranking SKUs | `data/admin.ts` | Datos fijos | Ni mock de red |
| Contacto/Cotizar | `openWhatsApp()` | Sin persistencia | Se pierde si se pierde el chat |

**Implicación de negocio:** hoy un administrador que edita banners, categorías, footer o marcas **solo lo ve en su propia computadora**. Es la prioridad número 1 de backend.

---

## 8. Autenticación y permisos

### 8.1 Dos sistemas separados

| | 🛒 Tienda | 🎛️ Panel |
| --- | --- | --- |
| Tipos | `AuthUser`, `StoredAccount` | `AuthSession`, `PanelUser` |
| Storage | `chamo-session-v1`, `chamo-accounts-v1` | Cookie `chamo_admin_session` + copia en `localStorage` |
| Login | Modal "Mi cuenta" (`AuthModal` / `AuthForm`) | Mismo modal, luego `loginAdminAction()` |
| Verificación | Solo cliente | `verifyAdminSessionAction()` en servidor |
| Backend real | `POST /api/v1/store/*` | `POST /api/v1/auth/*` |

El navbar muestra **"Administrar"** solo si `verifyAdminSessionAction()` responde `ok`; con `401` se borra la copia local. `AuthProvider` hace esa verificación al cargar.

### 8.2 Cookie del panel

- `ADMIN_SESSION_COOKIE = "chamo_admin_session"`, duración 8 h, `SameSite=Lax`, `Path=/`.
- Hoy se escribe con `document.cookie` (`lib/auth.ts`) y desde Server Actions con `httpOnly: false` (`app/admin/actions.ts` línea 55, con `// TODO Backend`).
- Objetivo: que el **`Set-Cookie` del login sea `httpOnly + Secure + SameSite=Lax`** y que el front deje de escribir la cookie. Entonces la copia en `localStorage` deja de hacer falta.

### 8.3 Credenciales de demo (NO oficiales, borrar en producción)

Definidas en `services/adminApi.ts` y documentadas en `API_CONTRACT.md`:

| Usuario | Correo | Contraseña | Rol |
| --- | --- | --- | --- |
| THE WINTER | `thewinter@local.test` | `Criper@11` | Administrador |
| Admin Demo | `admin@local.test` | `admin123` | Administrador |
| Katia Ríos | `katia.demo@local.test` | `editor123` | Editor |
| Julio Paredes | `julio.demo@local.test` | `almacen123` | Almacén (**suspendido**) |

El campo `email` del login acepta **correo o nombre**. `loginAdmin()` valida credenciales en memoria; no usar correos reales de la empresa.

### 8.4 Server Actions del panel (`app/admin/actions.ts`)

`loginAdminAction`, `clearAdminSessionCookie`, `verifyAdminSessionAction`, `createProductAction`, `updateProductAction`, `deleteProductAction`, `updateOrderStatusAction`, `createRoleAction`, `createUnitAction`, `deleteUnitAction`, `createUserAction`, `updateUserAction`, `updateUserStatusAction`, `deleteUserAction`, `updateOwnProfileAction`, `createCategoryAction`, `updateCategoryAction`.

Patrón: devuelven `{ ok: true, ... }` o `{ ok: false, message }` porque las clases de error no cruzan bien el límite Server Action → cliente. Al conectar el backend, **mantener la firma** y cambiar solo el cuerpo.

---

## 9. Contrato HTTP objetivo

### 9.1 Convenciones

Base URL sugerida: **`/api/v1`** (mismo origen).

```json
// Éxito
{ "ok": true, "data": {} }

// Error
{ "ok": false, "error": { "code": "VALIDATION", "message": "..." } }
```

Códigos estables: `UNAUTHORIZED`, `FORBIDDEN`, `VALIDATION`, `NOT_FOUND`, `CONFLICT`, `INVALID_CREDENTIALS`.

Auth panel: `Authorization: Bearer <token>` + cookie `chamo_admin_session`.

> ⚠️ **Namespace:** `/api/v1/products` es **solo del panel** (`Product`, requiere sesión). El catálogo público es `/api/v1/catalog` (`FeaturedProduct`, público). Usar el mismo path para ambos sería un choque de tipos y de permisos.

### 9.2 Panel admin

| Método y ruta | Función en el front | Notas |
| --- | --- | --- |
| `POST /auth/login` | `loginAdmin` | Body `{ email, password }` (email = correo o nombre). `Set-Cookie` httpOnly. Errores `401 INVALID_CREDENTIALS`, `403 FORBIDDEN` si suspendido |
| `POST /auth/logout` | `logoutAdmin` | `{ loggedOut: true }` |
| `GET /auth/session` | `verifyAdminSession` | Mismo `AuthSession`; `401 UNAUTHORIZED` |
| `GET /dashboard/kpis` | `getDashboardKPIs` | `{ totalSales, pendingOrders, lowStockCount, newClientsCount }`, soles como número |
| `GET/POST /products` | `getProducts`, `createProduct` | Query `q`, `categoryId`, `status`, `brand`. Respuesta `data.items` + `total` |
| `GET/PUT/DELETE /products/:id` | `getProduct`, `updateProduct`, `deleteProduct` | El mock borra; backend recomendado: soft-delete a `archived` |
| `GET/POST /units` | `getUnits`, `createUnit` | Unidad/Docena/Caja son `isSystem: true` |
| `DELETE /units/:unitId` | `deleteUnit` | `403 FORBIDDEN` si `isSystem` |
| `GET/POST /categories` | `getCategories`, `createCategory` | `data.items`; `id` opcional (slug) |
| `PUT /categories/:id` | `updateCategory` | `name`, `description`, `image`, `status`, `icon` |
| `GET /orders` | `getOrders` | Query `status`; `data.items` + `total` |
| `PUT /orders/:orderId/status` | `updateOrderStatus` | `{ "status": "confirmed" }`; validar transiciones |
| `GET/POST /roles` | `getRoles`, `createRole` | `PanelRole` con `permissions` |
| `GET/POST /users` | `getUsers`, `createUser` | **`roleIds: string[]`**, nunca devolver contraseñas |
| `PUT /users/:userId` | `updateUser` | Parcial: `name`, `email`, `roleIds`, `password` opcional |
| `PUT /users/:userId/status` | `updateUserStatus` | `active` \| `suspended` |
| `DELETE /users/:userId` | `deleteUser` | El backend debe impedir borrarse a sí mismo |
| `PUT /users/me` | `updateOwnProfile` | Perfil propio; la foto NO viaja aquí |

Estados: producto `active|draft|archived`; categoría `active|hidden`; pedido `pending|confirmed|shipped|delivered|cancelled`; pago `yape|plin|transfer|cash|card`; envío `pickup|lima|provinces`.

Ejemplo de respuesta de listado (el mock devuelve el array plano; el HTTP debe envolverlo y el adaptador usar `data.items`):

```json
{
  "ok": true,
  "data": {
    "items": [{
      "id": "1", "sku": "TRU-7821",
      "name": "Taladro percutor 1/2\" 750W industrial",
      "brand": "TRUPER", "categoryId": "herramientas",
      "subcategoryId": "herramientas-general",
      "price": 89.9, "stock": 45, "minStock": 10, "status": "active",
      "images": ["https://…"],
      "descriptionShort": "Taladro percutor profesional…",
      "descriptionFull": "…", "isFeatured": true, "isOnOffer": true,
      "oldPrice": 105.0, "discountPercent": 20,
      "packaging": [{ "unit": "Unidad", "content": "1 taladro + llave mandril" }],
      "specs": [{ "label": "Material", "value": "Acero" }],
      "createdAt": "2026-08-10T12:00:00.000Z"
    }],
    "total": 22
  }
}
```

### 9.3 Tienda pública

| Método y ruta | Reemplaza en el front | Notas |
| --- | --- | --- |
| `GET /site-content` | Lectura de `CMS_KEY` en `ContentProvider.tsx` | Público. Si no hay fila, devolver `emptyCmsState` |
| `PUT /site-content` | `saveCms(patch)` | Body `Partial<CmsState>`, **merge parcial**. Permisos por sección: `categorias`, `ajustes`, `banners`, `equipo`, `marcas` |
| `GET /catalog?q=&category=&brand=` | `searchCatalog()` / `app/api/productos/route.ts` | Público. `data: FeaturedProduct[]` |
| `GET /catalog/:id` | `getProductById()` | `404 NOT_FOUND` tolerado por carrito/favoritos |
| `GET /catalog/:id/related?limit=4` | `getRelatedProducts()` | Misma categoría, excluye el id |
| `POST /store/register` | `createAccount()` | `Set-Cookie` httpOnly; hash **en servidor** con bcrypt/argon2 |
| `POST /store/login` | `verifyAccount()` | `401 INVALID_CREDENTIALS` |
| `POST /store/logout` | `logout()` | `{ loggedOut: true }` |
| `GET /store/session` | Hidratación de `AuthProvider` | `data: null` o `AuthUser` sin token |
| `PATCH /store/profile` | `updateAccountProfile()` | `name?`, `phone?`, `photo?`, `company?`, `ruc?`, `bio?`, `banner?` |
| `GET/PUT /store/cart` | `CartProvider` | Reemplaza el array completo; invitado sigue en `localStorage` |
| `GET/PUT /store/favorites` | `FavoritesProvider` | `data: string[]` |
| `GET/PUT /store/compare` | `CompareProvider` | `string[]`, máx. 3 también en backend; prioridad baja |

Carrito y favoritos al iniciar sesión: **fusionar** el estado local con el del servidor (sumar cantidades por `productId` repetido) y desde ahí usar HTTP. Con `401`, caer a `localStorage` de invitado sin romper la página.

### 9.4 Imágenes

Hoy `readCmsImageFile()` (`lib/cms-image.ts`) convierte archivos a **data URL base64** (hasta 60 MB por imagen) y las mete directo en `localStorage` o en el body del mock. Antes de subir fotos reales:

1. Crear `POST /api/v1/uploads` (multipart o URL prefirmada al bucket) → `{ ok: true, data: { url: "https://…" } }`.
2. Subir primero y guardar la **URL** en los campos `images[]`, `photo`, `image`, `src`.
3. Los tipos no cambian (`string`), solo el valor deja de ser base64.

El `saveCms()` actual ya captura `QuotaExceededError` y muestra un aviso rojo en vez de tumbar la página, pero **no elimina el límite** de ~5–10 MB del navegador.

---

## 10. Los 42 puntos de integración (`// TODO Backend`)

Conteo verificado el 27 de noviembre de 2026:

| Carpeta | Marcadores |
| --- | ---: |
| `services/` | 23 |
| `components/` | 12 |
| `lib/` | 3 |
| `app/` | 2 |
| `data/` | 2 |
| **Total** | **42** |

Puntos principales y su reemplazo:

| Archivo | Hoy | Objetivo |
| --- | --- | --- |
| `services/adminApi.ts` (23) | Mock en memoria + `delay(300)` | `fetch('/api/v1/...')` manteniendo firma y parseando `{ ok, data }` |
| `app/admin/actions.ts` (2) | Cookie `httpOnly: false` | `httpOnly + Secure` vía `Set-Cookie` del login |
| `components/ContentProvider.tsx` (2) | `localStorage.getItem(CMS_KEY)` / `setItem` | `GET` y `PUT /site-content` |
| `components/AuthProvider.tsx` (5) | Cuentas locales | `GET/POST /store/*` + cookie httpOnly |
| `components/CartProvider.tsx` (2) | `chamo-cart-v1` | `GET/PUT /store/cart` con sesión; invitado local |
| `components/FavoritesProvider.tsx` (2) | `chamo-favorites-v1` | `GET/PUT /store/favorites` |
| `components/CompareProvider.tsx` (1) | `chamo-compare-v1` | `GET/PUT /store/compare` (opcional) |
| `lib/auth-local.ts` (2) | SHA-256 en cliente | Borrar del cliente; hashear en servidor |
| `lib/cms-image.ts` (1) | Archivo → base64 | `POST /api/v1/uploads` |
| `app/api/productos/route.ts` (2) | `searchCatalog()` | `GET /api/v1/catalog` (o llamada directa a capa de datos) |
| `data/products.ts` (2) | `getProductById`, `getRelatedProducts` | `GET /catalog/:id` y `/related` |

### Orden de implementación recomendado

1. **Contratos y auth del panel** (§9.2) — es lo más autocontenido.
2. **CMS** (`site-content`) — lo que más se nota en negocio ("edito y no cambia para nadie").
3. **Catálogo público** (`catalog`) — unifica con el panel.
4. **Cuentas de tienda** (`store/*`) — habilita pedidos reales.
5. **Carrito / favoritos / comparar** — depende de cuentas.
6. **Uploads** — antes de fotos reales.
7. **Contacto/Cotizar** — opcional: hoy solo abre WhatsApp; si se quiere historial, `POST /quotes` y `/contacts` llamados **antes** de `openWhatsApp()` y sin bloquearlo si fallan.

---

## 11. Deuda y riesgos actuales

| # | Riesgo | Impacto | Mitigación |
| --- | --- | --- | --- |
| 1 | CMS en `localStorage` | Los cambios del admin no se comparten | `GET/PUT /site-content` (§9.3) |
| 2 | Hash SHA-256 en cliente + cookie no httpOnly | Inseguro en producción | Auth server-side con bcrypt/argon2 y cookie httpOnly/Secure |
| 3 | Credenciales demo en `services/adminApi.ts` | Acceso no autorizado si se despliega tal cual | Borrarlas al conectar backend |
| 4 | Dos catálogos (`FeaturedProduct` vs `Product`) y dos sesiones | Doble mantenimiento, ofertas del panel no se reflejan en tienda | Una sola tabla de SKUs expuesta con dos DTOs; una sola identidad |
| 5 | Imágenes base64 hasta 60 MB | Quota, JSON gigante, latencia | Endpoint de uploads + URLs |
| 6 | Paginación de 16 ítems recortada en el front (`?page=`) | Ineficiente con catálogo real | Paginación en servidor (`page`/`pageSize`) |
| 7 | Ficha lee `getProductById` del array estático | No se puede gestionar desde el panel | `GET /catalog/:id` |
| 8 | Textos legales y correo provisionales | Contenido no oficial | Reemplazar con redacción del cliente (`data/legal.ts`, `data/contact.ts`) |
| 9 | `CATALOG_PDF_SRC` vacío | Botón de PDF sin efecto | Subir PDF y setear la ruta |
| 10 | Un solo archivo de tests, sin UI/e2e | Regresiones visuales no detectadas | Añadir tests de componentes y un smoke de rutas |
| 11 | 2 warnings de ESLint | Ruido mínimo | Quitar imports en `components/CategoriesGrid.tsx` |
| 12 | Rama divergente con borrados masivos | Pérdida de trabajo si se mergea | Revisar §15.1 antes de cualquier merge |

---

## 12. Integración futura con ERP / POS de tercero

> Estado: **diseño propuesto, pendiente de validar con el proveedor**. Todo lo marcado como `TBD` debe definirse antes de escribir código de adapter.

### 12.1 Objetivo de negocio

Conectar el panel admin con el sistema ERP/POS de ventas de tercero para que:

1. Las **ventas web** queden registradas en el ERP (un solo origen de pedidos).
2. El **stock de productos** se lea desde el ERP (no de un array estático ni de un mock).
3. Se use **la misma base de datos / fuente de verdad** para web y ERP, evitando vender productos sin existencia, duplicar pedidos o dar información distinta al cliente.

### 12.2 Principios arquitectónicos

1. **El ERP es la fuente de verdad** de stock, precios, clientes y orden de venta. El front nunca "inventa" existencias.
2. **El front no habla directo con el ERP**: habla con nuestro BFF (`/api/v1/*`). El adapter del proveedor vive detrás. Cambiar de ERP no debe cambiar componentes React.
3. **Idempotencia en cada escritura**: toda creación de venta lleva una clave estable (`Idempotency-Key`) para que un reintento no duplique el pedido.
4. **Lectura con frescura explícita**: cada respuesta de stock lleva `source` y `updatedAt`; si es vieja, la UI dice "Consultar disponibilidad" en vez de mostrar un número confiable.
5. **Escrituras vía outbox**: si el ERP está caído, la venta se encola y se reintenta; nunca se pierde ni se duplica.
6. **Reconciliación diaria** comparando pedidos web vs ERP y stock local vs ERP, con alertas.
7. **Modo degradado**: sin comunicación con el ERP se puede navegar y cotizar, pero **no confirmar venta con stock desconocido**.

### 12.3 Lo que hay que preguntar al proveedor (TBD)

| Tema | Pregunta |
| --- | --- |
| API | ¿REST/SOAP/GraphQL? ¿URL de sandbox y producción? ¿Versión y contrato versionado? |
| Auth | ¿API key, OAuth2 client-credentials, token rotativo, HMAC? ¿Dónde guardar secretos? |
| Productos | ¿Cómo identificar el SKU? ¿Ids internos? ¿Jerarquía de categorías equivalente a `mainCategories`? |
| Stock | ¿Stock por almacén o consolidado? ¿Disponible vs físico? ¿Unidades de medida? |
| Precios | ¿Precio unitario, mayorista y por volumen? ¿Moneda (PEN)? ¿Impuestos incluidos? |
| Clientes | ¿RUC/DNI, razón social, teléfono? ¿Cómo buscar/crear un cliente desde la web? |
| Ventas | ¿Endpoint de creación de orden? ¿Cómo se confirma/cancela? ¿Estados exactos? |
| Idempotencia | ¿Acepta `Idempotency-Key`? ¿Query por número externo? |
| Webhooks | ¿Notifica cambios de stock? ¿Firma HMAC? ¿Reintentos y orden de eventos? |
| Límites | Rate limit, timeout, SLA, ventanas de mantenimiento |
| Datos | Zona horaria (America/Lima), formato de fechas, encoding, bytes máximos de imagen |
| Soporte | ¿Quién responde por discrepancias? ¿Hay entorno de pruebas con datos reales? |

### 12.4 Arquitectura objetivo

```text
                       ┌──────────────────────────┐
  Visitante / Admin ──▶│  Next.js (App Router)    │
                       │  componentes + providers │
                       └─────────────┬────────────┘
                                     │ fetch / Server Actions
                       ┌─────────────▼────────────┐
                       │  BFF  /api/v1/*          │  ← contrato ESTABLE (§9)
                       │  auth · catalog · orders │
                       └──────┬─────────────┬─────┘
                              │             │
                    ┌─────────▼────┐  ┌─────▼────────────┐
                    │ Base de datos│  │ services/erp/     │
                    │ propia (CMS, │  │ ErpClient         │ ← adapter del proveedor
                    │ sesiones,    │  │ mapeo + retry +   │
                    │ outbox)      │  │ circuit breaker   │
                    └─────────┬────┘  └─────┬──────────────┘
                              │             │ HTTPS / OAuth2 / HMAC
                       ┌──────▼─────────────▼────┐
                       │ ERP / POS de tercero     │
                       │ stock · precios · ventas│
                       └──────────────────────────┘

  ERP ──webhook──▶ /api/webhooks/erp ──▶ valida firma ──▶ actualiza espejo
                                                   └─▶ invalida caché del catálogo
```

**Regla:** el contrato de §9 no cambia cuando cambia el ERP. Solo cambia `services/erp/`.

### 12.5 Contratos internos nuevos sugeridos

Mantener los de §9 y agregar:

| Ruta | Propósito |
| --- | --- |
| `POST /api/v1/store/orders` | **Nuevo.** Convierte el carrito en orden y la envía al ERP vía outbox. Hoy el carrito solo abre WhatsApp. |
| `GET /api/v1/store/orders/:id` | Estado de la orden del cliente (con `externalOrderId`). |
| `GET /api/v1/catalog/:id/availability` | Stock fresco + `updatedAt` + `source: "erp"`. |
| `POST /api/webhooks/erp` | Recepciona cambios de stock/orden; verifica firma HMAC; idempotente por `eventId`. |
| `GET /api/v1/erp/health` | Estado del adapter (para monitors; **no** exponer secretos). |
| `GET /api/v1/admin/erp-sync` | Última sincronización, errores y eventos en dead-letter (permiso `configuracion`). |

### 12.6 Modelos espejo sugeridos

```ts
type ErpStockSnapshot = {
  productId: string;        // id interno, NO el id del ERP
  erpSku: string;           // mapping 1:1 con el ERP
  available: number;        // stock disponible (TBD: ¿por almacén?)
  physical?: number;
  updatedAt: string;        // ISO-8601 del evento del ERP
  syncedAt: string;         // ISO-8601 de cuando lo guardamos
  source: "erp_webhook" | "erp_pull" | "reconciliation";
  version: number;          // para descartar eventos viejos (out-of-order)
};

type StoreOrder = {
  id: string;               // id interno
  orderNumber: string;      // p. ej. CI-2026-00041 (ya existe en Order)
  externalOrderId: string | null;  // id del ERP; NUEVO en el tipo Order
  customerId: string | null;
  items: OrderItem[];
  total: number;            // PEN, número
  status: OrderStatus;      // mapeado desde el ERP (§12.8)
  idempotencyKey: string;   // única, estable
  createdAt: string;
  syncedAt: string | null;  // null = aún no confirmado por el ERP
};

type WebhookEvent = {
  eventId: string;          // PRIMARY KEY: dedupe
  type: "stock.changed" | "order.confirmed" | "order.cancelled";
  payload: unknown;
  receivedAt: string;
  processedAt: string | null;
  attempts: number;
};
```

**Mapeo de identidades:** tabla `erp_sku_map(internalProductId, erpSku, erpItemId, active)`. Nunca usar el id del ERP como clave primaria del front; si el ERP cambia de proveedor, solo cambia el mapa.

### 12.7 Flujos

**A. Catálogo y stock (lectura)**

1. El BFF sirve `/api/v1/catalog` desde la tabla espejo local (rápido), con `updatedAt` por SKU.
2. En segundo plano, un job consulta el ERP y actualiza el espejo; los webhooks aceleran el refresh.
3. Si `now - updatedAt > UMBRAL` (TBD, p. ej. 15 min), la ficha muestra **"Consultar disponibilidad"** en vez de un número exacto.
4. Al confirmar venta, se **revalida stock contra el ERP en vivo** (no se confía en el caché).

**B. Venta web (escritura)**

1. El carrito llama `POST /api/v1/store/orders` con `Idempotency-Key` derivada de `cartId + customerId`.
2. El BFF valida stock en vivo, calcula precios **en servidor** (no confiar en `unitPrice` del cliente) y crea la orden local en estado `pending`.
3. Inserta un evento en la **outbox** y responde `202 Accepted` con `externalOrderId: null` y estado `pending_sync`.
4. Un worker envía la orden al ERP con la misma idempotency key; guarda `externalOrderId` y marca `syncedAt`.
5. Si falla: reintento con backoff exponencial; tras N intentos va a dead-letter y alerta al panel (`/admin/erp-sync`).
6. El ERP confirma (webhook o polling) → `status: confirmed` → se muestra al cliente y al panel.

**C. Cambio de stock desde el ERP**

1. `POST /api/webhooks/erp` verifica la firma HMAC y el `eventId`.
2. Actualiza `ErpStockSnapshot` solo si `version` es mayor que la guardada (eventos pueden llegar desordenados).
3. Invalida la caché del catálogo y del `GET /catalog/:id/availability`.
4. Si el stock llega a 0, la tarjeta/ficha pasa a "Agotado" sin intervención manual.

**D. Reconciliación (diaria)**

- Comparar todas las órdenes con `syncedAt: null` contra el ERP por `idempotencyKey`.
- Comparar stock espejo vs ERP y registrar diferencias.
- Generar un reporte en `/admin/reportes` (el panel ya existe; hoy usa datos de `data/admin.ts`).

**E. ERP caído**

- Lectura: mostrar último snapshot con etiqueta "Actualizado hace X" / "Consultar disponibilidad".
- Escritura: **no confirmar**; encolar y avisar "Pedido registrado, confirmación pendiente". Nunca vendiendo stock desconocido como disponible.

### 12.8 Mapeo de estados (ejemplo, confirmar con el proveedor)

| ERP (TBD) | `OrderStatus` del front |
| --- | --- |
| `ABIERTO` / `PENDIENTE` | `pending` |
| `CONFIRMADO` / `FACTURADO` | `confirmed` |
| `DESPACHADO` | `shipped` |
| `ENTREGADO` | `delivered` |
| `ANULADO` / `CANCELADO` | `cancelled` |

No inventar estados nuevos en la UI sin antes ampliar `types/admin.ts` y este documento.

### 12.9 Impacto concreto en este repositorio

| Archivo actual | Cambio necesario |
| --- | --- |
| `data/products.ts` | Deja de ser fuente de verdad; queda como fallback de demo o se elimina |
| `app/api/productos/route.ts` | Pasa a leer el espejo/ERP (o se reemplaza por `/api/v1/catalog`) |
| `services/adminApi.ts` | Deja de ser mock: `getProducts`, `getOrders`, `getDashboardKPIs` leen ERP/BFF |
| `types/admin.ts` | Ampliar `Order` con `externalOrderId`, `syncedAt`, `idempotencyKey` |
| `components/CartProvider.tsx` | El checkout pasa por `POST /store/orders` en vez de solo WhatsApp |
| `components/ProductDetail.tsx`, `ProductCard.tsx` | Mostrar frescura de stock / "Consultar disponibilidad" |
| `app/admin/(panel)/pedidos` | Leer órdenes del ERP con el mismo `OrderStatus` |
| `app/admin/(panel)/inventario` | Pasar de mock a stock real (posiblemente por almacén) |
| `app/admin/(panel)/configuracion` | Nueva pantalla: credenciales del ERP, umbrales, estado de sincronía |
| `app/globals.css` | Posibles estados visuales nuevos (stock viejo, sync pendiente) |
| `next.config.ts` | `images.remotePatterns` debe incluir el dominio de fotos del ERP, si aplica |
| Variables de entorno | `ERP_BASE_URL`, `ERP_CLIENT_ID`, `ERP_CLIENT_SECRET`, `ERP_WEBHOOK_SECRET`, `ERP_SKU_MAP_VERSION` (nunca en el bundle del cliente) |

### 12.10 Plan por fases y criterios de aceptación

| Fase | Trabajo | Criterio de aceptación |
| --- | --- | --- |
| 0 — Decisiones | Responder §12.2 y §12.3; elegir fuente de verdad por campo | Documento firmado por negocio + proveedor; sandbox disponible |
| 1 — Shadow read | Adapter de solo lectura; poblar espejo de stock/productos | Catálogo idéntico al ERP en staging; `updatedAt` visible en consola; **0 cambios de UI** salvo badge de frescura |
| 2 — Escritura de ventas | `POST /store/orders`, outbox, idempotencia, `externalOrderId` | 100 ventas de prueba sin duplicados; reintento tras caída del ERP sin perder orden |
| 3 — Stock en vivo | Webhooks firmados + invalidación de caché + reconciliación | Cambio de stock en ERP se refleja en la web en < 60 s (TBD SLA) |
| 4 — Cutover | Apagar mocks y `data/products.ts`; borrar credenciales demo; monitoreo | `TODO Backend` en 0; build/tests verdes; dashboard con datos reales |
| 5 — Operación | Runbook de incidentes, alertas, propiedad de secretos | El negocio sabe qué hacer si el ERP no responde |

### 12.11 Riesgos específicos de la integración

| Riesgo | Mitigación |
| --- | --- |
| Doble escritura (web y ERP crean la misma venta) | Un solo productor de órdenes: la web vía BFF; idempotency key |
| Stock negativo / sobreventa | Revalidación en vivo antes de confirmar; reserva temporal si el ERP la soporta |
| Orden duplicada por reintento de red | `Idempotency-Key` + constraint unique en la tabla local |
| Eventos de webhook desordenados | `version` por SKU y dedupe por `eventId` |
| Latencia del ERP en la ficha | Caché con frescura explícita; tiempo de respuesta tope (TBD) |
| Secretos filtrados al bundle | Solo Server Actions / route handlers; nunca `NEXT_PUBLIC_*` |
| Cambio de precios entre carrito y confirmación | Recalcular precio en servidor; mostrar aviso si cambió |
| PII en logs | No loguear RUC/teléfono/contraseñas; máscara en `AdminApiError` |
| Timezones | ISO-8601 UTC en storage; mostrar America/Lima en UI |

---

## 13. Manual operativo corto (negocio / operación)

**Hoy se puede hacer sin programar:**

- Editar banners del home y de páginas → `/admin/banners`.
- Editar el banner de 4 secciones de ofertas → `/admin/ofertas`.
- Crear/editar categorías, marcas, equipo, footer y canales de atención → secciones de `/admin`.
- Crear/editar productos, unidades y estados de pedido → `/admin/productos`, `/admin/pedidos` (**en el mock**).

**Hoy NO funciona como producción:**

- Lo que edita el admin solo se ve en su navegador.
- Los productos del panel no son los que ve el cliente en la tienda.
- Las cuentas, carritos y favoritos no viajan entre dispositivos.
- El PDF del catálogo no tiene archivo; los textos legales y el correo son provisionales.
- No hay inventario ni ERP.

**Flujos visibles:** buscador → `/catalogo`; clic en producto → `/producto/[id]`; carrito y cotización → WhatsApp prellenado; "Cotizar línea" en cada categoría → WhatsApp con el nombre de la línea. Paginación de 16 productos por página en catálogo/ofertas/categoría. Modal de términos y privacidad en el footer.

> Al conectar el ERP (§12), este capítulo debe reescribirse: dejarán de ser "mocks" y pasarán a ser operaciones reales con estados de sincronía.

---

## 14. Checklist antes de producción / cutover

- [ ] 0 credenciales demo en el repo (§8.3).
- [ ] 42 `TODO Backend` resueltos o reclasificados documentadamente.
- [ ] Cookie de panel `httpOnly + Secure + SameSite=Lax`, emitida por el servidor.
- [ ] Contraseñas hasheadas en servidor (bcrypt/argon2); borrar `hashPassword()` del cliente.
- [ ] CMS compartido vía `GET/PUT /site-content`, con permisos por sección.
- [ ] Un solo catálogo (SKU) con DTOs para tienda y panel.
- [ ] Uploads reales; ningún base64 en `localStorage`; `CATALOG_PDF_SRC` con archivo.
- [ ] Paginación en servidor.
- [ ] Stock y ventas gobernados por el ERP; idempotencia, outbox y reconciliación activos.
- [ ] Timeouts, reintentos, circuit breaker y dead-letter con alertas.
- [ ] Secretos solo en variables de entorno del servidor.
- [ ] Textos legales, correo y cifras confirmados por el cliente.
- [ ] `npm run build`, `npm test`, `npm run lint` verdes (warnings resueltos).
- [ ] Tests de UI/e2e de los flujos críticos (login, carrito→orden, ficha, CMS).
- [ ] Rama a desplegar revisada (§15.1).

---

## 15. Apéndice

### 15.1 Estado de Git y ramas (27 de noviembre de 2026)

```text
main                      dec844b  [origin/main]  ← rama documentada, limpia
cursor/cloud-agent-…      17f66bc  (local, 1 commit "Cursor: Apply local changes")
origin/cursor/cloud-agent-… 17f66bc
origin/cursor/ejecutar-pendientes-1bc3  b5bd84b
```

`origin/cursor/ejecutar-pendientes-1bc3` difiere de `main` en **172 archivos (+3.383 / −10.844)** y elimina, entre otros: `ProductDetail.tsx`, `AccountProfileForm.tsx`, `AdminProductsTable.tsx`, `CatalogPagination.tsx`, `LegalModal.tsx`, `API_CONTRACT_TIENDA.md`, `docs/backend-handoff/`, decenas de notas de `docs/cambios/` y gran parte del manual. También agrega `ProductModal.tsx`, `InboxLeadForm.tsx`, `/reclamaciones` y cambios de permisos.

**Recomendación:** tratarla como un rediseño alternativo, **no como un fast-forward**. Si se quiere adoptar, hacer un diff revisado por dominio y decidir explícitamente qué se conserva de `main`. Antes de cualquier merge, actualizar este documento.

### 15.2 Registro de verificación de esta versión

| Fecha | Comando | Resultado |
| --- | --- | --- |
| 2026-11-27 (validación) | `npm run build` | ✅ 70/70 páginas, TypeScript OK |
| 2026-11-27 (validación) | `npm test` | ✅ 31/31 |
| 2026-11-27 (validación) | `npm run lint` | ⚠️ 2 warnings (`CategoriesGrid.tsx`: `MessageCircle`, `Image`) |
| 2026-11-27 (validación) | Conteo `TODO Backend` | 42 (services 23, components 12, lib 3, app 2, data 2) |

### 15.3 Glosario

| Término | Significado aquí |
| --- | --- |
| BFF | Backend For Frontend: capa HTTP que el front consume y que habla con el ERP |
| Outbox | Patrón de transacción: guardar el evento en DB y enviarlo después de forma segura |
| Idempotencia | Misma clave → mismo resultado, aunque el cliente reintente |
| Espejo | Copia local de datos del ERP para leer rápido, con `updatedAt` explícito |
| CMS | Contenido editable del sitio (slides, categorías, footer, banners, equipo, marcas) |
| SKU | Código de producto; en el mock coincide con `FeaturedProduct.id` en la tienda |
| SSG | Static Site Generation; las 22 fichas se generan en build |
| Deuda | Trabajo pendiente documentado (§11) |
