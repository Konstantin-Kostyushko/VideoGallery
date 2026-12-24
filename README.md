# Video Gallery API

A TypeScript REST API for uploading videos, finding recordings by their original names and managing access. Express handles HTTP requests, Multer processes uploads and TypeORM stores metadata in PostgreSQL.

[Entry point](src/index.ts) · [Upload handler](src/modules/video/video.controller.ts) · [Permission service](src/modules/permission/permission.service.ts) · [Database diagram](https://drawsql.app/innowise-group-1/diagrams/videogallery)

## Follow an upload

1. The [video router](src/modules/video/video.routes.ts) checks authentication and accepts one multipart file named `video`.
2. The [video service](src/modules/video/video.service.ts) records the original name and the server-generated filename.
3. The controller passes the video ID, authenticated user ID and `operationType` form field to the permission service.

Search by **original name** and use the **stored filename** for deletion.

## Local setup

Install Node.js with npm and create a PostgreSQL development database with a dedicated local user.

~~~sh
git clone https://github.com/Konstantin-Kostyushko/VideoGallery.git
cd VideoGallery
npm install
~~~

Create a local `.env` in the repository root. Replace the placeholders with your database credentials and two distinct random secrets. Keep this file out of Git.

~~~dotenv
TYPEORM_CONNECTION=postgres
TYPEORM_HOST=localhost
TYPEORM_PORT=5432
TYPEORM_USERNAME=video_gallery
TYPEORM_PASSWORD=replace_with_local_password
TYPEORM_DATABASE=video_gallery
JWT_ACCESS_SECRET=replace_with_random_access_secret
JWT_REFRESH_SECRET=replace_with_random_refresh_secret
JWT_ACCESS_TIME=15m
JWT_REFRESH_TIME=7d
~~~

Run `npm run dev` for automatic restarts or `npm start` for a single run. Open [Swagger UI](http://localhost:8080/api-docs/) or try the collection endpoint from another terminal.

~~~sh
curl -i http://localhost:8080/video/
~~~

## Route guide

| Request | Purpose |
| --- | --- |
| POST /auth/sign-up and /auth/sign-in | Register and sign in |
| POST /auth/refresh-tokens and /auth/logout | Refresh tokens or sign out |
| GET /video/ | List videos |
| GET /video/:originalName | Find matching uploads |
| POST /video/ | Upload a video as an authenticated user |
| DELETE /video/:fileName | Request deletion by stored filename |

See the [user routes](src/modules/user/user.routes.ts) and [permission routes](src/modules/permission/permission.routes.ts) for account and access operations. Run `npm run eslint` to lint the source.
