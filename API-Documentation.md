
The SpaceHunt API is organized around REST. Our API has predictable resource
oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded
responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

Resources:

- [Users](#users)
- [Discussions](#chirps)
- [Reviews](#likes)

---

## Users

Endpoints for the `Users` resource:

- [Log In](#log-in) - `POST /api/session`
- [Sign Up](#sign-up) - `POST /api/users`
- [Log Out](#log-out) - `DELETE /api/session`
- [Retrieve Single User](#retrieve-single-user) - `GET /api/users/:id`

---

### Log In

Logs in an existing user

#### `POST /api/session`

#### Body Parameters

| Parameter    | Type     | Description                                  | Notes    |
| :----------- | :------- | :------------------------------------------- | :------- |
| `credential` | `string` | `username` or `email` of the user logging in | required |
| `password`   | `string` | `password` of the user logging in            | required |

#### Returns

Returns a [current user object](#current-user-object) if successful and sets an
HTTP-only auth cookie, and returns an error otherwise.

---

### Sign Up

Creates a new user

#### `POST /api/users`

#### Body Parameters

| Parameter         | Type     | Description                         | Notes                        |
| :---------------- | :------- | :---------------------------------- | :--------------------------- |
| `username`        | `string` | Desired `username` of the new user  | required                     |
| `email`           | `string` | Desired `email` of the new user     | required                     |
| `password`        | `string` | Desired `password` of the new user  | required                     |
| `confirmPassword` | `string` | Repeated `password` of the new user | required, same as `password` |

#### Returns

Returns a [current user object](#current-user-object) if successful and sets an
HTTP-only auth cookie, and returns an error otherwise.

---

### Log Out

Logs out the current user, **requires authentication with a cookie**

#### `DELETE /api/session`

#### Returns

Returns a [success message](#success-message) and remove the HTTP-only auth
cookie if successful, and returns an error otherwise.

---

### Retrieve Single User

#### `GET /api/users/:id`

#### Path Parameters

| Parameter | Type | Description      | Notes    |
| :-------- | :--- | :--------------- | :------- |
| `id`      | `ID` | `id` of the user | required |

#### Returns

Returns a [user object](#user-object) if successful, and returns an error
otherwise.

---

## Projects

Endpoints for the `Projects` resource:

- [Retrieve All Projects] - `GET /api/projects`
- [Retrieve a Single Projects] - `GET /api/projects/:id`

### Retrieve All Projects

Retrieves all the projects

#### `GET /api/projects`


### Retrieve a Single Projects

Retrieves a single projects with the specified id

#### `GET /api/projects/:id`

#### Path Parameters

| Parameter | Type | Description                   | Notes    |
| :-------- | :--- | :---------------------------- | :------- |
| `id`      | `ID` | `id` of the project to retrieve | required |

#### Returns

Returns a [project object](#project-object) if successful, and returns an error
otherwise.

---

### Create a Discussion

Creates a new comment for the current user, **requires authentication with a
cookie**

#### `POST /api/projects/id/discussions/id`

#### Body Parameters

| Parameter |        Type        | Description                               | Notes    |
| :-------- | :----------------: | :---------------------------------------- | :------- |
| `body`    | non-empty `string` | message `body` of the chirp being created | required |

#### Returns

Returns the created [discussion object](#discussion-object) if successful, and returns an
error otherwise.


### Delete a Discussion

Deletes an existing comment of the current user, **requires authentication with a
cookie**

#### `DELETE /api/projects/:id/discussions/:id`


## Replies

Endpoints for the `Replies` resource:

- [Create a reply](#like-a-chirp) - `POST /api/reviews`
- [Delete a reply](#unlike-a-chirp) - `DELETE /api/reviews/id`

---

### Create a reply

Creates a reply between the current user and the specified comment, **requires authentication with a cookie**

#### `POST /api/reviews`

#### Path Parameters

| Parameter | Type | Description               | Notes    |
| :-------- | :--- | :------------------------ | :------- |
| `id`      | `ID` | `id` of the reply to create | required |

#### Returns

Returns the reply created as a [reply object](#reply-object), and returns an error otherwise.

---

### Delete a reply
Deletes a reply between the current user and the specified comment, **requires authentication with a cookie**

#### `DELETE /api/creviews/:id`

#### Path Parameters

| Parameter | Type | Description                 | Notes    |
| :-------- | :--- | :-------------------------- | :------- |
| `id`      | `ID` | `id` of the reply to delete | required |

#### Returns

Returns the reply deleted as a [reply object](#reply-object)  and returns an error otherwise.

---

## Objects

### Current User Object

```json
{
  "id": 1,
  "username": "zagreus",
  "email": "zagreus@bluebird.com"
}
```

### User Object

```json
{
  "id": 1,
  "username": "zagreus"
}
```

### Success Message

```json
{
  "message": "success"
}
```

### Project Object

```json
{
  "id": 41,
  "name": "Hello World!",
  "subheading": "Hello world!",
  "createdAt": "2020-10-18T20:26:34.256Z",
  "updatedAt": "2020-10-18T20:26:34.256Z",
  "description": "Hello World!"
}
```
