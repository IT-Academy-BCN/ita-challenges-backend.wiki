👋 Welcome to the Team!
-----------------------

To begin with the onboarding, We have prepared some information and tasks for you to follow.

### 📑 Index

1. 🎯 Onboarding Objective
2. 🧩 Connect and Meet the Team
3. 💻 Set Up Your Environment
4. 🌱 Create Your First Taiga Task, Branch & PR
5. 🧭 Get Familiar with Taiga
6. 📚 Useful Resources
7. 🧾 Wiki Documentation

* * *

### 1\. 🎯 Onboarding Objective

This initial phase is essential to get settled into the project, understand both its technical and organizational structure, and start collaborating as a team.

You’ll develop both technical and soft skills:

* Effective communication & teamwork
* Time management & autonomy
* Problem-solving & adaptability
* Active participation in Agile ceremonies

⏱️ **Minimum required dedication**: 20 hours/week.

👋 You're encouraged to make the most of this phase!                
Your actual time commitment will depend on the tasks you commit to each sprint.

🚨 Keep in mind: onboarding is not only about coding — you'll also be expected to define user stories, break them into tasks, manage them, create PRs, and review your teammates’ work.

You'll be assigned a mentor (a peer in their second sprint) to support you during this process.

* * *

### 2\. 🧩 Connect and Meet the Team

👋 **Introduce yourself on Discord**

* Join the `#angular-java` channel
* Brief intro: your name, background, and role

📅 **Work Schedule**

* [ ] **Tuesdays (in-person): 10:00–14:00 (XR Room)** – _mandatory_
* [ ] **Monday, Wednesday, Thursday (remote): 10:15–14:00**

🕘 **Daily stand-up**: 10:30–10:45

📺 **Virtual classroom**: Link is pinned in the `#angular-java` Discord channel.                
Daily stand-ups and remote sessions happen there.

🚨 **Attendance Policy**

* Max 2 absences in daily meetings over the 5-week period
* Always notify your mentor in advance
* Only medical appointments are valid excuses

💥 **Grounds for removal**

* Missing all 5 mandatory in-person sessions
* More than 2 unexcused absences
* Final evaluation score < 5/10 after Sprint 2

📊 **Evaluation Criteria**

You'll be assessed on a set of criteria during each sprint:

