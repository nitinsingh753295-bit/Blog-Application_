# BlogSpace

A responsive full-stack blog application built with HTML, CSS, vanilla JavaScript, Express, MongoDB/Mongoose and JWT authentication.

## Features
- User registration and login with hashed passwords
- JWT-protected profile and dashboard APIs
- Create, read, update and delete blog posts
- Public blog feed and individual blog pages
- Authenticated users can manage only their own posts
- Responsive existing frontend

## Requirements
- Node.js 18 or newer
- MongoDB database (local MongoDB or MongoDB Atlas)

## Run locally
1. Install dependencies: `npm install`
2. Copy `.env.example` to `.env`.
3. Set `MONGODB_URI` to your MongoDB connection string.
4. Set `JWT_SECRET` to a long, unique random value.
5. Start: `npm start`
6. Open `http://localhost:3000`.

## API
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me` (Bearer token)
- `GET /api/blogs`
- `GET /api/blogs/:id`
- `GET /api/my-blogs` (Bearer token)
- `POST /api/blogs` (Bearer token)
- `PUT /api/blogs/:id` (Bearer token; author only)
- `DELETE /api/blogs/:id` (Bearer token; author only)

## Render deployment
Create a Render **Web Service** from this repository. Use build command `npm install` and start command `npm start`. Add environment variables `MONGODB_URI` and `JWT_SECRET` in the Render dashboard. Render supplies `PORT` automatically. Make sure your MongoDB Atlas Network Access permits the deployed service to connect (for a quick test you can allow `0.0.0.0/0`, then tighten access where possible).

Do not commit `.env` or share database credentials.
