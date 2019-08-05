Comando **php artisan make:test ExampleTest**

Al momento de crear y una prueba esta debe acabar en Test

test->feature 	 Para pruebas que requieran peticiones http
test->Unit	 Para pruebas individuales a métodos específicos que no requieran peticiones http


***********************************************************
/** @test */

function it_loads_the_users_list_page(){

	$this->get(‘/usuarios’)

		->assertStatus(200)

		->assertSee(‘Usuarios’);

}

$this->get(‘/usuarios’) Petición get a una url dada
$this->assertStatus(200) Chequea si el estatus obtenido en el get anterior fue 200

***********************************************************