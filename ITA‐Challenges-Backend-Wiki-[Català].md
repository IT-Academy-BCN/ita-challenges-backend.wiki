

# ITA-Challenges Backend Wiki [Català]
## Challenge Project

ITA-Challenges es una API que subministra reptes de programació(Challenges) per a estudiants, assignant puntuació a les solucions lliurades i facilitant mecanismes de seguiment per a que l’usuari pugui comprovar la seva millora tècnica i avaluar els coneixements. ITA-Challenges està patrocinat i impulsat per la IT Academy i creat per desenvolupadors Java prèviament formats a l’entitat.
 
La documentació complerta de la API (en desenvolupament) està disponible a : http://dev.ita-challenges.eurecatacademy.org:9080/swagger-ui/index.html

---
 
### Estructura del projecte

A fi d’implementar suport tècnic als requeriments funcionals, es van seguir els següents passos:
 
#### 1. Descomposició funcional

L’aplicatiu ha de ser capaç de :
- Mantenir un repositori de reptes amb informació que capaciti a l’usuari per a resoldre’ls.
- Permetre als/les usuaris/es enregistrar solucions als reptes.
- Validar les soluciones aportades.
- Enregistrar usuaris i facilitar mecanismes de seguiment dels seu progrés.
 
#### 2. Definició de serveis necessaris

- **_¿Què és un servei?_**

Es el component de software independent i desplegable per si mateix que implementa alguna funcionalitat útil.

- **_¿Quin tipus d’operacions executa?_**

Dos tipus d’operacions: ordres i consultes (quèries).
 
<br>
<br>
 
<p align="center">
  <img src="https://github.com/IT-Academy-BCN/ita-challenges-backend/assets/144270858/b6b1f5ad-161f-4c95-a5fb-1ba46df30c2f">
</p>
 
<br>
<br>


- **_¿Quina arquitectura utilitzar?_**
    
    - Arquitectura de Microserveis (alt nivell): es divideix el software en serveis específics i independent en les seves funcions i tasques.

    - Arquitectura Hexagonal: Implementada dins de cada microservei.

- **_¿Perquè arquitectura de microserveis?_** Atès  l’escenari tècnic del projecte, s’observen diversos avantatges importants:

    - Escalabilitat: Cada microservei pot escalar de forma independent pel que s’optimitzen els serveis
    - Desacoblament: S’accelera el desenvolupament, implementació i canvis de cada servei de forma independent.
    - Diversitat tecnològica: Permet que cada micorservei faci servir tecnologies i eines diferents.
    - Resiliència: Si falla un servei permet que els altres continuïn operant sense interrupció.
 
#### 3. Arquitectura interna dels microserveis.
 
 - **Hexagonal**: divideix la lògica en tres capes principals: domini, aplicació i infraestructura.
    
 - **Capa de Domini**: És la capa més interna, inclou la lògica de negoci i les entitats de domini. Sense dependències cap a l’exterior.
 
 - **Capa d’Aplicació**: Dirigeix el flux de l’aplicació i coordina l’ús de la capa de domini i la capa d’infraestructura.
 
 - **Capa d’Infraestructura**: És la capa més externa i s’encarrega de totes les operacions d’entrada i sortida (persistència de dades, comunicació amb altres sistemes, interfície d’usuari, etc...).
 
- **_Spring Boot i Arquitectura Hexagonal_**:
 
 - **Controller**: Capa d’adaptadors primaris o d’entrada a l’arquitectura hexagonal. Es gestionen les sol.licituds entrants i les passa a la capa de serveis per al seu processament.
    
 - **Service**: Capa d’aplicació a l’arquitectura hexagonal. S’encarrega de la lògica de negoci i coordina les operacions entre la capa d’entrada (Controller) i la capa de sortida (Repository).
 
 - **Repository**: Capa d’adaptadors secundaris o de sortida a l’arquitectura hexagonal. Es responsabilitza de la persistència de dades i qualsevol operació de sortida del sistema.

#### 4. Definició dels microserveis d’ITA-Challenges
 
- **Challenge**: Subministra la informació relativa dels reptes. El microservei es comunicarà amb Score que es qui atorgarà la puntuació.
- **User**: Permet assignar reptes predilectes i solucions noves.
- **Document**: Es fa servir per conectar-se a la documentació de cadascun dels microserveis restants. Implementa [_Circuit Breaker Pattern_](https://microservices.io/patterns/reliability/circuit-breaker.html)per a la tolerància d’errors.
- **Auth**: Rep el token d’autenticació desde l’API Gateway i comunica si és vàlid o no. La resta de funcionalitats relacionades amb l’autenticitat es gestionen amb un SSO (Single Sign On).
- **Score**: Conté el nucli de la lògica de negoci del projecte: compilar, executar (en un entorn segur) i assignar una puntuació a les solucions lliurades per els/les uauaris/es de l’aplicatiu.
- **API Getaway**: Proporciona un únic punt d’entrada per al client, redirigint cada petició al microservei que correspongui (consulteu http://microservices.io/patterns/apigateway.html).
 
<br>
<br>
 
![DiagramaBackend drawio (1)](https://github.com/IT-Academy-BCN/ita-challenges-backend/assets/132256963/7c43bd14-3d79-487d-a7d0-40f0702be80d)
 
<br>
<br>
 
#### 5. Definició de Col·laboració entre Microserveis
 
Per tractar aquest punt clau, es va decidir utilitzar [ ZeroMQ ] (https://zguide.zeromq.org/docs/chapter1/)per la seva facilitat d’ús. El seu ús a la comunicació entre microserveis és fonamental degut a la seva capacitat per proporcionar patrons de missatgeria asincrònica, que permet als diferents microserveis interactuar sense necessitat d’estar constantment connectats. ZeroMQ permet diferents models de transport, incloent TCP, IPC i multicast, que facilita la configuració de la comunicació entre microserveis independentment de la seva ubicació. A més, proporciona una sèrie de característiques que son essencials en un entorn de microserveis, com la tolerància d’errors, la capacitat de dominar grans volums de tràfic i la possibilitat d’establir patrons de missatgeria complexos, com sol.licituds de resposta, publicació-subscripció i push-pull.
 
L’aplicació, implementa patrons de missatgeria REQ-REP, actualment s’utilitzen 3 servidors i 3 clients per dur a terme aquestes sol.licituds.
 
<br>
<br>
 
<p align="center">
  <img src="https://github.com/IT-Academy-BCN/ita-challenges-backend/assets/132256963/de44def7-de39-4960-9500-68fbded3dd2f">
</p>
 
<br>
<br>
 
---
 
L’API conté els següents endpoints:
 
[endpoints.xlsx](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/14494146/endpoints.xlsx)
 
Els esquemes JSON d’entrada i sortida es poden consultar a:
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
 
 
 
 
 
    
 
    
