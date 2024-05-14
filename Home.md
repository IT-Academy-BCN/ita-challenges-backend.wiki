<span style="color:blue"># ITA-Challenges Backend Wiki</span>

## Project Challenge

ITA-Challenges es un proyecto web de retos de programación impulsado por IT-Academy, creado a partir del trabajo de estudiantes del curso de Java y Angular que, de forma optativa, han decidido participar con el objetivo de consolidar y ampliar conocimientos aprendidos en la especialización.


Diseño Frontend disponible en:
https://www.figma.com/file/DynJHHUlOiqx3F5h9dtvAW/Projectes-IT-Academy?type=design&node-id=0%3A1&mode=design&t=eLUYDcaXfhlfdE2X-1


### Estructura del proyecto

---

#### 1. Descomposición funcional

Se basa en realizar un análisis de las funciones del sistema y los datos necesarios. Cuando tenemos este análisis hecho nos permitirá dividir la tarea principal en subtareas mas pequeñas que se puedan resolver de forma autónoma e independiente unas de otras. Lo que conseguiremos es que la interacción con otros módulos se mínima y tener un programa escalable.

A grandes rasgos, el aplicativo debe ser capaz de:
- Registrar usuarios
- Mantener un repositorio de retos
- Permitir a usuarios/as registrar soluciones a dichos retos
- Validar las soluciones aportadas

---

#### 2. Definición de Servicios necesarios
	
- ¿Qué es un servicio?
Un servicio es un componente de software independiente y desplegable por sí mismo que implementa alguna funcionalidad útil.

- ¿Qué tipo de operaciones ejecuta?
Hay dos tipos de operaciones: comandos y consultas (queries).
  
<br>
<br>

<p align="center">
  <img src="https://github.com/IT-Academy-BCN/ita-challenges-backend/assets/144270858/b6b1f5ad-161f-4c95-a5fb-1ba46df30c2f">
</p>

<br>
<br>


- Arquitectura de Microservicios: Es una arquitectura de software en la que dividimos la aplicación en diferentes servicios independientes, cada uno con una función o tarea específica de negocio.

- ¿Por qué de microservicios y no hexagonal?

     - **Escalabilidad**. Diferentes partes de tu aplicación necesitarán escalar a diferentes ritmos. Cada microservicio puede escalar de forma independiente, lo que permite un uso más eficiente de los recursos.

     - **Desacoplamiento**: Los microservicios son inherentemente desacoplados y permiten que los equipos de desarrollo trabajen en diferentes servicios de forma independiente. Esto puede acelerar el desarrollo y facilitar la implementación de nuevas características.

     - **Diversidad tecnológica**: Queremos usar diferentes tecnologías (lenguajes de programación, bases de datos, etc.) para diferentes partes de la aplicación, y los microservicios pueden facilitar esto.

     - **Resiliencia**: En una arquitectura de microservicios, si un servicio falla, los otros pueden seguir funcionando. Esto puede mejorar la resiliencia.

---

#### 3. Arquitectura interna de los microservicios.

- Arquitectura Hexagonal: divide su lógica interna en tres capas principales: dominio, aplicación e infraestructura.

     - **Capa de Dominio**: Esta es la capa más interna y contiene la lógica de negocio y las entidades del dominio. No tiene dependencias hacia el exterior.

     - **Capa de Aplicación**: Esta capa orquesta el flujo de la aplicación y coordina el uso de la capa de dominio y la capa de infraestructura. Esta capa es la que se comunica con la capa de dominio y la capa de infraestructura.

     - **Capa de Infraestructura**: Esta es la capa más externa y se encarga de todas las operaciones de entrada y salida, como la persistencia de datos, la comunicación con otros sistemas, la interfaz de usuario, etc.

- Al utilizar Spring Boot, esto se refleja de la siguiente manera:
     - **Controller**: Corresponde a la capa de adaptadores primarios o de entrada en la arquitectura hexagonal. Esta capa se encarga de manejar las solicitudes entrantes y pasarlas a la capa de servicios.
     - **Service**: Corresponde a la capa de aplicación en la arquitectura hexagonal. Esta capa se encarga de la lógica de negocio y coordina las operaciones entre la capa de entrada (Controller) y la capa de salida (Repository).
     - **Repository**: Corresponde a la capa de adaptadores secundarios o de salida en la arquitectura hexagonal. Esta capa se encarga de la persistencia de datos y cualquier otra operación de salida.

