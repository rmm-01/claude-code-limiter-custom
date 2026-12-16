<div align="center">

# claude-code-limiter-custom

**Comparte una sola suscripción de Claude Code entre tu equipo sin quedarte sin cuota.**

Cuotas por usuario, presupuesto de créditos o dólares, límites de effort y tokens, dashboard en tiempo real y kill switch remoto.

[![Repo](https://img.shields.io/badge/repo-rmm--01-2F80ED?style=flat-square&logo=github&logoColor=white)](https://github.com/rmm-01/claude-code-limiter-custom)
[![CI](https://github.com/rmm-01/claude-code-limiter-custom/actions/workflows/ci.yml/badge.svg)](https://github.com/rmm-01/claude-code-limiter-custom/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-MIT-22C55E?style=flat-square)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-%E2%89%A518-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![React](https://img.shields.io/badge/React%2019%20%2B%20Vite-61DAFB?style=flat-square&logo=react&logoColor=black)](packages/dashboard)
[![Fork](https://img.shields.io/badge/fork-howincodes%2Fclaude--code--limiter-374151?style=flat-square)](https://github.com/howincodes/claude-code-limiter)

Fork de [howincodes/claude-code-limiter](https://github.com/howincodes/claude-code-limiter) con verificador de desinstalación, controles avanzados y cobertura para Claude Code web.

</div>

![Recorrido por el dashboard: login, resumen, detalle de usuario, analíticas y configuración](docs/demo.gif)

## Probar ahora

- Mira el [recorrido en GIF](docs/demo.gif) y la captura del dashboard.
- Para levantarlo local: `cd packages/server && npm install && ADMIN_PASSWORD=secret node bin/server.js` y abre `http://127.0.0.1:3000/dashboard`.
- **Demo en Docker (sin ERP)**: `cd packages/server && docker compose -f docker-compose.demo.yml up --build`, abre `http://127.0.0.1:3000/dashboard` y entra con `admin123`. `ERP_DEMO=true` simula el endpoint de costos del ERP con datos ficticios; en Configuración puedes ingresar un saldo y una fecha de ejemplo para ver la tarjeta de créditos.
- El despliegue con Docker y la instalación en cada máquina están en [Inicio rápido](#inicio-rápido).

![Dashboard de claude-code-limiter-custom](.github/dashboard-demo.png)

---

## El problema

Estás pagando Claude Code Max para todo el equipo. Alguien descubre Opus y consume la cuota completa en una hora; la suscripción entera queda limitada y el resto no puede trabajar. Claude Code no trae cuotas por usuario, presupuesto compartido ni visibilidad de quién consume qué.

## La solución

`claude-code-limiter-custom` instala un hook a nivel de sistema en cada máquina y consulta los límites en cada prompt contra un servidor que tú hosteas:

- **Cuotas por persona** — límites diarios, semanales, mensuales o de 24 h móviles.
- **Presupuesto compartido** — créditos o dólares estimados por tokens reales.
- **Control granular** — modelos permitidos, effort máximo, workflows/subagentes y tokens.
- **Dashboard en vivo** — uso por usuario, detalle individual, analíticas y feed por WebSocket.
- **Kill switch remoto** — revoca acceso al instante y fuerza logout en la máquina del usuario.

El hook consulta primero la caché local (latencia cero), sincroniza en segundo plano y **falla cerrado** si falta configuración. El servidor es la única fuente de verdad: borrar archivos locales no reinicia contadores.

---

## Qué agrega este fork

| Área | Mejoras sobre el upstream |
|---|---|
| **Control de acceso** | Verificador de desinstalación (solo el admin habilita `Allow self-uninstall`); bypass si el usuario cambia a una cuenta personal de Anthropic; toggle por usuario de Agent View / Remote Control; modelos permitidos por checklist (`availableModels`); anti-falsificación de modelo comparando el modelo declarado con el del transcript; límites de Workflows/Subagentes (`Workflow` y `Agent` en `PreToolUse`). |
| **Límites y costos** | Límites por effort level (`low`/`medium`/`high`/`xhigh`/`max`) con multiplicadores configurables; tope de effort escrito como `maxEffortLevel`; tracking de tokens reales de entrada/salida; modo dólares con precios configurables por millón de tokens; presupuesto común para todo el equipo; soporte para Fable 5 y tracking por versión específica de modelo. |
| **Observabilidad** | Detección de tampering por hash SHA-256 de `managed-settings.json` con alerta en dashboard; registro de discrepancias (`model_mismatch`) y excesos de effort (`effort_exceeded`); consumo por día y usuario; comando de actualización por usuario con vencimiento de 30 minutos y un solo uso; dashboard React 19 con analíticas y bandeja de créditos API. |
| **Cobertura y plataforma** | Hook de repo stateless para Claude Code web (`gen-repo-hook`) que funciona en sesiones cloud; correcciones específicas para Windows (ACLs, watchdog, reinstalación sobre instalaciones previas). |

> **Beta temprana:** proyecto en desarrollo activo. Las APIs y el comportamiento pueden cambiar; si encuentras un problema, [abre un issue](https://github.com/rmm-01/claude-code-limiter-custom/issues).

---

## Límites disponibles

| Tipo | Ejemplo | Qué hace |
|---|---|---|
| **Cap por modelo** | `opus: 5/día`, `sonnet: 20/día` | Tope duro por modelo y ventana de tiempo |
| **Presupuesto de créditos** | `100 créditos/día` | Un solo presupuesto entre todos los modelos |
| **Presupuesto en dólares** | `US$10/día` | Costo estimado real: tokens × precio del modelo |
| **Modelos permitidos** | `opus: bloqueado` | Un modelo desmarcado se bloquea también dentro de Claude Code |
| **Horario por modelo** | `opus: 9:00–18:00` | Restringe modelos caros al horario laboral |
| **Effort level** | `max_effort: high` | Impide niveles de razonamiento superiores al permitido |
| **Subagentes / Workflows** | `subagents: 50/día` | Tope numérico para ejecuciones de subagentes y workflows |
| **Tokens** | `tokens: 500000/día` | Tope de tokens reales (input + output) |

**Ventanas:** `daily` (medianoche local), `weekly` (reinicio semanal de la suscripción, por defecto lunes 00:00 UTC), `monthly` (día 1) y `sliding_24h` (ventana móvil).

### Pesos de créditos por defecto

| Modelo | Créditos por turno |
|---|---:|
| Fable | 15 |
| Opus | 10 |
| Sonnet | 3 |
| Haiku | 1 |

### Multiplicadores de effort

| Nivel | Multiplicador |
|---|---:|
| Low | ×0.5 |
| Medium | ×1 |
| High | ×2 |
| XHigh | ×4 |
| Max | ×6 |

Con 100 créditos/día se pueden hacer 6 turnos Fable, 10 Opus, 33 Sonnet, 100 Haiku o cualquier mezcla. Los pesos y multiplicadores se editan desde **Dashboard → Configuración**.

### Modo créditos o dólares

El consumo se puede medir en **créditos** o en **dólares estimados**; se elige por equipo en Configuración y cada usuario puede tener su propio modo.

- **Créditos:** turnos × peso del modelo × multiplicador de effort.
- **Dólares:** entrada + salida + lectura/escritura de caché, cada componente con su precio por millón de tokens. El costo queda congelado al contar el turno, así que cambiar precios no reescribe el historial.
- El modo dólares no se evalúa offline: sin conexión solo se aplican los límites de créditos.

---

## Cómo funciona

```mermaid
flowchart LR
    P[Prompt en Claude Code] --> S1[SessionStart: sync]
    S1 --> C[UserPromptSubmit: /check]
    C --> L{¿Permitido?}
    L -->|No| B[Bloquea y muestra uso]
    L -->|Sí| T[Claude responde]
    T --> K[Stop: /count]
    K --> DB[(SQLite<br/>uso y límites)]
    C -.-> DB
```

- Se cuentan **turnos** (prompts completados), no cada tool call individual.
- El hook tiene **cero dependencias npm**: solo módulos built-in de Node.js.
- **Local-first:** responde al instante desde la caché; sincroniza con el servidor en segundo plano.
- **Fail-closed:** si se borran los archivos del limiter, el acceso queda denegado, no abierto.

### Orden de evaluación

```
1. ¿Usuario killed o paused?        → bloquea
2. ¿Modelo dentro de su horario?    → si no, bloquea
3. ¿Cap por modelo excedido?        → bloquea
4. ¿Presupuesto excedido?           → bloquea (créditos o dólares)
5. ¿Effort sobre el máximo?         → bloquea
6. ¿Subagentes sobre el límite?     → bloquea
7. ¿Tokens consumidos sobre el tope?→ bloquea
8. Permite
```

---

## Seguridad

| Capa | Qué previene |
|---|---|
| **Managed settings** | `managed-settings.json` en directorio del sistema no puede sobrescribirse por config de usuario o proyecto |
| **`allowManagedHooksOnly`** | Impide que los usuarios definan hooks propios para saltarse el limiter |
| **Permisos del sistema** | Hook, config y archivos del servidor son root-owned; los usuarios pueden leer pero no modificar |
| **Watchdog** | Corre cada 5 min, verifica integridad SHA-256 y restaura archivos desde un backup root-only |
| **Tracking server-side** | Borrar el uso local no reinicia contadores: el servidor manda |
| **Kill switch** | Bloqueo remoto instantáneo y logout forzado |
| **Tokens por usuario** | Token único guardado en archivo root-only; evita suplantación |
| **Fail-closed** | Config faltante significa denegado; el watchdog restaura en menos de 5 min |
| **Modelo y effort verificados** | `availableModels` y `maxEffortLevel` los aplica Claude Code; además el servidor compara modelo declarado vs. real y registra discrepancias |

En **Windows** los permisos `icacls` son parciales: las capas activas son managed-settings, `allowManagedHooksOnly`, watchdog programado como SYSTEM, tracking server-side, kill switch y fail-closed.

---

## Inicio rápido

Requisitos: **Node.js 18+** (recomendado 20/22 LTS), **Docker** opcional y **Claude Code** instalado en cada máquina de usuario.

### 1. Desplegar el servidor

**Docker en VPS:**

```bash
docker build -t claude-limiter-local packages/server
docker run -d \
  --name claude-limiter \
  -p 3000:3000 \
  -v claude-limiter-data:/data \
  -e ADMIN_PASSWORD=tu-password-seguro \
  claude-limiter-local
```

**Docker Compose con HTTPS automático (Caddy):**

```bash
cd packages/server
DOMAIN=limiter.tudominio.com ADMIN_PASSWORD=secret docker compose up -d
```

**Red local / oficina:**

```bash
cd packages/server
npm install
ADMIN_PASSWORD=secret node bin/server.js
# http://192.168.x.x:3000
```

> Cada máquina de usuario debe poder alcanzar el servidor. `localhost` solo sirve en la misma máquina.

### 2. Crear usuarios en el dashboard

Abre `https://tu-servidor/dashboard`, inicia sesión con tu `ADMIN_PASSWORD` y pulsa **Agregar Usuario** para definir nombre, límites y presupuesto. Copia el código de instalación generado (`CLM-…`).

El dashboard React también se puede compilar y ejecutar por separado:

```bash
cd packages/dashboard
npm install
npm run dev   # o npm run build
```

### 3. Instalar en cada máquina

**Linux / macOS:**

```bash
sudo node packages/cli/src/installer.js setup \
  --code CLM-alice-a8f3e2 \
  --server https://limiter.tudominio.com
```

**Windows (PowerShell como Administrador):**

```powershell
node packages\cli\src\installer.js setup `
  --code CLM-alice-a8f3e2 `
  --server https://limiter.tudominio.com
```

Reinicia Claude Code. El usuario queda limitado.

> El installer limpia automáticamente instalaciones previas (cierra Claude Code, borra el watchdog viejo y recupera ACLs rotas), por lo que se puede reinstalar sobre una instalación parcial fallida.

Guías extendidas: [README-INSTALACION.md](README-INSTALACION.md) · [SETUP.md](SETUP.md)

---

## Dashboard

El dashboard moderno está en `packages/dashboard` y usa **React 19 + TypeScript + Vite + Tailwind CSS + WebSocket**:

- **Resumen** — usuarios, estado, uso por modelo, presupuesto de créditos, sparkline de 7 días y feed en vivo.
- **Detalle de usuario** — gauge de créditos, barras por modelo, tendencias, versiones de modelo, infracciones, límites y acciones de admin.
- **Analíticas** — distribución de modelos, horas pico, usuarios activos por día, bloqueos por usuario, tokens por día y exportación CSV.
- **Configuración** — pesos de créditos, multiplicadores de effort, modo de límites, precios por modelo, presupuesto de dólares del equipo y reinicio semanal.

Acciones de administración: pausar/reanudar, kill switch, push de configuración en vivo, `Allow self-uninstall`, Agent View / Remote Control, permitir workflows, effort máximo y generación de códigos/comandos de actualización.

---

## Stack y estructura

| Capa | Tecnología |
|---|---|
| Cliente | Node.js CLI + hook sin dependencias npm |
| Servidor | Express + better-sqlite3 + WebSocket (`ws`) + JWT |
| Dashboard | React 19 + TypeScript + Vite + Tailwind CSS |
| Datos | SQLite (archivo único, cero configuración) |
| Integración | Claude Code hooks (`SessionStart`, `UserPromptSubmit`, `PreToolUse`, `Stop`) |

```text
claude-code-limiter-custom/
├── package.json                 workspace raíz (monorepo)
├── packages/
│   ├── cli/                     cliente CLI + hook standalone
│   │   ├── bin/cli.js
│   │   └── src/
│   │       ├── hook.js          rate limiter (sin dependencias npm)
│   │       ├── repo-hook.js     hook stateless para Claude Code web
│   │       ├── gen-repo-hook.js generador de hooks de repo
│   │       └── installer.js     setup, uninstall, sync, status
│   ├── server/                  servidor admin (REST + WebSocket)
│   │   ├── bin/server.js
│   │   ├── Dockerfile
│   │   ├── docker-compose.yml
│   │   └── src/server/
│   │       ├── index.js         Express app
│   │       ├── db.js            esquema SQLite + migraciones
│   │       ├── ws.js            eventos en vivo
│   │       ├── routes/          hook-api.js, admin-api.js, install-routes.js
│   │       └── services/        limiter, usage, auth, pricing, apiCredits
│   ├── dashboard/               UI React + TypeScript + Vite
│   └── ...
├── tests/                       pruebas de cuenta y uso
└── docs/                        demo.gif y documentación visual
```

---

## CLI y configuración

### Comandos útiles

```bash
# Ver estado y uso actual
node packages/cli/src/installer.js status

# Sincronizar límites con el servidor
sudo node packages/cli/src/installer.js sync

# Desinstalar (requiere autorización del admin en el dashboard)
sudo node packages/cli/src/installer.js uninstall

# Generar hook para Claude Code web en un repositorio
npx @howincodes/claude-code-limiter gen-repo-hook --server <URL> --token <TOKEN>
```

La desinstalación consulta primero `/api/v1/uninstall-check`: si el admin no habilitó `allow_self_uninstall`, responde `403` y falla cerrada si falta `server.json`.

### Variables de entorno del servidor

| Variable | Requerida | Default | Descripción |
|---|---|---|---|
| `ADMIN_PASSWORD` | Sí (primer arranque) | — | Contraseña del dashboard |
| `PORT` | No | `3000` | Puerto HTTP |
| `JWT_SECRET` | No | auto-generado | Secreto para sesiones persistentes del admin |
| `DATA_DIR` | No | `./data` (o `/data` en Docker) | Ruta de `limiter.db` |
| `ERP_API_URL` | No | - | URL base del ERP para consultar el saldo de créditos API (opcional) |
| `ERP_COST_PATH` | No | - | Ruta del endpoint de costos del ERP, relativa a `ERP_API_URL` |
| `ERP_LIMITER_TOKEN` | No | - | Token que el ERP espera en el header `X-Limiter-Token` |
| `ERP_DEMO` | No | - | `true` simula el endpoint de costos del ERP con datos ficticios para probar el dashboard sin integración real |

### Reglas de límite en JSON

```json
{ "type": "per_model", "model": "opus", "window": "sliding_24h", "value": 5 }
{ "type": "credits", "window": "daily", "value": 100 }
{ "type": "dollars", "window": "daily", "value": 10 }
{ "type": "time_of_day", "model": "opus", "schedule_start": "09:00", "schedule_end": "18:00", "schedule_tz": "America/Lima" }
{ "type": "subagents", "window": "daily", "value": 50 }
{ "type": "tokens", "window": "daily", "value": 500000 }
```

---

## Preguntas frecuentes

<details>
<summary><b>¿Se puede bypasear el limiter?</b></summary>

No sin la contraseña root/admin de la máquina. El hook corre desde un directorio protegido, `allowManagedHooksOnly` impide hooks propios y el watchdog restaura cambios cada 5 minutos. Si borran todo, el hook falla cerrado.
</details>

<details>
<summary><b>¿Qué pasa si el servidor se cae?</b></summary>

El hook usa la caché local de límites y uso, y sigue aplicando cuotas. Al volver el servidor todo se sincroniza. Sin caché previa (instalación nueva), deniega el acceso.
</details>

<details>
<summary><b>¿Cuenta tool calls o prompts?</b></summary>

Cuenta **prompts completados (turnos)**. Un prompt puede disparar muchos tool calls y cuenta como una sola unidad de cuota. Si Claude hace auto-continue, cada continuación dispara `Stop` y cuenta como turno separado.
</details>

<details>
<summary><b>¿Afecta a Claude.ai o funciona en Claude Code web?</b></summary>

Claude.ai (chat web normal) no se ve afectado. Para sesiones cloud de **Claude Code web** (`claude.ai/code`) se usa `gen-repo-hook`: un hook stateless en `.claude/` del repositorio que se ejecuta en esas sesiones.
</details>

<details>
<summary><b>¿Cómo funciona el bypass por cuenta personal?</b></summary>

Durante el setup se guarda el email de la cuenta autenticada como `allowed_email`. En cada prompt el hook ejecuta `claude auth status` y compara el email activo; si cambió, el uso no se cuenta ni se bloquea. Si el comando falla, se aplican los límites (fail-safe).
</details>

<details>
<summary><b>¿Cómo pruebo un modelo o límite en particular?</b></summary>

El dashboard permite fijar límites por usuario y ventana; para pruebas del CLI usa `node packages\cli\src\installer.js status` o `sync` después de cambiar la configuración en el servidor.
</details>

---

## Licencia y créditos

[MIT](LICENSE) — Basha, 2026 (upstream original). Modificaciones del fork: Ricardo Mendoza, 2026.

Créditos: [@Ageb1234](https://github.com/Ageb1234) (Angello Espinoza) por ayudar a testear.

<div align="center">

[Fork (este repo)](https://github.com/rmm-01/claude-code-limiter-custom) · [Upstream original](https://github.com/howincodes/claude-code-limiter) · [Issues](https://github.com/rmm-01/claude-code-limiter-custom/issues)

</div>
