# Food Recipes

A full-stack recipe sharing application. The React client lets users browse and search recipes, create and manage recipes, and keep a list of liked recipes. An Express API provides authentication and recipe endpoints backed by MongoDB.

## Stack

- Frontend: React and React Router
- Backend: Node.js, Express, and Mongoose
- Authentication: JSON Web Tokens and bcrypt
- Database: MongoDB

## Requirements

- Node.js and npm
- MongoDB, either running locally or available through MongoDB Atlas
- Git (for cloning the repository)

## Local Setup

Install dependencies in the root tooling, backend, and frontend directories:

```powershell
npm install
cd backend
npm install
cd ../frontend
npm install
cd ..
```

Configure the backend environment in `backend/.env`:

```dotenv
PORT=5005
MONGO_URI=mongodb://localhost:27017/recipe-sharing
SECRET=replace-with-a-long-random-secret
```

For MongoDB Atlas, replace `MONGO_URI` with the connection string for your database. Keep real credentials and secrets out of source control. The backend falls back to port `5004` if `PORT` is not set; the frontend's development API default is `http://localhost:5005`, so use `PORT=5005` for the standard local setup.

To use a different backend URL in the frontend, set `REACT_APP_API_URL` before starting or building the frontend. OTP delivery also requires Twilio credentials; the related endpoints are not usable without them.

## Run the App

From the repository root, start the backend and frontend together:

```powershell
npm run dev
```

Open <http://localhost:3000>. The API health response is available at <http://localhost:5005/>. A successful response from the health endpoint confirms the server is responding; check the backend logs for the separate MongoDB connection status.

To run either side on its own:

```powershell
npm run dev:backend
npm run dev:frontend
```

To create a production frontend build:

```powershell
npm run build
```

## API Overview

The API routes are mounted under `/auth`.

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| `POST` | `/auth/register` | Public | Register an account |
| `POST` | `/auth/login` | Public | Log in and receive a JWT |
| `POST` | `/auth/logout` | Public | Client-side logout acknowledgement |
| `GET` | `/auth/recipe` | JWT required | List recipes |
| `POST` | `/auth/recipe` | JWT required | Create a recipe |
| `PUT` | `/auth/recipe/:id` | JWT required | Update a recipe |
| `DELETE` | `/auth/recipe/:id` | JWT required | Delete a recipe |
| `POST` | `/auth/recipe/:id/reviews` | JWT required | Add a recipe review |
| `GET` | `/auth/searchRecipes/:key` | Public | Search recipes |
| `GET` | `/auth/likedRecipes` | JWT required | List liked recipes |
| `POST` | `/auth/likedRecipes/:id` | JWT required | Like a recipe |
| `DELETE` | `/auth/removeLiked/:id` | JWT required | Remove a liked recipe |

For protected routes, send the token returned by login in the `Authorization` header using the format expected by the backend middleware (`Bearer <token>`). Consult the route and controller code for request body fields and response details.

## Deployment and Verification

Deployment configuration is maintained in the root and app-level deployment files. Set production environment variables in the hosting provider rather than committing secrets. The frontend build command is `npm run build`.

### API Verification

Import [the Postman collection](postman/Food-Recipes-API.postman_collection.json) into Postman and run it against a disposable test database. It defaults to `http://localhost:5005`. Newman can run the same collection from the repository root:

```powershell
npx --yes newman run postman/Food-Recipes-API.postman_collection.json --reporters cli
```

Verified locally on 2026-12-10: registration, login, recipe create/read/update/delete, and post-delete confirmation all passed (7 requests, 7 assertions, 0 failures). Separate protected-route checks returned `401` without a token and `403` for an invalid token. The configured backend MongoDB Atlas database accepted the test recipe operations; the collection deletes that recipe after the checks. It creates a unique test account, which remains because the API has no account-deletion route. Do not run this collection against production data.

### Screenshots

![Food Recipes home page](screenshots/homepage.png)
![Food Recipes carousel slide](screenshots/homepage-carousel.png)

Captured from the locally running application at two carousel states.

### Production Status

The deployed frontend at `https://candid-capybara-1c0045.netlify.app/` returned HTTP 200 during a read-only check. The backend URL currently configured in the frontend, `https://food-recipes-1-fo4m.onrender.com`, returned the React HTML shell rather than the API health response. Another previously documented backend, `https://recipes-order.onrender.com`, returned the expected JSON at `/`, but its public recipe search route returned HTTP 500 both with and without the frontend Origin header. Production API behavior and production database connectivity are therefore **not verified**. Do not treat a frontend HTTP 200 or an API root response as proof that production CRUD works.

### Code0 and Independent Verification

No Code0 prompt/output log or attribution record is present in this repository, so this README does not assign specific code changes to Code0 or claim it was not used. The checks above were independently run against the local API using Postman-compatible Newman and direct HTTP requests; they are evidence of the tested behavior, not evidence about the origin of the code. Add a specific Code0 contribution summary only when its actual use can be documented.
