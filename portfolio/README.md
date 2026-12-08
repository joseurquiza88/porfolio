# Portafolio de Josefina Urquiza

Sitio estático (HTML, CSS y JavaScript). No necesita instalación ni paso de compilación.

## Estructura

```
portfolio/
├── index.html          (todo el sitio; el contenido se edita al final del archivo)
├── assets/
│   ├── bike-store/     1.png a 6.png
│   ├── contabilidad/   1.png
│   └── pm25/           1.png
└── README.md
```

## Qué completar

1. **Imágenes:** copiá las capturas a `assets/` con los nombres indicados. Mientras falten, el sitio muestra un recuadro violeta que dice qué archivo falta.
2. **Contacto:** en `index.html`, bloque `CONTACT`, completar `linkedin`, `email` y `cv`. Los que queden vacíos no se muestran.
3. **Contabilidad:** en `PROJECTS`, completar `result` con una cifra concreta.

## Probar en tu computadora

Abrí `index.html` con doble clic. Si querés un servidor local: `python -m http.server 8000` dentro de la carpeta y entrá a http://localhost:8000.

## Publicar en Vercel

1. Creá un repo nuevo en GitHub (por ejemplo `portfolio`) y subí el contenido de esta carpeta.
2. En vercel.com, iniciá sesión con GitHub y elegí **Add New > Project**.
3. Importá el repo `portfolio`.
4. En la configuración dejá **Framework Preset: Other**, sin Build Command y sin Output Directory.
5. Elegí **Deploy**. Vercel te da una URL; cada `git push` la actualiza.
