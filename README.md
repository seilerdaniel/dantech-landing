# DanTech Studio — Landing Page

Landing page promocional del servicio técnico informático **DanTech Studio**.

**Contacto:** Daniel — 11-3179-7343 (WhatsApp)

## Descripción

Sitio estático, responsive y en modo oscuro que promociona los servicios de
reparación y optimización de PC y notebooks:

- Reparación PC/Laptops
- Aceleración SSD/RAM
- Formateo Windows 10/11
- Limpieza de Virus/Malware
- Recuperación de Datos
- Mantenimiento Preventivo

Incluye un mockup en CSS del panel de monitoreo de la suite de escritorio
DanTech Studio (medidores de CPU/RAM y lista de procesos) y una sección que
destaca la suite técnica propietaria automatizada (limpieza de temporales,
SFC/DISM, restablecimiento de red, escaneo con Windows Defender y
actualizaciones con winget).

## Stack

- HTML5 semántico (estructura: `index.html`)
- CSS3 con variables de tema Dark Mode, patrón Cyber Grid y media queries
  (`styles.css`)
- JavaScript vanilla (smooth scroll y botones de WhatsApp con mensajes
  personalizados — `script.js`)
- Google Fonts: Plus Jakarta Sans + JetBrains Mono
- Cero dependencias, cero frameworks

## WhatsApp

Todos los botones de contacto usan el formato internacional correcto
(`wa.me/541131797343`) con mensajes personalizados vía `data-message`.

## Uso local

Abrir `index.html` directamente en el navegador, o servir la carpeta con
cualquier servidor estático:

```bash
npx serve .
```

## Deploy

Pensada para Vercel (o cualquier host estático): proyecto sin build step,
output directo de la carpeta raíz.