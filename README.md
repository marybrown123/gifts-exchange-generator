# Gift Exchange Generator

Full-stack web application for generating gift exchanges.

The app allows users to create a gift exchange lobby, add participants and generate random gift pairs so each person receives exactly one recipient.

Participants can reveal their assigned recipient using a unique personal link, ensuring privacy.

This project is structured as a **monorepo** containing both the backend API and the frontend application.

## Table of contents
- [Screenshots](#screenshots)
- [Tech stack](#tech-stack)
- [Main features](#main-features)
- [Running locally](#running-locally)
- [What I practiced in this project](#what-i-practiced-in-this-project)

## Screenshots

### Main menu
<img src="https://i.imgur.com/tLcdjTE.png"/>

Landing screen where the user can start creating a new gift exchange.

### Creating a lobby
<img src="https://i.imgur.com/YvpiUiQ.png"/>

Form used to create a new gift exchange lobby and add participants.

### Personal reveal page
<img src="https://i.imgur.com/5NcPLQQ.png"/>

Lobby screen showing all participants and generated reveal links.

### Reveal result
<img src="https://i.imgur.com/6OUmv75.png"/>

Final screen showing the assigned gift recipient.

## Tech stack

### Backend
 
 -   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" height="20"/> Node.js
    
-   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/express/express-original.svg" height="20"/> Express.js
    
-   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" height="20"/> TypeScript
    
-   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" height="20"/> PostgreSQL
    
-   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/sequelize/sequelize-original.svg" height="20"/> Sequelize
    
-   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jest/jest-plain.svg" height="20"/> Jest

### Frontend

-   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" height="20"/> React
    
-   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" height="20"/> TypeScript
    
-   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/axios/axios-plain.svg" height="20"/> Axios
    
-   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/reactrouter/reactrouter-original.svg" height="20"/> React Router
    
-   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" height="20"/> HTML
    
-   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" height="20"/> CSS

## Main features

### Backend
-   Create a new gift exchange lobby    
-   Add participants to a lobby    
-   Validate input data    
-   Generate random gift pairs    
-   Retrieve participants from a lobby    
-   Reveal assigned recipient using a unique hash    
-   Layered architecture (routes → controllers → services → models)

### Frontend
-   Create a gift exchange lobby    
-   Add participants    
-   Generate gift pairs    
-   Share personal reveal links    
-   Reveal assigned recipient

## Running locally

### Prerequisites

Make sure you have installed:

-   Node.js    
-   PostgreSQL    
-   Git

### Backend

1. Go to backend directory
```
cd backend
```
2. Install dependencies
```
npm install
```
3. Create PostgreSQL database
```
CREATE DATABASE your_database_name;
```
4. Create `.env` file
```
HOST=localhost
USER=your_postgres_user
PASSWORD=your_postgres_password
DB=your_database_name
```
5. Run development server
```
npm run dev
```
Backend will run on:
http://localhost:3001

### Frontend
1. Go to frontend directory
```
cd frontend
```
2. Install dependencies
```
npm install
```
3. Start the application
```
npm start
```
Frontend will run on:
http://localhost:3000

Make sure the backend server is running before starting the frontend.

## What I practiced in this project

-   designing a REST API    
-   structuring a backend Express application    
-   using TypeScript in full-stack development    
-   communication between frontend and backend    
-   working with PostgreSQL and Sequelize ORM    
-   DTO-based validation    
-   splitting business logic into services    
-   implementing random assignment algorithms    
-   writing unit tests    
-   building a React frontend application    
-   handling API requests using Axios    
-   client-side routing with React Router