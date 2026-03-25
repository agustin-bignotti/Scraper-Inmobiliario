# PropHunter
Detector de oportunidades de inversión inmobiliaria en la Región Metropolitana de Chile. Compara precio/m² de propiedades contra la mediana de su zona para encontrar propiedades subvaloradas. Next.js 14 + Tailwind + shadcn/ui + Supabase + Vercel.

## Comandos
- `npm run dev` — servidor de desarrollo (puerto 3000)
- `npm run build` — build de producción
- `npm run lint` — verificar código
- `npm run test` — ejecutar tests

## Arquitectura
- `/app` — páginas y layouts (Next.js App Router)
- `/app/api` — API Routes (backend: búsqueda, cálculos, conexión a Mercado Libre)
- `/components` — componentes reutilizables (filtros, tablas, cards)
- `/lib` — utilidades: cliente Supabase, cliente Mercado Libre, calculadora de oportunidades
- `/types` — tipos de TypeScript
- `/docs` — project-spec.md con especificaciones completas

## Reglas de código
- TypeScript estricto, nunca usar `any`
- Componentes funcionales con hooks
- Tailwind para estilos, no CSS custom
- shadcn/ui para componentes de UI base
- NUNCA commitear archivos .env
- Usar named exports, no default exports

## Decisiones de negocio (NO cambiar sin aprobación)
- Usar MEDIANA (no promedio) como benchmark de precio/m² por zona — resiste outliers
- Agrupar comparables por: comuna + tipo de propiedad (casa/departamento)
- Propiedades sin superficie útil (m²) se DESCARTAN del cálculo — no inventar datos
- Precios internos siempre en UF para comparaciones; mostrar UF y CLP al usuario
- Umbral de oportunidad por defecto: 15% bajo la mediana (configurable por el usuario)
- Solo Región Metropolitana (52 comunas) para el MVP

## Fuente de datos — API Mercado Libre
- Sitio: MLC (Chile). Categoría: inmuebles en venta
- OAuth 2.0: token en env vars. Si expira, loguear error claro, NO inventar datos
- Paginación obligatoria: máx 50 resultados por request, iterar con offset
- Scrapear rango amplio de precios (no solo 2.000–4.000 UF) para calcular mejores promedios
- Después filtrar oportunidades dentro del rango del usuario
- Manejar rate limits: si la API responde 429, esperar y reintentar con backoff

## Contexto del MVP
- Modelo ON-DEMAND: el usuario gatilla cada búsqueda manualmente con un botón
- NO hay cron jobs, NO hay alertas automáticas, NO hay scraping periódico
- UN solo usuario, SIN autenticación — no implementar login ni roles
- Supabase Free (500 MB): una búsqueda completa de la RM ocupa ~60 MB
- Vercel Hobby: funciones serverless tienen timeout de 10 segundos por defecto
- Si la búsqueda es pesada, considerar dividirla en múltiples requests al cliente

## Errores comunes a evitar
- NO hacer fetch directo a Mercado Libre desde el frontend — siempre via API Route (las keys no deben exponerse al navegador)
- NO asumir que todas las propiedades tienen m² — validar antes de calcular
- NO guardar tokens de ML en el código — solo en .env.local
- NO mezclar pesos chilenos y UF en las comparaciones — convertir todo a UF primero
- El campo `surface` de ML puede venir como "surface_useful" o "surface_total" — preferir siempre useful

## Flujo de trabajo
- Siempre crear branch antes de implementar
- Plan primero, código después (usar Plan Mode)
- Diffs pequeños (<200 líneas por cambio)
- Tests antes de mergear a main
- No hacer commits directos a `main`

## Contexto adicional
- Spec completa: ver @docs/project-spec.md

## Lecciones aprendidas
<!-- Agrega aquí reglas que surjan de errores durante el desarrollo -->
<!-- Ejemplo: "El campo attributes de ML viene como array, no como objeto" -->
