# Modelo de Negocio, Límites y Monetización

## 1. Estructura de Planes
| Característica | Plan `Free` | Plan `Vital Pro` |
| :--- | :--- | :--- |
| Registro ilimitado de series (`< 3 toques`) | Incluido | Incluido |
| Chip de Sobrecarga Progresiva | Incluido | Incluido |
| Temporizador Web Audio + PWA Offline | Incluido | Incluido |
| Análisis / Importación en **Entrenador** | Hasta `5` importaciones/mes | Ilimitado (`999` soft-cap) |
| Exportación avanzada y métricas históricas | Básico (`30 días`) | Completo (histórico ilimitado) |

## 2. Precios Parametrizados
- **Mensual Base (USD):** `$4.99 USD/mes`
- **Anual Base (USD):** `$39.99 USD/año` (ahorro ~33%)
- **Referencia Local (Colombia):** `$19.900 COP/mes`

## 3. Arquitectura de Pagos (Patrón Adapter)
La interfaz `PaymentProvider` desacopla la lógica de suscripción del proveedor concreto:
1. **`MockPaymentAdapter` (Activo por defecto en local):** Simula checkout instantáneo, cambio de plan `Free <-> Vital Pro` y cancelación sin credenciales externas.
2. **`PaddlePaymentAdapter`:** Preparado como *Merchant of Record* viable desde Colombia, con endpoint `/api/webhooks/paddle` para verificación de firma y eventos de suscripción.
3. **`GooglePlayBillingAdapter`:** Preparado con *Digital Goods API* para compras in-app cuando la PWA se distribuye como **TWA** en Google Play Store.
