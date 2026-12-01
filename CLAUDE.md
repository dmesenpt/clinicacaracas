# Clínica Caracas Madrid — instrucciones del proyecto

## Regla de nombre (obligatoria)

- Siempre que se mencione la clínica, el nombre es **Clínica Caracas Madrid**.
  Nunca solo "Clínica Caracas".
- Aplica a todo lo que se escriba: respuestas en el chat, textos para la web,
  títulos y descripciones SEO, FAQ, datos estructurados, posts, anuncios, etc.
- Al editar textos existentes de la web, no se cambian menciones antiguas por
  iniciativa propia: se señalan y se pregunta antes de modificarlas.

## Sitio web

- URL: https://clinicacaracas.es (conectado por WPVibe, usuario administrador).
- WordPress con tema **Hub** y **Elementor / Elementor Pro**.
  - El texto de las páginas vive en el meta `_elementor_data`: editar con
    `content/search` + `content/edit` de WPVibe, nunca con SQL directo.
  - Tras cada cambio: `wp cache purge` (LiteSpeed + CSS de Elementor) y
    comprobar la página publicada.
- Página de inicio: ID **243128**. Hero = sección `2765cb77`
  (H1 `72f3370e`, antetítulo `4f874342`, párrafo `2d8bdd6`).
- Copias de seguridad: UpdraftPlus. SEO: Yoast SEO Premium (+ Local).
- Datos de contacto: Calle Suecia 77, Las Rosas (San Blas-Canillejas), Madrid ·
  Metro Las Rosas (L2) · Tel. 913 240 238 · WhatsApp 624 343 802.

## Estilo de los textos

- Orientados a SEO local, AEO/GEO y AI Overviews: nombre + dirección + qué se
  ofrece + llamada a la acción (pedir cita o visitar la clínica).
- En los textos de captación no se habla de precios ni de cobros.
