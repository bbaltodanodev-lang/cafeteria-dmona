# Cafetería D'Mona

Sitio web de una cafetería de Cartago, Costa Rica, frente a la Basílica de los Ángeles. Presenta el lugar, los postres, el horario y cómo llegar, y lleva al cliente a reservar o hacer un pedido.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat)
![JavaScript sin dependencias](https://img.shields.io/badge/JavaScript-sin%20dependencias-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Licencia MIT](https://img.shields.io/badge/Licencia-MIT-2EA44F?style=flat)

![Portada del sitio de la Cafetería D'Mona](.github/portada.webp)

## Qué hace

- **Portada a pantalla completa** con acceso directo a contacto y al espacio.
- **Presentación del lugar**: historia, ambiente, torta chilena, postres y planes para cada visita.
- **Galería tipo carrusel** con avance automático, flechas, puntos, teclado y gestos táctiles.
- **Ubicación** con mapa integrado y enlaces a Waze y Google Maps.
- **Horario por día**, con el lunes marcado como cerrado.
- **Contacto directo** para reservas, consultas y pedidos para llevar.
- **Menú móvil** adaptado a pantallas pequeñas.

## Decisiones técnicas

- **Cero dependencias.** HTML, CSS y JavaScript puros: no hay instalación, compilación ni paquetes que mantener.
- **Un solo archivo de JavaScript**, aislado en una función para no dejar variables globales.
- **Carrusel respetuoso**: se detiene al pasar el mouse o al recibir el foco del teclado, y espera antes de reanudar si se usa una flecha.
- **Imágenes de la galería y mapa con carga diferida.**

## Tecnologías

| Área | Detalle |
| --- | --- |
| Estructura | HTML5 semántico |
| Estilos | CSS3 con variables, Flexbox, Grid y animaciones |
| Interacción | JavaScript sin librerías |
| Tipografía | Cormorant Garamond e Inter, desde Google Fonts |

## Estructura

```text
├── index.html              Contenido completo del sitio
└── assets/
    ├── css/styles.css      Estilos y diseño adaptable
    ├── js/main.js          Encabezado, menú móvil y carrusel
    └── img/                Logo, portada y galería
```

## Ejecutar en local

Basta con abrir `index.html`. Para usar un servidor local:

```bash
git clone https://github.com/bbaltodanodev-lang/cafeteria-dmona.git
cd cafeteria-dmona
python -m http.server 8000
```

Queda en `http://localhost:8000`. Con Node.js también sirve `npx serve .`.

## Accesibilidad

- Página en español, con encabezados ordenados y navegación identificada.
- El botón del menú anuncia si está abierto o cerrado con `aria-expanded`.
- Texto alternativo en las imágenes de contenido y etiquetas en los controles del carrusel.

## Licencia

MIT. Ver [LICENSE](./LICENSE).

## Autor

**Bernal Baltodano**, ingeniero de sistemas y desarrollador full stack en Costa Rica.

[Portafolio](https://bbaltodano-portafolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/bernal-baltodano) · [GitHub](https://github.com/bbaltodanodev-lang)
