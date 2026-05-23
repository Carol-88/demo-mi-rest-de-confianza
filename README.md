# Mi Rest De Confianza

Landing page de una sola página para un restaurante ficticio. Proyecto de portfolio orientado a mostrar a negocios locales el tipo de web que pueden contratar: moderna, responsive y lista para desplegar.

## Vista previa

Sitio estático con las secciones habituales de un restaurante: hero con imagen de entrada, carta, platos destacados, galería, opiniones y formulario de reservas.

## Características

- **Diseño moderno** — Tipografía elegante, paleta cálida y animaciones suaves al hacer scroll
- **Responsive** — Adaptado a móvil, tablet y escritorio
- **Navegación fija** — Menú sticky con efecto glass al desplazarse
- **Carta interactiva** — Pestañas por categorías (entrantes, principales, postres, bebidas)
- **Platos recomendados** — Tarjetas con imagen, precio y etiquetas dietéticas
- **Formulario de reservas** — Validación básica y feedback visual (demo, sin backend)
- **Mapa integrado** — Ubicación embebida con Google Maps
- **Sin dependencias** — HTML, CSS y JavaScript vanilla; no requiere build ni framework

## Secciones

| Sección | Contenido |
|---------|-----------|
| Inicio | Nombre del negocio, imagen de entrada, CTAs |
| Nosotros | Historia, valores y fotos del local |
| Recomendados | 3 platos estrella del chef |
| Carta | Menú completo por categorías |
| Galería | Grid de imágenes del ambiente |
| Opiniones | Testimonios de clientes |
| Reservas | Dirección, teléfono, horario, formulario y mapa |

## Estructura del proyecto

```
restaurante-mi-rest-de-confianza/
├── index.html    # Estructura y contenido
├── styles.css    # Estilos y diseño responsive
├── script.js     # Interacciones (nav, tabs, formulario, animaciones)
└── README.md
```

## Requisitos

Ninguno obligatorio. Solo necesitas un navegador moderno.

Para desarrollo local, cualquiera de estas opciones:

- Abrir `index.html` directamente en el navegador
- Un servidor estático local (recomendado)

## Cómo ejecutarlo en local

### Opción 1 — Abrir directamente

Haz doble clic en `index.html` o arrástralo al navegador.

### Opción 2 — Servidor local con npx

```bash
npx serve .
```

Luego abre la URL que indique la terminal (normalmente `http://localhost:3000`).

### Opción 3 — Live Server (VS Code / Cursor)

Instala la extensión **Live Server** y usa "Open with Live Server" sobre `index.html`.

## Despliegue

Al ser un sitio estático, se puede publicar gratis en:

| Plataforma | Pasos básicos |
|------------|---------------|
| **Netlify** | Arrastra la carpeta del proyecto a [netlify.com/drop](https://app.netlify.com/drop) |
| **Vercel** | `npx vercel` desde la raíz del proyecto |
| **GitHub Pages** | Sube el repo y activa Pages en Settings → Pages (rama `main`, carpeta `/`) |

No hace falta comando de build: los archivos se sirven tal cual.

## Personalización

### Textos y datos de contacto

Edita `index.html`. Los datos ficticios actuales son:

- **Dirección:** Calle Mayor 24, 28013 Madrid
- **Teléfono:** +34 912 345 678
- **Email:** reservas@mirestdeconfianza.es
- **Horario:** Mar–Dom 13:00–16:00 · 20:00–23:30 (Lunes cerrado)

### Imágenes

Las fotos usan URLs de [Unsplash](https://unsplash.com). Para un cliente real, sustitúyelas por:

- Fotos propias del local y los platos
- Rutas locales, por ejemplo: `images/entrada.jpg`

### Colores y tipografía

Variables CSS en `styles.css` (bloque `:root`):

```css
--color-accent: #b45309;      /* Terracota — botones y acentos */
--color-bg: #faf8f5;          /* Fondo principal */
--color-bg-dark: #1c1917;     /* Secciones oscuras */
--color-gold: #ca8a04;        /* Detalles dorados */
```

Fuentes cargadas desde Google Fonts: **Cormorant Garamond** (títulos) y **Outfit** (cuerpo).

### Formulario de reservas

El formulario es una **demostración**: al enviar, muestra un mensaje de éxito sin enviar datos a ningún servidor.

Para producción, conectar con:

- [Formspree](https://formspree.io)
- [Netlify Forms](https://docs.netlify.com/forms/setup/)
- Un backend propio o servicio de reservas (CoverManager, TheFork, etc.)

La lógica está en `script.js`, función `initReservationForm()`.

### Mapa

Actualiza el `iframe` de Google Maps en la sección `#reservas` con las coordenadas reales del negocio desde [Google Maps Embed](https://www.google.com/maps).

## Tecnologías

- HTML5 semántico
- CSS3 (Grid, Flexbox, custom properties, animaciones)
- JavaScript ES6+ (Intersection Observer, eventos)
- Google Fonts
- Imágenes externas (Unsplash)
- Google Maps Embed

## Navegadores compatibles

Chrome, Firefox, Safari y Edge en sus versiones recientes. IE no está soportado.

## Licencia

Proyecto de portfolio. Las imágenes de Unsplash tienen su propia [licencia](https://unsplash.com/license). Sustituir por material propio antes de uso comercial con un cliente real.

---

Proyecto de portfolio · Web sencilla para negocio local · Diseño + despliegue orientado a paquete 400–600 €
