# MoveUp API

REST API for a sports coaching platform, built with Node.js and Express.

Original repository: [DevNexus59/API-MoveUp](https://github.com/DevNexus59/API-MoveUp)

---

## Description

MoveUp is a REST API that manages a sports coaching platform. It handles user authentication, exercise catalog browsing, coach listings, favorites, personalized planning, a badge system, and user reviews.

---

## Features

- Authentication (classic + Google OAuth), JWT stored in HTTP-only cookies
- User profile management with photo upload
- Exercise catalog (55 exercises with GIFs, instructions, targeted muscles, difficulty)
- Coach listing (10 coaches)
- Favorites system
- Personalized weekly planning
- Badge and achievement system (12 badges)
- Reviews and ratings

---

## Requirements

- Node.js >= 18
- npm >= 6

---

## Installation

```bash
# Clone the repository
git clone https://github.com/DevNexus59/API-MoveUp.git
cd API-MoveUp

# Install dependencies
npm install

# Set up environment variables
cp .exemple.env .env
# Edit .env with your own values

# Start the development server
npm run dev
```

The server starts on `http://localhost:4000`.

---

## Configuration

Create a `.env` file at the root with the following variables:

```env
JWT_SECRET=your_secret_key
CLIENT_ID=your_google_client_id
EMAIL_USER=your_email
EMAIL_PASS=your_app_password
```

### CORS

```javascript
{
  origin: "http://localhost:3000",
  methods: ["GET", "POST", "PUT", "PATCH", "DELETE"],
  credentials: true
}
```

---

## Project Structure

```
MoveUpBack/
├── controllers/
│   ├── authController.js
│   ├── badgeController.js
│   ├── dataController.js
│   ├── favoriteController.js
│   ├── planningController.js
│   ├── reviewsController.js
│   └── userController.js
├── models/
│   ├── badgeModel.js
│   ├── coachsModel.js
│   ├── exercisesModel.js
│   ├── reviewModel.js
│   └── userModel.js
├── routes/
│   ├── authRoutes.js
│   ├── badgesRoutes.js
│   ├── dataRoutes.js
│   ├── favoritesRoutes.js
│   ├── planningRoutes.js
│   ├── reviewsRoutes.js
│   └── userRoutes.js
├── middlewares/
│   └── multerMiddleware.js
├── data/
│   ├── users.json
│   ├── exercices.json
│   ├── coach.json
│   ├── badges.json
│   └── reviews.json
├── public/
│   └── images/
├── Dockerfile
├── Biome.json
├── index.js
└── package.json
```

---

## API Endpoints

### Authentication `/api/auth`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/login` | User login |
| `POST` | `/register` | User registration |
| `POST` | `/google-login` | Google OAuth login |
| `POST` | `/forgot-password` | Request password reset |
| `POST` | `/reset-password` | Reset password |
| `GET` | `/getme` | Get current user |
| `POST` | `/logout` | Logout |

### Users `/api/users`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | List all users |
| `GET` | `/:id` | Get user by ID |
| `PATCH` | `/:id` | Update user (with optional photo upload) |
| `DELETE` | `/:id` | Delete user |

### Exercises & Coaches `/api`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/exercices` | List all exercises |
| `GET` | `/exercices/:id` | Get exercise by ID |
| `GET` | `/coach` | List all coaches |

### Favorites `/api`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/users/:id/favorites` | Get user favorites |
| `PATCH` | `/:userId/favorites` | Add or remove a favorite |

### Planning `/api`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/users/:id/planning` | Get user planning |
| `PUT` | `/users/:id/planning` | Save user planning |

### Badges `/api`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/badges` | List all badges |
| `GET` | `/users/:userId/badges` | Get badges unlocked by a user |
| `POST` | `/achievements/track` | Track progress |

### Reviews `/api/reviews`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | List all reviews |
| `POST` | `/` | Create a review |

---

## Badge System

**Progression badges**
- First Step - 1 exercise completed
- Committed - 50 exercises completed
- Hero - 100 exercises completed

**Consistency badges**
- Perfect Week - 7 consecutive days
- Perfect Month - 30 consecutive days

**Time-of-day badges**
- Early Bird - 10 sessions before 7am
- Night Owl - 10 sessions after 10pm

**Diversity badges**
- Jack of All Trades - 5 different exercises
- Explorer - 10 different exercises
- Specialist - 50 times the same exercise

**Duration badges**
- 10 Minutes - 600 cumulative seconds
- 2 Hours - 7200 cumulative seconds

---

## Dependencies

| Package | Version | Description |
|---------|---------|-------------|
| `express` | ^5.1.0 | Web framework |
| `bcrypt` | ^6.0.0 | Password hashing |
| `jsonwebtoken` | ^9.0.2 | JWT authentication |
| `google-auth-library` | ^10.5.0 | Google OAuth |
| `nodemailer` | ^7.0.10 | Email sending |
| `multer` | ^2.0.2 | File upload |
| `moment` | ^2.30.1 | Date handling |
| `cors` | ^2.8.5 | CORS management |
| `cookie-parser` | ^1.4.7 | Cookie parsing |
| `dotenv` | ^17.2.3 | Environment variables |

Dev dependencies: `nodemon`, `@biomejs/biome`

---

## Security

- Passwords hashed with bcrypt (10 rounds)
- JWT stored in HTTP-only cookies
- Token expiration: 1h for JWT, 15min for password reset
- CORS configured
- Sensitive variables stored in `.env`

---

## Scripts

```bash
npm run dev   # Start with nodemon
```

---

## License

ISC
