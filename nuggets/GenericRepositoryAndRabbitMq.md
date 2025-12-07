# GenericRepositoryAndRabbitMq

este nugget se divide en dos componentes principales:

## Repositorio generico

este nugget tiene un repositorio generico que funciona utilizando entidades que heredan de una interfaz llamada
IEntity que es una interfaz que solo tiene una propiedad key de type generico y gracias a esta el repositorio es capaz de usar su crud. 
el repositorio tambien puede ser hederado por otros repositorios para poder añadirle nuevas funciones a las basicas ya existentes.

## RabbitMQ

por otra parte este nugget tambien da acceso a un mecanismo integrado para trabajar con RabbitMQ.:
- enviar mensajes: El proposito de esta funcion no es solo enviar mensajes sino que tambien es el de enviar en el primer dato la tarea que se quiere realizar de esta manera luego se puede saber como usar los datos
- obtener mensajes
- leer mensajes
- crear objetos a partir de mensajes

este nugget tambien cuenta con una clase RabbitMqOptions que permite darle todos los datos nesesarios a la aplicacion para que funcione.
Para usar todas estas funciones esta aplicacion implementa una interfaz IMessajeService que luego es implementada por MessajeService y permite usar todas estas funciones con abstraccion