## PROJECTE CHALLENGE

### Introducció funcional

L'aplicació funciona de la manera següent:

1. Els usuaris poden registrar-se i iniciar sessió a l'aplicació.
2. Els usuaris poden fer desafiaments en diferents categories, com ara (colocar categorías).
3. (más opciones de la aplicación)
4. (más opciones de la aplicación)

### Esquema de microserveis

L'aplicació utilitza una arquitectura de microserveis per facilitar l'escalabilitat i el manteniment del sistema. A continuació, es mostra l'esquema de microserveis utilitzat:

#### `ChallengeService`
Proporciona la creació i gestió de desafiaments en diferents categories. Algunes de les seves funcions inclouen la creació de nous desafiaments, l'actualització i l'eliminació de desafiaments existents, la gestió per mostrar els desafiaments.

#### `UserService`
Proporciona la creació i la gestió dels usuaris de l'aplicació. Algunes de les seves funcions inclouen la creació de nous usuaris, lactualització i eliminació de les dades dusuari existents.

#### `ScoreService`
Proporciona la gestió de les puntuacions dels usuaris als diferents reptes. Algunes de les seves funcions inclouen el registre i actualització de les puntuacions dels usuaris, la classificació dels usuaris segons les puntuacions en els desafiaments i la gestió dels èxits dels usuaris.

### Esquema E-R

La base de dades del microservei Challenge utilitza un esquema entitat-relació per representar l'estructura de dades del sistema. A continuació, es mostra l'esquema E-R de MongoDB utilitzat per el microservei Challenge:

![](https://user-images.githubusercontent.com/71904337/236169688-7e406a9b-6b7e-439c-ad30-172f78bccc30.JPG)

### Esquema MongoDB

El projecte Challenge utilitza MongoDB com a base de dades per emmagatzemar les dades del sistema. A continuació, es mostra l'esquema de MongoDB utilitzat:

![](https://user-images.githubusercontent.com/1706861/236806697-c7742ce5-68f3-45ac-b0a1-38494f3b7669.png)

### File endpoints

Endpoints de ChallengeServices: [endpoints.xlsx](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/11430568/endpoints.xlsx).
