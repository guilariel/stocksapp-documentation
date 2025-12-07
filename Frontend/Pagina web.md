# Pagina web

## Como funciona

es un brooker que utiliza las 4 apis para hacerles fetchs mediante axios y acceder a sus funciones y no tener que ejecutar logica en el front

## Para que sirve

sirve para que el usuario pueda acceder a los servicios de las apis de manera comoda y segura 

## Estructura:

El brooker utiliza CreateContext para tener en todo momento acceso al usuario actual y sus fondos, tambien usa useNavigate para acceder a todas las partes de la aplicacion ya que se divide en secciones:

- InciateSession: sirve para inciar sesion y añadir un nuevo usuario y usa 2 componentes
    - LogIn: sirve para que el usuario inicie sesion, una vez iniciada se guarda el toquen jwt en localstorage y se guarda el nombre del usuario y sus fondos haciendo otro fetch para acceder a estos

    - AddUser: crea un nuevo usuario haciendo un fetch con axios para llamar a la api de LogIn y añadirlo

    - Ruta: "/"

- BarraSuperior: Esta en todas las partes del programa menos en IniciateSession y es la que permite que el usuario acceda al useNavigate para acceder a ciertas partes de la aplicacion, su navegacion es la siguente:

    - Inicio: "/home"
    - Acciones: "/possessions"
    - Perfil: "/"
    - Fondos: "/funds"

- Home: se compone de BarraSuperior y un componente mas que es GetAllStocks que accede a la api de StocksApp para obtener todos los stocks disponibles para la compra junto con un boton que mustra su precio y al presionarlo lleva a una parte de la pagina que permite la compra de estos stocks.
Ruta: "/home"

- PurchaseStocksUI: se compone de BarraSuperior y AddPossessionWithParameters, este ultimo recibe los parametros del stock cuyo boton de compra fue presionado recibiendo los datos del stock, ya en esta parte de la pagina el usuario puede decidir si comprar 1 o mas de este stock o si quiere irse de esta parte mediante la barra lateral.
Ruta: "/purchase".

- GetPossessionsUI: se compone de BarraSuperior y getPossessionsByUser el cual obtiene el nombre del contexto y con eso hace un fetch a StocksApp para mostrar las acciones del usuario, tambien con cada objeto hay un boton para vender todas las acciones y para hacer esto se hace un fetch a SellStocks con los datos del nombre y accion.
Ruta: "/possessions"

- FundsUI: se compone de BarraSuperior y addFunds este sirve para añadir una cantidad de fondos especificada en un input y al ejecutarlo se añade la cantidad especificada de fondos a el usuario en el contexto mediante un fetch a UserLogIn. 
Ruta: "/funds"

## Dependencias
- React
- Boostrap
- PurchaseStocks (api)
- SellStocks (api)
- StocksApp (api)
- UserLogIn (api)
