# Velia · Logos para desarrollo

Logo provisional elegido el 19/11/2026: isotipo «la v es el gesto» y logotipo monolínea. Está dibujado con trazos, no depende de ninguna tipografía.

## Qué archivo usar

| Uso | Archivo |
|---|---|
| Menú lateral de la web de dirección (fondo blanco) | `svg/velia-logo-color.svg` |
| Sobre azul o fondos oscuros (alta de la residencia, correos) | `svg/velia-logo-negativo.svg` |
| Impresión a una tinta, fax, sello | `svg/velia-logo-negro.svg` |
| Espacios pequeños o cuadrados (avatar, cabecera de la app en móvil) | `svg/velia-simbolo-*.svg` |
| Favicon e icono de la app | carpeta `favicon/` |
| Donde no se pueda usar SVG (correos, documentos) | carpeta `png/` (alto en píxeles en el nombre) |

Usa siempre el SVG si se puede: pesa menos y se ve nítido a cualquier tamaño.

## Colores

| Elemento | Color |
|---|---|
| Letras del logotipo | Tinta `#141413` |
| Punto de la v | Cobalto `#3B5BA9` |
| Punto de la i | Tinta `#141413` |
| Negativo | Todo blanco `#FFFFFF` |
| Una tinta | Todo `#141413` |
| Icono de la app | Fondo `#3B5BA9`, v blanca, punto `#C9D4EE` |

El azul de los botones de la app es `#0F3D95`. El cobalto del logo (`#3B5BA9`) es del logo y del icono; no se usa en botones.

## Medidas

- **Proporción del logotipo:** 394 × 160 (2,46 : 1). Fija solo el alto y deja el ancho en `auto`.
- **Alto recomendado en la web:** 28–32 px en el menú lateral; 30 px en el alta.
- **Tamaño mínimo:** 20 px de alto para el logotipo y 16 px para el símbolo.
- **Espacio libre alrededor:** como mínimo, el alto de la «e» (unos 0,5 × el alto del logotipo) por cada lado.
- No estirar, no girar, no cambiar los colores, no añadir sombras ni contornos.

## Código

### HTML (web de dirección)

```html
<img src="/images/velia-logo-color.svg" alt="Velia" height="30">
```

### Favicon e iconos (en `<head>`)

Copia el contenido de `favicon/` a la carpeta `public/` y añade:

```html
<link rel="icon" href="/favicon.ico" sizes="48x48">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<link rel="manifest" href="/site.webmanifest">
<meta name="theme-color" content="#0F3D95">
```

### Filament (paneles `direccion` y `turno`)

```php
->brandLogo(asset('images/velia-logo-color.svg'))
->darkModeBrandLogo(asset('images/velia-logo-negativo.svg'))
->brandLogoHeight('2rem')
->favicon(asset('favicon.svg'))
```

## Contenido

- `svg/`: logotipo y símbolo en color, negativo y negro; icono de app redondeado y a sangre (`maskable`, para Android).
- `png/`: logotipo a 32, 64, 128 y 256 px de alto; símbolo a 64, 128, 256 y 512 px de alto. Fondo transparente.
- `favicon/`: `favicon.ico` (16, 32 y 48 px), `favicon.svg`, PNG de 16, 32 y 48 px, `apple-touch-icon.png` (180 px), `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` y `site.webmanifest`.

## Pendiente

El logo es provisional. Falta la marca definitiva: estudio, comprobación de originalidad y registro en la OEPM y la EUIPO (clases 9, 42 y 44). Cuando cambie, se sustituyen estos archivos con los mismos nombres.
