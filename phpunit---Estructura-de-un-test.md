1)	Given -> (Teniendo) -> Estado de la aplicación antes de realizar la acción que queremos comprobar
2)	When -> (Cuando) -> Realizamos la acción que queremos probar
3)	Then -> (Entonces) -> Comprobamos que los resultados obtenidos son los que esperamos

Ejemplo Hacer un test 
1)	Given -> Teniendo un usuario autentificado
2)	When -> Cuando hace un post request a status
3)	Then -> Entonces veo un nuevo estado en la base de datos

**********************************************************************************************

/** @test */
function an_authenticated_user_can_create_statuses() {

	 //	Given -> Teniendo un usuario autentificado

	$user = factory(User::class)->create();

	$this->actingAs($user); //Actuando como usuario autentificado

	//	When -> Cuando hace un post request a status

	$this->post(route(‘status.store’), [‘body’ => ‘Mi primer status’]);

/*	Then -> Entonces veo un nuevo estado en la base de datos*/

$this->assertDatabaseHas(‘statuses’, [
	‘body’ => ‘Mi primer status’
]);
 /*Verifica si los datos propuestos se encuentran en la base de datos*/

}


**********************************************************************************************
