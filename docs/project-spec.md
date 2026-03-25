# PropHunter — Especificaciones

## 1. Objetivo
- **Meta**: MVP
- **Usuario target**: Inversionista inmobiliario individual en Chile que compra propiedades de 100–150 millones CLP (~2.000–4.000 UF), hace remodelaciones básicas y las revende. Compra aproximadamente 1 propiedad cada 1–2 meses y quiere aumentar la frecuencia. Actualmente busca oportunidades de forma manual en múltiples portales.
- **Problema que resuelve**: Automatizar la detección de propiedades subvaloradas en la Región Metropolitana, eliminando la búsqueda manual en portales inmobiliarios.
- **Definition of Done**: El usuario puede abrir la app, gatillar una búsqueda on-demand, filtrar por comuna/precio/tipo, ver propiedades cuyo precio por m² esté X% bajo el promedio de su zona, y acceder al link original de la publicación para contactar al vendedor.

## 2. Stack Tecnológico
- **Frontend**: Next.js 14 + Tailwind CSS + shadcn/ui
- **Backend**: Next.js API Routes (App Router)
- **Base de datos**: Supabase (PostgreSQL) — Plan Free (500 MB)
- **Deploy**: Vercel — Plan Hobby (gratuito)
- **Fuente de datos**: API de Mercado Libre (inmuebles Chile)
- **Estilo UI**: Minimalista y funcional. Fondo claro, acentos en azul/verde para indicar oportunidades. Diseño desktop-first pero responsivo. Inspiración: dashboards de datos tipo Notion o Linear.

## 3. Funcionalidades del MVP

### Páginas/Vistas:

- **Página 1 — Buscador / Dashboard principal (`/`)**: Pantalla principal de la app. Contiene:
  - Panel de filtros en la parte superior o lateral: comuna (selector múltiple con las comunas de la RM), rango de precio en UF (slider o inputs min/max), tipo de propiedad (casa/departamento), y umbral de oportunidad (% bajo el promedio, por defecto 15%).
  - Botón "Buscar oportunidades" que gatilla la búsqueda on-demand.
  - Tabla/listado de resultados con las propiedades que cumplen los criterios, ordenadas por "mejor oportunidad" (mayor % bajo el promedio primero).
  - Cada fila muestra: título, comuna, precio (UF y CLP), superficie útil (m²), precio/m², promedio de la zona, % de descuento vs promedio, dormitorios, baños, y un link directo a la publicación original en Mercado Libre/Portalinmobiliario.
  - Indicador visual del nivel de oportunidad (ej: badge verde "🔥 -25%" para las mejores).
  - Estado de carga mientras se consulta la API.
  - Contador de resultados encontrados.

- **Página 2 — Detalle de propiedad (`/propiedad/[id]`)**: Vista expandida de una propiedad seleccionada. Muestra:
  - Toda la información disponible de la propiedad (descripción completa, características, ubicación).
  - Comparativa visual: precio/m² de esta propiedad vs promedio de la comuna para el mismo tipo.
  - Link prominente para ver la publicación original.
  - Botón para volver al listado manteniendo los filtros.

### Flujos de usuario críticos:

1. **Búsqueda de oportunidades**: Usuario abre la app → configura filtros (comuna: Ñuñoa + Macul, precio: 2.000–3.500 UF, tipo: departamento, umbral: 20%) → click en "Buscar" → la app consulta la API de Mercado Libre → calcula promedios por zona → muestra listado con propiedades que cumplen el criterio → usuario ve un depto a -28% del promedio → click para ver detalle → click en link para ir a la publicación original y contactar al vendedor.

2. **Exploración rápida**: Usuario abre la app → sin cambiar filtros, presiona "Buscar" con los valores por defecto (toda la RM, rango amplio, 15% de descuento) → ve un resumen general de las mejores oportunidades del momento → navega la tabla ordenando por distintas columnas.

### Fuera del MVP (v2+):
- Alertas automáticas por email o WhatsApp cuando aparezcan nuevas oportunidades
- Scraping automático periódico (cron diario) sin intervención del usuario
- Histórico de precios y detección de propiedades que han bajado de precio
- Integración con Yapo.cl como segunda fuente de datos
- Integración con TocToc como tercera fuente de datos
- Deduplicación de propiedades entre múltiples portales
- Filtros avanzados: antigüedad, estacionamientos, bodega, piso, orientación
- Guardar búsquedas favoritas y propiedades marcadas
- Mapa interactivo con las propiedades y zonas calientes
- Cuentas de usuario / autenticación (por ahora es una app abierta de un solo usuario)
- Keywords en descripción que sugieran potencial de remodelación ("oportunidad", "potencial", "a remodelar")
- Comparación entre comunas con poder adquisitivo similar
- Estimación de rentabilidad post-remodelación

