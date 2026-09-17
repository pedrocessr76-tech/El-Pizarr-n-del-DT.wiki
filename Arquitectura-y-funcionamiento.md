# Arquitectura y funcionamiento del proyecto

En esta página se describe **cómo está armado y cómo funciona** El Pizarrón del DT a nivel arquitectura: componentes, conexiones, flujos principales y despliegue.

## 1. Vista general

```mermaid
flowchart LR
    subgraph Cliente ["apps/client (React + Vite + PWA)"]
        UI[SPA juego + sistema canchas]
        PWA[Service Worker / PWA]
        WS[WebSocket notificaciones]
    end

    subgraph Server ["apps/server (NestJS)"]
        REST[REST API /api*]
        GW[Notifications Gateway]
        MOD[Modules: player, team, auth, draft, match, seed, b2b...]
    end

    subgraph DB ["PostgreSQL (Render)"]
        DBG[(pizarron_dt - juego)]
        DBB[(sistema_canchas - B2B)]
    end

    UI -->|HTTP / REST| REST
    UI -->|WS token JWT| GW
    REST --> MOD
    GW --> WS
    MOD -->|TypeORM conexión default| DBG
    MOD -->|TypeORM conexión 'b2b'| DBB
```

**Idea clave**: un solo monorepo con **2 mundos** — el juego (El Pizarrón del DT) y el **sistema de canchas (B2B SaaS)**. Cada mundo tiene su **base de datos lógica propia**, pero comparten la misma instancia PostgreSQL en Render.

## 2. Estructura del monorepo

```
El_Pizarron_del_DT/
├── apps/
│   ├── server/          # API NestJS + TypeORM + WebSocket
│   │   └── src/
│   │       ├── player/          # catálogo de jugadores
│   │       ├── team/            # equipos y plantilla
│   │       ├── user/            # usuarios del juego
│   │       ├── auth/            # login JWT del juego
│   │       ├── draft/           # armado de equipo / sesión
│   │       ├── match/           # partidos, torneo y simulación
│   │       ├── notifications/   # gateway WebSocket en tiempo real
│   │       ├── seed/            # carga inicial de datos
│   │       ├── b2b/             # sistema de canchas (SaaS)
│   │       │   ├── entities/    # entities TypeORM de canchas
│   │       │   ├── migrations/  # migraciones del esquema B2B
│   │       │   └── auth/        # login JWT B2B con roles
│   │       ├── migrations/      # migraciones del juego
│   │       └── main.ts          # bootstrap del servidor
│   └── client/          # Web React/Vite/PWA
│       └── src/
│           ├── pages/           # HomePage, TeamBuilder, Catalogo, Torneo, B2bApp
│           ├── components/      # Navbar, LoginModal, PlayerCard, LiveMatchOverlay,
│           │                    # Notification*, layout (MobileTopBar/TabBar), pwa/, b2b/
│           ├── services/        # api, draftService, playerService, matchService,
│           │                    # b2bService, notificationService
│           ├── store/           # Zustand: auth, draft, b2b, notifications
│           ├── hooks/           # usePwaRegistration
│           └── utils/           # sesión, tiempo, etc.
├── packages/shared/            # tipos compartidos (models.ts)
├── Jugadores_Base_de_Datos/    # datos de jugadores por liga (JSON)
├── render.yaml                 # blueprint de despliegue (Render)
└── openspec/                   # documentación de cambios (spec-driven)
```

## 3. API (apps/server)

**NestJS** divide la lógica en módulos. `AppModule` registra 2 conexiones TypeORM:

| Conexión | Nombre | Base | Entidades | Migraciones |
|---|---|---|---|---|
| Juego | `default` | `pizarron_dt` | Player, User, Team, TeamPlayer, Match, Tournament | `src/migrations/` |
| Canchas | `b2b` | `sistema_canchas` | Facility, Court, Shift, ShiftRule, Booking, BookingEvent, AvailabilityBlock, UserB2b, Role, UserRole | `src/b2b/migrations/` |

### Módulos y responsabilidad

```mermaid
flowchart TD
    AppModule --> PlayerModule
    AppModule --> UserModule
    AppModule --> TeamModule
    AppModule --> AuthModule
    AppModule --> DraftModule
    AppModule --> MatchModule
    AppModule --> NotificationsModule
    AppModule --> SeedModule
    AppModule --> B2bModule
    MatchModule --> NotificationsModule

    PlayerModule[Player - catálogo de jugadores]
    TeamModule[Team - plantillas y equipos]
    AuthModule[Auth - login JWT del juego]
    DraftModule[Draft - armado y sesión de equipo]
    MatchModule[Match - simulación y torneo]
    NotificationsModule[Notifications - eventos en vivo vía WS]
    SeedModule[Seed - datos iniciales]
    B2bModule[B2B - canchas: canchas, turnos, reservas, bloqueos, roles]
```

