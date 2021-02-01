User-facing routes

## `/login`

Log In Page

### API Routes Used

- [`POST /api/session`]

## `/signup`

Sign Up page

### API Routes Used

- [`POST /api/users`]

## `/home`

Navigation bar (Home link, sign up button, search bar, log in button), list of projects.

### Routes Used

- [`GET /projects/:id`]

### Routes Used

- [`GET /projects`]

## `/projects/:id`

- [`GET /projects/:id`]

Authentication required to access

- [`POST /projects/:id/discussions`]
- [`DELETE /projects/:id/discussions/:id`]
- [`POST /session`]
- [`POST /users`]