## 4. Arquitectura

### Estructura de carpetas esperada:
```
/app                        → páginas y layouts (Next.js App Router)
  /page.tsx                 → dashboard principal con filtros y resultados
  /propiedad/[id]/page.tsx  → detalle de propiedad
  /api/                     → API Routes del backend
    /buscar/route.ts        → endpoint que consulta ML y calcula oportunidades
    /propiedad/[id]/route.ts → endpoint que trae detalle de una propiedad
/components                 → componentes reutilizables
  /filtros/                 → componentes de filtros (ComunaSelector, PrecioRange, etc.)
  /propiedades/             → componentes de listado (PropiedadCard, PropiedadTabla, etc.)
  /ui/                      → componentes de shadcn/ui
/lib                        → utilidades y servicios
  /supabase.ts              → cliente de Supabase
  /mercadolibre.ts          → cliente para API de Mercado Libre
  /calculadora.ts           → lógica de cálculo de promedios y scoring
  /utils.ts                 → helpers generales (formateo UF/CLP, etc.)
  /constants.ts             → comunas RM, categorías ML, valores por defecto
/types                      → tipos de TypeScript
  /propiedad.ts             → interfaces para propiedades, filtros, resultados
/docs                       → documentación del proyecto
  /project-spec.md          → este documento
```

### Modelo de datos principal:

- **properties** (propiedades scrapeadas):
  - `id` (UUID, PK)
  - `ml_id` (string, unique) — ID de la publicación en Mercado Libre
  - `title` (string) — título de la publicación
  - `property_type` (enum: 'casa', 'departamento') — tipo de propiedad
  - `price_clp` (bigint) — precio en pesos chilenos
  - `price_uf` (decimal) — precio en UF
  - `surface_useful` (decimal, nullable) — superficie útil en m²
  - `surface_total` (decimal, nullable) — superficie total en m²
  - `price_per_m2` (decimal, nullable) — precio por m² útil (calculado)
  - `bedrooms` (int, nullable) — dormitorios
  - `bathrooms` (int, nullable) — baños
  - `comuna` (string) — comuna
  - `address` (string, nullable) — dirección (si está disponible)
  - `latitude` (decimal, nullable)
  - `longitude` (decimal, nullable)
  - `url` (string) — link a la publicación original
  - `description` (text, nullable) — descripción de la publicación
  - `thumbnail_url` (string, nullable) — URL de la imagen principal
  - `published_at` (timestamp, nullable) — fecha de publicación original
  - `scraped_at` (timestamp) — fecha/hora en que se obtuvo el dato
  - `created_at` (timestamp, default now)

- **zone_averages** (promedios calculados por zona):
  - `id` (UUID, PK)
  - `comuna` (string)
  - `property_type` (enum: 'casa', 'departamento')
  - `avg_price_per_m2` (decimal) — promedio precio/m² en la zona
  - `median_price_per_m2` (decimal) — mediana precio/m² en la zona
  - `property_count` (int) — cantidad de propiedades usadas para el cálculo
  - `calculated_at` (timestamp) — cuándo se calculó este promedio
  - Índice único en (comuna, property_type)

- **searches** (registro de búsquedas para analytics futuros):
  - `id` (UUID, PK)
  - `filters` (jsonb) — filtros usados en la búsqueda
  - `results_count` (int) — cantidad de resultados
  - `created_at` (timestamp, default now)

### Lógica de negocio — Cálculo de oportunidades:

1. Al gatillar una búsqueda, el backend consulta la API de Mercado Libre con los filtros del usuario (comuna, rango de precio, tipo).
2. Para cada propiedad obtenida, se calcula `price_per_m2 = price_uf / surface_useful`.
3. Se descartan propiedades sin superficie útil informada (dato incompleto).
4. Se calcula el promedio y la mediana de precio/m² agrupando por comuna + tipo de propiedad.
5. Se marca como "oportunidad" toda propiedad cuyo precio/m² esté X% o más por debajo de la mediana de su grupo.
6. Se guardan los datos en Supabase para consultas futuras y para ir construyendo el histórico.
7. Se devuelven los resultados ordenados por mayor descuento.

Nota: usamos la **mediana** en vez del promedio como benchmark principal, porque es más resistente a outliers (propiedades con precios absurdamente altos o bajos que distorsionarían el promedio).

### Servicios externos:
- **API de Mercado Libre** — fuente de datos de propiedades. Requiere app registrada en developers.mercadolibre.cl para obtener access token OAuth 2.0.
- **Supabase** — base de datos PostgreSQL + API auto-generada.
- **Vercel** — hosting y deploy automático desde GitHub.

## 5. Infraestructura (pre-requisitos)

