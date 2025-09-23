# Fratelli Pazzi – Build (extraído)

Este paquete contiene los HTML con los estilos y scripts **separados** en `assets/css` y `assets/js`. 
- La estética (colores, tipografías, layout) se mantiene 1:1 respecto a los originales.
- Solo se han extraído los `<style>` y `<script>` inline a archivos externos para mejorar caché, mantenimiento y rendimiento.
- Los `<script src="...">` externos que ya tuvieses se conservan en el HTML.

## Estructura
build/
├─ index.html
├─ pedido.html
├─ puntos.html
├─ terminos-condiciones.html
├─ firebase-config.js  (si existía)
└─ assets/
   ├─ css/
   │  ├─ index.css
   │  ├─ pedido.css
   │  ├─ puntos.css
   │  └─ legal.css
   └─ js/
      ├─ index.js
      ├─ pedido.js
      └─ puntos.js

> Nota: No se incluye la carpeta `images/` porque la gestionas tú por separado.

Generado: 2025-09-23T10:43:29
