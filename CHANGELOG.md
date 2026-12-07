# Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y versionado [SemVer](https://semver.org/lang/es/).

## [1.2.3] - 2026-12-07

### Corregido

- La imagen al compartir el link cambia de nombre para que LinkedIn deje de mostrar la versión guardada en caché.

## [1.2.2] - 2026-12-07

### Cambiado

- La imagen que aparece al compartir el link ahora tiene el estilo collage del sitio.
- Los enlaces a LinkedIn usan la nueva URL del perfil.

## [1.2.1] - 2026-12-07

### Cambiado

- Las cuatro hojas de vida incluyen el link del portafolio y pesan menos.

## [1.2.0] - 2026-11-18

### Cambiado

- "Sobre mí" ahora es una biografía: quién soy, cómo aprendo y qué busco.
- Nuevo retrato en la portada; la foto del espejo pasa al sello del pie.
- En teléfonos el ticket y la foto de la portada ya no se tapan.

### Corregido

- El aviso de "email copiado" ya no deja una caja invisible en pantalla.

## [1.1.1] - 2026-11-18

### Corregido

- El nombre de la portada ya no choca con el collage en pantallas de unos 1024 px de ancho.

## [1.1.0] - 2026-11-18

### Añadido

- Sección Servicios: puntos de venta, chatbots de WhatsApp con IA, aplicaciones web y despliegue, cada uno con el proyecto que lo prueba.
- Proyecto Ronda, POS en la nube para restaurantes, con un fragmento de su pantalla de cocina.
- Capturas reales del chatbot de LH Uniformes y el recorrido de su workflow de n8n.
- Cupón de contacto que elige la hoja de vida según la vacante.
- Fotos personales y el logo de IA-Ludik.

### Cambiado

- Rediseño completo con estilo collage: fondo chocolate, acento mango, tipografías Tanker y General Sans, un panel de color por proyecto y franja en movimiento.
- Stack agrupado en acordeones que dicen en qué proyecto se usó cada tecnología.

### Eliminado

- Fuentes Space Grotesk, Inter y JetBrains Mono.

## [1.0.1] - 2026-09-27

### Cambiado

- GitHub Pages sirve el sitio como archivos estáticos sin procesarlo con Jekyll (`.nojekyll`).

## [1.0.0] - 2026-09-27

### Añadido

- Estructura HTML semántica one page con meta tags de SEO, Open Graph y favicon.
- Design tokens (color, tipografía, espaciado, movimiento) y fuentes auto-alojadas.
- Header fijo con menú hamburguesa accesible y resaltado de la sección activa.
- Secciones: Hero, Sobre mí, Habilidades, Proyectos, Formación y experiencia, Contacto y Footer.
- Proyectos como casos de estudio: Casacas Colegial, Chatbot para WhatsApp, Menú 3D, IA-Ludik y Eye System.
- Descarga de hojas de vida (Full Stack, Frontend, Backend, Automatización e IA) y botón para copiar el email.
- Microinteracciones (aparición al hacer scroll, brillo que sigue al cursor, animación de entrada) que respetan `prefers-reduced-motion`.
- README con capturas, stack, decisiones de diseño y flujo de Git.
