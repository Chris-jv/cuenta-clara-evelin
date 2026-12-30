# Cuenta clara · Evelin (PWA)

Aplicación estática para registrar sueldo, adelantos y préstamos. Incluye instalación como aplicación web y caché para funcionar sin conexión.

## Antes de migrar la información

1. Abre la versión HTML anterior en el teléfono.
2. En **Administrar → Respaldo de datos**, toca **Exportar respaldo**.
3. Guarda el archivo JSON en Descargas. Contiene los datos actuales; mantenlo privado.
4. Publica esta carpeta y abre la dirección HTTPS en Chrome.
5. En la aplicación nueva, entra a **Administrar → Respaldo de datos → Importar respaldo** y selecciona el JSON exportado.

El archivo exportado desde la versión anterior se importa aunque no tenga el campo nuevo de historial de pagos. Los pagos realizados antes de esta actualización no se pueden reconstruir con exactitud como una nómina, porque la versión anterior no guardaba el sueldo y los descuentos como un único registro. El primer pago marcado en esta versión quedará registrado con el desglose completo.

## Publicar gratis con GitHub Pages

En cuentas GitHub Free, GitHub Pages requiere un repositorio público. El sitio publicado queda disponible públicamente en Internet, así que esta carpeta contiene solo el código de la aplicación: **no subas el respaldo JSON ni datos personales al repositorio**.

1. Descomprime el ZIP.
2. En GitHub crea un repositorio llamado `cuenta-clara-evelin` y déjalo público.
3. Sube el contenido de esta carpeta al nivel raíz del repositorio. `index.html` debe quedar directamente en la raíz, junto con `manifest.webmanifest`, `service-worker.js` y `icons/`.
4. Abre **Settings → Pages**.
5. En **Build and deployment**, selecciona **Deploy from a branch**.
6. Elige la rama `main` y la carpeta `/(root)`, y pulsa **Save**.
7. Cuando GitHub publique el sitio, la dirección tendrá este formato: `https://TU-USUARIO.github.io/cuenta-clara-evelin/`.

Documentación oficial: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Instalar en Android

1. Abre la dirección HTTPS en Chrome en tu Samsung.
2. Abre el menú `⋮` y selecciona **Instalar aplicación** o **Añadir a pantalla de inicio** (el texto puede variar según la versión de Chrome).
3. Confirma. Cuenta clara aparecerá como ícono independiente.
4. Abre la app instalada y restaura el JSON del paso inicial.
5. Conéctate a Internet al menos una vez para que se descargue la versión inicial y su caché sin conexión.

## Privacidad y respaldo

- Los registros se guardan en el almacenamiento local del navegador/PWA del dispositivo. No se escriben en GitHub ni se sincronizan automáticamente con otros dispositivos.
- La dirección publicada y el código de esta app son públicos. Cualquier persona puede abrir una instancia propia, pero no verá los datos guardados en tu teléfono.
- Exporta respaldos periódicamente y guárdalos en un lugar privado. Al borrar los datos del navegador o cambiar de dispositivo, el respaldo JSON es la vía para recuperar la información.
- El reporte PNG incluye el último pago registrado (sueldo, adelantos, cuotas, total de descuentos y total pagado), además de los saldos pendientes actuales.
