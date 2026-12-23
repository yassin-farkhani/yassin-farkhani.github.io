# yassin-farkhani.github.io

![built with AI assistance](https://img.shields.io/badge/built%20with-AI%20assistance-a599b5)

Código fuente de mi portfolio personal, publicado con GitHub Pages.

**Web:** [yassin-farkhani.dev](https://yassin-farkhani.dev)

## Sobre la web

Portfolio con estética de terminal y píxel en el que presento quién soy, mis proyectos y las tecnologías con las que trabajo.

- HTML, CSS y JavaScript sin frameworks ni dependencias, en un único archivo.
- Cada proyecto es una carta que muestra su descripción al darle la vuelta. Las ilustraciones y los efectos se dibujan por código en un `canvas`.
- Disponible en español e inglés.
- Diseño adaptado a móvil.
- Content-Security-Policy que solo permite el script de la propia página, autorizado por su hash.
- Formulario de contacto mediante Formspree.

## Estructura

```
index.html    → la web completa (estructura, estilos y script)
fonts/        → JetBrains Mono, su licencia (OFL.txt) y YF Pixel, la fuente propia de los títulos
.well-known/  → security.txt, con los datos de contacto para avisos de seguridad
.nojekyll     → indica a GitHub Pages que sirva los archivos tal cual
CNAME         → dominio personalizado (yassin-farkhani.dev)
README.md     → este archivo
```

## Verla en local

No necesita instalación, pero hay que servirla por HTTP:

```bash
python -m http.server
```

Después, abre `http://localhost:8000` en el navegador.

Si cambias el JavaScript, recalcula el hash SHA-256 de la etiqueta `Content-Security-Policy`. Si no coincide, el navegador bloquea el script.

## Contacto

[GitHub](https://github.com/yassin-farkhani) · [LinkedIn](https://www.linkedin.com/in/yassin-farkhani/)
