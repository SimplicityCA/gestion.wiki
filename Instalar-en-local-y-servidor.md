Local:
-Pull del Repo
-Copiar o crear archivos de configuración (settings.php, settings.local.php, services.yml, default.settings.php, default.services.yml) en root/sites/default y (development.services.yml) en root/sites
-Verificar localhost o ip en la configuración de la base
-Crear carpeta languages si no existe en sites/default/files y dar permisos
-Crear la base "gestion" e importar archivo

Servidor:
-Subir archivos de local al servidor
-Borrar el archivo settings.php
-Crear la base
-Entrar a la url e instalar drupal
-Exportar desde local las configuraciones en admin/config/development/configuration/full/export
-En el admin del servidor importar el tar.gz que se generó del paso anterior en admin/config/development/configuration/full/import
-Importar la base de local en el servidor.

