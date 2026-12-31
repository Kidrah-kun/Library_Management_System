# Library management system

A full-stack lending application with a React and Redux client, Express API and MongoDB persistence. The catalog, accounts and loans share a single API under `/api/v1`.

## Trace a loan

1. Follow a sign-in request from the [client actions](client/src/store/actions/authActions.js) through the [Axios instance](client/src/api/axiosInstance.js).
2. Review how the [server routes](server/routes/) separate account, book, borrowing and user operations.
3. Compare the [record models](server/models/) with the [service jobs](server/services/) responsible for notifications and account cleanup.

## Configure the server

Use Node.js, npm and an isolated MongoDB instance. The [database module](server/database/db.js) explicitly selects `library_management_system`. Create the `server/config/` directory and a local `config.env` file inside it. Keep credentials out of Git and use a development mailbox for OTP and reset messages.

| Area | Configuration |
| --- | --- |
| HTTP and database | `PORT=4000`, `FRONTEND_URL=http://localhost:5173`, `MONGO_URI` pointing to a test MongoDB instance |
| Sessions | `JWT_SECRET_KEY`, `JWT_EXPIRE`, `COOKIE_EXPIRE` |
| Image uploads | `CLOUDINARY_CLIENT_NAME`, `CLOUDINARY_CLIENT_API`, `CLOUDINARY_CLIENT_SECRET` |
| Email | `SMTP_SERVICE`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_MAIL`, `SMTP_PASSWORD` |

## Start both processes

Run each block in its own terminal from the repository root.

```sh
cd server
npm ci
npm run dev
```

```sh
cd client
npm ci
npm run dev
```

Open [localhost:5173](http://localhost:5173). The client expects port 4000 while the server falls back to 3000, so set `PORT=4000` explicitly. Verify the connection by signing in with a test account and reloading the page.
