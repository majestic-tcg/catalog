# Configuración de Google Sheets para Majestic TCG

Con este método **no necesitas GitHub Tokens, ni tarjetas de crédito, ni servidores pagos**. Todo se guarda directamente en tu propia hoja de cálculo de Google.

## Pasos (3 minutos)

1. **Crea tu hoja de cálculo**
   - Entra a [Google Sheets](https://sheets.google.com) y crea una hoja nueva (ej. `Majestic TCG DB`).
   - En el menú superior, ve a **Extensiones → Apps Script**.

2. **Pega el código**
   - Borra cualquier texto que aparezca en `Código.gs`.
   - Abre el archivo `google-apps-script/Code.gs` de este ZIP, copia todo y pégalo allí.
   - *(Opcional)* Si quieres proteger tu catálogo para que nadie más pueda sobrescribirlo, cambia la línea:
     ```js
     const ADMIN_KEY = "";
     ```
     por una clave tuya, por ejemplo:
     ```js
     const ADMIN_KEY = "mi-clave-majestic";
     ```
   - Guarda con `Ctrl + S`.

3. **Publica la Web App**
   - Haz clic en **Implementar → Nueva implementación**.
   - En el engranaje (tipo), selecciona **Aplicación web**.
   - **Ejecutar como:** `Yo`
   - **Quién tiene acceso:** `Cualquier usuario`
   - Pulsa **Implementar**, autoriza el acceso con tu cuenta de Google y copia la **URL de la aplicación web** (termina en `/exec`).

4. **Conecta tu tienda**
   - Abre tu tienda → **Panel Admin → Base de Datos**.
   - Pega la URL `/exec` en **URL de Google Sheets (Apps Script)**.
   - Si definiste `ADMIN_KEY`, escríbela en **Clave de administrador**.
   - Pulsa **Guardar conexión** y luego **Publicar en Google Sheets** (eso creará automáticamente las pestañas `Productos`, `Publicaciones`, `Enlaces`, `Config` y `Usuarios` y subirá tu catálogo actual).

## Para que todos los visitantes lean desde tu Google Sheet
Abre `index.html` y `publicaciones.html` y pega tu URL `/exec` en:
- En `index.html`: `DEFAULT_DB_CONFIG.sheetsApiUrl = "TU_URL_EXEC";`
- En `publicaciones.html`: `DEFAULT_SHEETS_API_URL = "TU_URL_EXEC";`

Si dejas la URL vacía, la tienda seguirá funcionando usando los archivos JSON locales (`productos.json`, `publicaciones.json`, `config.json`, `usuarios.json`).
