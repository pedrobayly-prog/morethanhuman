# morethanhuman.com.mx

Página y blog de More Than Human (Health Jump, S.A. de C.V.), hechos con Jekyll y publicados con GitHub Pages.

## Publicar un artículo nuevo

Agrega un archivo en `_posts/` con el nombre `AAAA-MM-DD-titulo-en-minusculas-con-guiones.md` y este encabezado:

```
---
layout: post
title: "Título del artículo"
description: "Una o dos frases para Google y redes."
category_label: Jornada laboral   # o: Bienestar y cumplimiento, Desarrollo de líderes, Headhunting, Capacitación
cover_word: 40 horas              # palabra grande de la portada de la tarjeta
cover_color: black                # black, orange o gray
author: Lizbeth Martínez
read_time: 4
cta: "Frase del recuadro negro con el botón de WhatsApp."
---
```

Debajo va el texto en Markdown, con trato de tú, sin cifras inventadas ni nombres de clientes. El primer párrafo puede ir como `<p class="lead">…</p>`. Al hacer commit en `main`, GitHub Pages publica el artículo y lo agrega al inicio, al blog y a `blog/feed.xml`.

## Imágenes

El logo, la foto de Lizbeth y los íconos están en `assets/img/`.
