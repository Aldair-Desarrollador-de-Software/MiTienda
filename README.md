# 🛍️ MiTienda

Tienda virtual de ejemplo con un diseño **inspirado en Amazon**. Incluye inicio de sesión, catálogo de productos con búsqueda y categorías, carrito de compras lateral, simulación de compra y **modo claro/oscuro**.

Es una aplicación **100 % del lado del cliente**: todo vive en un único archivo **`index.html`** con HTML, CSS y JavaScript puro. No necesita servidor, base de datos, instalación ni conexión a internet. Basta con abrirlo en el navegador.

> ⚠️ **Proyecto de demostración.** El inicio de sesión es simulado y no se procesa ningún pago real. No lo uses para almacenar datos ni cuentas reales.

---

## 📸 Capturas de pantalla

<p align="center">
  <img src="https://github.com/user-attachments/assets/4a38c9b9-2739-421d-af11-1cab23c402c3" width="850" alt="MiTienda: pantalla principal">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/2fbd54b9-4782-42ca-993d-44af3deda6e6" width="850" alt="MiTienda: catálogo de productos">
</p>

La aplicación tiene tres zonas principales:

### 1. Inicio de sesión

Es la primera pantalla. Muestra el logo **MiTienda**, el formulario de *Correo electrónico* y *Contraseña*, un recuadro con el **usuario de prueba** (con un botón **Autocompletar** para llenar los datos con un clic) y un botón para cambiar entre modo claro y oscuro. Si los datos no coinciden, aparece el mensaje *"Correo o contraseña incorrectos."*. También puedes iniciar sesión pulsando **Enter** en el campo de contraseña.

### 2. Tienda

Al entrar, se muestra:

| Elemento | Descripción |
|----------|-------------|
| **Barra superior** | Logo, **buscador**, saludo (`Hola, Cliente`) con el enlace *Cerrar sesión*, botón de tema 🌓 y botón **🛒 Carrito** con un contador de artículos. |
| **Barra de categorías** | *Todos, Electrónica, Computación, Moda, Hogar, Libros y Videojuegos*. La categoría activa se resalta en color dorado. |
| **Banner** | *"Ofertas del Viernes Negro"* con un degradado oscuro a dorado. |
| **Cuadrícula de productos** | 12 tarjetas (4 por fila en pantallas grandes, 2 en tablet y 1 en móvil). Cada una muestra un ícono, el nombre, las **estrellas** con la calificación y el número de reseñas, el **precio**, la etiqueta *✓ Envío gratis* y los botones **Agregar al carrito** y **Comprar ahora**. |

Cuando no hay coincidencias con la búsqueda, se muestra *"Sin resultados."*.

### 3. Carrito de compras

Un **panel lateral** que se desliza desde la derecha al pulsar **🛒 Carrito** o **Comprar ahora**. Lista cada producto con su precio y los botones **−** y **+** para cambiar la cantidad (al llegar a 0 se elimina), y muestra el **total** actualizado al instante. Se cierra con la **✕** o haciendo clic fuera del panel. El botón **Proceder al pago** simula la compra: vacía el carrito y muestra el mensaje *"¡Compra realizada con éxito! 🎉"*.

---

## ✨ Características

- 🔐 **Inicio de sesión simulado** con validación de correo y contraseña; la sesión se mantiene al recargar la página y se cierra con *Cerrar sesión*.
- 🔎 **Búsqueda en tiempo real** por nombre de producto.
- 🗂️ **Filtro por categorías** (se genera automáticamente a partir de los productos).
- 🛒 **Carrito** con cantidades, total y contador en la barra superior.
- ⚡ **Comprar ahora:** agrega el producto y abre el carrito de inmediato.
- 🔔 **Notificación flotante** *"Agregado al carrito ✓"* al añadir un producto.
- 🌗 **Modo claro y oscuro:** respeta el tema del dispositivo y recuerda tu elección.
- 📱 **Diseño responsivo** y compatible con pantallas con *notch*.
- 💵 **Precios en pesos** con formato `es-MX`.
- 🪶 **Un solo archivo** y sin dependencias externas.

---

## 🛒 Catálogo incluido

