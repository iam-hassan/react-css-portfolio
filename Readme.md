# Portfolio Website — Full Stack

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![MUI](https://img.shields.io/badge/MUI-v5-007FFF?logo=mui&logoColor=white)
![Express](https://img.shields.io/badge/Express-API-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)

A full-stack personal portfolio with a React + Material UI front end and an Express/MongoDB API. All portfolio content — projects, skills, experience, and education — is served from the backend so the site can be updated without touching the UI code.

## Features

- **Six content pages:** Home, Projects, Skills, Experience, Education, and Contact.
- **REST API** with dedicated routes, controllers, and Mongoose models for each content type.
- **Contact form** with client-side validation (Yup) and toast feedback.
- **Dark / light theme toggle** persisted through React Context.
- **Page titles** managed via a `PageTitleContext`.
- **Responsive layout** with a collapsible side navigation and mobile-friendly sections.
- **Lazy-loaded routes** and a component-based structure.
- **Graceful dev fallback** — the root `server.js` keeps running with in-memory storage if MongoDB is unreachable.

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React, React Router v6, Material UI v5, Emotion, Axios, Yup |
| Backend | Node.js, Express, Mongoose, dotenv, CORS |
| Database | MongoDB |

## Getting started

### 1. Backend

```bash
cd portfolio-backend
npm install
```

Create `.env`:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/portfolio
```

Start the API:

```bash
npm run dev
```

The server runs on `http://localhost:5000` and exposes:

| Method | Route prefix | Content |
| --- | --- | --- |
| `GET/POST/PUT/DELETE` | `/api/projects` | Portfolio projects |
| `GET/POST/PUT/DELETE` | `/api/skills` | Skill groups |
| `GET/POST/PUT/DELETE` | `/api/experience` | Work experience |
| `GET/POST/PUT/DELETE` | `/api/education` | Education history |

### 2. Frontend

From the repository root:

```bash
npm install
```

Create `.env`:

```env
REACT_APP_API_URL=http://localhost:5000
```

Start the React app:

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000).

On Windows you can also run `start-servers.bat` to launch both processes together.

## Project structure

```text
react-css-portfolio/
├── src/
│   ├── components/      # Header, SideNav, Footer, ProjectCard, ContactForum
│   ├── context/         # PageTitleContext
│   ├── pages/           # Home, Projects, Skills, Experience, Education, Contact
│   ├── services/        # Axios API clients per resource
│   └── App.js
├── controllers/         # Root-level Express controllers
├── models/
├── routes/
├── config/db.js
├── server.js            # Root API entry (optional simplified backend)
├── portfolio-backend/   # Full backend package with its own package.json
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   └── server.js
├── start-servers.bat
└── package.json
```

## Notes

- There are two copies of the backend code: the top-level `server.js` + folders and the packaged `portfolio-backend/` service. The frontend calls whichever API is set in `REACT_APP_API_URL`; `portfolio-backend/` is the complete one and is the recommended choice.
- Earlier docs referenced a `screenshots/` folder that is not tracked in the repository; the screenshots were removed from this README so there are no broken images.
- Seed content through `POST` requests or directly in MongoDB before first run.
