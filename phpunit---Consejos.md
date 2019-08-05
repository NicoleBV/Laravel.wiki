Usar 
	Use RefreshDatabase;
Para refrescar la base de datos cada vez que se corre un test

Para identificar errores más fácil se puede usar
	$this-> withoutExceptiononHandling();


Puede omitirse el $this-> en las líneas posteriores al primer uso y encadenarse las assert a la inicial 
Puede agregarse la anotación @test en los comentarios y darle un nombre más descriptivo al método sin necesidad de especificarle el prefijo Test 

