# The Backyard

Sitio web de una sola página para **The Backyard**, restaurante americano en un jardín secreto de Roma Norte, Ciudad de México.

## Contenido

- `index.html` — página completa (hero, menú destacado, galería, reseñas, ubicación y contacto).
- Tailwind CSS vía CDN, sin paso de build.
- Tipografías: Playfair Display (títulos) e Inter (cuerpo), vía Google Fonts.
- Paleta de colores y tokens de diseño "Urban Oasis" (terracota, verde jardín, mostaza, crema).

## Desarrollo local

No requiere build ni dependencias. Basta con abrir `index.html` en el navegador, o servirlo con cualquier servidor estático:

```bash
npx serve .
```

## Despliegue en Vercel

1. Entra a [vercel.com/new](https://vercel.com/new) e importa este repositorio.
2. Framework Preset: **Other** (sitio estático, sin build command).
3. Output Directory: `.` (raíz del proyecto).
4. Deploy.
