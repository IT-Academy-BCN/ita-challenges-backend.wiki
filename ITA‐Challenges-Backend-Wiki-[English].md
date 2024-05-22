

# ITA-Challenges Backend Wiki [English]

## Challenge Project

ITA-Challenges is an API that provides programming challenges (Challenges) for students, scoring the solutions provided and providing tracking mechanisms so that the user can check their technical improvement and knowledge evaluation. ITA-Challenges is sponsored and powered by IT Academy, and created by Java developers previously trained at IT Academy.

The complete API documentation (under development) is available at 
http://dev.ita-challenges.eurecatacademy.org:9080/swagger-ui/index.html

---

### Project Structure
In order to implement technical support to the functional requirements, the following steps were taken:

#### 1. Functional decomposition

The application should be able to:
- Maintain a repository of challenges with information that will enable the user to solve them.
- Allow users to register solutions to these challenges.
- Validate the solutions provided
- Register users and provide them with progress tracking mechanisms.



#### 2. Definition of Required Services

- **_What is a service?_**

It is the independent and deployable software component by itself that implements some useful functionality.

-**_What kind of operations does it perform?_**
 Two types of operations: commands and queries.
<br>
<br>
<p align="center">
  <img src="https://github.com/IT-Academy-BCN/ita-challenges-backend/assets/144270858/b6b1f5ad-161f-4c95-a5fb-1ba46df30c2f">
</p>

<br>
<br>


- **_¿Which architecture to use?_**

    - Microservices architecture (high level): the software is divided into specific and independent services in their functions and tasks.
    - Hexagonal architecture, implemented within each microservice.

- **_Why microservices architecture?_** Given the technical scenario of the project, there are some important advantages:
    - **Scalability**: Each microservice can scale independently so services are optimized.
    - **Decoupling**: The development, implementation and changes of each service are accelerated independently.
    - **Technological diversity**: Allows each microservice to use different technologies and tools.
    - **Resilience**: If a service fails, it allows the rest of the services to continue operating without interruption.

#### 3. Internal architecture of microservices.
  - **Hexagonal**: divides the internal logic into three main layers: domain, application and infrastructure.
    - **Domain Layer**: It is the most internal layer, containing the business logic and the domain entities. No dependencies to the outside.
    - **Application Layer**: It orchestrates the application flow and coordinates the use of the domain layer and the infrastructure layer. It communicates with the domain layer and the infrastructure layer.
    - **Infrastructure Layer**: It is the outermost layer and is responsible for all input and output operations (data persistence, communication with other systems, user interface, etc…).

- **_Spring Boot and Hexagonal Architecture_**:
    - **Controller**: primary or input adapter layer in the hexagonal architecture. It handles incoming requests and passes them to the service layer for processing.
    - **Service**: Application layer in the hexagonal architecture. It is in charge of business logic and coordinates operations between the input layer (Controller) and the output layer (Repository).
    - **Repository**: Secondary or output adapter layer in the hexagonal architecture. It is responsible for data persistence and any other system output operation.

#### 4. Definition of ITA-Challenges microservices

- **Challenge**: It supplies the information related to the challenges. The microservice will communicate with Score who will award the score.
- **User**: Allows to assign favourite challenges and new solutions.
- **Document**: Used to connect to the documentation of each of the other microservices. It implements [_Circuit Breaker Pattern_](https://microservices.io/patterns/reliability/circuit-breaker.html) for fault tolerance.
- **Auth**: Receives the authentication token from the API Gateway and communicates whether it is valid or not. The rest of the authentication-related functionalities are managed with a SSO (Single Sign On).
-**Score**: Contains the core business logic of the project: compile, execute (in a secure environment) and assign a score to the solutions submitted by users of the application.
- **API Gateway**: Provides a single entry point for the client, redirecting each request to the corresponding microservice (see http://microservices.io/patterns/apigateway.html.)

<br>
<br>

![DiagramaBackend drawio (1)](https://github.com/IT-Academy-BCN/ita-challenges-backend/assets/132256963/7c43bd14-3d79-487d-a7d0-40f0702be80d)

<br>
<br>

#### 5. Definition of Microservice Collaboration

To address this key point, it was decided to use [_ZeroMQ_](https://zguide.zeromq.org/docs/chapter1/) because of its ease of use. Its use in inter-microservice communication is critical because of its ability to provide asynchronous messaging patterns, which allows microservices to interact without the need to be constantly connected. ZeroMQ supports several transport models, including TCP, IPC and multicast, which makes it easy to set up communication between microservices regardless of their location. In addition, it provides a number of features that are essential in a microservices environment, such as fault tolerance, the ability to handle large volumes of traffic and the ability to set up complex messaging patterns, such as reply-request, publish-subscribe and push-pull.

The application implements REQ-REP messaging patterns, currently 3 servers and 3 clients are used to carry out these requests.

<br>
<br>

<p align="center">
<img src="https://github.com/IT-Academy-BCN/ita-challenges-backend/assets/132256963/de44def7-de39-4960-9500-68fbded3dd2f">
</p>

<br>
<br>

---

The API contains the following endpoints:

[endpoints.xlsx](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/14494146/endpoints.xlsx)

The input and output JSON schemas can be found at:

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


