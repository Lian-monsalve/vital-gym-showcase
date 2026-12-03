# Modelo de Datos — Prisma & PostgreSQL

## 1. Diagrama Entidad-Relación (MER)

```mermaid
erDiagram
    classDef entity fill:#0B0F17,stroke:#CCFF00,stroke-width:2px,color:#F8FAFC
    User ||--o{ WorkoutPlan : owns
    User ||--o{ WorkoutSession : logs
    User ||--o{ BodyMetric : tracks
    User ||--o| Subscription : has
    WorkoutPlan ||--o{ PlanExercise : contains
    PlanExercise }o--|| Exercise : references
    WorkoutSession ||--o{ SetLog : records
    Exercise ||--o{ SetLog : measured_in

    User {
        string id PK
        string email UK
        string name
        string locale
        string theme
        int aiUsageCount
    }
    WorkoutPlan {
        string id PK
        string userId FK
        string name
        string splitType
        boolean isActive
    }
    Exercise {
        string id PK
        string slug UK
        string nameEs
        string nameEn
        string muscleGroup
        float defaultIncrementKg
    }
    SetLog {
        string id PK
        string sessionId FK
        string exerciseId FK
        int setNumber
        float weightKg
        int reps
        int rpe
        boolean completed
    }
    BodyMetric {
        string id PK
        string userId FK
        float weightKg
        float bodyFatPct
        datetime recordedAt
    }
    Subscription {
        string id PK
        string userId FK
        string plan
        string provider
        string status
    }
```

## 2. Reglas de Integridad y Fallback
- El esquema vive en [schema.prisma](file:///C:/Users/L%20M%20M%20A/.gemini/antigravity/scratch/vital-gym/prisma/schema.prisma).
- El script [seed.ts](file:///C:/Users/L%20M%20M%20A/.gemini/antigravity/scratch/vital-gym/prisma/seed.ts) es idempotente (`upsert` por `slug` y `email`).
- Cuando `DATABASE_URL` no responde en entorno local, la capa de repositorio opera sobre un almacén en memoria con los mismos contratos Zod y tipos TypeScript.
