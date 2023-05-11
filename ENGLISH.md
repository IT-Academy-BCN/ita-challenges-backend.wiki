## CHALLENGE PROJECT

### Functional introduction

The application works as follows:

1. Users can register and log in to hte app.
2. Users can do challenges in different categories, such as (colocar categorías).
3. (más opciones de la aplicación)
4. (más opciones de la aplicación)

### Microservices schema

The application uses a microservices architecture to facilate the scalability and maintenance of the system. The microservices schema used is shown below:

#### `ChallengeService`
It provides the creation and management of challenges in different categories. Some of its features include creating new challenges, updating and deleting existing challenges, managing to display challenges.

#### `UserService`
Provides the creation and management of application users. Some of its features include creating new users, updating and deleting existing user data.

#### `ScoreService`
Provides the management of user scores in the different challenges. Some of its features include recording and updating user scores, ranking users based on their challenge scores, and managing user achievements.

### E-R scheme

The Challenge microservice database uses an entity-relationship schema to represent the data structure of the system. The E-R schematic used is shown below:

![](https://user-images.githubusercontent.com/71904337/236169688-7e406a9b-6b7e-439c-ad30-172f78bccc30.JPG)

### MongoDB schema

The Challenge project uses MongoDB as a database to store the system data. The MongoDB schema used for the Challenge microservice:

![](https://user-images.githubusercontent.com/1706861/236806697-c7742ce5-68f3-45ac-b0a1-38494f3b7669.png)

### File endpoints

ChallengeServices endpoints: [endpoints.xlsx](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/11430568/endpoints.xlsx).