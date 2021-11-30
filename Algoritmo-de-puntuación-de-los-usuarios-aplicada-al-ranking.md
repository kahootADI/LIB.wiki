En el momento en que el usuario selecciona la respuesta desde su dispositivo, el tiempo restante se guarda en una variable en formato milisegundos. Este dato se enviará a la parte del servidor.

En el caso de que la respuesta seleccionada por el usuario sea la correcta, el dato del tiempo restante (milisegundos) recibido desde el dispositivo del usuario será multiplicado por un número base de puntos, en nuestro caso 3. El resultado de esta operación se guardará junto al nick del usuario y se irá actualizando el ranking en cada pregunta.

En el caso de que la respuesta no sea la correcta, el usuario no sumará ningún punto a su marcador.

Los puntos que ganen los usuarios en cada pregunta se guardaran para finalmente hacer el ranking final del concurso mediante la suma de los puntos de cada uno de los usuarios.

Usando este método de puntuación no contemplamos el empate entre usuarios, ya que los resultados, como se ha indicado anteriormente, son adquiridos y usados en las operaciones en milisegundos, lo cual nos lleva a números muy concretos.