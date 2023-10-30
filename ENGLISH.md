## CHALLENGE PROJECT

### Functional introduction

The application works as follows:

1. Users can register and log in to hte app.
2. Users can do challenges in different categories, such as (colocar categorías).
3. (más opciones de la aplicación)
4. (más opciones de la aplicación)

### Microservices schema

The application uses a microservices architecture to facilate the scalability and maintenance of the system. The microservices schema used is shown below (Business Capability Pattern, see https://microservices.io/patterns/decomposition/decompose-by-business-capability.html):

![mapping_capabilities_services](https://github.com/IT-Academy-BCN/ita-challenges-backend/assets/1706861/bc459e76-af28-46ab-a4c7-cb5043c51dc1)




#### `ChallengeService`
It provides the creation and management of challenges in different categories. Some of its features include creating new challenges, updating and deleting existing challenges, managing to display challenges.

#### `UserService`
Provides the creation and management of application users. Some of its features include creating new users, updating and deleting existing user data.

#### `ScoreService`
Provides the management of user scores in the different challenges. Some of its features include recording and updating user scores, ranking users based on their challenge scores, and managing user achievements.

### Service Mesh Detail

![service_mesh](https://github.com/IT-Academy-BCN/ita-challenges-backend/assets/1706861/f9c0a064-7edb-4981-acba-f6761e46ea8d)



### MongoDB schemas

The Challenge project uses MongoDB as a database to store the system data. 

The MongoDB schema used for the **Challenge microservice** is:

![](https://user-images.githubusercontent.com/1706861/236806697-c7742ce5-68f3-45ac-b0a1-38494f3b7669.png)

The MongoDB schema used for the **User microservice** (detail) is:

![user_solution](https://github.com/IT-Academy-BCN/ita-challenges-backend/assets/1706861/2fdeb400-727d-4db7-9751-c3268699f056)


