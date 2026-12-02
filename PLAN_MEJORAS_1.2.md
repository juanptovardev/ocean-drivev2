# Plan de mejoras 1.2 — eliminar las críticas abiertas

Documento de trabajo para Codex. Orden obligatorio: WP1 → WP7. Cada WP se cierra con
`npm run typecheck` + `npm run build:prod` verdes, medición antes/después y commit propio
(`pathspec` solo de los archivos tocados). No se mezclan WPs en un commit.

## Criterios de aceptación globales

- Initial bundle: ≤ 400 KB raw y ≤ 100 KB transfer (hoy 528 / 123).
- Home en build prod sin gzip: ≤ 1100 KB (hoy 1291).
- Panel admin: ≤ 150 KB raw de JS propio por ruta hija.
- Sin regresiones de responsive: overflow horizontal PASS a 375/768/1440.
- `npm run typecheck` y `npm run build:prod` verdes en cada WP.

---

## WP1 — Partir el chunk compartido (152 KB global)

**Crítica:** `chunk` con header/footer/currency/language viaja en toda ruta; el router suma 88 KB.

**Pasos**
1. Medir el contenido real: `Get-ChildItem dist/ocean-drive-rent/browser -Filter *.js | Select-String 'loadingRates|translations|setLanguage'`.
2. Extraer los diccionarios de `src/services/language.service.ts` (1436 líneas) a `src/assets/i18n/<seccion>.json`, cargados con `fetch` y señal por idioma.
3. Mantener una API mínima en el servicio: `t(key)`, `setLanguage()`, `ready` (signal). Sin cambiar los ~40 templates que ya usan `lang.t(...)`.
4. Verificar que `currency.service.ts` no arrastre tablas grandes; si las tiene, mismo tratamiento.

**Aceptación**
- El chunk de header/footer baja de 152 KB a < 60 KB raw.
- `/login` y `/paso-1` bajan al menos 15 % (hoy 804 / 857 KB).

---

## WP2 — Reducir `styles.css` (151 KB)

**Crítica:** CSS global enorme, con utilidades y keyframes posiblemente muertos.

**Pasos**
1. Inventario con script: clases definidas en `src/styles.css` que no aparecen en ningún `.ts/.html` de `src/`.
2. Borrar bloques muertos (keyframes, `.animate-*` sin uso, `.skeleton`, `.custom-scrollbar` si no se usa).
3. `ng build --configuration production` ya aplica purge de Tailwind; el resto es CSS propio: consolidar selectores repetidos de tipografía (`h1..h6`, `.subtitle`, `.accent-text`) en un solo bloque.
4. No tocar las clases que usan los templates (verificar con grep antes de borrar).

**Aceptación**
- `styles-*.css` ≤ 110 KB raw.
- Cero cambios visuales: screenshot home/servicios/politicas antes y después a 1440 y 375.

---

## WP3 — Deduplicar los 3 carruseles

**Crítica:** `startAutoScroll` / `resetAutoScrollTimer` / `scrollToIndex` repetidos en `vehicles`, `vehicles3`, `vehicles4` (3 clusters de cohesión 1.0).

**Pasos**
1. Crear `src/app/core/carousel/carousel.service.ts` con: `start(el)`, `stop()`, `next(el)`, `prev(el)`, `resetTimer()`, configurable (intervalo, velocidad).
2. Refactorizar los 3 componentes para consumirlo; eliminar los métodos duplicados y sus `setTimeout` locales.
3. Mantener los `aria-label` ya añadidos y el ciclo infinito actual.

**Aceptación**
- −250 líneas netas como mínimo.
- Los 3 carruseles siguen funcionando en home y servicios (verificación manual con Playwright: avanzar 2 slides en cada uno).

---

## WP4 — Una sola verdad para el precio

**Crítica:** el precio se calcula en `booking.service.ts` (cliente) y en `Booking::calculatePrice` (servidor). Hoy el servidor manda, pero la fórmula está duplicada.

