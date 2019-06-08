# Rutas

Para mas información ir [aquí](https://laravel.com/docs/5.8/routing)

Las rutas se crean en la carpeta routes/web.php u otra

**Ruta por defector, retorna la vista welcome**
`Route::get('/', function () {
    return view('welcome');
});`

**Retorna un string**
`Route::get('/MiPrimerRuta', function() {
    return 'Hola Pipol Wawawa, activo 100% en la pompa';
});`

**Recibe un parametro por el url**
`Route::get('/NombreWawawa/{Nombre}', function($Nombre) {
    return 'Hola, soy el wawawa '.$Nombre;
});`

**Recibe dos parametros**
`Route::get('/NombreWawawaFull/{Nombre}/{Logro}', function($Nombre, $Logro) {
    return 'Hola, soy el wawawa '.$Nombre.'<br>He logrado : '.$Logro;
});`

**Ruta a función en controlador**
`Route::get('wawawa/{Nombre}', 'wawawaController@wawawa');`

**Ruta a Resource Controllers función index**
`Route::resource('DeterminarWawawa', 'wawawaControl');`
