# UserLogin

UserLogin es un servicio cuyas funciones son las siguientes:
- Acceder mediante EntityFramework a su db (UsersDb) y acceder a sus datos
- Crear nuevos usuarios con una contraseña hasehada enviando mensajes a RabbitMQ
- añadir fondos a un usuario enviando mensajes a rabbitMQ
- permite un login de usuario que genera un toque jwt que luego se consume en el front para verificar le login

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
- JWT (System.IdentityModel.Tokens.Jwt) para el token de autenticación