En la clase Model lo que hemos hecho es envolver los métodos que cogemos de PDO y usarlos en nuestras clases que hereden de Model.

Con el método _query($variable)_ lo que hacemos es recoger una sentencia SQL y hacerle un _prepare_ de PDO

Con el método _bind($parameto,$valor)_ lo que hacemos es recoger los valores para asociarlos con un _bindValue_ de PDO, pero dentro filtramos dependiendo de que tipo de dato lo pasamos para que el ponga el el tipo de parametro autamaticamente.

Con el método _execute()_ ejecutamos nuestra sentencia preparada.

Con el método _resultSet()_ recogemos el resultado en un array de varios registros.

Con el método _single()_ recogemos el resultado en un array de un unico registro.

Con el método _rowCount()_ recogemos el valor de filas de nuestra array.

Con el método _lastInsertId()_ recogemos la ultima ID insertada en la DDBB.

Con el método _beginTransition()_ bloqueamos la base de datos y comenzamos la transacción que queramos hacer.

Con el método _endTransaction()_  nos permite terminar y ejecutar nuestra sentencia sactisfactoriamente.

Con  el método _cancelTransaction()_ nos permite cancelar lo que vayamos ha hacer en ese momento en nuestra DDBB.

Con el método _debugDumpParams()_ nos permite depurar nuestra sentencia.
