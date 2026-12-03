---
author: peterespanaadames-spec
branch: main
status: in-progress
---

# Datos reales desde Supabase (sin simulación)

## Intent

Ningún usuario debe ver datos inventados, de demostración o guardados fuera de
Supabase presentados como si fueran reales. Toda pantalla del ERP debe mostrar
filas que existen en la base de datos de Supabase, bajo el `organization_id`
activo de la sesión.

Por qué importa: un saldo, stock o factura que aparece en pantalla y no existe
en Supabase rompe la confianza del negocio y contamina los reportes financieros.

## Scope

**Incluido:**

- `GET /api/products` sin sesión: hoy devuelve productos de TODAS las
  organizaciones a la vez (fuga cross-tenant). Debe limitarse al catálogo
  demo o devolver vacío.
- Catálogo `DEFAULT_CATALOG_PRODUCTS` como respaldo en `/api/products`,
  `/api/public/products` y `/api/dashboard/summary`.
- Registros fabricados en el POS (`Sales.tsx`): `mov-<timestamp>` inventado
  cuando falla el alta del movimiento bancario.
- Persistencia local en `localStorage` que se mezcla con filas de Supabase
  (`frenyer_local_sales`, `frenyer_local_cxc`, `frenyer_local_purchases`,
  `frenyer_local_payables`, `frenyer_local_suppliers`).
- Persistencia en archivo del servidor (`DATA_DIR/*.json`) usada como respaldo
  de lectura en endpoints de ventas, gastos y cotizaciones.

**No incluido:**

- El mockup del login (`LoginPage.tsx`): es una vista de presentación, no
  presenta datos de negocio.
- `tienda-demo` en `findOrganizationBySlug`: es una organización real marcada
  con `is_demo = true` en la base.
- Cambios en RLS de PostgreSQL (la migración 0032 ya cerró el acceso público;
  requiere ejecución manual en Supabase y está fuera de este alcance).

## Checklist

- [ ] **C1** — `GET /api/products` sin sesión no devuelve productos de otros
      inquilinos. *Prueba:* `curl localhost:3000/api/products` sin cookie y
      verificar que no aparecen `organization_id` ajenos.
- [ ] **C2** — Ningún endpoint devuelve `DEFAULT_CATALOG_PRODUCTS` cuando
      Supabase responde lista vacía. *Prueba:* grep de `DEFAULT_CATALOG`
      sin ramas de respuesta activas + lectura de respuestas.
- [ ] **C3** — El POS no escribe en `localStorage` movimientos fabricados.
      *Prueba:* lectura de `Sales.tsx` sin bloque `id: 'mov-'` y `npm run test`.
- [ ] **C4** — Las listas del ERP no mezclan filas de `localStorage` con filas
      de Supabase. *Prueba:* grep de `frenyer_local_` en rutas de lectura +
      verificación en navegador.
- [ ] **C5** — `npm run build` y `npm run lint` sin errores.
- [ ] **C6** — Verificación en navegador a 320 px y 768 px sin desbordes
      horizontales.

## Evidence

_(se completa al ejecutar cada prueba)_

## Next

Ejecutar C1: cerrar `GET /api/products` a sesiones sin contexto de tenant.
