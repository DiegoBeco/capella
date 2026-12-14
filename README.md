# Capella — sitio web de joyería

Sitio web multipágina para Capella, marca de joyería de plata .925. Desarrollado con HTML5, CSS3, JavaScript y Bootstrap 5.3.

## Páginas incluidas

1. `index.html` — Inicio, presentación de marca y productos destacados.
2. `catalogo.html` — Catálogo con filtros por categoría y precio, ordenamiento y acceso a detalles.
3. `producto.html` — Ficha dinámica de producto, selector de cantidad, agregar al carrito y comprar ahora.
4. `nosotros.html` — Historia, misión, visión y valores.
5. `contacto.html` — Formulario validado, canales de contacto y preguntas frecuentes.
6. `carrito.html` — Carrito persistente, edición de cantidades, eliminación de productos y solicitud de pedido por WhatsApp.

## Funcionalidades

- Navegación adaptable a móviles mediante Bootstrap.
- Catálogo dinámico con seis productos de demostración.
- Filtros por categoría y precio, orden por precio o nombre.
- Carrito persistente mediante `localStorage`, con página propia, edición de cantidades y eliminación de artículos.
- Selector de cantidad y acciones de agregar/comprar.
- Formulario con validación HTML/Bootstrap y preparación de mensaje para WhatsApp.
- FAQ con acordeón de Bootstrap.
- Tooltips y popovers de Bootstrap.
- Enlaces a Instagram, TikTok y WhatsApp.

## Cómo ejecutar

No requiere instalación ni compilación. Descarga/descomprime la carpeta y abre `index.html` en un navegador. Para desarrollo local se recomienda usar la extensión **Live Server** de Visual Studio Code.

## Publicar en GitHub Pages

1. Crea un repositorio público en GitHub, por ejemplo `capella-web`.
2. Sube el contenido de esta carpeta (no solo el ZIP) a la raíz del repositorio.
3. En GitHub entra a **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Elige la rama `main` y la carpeta `/(root)`, guarda y espera la publicación.

## Personalización pendiente antes de publicar

- Sustituir el número provisional `5210000000000` en `assets/js/app.js` y `contacto.html` por el WhatsApp real de Capella.
- Confirmar los enlaces oficiales de redes sociales.
- Revisar precios, disponibilidad, descripciones y fotografías con el inventario real.
- Conectar una pasarela de pago si se desea cobrar en línea. El botón **Comprar ahora** actualmente registra los artículos en el carrito local y dirige al contacto para confirmar el pedido; no procesa pagos.

## Estructura

```text
capella-web/
├── index.html
├── catalogo.html
├── producto.html
├── nosotros.html
├── contacto.html
├── carrito.html
├── README.md
├── .gitignore
└── assets/
    ├── css/styles.css
    └── js/app.js
```

Las imágenes, Bootstrap, Bootstrap Icons y tipografías se cargan desde CDN, por lo que el sitio necesita conexión a internet para mostrarlas correctamente.
