# Paleta cálida del tema claro

Fecha: 2026-12-04.

## Cambio y alcance

El fondo del tema claro ahora usa `#F2ECE5` y la barra lateral `#E7E0D8`. Las superficies, bordes, sombras y tonos secundarios se armonizaron con esa base; el texto secundario se oscureció para mantener contraste legible. Se conservan el acento terracota y los colores semánticos de estados. El tema oscuro no cambia.

La hoja compartida aplica en las vistas conectadas, la demo y el portal público, en escritorio y móvil. No cambia datos ni integración con el backend.

## Archivos

- `src/shared/tema.estilos.css`: variables de la paleta clara.
- `src/shared/personalizacion.marca.js`: fondos claros considerados al adaptar el tono de marca.
- `tests/personalizacion.contraste.test.js`: comprobación de contraste mínimo de 4.5:1 en los fondos claros.

## Comprobaciones

- `node --test tests/personalizacion.contraste.test.js`: 3 pruebas correctas.
- `npm run build`: correcto.
- `git diff --check`: correcto.
- Demo en tema claro revisada visualmente en escritorio (1366 × 900) y móvil (390 × 844); no se detectó desbordamiento horizontal.
- Se comprobó que el tema oscuro conserva `#15161A` de fondo y `#191A20` de barra lateral.

## Límites

La revisión visual se hizo en la demo. La hoja es compartida con la versión conectada y el portal; no se inició sesión ni se modificaron datos reales.
