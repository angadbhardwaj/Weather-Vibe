# WeatherVibe (full-stack)

Your WeatherVibe frontend, now backed by **Node.js + Express + MongoDB (Mongoose)** with
**JWT authentication (httpOnly cookie)**, **role-based authorization** and **Multer** avatar uploads.

## Quick start

```bash
npm install
cp .env.example .env        # then edit JWT_SECRET (Windows PowerShell: Copy-Item .env.example .env)
npm run build               # installs the React client and builds it into client/dist
npm run seed:admin          # optional: creates the first admin user
npm start                   # http://localhost:5000
```

Requires Node 18+ and a running MongoDB (local `mongodb://127.0.0.1:27017` or an Atlas URI).

**Development with hot reload:** run `npm start` in one terminal and `npm run client:dev` in another,
then open http://localhost:5173 (Vite proxies `/api` and `/uploads` to port 5000).

## Accounts

There are no predefined users. Anyone can **Register** with their own name, email and password; the
account is stored in MongoDB (the password only as a bcrypt hash, never in plain text) and they can
**Sign In** with those credentials later. `npm run seed:admin` is optional and only creates an admin.

## Project structure

```
weathervibe/
├── src/
│   ├── server.js              Express app, security headers, static hosting
│   ├── seedAdmin.js           Creates / promotes the admin account
│   ├── config/db.js           MongoDB connection
│   ├── models/User.js         User schema (bcrypt hashing, role, avatar, settings)
│   ├── middleware/auth.js     protect (authentication) + authorize(...roles) (authorization)
│   ├── middleware/upload.js   Multer config (2 MB, images only, random filenames)
│   └── routes/
│       ├── auth.js            register, login, google, logout, me, password
│       ├── user.js            settings, favorites, profile, avatar, delete account
│       └── admin.js           admin-only user management
├── client/                    React (Vite) frontend
│   └── src/
│       ├── App.jsx, main.jsx, api.js, style.css
│       ├── context/AuthContext.jsx   login state shared by all components
│       ├── components/   AuthPage, Navbar, Dashboard, Clock, FavoritesBar, SettingsPage, AdminPage
│       ├── services/weatherService.js
│       └── utils/weather.js          unit conversion, condition mapping, vibe scoring
└── uploads/avatars/           Uploaded profile photos
```

## API

| Method | Route | Access | Purpose |
|---|---|---|---|
| POST | `/api/auth/register` | public | Create account `{name,email,password}` |
| POST | `/api/auth/login` | public | Sign in `{email,password}` |
| POST | `/api/auth/google` | public | Sign in with Google ID token `{credential}` |
| POST | `/api/auth/logout` | public | Clear session cookie |
| GET | `/api/auth/me` | user | Current user |
| PUT | `/api/auth/password` | user | Change password |
| GET/PUT | `/api/user/settings` | user | Unit, default city, favorites |
| POST | `/api/user/favorites` | user | Add favorite `{city}` |
| DELETE | `/api/user/favorites/:city` | user | Remove favorite |
| PUT | `/api/user/profile` | user | Update display name |
| POST | `/api/user/avatar` | user | Upload photo (multipart, field `avatar`) |
| DELETE | `/api/user/avatar` | user | Remove photo |
| DELETE | `/api/user/me` | user | Delete own account |
| GET | `/api/admin/users` | **admin** | List/search users (paginated) |
| PATCH | `/api/admin/users/:id` | **admin** | Change role / enable / disable |
| DELETE | `/api/admin/users/:id` | **admin** | Delete a user |
| GET | `/api/admin/stats` | **admin** | User counts |

## Frontend (React)

The old vanilla-JS pages were rewritten as React components. `AuthContext` holds the logged-in user
(restored on refresh via `/api/auth/me`). `AuthPage` has register/login modes with validation
(valid email, 6+ character password, confirm password, show/hide password). Favorites, unit, default
city, avatar and password changes all go through the API and are saved on the user's account.
Express serves the built app from `client/dist` and falls back to `index.html` for any non-API route.

## Google Sign-In (optional)

1. Create an OAuth **Web** client in Google Cloud Console and add `http://localhost:5000` to *Authorized JavaScript origins*.
2. Put the client ID in `.env` as `GOOGLE_CLIENT_ID`. The frontend fetches it from `/api/config`, and the server verifies the ID token.

If it is not configured, the Google button shows a hint and email login still works.

## Security notes

- Passwords hashed with bcrypt (cost 12); never returned by the API.
- JWT stored in an `httpOnly`, `sameSite=lax` cookie (`secure` when `NODE_ENV=production`).
- Login/register rate-limited, Helmet headers + CSP, request body size limit.
- Uploads: MIME-checked, 2 MB cap, server-generated filenames, extension taken from the validated MIME type.
- Admins cannot demote, disable or delete themselves.
- Before deploying: set a strong `JWT_SECRET`, change the seeded admin password, serve over HTTPS and set `NODE_ENV=production`.
