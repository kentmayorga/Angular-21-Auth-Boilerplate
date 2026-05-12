# Angular 21 Authentication Boilerplate

A complete Angular 21 authentication starter with JWT access tokens, refresh token cookies, role-based authorization, and full account management.

---

## Features

- Email sign-up with email verification
- Login and logout
- JWT authorization headers for API requests
- Refresh tokens (cookie-based) with auto-refresh
- Forgot password and reset password
- Role-based authorization (User and Admin)
- Admin area for account management
- Profile area for viewing and updating your account

---

## Prerequisites

- Node.js (LTS recommended)
- npm (bundled with Node.js)
- Angular CLI (optional): `npm i -g @angular/cli`

---

## Running the App

### With a Real API

The app calls a backend at `http://localhost:4000` by default (configured in `src/environments/environment.ts`).

**1. Install dependencies**
```
npm install
```

**2. Start your backend API**

Make sure your API is running and exposes the `/accounts/` endpoints listed in the [API Endpoints](#api-endpoints) section. The default expected URL is `http://localhost:4800`.

**3. Start Angular**
```
npm start
```

This runs `ng serve --open` and opens the app in your browser.

**4. Change the API URL (if needed)**

Edit the relevant environment file:
- `src/environments/environment.ts` — development
- `src/environments/environment.prod.ts` — production

Update the `apiUrl` value:
```ts
apiUrl: 'http://localhost:4000'
```

---

### With the Fake Backend (No API Required)

A built-in fake backend lets you run the app entirely in the browser without a real server.

**1. Enable the fake backend**

Open `src/app/app.module.ts` and add `fakeBackendProvider` to the providers array:

```ts
providers: [
  { provide: APP_INITIALIZER, useFactory: appInitializer, multi: true, deps: [AccountService] },
  { provide: HTTP_INTERCEPTORS, useClass: JwtInterceptor, multi: true },
  { provide: HTTP_INTERCEPTORS, useClass: ErrorInterceptor, multi: true },
  fakeBackendProvider
],
```

**2. Run the app**
```
npm install
npm start
```

**Notes on the fake backend:**
- Accounts are stored in `localStorage`, not a database.
- Verification and password reset links appear as in-browser alerts instead of real emails.
- The first registered account is assigned the Admin role; all subsequent accounts are assigned User.
- To reset all data, clear your browser's site data or remove the `localStorage` key: `angular-15-signup-verification-boilerplate-accounts`

---

## Using the App

### Register an Account
1. Go to **Register** and fill in your details.
2. Click the verification link from the confirmation email (or alert if using the fake backend).

### Log In
1. Go to **Login** and enter your credentials.
2. On success, you are redirected to the home page.

### Forgot Password
1. Go to **Forgot Password** and submit your email.
2. Click the reset link (or alert if using the fake backend) and enter a new password.

### Profile and Admin Areas
- **Profile** — view and update your own account details.
- **Admin** — manage all accounts; restricted to accounts with the Admin role.

---

## How Authentication Works

This project uses a two-token approach:

| Token | Type | Storage | Purpose |
|---|---|---|---|
| Access token | Short-lived JWT | Memory | Sent as `Authorization: Bearer <token>` header |
| Refresh token | Long-lived | HTTP-only cookie | Used to obtain a new access token |

### Login Flow
1. The login component calls `AccountService.login(email, password)`.
2. The API returns an account object containing a `jwtToken`.
3. The app stores the account in a `BehaviorSubject` and schedules a token refresh.
4. All subsequent API requests include the JWT via the `JwtInterceptor`.

### Refresh Token Flow
1. The refresh token is sent via cookie with `withCredentials: true`.
2. The API responds with a new access token.
3. Auto-refresh is scheduled approximately 1 minute before the access token expires.
4. On page load, `APP_INITIALIZER` immediately calls refresh to restore the session if the cookie is still valid.

### Key Files

| File | Purpose |
|---|---|
| `src/environments/environment.ts` | API base URL |
| `src/app/_services/account.service.ts` | Login, logout, register, refresh |
| `src/app/_helpers/app.initializer.ts` | Session restore on app load |
| `src/app/_helpers/jwt.interceptor.ts` | Attaches Authorization header |
| `src/app/_helpers/error.interceptor.ts` | Auto-logout on 401/403 |

---

## API Endpoints

The frontend expects the following endpoints at the configured `apiUrl`:

| Method | Endpoint |
|---|---|
| POST | `/accounts/authenticate` |
| POST | `/accounts/refresh-token` |
| POST | `/accounts/revoke-token` |
| POST | `/accounts/register` |
| POST | `/accounts/verify-email` |
| POST | `/accounts/forgot-password` |
| POST | `/accounts/validate-reset-token` |
| POST | `/accounts/reset-password` |
| GET | `/accounts` *(Admin only)* |
| GET | `/accounts/:id` |
| POST | `/accounts` *(Admin only)* |
| PUT | `/accounts/:id` |
| DELETE | `/accounts/:id` |

---

## Authorization

Routes are protected by `AuthGuard`:
- Unauthenticated users are redirected to `/account/login`.
- Authenticated users without the required role are redirected to `/`.

Role restrictions are applied via route data (e.g., the `/admin` route requires `Role.Admin`).

**Key files:**
- `src/app/_helpers/auth.guard.ts`
- `src/app/_models/role.ts`
- `src/app/app-routing.module.ts`

---

## Project Structure

```
src/app/
├── _services/     # Shared services (AccountService, AlertService)
├── _helpers/      # Guards, interceptors, app initializer, fake backend
├── _models/       # Shared types and enums (Account, Role, Alert)
├── account/       # Auth screens (login, register, verify, forgot, reset)
├── profile/       # User profile screens
└── admin/         # Admin-only account management screens
```

UI is styled with **Bootstrap 5** via CDN in `src/index.html`.

---

## Troubleshooting

**App redirects to login after page refresh**

If using a real API, ensure it sets a refresh token cookie and supports `POST /accounts/refresh-token`. If the API runs on a different origin, configure CORS to allow credentials and set the correct `SameSite`/`Secure` cookie attributes.

**Cookies not being sent to a different port**

The frontend sends `withCredentials: true` for login, refresh, and revoke requests. The backend must:
- Enable CORS with credentials
- Return `Access-Control-Allow-Credentials: true`
- Set `Access-Control-Allow-Origin` to the exact frontend origin (wildcards are not allowed when using credentials)

**Reset fake backend data**

Clear browser site data or remove the localStorage key: `angular-15-signup-verification-boilerplate-accounts`

---

## Running Tests

```
npm test
```
