# Galería de Razas de Perros 🐶

Este es un proyecto simple de una **galería de fotos de razas de perros**, construida con **HTML** y **CSS**. El objetivo principal es mostrar cómo se puede crear un diseño de galería **flexible y responsivo** utilizando propiedades de CSS como **Flexbox** para la disposición de las imágenes.

### 🔗 Enlace en Vivo

¡Puedes ver la galería en funcionamiento a través de este enlace de GitHub Pages!
[https://magicdev-rc.github.io/Galer-a-de-fotos/](https://magicdev-rc.github.io/Galer-a-de-fotos/)

---

### Estructura del Proyecto 🛠️

El proyecto está organizado de la siguiente manera:

* **`index.html`**: Contiene la estructura principal de la página, incluyendo el encabezado y el contenedor de la galería con todas las imágenes.
* **`estilos.css`**: Define todos los estilos de la página, como el diseño Flexbox, los bordes y el espaciado entre las imágenes.
* **`img/`**: Una carpeta que contiene todas las imágenes utilizadas para la galería.

---

### Elementos y Propiedades Utilizadas

Se han usado diversas propiedades para crear el diseño de la galería:

* **HTML**:
    * **`<img>`**: Cada imagen incluye atributos como `src` (la ruta de la imagen), `alt` (texto alternativo) y `title` (una descripción que aparece al pasar el mouse).
    * **`<div class="gallery">`**: El contenedor principal que agrupa todas las imágenes y al que se le aplican las propiedades de Flexbox.

* **CSS**:
    * **`display: flex`**: Convierte el contenedor de la galería en un contenedor flexible, permitiendo un control preciso sobre la alineación y la distribución de los elementos.
    * **`flex-wrap: wrap`**: Permite que las imágenes se ajusten a la siguiente fila cuando no hay suficiente espacio horizontal.
    * **`justify-content: center`**: Centra las imágenes horizontalmente dentro del contenedor.
    * **`gap`**: Establece el espacio entre las imágenes, tanto en filas como en columnas.
    * **`border` y `border-radius`**: Se usan para dar un borde sólido y redondear las esquinas de cada imagen, dándole un toque más moderno al diseño.
