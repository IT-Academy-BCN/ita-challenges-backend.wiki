## PROYECTO CHALLENGE

### Introducción funcional

La aplicación funciona de la siguiente manera:

1. Los usuarios pueden registrarse e iniciar sesión en la aplicación.
2. Los usuarios pueden hacer desafíos en diferentes categorías, como (colocar categorías).
3. (más opciones de la aplicación)
4. (más opciones de la aplicación)

### Esquema de microservicios 

La aplicación utiliza una arquitectura de microservicios para facilitar la escalabilidad y el mantenimiento del sistema. A continuación, se muestra el esquema de microservicios utilizado (Business Capability Pattern, see https://microservices.io/patterns/decomposition/decompose-by-business-capability.html):

![mapping_capabilities_services](https://github.com/IT-Academy-BCN/ita-challenges-backend/assets/1706861/bc459e76-af28-46ab-a4c7-cb5043c51dc1)

#### `ChallengeService`
Proporciona la creación y gestión de desafíos en diferentes categorías. Algunas de sus funciones incluyen la creación de nuevos desafíos, la actualización y eliminación de desafíos existentes, la gestión para mostrar los desafíos.

#### `UserService`
Proporciona la creación y gestión de los usuarios de la aplicación. Algunas de sus funciones incluyen la creación de nuevos usuarios, la actualización y eliminación de los datos de usuario existentes.

#### `ScoreService`
Proporciona la gestión de las puntuaciones de los usuarios en los diferentes desafíos. Algunas de sus funciones incluyen el registro y actualización de las puntuaciones de los usuarios, la clasificación de los usuarios según sus puntuaciones en los desafíos y la gestión de los logros de los usuarios.


### Service Mesh

Implementación de los servicios:


![service_mesh](https://github.com/IT-Academy-BCN/ita-challenges-backend/assets/1706861/be6304fa-5e8b-47e9-acfd-df57e1ba8ec7)




### Esquemas MongoDB

El proyecto Challenge utiliza MongoDB como base de datos para almacenar los datos del sistema. 

A continuación, se muestra el esquema de E-R de MongoDB utilizado para el microservicio Challenge:

![](https://user-images.githubusercontent.com/1706861/236806697-c7742ce5-68f3-45ac-b0a1-38494f3b7669.png)

Detalle de esquema MongoDB en micro **User**:

![user_solution](https://github.com/IT-Academy-BCN/ita-challenges-backend/assets/1706861/2fdeb400-727d-4db7-9751-c3268699f056)


