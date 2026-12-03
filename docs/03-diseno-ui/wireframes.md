# Wireframes y Flujos de Pantalla

## 1. Flujo Principal (< 3 Toques)
```mermaid
flowchart LR
    classDef step fill:#0B0F17,stroke:#CCFF00,stroke-width:2px,color:#F8FAFC
    A["1. Ajustar Peso/Reps (Opcional)"]:::step --> B["2. Tocar 'Registrar Serie'"]:::step
    B --> C["3. Timer Descanso Automático + Alarma Web Audio"]:::step
```

## 2. Estructura de Vistas Móviles (`360x800` / `390x844`)
- **Barra Superior:** Marca `VITAL GYM`, indicador de Modo Prueba (cuando aplica), toggle Tema (`Oscuro`/`Claro`) e Idioma (`ES`/`EN`).
- **Contenido Principal:** Tarjetas con relieve 3D, padding compacto (`p-4`), sin desbordamiento horizontal.
- **Navegación Inferior Fija (Mobile) / Lateral (Desktop):**
  1. `Inicio` (`/app`)
  2. `Entrenar` (`/app/entrenar`)
  3. `Entrenador` (`/app/entrenador`)
  4. `Protocolo` (`/app/protocolo`)
  5. `Config` (`/app/configuracion`)
