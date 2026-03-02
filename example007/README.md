# example007

Landing page estática creada con Astro para promocionar el producto example007.

## 🚀 Características

- **Astro**: Framework moderno para sitios web estáticos ultra-rápidos
- **HTML5 semántico**: Estructura accesible y SEO-friendly
- **CSS moderno**: Variables CSS, Grid, Flexbox
- **100% Responsive**: Diseño adaptable a todos los dispositivos
- **Sin JavaScript del lado del cliente**: Carga ultrarrápida

## 📋 Estructura del Proyecto

```
example007/
├── src/
│   ├── components/
│   │   ├── Header.astro
│   │   ├── Hero.astro
│   │   ├── Features.astro
│   │   ├── Contact.astro
│   │   └── Footer.astro
│   └── pages/
│       └── index.astro
├── public/
├── astro.config.mjs
└── package.json
```

## 🛠️ Comandos

Todos los comandos se ejecutan desde la raíz del proyecto, en la carpeta `example007/`:

| Comando                   | Acción                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Instala las dependencias                         |
| `npm run dev`             | Inicia el servidor de desarrollo en `localhost:4321` |
| `npm run build`           | Construye el sitio para producción en `./dist/`  |
| `npm run preview`         | Previsualiza la versión de producción localmente |

## 🚀 Instalación y Desarrollo

1. Navega a la carpeta del proyecto:
```bash
cd example007
```

2. Instala las dependencias (si aún no lo has hecho):
```bash
npm install
```

3. Inicia el servidor de desarrollo:
```bash
npm run dev
```

4. Abre tu navegador en `http://localhost:4321`

## 📦 Build para Producción

Para generar los archivos estáticos listos para desplegar:

```bash
npm run build
```

Los archivos se generarán en la carpeta `dist/` y estarán optimizados para GitHub Pages.

## 🌐 Despliegue en GitHub Pages

El proyecto está configurado para desplegarse en GitHub Pages:
- `output: 'static'` en `astro.config.mjs`
- `site` y `base` configurados para el repositorio

Los archivos generados en `dist/` pueden ser desplegados directamente en GitHub Pages.

## 🎨 Secciones

- **Hero**: Presentación principal del producto con call-to-action
- **Features**: 6 características clave del producto
- **Contact**: Formulario de contacto
- **Header**: Navegación sticky
- **Footer**: Información y enlaces

## 📝 Tecnologías

- Astro 4.x
- HTML5 semántico
- CSS3 con variables personalizadas
- CSS Grid y Flexbox
- Mobile-first responsive design
