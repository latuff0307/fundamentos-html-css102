# Blog de Gatos

Descripción
- Pequeño proyecto estático con una página HTML ([blog.html](blog.html)) y una hoja de estilos ([styles.css](styles.css)).
- Propósito: ejemplo simple de estructura HTML/CSS para un blog estático sobre gatos.

Estructura del proyecto
- [blog.html](blog.html) — página principal HTML.
- [styles.css](styles.css) — estilos CSS usados por la página.
- (posible) `Untitled.jpeg` — imagen referenciada en HTML (ver sección de problemas).

Cómo ver el proyecto
1. Abrir directamente [blog.html](blog.html) en un navegador.
2. O servir el directorio con un servidor local (recomendado para pruebas de rutas y recursos):
   - Python 3: `python -m http.server 8000`
   - Luego abrir: http://localhost:8000/blog.html

Descripción de archivos y selectores relevantes
- [blog.html](blog.html): estructura básica con <header>, <section> y varios <article>.
- [styles.css](styles.css): contiene selectores por etiqueta y por clase:
  - [`h1`](styles.css) — color azul.
  - [`header p`](styles.css) — color verde.
  - [`.titulo2`](styles.css) — color rojo.
  - [`#footer`](styles.css) — estilo del pie de página.

Problemas conocidos y correcciones recomendadas
- Etiqueta `img` malformada: el atributo `width="200"` está fuera de la etiqueta. Corregir a:
  ```html
  <img src="Untitled.jpeg" alt="imagen de un gato" width="200">