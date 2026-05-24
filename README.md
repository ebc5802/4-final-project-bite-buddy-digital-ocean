# 🍳 Bite Buddy

> **Strava for cooking** — track your culinary progress, share recipes, and grow alongside a community of food enthusiasts.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)
![Vercel](https://img.shields.io/badge/Frontend-Vercel-000000?logo=vercel&logoColor=white)
![DigitalOcean](https://img.shields.io/badge/Backend-DigitalOcean-0080FF?logo=digitalocean&logoColor=white)

---

## Overview

Bite Buddy is a full-stack social cooking app where users can log every dish they cook, track their improvement over time, share recipes with the community, and take on cooking challenges. Think of it as a fitness tracker — but for the kitchen.

The app was inspired by the gap between recipe apps (which just store recipes) and actual skill-building tools. Bite Buddy bridges that by focusing on the *journey* of becoming a better cook: logging activity, celebrating progress, and building community.

<table>
  <tr>
    <td><img src="ux-design/homepage.png" alt="Homepage" width="250"/></td>
    <td><img src="ux-design/detailed_recipe_post.png" alt="Recipe Detail" width="250"/></td>
    <td><img src="ux-design/activity_tracker_(progress).png" alt="Progress Tracker" width="250"/></td>
  </tr>
  <tr>
    <td align="center"><em>Homepage feed</em></td>
    <td align="center"><em>Recipe detail view</em></td>
    <td align="center"><em>Progress tracker</em></td>
  </tr>
  <tr>
    <td><img src="ux-design/challenges.png" alt="Challenges" width="250"/></td>
    <td><img src="ux-design/individual_challenge.png" alt="Challenge Detail" width="250"/></td>
    <td><img src="ux-design/profile_setup.png" alt="Profile" width="250"/></td>
  </tr>
  <tr>
    <td align="center"><em>Cooking challenges</em></td>
    <td align="center"><em>Challenge detail</em></td>
    <td align="center"><em>User profile setup</em></td>
  </tr>
</table>

---

## Features

- **🔐 Authentication** — JWT-based signup/login with bcrypt password hashing and protected routes
- **📖 Recipe Journal** — Share recipes with photos (Multer image upload), ingredients, step-by-step instructions, cook time, and difficulty rating
- **🏆 Cooking Challenges** — Browse and complete community challenges to push your skills
- **📊 Activity Tracker** — Log cooking sessions and view your weekly activity history
- **📈 Progress Tracker** — Visualize your cooking journey over time
- **👤 User Profiles** — Customizable profiles with bio, location, and personal stats
- **⏱️ Built-in Timer** — Step-by-step recipe timer integrated into the cooking flow

---

## Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| React 18 | UI framework |
| React Router v6 | Client-side routing + protected routes |
| Axios | HTTP client with shared config |
| react-icons | Icon library |
| react-modal | Modal dialogs |

### Backend
| Technology | Purpose |
|---|---|
| Node.js + Express | REST API server |
| MongoDB + Mongoose | Database + ODM |
| JSON Web Tokens | Stateless authentication |
| bcryptjs | Password hashing |
| Multer | Image file uploads |
| express-validator | Request validation |
| mongo-sanitize | NoSQL injection prevention |
| Morgan | HTTP request logging |

### Testing
| Tool | Purpose |
|---|---|
| Mocha + Chai | Unit & integration tests |
| Supertest | HTTP endpoint testing |
| c8 | Code coverage |

### DevOps
- **CI/CD:** CircleCI + GitHub Actions
- **Frontend Deploy:** Vercel
- **Backend Deploy:** DigitalOcean App Platform
- **Database:** MongoDB Atlas

---

## Project Structure

```
bite-buddy/
├── front-end/               # React SPA
│   └── src/
│       ├── pages/           # Route-level page components
│       │   ├── Home.jsx
│       │   ├── Recipes.jsx
│       │   ├── Challenges.jsx
│       │   ├── Activity_Tracker.jsx
│       │   ├── Progress_Tracker.jsx
│       │   ├── Profile.jsx
│       │   ├── Record.jsx
│       │   ├── Login.jsx
│       │   └── Signup.jsx
│       ├── components/      # Reusable UI components
│       │   ├── Timer.jsx
│       │   ├── FileUpload.jsx
│       │   ├── ShareRecipe.jsx
│       │   ├── CompletionModal.jsx
│       │   └── Hamburger.jsx
│       ├── axiosConfig.js   # Shared Axios instance
│       └── protectedRoutes.jsx
│
├── back-end/                # Express REST API
│   ├── src/
│   │   └── app.mjs          # App entry point + routes
│   ├── models/              # Mongoose schemas
│   │   ├── user.mjs
│   │   ├── recipe.mjs
│   │   ├── activity.mjs
│   │   └── userRecipe.mjs
│   ├── routes/
│   │   └── authRoutes.mjs   # Signup & login
│   ├── middleware/
│   │   └── validators.mjs   # express-validator rules
│   └── tests/               # Mocha test suite
│
├── automations/             # Google Apps Script (activity tracking)
└── ux-design/               # Figma wireframes & mockups
```

---

## Getting Started

### Prerequisites

- Node.js v18+
- A [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) cluster (free tier works)

### 1. Clone the repo

```bash
git clone https://github.com/ebc5802/4-final-project-bite-buddy-digital-ocean.git
cd 4-final-project-bite-buddy-digital-ocean
```

### 2. Set up the backend

```bash
cd back-end
npm install
```

Create a `.env` file in `back-end/`:

```env
MONGOURI=your_mongodb_atlas_connection_string
SECRET_KEY=your_jwt_secret_key
backPORT=5000
```

> **Note:** Replace `back-end/keys.mjs` export with `process.env.MONGOURI` if you'd prefer to manage the URI purely via `.env`.

Start the dev server:

```bash
npm run dev
```

The API will be running at `http://localhost:5000`.

### 3. Set up the frontend

```bash
cd front-end
npm install
```

Create a `.env` file in `front-end/`:

```env
REACT_APP_BACK_PORT=http://localhost:5000
```

Start the app:

```bash
npm start
```

The app will open at `http://localhost:3000`.

### 4. Run the tests

```bash
cd back-end
npm test
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/auth/signup` | Register a new user |
| `POST` | `/api/auth/login` | Login and receive JWT |
| `GET` | `/api/recipes` | Fetch all recipes |
| `POST` | `/api/shareRecipe` | Create a recipe (with image upload) |
| `GET` | `/api/challenges` | Fetch challenge recipes |
| `PUT` | `/api/user/complete-recipe` | Mark a recipe as completed |
| `GET` | `/api/user` | Get user data by ID |
| `PUT` | `/api/update-profile` | Update user profile fields |
| `GET` | `/api/weeklyactivity` | Get user's weekly activity |
| `POST` | `/api/upload-recipe-image` | Upload a recipe image |

---

## Team

Built by a team of 5 as a semester-long full-stack project:

| Member | GitHub |
|--------|--------|
| Edison Chen | [@ebc5802](https://github.com/ebc5802) |
| Harrison Du | [@HarrisonDu](https://github.com/HarrisonDu) |
| Daniel Sun | [@dsun03](https://github.com/dsun03) |
| Phillip Wong | [@ohiwop](https://github.com/ohiwop) |
| Stella Zhang | [@qq3173732005](https://github.com/qq3173732005) |

---

## Background

Bite Buddy started with a different vision — a social app for meeting people through cooking, like a culinary dating app. But after struggling to define the right matching criteria, we pivoted.

We noticed that while recipe apps are abundant, almost none focus on *skill-building and progress tracking*. Strava had cracked that formula for running; we wanted to do the same for cooking. So we rebuilt the concept around logging, tracking, and community — and Bite Buddy was born.

---

## License

[MIT](./LICENSE.md)
