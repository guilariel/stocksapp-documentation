# StocksApp

StocksApp utiliza una arquitectura DDD:

## Repositorio
este hereda del repositorio generico del paquete nugget de repositorios genericos.
en este repositorio los objetos se llaman CompanyInfo y son en estructura similares a los stocks de la db pero con algunas diferencias ya que el objeto es el siguiente

### CompanyInfo

| Variables      | Valor de Ej         |
|:---------------|--------------------:|
| Description    |   stock de apple    |
| DisplaySymbol  |        AAPL         |
| Key            |       Apple         |
| type           |   Common Stock      |
| Quote          |   objeto de quote   |

las diferencias estan en que la key es el valor identificador del objeto, la introduccion de la variable type y el remplazo de price_id por quote que esta hecho de una manera distinta a los precios de las db

### Quote

Quote es un value object que guarda todos los valores de importancia de los precios de los stocks como por ejemplo:
- C: Precio actual (Current)
- H: Máximo del día (High)
- L: Mínimo del día (Low)
- O: Precio de apertura (Open)
- Pc: Precio de cierre anterior (Previous Close)
- T: Timestamp

Su estructura es la siguente

| Propiedad |        Valor Ejemplo        |
|:----------|----------------------------:|
| C         | 150.32                      |
| H         | 152.10                      |
| L         | 149.80                      |
| O         | 150.00                      |
| Pc        | 148.50                      |
| T         | 20250115                    |

pero Quote no podria funcionar sin otro value object que es money el cual es el valor de todas las variables en quote 

y su estructura es la siguente

#### Money

| Variables        | Valor de Ej         |
|:-----------------|--------------------:|
| Amount           |        1000         |
| Actual Currency  |         USD         |

esta funciona con una tabla de valores que permite que se asignen diferentes cantidades de plata dependiendo de la moneda que se este usando, por ejemplo

| Moneda           |        Valor        |
|:-----------------|--------------------:|
| USD              |          1          |
| EUR              |         1.15        |


el repositorio se puede consultar y eliminar pero para añadir se reciben datos de un fetch a finnhub para de esta manera obtener datos reales y actualizados haciendo varios fetch 1 para traer todas las acciones que coincidan por con el nombre y 1 por cada accion que se añade para obtener el precio.

## Acceso y Actualización de Base de Datos
En esta parte de este programa se accede a la base de datos usando entity framework core para hacer consultas a la base de datos y tambien actualizarlas todas simultañeamente

### Actualizacion Simultañea:
para esto se usa el nugget de ActualizeDataBaseWithRabbitMq enviando un mensaje a una cola para luego consumirlo y añadirlo a todas las db.

### Tipos de consultas:
Dependen de la entidad, pero en general incluyen:
- Get por ID
- Get All
- Get por nombre (para entidades que lo soportan)
- En el caso de Stocks: consulta por ID del precio asociado

## Hangfire

este servicio utiliza hangfire para actualizar todas las db usando rabbit cada 5m y tambien actualiza todos los datos del repositorio de companyinfo mediante un fetch a finnhub cada 5m