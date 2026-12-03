# Changelog

Todos los cambios relevantes de **Vital Gym** se documentan en este archivo siguiendo *Conventional Commits*.

## [1.1.0] - 2026-12-03
### Fixed & Improved
- Enfoque **mobile-first real para el gimnasio**: marco móvil centrado (`max-w-[430px]`) en pantallas de escritorio (`1280x800`) en lugar de tarjetas estiradas.
- Barra inferior de navegación (`Inicio`, `Entrenar`, `Entrenador`, `Protocolo`, `Config`) con padding uniforme y `devIndicators: false` en `next.config.ts` para evitar superposiciones.
- Badges y encabezados (`deterministic-local`, `Upper / Lower Fuerza`, `Series registradas`) con `whitespace-nowrap` para evitar cortes de palabras en `360px`.

## [1.0.0] - 2026-12-02
### Added
- Documentación SDD completa en `docs/` (`01-analisis`, `02-arquitectura`, `03-diseno-ui`, `04-qa`, `05-despliegue`).
- Maquetación estática y prototipo interactivo en `prototypes/`.
- Esquema Prisma (`prisma/schema.prisma`), seed idempotente (`prisma/seed.ts`) y `docker-compose.yml` con PostgreSQL 16.
- Aplicación Next.js App Router local-first con diseño "Hierro y Neón" (Modo Oscuro/Claro) e internacionalización `es`/`en` (`next-intl`).
- Registro de series `< 3 toques`, steppers horizontales (`>= 360px`), chip de sobrecarga progresiva y temporizador automático con `Web Audio API`.
- Módulo **Entrenador** con `Gemini 2.5 Flash` + parser determinista local y validación estricta con Zod.
- Adaptadores de pago (`MockPaymentAdapter`, `PaddlePaymentAdapter`, `GooglePlayBillingAdapter`) y configuración PWA/TWA.
- Suite de pruebas unitarias (`Vitest`) y E2E (`Playwright`) con capturas en `docs/assets/screenshots/`.
