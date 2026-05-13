# Thought Windows

A full-stack blog application built as a monorepo with three separate apps: a REST API backend, a public-facing reader frontend, and a private admin frontend for post authoring.

---

## Repositories

| App | Repo | Description |
|---|---|---|
| blog-window | [housemouse62/blog-windows](https://github.com/housemouse62/blog-windows) | Express/Node.js REST API |
| blog-public | [housemouse62/blog-public](https://github.com/housemouse62/blog-public) | React frontend for public readers |
| blog-admin | [housemouse62/blog-admin](https://github.com/housemouse62/blog-admin) | React frontend for blog authors |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js |
| API Framework | Express 5 |
| Database | PostgreSQL |
| ORM | Prisma 7 |
| Auth | JWT (jsonwebtoken), bcryptjs |
| Frontend | React 19, React Router 7, Vite |
| Rate Limiting | express-rate-limit |
| Validation | express-validator |

---

## Apps

### blog-window — REST API

The backend Express server. Handles all data, authentication, and business logic.

- **Port**: `3000`
- **Entry point**: `app.js`

#### Setup

1. Install dependencies:

```bash
cd blog-window
npm install
```

2. Create a `.env` file in `blog-window/`:

```env
DATABASE_URL="postgresql://<user>@<host>:<port>/<dbname>?schema=public"
PORT=3000
JWT_SECRET=<your_secret_key>
```

3. Run Prisma migrations to create the database schema:

```bash
npx prisma migrate deploy
```

4. Generate the Prisma client:

```bash
npx prisma generate
```

5. Start the server:

```bash
node app.js
```

---

### blog-public — Public Frontend

The reader-facing React app. Displays published posts, allows registered users to comment and reply.

- **Port**: `5173` (Vite default)
- **API**: Connects to `http://localhost:3000`

#### Setup

```bash
cd blog-public
npm install
npm run dev
```

#### Routes

| Path | View |
|---|---|
| `/` | Login |
| `/createUser` | Register a new account |
| `/posts` | Published blog posts list |
| `/posts/:postID` | Single post with comments |
| `/profile` | User profile management |

---

### blog-admin — Admin Frontend

The author-only React app. Protected routes for creating, editing, and deleting posts, plus comment management.

- **Port**: `5175`
- **API**: Connects to `http://localhost:3000`

#### Setup

```bash
cd blog-admin
npm install
npm run dev
```

#### Routes

| Path | View |
|---|---|
| `/` | Login |
| `/posts` | All posts (published + drafts) |
| `/posts/new` | Create a new post |
| `/posts/:postID` | View post with comments and replies |
| `/posts/:postID/edit` | Edit an existing post |
| `/profile` | User profile management |

All routes except `/` are protected by `<ProtectedRoute>` and require an authenticated `author`-type user.

---

## Database Schema

### User

| Field | Type | Notes |
|---|---|---|
| `id` | Int | Auto-increment PK |
| `email` | String | Unique |
| `password` | String | bcrypt hashed |
| `name` | String? | Optional |
| `screenname` | String? | Optional display name |
| `usertype` | Enum | `reader` (default) or `author` |

### Post

| Field | Type | Notes |
|---|---|---|
| `id` | Int | Auto-increment PK |
| `title` | String | |
| `postbody` | String | |
| `posttime` | DateTime | Default: now |
| `authorID` | Int | FK → User |
| `published` | Boolean | Default: false |

### Comment

| Field | Type | Notes |
|---|---|---|
| `id` | Int | Auto-increment PK |
| `commentbody` | String | |
| `authorID` | Int? | Nullable FK → User |
| `postID` | Int | FK → Post |
| `commenttime` | DateTime | Default: now |

### Reply

| Field | Type | Notes |
|---|---|---|
| `id` | Int | Auto-increment PK |
| `replybody` | String | |
| `authorID` | Int? | Nullable FK → User |
| `commentID` | Int | FK → Comment (cascade delete) |
| `replytime` | DateTime | Default: now |

---

## API Endpoints

Base URL: `http://localhost:3000`

### Users

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/users/create` | — | Register a new user |
| `POST` | `/users/login` | — | Login and receive a JWT |
| `PATCH` | `/users/profile` | Token | Update the authenticated user's profile |

### Posts

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/posts/` | — | Get all published posts |
| `GET` | `/posts/:postID` | — | Get a single published post |
| `GET` | `/posts/allPosts` | Token + Author | Get all posts including drafts |
| `GET` | `/posts/allPosts/:postID` | Token + Author | Get a single post including drafts |
| `POST` | `/posts/` | Token + Author | Create a new post |
| `PATCH` | `/posts/:postID` | Token + Author | Update a post |
| `DELETE` | `/posts/:postID` | Token + Author | Delete a post |

### Comments

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/posts/:postID/comments` | — | Get all comments on a post |
| `POST` | `/posts/:postID/comments` | Token | Add a comment |
| `PATCH` | `/posts/:postID/comments/:commentID` | Token (owner) | Edit a comment |
| `DELETE` | `/posts/:postID/comments/:commentID` | Token (owner or author) | Delete a comment |

### Replies

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/posts/:postID/:commentID/replies` | — | Get all replies to a comment |
| `POST` | `/posts/:postID/:commentID/replies` | Token | Add a reply |
| `PATCH` | `/posts/:postID/:commentID/replies/:replyID` | Token (owner) | Edit a reply |
| `DELETE` | `/posts/:postID/:commentID/replies/:replyID` | Token (owner or comment author) | Delete a reply |

---

## Authentication

JWTs are issued on login and stored in `localStorage` under the key `"token"`. Protected requests include the token as a Bearer header:

```
Authorization: Bearer <token>
```

Tokens expire after **7 days**. The decoded payload has the shape:

```json
{
  "tokenUser": {
    "id": 1,
    "email": "user@example.com",
    "name": "Jane",
    "screenname": "jane_writes",
    "usertype": "author"
  }
}
```

Two middleware layers guard protected routes:

- **verifyToken** — validates the JWT; returns `401` if missing, `403` if invalid
- **verifyAuthor** — checks `usertype === "author"`; returns `401` otherwise

---

## Running Locally

Open three terminal windows and start each app:

```bash
# Terminal 1 — API
cd blog-window && node app.js

# Terminal 2 — Public frontend
cd blog-public && npm run dev

# Terminal 3 — Admin frontend
cd blog-admin && npm run dev
```

| App | URL |
|---|---|
| API | http://localhost:3000 |
| Public blog | http://localhost:5173 |
| Admin panel | http://localhost:5175 |

To access the admin panel, your user account must have `usertype = "author"` in the database.
