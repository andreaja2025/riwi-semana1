# Rueda Libre 🚲 + Rueda Nocturna 🌙

Proyecto del bootcamp de Riwi. Es el sitio de **Rueda Libre**, un negocio de alquiler de bicicletas y recorridos guiados en Medellín, y la landing de su campaña **Rueda Nocturna** (recorridos en bici de noche, de jueves a sábado a las 7:30 p. m.).

- El sitio principal (v2.0) está hecho con **Bootstrap 5.3**.
- La landing de Rueda Nocturna está hecha con **Tailwind CSS 4** (CLI).
- Los dos están enlazados entre sí y usan los mismos colores y fuentes.

## Enlaces publicados

- Sitio Rueda Libre: https://andreaja2025.github.io/riwi-semana1/
- Landing Rueda Nocturna: https://andreaja2025.github.io/riwi-semana1/nocturna/
- Kit de componentes: https://andreaja2025.github.io/riwi-semana1/nocturna/componentes.html
- Prototipo con Play CDN: https://andreaja2025.github.io/riwi-semana1/nocturna/prototipo.html

## Páginas

| Página | Qué tiene |
|---|---|
| `docs/index.html` | Inicio del sitio: presentación, carrusel de promociones (con la diapositiva de Rueda Nocturna), catálogo y contacto. |
| `docs/paginas/tarifas.html` | Tarifas de alquiler y recorridos guiados. |
| `docs/paginas/reservas.html` | Formulario de reservas con validación. |
| `docs/nocturna/index.html` | Landing: inicio, rutas, cómo funciona, planes, formulario de inscripción y pie. |
| `docs/nocturna/componentes.html` | Kit: botones, card, alertas y campos. |
| `docs/nocturna/prototipo.html` | Primer prototipo con el Play CDN. |

## Tecnologías

- HTML semántico y CSS (semana 1).
- Bootstrap 5.3 con variables propias en `docs/css/styles.css` (semana 2).
- Tailwind CSS 4 con la CLI, `@theme`, modo oscuro con `dark:` y tres clases con `@apply` (semana 3).
- Fuentes Montserrat y Open Sans de Google Fonts.
- GitHub Pages para publicar.

### Cómo correr la landing

```
cd docs/nocturna
npm install
npm run dev     # mientras edito (con --watch)
npm run build   # CSS final minificado
```

## Colores de la marca

| Nombre | Código |
|---|---|
| Verde Ruta | `#1E7A4F` |
| Naranja Pedal | `#F39A2B` |
| Azul Noche | `#14213D` |
| Crema | `#FAF6EF` |
| Gris Asfalto | `#5B6470` |
| Amarillo Farol (campaña) | `#FFD166` |

## Bootstrap vs Tailwind (mi recomendación)

| Criterio | Bootstrap | Tailwind |
|---|---|---|
| Curva de aprendizaje | Más fácil al inicio, los componentes ya vienen hechos. | Toca aprender muchas clases, pero se parece a CSS normal. |
| Personalización | Hay que sobrescribir variables y clases. | Con `@theme` pongo mis colores y fuentes y ya. |
| Tamaño final | 226 KB de CSS + 78 KB de JS. | 20 KB de CSS minificado (4 KB comprimido). |
| Casos de uso | Algo rápido que funcione, con modales y menús listos. | Diseños únicos, como esta landing. |

**Recomiendo Tailwind para Rueda Libre**: el cliente quiere un sitio que no se vea como todos, ya tenemos la marca en `@theme` y el kit listo, y pesa mucho menos (casi todos entran desde el celular). Lo que sí toca hacer aparte son cosas con JavaScript, como los modales.

## Capturas

**Sitio Rueda Libre (escritorio)**

![Sitio Rueda Libre en escritorio](docs/img/capturas/sitio-escritorio.png)

**Landing en escritorio**

![Landing Rueda Nocturna en escritorio](docs/img/capturas/landing-escritorio.png)

**Landing en celular (360 px)**

![Landing Rueda Nocturna en celular](docs/img/capturas/landing-celular.png)

**Landing en modo oscuro**

![Landing Rueda Nocturna en modo oscuro](docs/img/capturas/landing-oscuro.png)

## Aprendizajes

- Hacer primero el celular y después agregar `sm:`, `md:` y `lg:` es más fácil que arreglar el escritorio para que quepa en el celular.
- Con un kit de componentes la landing se arma rápido y todo queda igual.
- Hay que revisar el contraste en modo oscuro: el verde y el gris de la marca no se leen sobre el azul.
- Tailwind solo genera las clases que uso, por eso hay que subir `output.css` (GitHub Pages no corre la CLI).
- Las rutas relativas cambian según la carpeta (`nocturna/index.html` desde la raíz y `../index.html` desde la landing).

## Estructura

```
docs/
├── index.html
├── paginas/        (tarifas y reservas)
├── css/            (styles.css del sitio)
├── img/            (imágenes y capturas)
├── nocturna/       (landing en Tailwind)
│   ├── index.html
│   ├── componentes.html
│   ├── prototipo.html
│   └── src/        (input.css y output.css)
└── bitacora.txt
```

## Autora

Andrea Arias
