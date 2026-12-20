# G9.4-LAN-1 — Plan Wi-Fi local para UAT multi-dispositivo

**Fecha:** 2026-11-19  
**Referencia:** `docs/uat/G9_4_LAN_1_NETWORK_AUDIT.md`  
**Estado:** Plan únicamente. **No aplicar** sin autorización CTO.  
**Presupuesto:** USD 0 · Docker local · sin cloud · sin túneles · sin abrir router a Internet.

---

## 0. Arquitectura objetivo

```text
[Celular / laptop UAT]          [PC host Docker]
 http://192.168.x.x:3001  ──Wi-Fi──►  FE Next :3001  (publish LAN)
                                         │ rewrite /api/*
                                         ▼
                                      BE Express        (solo 127.0.0.1
                                         │               o red Docker)
                                         ▼
                                      Postgres          (sin ports host)
```

**Principios:**

1. Un solo puerto expuesto a la LAN: **TCP 3001** (frontend).  
2. API solo vía proxy Next (`/api` → `INTERNAL_API_URL`).  
3. Postgres invisible fuera de Docker.  
4. Datos DEMO; no tocar cajas/ventas ajenas.  
5. Expectativa PWA: **navegador**, no install en celular HTTP.

---

## 1. Respuestas al informe (checklist de lectura)

| # | Tema | Respuesta corta |
|---|------|-----------------|
| 1 | ¿LAN viable? | Sí, tras fix `/api` + bind FE + firewall |
| 2 | Cambios mínimos | Código FE transports + publish `:3001` LAN + rebuild |
| 3 | Seguridad DB | Sin `ports` en `db`; no publish BE a LAN |
| 4 | PC / laptop / celular | Misma URL `http://IP-HOST:3001`; host también `127.0.0.1:3001` |
| 5 | PWA sin HTTPS | Sin SW/install en IP LAN; Dexie sí; offline limitado |
| 6 | Ventas/sync seguros | Cuentas DEMO, 1 deviceId/dispositivo, no cerrar cajas residuales |
| 7 | GO/NO-GO implementar | **GO condicionado** (ver §8) |

---

## 2. Pre-requisitos de red (antes de tocar Docker)

| Paso | Acción | PASS |
|------|--------|------|
| R1 | Host y dispositivos en **misma SSID** (no Guest) | IPs mismo rango |
| R2 | Desactivar / evitar **client isolation** / AP isolation | Celular alcanza IP del host |
| R3 | Perfil Windows del Wi-Fi = **Privado** | `Get-NetConnectionProfile` |
| R4 | Anotar IPv4 Wi-Fi del host | p. ej. `192.168.1.50` |
| R5 | Confirmar que **no** hay port-forward 3001/5000 en el router | Checklist manual |

Si R2 falla → **NO-GO** de app; es limitación del router.

---

## 3. Secuencia de implementación (cuando se autorice)

### Fase A — Código FE (bloqueante)

Unificar bases browser a same-origin:

| Archivo | Cambio propuesto |
|---------|------------------|
| `lib/pos/posOnlineService.ts` | `API_BASE = '/api'` (o helper shared) |
| `lib/offline/syncPushWorker.ts` | default base `'/api'` |
| `lib/offline/syncPullClient.ts` | default base `'/api'` |
| `lib/offline/connectivity.ts` | probe `'/api/health'` o base `'/api'` |
| `hooks/useCommercialCatalog.ts` | `apiBase: '/api'` |
| Otros `NEXT_PUBLIC_API_URL` en browser (OC, etc.) | Alinear a `/api` si entran en UAT |

**No** modificar motor de outbox/idempotencia más allá del transport URL.  
**No** convertir backend a serverless.

Validación local post-cambio (host): login, abrir caja, venta, sync — en `127.0.0.1:3001`.

### Fase B — Rebuild FE prod

```text
# Orientativo (Linux/Docker build; no Prisma CLI Windows)
docker build -f frontend/Dockerfile --target production \
  --build-arg INTERNAL_API_URL=http://backend:5000 \
  --build-arg NEXT_PUBLIC_API_URL= \
  -t supertienda-fe-prod-local:g94-lan \
  frontend/
```

Notas:

- Rewrites deben usar `INTERNAL_API_URL` hacia el servicio API en la red compose.  
- Browser no debe quedar con `127.0.0.1:5000` embebido.  
- Tag distinto (`g94-lan`) para no pisar evidencia g94 sin querer.

### Fase C — Publicación de puertos

Opción preferida (FE prod dedicado, como lab G9.x):

| Puerto host | Destino | Alcance |
|-------------|---------|---------|
| `IP-LAN:3001` o `0.0.0.0:3001` | contenedor FE `:3000` | Wi-Fi + host |
| `127.0.0.1:5000` | backend `:5000` | Solo host (debug) |
| — | Postgres | Solo Docker |

Si se usa `compose.yaml` en lugar del contenedor suelto:

- Cambiar publish FE de `127.0.0.1:3000` → LAN `:3001`.  
- **No** descomentar ports de `db`.  
- **No** cambiar BE a `0.0.0.0:5000` en el host.

### Fase D — Firewall Windows

