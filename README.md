# Muebles BR – Proyecto Web Completo

## Estructura de carpetas

```
muebles-br/
├── index.html          ← Web completa (8 secciones)
├── css/
│   └── styles.css      ← CSS3 con variables de marca (~500 líneas)
├── js/
│   └── main.js         ← Loader, nav, scroll reveal, formulario, tilt
├── img/
│   ├── logo.jpg        ← Logo de la empresa
│   ├── cocina1.jpg     ← Cocina gris perla con isla
│   ├── cocina2.jpg     ← Cocina gris con equipo
│   ├── cocina3.jpg     ← Cocina azul grafito en U
│   ├── cocina4.jpg     ← Cocina nogal madera
│   ├── cocina5.jpg     ← Cocina rojo lacado (ancho)
│   ├── cocina6.jpg     ← Cocina verde sage
│   ├── cocina7.jpg     ← Detalle cubierta blanca
│   ├── cocina8.jpg     ← Vista completa verde sage
│   ├── cocina9.jpg     ← Cocina blanca instalación
│   ├── cocina10.jpg    ← Cocina negro mármol
│   ├── cocina11.jpg    ← Cocina madera clara en U
│   ├── cocina12.jpg    ← Cocina gris antracita
│   ├── cocina13.jpg    ← Cocina gris con isla
│   ├── cocina14.jpg    ← Cocina rojo + negro full
│   ├── cocina15.jpg    ← Cocina madera gris en L
│   ├── cocina16.jpg    ← Cocina azul en L (v2)
│   ├── cocina17.jpg    ← Cocina rojo lateral
│   └── cocina18.jpg    ← Cocina blanca total en L
└── README.md

```

## Paleta de colores (variables CSS)

| Variable     | Valor     | Uso                         |
|--------------|-----------|-----------------------------|
| `--dark`     | `#1a1a14` | Fondo principal             |
| `--dark2`    | `#242420` | Fondo secciones alternas    |
| `--dark3`    | `#2e2e28` | Cards, inputs               |
| `--beige`    | `#c4b49a` | Acento marca (del logo)     |
| `--beige2`   | `#a89278` | Hover beige                 |
| `--cream`    | `#f0ebe0` | Texto principal             |

## Tipografías (Google Fonts)

- **Cormorant Garamond** → Títulos (elegancia editorial)
- **DM Sans** → Cuerpo / UI
- **Dancing Script** → "Home" en el logo

## Funcionalidades JS

- ✅ Loader animado con barra de progreso
- ✅ Header sticky con blur al hacer scroll
- ✅ Menú hamburger animado (mobile)
- ✅ Resaltado de link activo en la nav según sección visible
- ✅ Scroll reveal con stagger por card
- ✅ Validación de formulario en tiempo real
- ✅ Simulación de envío (hook listo para EmailJS / Formspree / backend propio)
- ✅ Tilt 3D en cards (solo desktop con mouse)
- ✅ Galería animada infinite scroll horizontal

## Despliegue

### Netlify (recomendado)
1. Comprimir la carpeta en ZIP
2. Arrastrar el ZIP en [netlify.com/drop](https://netlify.com/drop)
3. ¡Listo! URL instantánea

### Vercel
```bash
npm i -g vercel
cd muebles-br
vercel
```

### GitHub Pages
1. Subir carpeta a un repositorio público
2. Settings → Pages → Branch: main / root

## Para conectar el formulario

**Opción A – Formspree (sin backend):**
- Crear cuenta en formspree.io
- Agregar `action="https://formspree.io/f/TU_ID" method="POST"` al `<form>`
- Descomentar el código de fetch en `main.js`

**Opción B – EmailJS:**
- Crear cuenta en emailjs.com
- Configurar el template
- Reemplazar el `setTimeout` en `main.js` por la llamada a `emailjs.send()`

**Opción C – Netlify Forms:**
- Agregar atributo `netlify` al `<form>` en el HTML
- Netlify maneja el envío automáticamente

## Pendiente (personalizar)

- [ ] Agregar dirección exacta del taller en el iframe de Google Maps
- [ ] Agregar link de Instagram real
- [ ] Agregar link de Facebook real
- [ ] Agregar número de WhatsApp directo (además del link al catálogo)
- [ ] Conectar formulario de contacto a un servicio de email
- [ ] Agregar favicon.ico
- [ ] Agregar imagen OG para redes sociales (1200×630px)

---

**Muebles BR · BR Home Remodelaciones**  
📧 brhomeremodelaciones1@gmail.com  
📱 WhatsApp Catálogo: wa.me/c/67547118456939  
🕐 Lun–Sáb: 09:00 – 18:00
