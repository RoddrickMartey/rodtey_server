# Rodtey Server

This is the backend API for the Rodtey marketplace.

## Running locally

1. Copy the example env file:

```bash
cp .env.example .env
```

2. Update `.env` with your database and service credentials.

3. Install dependencies and start the server:

```bash
npm install
npm run dev
```

## Environment variables

```env
PORT=5000
CLIENT_URL=http://localhost:5173
DATABASE_URL=postgresql://username:password@localhost:5432/rodtey
JWT_ACCESS_SECRET=replace_with_a_strong_secret
JWT_REFRESH_SECRET=replace_with_a_strong_secret
PAYSTACK_SECRET_KEY=replace_with_your_paystack_secret_key
CLOUDINARY_CLOUD_NAME=replace_with_your_cloudinary_cloud_name
CLOUDINARY_API_KEY=replace_with_your_cloudinary_api_key
CLOUDINARY_API_SECRET=replace_with_your_cloudinary_api_secret
NODE_ENV=development
```

## Notes

- The backend uses Prisma and requires `DATABASE_URL` to connect to Postgres.
- Copy `rodtey_server/.env.example` before running locally.
- Ensure the frontend uses the correct `VITE_API_URL` and `VITE_SOCKET_URL`.