### Reglas de esquema

- En producción **`synchronize: false`**: los cambios de esquema van por **migraciones versionadas** (env `DB_MIGRATIONS=true` / `B2B_DB_MIGRATIONS=true`).
- En desarrollo local `synchronize` queda habilitado; se puede forzar con `DB_SYNCHRONIZE`.
- Render Postgres exige TLS: `DB_SSL=true` / `B2B_DB_SSL=true`.

## 4. Cliente (apps/client)

- **SPA React + Vite + Tailwind**, compilada a estático (`apps/client/dist`).
- **PWA**: instalable, con actualizaciones por Service Worker (`usePwaRegistration`).
- **Rutas de negocio**: `/` (juego) y `/canchas` (sistema B2B, controlado por `VITE_B2B_ENABLED`).
- **Estado con Zustand**: `useAuthStore`, `useDraftStore`, `useB2bStore`, `useNotificationStore`.
- **Shell mobile**: sobre `md` el sitio usa `Navbar` de escritorio; en mobile usa `MobileTopBar` + `MobileTabBar` fijos (top/bottom).

### Flujo del juego (web → API)

```mermaid
sequenceDiagram
    participant H as Web (React)
    participant A as API (NestJS)
    participant D as DB pizarron_dt

    H->>A: GET /players (catálogo)
    H->>A: POST /auth/login (JWT)
    H->>A: POST /team (armar plantilla)
    H->>A: POST /draft/session (sesión de armado)
    H->>A: POST /match (jugar / simular)
    A->>D: lecturas / escrituras TypeORM
    A-->>H: resultado del partido (REST)
```

### Notificaciones en tiempo real

```mermaid
sequenceDiagram
    participant API as API (NestJS)
    participant GW as Notifications Gateway (WS)
    participant H as Web (socket.io)

    API->>GW: emitter (eventos de partido / notificaciones)
    GW-->>H: push en vivo (token JWT en handshake)
    H->>H: useNotificationStore / NotificationToast
```

Las notificaciones llegan por **WebSocket** (socket.io); la UI las muestra con `NotificationToast` / `NotificationPanel` y la campana `NotificationBell`.

## 5. Sistema de canchas (B2B)

Flujo tipo de una reserva:

```mermaid
sequenceDiagram
    participant C as Cliente (web /canchas)
    participant B as API B2B (NestJS)
    participant Db as DB sistema_canchas

    C->>B: login con perfil (roles: admin / cliente)
    C->>B: GET disponibilidad de canchas
    C->>B: POST reserva + pago de turno
    B->>Db: entidades Booking / BookingEvent / AvailabilityBlock
    B-->>C: confirmación del turno
```

- Autenticación B2B **independiente** del juego: `b2b-auth` con JWT propio y roles.
- `B2B_SEED=true` siembra demo (admin@lacancha.com.ar / cliente@lacancha.com.ar).
- Turnos, bloqueos y reglas por entidades `Shift` / `ShiftRule` / `AvailabilityBlock`.

## 6. Datos de jugadores

- Catálogo en `Jugadores_Base_de_Datos/*.json` (ligas: Argentina, España, Premier, Bundesliga, Serie A, Ligue 1, Portugal, Brasileirao...).
- Se cargan a la BD vía scripts (`apps/server/scripts/import-players.js`, `load-elite-teams.js`) y el módulo `Seed`.

## 7. Despliegue (Render)

```mermaid
flowchart LR
    Git[GitHub main] -->|autoDeploy| Render
    subgraph Render [Render]
        API-S[el-pizarron-api - Node/NestJS]
        WEB-S[el-pizarron-web - Static Vite]
        PG[(el-pizarron-db - PostgreSQL)]
    end
    API-S --> PG
    WEB-S -->|VITE_API_URL| API-S
```

- Los cambios llegan por **PR a `main`** (nunca push directo). Ver [Flujo de trabajo Git](Flujo-de-trabajo-Git.md) y [Deploy y releases](Deploy-y-releases.md).
- Blueprint en `render.yaml` (fuente de verdad de build/start y variables `fromDatabase`).

## Resumen del "viaje" de una función

1. Se documenta una **issue** con criterio de aceptación → [Gestión de issues](Gestion-de-issues.md).
2. Se implementa en una **rama + PR** → [Pull Requests y revisión](Pull-Requests-y-revision.md).
3. Se verifica con la checklist → [Definición de Done](Definicion-de-Done.md).
4. Se mergea a `main` → Render **despliega solo**.
5. Se valida en producción (API `/health/b2b` y web).

Para profundizar en el manejo de secretos, ver [Seguridad y entornos](Seguridad-y-entornos.md).