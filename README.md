# MovieTicketBooking

A movie ticket booking web app for Indian cinemas: browse a fixed catalogue of films, choose a theatre, date, showtime and seats, and save the booking with a simulated card or UPI payment in MongoDB.

![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Status](https://img.shields.io/badge/status-prototype-orange?style=flat)

**Live demo:** https://movie-ticket-booking-liart-beta.vercel.app

## Overview

The frontend is a React 18 + Vite single-page app. Movies, theatres and showtimes are hard-coded in the client. An Express + Mongoose API stores accounts, bookings and payment records, and is used to block seats that are already booked for a show. Payment is simulated: no payment gateway is called and every payment is saved as completed.

The deployed frontend is built to call a separately hosted API on Render. That API did not respond when this README was reviewed, so sign-up, login and booking on the live demo may not work. Browsing movies does not need the API.

The project was originally created by Meet Patel. See [Credits](#credits).

## Features

- **Catalogue and search:** 11 films (6 now showing, 5 upcoming) defined in `src/contexts/MovieContext.jsx`. The navbar search matches title, genre, cast and director.
- **Movie pages:** genre, cast, director, rating, description and an embedded YouTube trailer.
- **Theatres:** hard-coded theatre list with a city filter (Ahmedabad, Bangalore, Mumbai, Delhi).
- **Booking flow:** pick a theatre, a date (today plus the next six days), a showtime (past times are hidden for today) and seats on an 8 x 10 seat map at ₹500 per seat.
- **Seat conflict checks:** seats already booked for the same movie, theatre, date and time are loaded from the API and disabled. The client re-checks before submitting, and the server rejects conflicting seats before saving.
- **Accounts:** sign-up and login against the API. Passwords in the `signup` collection are hashed with bcrypt. The logged-in user is kept in `localStorage`.
- **Simulated payment:** card (16-digit number, MM/YY expiry, 3-digit CVV, validated by Mongoose) or UPI ID. The server generates the booking ID and transaction ID.
- **Profile:** booking history from the API merged with bookings cached in `localStorage`, and a ticket download as a `.txt` file.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 18, Vite 7, React Router 7, Tailwind CSS 3 (PostCSS, Autoprefixer), Framer Motion, Heroicons, Axios |
| Backend | Node.js, Express 4, Mongoose 7, bcrypt, cors, dotenv |
| Database | MongoDB (`signup`, `login`, booking and payment collections) |
| Hosting | Frontend on Vercel (`vercel.json` SPA rewrite); the API is deployed separately |

## Architecture

```mermaid
flowchart LR
    UI["React SPA (src/)"] --> MC["contexts/MovieContext.jsx (hard-coded movies)"]
    UI --> AC["contexts/AuthContext.jsx (user in localStorage)"]
    UI -->|"fetch / axios to VITE_API_BASE_URL/api"| API["Express API (backend/server.js)"]
    API --> AR["routes/authRoutes.js"]
    API --> BR["routes/bookingRoutes.js"]
    AR --> UDB[("SignupData, LoginData")]
    BR --> BDB[("BookingData, PaymentData")]
```

## Project Structure

```text
MovieTicketBooking/
├── src/                            React frontend
│   ├── App.jsx                     Routes (only /profile is wrapped in ProtectedRoute)
│   ├── config/api.js               API_URL built from VITE_API_BASE_URL
│   ├── contexts/                   AuthContext (localStorage session), MovieContext (catalogue and search)
│   ├── components/                 Navbar (with search), MovieCard, Footer
│   ├── pages/                      Home, Movies, MovieDetails, Theaters, UpcomingReleases, Login, Signup, Booking, Profile
│   └── images/                     Poster images (not imported; posters load from i.ibb.co)
├── backend/                        Express API
│   ├── server.js                   Entry point, CORS rules, health routes, PORT
│   ├── config/database.js          Mongoose connection using MONGO_URI
│   ├── models/                     SignupData, LoginData, BookingData, PaymentData
│   ├── routes/                     authRoutes.js, bookingRoutes.js
│   └── .env.example                Backend environment variables
├── index.html                      Vite entry
├── vite.config.ts                  Vite config
├── tailwind.config.js              Tailwind config (with postcss.config.js)
├── tsconfig*.json, eslint.config.js  From the Vite TypeScript template; the source is .jsx
├── vercel.json                     SPA rewrite for Vercel
└── .env.example                    Frontend environment variable
```

## Getting Started

### Prerequisites

- Node.js 20.19+ or 22.12+ (required by Vite 7) and npm
- MongoDB, local or Atlas

### Installation

```bash
git clone https://github.com/parthu0030/MovieTicketBooking.git
cd MovieTicketBooking

npm ci                  # frontend dependencies (root)
cd backend && npm ci    # backend dependencies
```

### Environment Variables

Copy `backend/.env.example` to `backend/.env` and `.env.example` to `.env` in the repository root.

**Backend (`backend/.env`)**

| Variable | Required | Description |
| --- | --- | --- |
| `MONGO_URI` | Yes | MongoDB connection string. The server exits if it is missing or unreachable. |
| `PORT` | No | API port. Defaults to `5000`. |
| `NODE_ENV` | No | Only echoed back by `GET /health`. |

**Frontend (`.env` in the root)**

| Variable | Required | Description |
| --- | --- | --- |
| `VITE_API_BASE_URL` | Yes | API origin without `/api`, for example `http://localhost:5000`. There is no fallback. |

Allowed CORS origins are hard-coded in `backend/server.js`: localhost, 127.0.0.1, any `vercel.app` origin and any `onrender.com` origin.

### Run locally

```bash
# Terminal 1: API on http://localhost:5000
cd backend
npm run dev        # nodemon server.js (use `npm start` for plain node)

# Terminal 2: frontend on http://localhost:5173
npm run dev
```

Other frontend scripts: `npm run build` and `npm run preview`.

The sign-up and login OTP is not sent anywhere. Open the browser developer console to read the code printed there.

## API Reference

All routes are mounted under `/api` except the two health routes. None of them require authentication.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/` | API status message |
| GET | `/health` | Server status and MongoDB connection state |
| GET | `/api/test-db` | MongoDB connection state and database name |
| POST | `/api/signup` | Create an account from `{ name, email, password, otp }` |
| POST | `/api/login` | Check email and password, record the login, return the user |
| GET | `/api/profile/:email` | User by email |
| POST | `/api/create-booking` | Check seat conflicts, then save a booking and a completed payment record |
| POST | `/api/get-show-bookings` | Confirmed bookings for `{ moviename, theater, date, time }` |
| POST | `/api/check-seat-availability` | Booked seats for a show and which `requestedSeats` are taken |
| GET | `/api/user-bookings/:login_name` | Up to 50 bookings for a user name |
| GET | `/api/payment-details/:bookingId` | Payment summary with a masked card number or UPI ID |
| GET | `/api/booking-stats/:login_name` | Total bookings, tickets, amount spent and five recent bookings |
| PATCH | `/api/update-download-status/:bookingId` | Mark the ticket as downloaded |
| PATCH | `/api/cancel-booking/:bookingId` | Cancel a booking (body `{ login_name }`), blocked within two hours of the show |

The frontend uses only `signup`, `login`, `create-booking`, `get-show-bookings` and `user-bookings`.

Example:

```bash
curl -X POST http://localhost:5000/api/get-show-bookings \
  -H "Content-Type: application/json" \
  -d '{"moviename":"War 2","theater":"PVR Cinemas SG Highway","date":"2026-12-03","time":"8:00 PM"}'
```

```json
{
  "success": true,
  "count": 0,
  "data": [],
  "show": { "moviename": "War 2", "theater": "PVR Cinemas SG Highway", "date": "2026-12-03", "time": "8:00 PM" }
}
```

## Testing

No automated tests yet.

## Screenshots

Screenshots to be added:

- [ ] Home page with now-showing films (`docs/screenshots/home.png`)
- [ ] Movie details page with the trailer (`docs/screenshots/movie-details.png`)
- [ ] Seat map with booked, selected and free seats (`docs/screenshots/seat-selection.png`)
- [ ] Payment step with card and UPI options (`docs/screenshots/payment.png`)
- [ ] Profile page with booking history and ticket download (`docs/screenshots/profile.png`)
- [ ] Theatres page with the city filter (`docs/screenshots/theaters.png`)

## Limitations / Known Issues

- **Do not enter real passwords or card details.** This is a learning prototype: the API has no authentication and does not handle credentials or payment data securely.
- The OTP is generated in the browser and only printed to the console (`src/pages/Login.jsx`, line 26; `src/pages/Signup.jsx`, line 29). The server stores whatever OTP it receives and does not verify it.
- Payment is simulated. Every payment is saved with status `completed`.
- Bookings are linked to the user's display name (`login_name`), not to a user ID or email, so two users with the same name share a booking history. Editing the profile only changes `localStorage`.
- Seat availability is fetched when the show selection changes and again before booking. There is no polling or WebSocket, although the UI says "real-time". The server's conflict check also counts cancelled bookings, and two simultaneous requests can still book the same seat.
- The PDF ticket code only runs if a global `jsPDF` exists, and the app never loads it, so tickets download as `.txt` files.
- The "Set Reminder" buttons on the Upcoming page only change local component state.
- `npm run lint` crashes: the ESLint config only targets `.ts`/`.tsx` files, and the only one (`src/vite-env.d.ts`) triggers an error inside `typescript-eslint`. The TypeScript configs are left over from the Vite template and do not check the `.jsx` source.
- Unused frontend dependencies: `git`, `mongodb`, `@headlessui/react`, `date-fns` and `lucide-react`. The images in `src/images/` are not imported. `index.html` links `/vite.svg`, which does not exist.

## Roadmap

- Add token-based authentication and protect the booking and admin routes.
- Harden credential and payment handling, or integrate a payment gateway in test mode.
- Send the OTP by email from the server, or remove the OTP step.
- Link bookings to the user ID and filter out cancelled bookings in the conflict check.
- Load movies and showtimes from the database instead of hard-coded arrays.
- Remove unused dependencies and template leftovers, fix linting and add API tests.

## Contributing

Fork the repository, create a feature branch, and open a pull request describing the change. For larger changes, please open an issue first.

## Credits

The previous README and the original repository, [MeetPatel306/MovieTicketBooking](https://github.com/MeetPatel306/MovieTicketBooking), credit Meet Patel as the author. This repository is maintained by Parth Panchal.

## License

No license has been selected yet, so all rights are reserved by the authors. Please open an issue before reusing this code.

---

Maintained by **Parth Panchal** · [GitHub](https://github.com/parthu0030) · [LinkedIn](https://www.linkedin.com/in/panchal-parth-5414b6320)
