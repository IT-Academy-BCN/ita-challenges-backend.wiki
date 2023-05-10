## PROYECTO CHALLENGE

### Introducción funcional

La aplicación funciona de la siguiente manera:

1. Los usuarios pueden registrarse e iniciar sesión en la aplicación.
2. Los usuarios pueden hacer desafíos en diferentes categorías, como (colocar categorías).
3. (más opciones de la aplicación)
4. (más opciones de la aplicación)

### Esquema de microservicios OPCION A

La aplicación utiliza una arquitectura de microservicios para facilitar la escalabilidad y el mantenimiento del sistema. A continuación, se muestra el esquema de microservicios utilizado:

- `ChallengeService`: Proporciona la creación y gestión de desafíos en diferentes categorías. Algunas de sus funciones incluyen la creación de nuevos desafíos, la actualización y eliminación de desafíos existentes, la gestión para mostrar los desafíos.

- `UserService`: Proporciona la creación y gestión de los usuarios de la aplicación. Algunas de sus funciones incluyen la creación de nuevos usuarios, la actualización y eliminación de los datos de usuario existentes.

- `ScoreService`: Proporciona la gestión de las puntuaciones de los usuarios en los diferentes desafíos. Algunas de sus funciones incluyen el registro y actualización de las puntuaciones de los usuarios, la clasificación de los usuarios según sus puntuaciones en los desafíos y la gestión de los logros de los usuarios.

### Esquema de microservicios OPCION B

La aplicación utiliza una arquitectura de microservicios para facilitar la escalabilidad y el mantenimiento del sistema. A continuación, se muestra el esquema de microservicios utilizado:

#### `ChallengeService`
Proporciona la creación y gestión de desafíos en diferentes categorías. Algunas de sus funciones incluyen la creación de nuevos desafíos, la actualización y eliminación de desafíos existentes, la gestión para mostrar los desafíos.

#### `UserService`
Proporciona la creación y gestión de los usuarios de la aplicación. Algunas de sus funciones incluyen la creación de nuevos usuarios, la actualización y eliminación de los datos de usuario existentes.

#### `ScoreService`
Proporciona la gestión de las puntuaciones de los usuarios en los diferentes desafíos. Algunas de sus funciones incluyen el registro y actualización de las puntuaciones de los usuarios, la clasificación de los usuarios según sus puntuaciones en los desafíos y la gestión de los logros de los usuarios.

### Esquemas E-R

La base de datos del microservicio Challenge utiliza un esquema entidad-relación para representar la estructura de datos del sistema. A continuación, se muestra el esquema E-R utilizado:

![](https://user-images.githubusercontent.com/71904337/236169688-7e406a9b-6b7e-439c-ad30-172f78bccc30.JPG)

### Esquemas MongoDB

El proyecto Challenge utiliza MongoDB como base de datos para almacenar los datos del sistema. A continuación, se muestra el esquema de MongoDB utilizado para el microservicio Challenge:

![](https://user-images.githubusercontent.com/1706861/236806697-c7742ce5-68f3-45ac-b0a1-38494f3b7669.png)

### File endpoints (SE PUEDEN COLOCAR SOLO EN LA PÁGINA HOME O EN TODAS) ????

Endpoints de ChallengeServices: [endpoints.xlsx](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/11430568/endpoints.xlsx).

