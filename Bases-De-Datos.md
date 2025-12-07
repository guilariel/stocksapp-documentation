# Bases De Datos

cada base de datos cumple un proposito distinto y salvo por UserDb todas tienen la misma estructura y registros.
Cada servicio maneja su propia copia de datos para evitar dependencias directas entre APIs.
Los datos se mantienen sincronizados mediante mensajes en RabbitMQ.

## en StocksApp, PurchaseStocks y SellStocks:
### Tablas:
- Stocks: Son las acciones que cada usuario puede comprar vender o consultar

| Columnas     | Valor de Ej      |
|:-------------|-----------------:|
| id           |        1         |
| nombre       |      Apple       |
| simbolo      |       AAPL       |
| descripcion  | Accion de Apple  |
| price_id     |        1         |

- Price: Los precios de las acciones y su fecha, tambien guarda registros de los precios

| Columnas | Valor de Ej        |
|:---------|-------------------:|
| id       | 1                  |
| date     | 2025-01-15         |
| price    | 185.32             |

- Users: Usuarios, cada uno puede acceder a las funciones de la app, gastar y añadir fondos y tienen contraseña

| Columnas | Valor de Ej         |
|:---------|--------------------:|
| id       | 1                   |
| funds    | 1500.00             |
| password | Hash de la clave    |

- Possessions: Los stocks que posee cada usuario y su cantidad

| Columnas  | Valor de Ej      |
|:-----------|-----------------:|
| owner_id   | 1               |
| stock_id   | 3               |
| amount     | 10              |

## UsersDb
Contiene una unica tabla que son los usuarios ya que de lo unico para que se le usa es para acceder registros, modificar y añadir usuarios
### Tabla:

| Columnas | Valor de Ej         |
|:---------|--------------------:|
| id       | 1                   |
| funds    | 1500.00             |
| password | Hash de la clave    |

