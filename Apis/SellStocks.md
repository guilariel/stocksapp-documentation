# SellStocks

SellStocks es un microservicio que utiliza arquitectura DDD y su funcionalidad es la de enviar mensajes de stocks a una cola de RabbitMQ para que sean procesados por ActualizeDataBaseWithRabbitMq y posteriormente eliminados.
Tambien tiene la funcionalidad de acceder a los datos de su db utilizando EntityFramework pero esta pensado unicamente para entornos de desarrollo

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
