# Identidad visual Crezka

Paleta y tipografía extraídas directamente del logo oficial (`assets/crezka-logo.jpg`). Estos son los valores por defecto para cualquier dashboard interno de Crezka o cuando el cliente no tiene marca propia definida.

## Paleta de colores

| Rol | Hex | RGB | Uso |
|---|---|---|---|
| Primario (fondo oscuro) | `#023F03` | 2, 63, 3 | Fondos de header, sidebar, footer, fondos de cards destacadas |
| Acento dorado | `#D6A855` | 214, 168, 85 | Texto destacado, iconos activos, líneas de tendencia positiva, bordes de KPI cards, CTAs |
| Dorado claro (hover/highlight) | `#E8C079` | 232, 192, 121 | Estados hover, gradientes suaves sobre el dorado base |
| Verde oscuro secundario | `#012E02` | 1, 46, 2 | Sombras, fondos alternos, modo oscuro profundo |
| Blanco/fondo neutro | `#FAF9F6` | 250, 249, 246 | Fondo principal del dashboard (modo claro) — nunca blanco puro |
| Gris texto secundario | `#5C6B5C` | 92, 107, 92 | Texto secundario, labels, ejes de gráficos |
| Rojo alerta (variación controlada) | `#B33A3A` | — | Únicamente para alertas/negativos — mantener desaturado, no rojo puro, para no chocar con el verde |

**Regla de uso:** el verde `#023F03` y el dorado `#D6A855` son los protagonistas. No introducir un tercer color saturado (azul, morado, cian) salvo que el cliente lo pida explícitamente — los gráficos deben construirse con variaciones de saturación/luminosidad de estos dos tonos antes de recurrir a colores externos.

## Tipografía

- **Display / Headers:** Playfair Display (serif elegante, como el "CREZKA" del logo). Pesos 600–700 para títulos de dashboard y nombres de sección.
- **Cuerpo / UI:** Inter o Poppins (sans-serif ligera, como "Accounting Firm" del logo). Peso 400 para texto, 500–600 para labels y números de KPIs.
- **Datos / Tablas:** misma sans-serif (Inter/Poppins) en peso 400, con tabular-nums activado para alinear columnas numéricas.

Importar vía Google Fonts cuando el output sea HTML/React:
```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

## Logo

Archivo disponible en `assets/crezka-logo.jpg`. Es un isotipo de círculos concéntricos dorados + wordmark "CREZKA" en serif dorado sobre fondo verde oscuro, con "Accounting Firm" en sans-serif debajo.

Reglas de uso:
- Sobre fondo oscuro (`#023F03` o similar): usar el logo tal cual.
- Sobre fondo claro (`#FAF9F6`): si se necesita una versión del wordmark, usar el texto "CREZKA" en `#023F03` (no en dorado, que pierde contraste sobre claro).
- El círculo concéntrico es el elemento gráfico más distintivo de la marca — puede reutilizarse como motivo decorativo sutil (ej. como acento radial detrás de un KPI total, o como spinner de carga) pero sin saturar el diseño.

## Tono visual general

Corporativo, financiero, serio pero cálido (el dorado evita que se sienta frío o corporativo-genérico). Pensar en "despacho contable de confianza" más que "startup fintech". Esto implica:
- Bordes con radio moderado (8–12px), no completamente cuadrados ni excesivamente redondeados.
- Sombras sutiles, nunca neumorfismo ni glassmorphism pesado.
- Densidad de información alta pero ordenada — los clientes de Crezka son dueños de negocio y gerentes financieros que quieren ver números rápido, no decoración.
- Evitar emojis en UI; iconografía lineal simple (lucide-react funciona bien) en vez de emoji o iconos 3D.