| Producto | Categoría | Precio |
|----------|-----------|-------:|
| 🎧 Audífonos inalámbricos con cancelación de ruido | Electrónica | $1,299 |
| ⌚ Smartwatch deportivo resistente al agua | Electrónica | $1,899 |
| 💻 Laptop 15.6 pulgadas 16GB RAM 512GB SSD | Computación | $12,499 |
| 📷 Cámara digital 4K con trípode | Electrónica | $5,990 |
| 👟 Tenis deportivos ligeros para correr | Moda | $899 |
| 🎒 Mochila antirrobo con puerto USB | Moda | $459 |
| ☕ Cafetera automática 12 tazas | Hogar | $749 |
| 📚 Libro best seller: hábitos atómicos | Libros | $299 |
| 🎮 Consola de videojuegos con 2 controles | Videojuegos | $8,999 |
| 🔊 Bocina Bluetooth portátil | Electrónica | $649 |
| 💡 Lámpara LED de escritorio regulable | Hogar | $329 |
| 📱 Teléfono inteligente 128GB | Electrónica | $6,499 |

---

## 🧰 Tecnologías

| Tecnología | Uso |
|------------|-----|
| HTML5 | Estructura de la página |
| CSS3 | Estilos propios con variables, Flexbox y *media queries* (incluye un subconjunto de clases compatibles con Bootstrap 5) |
| JavaScript (ES6+) | Lógica de sesión, catálogo, búsqueda y carrito |
| `localStorage` / `sessionStorage` | Guardar el tema elegido y la sesión iniciada |

---

## 📁 Estructura del proyecto

```
MiTienda/
├── README.md
├── mitienda.zip          # Copia comprimida del proyecto
└── mitienda/
    ├── index.html        # Toda la aplicación (HTML + CSS + JavaScript)
    └── LEEME.txt         # Guía rápida
```

---

## ▶️ Cómo ejecutarlo

1. Descarga o clona el repositorio:
   ```bash
   git clone https://github.com/Aldair-Desarrollador-de-Software/MiTienda.git
   ```
2. Abre la carpeta `mitienda` y haz **doble clic en `index.html`** para verlo en tu navegador.
3. Inicia sesión con el usuario de prueba.

### 🔑 Usuario de prueba

| Campo | Valor |
|-------|-------|
| Correo | `cliente@mitienda.com` |
| Contraseña | `Tienda2026` |

(También aparece en la propia pantalla de inicio de sesión, con un botón para autocompletar.)

> No hace falta instalar Bootstrap: el archivo ya incluye los estilos necesarios. Si prefieres usar el Bootstrap oficial, agrega esta línea dentro del `<head>` de `index.html`:
> ```html
> <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
> ```

---

## 🛠️ Personalización

Todo está en `index.html`:

| Qué quieres cambiar | Dónde |
|---------------------|-------|
| Usuario y contraseña de prueba | Constante `USER` al inicio del `<script>` |
| Productos | Arreglo `P` (id, nombre `n`, emoji `e`, categoría `c`, precio `p`, estrellas `s`, reseñas `r` y color de fondo `bg`) |
| Colores del tema claro y oscuro | Variables CSS en `:root` y `:root[data-theme="dark"]` |
| Banner de ofertas | Elemento `<div class="hero">` |
| Nombre de la tienda | Etiquetas `.brand` y el `<title>` |

Para agregar un producto, añade un objeto al arreglo `P`:

```js
{id:13, n:"Nombre del producto", e:"🧴", c:"Hogar", p:199, s:4.5, r:120, bg:"#e0f2fe"}
```

---

## 🔐 Nota de seguridad

Como toda la lógica corre en el navegador, **las credenciales están escritas en el código** y cualquiera puede verlas. Esto es aceptable para una demostración, pero un sistema real necesitaría un **servidor** que valide los usuarios, guarde las contraseñas con hash y procese los pagos mediante una pasarela segura.

---

## 🚀 Ideas para mejorar

- Conectar con un **backend** (Node.js, PHP, etc.) y una base de datos real.
- Registro de usuarios y recuperación de contraseña.
- **Guardar el carrito** para que no se pierda al recargar (hoy se vacía).
- Página de detalle de producto con imágenes reales.
- Filtros por precio y ordenamiento.
- Lista de deseos y reseñas.
- Pasarela de pago real y generación de pedidos.

---

## 📄 Licencia

Proyecto con fines educativos. El diseño es un homenaje a las tiendas en línea y **no está afiliado a Amazon**. Agrega aquí la licencia de tu preferencia (por ejemplo, MIT).
