# G9.4-LAN-1 — Auditoría de acceso Docker desde Wi-Fi local

**Fecha:** 2026-11-19  
**Repositorio:** `C:\Proyectos\supertiendaweb`  
**Alcance:** Solo auditoría. Sin cambios de código/Docker, sin reinicios, sin migraciones, sin Prisma Windows, sin commit/push/deploy, sin túneles ni puertos de router a Internet.  
**Objetivo:** UAT presencial multi-dispositivo en el mismo Wi-Fi, Docker local, USD 0.

---

## 0. Veredicto ejecutivo

| Pregunta | Respuesta |
|----------|-----------|
| ¿Acceso LAN viable hoy, sin cambios? | **NO** — FE y API publicados solo en `127.0.0.1`; además POS/sync usan URLs absolutas a `http://127.0.0.1:5000` |
| ¿Viable tras cambios mínimos? | **SÍ** — exponer solo FE en `IP-LAN:3001`, API vía rewrite `/api` de Next, Postgres sin puerto host |
| ¿Rebuild FE necesario? | **SÍ** (imagen `next start` / `st-fe-prod-g94`) porque `NEXT_PUBLIC_API_URL` se congela en build |
| ¿PWA instalable en celular por `http://IP:3001`? | **NO** (no es contexto seguro HTTPS; SW no se registra en IP LAN HTTP) |
| ¿UAT online en navegador móvil? | **SÍ**, tras fix de URLs relativas `/api` |
| **GO implementar config LAN** | **GO condicionado** (ver plan + checklist P0) |

---

## 1. Bindings actuales (`compose.yaml`)

| Servicio | Publish host | Contenedor | Red Docker |
|----------|--------------|------------|------------|
| `db` (Postgres 16) | **Ninguno** (comentado) | `5432` interno | `supertienda_net` |
| `backend` | **`127.0.0.1:5000→5000`** | `HOST: 0.0.0.0` dentro | `supertienda_net` |
| `frontend` (compose target `development`) | **`127.0.0.1:3000→3000`** | `-H 0.0.0.0 -p 3000` | `supertienda_net` |

**Conclusión:** Nada de compose es alcanzable desde otro dispositivo Wi-Fi. Solo el host Windows vía loopback.

**Nota lab G9.4:** La UAT usó FE prod aparte (`st-fe-prod-g94` en `:3001`), también documentado como `127.0.0.1:3001` — mismo problema de loopback para LAN.

Postgres: **ya cumple** “sin puertos públicos” mientras no se descomente `ports`.

---

## 2. Proxy Next vs llamadas del navegador

### 2.1 Rewrites (servidor Next)

`frontend/next.config.js`:

- `/api/:path*` → `${INTERNAL_API_URL \|\| NEXT_PUBLIC_API_URL}/:path*`
- En Docker, `INTERNAL_API_URL=http://backend:5000` permite que **el contenedor FE** hable con la API por red interna sin exponer el backend al Wi-Fi.

### 2.2 Cliente same-origin (OK para LAN)

| Módulo | Base | LAN-ready si FE es reachable |
|--------|------|------------------------------|
| `lib/api-client.ts` | `baseURL: '/api'` | **Sí** |
| `services/authService.ts` | `apiClient` → `/api/auth/login` | **Sí** |
| Varias páginas con `fetch('/api/...')` | relativo | **Sí** |

### 2.3 Cliente absoluto a localhost (BLOQUEANTE LAN)

`NEXT_PUBLIC_*` se incrusta en el bundle del navegador. Con valor `http://127.0.0.1:5000`, **el celular llama a sí mismo**, no al PC host.

| Módulo | Patrón | Impacto UAT LAN |
|--------|--------|-----------------|
| `lib/pos/posOnlineService.ts` | `API_BASE = NEXT_PUBLIC_API_URL \|\| http://127.0.0.1:5000` → `/sync/push`, caja | **FAIL** POS/caja |
| `lib/offline/syncPushWorker.ts` | `${NEXT_PUBLIC_API_URL}/sync/push` + `X-Device-Id` | **FAIL** sync outbox |
| `lib/offline/syncPullClient.ts` | `${NEXT_PUBLIC_API_URL}/sync/pull` | **FAIL** pull catálogo |
| `lib/offline/connectivity.ts` | `${NEXT_PUBLIC_API_URL}/health` | **FAIL** sonda online |
| `hooks/useCommercialCatalog.ts` | pasa `apiBase: API_BASE` al ciclo sync | **FAIL** sync catálogo |
| `hooks/usePurchaseOrders.ts` | `${API_BASE}/purchase-orders...` | **FAIL** OC si se usa en UAT |
| `app/debug-offline/page.tsx` | muestra/usa API_BASE localhost | Solo debug |

**Auth** puede parecer OK (usa `/api`), pero **POS + sync offline quedan rotos** en LAN con el build actual.

