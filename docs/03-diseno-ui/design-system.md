# Sistema de Diseño — "Hierro y Neón"

## 1. Filosofía Visual y Táctil
Inspirado en la respuesta táctil de relieve 3D (botones con `border-bottom: 4px solid` que se hunden `translateY(2px)` al presionar `:active`) combinada con estética de gimnasio técnico de alto contraste.

## 2. Paleta de Colores

| Token | Modo Oscuro (Default) | Modo Claro | Uso |
| :--- | :--- | :--- | :--- |
| `--bg-canvas` | `#0B0F17` | `#EEF2F6` | Fondo principal |
| `--bg-surface` | `#131A26` | `#FFFFFF` | Tarjetas y paneles |
| `--bg-elevated` | `#1C2536` | `#F8FAFC` | Inputs y steppers |
| `--accent-volt` | `#CCFF00` | `#84CC16` | CTA principal, racha, sobrecarga |
| `--accent-sky` | `#38BDF8` | `#0284C7` | Timer, navegación activa, badges |
| `--text-primary` | `#F8FAFC` | `#0F172A` | Títulos y valores numéricos |
| `--text-muted` | `#94A3B8` | `#475569` | Etiquetas secundarias |
| `--border-subtle` | `#243044` | `#CBD5E1` | Contornos y relieve 3D |

## 3. Tipografía Híbrida (Google Fonts)
- **Contadores, Timers, Rachas y Títulos de Impacto:** `Nunito` (`700`, `800`, `900`) con `font-variant-numeric: tabular-nums`.
- **Cuerpo, Tarjetas y Controles:** `Plus Jakarta Sans` (`400`, `500`, `600`, `700`).

## 4. Controles Anti-Regresión Responsive
- Todos los contenedores raíz y tarjetas aplican `box-sizing: border-box`, `max-width: 100%` y `overflow-x: hidden`.
- Los steppers de peso y repeticiones (`[ - ] 15 [ + ] kg`) usan `flex-nowrap` y `whitespace-nowrap` para permanecer en **una sola línea horizontal** desde `360px` de ancho.
