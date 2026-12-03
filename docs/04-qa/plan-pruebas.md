# Plan de Pruebas y Verificación QA

## 1. Pruebas Unitarias (`Vitest`)
- `ProgressiveOverloadEngine`: Cálculo de incremento de carga (`+2.5 kg`), incremento de repeticiones (`+1 rep`) y mantenimiento ante RPE alto o fallo.
- `HeuristicRoutineService`: Parser determinista local para texto libre, CSV y JSON, más validación estricta con esquemas Zod.
- `PaymentProvider`: Comportamiento del `MockPaymentAdapter` para checkout `Free -> Vital Pro` y cancelación.

## 2. Pruebas E2E y Anti-Regresión (`Playwright`)
Se ejecutan contra `http://localhost:3000` en tres viewports obligatorios:
- **Móvil Estrecho:** `360x800`
- **Móvil Android/iOS Estándar:** `390x844`
- **Escritorio:** `1280x800`

### Aserciones Críticas
1. `document.documentElement.scrollWidth <= window.innerWidth` en todas las rutas (`/`, `/app`, `/app/entrenar`, `/app/entrenador`, `/app/protocolo`, `/app/configuracion`).
2. Steppers `[ - ] valor [ + ]` en `/app/entrenar` mantienen una sola línea horizontal (`height` uniforme y orden horizontal de botones) en `360px`.
3. Presencia activa del **Chip de Sobrecarga Progresiva** en cada ejercicio.
4. Inicio automático del temporizador de descanso al registrar una serie.
5. Flujo completo de **Entrenador** (pegar texto o importar archivo -> tarjeta de vista previa -> aplicar rutina).
6. Generación de las 7 capturas oficiales en `docs/assets/screenshots/`.