**Pasos**
1. Nuevo endpoint `POST /bookings/quote` (público, con rate limit) que recibe `category_id`, fechas, horas, seguro, lavado y ciudades, y devuelve `{ total, daily_rate, days }` usando `Booking::calculatePrice`.
2. `booking.service.ts` llama al quote y solo cachea el resultado para mostrar; elimina el cálculo local de la fórmula (deja `calculateDays` para UI).
3. `Apiservice` con `catchError` explícito: si el quote falla, mostrar error, no inventar precio.

**Aceptación**
- Grep: cero usos de `77000`, `250000`, `350000` fuera de `Booking.php` y del endpoint.
- Test manual: cambiar fechas en paso-3/4 y ver que el total viene del servidor (Network: `/bookings/quote`).

---

## WP5 — Partir `ApiService` (618 líneas)

**Crítica:** una clase hace auth, reservas, vehículos, usuarios, admin y mocks; `catchError(() => of([]))` enmascara fallos.

**Pasos**
1. Dividir en `auth.api.ts`, `bookings.api.ts`, `vehicles.api.ts`, `users.api.ts`, `admin.api.ts`, `marketing.api.ts`, con `ApiService` como fachada temporal que delega (evita tocar 40 componentes en el mismo commit).
2. Mover los mocks demo a `src/services/demo/` y cargarlos **solo** bajo `isDevMode()` con `import()` dinámico para que no entren al bundle de producción.
3. En operaciones de escritura (`createBooking`, `adminUpdate*`, `clientCancel*`), quitar `catchError(() => of(...))`: propagar el error para que la UI muestre el mensaje real.

**Aceptación**
- Ningún archivo > 200 líneas en `src/services/`.
- En build prod, grep del bundle: sin cadenas `DEMO_BOOKINGS` ni `demo-token-admin-1234`.

---

## WP6 — Resolver la escala tipográfica (html font-size 14px)

**Crítica:** `html { font-size: 14px }` hace que toda la escala rem de Tailwind valga 0.875×; hoy se compensa con valores `px` arbitrarios.

**Pasos**
1. Rama aparte. Cambiar a `16px` y corregir en el mismo commit los tamaños que dependían de 14 (`text-sm`, `text-xs`, espaciados `p-*`, `gap-*` en las 10 secciones del home y en formularios).
2. Verificación visual obligatoria: screenshots home, servicios, nosotros, login, paso-1..5, admin/overview a 375 / 768 / 1440.
3. Si el diff visual es inaceptable, revertir y en su lugar documentar la escala en `DESIGN.md` como decisión permanente (14px + utilidades px).

**Aceptación**
- Una de las dos salidas, explícita en el commit: migración completa verificada, o decisión documentada y utilidades `min-h-[44px]` conservadas.

---

## WP7 — Partir el panel admin

**Crítica:** `admin-inventory` (3802 líneas) y `admin-availability` (3026) son chunks monolíticos; en dev el chunk de admin llega a 940 KB sin minificar.

**Pasos**
1. Medir el grafo del admin: `search_graph` de `AdminInventoryComponent` y `AdminAvailabilityComponent` para ver métodos con más llamadas.
2. Extraer subcomponentes por responsabilidad (modales de reserva manual, selector de fechas, tabla de instancias) en `src/app/pages/admin/<x>/components/`.
3. Mantener las rutas hijas ya lazy; asegurar que cada una cargue solo su chunk.

**Aceptación**
- Ningún archivo del admin > 1200 líneas.
- Chunk propio por ruta hija ≤ 150 KB raw.

---

## Orden, esfuerzo y riesgo

| WP | Esfuerzo | Riesgo | Depende de |
| -- | -------- | ------ | ---------- |
| WP1 | 1–2 d | medio | — |
| WP2 | 4 h | bajo | — |
| WP3 | 4 h | bajo | — |
| WP4 | 1 d | alto (dinero) | tests mínimos |
| WP5 | 1–2 d | medio | — |
| WP6 | 1 d | alto (visual) | screenshots |
| WP7 | 2 d | medio | — |

**Regla:** WP4 no se mergea sin un test que falle hoy (POST con `total_price=1` → el servidor devuelve su precio).

## Fuera de alcance de este plan

Hardening de seguridad backend (uploads, PDF, logs, IP real), CORS del preview y paginación
server-side de `Booking::getAll`: viven en el ledger de deuda, no aquí.