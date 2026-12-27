# VESTIA — Tienda de ropa

Tienda de ropa funcional en un solo archivo HTML, con estilo de marketplace
(barra superior oscura, buscador central, tarjetas de producto con precio,
valoración y descuento), sin copiar la marca ni el logo de ninguna tienda.

## Cómo verla

Abre `index.html` en cualquier navegador. No necesita servidor, build ni
conexión a internet: todo el CSS y el JavaScript van dentro del archivo y las
imágenes de las prendas son ilustraciones SVG generadas por código
(sin enlaces a imágenes externas).

También se puede publicar tal cual en GitHub Pages, Netlify, Vercel o
cualquier hosting estático.

## Funciones

- **Catálogo**: 18 prendas (camisetas, sudaderas, pantalones, vestidos y
  chaquetas), cada una con su ilustración SVG, precio, precio anterior,
  porcentaje de descuento, valoración con estrellas y tallas disponibles.
- **Buscador**: busca por nombre, categoría y palabras clave mientras
  escribes, con selector de categoría integrado.
- **Filtros**:
  - Categoría (barra superior, panel lateral o buscador).
  - Talla (XS–XL).
  - Precio máximo con control deslizante.
  - Solo ofertas (−20% o más), solo favoritos y valoración 4.5★ o más.
  - Los filtros activos se muestran como etiquetas que se pueden quitar.
- **Orden**: destacados, precio de menor a mayor y viceversa, mejor
  valorados, mayor descuento y nombre A–Z.
- **Favoritos**: botón ♥ en cada prenda, contador en la cabecera y vista de
  solo favoritos.
- **Carrito** (panel lateral deslizable):
  - Añadir con la talla elegida en la tarjeta, o «Comprar ya» para abrir el
    carrito directamente.
  - Cambiar cantidades, eliminar artículos, subtotal, envío, ahorro frente
    al precio normal y total.
  - Barra de progreso hacia el envío gratis (gratis desde $35; si no, $4.99).
- **Pago (demostración)**: modal con el resumen del pedido y elección de
  forma de pago. No pide datos personales ni bancarios y no cobra nada; al
  confirmar simula el pedido, genera un número de orden y vacía el carrito.
- **Persistencia**: el carrito y los favoritos se guardan en `localStorage`
  (`vestia_cart_v1` y `vestia_favs_v1`), así que sobreviven al recargar la
  página.
- **Responsive**: en móvil los filtros se despliegan con un botón y la
  cuadrícula se adapta; el carrito ocupa casi toda la pantalla.

## Estructura

```
tienda-ropa/
├── index.html   # La tienda completa: estilos, catálogo y lógica
└── README.md    # Este archivo
```

## Personalizar

- El catálogo está en el array `PRODUCTS` del script: nombre, categoría,
  tipo de ilustración (`tee`, `hoodie`, `dress`, `pants`, etc.), precio,
  precio anterior, valoración, tallas y colores.
- El envío gratis y su coste se ajustan con `FREE_SHIPPING_FROM` y
  `SHIPPING_COST`.
- Los colores de la interfaz están en las variables CSS de `:root`.

## Notas

- Precios en USD.
- Es una tienda de demostración visual y funcional: no procesa pagos reales
  ni envía datos a ningún servidor.
