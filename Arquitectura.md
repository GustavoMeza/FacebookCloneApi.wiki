Este repositorio pretende ser un **API** que mimetiza algunas funciones básicas de Facebook.

A grandes rasgos, la arquitectura es la siguiente:
[[https://github.com/GustavoMeza/FacebookCloneApi/blob/master/arquitectura.png]]

Es una variación del patrón **MVC**, donde:
- `ApiController` maneja la lógica del controlador
- `CollectionServices` manejan la lógica del modelo
- Se hace omisión de la Vista por ser una **API**.

La arquitectura además tiene un fuerte enfoque en el patrón **Dependency Injection**, donde:
- `ServiceProvider` hace de Injector
- `ApiController` hace de cliente
- `Services` son los servicios provistos.

Para optimizar recursos, las instancias servidas al cliente son únicas a manera de **Singleton**.

Además la relación `CollectionService` -> `CollectionManager` -> `MongoDB Driver` asemeja al de una arquitectura por capas

Cabe señalar que esta esta implementación es la recomendada por el equipo de *ASP.NET* al elaborar un `dotnet webapi`

Se tiene además **Middleware** para gestionar:
- **Routing**
- **Authentication**
- **Authorization**
- **CORS policies**

El protocolo de autenticación usado es [RFC7519](https://tools.ietf.org/html/rfc7519)

El *diagrama Entidad-Relación* de los modelos es el siguiente:
[[https://github.com/GustavoMeza/FacebookCloneApi/blob/master/diagrama-er.png]]