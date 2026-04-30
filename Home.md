# Bones and All - Frontend Wiki 
> Welcome the the developer documentation for the Bones and All Flutter frontend

---
## Frontend Description
Bones and All is a full stack Android mobile application built using Flutter. This app has built-in questionnaire templates to track chronic conditions. Users can also craft custom questionnaires for whatever they wish to track. The frointend communicates with a Node.js/Express backend via REST API over HTTPS. 

Backend repository: [Bones-and-All-Backend](https://github.com/Kmorris1370/Bones-and-All-Backend)

---

## Backend Description
The Bones and All backend is a REST API server built with Node.js and Express.js. It serves as the central processing layer between the Flutter frontend and the PostgreSQL database. All data storage, user authentication, business logic, and push notification scheduling are handled here.

**Live deployment:** Railway

Table of Contents

1. [Project Overview](https://github.com/Kmorris1370/Bones-and-All/wiki/Project-Outline/_edit#project-overview)
2. [Getting Started](https://github.com/Kmorris1370/Bones-and-All/wiki/Project-Outline/_edit#getting-started)
3. [Project Structure](https://github.com/Kmorris1370/Bones-and-All/wiki/Project-Outline/_edit#project-structure)
4. [Architecture](https://github.com/Kmorris1370/Bones-and-All/wiki/Project-Outline/_edit#architecture)
5. [Screens](https://github.com/Kmorris1370/Bones-and-All/wiki/Project-Outline/_edit#screens)
6. [Widgets](https://github.com/Kmorris1370/Bones-and-All/wiki/Project-Outline/_edit#widgets)
7. [API Layer](https://github.com/Kmorris1370/Bones-and-All/wiki/Project-Outline/_edit#api-layer)
8. [State Management](https://github.com/Kmorris1370/Bones-and-All/wiki/Project-Outline/_edit#state-management)
9. [Services](https://github.com/Kmorris1370/Bones-and-All/wiki/Project-Outline/_edit#services)
10. [Theme & Styling](https://github.com/Kmorris1370/Bones-and-All/wiki/Project-Outline/_edit#theme--styling)
11. [Environment Configuration](https://github.com/Kmorris1370/Bones-and-All/wiki/Project-Outline/_edit#environment-configuration)
12. [Firebase Setup](https://github.com/Kmorris1370/Bones-and-All/wiki/Project-Outline/_edit#firebase-setup)
13. [Building & Releasing](https://github.com/Kmorris1370/Bones-and-All/wiki/Project-Outline/_edit#building--releasing)
14. [Known Issues](https://github.com/Kmorris1370/Bones-and-All/wiki/Project-Outline/_edit#known-issues)

