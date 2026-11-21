# Etxebizitzaren arazoa · web

Web estática (sin servidor ni base de datos) sobre la problemática de la vivienda en Donostia y España.

## Contenido de la carpeta

- `index.html`: la página (textos, diseño y código de los gráficos).
- `js/dash.js`: pequeño motor que carga los datos y dibuja los gráficos y el mapa.
- `js/d3.v7.8.5.min.js`: librería de gráficos d3 (incluida para que la web funcione sin conexión a otros servidores).
- `datos/espana.js` y `datos/donostia.js`: los datos que usa la página.
- `datos/espana.json` y `datos/donostia.json`: los mismos datos, para descargar. Dentro, el apartado `meta` contiene el código con el que se prepararon.

## Verla en tu ordenador

Haz doble clic en `index.html`. Se abre en el navegador; no hace falta conexión, salvo para cargar las tipografías (Inter y Source Serif 4, de Google Fonts). Sin conexión se usan las del sistema.

## Publicarla en internet (gratis)

### Opción 1: Netlify Drop (la más fácil)
1. Entra en https://app.netlify.com/drop y crea una cuenta gratuita.
2. Arrastra la carpeta `etxebizitza-web` entera a la página.
3. En un minuto tendrás un enlace del tipo `https://nombre-aleatorio.netlify.app`. En «Site configuration → Change site name» puedes cambiar el nombre, por ejemplo `etxebizitzarenarazoa.netlify.app`.
4. Para actualizarla, vuelve a arrastrar la carpeta en la pestaña «Deploys» del sitio.

### Opción 2: GitHub Pages
1. Crea una cuenta en https://github.com y un repositorio nuevo, por ejemplo `etxebizitza`.
2. Pulsa «Add file → Upload files» y sube todo el contenido de la carpeta (con las carpetas `js` y `datos`).
3. En «Settings → Pages», en «Branch», elige `main` y la carpeta `/ (root)`, y guarda.
4. La web estará en `https://TU-USUARIO.github.io/etxebizitza/` en uno o dos minutos.

### Opción 3: Codeberg Pages (plataforma europea sin ánimo de lucro)
1. Crea una cuenta en https://codeberg.org y un repositorio llamado `pages`.
2. Sube el contenido de la carpeta.
3. La web estará en `https://TU-USUARIO.codeberg.page/`.

### Dominio propio (opcional)
Puedes comprar un dominio (por ejemplo, un `.eus`) en un registrador y conectarlo desde la configuración de dominio de cualquiera de los tres servicios.

## Cómo hacer cambios

- **Textos:** abre `index.html` con un editor de texto (por ejemplo, el Editor de texto de Ubuntu o VS Code) y cambia las frases. Las cifras aparecen como `—` dentro de etiquetas con `data-draw="num"`: no las cambies a mano, se rellenan solas desde los datos.
- **Colores, tipografía y tamaños:** al principio de `index.html` hay un bloque `:root { ... }` con los colores del cartel (`--color-bg`, `--color-fg`, `--chart-1`…), las fuentes (`--font-anthropic-sans` y `--font-anthropic-serif`) y los tamaños (`--cds-font-size-...`). Debajo está la versión para modo oscuro. La cabecera azul usa `--poster-blue`, `--poster-cream` y `--poster-orange`.
- **Datos:** sustituye los archivos de la carpeta `datos/` por versiones nuevas con la misma estructura.

## Licencias y créditos

Datos públicos de INE, Eurostat, OCDE, Banco de España, CGPJ, Ministerio de Consumo, Gobierno Vasco, Eustat y Ayuntamiento de Donostia, reutilizados citando la fuente. Anuncios de Airbnb: Inside Airbnb (CC BY 4.0). Gráficos con d3.js (licencia ISC).
