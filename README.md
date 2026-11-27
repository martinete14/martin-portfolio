# Martín Villagra · Portfolio

Mi portfolio: quién soy, el currículum, los proyectos de DAW con capturas reales y los apuntes que fui subiendo a [`daw2`](https://github.com/martinete14/daw2).

Lo uso para la entrega de **Despliegue de Aplicaciones Web** (2.º DAW, Ilerna): se clona desde acá y la sirve nginx en un Ubuntu Server dentro de VirtualBox, en `http://localhost/portfolio/`.

![Captura del portfolio](docs/captura.jpg)

## De dónde sale

Parte de la plantilla [vCard](https://github.com/codewithsadee/vcard-personal-portfolio) de codewithsadee (licencia MIT, que se mantiene en `LICENSE`). De vCard queda la estructura (barra lateral, pestañas, filtro de proyectos y modal) y casi todo el JavaScript. Lo demás es mío:

- **La guía de estilos de `INTERFAZ/Tp2`:** navy `#12324a`, celeste `#74acdf` y sol `#f6b40e`; Lora para los títulos y Manrope para el texto, con la raya de sol debajo de cada título. Reemplazan al negro, el dorado y Poppins de la plantilla.
- **El contenido:** el perfil, la formación y la experiencia salen de mi CV. Los proyectos son los míos (La Pulpería, Lothar Courses, la Tienda de Yerbas, Lothar Hub, SuperSearch, la guía de estilos, Noche de Presentaciones, el formulario del gimnasio y ExamenTickets), con capturas sacadas de cada repo y el link a su carpeta.
- **Las secciones que cambié:** los testimonios de la plantilla pasan a ser "Notas de proyecto", con texto sacado de mis README (no hay opiniones inventadas); los logos de clientes pasan a ser "Herramientas"; el blog pasa a ser "Apuntes", con links a mis apuntes, memorias y guías de defensa.
- **El JavaScript:** la navegación usa `data-nav-link` en vez del texto del botón (así puede haber tildes), el filtro está en castellano y el formulario de contacto abre el correo con el mensaje armado, porque no hay backend.

## Sin depender de internet

Las fuentes (`assets/fonts`) y los íconos de Ionicons (`assets/vendor/ionicons`, solo los que se usan) están dentro del repo, así que nginx sirve todo desde la VM. Lo único externo es el mapa de la pestaña Contacto.

## Estructura

```
index.html
assets/
  css/style.css      la hoja de vCard, con las variables de color y letra cambiadas
  css/martin.css     mis estilos encima de la plantilla
  css/fonts.css      @font-face de Lora y Manrope
  js/script.js       el de vCard, adaptado
  images/            avatar, proyectos/, apuntes/ y notas/
  fonts/  vendor/
docs/captura.jpg
```

## Despliegue

Con la guía de despliegue (nginx con una `location` por web en `/etc/nginx/webs/`), las tres primeras líneas son:

```bash
NOMBRE=portfolio
REPO=https://github.com/martinete14/martin-portfolio.git
CARPETA=
```

El `index.html` está en la raíz y todas las rutas son relativas (`./assets/...`), así que funciona dentro de `/portfolio/` sin tocar nada.
