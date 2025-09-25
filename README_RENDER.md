# Despliegue en Render.com

## Pasos
1. Sube este proyecto como un nuevo repositorio en GitHub/GitLab.
2. En Render.com crea un nuevo **Web Service** conectado al repositorio.
3. Configura:
   - Runtime: Node.js
   - Build Command: `npm install`
   - Start Command: `node server.js`
4. Base de datos:
   - Crea un servicio de PostgreSQL en Render.
   - Copia la URL de conexión en una variable de entorno `DATABASE_URL`.
   - Ejecuta el archivo `init_db.sql` en la base de datos.
5. Una vez desplegado, accede a las páginas:
   - `/historia_clinica.html`
   - `/inventario.html`
   - `/ventas.html`

Los formularios envían datos vía `fetch` al backend (`/api/...`), se limpian automáticamente tras guardar y actualizan la tabla.
