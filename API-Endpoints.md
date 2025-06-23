# API Endpoints

| Method | Endpoint                  | Description                           |
|--------|---------------------------|---------------------------------------|
| POST   | `/auth/login`             | Login with email/password             |
| POST   | `/auth/register`          | Register a user (delegated to User Service) |
| GET    | `/auth/google`            | Redirect to Google login              |
| GET    | `/auth/google/callback`   | Handle Google OAuth callback          |
| GET    | `/auth/facebook`          | Redirect to Facebook login            |
| GET    | `/auth/facebook/callback` | Handle Facebook OAuth callback        |
| GET    | `/auth/twitter`           | Redirect to Twitter login             |
| GET    | `/auth/twitter/callback`  | Handle Twitter OAuth callback         |
| POST   | `/auth/logout`            | Log the user out (client-side JWT discard) |
| POST   | `/auth/forgot-password`   | Send password reset link/email        |
| POST   | `/auth/reset-password`    | Reset password using token            |
| GET    | `/auth/me`                | Get current user info (requires JWT)  |
