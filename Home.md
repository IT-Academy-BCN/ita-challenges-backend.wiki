

# ITA-Challenges Backend Wiki

## Challenge Project

ITA-Challenges es una API que suministra retos de programación (Challenges) para estudiantes, otorgando puntaje a las soluciones aportadas y facilitando mecanismos de tracking para que el usuario pueda comprobar su mejora técnica y evaluación de conocimientos. ITA-Challenges está patrocinado e impulsado por IT Academy, y creado por desarrolladores Java previamente formados en dicha entidad. 

La documentación completa de la API (en desarrollo) está disponible en http://dev.ita-challenges.eurecatacademy.org:9080/swagger-ui/index.html

---

### Estructura del proyecto

A fin de implementar soporte técnico a los requerimientos funcionales, se siguieron los siguientes pasos:

#### 1. Descomposición funcional

El aplicativo debería ser capaz de:
- Mantener un repositorio de retos con información que capacite al usuario para resolverlos.
- Permitir a usuarios/as registrar soluciones a dichos retos.
- Validar las soluciones aportadas.
- Registrar usuarios y facilitarle mecanismos de tracking de su progreso.




#### 2. Definición de Servicios necesarios
	
- **_¿Qué es un servicio?_**

Es el componente de software independiente y desplegable por sí mismo que implementa alguna funcionalidad útil.

- **_¿Qué tipo de operaciones ejecuta?_**

Dos tipos de operaciones: comandos y consultas (queries).
  
<br>
<br>

<p align="center">
  <img src="https://github.com/IT-Academy-BCN/ita-challenges-backend/assets/144270858/b6b1f5ad-161f-4c95-a5fb-1ba46df30c2f">
</p>

<br>
<br>


- **_¿Qué arquitectura utilizar?_**

     - Arquitectura de Microservicios (alto nivel): se divide el software en servicios específicos e independientes en sus funciones y tareas.
  
     - Arquitectura Hexagonal: implementada dentro de cada microservicio.

- **_¿Por qué arquitectura de microservicios?_** Dado el escenario técnico del proyecto, se observan algunas ventajas importantes:

     - **Escalabilidad**: Cada microservicio puede escalar de forma independiente por lo que se optimizan los servicios. 

     - **Desacoplamiento**: Se acelera el desarrollo, implementación y cambios de cada servicio de forma independiente. 

     - **Diversidad tecnológica**: Permite que cada microservicio utilice tecnologias y herramientas distintas.

     - **Resiliencia**: Si un servicio falla permite que el resto de servicios continuen operando sin interrupción. 


#### 3. Arquitectura interna de los microservicios
     - **_Hexagonal_**: divide la lógica interna en tres capas principales: dominio, aplicación e infraestructura.

     - **Capa de Dominio**: Es la capa más interna, contiene la lógica de negocio y las entidades del dominio. Sin dependencias hacia el exterior.

     - **Capa de Aplicación**: Orquesta el flujo de la aplicación y coordina el uso de la capa de dominio y la capa de infraestructura. Ésta se comunica con la capa de dominio y la capa de infraestructura.

     - **Capa de Infraestructura**: Es la capa más externa y se encarga de todas las operaciones de entrada y salida (persistencia de datos, comunicación con otros sistemas, interfaz de usuario, etc).

     - **_Spring Boot y Arquitectura Hexagonal_**: 

     - **Controller**: Capa de adaptadores primarios o de entrada en la arquitectura hexagonal. Se gestionan las solicitudes entrantes y las pasa a la capa de servicios para su procesamiento.

     - **Service**: Capa de aplicación en la arquitectura hexagonal. Se encarga de la lógica de negocio y coordina las operaciones entre la capa de entrada (Controller) y la capa de salida (Repository).

     - **Repository**: Capa de adaptadores secundarios o de salida en la arquitectura hexagonal. Se responsabiliza de la persistencia de datos y cualquier otra operación de salida del sistema.


#### 4. Definición de los microservicios de ITA-Challenges

- **Challenge**: Suministra la información relativa de los desafíos. El microservicio se comunicará con Score que es quien otorgará la puntuación.
- **User**: Permite asignar desafíos favoritos y soluciones nuevas.
- **Document**: Se usa para conectarse a la documentación de cada uno de los restantes microservicios. Implementa [_Circuit Breaker Pattern_].(https://microservices.io/patterns/reliability/circuit-breaker.html) para tolerancia a fallos. 
- **Auth**: Recibe el token de autenticación desde la API Gateway y comunica si es o no válido. El resto de funcionalidades relacionadas con la autenticación se gestionan con un SSO (Single Sign On).
- **Score**: Contiene el núcleo de la lógica de negocio del proyecto: compilar, ejecutar (en un entorno seguro) y asignar una puntuación a las soluciones presentadas por usuarios/as del aplicativo. 
- **API Gateway**: Proporciona un único punto de entrada para el cliente, redirigiendo cada petición al microservicio que se corresponda (véase http://microservices.io/patterns/apigateway.html).

<br>
<br>

![DiagramaBackend drawio (1)](https://github.com/IT-Academy-BCN/ita-challenges-backend/assets/132256963/7c43bd14-3d79-487d-a7d0-40f0702be80d)

<br>
<br>

#### 5. Definición de Colaboración entre Microservicios

Para abordar este punto clave, se decidió utilizar [_ZeroMQ_](https://zguide.zeromq.org/docs/chapter1/) por su facilidad de uso. Su uso en la comunicación entre microservicios es fundamental debido a su capacidad para proporcionar patrones de mensajería asincrónica, que permite a los microservicios interactuar sin necesidad de estar constantemente conectados. 
ZeroMQ soporta varios modelos de transporte, incluyendo TCP, IPC y multicast, que facilita la configuración de la comunicación entre microservicios independientemente de su ubicación. Además, proporciona una serie de características que son esenciales en un entorno de microservicios, como la tolerancia a fallos, la capacidad de manejar grandes volúmenes de tráfico y la posibilidad de establecer patrones de mensajería complejos, como solicitudes de respuesta, publicación-suscripción y push-pull. 

La aplicación, implementa patrones de mensajería REQ-REP, actualmente se utilizan 3 servidores y 3 clientes para llevar a cabo estas solicitudes.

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

Los esquemas JSON de entrada y salida se pueden consultar en:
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
