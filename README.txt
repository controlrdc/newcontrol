# BikeShop Matías — PWA
Archivos listos para subir a un hosting estático (Netlify, Vercel, Firebase Hosting o Nginx/Apache).

## Cómo publicar
1) Sube todo el contenido de este ZIP a tu hosting (raíz pública).
2) Asegúrate de que la URL sea HTTPS (requerido para instalar PWA).
3) Abre la URL desde tu celular o PC:
   - Android/Chrome o Desktop/Chrome: verás el botón **Instalar**.
   - iPhone/iPad (Safari): botón **Compartir** → **Añadir a pantalla de inicio**.
4) La app guarda datos en tu navegador (LocalStorage) y funciona offline con Service Worker.

## Estructura
- index.html → incluye React, Tailwind y la app.
- manifest.json → nombre/íconos/tema de la PWA.
- icon-192.png, icon-512.png → íconos de la app.

¿Quieres migrarla a Firebase (multi-dispositivo) o agregar recibo imprimible con tu logo? Avísame.
