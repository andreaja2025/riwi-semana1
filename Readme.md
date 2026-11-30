# Rueda Libre

Sitio web de Rueda Libre, un negocio de alquiler de bicicletas y recorridos guiados en Medellín. Lo hice en el bootcamp de Riwi.

Sitio publicado: https://andreaja2025.github.io/riwi-semana1/

## Qué hice con cada tecnología

### HTML y CSS (semana 1)
- Páginas `index.html`, `paginas/tarifas.html` y `paginas/reservas.html`.
- Estilos propios en `css/styles.css`.

### Bootstrap (semana 2)
- Pasé el sitio a Bootstrap 5.3 y lo personalicé con los colores de Rueda Libre.

### Tailwind CSS (semana 3)
- Carpeta `nocturna/`: landing de la campaña **Rueda Nocturna**.
- `nocturna/prototipo.html`: sección principal hecha con el Play CDN de Tailwind, solo con clases de utilidad y responsive con `sm:`, `md:` y `lg:`.
- Prototipo publicado: https://andreaja2025.github.io/riwi-semana1/nocturna/prototipo.html
- `nocturna/index.html`: proyecto con la CLI de Tailwind (usa `src/output.css`), sección principal y botones principal, secundario y de contorno.
- Para generar el CSS: entrar a `docs/nocturna/`, correr `npm install` y luego `npm run dev`.
- Landing publicada: https://andreaja2025.github.io/riwi-semana1/nocturna/
- `nocturna/componentes.html`: kit de componentes (botones, card, alertas y campos).
- Kit publicado: https://andreaja2025.github.io/riwi-semana1/nocturna/componentes.html
- Tema de marca con `@theme` en `src/input.css`, modo oscuro con `dark:` y tres clases de botón con `@apply`.
- Para el CSS final minificado: `npm run build`.

## Estructura

```
docs/
├── index.html
├── paginas/
├── css/
├── img/
├── nocturna/
└── bitacora.txt
```

## Autora

Andrea Arias
