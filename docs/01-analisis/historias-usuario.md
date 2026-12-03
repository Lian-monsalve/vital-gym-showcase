# Historias de Usuario y Criterios de Aceptación

## HU-01: Registro de Serie en Menos de 3 Toques
- **Como** atleta en medio de una sesión,
- **Quiero** ajustar peso/repeticiones con steppers horizontales y confirmar la serie en 1 toque,
- **Para** no perder concentración ni tiempo entre descansos.
- **Criterios de Aceptación:**
  - Los controles `[ - ] valor [ + ]` permanecen en una sola línea horizontal desde `360px` de ancho.
  - Al confirmar una serie, el temporizador de descanso inicia automáticamente.

## HU-02: Chip de Sobrecarga Progresiva
- **Como** usuario que busca progresar en fuerza,
- **Quiero** ver un chip con la recomendación exacta de peso o repeticiones respecto a mi última sesión,
- **Para** saber qué levantar sin revisar historiales complejos.
- **Criterios de Aceptación:**
  - Cada ejercicio muestra un chip visible (`+2.5 kg` o `+1 rep` o `Mantener`).
  - El cálculo es determinista y testeable mediante `ProgressiveOverloadEngine`.

## HU-03: Temporizador de Descanso con Alarma Automática
- **Como** usuario descansando entre series,
- **Quiero** que al llegar a `00:00` suene una alarma generada con `Web Audio API`, vibre el dispositivo (si aplica) y se muestre un aviso visual,
- **Para** retomar la siguiente serie a tiempo sin botones manuales de prueba.

## HU-04: Módulo Entrenador (IA + Importador Multi-Formato)
- **Como** usuario con rutinas en texto, CSV, JSON, PDF, DOCX o imagen,
- **Quiero** pegar texto o subir un archivo y obtener una vista previa estructurada validada con Zod antes de aplicarla,
- **Para** cargar mi rutina o peso corporal en segundos.
- **Criterios de Aceptación:**
  - Funciona con `GEMINI_API_KEY` y mediante un parser determinista local cuando no existe clave.
  - Respeta cuota de uso por plan (`Free` vs `Vital Pro`) y caché local.

## HU-05: Modo Prueba y Migración a Cuenta Google
- **Como** visitante nuevo,
- **Quiero** probar toda la app en memoria sin iniciar sesión y ver un banner claro de estado temporal,
- **Para** evaluar el flujo antes de vincular mi cuenta Google y migrar mis datos.
