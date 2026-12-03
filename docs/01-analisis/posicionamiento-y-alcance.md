# Posicionamiento y Alcance — Vital Gym

## 1. Tesis del Producto
> **"Registrar una serie en menos de 3 toques y saber exactamente qué levantar en la próxima sesión con mínima fricción."**

**Vital Gym** es una Aplicación Web Progresiva (**PWA**) **local-first** enfocada en el entrenamiento de fuerza y la recomposición corporal. A diferencia de plataformas sobrecargadas de redes sociales o formularios extensos, prioriza la velocidad de ejecución entre series (tactilidad, botones de relieve 3D, temporizador automático con alarma sonora) y la toma de decisiones determinista mediante sobrecarga progresiva.

## 2. Público Objetivo
- Levantadores intermedios y principiantes consistentes que entrenan hipertrofia o fuerza (Push/Pull/Legs, Torso/Pierna, Full Body).
- Usuarios que entrenan en gimnasios con conectividad intermitente y necesitan operación offline/local inmediata.
- Usuarios que desean importar rutinas desde notas, hojas de cálculo, PDF o mensajes de texto sin transcribir manualmente.

## 3. Alcance Funcional (MVP Local-First)
| Módulo | Capacidad Principal | Ruta |
| :--- | :--- | :--- |
| **Landing & Onboarding** | Propuesta de valor, modo prueba inmediato, cambio de tema/idioma | `/` |
| **Inicio (Dashboard)** | Resumen de racha, protocolo activo, acceso directo a sesión | `/app` |
| **Entrenar** | Registro `< 3 toques`, steppers horizontales, chip de sobrecarga progresiva, timer `Web Audio` | `/app/entrenar` |
| **Entrenador** | Motor heurístico (`Gemini 2.5 Flash` + fallback determinista local) e importador multi-formato con vista previa | `/app/entrenador` |
| **Protocolo y Progreso** | Métricas de recomposición corporal, peso, medidas e historial de sesiones | `/app/protocolo` |
| **Configuración y Planes** | Tema (Oscuro/Claro), idioma (`es`/`en`), adaptador de pagos (`Free`/`Vital Pro`), migración de datos | `/app/configuracion` |
| **Legal** | Privacidad, términos de servicio y aviso médico-deportivo | `/legal/*` |

## 4. Exclusiones Deliberadas
- Red social pública, feeds de seguidores o mensajería entre usuarios.
- Dependencia obligatoria de la nube para registrar series durante una sesión activa.
- Despliegue automático en producción desde el entorno de desarrollo local.
