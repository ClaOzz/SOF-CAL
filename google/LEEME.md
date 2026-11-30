# SOF-CAL 5.2.0 · Un solo script de Google

`Code.gs` reúne los **18 módulos y 165 funciones** del servidor del paquete SOF-CAL 5.2.0. Conserva su comportamiento y los nombres de las funciones utilizadas por la web y los activadores. Esta es una alternativa de instalación del servidor, no una versión nueva de la app.

## Archivos

- **Code.gs**: todo el código de Google Apps Script en un archivo.
- **appsscript.json**: configuración del proyecto (permisos, zona horaria y motor V8). Permanece separado del código.
- **LEEME.md**: estas instrucciones.

## Sustituir los archivos actuales

1. Abra el **mismo proyecto de Google Apps Script** que ya usa SOF-CAL. Conserve una copia de sus archivos actuales.
2. Abra el `Code.gs` de este paquete con un editor de texto y copie todo su contenido.
3. En Apps Script, reemplace todo el contenido del archivo `Code.gs` existente por el contenido unificado.
4. Retire del proyecto los **otros archivos .gs de SOF-CAL**: Administration, Agenda520, CorreoSemanal500, Correos520, Dashboard, DocumentacionLME, Documental451, Edicion45, Firmas42, Gestion42, Imagenes510, Importacion43, Liberaciones510, Notificaciones44, Pendientes44, Version500 y Version501. Todas sus funciones ya están en `Code.gs`. No deje ambas versiones en el proyecto: duplicarían declaraciones. Guarde cuando haya terminado la sustitución.
5. Mantenga **appsscript.json** como archivo separado. Si no aparece, active su visualización en la configuración del proyecto. Compare o sustituya su contenido con el JSON incluido; **no lo pegue dentro de Code.gs**.
6. Conserve las propiedades del script, el proyecto, las credenciales, los identificadores de Sheets/Drive y los activadores existentes. Solo se sustituyen los archivos de código de SOF-CAL; no se elimina la base de datos.
7. Seleccione y ejecute **actualizarSOFCAL520** con la cuenta administradora del proyecto. Autorice los permisos de Google si se solicitan.
8. En **Implementar → Gestionar implementaciones**, edite la implementación existente, seleccione **Nueva versión** y publique. Conserve la misma URL `/exec` utilizada por la app.
9. Use la web SOF-CAL **5.2.0** ya entregada. Compruebe acceso, lectura de registros y guardado con un registro de prueba. Las reglas nuevas de correo se configuran en **Ajustes → Notificaciones personalizadas**.

## Validación

Se verificaron la igualdad de los 18 módulos de origen, las 165 funciones y las ocho constantes globales, la inicialización del archivo completo y el manifiesto. También se ejecutaron pruebas simuladas de planificación y notificaciones usando el archivo unificado. No se publicaron cambios ni se enviaron correos reales desde esta preparación.
