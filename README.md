# QuickShow

**Book movie tickets online: pick a movie, a show time and your seats, pay with Stripe, get an email.**

QuickShow is a full-stack movie ticket booking site in the style of BookMyShow. Visitors browse what is playing (movie data and trailers come from TMDB), choose a date and time, pick up to five seats on a seat map, and pay through Stripe Checkout. The booking is held while payment is pending, confirmed when Stripe says it is paid, and an email goes out. An admin adds shows from TMDB and watches bookings and revenue.

Live demo: https://quickshow-sigma.vercel.app/

It is a portfolio project, built by one developer over 78 commits before this README (2025-08-01 to 2026-11-30). Payments run in Stripe's test mode (the app shows test card information on the payment page), so no real money moves.

## Status at a glance

Every number below comes from a real run on 2026-11-30, in this repository.

| What | Result |
|---|---|
| Client build | `npm run build` in `client` succeeds: one JS file of 302 kB (94.8 kB gzipped) and one CSS file of 41.7 kB (7.6 kB gzipped) |
| Client lint | `npm run lint` in `client`: 32 problems (13 errors, 19 warnings) |
| Tests | none: neither package has a test script |
| Code | about 4,800 lines of JavaScript and JSX written by the author |
| Server | Express 5, 5 route groups, 4 models, 8 Inngest functions, 1 Stripe webhook |
| Client | React 19, Vite, Tailwind 4; 11 public pages and 4 admin pages in an admin layout |
| Committed `node_modules` | **1,781 files of `server/node_modules` are tracked in git** (see "Honest limits") |
| Deployed | the client is at the link above; the API is deployed to Vercel (`server/vercel.json`) |

## Who it is for

- **A moviegoer:** browse movies and trailers, pick a show and seats, pay, see bookings, save favourites.
- **The cinema admin:** add shows, see all shows and bookings, read revenue and booking counts on a dashboard. Admin access is a Clerk user with `privateMetadata.role = "admin"`, checked by the server on every admin route.

## What you can do

- **Browse.** Now-showing movies, releases, theatres, movie details with cast and a trailer player (React Player), TMDB-backed detail pages.
- **Book.** Choose a date and time, then pick seats on `SeatLayout` (at most 5 per booking). The server checks the seats are free and marks them occupied on the show.
- **Pay.** The server creates a Stripe Checkout session that expires after 30 minutes. Stripe webhooks mark the booking paid.
- **Recover from missed webhooks.** An Inngest job runs every 30 seconds, looks at unpaid bookings from the last 24 hours and asks Stripe whether each session was paid. If the session has expired unpaid, another Inngest job frees the seats and deletes the booking.
- **Get email.** A booking confirmation, show reminders and a "new show added" notification, sent with Nodemailer over Brevo SMTP through Inngest.
- **Keep favourites** and see **My Bookings**.
- **Sign in** with Clerk; Clerk user events create, update and delete the matching user documents through Inngest.
- **Admin.** Add shows from TMDB's now-playing list, list shows, list bookings, dashboard totals.

## Architecture

```
React 19 + Vite + Tailwind 4 + Clerk  ->  Express 5 API  ->  MongoDB (Mongoose 8)
        (Vercel)                           |- Stripe Checkout + webhook
                                           |- Inngest (user sync, emails, payment sync, seat release)
                                           |- TMDB API (movies, trailers)
```

| Path | What it holds |
|---|---|
| `client/src/pages` | Home, Movies, MovieDetails, TMDBMovieDetails, SeatLayout, MyBookings, Favorite, Releases, Theaters, PaymentSuccess, Debug, and `admin/` (DashBoard, AddShows, ListShows, ListBookings, Layout) |
| `client/src/context/AppContext.jsx` | User, shows, favourites and admin state |
| `server/models` | `Movie`, `Show` (with an `occupiedSeats` map), `Booking`, `User` |
| `server/routes` | `/api/show`, `/api/booking`, `/api/admin`, `/api/user`, `/api/debug`, plus `/api/stripe` (webhook) and `/api/inngest` |
| `server/inngest/index.js` | User sync from Clerk, release seats, booking confirmation email, show reminders, new show notifications, payment auto-sync |
| `server/configs` | Database and Nodemailer setup |

## Run it locally

Requires Node 18 or newer, MongoDB, and accounts for Clerk, Stripe, TMDB, Inngest and an SMTP provider (Brevo).

```bash
cd server
npm install
# create server/.env, see below
npm run server        # nodemon; or: npm start

cd client
npm install
# create client/.env, see below
npm run dev
```

There are no `.env.example` files, so the variables are listed here.

`server/.env`:

```
MONGODB_URI=
CLERK_SECRET_KEY=
CLERK_PUBLISHABLE_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
TMDB_API_KEY=
SMTP_USER=
SMTP_PASS=
SENDER_EMAIL=
```

`client/.env`:

```
VITE_BASE_URL=
VITE_CLERK_PUBLISHABLE_KEY=
VITE_CURRENCY=
VITE_TMDB_API_KEY=
VITE_TMDB_IMAGE_BASE_URL=
```

Point a Stripe webhook at `/api/stripe` and an Inngest endpoint at `/api/inngest` on the server. Give your own Clerk user `role: admin` in its private metadata to reach the admin pages.

## Verify it yourself

| Command | What it does |
|---|---|
| `cd client && npm run build` | Production build (succeeds) |
| `cd client && npm run lint` | ESLint (reports 13 errors today) |

There is no automated test for booking, payment, seat conflicts or the Inngest jobs, so none of those has been checked by a script. No check here touches Stripe, TMDB, Clerk or Brevo.

## Honest limits

- **No tests.** Booking and payment logic is unverified by automation.
- **`server/node_modules` is committed** (1,781 tracked files). It should be removed from git and ignored.
- **Client lint is red** (13 errors).
- **Seat locking is not atomic.** Availability is checked, then the booking and seats are written in separate steps, so two simultaneous requests for the same seat could both pass the check.
- **Payments are in Stripe test mode.** The currency in the Stripe line item is hard-coded to `usd` even though the client has a `VITE_CURRENCY` setting.
- **CORS is open** (`cors()` with no allowlist), the debug routes (`/api/debug`) are still mounted, and a `Debug` page is still in the client.
- **Admin errors return HTTP 200** with `success: false`, so a failed admin call looks successful to a status-code check.
- **The `payment auto-sync` job runs every 30 seconds** and loads every unpaid booking from the last day; this is fine for a demo and expensive for a busy site.
- **No `.env.example`.**

## What is left to do

1. Add tests for seat availability, booking, the Stripe webhook and the Inngest payment sync.
2. Remove `server/node_modules` from git and add it to `.gitignore`.
3. Make seat reservation atomic (a conditional update or a transaction).
4. Use `VITE_CURRENCY` on the server too, and add real return codes to the admin routes.
5. Restrict CORS and remove the debug routes and page.
6. Fix the lint errors and add `.env.example` files.

## How AI was used

The repository has no AI configuration files. Commit trailers from earlier work do not mention an assistant, so no claim is made about AI use in the original code.

## License

No license file is in the repository yet (an earlier README linked one that does not exist). All rights are reserved by default until one is added.