### 2.4 ¿Basta apuntar `NEXT_PUBLIC_API_URL` a `http://IP-LAN:5000`?

Técnicamente haría llegar las llamadas al backend **si** se publica `:5000` en la LAN. Eso:

- Expone Express + Swagger al Wi-Fi.
- Obliga CORS para `http://IP-LAN:3001`.
- Contradice el objetivo “API solo vía proxy Next”.

**Recomendación:** no abrir `:5000` a la LAN. Cambiar clientes a base **`/api`** (same-origin) y dejar backend en `127.0.0.1` o solo red Docker.

---

## 3. Cómo exponer solo el frontend en `:3001` (diseño; no aplicado)

| Pieza | Cambio mínimo propuesto |
|-------|-------------------------|
| Publish FE | `ports: ["0.0.0.0:3001:3000"]` **o** bind a IP privada del host `192.168.x.x:3001:3000` |
| Publish BE | Mantener `127.0.0.1:5000:5000` (host-only) o quitar publish y usar solo DNS `backend` |
| Publish DB | Seguir **sin** `ports` |
| Env FE | `INTERNAL_API_URL=http://backend:5000` (rewrite server-side) |
| Env FE browser | Preferir **no** depender de host absoluto: clientes con base `/api` |
| CORS | Si todo es same-origin vía `/api`, el browser no hace CORS al `:5000`. Si quedara alguna llamada cross-origin, añadir `http://IP-LAN:3001` a allowlist |
| Firewall Windows | Permitir **TCP 3001** solo perfil **Privado**; denegar 5000/5432 desde red |

Imagen prod: rebuild con `INTERNAL_API_URL` al servicio backend y clientes relativos (ver plan).

---

## 4. Rebuild y rutas relativas `/api`

| Pregunta | Respuesta |
|----------|-----------|
| ¿Hace falta rebuild? | **Sí** para imagen `production` / `st-fe-prod-g*`: `NEXT_PUBLIC_API_URL` y rewrites se resuelven en `next build` |
| ¿Objetivo de código? | Unificar transportes browser a **`/api/...`** (p. ej. `API_BASE = '/api'`) para POS, sync push/pull, health probe, catálogo |
| ¿Compose `development` con volume? | Aún requiere fix de código + restart FE; el publish sigue en `127.0.0.1:3000` hoy |
| ¿Cambiar solo env a IP LAN sin rebuild de clientes absolutos? | Insuficiente si el bundle ya tiene `127.0.0.1:5000` |

---

## 5. CORS, JWT, X-Device-Id, idempotencia

| Tema | Estado verificado | LAN |
|------|-------------------|-----|
| CORS | Allowlist localhost:3000/3001 + `CORS_ORIGIN` (`backend/src/app.ts`) | Necesario **solo** si el browser habla directo al `:5000`. Con proxy `/api` same-origin, menor relevancia |
| JWT | Header `Authorization: Bearer` (localStorage) | Funciona por IP si las llamadas llegan al API correcto; tokens no van ligados a hostname |
| `X-Device-Id` | Enviado en POS/sync | Un deviceId por navegador/perfil; **un celular = un deviceId** — correcto para multi-caja |
| `Idempotency-Key` / clientOperationId | Outbox + sync | Compatible LAN; no abrir rutas nuevas |
| Cookies | `api-client` `withCredentials: true` | Same-origin en `http://IP:3001` OK |

---

## 6. PWA / SW / IndexedDB en `http://IP-LAN:3001`

| Capacidad | `http://127.0.0.1` | `http://IP-LAN` |
|-----------|--------------------|-----------------|
| Contexto seguro | Sí (localhost exception) | **No** |
| Service Worker | Sí (lab actual) | **No** (Chrome/Android/Safari) |
| Install PWA / A2HS | Limitado / variable | **No fiable / no** |
| IndexedDB / Dexie | Sí | **Sí** (origen = IP) |
| Outbox en memoria de página | Sí | **Sí** mientras la pestaña vive |
| Background sync vía SW | Sí en lab | **No** en LAN HTTP |
| Cache shell offline | Sí vía SW | **No** sin SW |

**Implicación UAT:** en celulares por Wi-Fi, tratar la sesión como **navegador online** (Chrome/Safari). Probar offline “suave” (Airplane Mode) solo con expectativas reducidas: Dexie puede persistir, pero sin SW la navegación offline y updates de shell no equivalen al lab en `127.0.0.1`.

Cada dispositivo tendrá **IndexedDB distinto** (origen `http://IP:3001`), aislado del PC host — correcto y deseable.

---

## 7. Seguridad de la base de datos

