# Guía de Empaquetado Android TWA (Google Play Console)

## 1. Requisitos Previos
- PWA desplegada sobre HTTPS con `public/manifest.json` válido e iconos `192x192` y `512x512`.
- Archivo de configuración `public/twa-manifest.json` incluido en la raíz pública del proyecto.
- Node.js y `@bubblewrap/cli` instalados localmente.

## 2. Pasos de Generación de App Bundle (`.aab`)
```bash
# 1. Instalar Bubblewrap CLI
npm install -g @bubblewrap/cli

# 2. Inicializar proyecto Android a partir del twa-manifest.json
bubblewrap init --manifest="https://tu-dominio.com/manifest.json"

# 3. Compilar el App Bundle firmado para Google Play Console
bubblewrap build
```

## 3. Digital Asset Links y Facturación
- Publicar `.well-known/assetlinks.json` con la huella SHA-256 de la llave de firma de Google Play App Signing para ocultar la barra del navegador.
- Activar `PAYMENT_PROVIDER="google_play"` para enrutar las compras in-app mediante `GooglePlayBillingAdapter` y la *Digital Goods API* del navegador Android.