```powershell
New-NetFirewallRule -DisplayName "SuperTienda UAT FE 3001" `
  -Direction Inbound -Protocol TCP -LocalPort 3001 `
  -Profile Private -Action Allow
```

- No crear reglas Allow para 5000/5432 en Private/Public.  
- Al terminar UAT: deshabilitar o eliminar la regla.

### Fase E — Smoke multi-dispositivo

| ID | Desde | Prueba | PASS |
|----|-------|--------|------|
| S1 | Host | `http://127.0.0.1:3001/login` | Formulario |
| S2 | Host | Login DEMO + `/api` en Network tab | 200, same-origin |
| S3 | Laptop LAN | `http://IP:3001/login` | Carga |
| S4 | Celular | Misma URL | Carga (navegador) |
| S5 | Celular | Login + catálogo | Datos DEMO |
| S6 | Celular | Abrir caja + venta online | Ticket; stock |
| S7 | Celular | DevTools/SW | SW **no** registrado (esperado) |
| S8 | Host | Confirmar **no** hay hits a `:5000` desde el móvil (solo al host:3001) | Proxy OK |
| S9 | Multiempresa | Segundo user/empresa | Sin leak |

**FAIL S3/S4 sin respuesta:** red/firewall/isolation — no culpar a la app.  
**FAIL S6 con requests a `127.0.0.1:5000`:** rebuild/código incompleto — **NO-GO** UAT LAN.

---

## 4. Protocolo UAT LAN (datos seguros)

1. Brief: URL única, usuarios DEMO, sin dinero real, sin SIAT.  
2. Asignar **un dispositivo ↔ un cajero ↔ un deviceId** (no compartir sesión).  
3. No cerrar cajas abiertas por otros testers.  
4. Preferir productos seed; montos bajos.  
5. Matriz humana: reutilizar `docs/P2C1G9_4_UAT_READINESS_MATRIX.md` marcando entorno `http://IP:3001`.  
6. Casos PWA install / SW offline profundo: **N/A o BLOQUEADO** en celular LAN HTTP; ejecutarlos en host `127.0.0.1` si se requieren.  
7. Al cierre: logout en cada dispositivo; opcional wipe solo de datos de prueba si hay procedimiento aprobado (no borrar IndexedDB de otros orígenes).

**Backup opcional (autorización aparte):** copiar volumen `pgdata_dev` antes de la sesión; no `docker volume rm`.

---

## 5. Limitaciones aceptadas (acta)

Al autorizar LAN-1, el CTO acepta:

- Sin HTTPS → **sin** service worker ni install PWA en celulares.  
- Offline “de campo” en móvil ≠ lab localhost.  
- Superficie de ataque: FE en Wi-Fi local (mitigada por firewall Private + DEMO + TTL corto).  
- No es publicación a Internet.

---

## 6. Rollback

| Situación | Acción |
|-----------|--------|
| UAT terminada | Parar contenedor FE LAN; quitar regla firewall 3001 |
| Regresión en host | Volver imagen `st-fe-prod-g94` en `127.0.0.1:3001` |
| Sospecha de acceso indebido | Stop FE; deshabilitar regla firewall; rotar JWT DEMO si aplica |
| Datos corruptos | Restaurar backup de volumen **si** se creó; si no, re-seed DEMO autorizado |

No abrir puertos adicionales “para arreglar”. No túneles.

---

## 7. Orden de trabajo resumido

```text
1. Acta CTO LAN-1
2. Fase A — URLs /api
3. Fase B — rebuild g94-lan
4. Fase C — publish solo :3001
5. Fase D — firewall Private
6. Fase E — smoke S1–S9
7. UAT matriz G9.4 (browser)
8. Rollback / cierre
```

---

## 8. Criterios GO / NO-GO

### GO implementar configuración LAN

- [ ] Acta CTO firmada  
- [ ] Aceptación limitaciones PWA HTTP  
- [ ] Plan: solo puerto 3001 a LAN  
- [ ] Fix `/api` + rebuild en el alcance autorizado  
- [ ] SSID sin client isolation verificado o plan de verificación previa  

### NO-GO implementar

- Abrir Postgres o API a toda la LAN “por comodidad”  
- Port-forward / ngrok / Cloudflare Tunnel  
- Exigir install PWA en celular como criterio de esta fase  
- Usar datos reales / cerrar cajas residuales  
- Añadir tarjetas o servicios de pago  

### GO UAT LAN (tras implementación)

Smoke **S1–S6 y S8** PASS.

### NO-GO UAT LAN

Cualquier request de POS/sync desde el móvil hacia `127.0.0.1` o fallo de aislamiento multiempresa (S9).

---

## 9. Plantilla de autorización

```text
Autorizo G9.4-LAN-1 según G9_4_LAN_1_LOCAL_WIFI_PLAN.md
Acepto: sin PWA install en celular HTTP; solo TCP 3001 en Wi-Fi privada.
Prohibido: abrir :5000/:5432 a LAN, túneles, port-forward router.
Fecha / CTO: ________
```

---

*Fin plan LAN-1. Detenerse. Esperar autorización antes de aplicar cambios.*