| Control | Estado / plan |
|---------|----------------|
| Postgres sin publish | **Mantener** |
| Backend no en LAN | **Preferido** (`127.0.0.1` o solo Docker) |
| Solo FE en Wi-Fi | TCP 3001 + firewall Private |
| Sin port-forward router | Obligatorio |
| Sin túneles | Obligatorio |
| Datos | No copiar prod; seed DEMO; no cerrar cajas ajenas |
| Swagger | Sigue en API; si API no es LAN-visible, riesgo reducido |

---

## 8. Firewall Windows (documentación; no aplicar aún)

Objetivo: inbound **solo** desde red privada hacia el host en **TCP 3001**.

PowerShell (Admin), ejemplo orientativo:

```powershell
# Crear regla (cuando se autorice implementar):
New-NetFirewallRule -DisplayName "SuperTienda UAT FE 3001" `
  -Direction Inbound -Protocol TCP -LocalPort 3001 `
  -Profile Private -Action Allow

# Verificar perfil Wi-Fi = Private:
Get-NetConnectionProfile

# No abrir 5000/5432 a la red:
# (no crear Allow para 5000/5432 en Profile Private/Public)
```

Si el perfil Wi-Fi está en **Público**, o bien cambiar a Privado (red de confianza) o no abrir el puerto.

---

## 9. Aislamiento de clientes Wi-Fi

Muchos routers (modo **Guest**, **AP/client isolation**, “aislamiento de estación”) **impiden** que el celular hable con el PC aunque ambos tengan IP de la misma SSID.

| Señal | Qué hacer |
|-------|-----------|
| Ping/TCP al host falla desde el móvil | Revisar guest Wi-Fi / client isolation; usar SSID principal LAN |
| Solo “Internet” en guest | Cambiar a red doméstica/oficina sin aislamiento |
| VPN en el móvil | Desactivar durante UAT |
| AP distintos (mesh guest) | Unirse al mismo segmento L2/L3 que el host Docker |

**Prueba previa (cuando se autorice):** desde el celular, abrir `http://IP-HOST:3001/login` — si no carga, es red/firewall, no la app.

---

## 10. Cómo probar PC / laptop / celular (visión)

| Dispositivo | URL | Notas |
|-------------|-----|-------|
| Host Docker | `http://127.0.0.1:3001` | Sigue válido; SW posible |
| Laptop misma Wi-Fi | `http://IP-HOST:3001` | Browser; sin PWA install |
| Celular misma Wi-Fi | `http://IP-HOST:3001` | Browser; sin SW; deviceId propio |

IP host: `ipconfig` → IPv4 del adaptador Wi-Fi (p. ej. `192.168.1.x`).

---

## 11. Validar ventas/sync sin comprometer datos

1. Usar solo usuarios/empresas **DEMO** (`docs/internal/`, seed demo).  
2. No cerrar cajas históricas ajenas.  
3. Un cajero / un deviceId / un dispositivo.  
4. Preferir ventas de montos simbólicos y productos de prueba.  
5. Opcional antes de sesión: snapshot volumen Docker `pgdata_dev` (backup archivo) — **solo si se autoriza**; no borrar volúmenes.  
6. Criterio sync: tras offline local (si se prueba), **una** venta en servidor (idempotencia).  
7. No SIAT / no dinero real.

---

## 12. Cambios mínimos necesarios (lista; no implementados)

1. **Código FE:** POS, sync push/pull, connectivity, catálogo → base `/api` (eliminar dependencia browser de `127.0.0.1:5000`).  
2. **Compose / run FE prod:** publish `…:3001` escuchando en interfaz LAN (no solo loopback).  
3. **Mantener** DB sin ports; BE en loopback o solo Docker.  
4. **Rebuild** imagen FE prod.  
5. **Firewall** TCP 3001 Private.  
6. **Verificar** SSID sin client isolation.  
7. CORS LAN solo si queda alguna llamada cross-origin residual.

---

## 13. GO / NO-GO para implementar

| Criterio | Dictamen |
|----------|----------|
| Implementar bind FE LAN + firewall | **GO** tras auth CTO |
| Implementar fix URLs `/api` + rebuild | **GO** — **bloqueante** para UAT móvil |
| Abrir backend `:5000` a Wi-Fi | **NO-GO** preferente |
| Abrir Postgres al host/LAN | **NO-GO** |
| Port-forward / túnel Internet | **NO-GO** |
| Esperar PWA install en celular HTTP | **NO-GO** (limitación de plataforma) |
| UAT browser multi-dispositivo post-fix | **GO** |
| UAT offline/PWA equivalente a lab localhost | **NO-GO** en IP LAN HTTP |

**GO global implementación LAN:** **GO CONDICIONADO** a (1) rutas relativas `/api`, (2) solo puerto 3001 en LAN, (3) DB/API no públicas, (4) red sin aislamiento, (5) datos DEMO.

Plan operativo: `G9_4_LAN_1_LOCAL_WIFI_PLAN.md`.

---

*Fin auditoría LAN-1. Esperar autorización antes de aplicar.*