- [ ] Repositorio creado en GitHub
- [ ] Cuenta de Supabase creada + proyecto inicializado
- [ ] Tablas `properties`, `zone_averages`, y `searches` creadas en Supabase
- [ ] Row Level Security (RLS) configurado en Supabase (puede ser permisivo para el MVP de un solo usuario)
- [ ] Cuenta en developers.mercadolibre.cl creada + aplicación registrada
- [ ] Access token de Mercado Libre obtenido y proceso de refresh documentado
- [ ] API Keys de Supabase obtenidas y guardadas en `.env.local`
- [ ] Cuenta de Vercel creada y conectada al repo de GitHub
- [ ] `.env.example` creado con la estructura de variables (sin valores reales)
- [ ] Valor actual de la UF disponible (puede ser hardcoded o via API del Banco Central)

## 6. Hitos del MVP

### Hito 1 — Setup + Estructura base
- Inicializar proyecto Next.js 14 con Tailwind + shadcn/ui
- Configurar Supabase: crear proyecto, tablas y cliente
- Configurar variables de entorno
- Conectar repo a Vercel para deploy automático
- Crear layout principal de la app (header, estructura de página)
- **Done cuando**: la app se abre en Vercel, muestra la estructura vacía, y se conecta a Supabase sin errores.

### Hito 2 — Integración con API de Mercado Libre
- Implementar el cliente de la API de Mercado Libre (`lib/mercadolibre.ts`)
- Crear el endpoint `/api/buscar` que consulta propiedades en la RM
- Implementar paginación para traer todas las propiedades (la API de ML limita a 50 por request)
- Normalizar los datos al formato de la tabla `properties`
- Manejar errores de la API (rate limits, token expirado, datos incompletos)
- **Done cuando**: el endpoint devuelve propiedades reales de Mercado Libre con precio, m², comuna, y URL.

### Hito 3 — Motor de oportunidades
- Implementar la lógica de cálculo de promedios por zona (`lib/calculadora.ts`)
- Calcular precio/m² para cada propiedad
- Calcular mediana y promedio por comuna + tipo
- Identificar propiedades bajo el umbral configurable
- Guardar propiedades y promedios en Supabase
- **Done cuando**: dado un set de datos, el sistema identifica correctamente propiedades subvaloradas y las ordena por nivel de oportunidad.

### Hito 4 — Interfaz de usuario
- Construir el panel de filtros (comuna, precio, tipo, umbral %)
- Construir la tabla de resultados con columnas relevantes
- Implementar indicadores visuales de oportunidad
- Construir la página de detalle de propiedad
- Implementar estados de carga y manejo de errores en la UI
- Hacer la interfaz responsiva (que funcione bien en móvil)
- **Done cuando**: el usuario puede filtrar, buscar, ver resultados ordenados, y navegar al detalle de cualquier propiedad.

### Hito 5 — Polish + Deploy final
- Revisar UX completa: flujo de búsqueda de inicio a fin
- Optimizar performance (tiempos de carga, caching de promedios)
- Agregar valor UF actualizado (hardcoded o via API)
- Testing manual del flujo completo
- Corregir bugs encontrados
- Deploy final a Vercel
- **Done cuando**: el usuario real (tu conocido) puede usar la app para buscar oportunidades reales y el flujo funciona sin errores.

## 7. Variables de entorno necesarias

```
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Mercado Libre
ML_APP_ID=
ML_CLIENT_SECRET=
ML_ACCESS_TOKEN=
ML_REFRESH_TOKEN=

# General
NEXT_PUBLIC_UF_VALUE=
```

## 8. Consideraciones técnicas

### API de Mercado Libre:
- Requiere OAuth 2.0. El access token expira y necesita refresh periódico.
- Rate limits: respetar los límites de la API para evitar bloqueos.
- La búsqueda está limitada a 50 resultados por request; se requiere paginación con offset.
- El endpoint principal es `/sites/MLC/search` con categoría de inmuebles.
- Los datos de superficie no siempre están presentes; propiedades sin m² se descartan del cálculo de oportunidades.

### Almacenamiento:
- Plan Free de Supabase: 500 MB máximo. Un snapshot de ~30.000 propiedades de la RM ocupa ~60 MB.
- Para el MVP, almacenar solo las propiedades de la última búsqueda es suficiente.
- Monitorear uso de storage y planificar limpieza si se acerca al límite.

### UF:
- El valor de la UF cambia diariamente. Para el MVP, un valor hardcoded actualizado manualmente es aceptable.
- En v2, integrar con la API del Banco Central o mindicador.cl para valor automático.

### Comunas de la Región Metropolitana:
- Son 52 comunas. Almacenar la lista como constante en el código.
- Agrupar por sector (oriente, poniente, sur, norte, centro) puede ser útil para la UX del filtro.
