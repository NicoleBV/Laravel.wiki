# Nombre del proyecto

El nombre por defecto del nuevo proyecto es App, para cambiarlo por otro se hace:

* En la consola ejecutar, **php artisan app::name Nombre**

# Cambiar zona horaria

* Ir a _config/app.php_ 
* Poner 'timezone' => 'Zona', (Buscar Zona [aquí](https://www.php.net/manual/es/timezones.php))
* Poner 'locate' => 'es',
* Ir a _resources/lang_ 
* Crear una carpeta llamada es
* Ir [aquí](https://github.com/caouecs/Laravel-lang) y crear los archivos para el idioma español en la carpeta es (buscarlos en src/es)