![](https://media-protected.taiga.io/attachments/a/4/d/9/aa0ae47fbdbfdcd4856f5032c0f4a3c98eb9c0c459bba2b4ff88c7fc0146/image.png?token=aWYRIQ%3AkF0XLRKEEVxsoicDuxP13ACX6a_yPX3ysxCupvdzkmDoGpb6JxRrdA98k6NlQMHmx-rMHpZtArjuc8bn9GT7tA#_taiga-refresh=wikipage:3949430)

* * *

### 3\. 💻 Set Up Your Environment

#### 👨‍💻 If you're working on Java Backend:

1. Clone the backend repo: [https://github.com/IT-Academy-BCN/ita-challenges-backend](https://github.com/IT-Academy-BCN/ita-challenges-backend)  _(Need access? Ping your mentor)_
2. Install and configure SonarQube locally: [https://tree.taiga.io/project/luisvi-ita-challenges/wiki/sonarqube-config-guide](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/sonarqube-config-guide)

📄 Read the `README` and technical guidelines in the root of the repo.               
Skim through to understand the structure, technologies, and dependencies.

* You can skip the Consul section (not used currently).
* Focus on **APISIX** – it's important to understand its role in the architecture, but not required to run it locally during onboarding.
* You can use Postman to interact directly with microservices.
* If your sprint tasks require APISIX, refer to the guide:  [https://tree.taiga.io/project/luisvi-ita-challenges/wiki/apisix-guide](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/apisix-guide)

#### 🎨 If you're working on Angular Frontend:

1. Clone the frontend repo: [https://github.com/IT-Academy-BCN/ita-challenges-frontend](https://github.com/IT-Academy-BCN/ita-challenges-frontend) _(Need access? Ping your mentor)_
2. Install and configure SonarQube locally:  [https://tree.taiga.io/project/luisvi-ita-challenges/wiki/sonarqube-guide-for-visual-studio-code](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/sonarqube-guide-for-visual-studio-code)

📄 Read the `README` and guidelines to understand the structure and setup.

🧠 By the end of onboarding, you should be able to:

* Understand the general structure and key modules of the Angular project
* Run the project locally and fix common environment errors
* Identify shared styles, components, and architecture
* Understand how it connects to the backend through services and endpoints

* * *

### 4\. 🌱 Create Your First Taiga Task, Branch & PR

During your onboarding, you'll make your first contribution to the project — this helps you practice the real workflow used in the sprints.

✅ **What to do**:

1. Create a Taiga task to track your PR
2. Create and push a branch from `develop`
3. Move your task through the Taiga board as it progresses

📘 **Step-by-step guides:**

* General task & PR workflow:

👉 [https://tree.taiga.io/project/luisvi-ita-challenges/wiki/pr-taiga-worflow](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/pr-taiga-worflow)  _(Includes a link to your first PR guide)_

* First branch & PR walkthrough:

👉 [https://tree.taiga.io/project/luisvi-ita-challenges/wiki/create-first-branch-first-pr-onboarding](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/create-first-branch-first-pr-onboarding)

💡 **Tip**: Once you're done, explore other PRs from your teammates to understand how the project is structured.

* * *

### 5\. 🧭 Get Familiar with Taiga

Once your environment is ready and you’ve created your first PR, take time to explore how the team works in Taiga.

🎯 **Goal**:             
Understand how user stories are documented, broken into smaller tasks, and translated into atomic, reviewable PRs.

🔍 **Explore the following**:

* **Current Sprint**: Check active tasks and how they evolve through the board
* **User Stories**: Review how they're written and what product goals they cover
* **Story Breakdown**: See how teammates split stories into small technical tasks
* **Column Workflow**: Understand the lifecycle:

      Nueva → En Curso → Lista para Testear → Lista para Validar → Lista para Desplegar → Hecha → Necesita información

* **Link between Tasks & PRs**: Each technical task should ideally result in a focused PR
* **Design Integration**: If applicable, check how tasks are linked to Figma designs

💡 This analysis will help you write cleaner, more structured PRs and understand how to manage your own tasks better.

* * *

### 6\. 📚 Useful Resources

🖥️ **Development App**       

[http://dev.ita-challenges.eurecatacademy.org/ita-challenge/challenges](http://dev.ita-challenges.eurecatacademy.org/ita-challenge/challenges)

🎨 **Figma (Frontend Designs)**      

[https://www.figma.com/file/DynJHHUlOiqx3F5h9dtvAW/Projectes-IT-Academy?type=design&node-id=1-5&mode=design](https://www.figma.com/file/DynJHHUlOiqx3F5h9dtvAW/Projectes-IT-Academy?type=design&node-id=1-5&mode=design)

🗂️ **Product Backlog (Taiga)**       

[https://tree.taiga.io/project/luisvi-ita-challenges/backlog](https://tree.taiga.io/project/luisvi-ita-challenges/backlog)

🧑‍💻 **Backend Repository**   

[https://github.com/IT-Academy-BCN/ita-challenges-backend](https://github.com/IT-Academy-BCN/ita-challenges-backend)

🌐 **Frontend Repository**       

[https://github.com/IT-Academy-BCN/ita-challenges-frontend](https://github.com/IT-Academy-BCN/ita-challenges-frontend)

📖 **Pull Request (PR) Tutorials**

[https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)      

[https://docs.github.com/es/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue](https://docs.github.com/es/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue)

📘 **Scrum Guide**       

[https://www.atlassian.com/agile/scrum](https://www.atlassian.com/agile/scrum)

* * *

### 7.📚 **Wiki Documentation (Taiga)**     

#### **Global Documentation**

_🚨 **Required reading**_

**Create first branch and first PR onboarding**: Step-by-step guide to help you make your first contribution to the project.          
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/create-first-branch-first-pr-onboarding](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/create-first-branch-first-pr-onboarding) 

**PR & Taiga Worflow:** Understand how to manage tasks in Taiga and link them to Pull Requests.           
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/pr-taiga-worflow](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/pr-taiga-worflow)   

**Task Estimation:** Learn how to estimate technical tasks in terms of complexity and effort.                              
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/task-estimation](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/task-estimation) 

**Git workflow guide daily routine and post merge practices**: Best practices for daily commits, branching, and merging code.                                
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/git-workflow-guide-daily-routine-and-post-merge-practices](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/git-workflow-guide-daily-routine-and-post-merge-practices)

**Definition of Done**:Checklist of what must be completed before a task is considered done.                               
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/definition-of-done](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/definition-of-done)      

**IA guide from user story to micro taiga tasks & micro PRS:** First, learn how to break down a user story into small, clear functional tasks in Taiga and then map those tasks into well-defined, manageable pull requests.        
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/ia-guide-from-user-story-to-micro-taiga-tasks-micro-prs](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/ia-guide-from-user-story-to-micro-taiga-tasks-micro-prs)  

**Technical Guide: Split PR** : Next, understand how to split complex tasks into smaller, focused PRs to improve code readability, testing, and review.                  
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/technical-guide-split-pr](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/technical-guide-split-pr)      

**PR Review Checklist**: Finally, use this checklist to verify that each PR meets the project's quality standards before requesting a review and merging.              
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/pr-review-checklist](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/pr-review-checklist)   

**Available endpoints**: List of available backend endpoints (organized by microservice).                               
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/availabe-endpoints](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/availabe-endpoints)

**Guide how to update changelog version**: Guidelines on when and how to reflect backend changes in the changelog.                            
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/guidehow-to-update-changelog-version](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/guidehow-to-update-changelog-version) 

_**🚨 Optional reading. Nexts materials are optional and intended for those who want to deepen their understanding or have extra time.**_

Diagrams and backend logic for login, logout, and switching user roles.

**Login Workflow**                            
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/login-workflow](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/login-workflow)

**Logout Workflow**         
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/logout-workflow](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/logout-workflow)

**User role switching workflow**         
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/user-role-switching-workflow](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/user-role-switching-workflow)

* * *

#### **Backend Documentation**

**SonarQube config guide:** Required in the "Set Up Your Environment" paragraph                             
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/sonarqube-config-guide](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/sonarqube-config-guide)

_**🚨 Optional reading. Nexts materials are optional and intended for those who want to deepen their understanding or have extra time.**_

**Apisix guide**                                
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/apisix-guide](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/apisix-guide)

**JWT Security Apisix**       
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/jwt-security-apisix](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/jwt-security-apisix)

**Auth Microservice**       
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/auth-microservice](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/auth-microservice)

**Managing resources linked to challenges**       
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/managing-resources-linked-to-challenges](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/managing-resources-linked-to-challenges)

**Github actions backend deployment guide**       
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/github-actions-backend-deployment-guide](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/github-actions-backend-deployment-guide)

**JWT & Test Challenge – Local Guide – \[BACKEND\]**       
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/jwt-test-challenge-local-guide](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/jwt-test-challenge-local-guide)

**Error handling guidelines (WebFlux)**
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/backend-error-handling-guidelines-webflux](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/backend-error-handling-guidelines-webflux) 

* * *

#### **Frontend Documentation**

* **Sonarqube guide for Visual Studio Code** : Required in the "Set Up Your Environment" paragraph    
[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/sonarqube-guide-for-visual-studio-code](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/sonarqube-guide-for-visual-studio-code)