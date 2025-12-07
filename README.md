# Brooker

 Es un conjunto de servicios que sirve para poder realizar **compras, ventas, consultas y inciar sesion** a una base de datos el proyecto sigue una arquitectura basada en microservicios donde cada API tiene su propia base de datos y se comunica a través de RabbitMQ.

## El programa se compone de 4 partes principales:
 - 4 bases de datos (1 por api)
    - StocksDb (para consultas)
    - UsersDb (para administrar usuarios y log in)
    - SellStocks (para ventas)
    - PurchaseStocks (para compras)

 - 4 apis que acceden a estas cada una corresponde a una db cuando se quiere cambiar algo en las db se manda un mensaje a rabbit mq, las apis son:
      - PurchaseStocks
      - SellStocks
      - StocksApp
      - UserLogIn

 - ActualizeDataBaseWithRabbitMQ que es una aplicacion de consola que:
      - Escucha los mensajes en una cola de rabbit
      - Los consume y actualiza las bases de datos correspondientes en consequencia
      - Permite que las APIs se mantengan ligeras y sin lógica pesada
      - hace esto cada 1m
 
 - una pag web que hace de front y accede a las apis para ejecutar todas sus funciones:
   - compras
   - ventas
   - consultas 
   - inicios de sesion

## tecnologias:
 - react + vite
 - .net 8
 - .net 9
 - postgre sql
 - rabbit mq
 - entity framework
 - axios

## para descargar:
 - https://github.com/guilariel/StocksApp
 - https://github.com/guilariel/Stocks-App-front
 - https://github.com/guilariel/ConsoleApp1

## Requisitos para ejecutar el proyecto
   - .NET SDK requerido
   - RabbitMQ instalado o Docker
   - postgreSQL
   - Variables de entorno necesarias


