# danzo21.com

Web corporativa de Danzo 21 S.L., la empresa titular de Jabonify.
HTML + CSS estático, publicado con GitHub Pages (rama `main`, carpeta raíz) en el dominio `danzo21.com` (fichero `CNAME`).

- `index.html` — portada
- `legal.html` — aviso legal, privacidad y cookies
- `styles.css` — estilos
- `assets/` — logo, favicon e imágenes

Para publicar un cambio basta con hacer push a `main`.

## DNS (en Banahosting)

**Antes de tocar el registro A, proteger el correo** (`danzo@danzo21.com`): el MX apunta a `danzo21.com`, así que si cambia la A del dominio raíz el correo deja de llegar.

1. Crear `mail.danzo21.com` → A `75.102.58.54` (servidor actual de Banahosting).
2. Cambiar el MX a `mail.danzo21.com` (prioridad 0). Esperar a que propague y comprobar que el correo llega.
3. Cambiar `danzo21.com` → A a las IPs de GitHub Pages: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
4. `www.danzo21.com` → CNAME `alrobleslopez.github.io`.
5. En GitHub → Settings → Pages, marcar "Enforce HTTPS" cuando el certificado esté listo.
