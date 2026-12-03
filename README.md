# Vital Gym — Arquitectura, Diseño & Vitrina Técnica (PWA Local-First)

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js_15-0B0F17?style=for-the-badge&logo=nextdotjs&logoColor=CCFF00)
![TypeScript](https://img.shields.io/badge/TypeScript-0B0F17?style=for-the-badge&logo=typescript&logoColor=38BDF8)
![Prisma](https://img.shields.io/badge/Prisma_ORM-0B0F17?style=for-the-badge&logo=prisma&logoColor=CCFF00)
![Playwright](https://img.shields.io/badge/Playwright_QA-0B0F17?style=for-the-badge&logo=playwright&logoColor=38BDF8)
![SDD](https://img.shields.io/badge/Metodología-SDD-0B0F17?style=for-the-badge&logoColor=CCFF00)

> **"Registrar una serie en menos de 3 toques y saber exactamente qué levantar en la próxima sesión con mínima fricción."**

**Autor:** [Lian-monsalve](https://github.com/Lian-monsalve) • **Enfoque:** Mobile-First Gym PWA (`display: standalone`) + Android TWA

<br/>

[![Demo Interactiva en Vivo](https://img.shields.io/badge/▶_Demo_Interactiva_en_Vivo-Cloudflare_Pages_%2F_Vercel-CCFF00?style=for-the-badge&labelColor=0B0F17)](https://vital-gym.pages.dev)
[![Prototipo HTML Local](https://img.shields.io/badge/⚡_Prototipo_Interactivo_HTML-Abrir_en_Repo-38BDF8?style=for-the-badge&labelColor=0B0F17)](prototypes/prototipo-interactivo/index.html)

</div>

---

> **Aviso de Propiedad Intelectual:** Este repositorio público actúa como **vitrina técnica de arquitectura, documentación SDD, prototipos y evidencias de QA**. El código fuente completo de producción (`src/`, `prisma/`, `tests/`) reside en el repositorio privado [`Lian-monsalve/vital-gym`](https://github.com/Lian-monsalve/vital-gym) para resguardo de propiedad intelectual.

---

## 1. Decisiones Técnicas y Stack

| Capa | Tecnología / Patrón | Decisión Arquitectónica |
| :--- | :--- | :--- |
| **Frontend & PWA** | Next.js 15 (App Router), TypeScript estricto, Tailwind CSS, Framer Motion | Experiencia **mobile-first real** para el gimnasio (uso a una mano, marco móvil centrado en escritorio, Service Worker offline y `twa-manifest.json`). |
| **Estado & Modo Prueba** | Zustand (en memoria, sin persistencia forzada) | Permite evaluar toda la app sin iniciar sesión con Google, con banner claro y migración guiada al autenticar. |
| **Motor de Progresión** | `ProgressiveOverloadEngine` | Algoritmo determinista (`+2.5 kg` / `+1 rep` / `mantener`) con chip visible en cada ejercicio. |
| **Módulo Entrenador** | `Gemini 2.5 Flash` + Parser determinista local + Zod | Estandariza rutinas y peso corporal desde texto o archivos (`.txt`, `.csv`, `.json`, `.pdf`, `.docx`, imagen) con vista previa obligatoria. |
| **Persistencia** | Prisma ORM + PostgreSQL 16 (Docker) | Fallback seguro en memoria cuando no hay DB activa en entorno de evaluación local. |
| **Monetización** | Patrón Adapter (`PaymentProvider`) | Soporta `MockPaymentAdapter`, `PaddlePaymentAdapter` (Merchant of Record) y `GooglePlayBillingAdapter` (Digital Goods API para TWA). |
| **Internacionalización** | `next-intl` (`es` / `en`) | Cambio persistente por cookie sin alterar rutas limpias (`/app/*`, `/legal/*`). |

---

## 2. Arquitectura del Sistema ("Hierro y Neón")

```mermaid
flowchart TB
    classDef iron fill:#0B0F17,stroke:#38BDF8,stroke-width:2px,color:#F8FAFC
    classDef neon fill:#162032,stroke:#CCFF00,stroke-width:2px,color:#CCFF00
    classDef slate fill:#1E293B,stroke:#94A3B8,stroke-width:1.5px,color:#E2E8F0

    UI["PWA Mobile-First (Next.js App Router + Tailwind + Framer Motion)"]:::iron
    Store["Zustand Memory Store (Modo Prueba + Cache Local)"]:::slate
    Engine["ProgressiveOverloadEngine & WebAudioTimer"]:::neon
    API["Next.js Route Handlers (/api/v1/engine/*, /api/v1/payments/*)"]:::iron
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

---

## 3. Galería Visual y Métricas de QA

Verificado automáticamente con **Vitest** (`8/8` pruebas unitarias) y **Playwright** (`3/3` suites E2E en viewports `1280x800`, `360x800` y `390x844` sin desbordamiento horizontal y con steppers estrictamente horizontales):

| Landing Dark (`1280x800`) | Landing Light (`1280x800`) | Dashboard Móvil (`360x800`) |
| :---: | :---: | :---: |
| ![Landing Dark](docs/assets/screenshots/01-landing-dark.png) | ![Landing Light](docs/assets/screenshots/02-landing-light.png) | ![Dashboard](docs/assets/screenshots/03-dashboard-inicio.png) |

| Entrenar 3D & Timer (`360x800`) | Entrenador IA & Import (`360x800`) | Protocolo (`390x844`) | Planes (`390x844`) |
| :---: | :---: | :---: | :---: |
| ![Entrenar](docs/assets/screenshots/04-entrenar-3d-timer.png) | ![Entrenador](docs/assets/screenshots/05-entrenador-ia-import.png) | ![Protocolo](docs/assets/screenshots/06-protocolo-y-progreso.png) | ![Planes](docs/assets/screenshots/07-configuracion-y-planes.png) |

---

## 4. Documentación Spec-Driven Development (SDD)

- **Análisis y Negocio:** [Posicionamiento y Alcance](docs/01-analisis/posicionamiento-y-alcance.md) • [Historias de Usuario](docs/01-analisis/historias-usuario.md) • [Modelo de Negocio y Límites](docs/01-analisis/modelo-negocio-y-limites.md)
- **Arquitectura y Datos:** [Arquitectura del Sistema](docs/02-arquitectura/arquitectura.md) • [Modelo de Datos (MER)](docs/02-arquitectura/modelo-datos.md)
- **Diseño UI/UX y Prototipos:** [Sistema de Diseño "Hierro y Neón"](docs/03-diseno-ui/design-system.md) • [Wireframes](docs/03-diseno-ui/wireframes.md) • [Maquetación Estática](prototypes/maquetacion-estatica/index.html) • [Prototipo Interactivo](prototypes/prototipo-interactivo/index.html)
- **QA, Legal (Ley 1581 Habeas Data) y Despliegue:** [Plan de Pruebas](docs/04-qa/plan-pruebas.md) • [Cumplimiento Legal](docs/04-qa/cumplimiento-legal.md) • [Guía Google Play TWA](docs/05-despliegue/google-play-twa.md) • [Changelog](CHANGELOG.md)
