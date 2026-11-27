# Chamo Import — Front

Catálogo web mayorista de **Chamo Import S.R.L.**: ferretería e importaciones para
distribuidores en todo el Perú. Construido con Next.js (App Router), TypeScript y
Tailwind CSS v4.

## ✨ Características

- **Navbar de 3 niveles** estilo ferretería: barra de utilidad, logo + buscador + cuenta,
  y barra de categorías/navegación principal.
- **Slider de anuncios** en el home con animación de entrada, puntos y swipe táctil.
- **Carrusel de marcas** distribuidoras y **carrusel de categorías** ("Explorar") con
  flechas circulares y swipe, en PC y móvil.
- **Ficha de producto** a pantalla completa (`/producto/[id]`) con galería, precio
  unitario/mayorista, ficha técnica y productos relacionados de la misma categoría.
- **CTA de WhatsApp** flotante para cotizaciones mayoristas.
- **Autenticación** (login / registro) con contexto global y modal.
- **Modo oscuro** vía clase `.dark` y preferencia persistida en `localStorage`.
- **Footer corporativo** con mapa de Google Maps, métodos de pago y boletín.
- Cursor personalizado (llave inglesa) en dispositivos de escritorio.

## 🛠 Stack tecnológico

| Tecnología | Uso |
| --- | --- |
| [Next.js](https://nextjs.org) 16 (App Router) | Framework / routing |
| [React](https://react.dev) 19 + TypeScript | UI y tipado |
| [Tailwind CSS](https://tailwindcss.com) v4 | Estilos (tokens en `app/globals.css`) |
| [Lucide React](https://lucide.dev) | Iconografía |
| `next/font/google` (Barlow, Barlow Semi Condensed) | Tipografía |

## 🎨 Marca

| Color | Hex | Uso |
| --- | --- | --- |
| Azul oscuro | `#0B3554` | Barra superior, footer, botón categorías |
| Azul principal | `#127EC9` | Barra de navegación, CTAs, acentos |
| Amarillo dorado | `#E4B714` | Badges Oferta / Nuevo, detalles |
| Verde WhatsApp | `#25D366` | CTA flotante de WhatsApp |

**Empresa:** Chamo Import S.R.L. · **WhatsApp / Tel:** +51 959 723 602 · Lima, Perú

## 📚 Documentación: división y rutas

Toda la documentación técnica está consolidada en **un solo archivo**:

> **[`DOCUMENTACION_TECNICA.md`](./DOCUMENTACION_TECNICA.md)** — fuente única de verdad.
> Incluye portada, aviso legal de uso restringido, índice con pautas por sección,
> el apartado **“No tocar si no se sabe”**, arquitectura, modelos de datos, contratos
> HTTP, los 42 `TODO Backend` y el diseño de integración con el ERP/POS.

### Rutas de los documentos

| Ruta | Qué contiene | Estado |
| --- | --- | --- |
| [`DOCUMENTACION_TECNICA.md`](./DOCUMENTACION_TECNICA.md) | Documento técnico único: portada, legal, índice, zonas protegidas, stack, rutas, modelos, persistencia, auth, contratos, deuda y ERP | ✅ **Oficial — manda sobre los demás** |
| [`README.md`](./README.md) | Este archivo: presentación rápida, stack, arranque y mapa de documentación | ✅ Vigente |
| [`docs/cambios/`](./docs/cambios/) + [`_plantilla.md`](./docs/cambios/_plantilla.md) | Bitácora histórica: qué había antes / qué cambió por solicitud | 📜 Histórico (no reemplaza al documento técnico) |
| [`docs/SUGERENCIAS.md`](./docs/SUGERENCIAS.md) | Backlog de mejoras y deuda (formato anterior) | 🗄️ Legacy |
| [`docs/MANUAL.md`](./docs/MANUAL.md) | Manual técnico + de usuario (formato anterior) | 🗄️ Legacy |
| [`docs/README.md`](./docs/README.md) | Reglas del proceso anterior (3 secciones) | 🗄️ Legacy |
| [`docs/backend-handoff/`](./docs/backend-handoff/) | Mapa de conexión pieza → endpoint (formato anterior) | 🗄️ Legacy |
| [`FRONTEND_DOCUMENTATION.md`](./FRONTEND_DOCUMENTATION.md), [`API_CONTRACT.md`](./API_CONTRACT.md), [`API_CONTRACT_TIENDA.md`](./API_CONTRACT_TIENDA.md) | Contratos y referencias previas, ya absorbidas | 🗄️ Legacy |
| [`CLAUDE.md`](./CLAUDE.md) + [`AGENTS.md`](./AGENTS.md) | Memoria de agentes / reglas de Next.js 16 | 🧠 Apoyo (no sustituye al documento técnico) |
| `app/`, `components/`, `data/`, `lib/`, `services/`, `types/`, `tests/`, `public/images/` | Código fuente, tipos, datos y assets | 💻 No son documentación |

> Si hay contradicción entre un archivo legacy y `DOCUMENTACION_TECNICA.md`, **manda el documento técnico**. Todo cambio de código, texto o imagen debe actualizarlo en el mismo commit (según §0.2 del documento).

### Índice interno del documento técnico

| Sección | Contenido |
| --- | --- |
| Portada / Legal / Índice / No tocar | Identidad CHAMO IMPORT S.R.L., uso restringido, pautas por sección y zonas protegidas |
| §0 | Cómo usar el documento, precedencia y comandos de auditoría |
| §1 | Resumen ejecutivo y verificación (build ✅, 31 tests ✅, 2 warnings) |
| §2–§3 | Stack, entorno, puesta en marcha |
| §4–§5 | Mapa del código, arquitectura en runtime y rutas de la app |
| §6–§7 | Modelos de datos y estado real de la persistencia |
| §8–§9 | Autenticación/permisos y contrato HTTP (panel + tienda) |
| §10–§11 | Los 42 `TODO Backend`, deuda y riesgos |
| §12 | Integración futura con ERP/POS de tercero |
| §13–§15 | Manual operativo, checklist de producción y apéndice (Git/verificación/glosario) |

### Rutas de la aplicación (resumen)

El detalle completo está en **§5** de `DOCUMENTACION_TECNICA.md`.

| Grupo | Ejemplos |
| --- | --- |
| Públicas estáticas | `/`, `/carrito`, `/categorias`, `/comparar`, `/contacto`, `/cotizar`, `/cuenta`, `/favoritos`, `/login`, `/nosotros`, `/terminos`, `/privacidad` |
| Públicas dinámicas | `/catalogo`, `/categorias/[slug]`, `/ofertas` |
| Fichas SSG | `/producto/[id]` — 22 productos generados en build |
| API propia | `GET /api/productos?q=&category=&brand=` |
| Panel protegido | `/admin`, `/admin/productos`, `/admin/pedidos`, `/admin/usuarios`, `/admin/roles`, `/admin/categorias`, `/admin/marcas`, `/admin/ofertas`, `/admin/banners`, `/admin/equipo`, `/admin/ajustes`, `/admin/reportes` |
| Login del panel | `/admin/login` → redirige al modal `/login` |

## 📂 Estructura del código

```
app/                  # App Router (páginas, layouts, Server Actions, /api)
components/           # UI reutilizable y providers globales
data/                 # Contenido tipado (slider, home, productos, contacto)
lib/                  # auth, cms, permisos, formato
services/adminApi.ts  # Cliente MOCK del panel (23 de los 42 TODO Backend del repo)
types/admin.ts        # Contrato TS del panel
tests/                # smoke.test.ts (31 tests)
docs/cambios/         # Bitácora histórica (ver tabla de rutas arriba)
public/images/        # Slider, logo e íconos
```

## 🚀 Empezar

Requisitos: Node.js 20+ y npm.

```bash
npm install
npm run dev
```

Abre [http://localhost:3000](http://localhost:3000) para ver el sitio. La página se
actualiza automáticamente al editar los archivos en `app/`.

### Otros comandos

```bash
npm run build    # build de producción
npm run start    # sirve el build de producción
npm run lint     # ESLint
npm test         # Vitest (31 tests)
```

## 🔀 Flujo de trabajo con Git

```bash
git add -A
git commit -m "mensaje descriptivo"
git push
```

Cada cambio funcional se documenta en **[`DOCUMENTACION_TECNICA.md`](./DOCUMENTACION_TECNICA.md)**
(según la sección que corresponda, ver §0.2) y, si aplica, se registra en la bitácora
[`docs/cambios/`](./docs/cambios/) (plantilla:
[`docs/cambios/_plantilla.md`](./docs/cambios/_plantilla.md)).

## 📄 Licencia

Proyecto privado de Chamo Import S.R.L. Todos los derechos reservados.
