# Landing · Taller IA para creativos

Landing del taller presencial **IA para creativos** de NocodeHackers (Madrid, 11 de diciembre de 2026).

Es una web estática: HTML, CSS y JS en un solo `index.html`, sin dependencias ni paso de build.

## Estructura

```
index.html        Página completa (estilos y scripts incluidos)
og-image.jpg      Imagen para compartir en redes (1200 × 630)
favicon.svg       Favicon de NocodeHackers
assets/           Vídeos, fotos y logos
assets/logos/     Logos de Remotion y HeyGen
fonts/            KMR Waldenburg (woff2)
```

## Desplegar en Vercel

1. En Vercel: **Add New → Project** e importar este repositorio.
2. Framework Preset: **Other**. Sin Build Command ni Install Command. Output Directory: la raíz (`./`).
3. Deploy.

## Antes de publicar

- **Imagen para redes:** `og:image` y `twitter:image` apuntan a `/og-image.jpg`. Cuando el dominio esté decidido, cambiarlas por la URL absoluta (por ejemplo `https://dominio/og-image.jpg`), porque Facebook, LinkedIn y WhatsApp no aceptan rutas relativas.
- **Código de descuento:** los botones de compra llevan `?prefilled_promo_code=50AI-OFF` (10 plazas a 500 €). Cuando se agote, cambiarlo por `250OFF-AI` en todos los enlaces a Stripe.
- **Contador de plazas:** el texto «Quedan 10/10 plazas» está escrito a mano en la barra de oferta, el bloque de precio y el cierre.

## Enlaces

- Compra: Stripe (`buy.stripe.com/cNibJ39d0ashbu10Cf8Zq0J`)
- Llamada: Calendly (`calendly.com/stefano-nch/taller-presencial-de-ia-para-creativos`)
