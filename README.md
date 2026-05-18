# NexoAdmin Dashboard

Dashboard administrativo para seguimiento de ventas, pedidos e inventario. El proyecto usa una estructura semantica en HTML5, layout principal con CSS Grid, componentes internos con Flexbox, estados interactivos y adaptacion responsive para escritorio, tablet y movil.

Repositorio sugerido: `Taller-practico-implementado-CSS3-flexbox-y-Grid`.

## Tecnologias usadas

- HTML5 semantico.
- CSS3 con Grid, Flexbox, custom properties, transiciones, pseudo-clases y media queries.
- JavaScript minimo embebido para colapsar o expandir el menu lateral.

## Componentes principales

- Barra lateral de navegacion con estado activo y tarjeta de meta mensual.
- Encabezado superior con boton de menu, buscador y perfil.
- Tarjetas KPI para ingresos, ordenes, stock critico y satisfaccion.
- Grafico de barras en CSS con descripcion ARIA.
- Tabla de pedidos recientes con etiquetas de estado.
- Footer informativo.

## Inspiracion investigada

Se revisaron referencias actuales de dashboards modernos:

- [Dribbble Admin Dashboards](https://dribbble.com/search/admin-dashboard): layouts con sidebar, tarjetas metricas y visualizacion de datos.
- [Tabler](https://tabler.io/): enfoque responsive, limpio y orientado a componentes reutilizables.
- [shadcn dashboard examples](https://shadcnexamples.com/website-analytics-admin-dashboard): combinacion de sidebar, cards, tablas y graficos en paneles administrativos modernos.

## Decisiones de diseno y accesibilidad

- El layout principal usa `grid-template-areas` para separar `sidebar`, `header`, `main` y `footer`.
- Las tarjetas, filas, navegacion y controles internos usan Flexbox para alineacion estable.
- Se evitaron secciones decorativas tipo landing page para priorizar una interfaz administrativa densa, clara y escaneable.
- El dashboard incluye roles ARIA, etiquetas visibles u ocultas para controles, `alt` en la imagen de perfil y descripciones accesibles en el grafico.
- Los estados `:hover`, `:focus-visible` y `tabindex` permiten interaccion visual y navegacion por teclado.
- La paleta mantiene contraste alto entre texto y fondos, con estados de color para distinguir datos y alertas.

## Capturas de pantalla

Las capturas se guardan en la carpeta `/evidencias`:

- Escritorio: `evidencias/desktop.png`
- Tablet: `evidencias/tablet.png`
- Movil: `evidencias/mobile.png`

## Entrega sugerida en GitHub

1. Crear un repositorio publico en GitHub.
2. Subir `index.html`, `styles.css`, `README.md` y la carpeta `evidencias`.
3. Publicar el enlace del repositorio en la plataforma de entrega.