---

#### 4. Definición de los microservicios de ITA-Challenges
- **Challenge**: Este microservicio se encarga de suministrar la información relativa de los desafíos. Nos permite escoger el desafío con el que queremos interactuar. El microservicio se comunicará con Score que es quien nos otorgará la puntuación.
- **User**: Permite comunicarse con la información de los usuarios registrados, tanto la sensible (nombres, correos y contraseñas) como la relacionada con los desafíos (favoritos, soluciones dadas, puntuaciones, status del desafío). También permite asignar desafíos favoritos y soluciones nuevas.
- **Document**: Este microservicio se usa para conectarse a la documentación de cada uno de los restantes microservicios. implementa el patrón [_Circuit Breaker Pattern_](https://microservices.io/patterns/reliability/circuit-breaker.html) para tolerancia a fallos en dichas conexiones. 
- **Auth**: Este microservicio recibe el token de autenticación desde la API Gateway y nos comunica si es o no válido, lo que nos permitirá tener acceso o no a la aplicación. El resto de funcionalidades relacionadas con la autenticación se gestionan con un SSO (Single Sign On).
- **Score**: Contiene el núcleo de la lógica de negocio del proyecto: compilar, ejecutar (en un entorno seguro) y asignar una puntuación a las soluciones presentadas por usuarios/as del aplicativo. 
- **API Gateway**: Proporciona un único punto de entrada para el cliente, redirigiendo cada petición al microservicio que se corresponda (véase http://microservices.io/patterns/apigateway.html)

<br>
<br>

![DiagramaBackend](https://github.com/IT-Academy-BCN/ita-challenges-backend/assets/132256963/1ab4eec1-8395-4279-a1aa-f8acece8753f)


---
#### 5. Definición de Colaboración entre Microservicios

En nuestra aplicación, utilizamos [_ZeroMQ_](https://zguide.zeromq.org/docs/chapter1/), una biblioteca de mensajería de alto rendimiento, diseñada para ser utilizada en sistemas distribuidos. Su uso en la comunicación entre microservicios es fundamental debido a su capacidad para proporcionar patrones de mensajería asincrónica, lo que permite a los microservicios interactuar sin necesidad de estar constantemente conectados. ZeroMQ soporta varios modelos de transporte, incluyendo TCP, IPC y multicast, lo que facilita la configuración de la comunicación entre microservicios independientemente de su ubicación. Además, ZeroMQ proporciona una serie de características que son esenciales en un entorno de microservicios, como la tolerancia a fallos, la capacidad de manejar grandes volúmenes de tráfico y la posibilidad de establecer patrones de mensajería complejos, como solicitudes de respuesta, publicación-suscripción y push-pull. 

En nuestra aplicación, implementamos patrones de mensajería REQ-REP, actualmente utilizamos 3 servidores y 3 clientes para llevar a cabo estas solicitudes.

<br>
<br>

<p align="center">
  <img src="https://github.com/IT-Academy-BCN/ita-challenges-backend/assets/132256963/de44def7-de39-4960-9500-68fbded3dd2f">
</p>

<br>
<br>

---

La API contiene los siguientes endpoints:

[endpoints.xlsx](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/14494146/endpoints.xlsx)

Los schemas JSON de entrada y salida se pueden consultar en:
* [auth.validate.in.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/14095550/auth.validate.in.txt)

* [challenge.test.params.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/13296008/challenge.test.params.out.txt)

* [challenge.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/15090686/challenge.out.txt)

* [challenges.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-frontend/files/15231908/challenges.out.txt)

* [languages.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/13296011/languages.out.txt)

* [solution.challenge.in.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/13296012/solution.challenge.in.txt)

* [solution.challenge.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/13296013/solution.challenge.out.txt)

* [solution.challenges.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/13296014/solution.challenges.out.txt)

* [solution.user.in.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/14010602/solution.user.in.txt)

* [solution.user.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/13296016/solution.user.out.txt)

* [solutions.user.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/13296017/solutions.user.txt)

* [score.in.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/13306191/score.in.txt)

* [score.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/13306190/score.out.txt)

* [statistics.user.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/13949150/statistics.user.out.txt)

* [bookmark.user.in.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/14010605/bookmark.user.in.txt)

* [bookmark.user.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/14010606/bookmark.user.out.txt)

* [bookmarks.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/14507284/bookmarks.out.txt)

* [version.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/14493903/version.out.txt)
