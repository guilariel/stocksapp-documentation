# ActualizeDataBaseWithRabbitMQ

## Funcion 
Este servicio cumple la funcion de añadir o eliminar elementos de las db en base a los mensajes que llegen a una cola de RabbitMQ.

## Como funciona
El servicio utiliza EntityFramework para poder modificar las db y tiene un crud separado para cada db de manera que se pueden realizar consultas en caso de quererlo pero no es su funcion ya que lo importante de estos cruds son sus add y delete.
una vez teniendo acceso a las db el programa tiene 3 clases pricipales que se encargan de realizar el trabajo:

- AddToDBJob: funciona obtniendo todas las instancias de los cruds y dependiendo del tipo de dato que le llege ejecutara un metodo execute que añadira ese objeto a su tabla correspondiente

- DeleteFromDBJob: funciona de la misma manera que AddToDBJob solo que en vez de añadir datos los elimina

- DBJob:
   - Obtiene los mensajes de rabbitMQ usando el nugget de GenericRepositoryAndRabbitMQ

   - observa si el primer dato que llege a la cola es un add o sell y lo guarda en una variable

   - evalua si el resto de los datos que le siguen coinciden con los valores de las tablas de las db y si coinciden los datos con alguna se creara un objeto con esas caracteristicas

   - se le pasa la accion y el objeto a un metodo run que dependiendo de la accion determina si llama a AddToDBJob para añadir o DeleteFromDBJob para eliminar 


## Hangfire

Se utiliza Hangfire para ejecutar DBJob cada minuto para de esta manera actualizar las dbs constantemente.