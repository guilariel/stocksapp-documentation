# PurchaseStocks

PurchaseStocks es un microservicio que utiliza la arquitectura DDD su funcionalidad es la de enviar los datos de stocks hacia rabbitMQ para que luego sean procesados y añadidos a las db gracias a ActualizeDataBaseWithRabbitMQ.
tambien puede hacer consultas a su db pero solo debe usarse en entornos de desarrollo.

## Arquitectura interna 
- Basado en DDD: entidades, value objects, repositorios y aplicación separados.
- Usa un repositorio interno que abstrae el acceso a su DB local.
- Produce mensajes a una cola específica en RabbitMQ.
- No consume mensajes (solo produce).
- No sincroniza todas las DB, ese rol corresponde al servicio de actualización global.

## Dependencias
- .net
- Entity Framework Core
- RabbitMQ