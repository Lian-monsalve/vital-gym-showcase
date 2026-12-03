# Arquitectura del Sistema — Vital Gym

## 1. Visión General Local-First
Vital Gym opera bajo un modelo híbrido **local-first**:
- **Modo Prueba (sin sesión):** Estado efímero en memoria mediante **Zustand**, con banner visible y capacidad de migración al autenticar con Google.
- **Modo Persistente (con PostgreSQL o fallback local):** Sincronización mediante API Routes de Next.js App Router y Prisma ORM. Si PostgreSQL no está disponible en local, el repositorio de datos activa automáticamente un fallback seguro en memoria para evitar fallos de arranque o de pruebas.

## 2. Diagrama de Arquitectura (Hierro y Neón)

```mermaid
flowchart TB
    classDef iron fill:#0B0F17,stroke:#38BDF8,stroke-width:2px,color:#F8FAFC
    classDef neon fill:#162032,stroke:#CCFF00,stroke-width:2px,color:#CCFF00
    classDef slate fill:#1E293B,stroke:#94A3B8,stroke-width:1.5px,color:#E2E8F0

    UI["PWA Client (Next.js App Router + Tailwind + Framer Motion)"]:::iron
    Store["Zustand Memory Store (Modo Prueba + Cache Local)"]:::slate
    Engine["ProgressiveOverloadEngine & WebAudioTimer"]:::neon
    API["Next.js Route Handlers (/api/v1/engine/*, /api/workouts, /api/webhooks/paddle)"]:::iron
    AI["HeuristicRoutineService (Gemini 2.5 Flash + Deterministic Parser + Zod)"]:::neon
    Pay["PaymentProvider Adapter (Mock | Paddle | GooglePlay)"]:::slate
    DB["Prisma ORM -> PostgreSQL (Docker) / In-Memory Fallback"]:::iron

    UI --> Store
    UI --> Engine
    UI --> API
    API --> AI
    API --> Pay
    API --> DB
```

## 3. Rutas Principales
- **Frontend:** `/`, `/app`, `/app/entrenar`, `/app/entrenador`, `/app/protocolo`, `/app/configuracion`, `/legal/privacidad`, `/legal/terminos`.
- **Servicios Internos:**
  - `POST /api/v1/engine/routine-parser`: Procesamiento semántico e importación multi-formato con validación Zod y rate-limit.
  - `POST /api/v1/payments/checkout`: Abstracción sobre `PaymentProvider`.
  - `POST /api/webhooks/paddle`: Receptor de eventos de facturación Paddle.
  - `GET /api/health`: Diagnóstico de estado de DB y adaptadores activos.
