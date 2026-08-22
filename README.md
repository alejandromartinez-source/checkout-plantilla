# Plantilla de checkout (arquitectura front-end)

Copia saneada del checkout `miembros.hydrop.com.co` para modelar el diseño. **No incluye backend, llaves, fotos ni píxeles.**

## Archivos
- `index.html` — estructura completa de la página (una sola vista, sin framework).
- `styles.css` — todo el CSS (variables, layout, componentes, responsive).

## Arquitectura de la página (de arriba a abajo)
1. **Header** — logo + badge "Pago seguro".
2. **Carrusel** (`.hero-carrusel`) — slides con arrastre (mouse/touch), flechas (`.hero-flecha`, la izquierda se oculta en la primera), puntos, auto-avance 5 s.
3. **Tarjeta de producto** (`.tarjeta`) — nombre, descripción, precio tachado/precio, conversión a moneda local (se consulta una API de tasas al cargar), badge de descuento, lista "Lo que obtienes".
4. **Selector de planes** (`.planes-grid` > `.plan1`) — 3 tarjetas lado a lado; en móvil se compactan a 3 columnas. El plan seleccionado cambia el total.
5. **Order bump** (`.order-bump`) — casilla grande clickeable con check custom (`.bump-cb`); clase `.active` al seleccionar.
6. **Formulario** — nombre, correo (con sugerencia de corrección de typos `#emailSugerencia`), contenedor del Payment Element de Stripe (`#payment-element`), resumen de total, botón `button[type=submit]` con estado de carga, mensaje de error.
7. **Prueba social** — bio del fundador, testimonios, garantía, FAQ, footer legal.

## Sistema de diseño
- Fuente: Inter (Google Fonts). Fondo oscuro (#0b0b0b aprox.) con acento verde; tarjetas con borde sutil y radio 16–20 px.
- Variables y escalas están al inicio de `styles.css`; los estados (`.active`, `:hover`, `:disabled`) están junto a cada componente.
- Breakpoints: `max-width: 640px` (móvil) y un bloque `min-width: 900px` para el bloque de precio en escritorio.

## Lógica JS incluida (solo UI)
- Carrusel, selector de plan (`selPlan`), toggle del bump, cálculo de total (`totalCents` / `totalMostrar`), detector de typos de email, conversión de moneda.
- La integración de pago quedó como referencia: `Stripe(pk)` + `elements.submit()` → `fetch('/api/crear-pago')` → `stripe.confirmPayment()`. Requiere tu propio backend y llave.

## Qué se removió respecto al original
Llave pública de Stripe, píxel de Meta, widget de analytics, fotos reales (reemplazadas por placeholders). Los IDs de precios no viven en el front (los resuelve el backend).
