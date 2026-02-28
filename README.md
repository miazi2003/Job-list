# qtec-job

Monorepo containing client and server for production-ready website.

## Structure

```
client/  - React front end
server/  - Express backend
```

Each folder includes its own `README.md` with setup instructions.

## Production build

1. Build client:
   ```bash
   cd client
   npm run build
   ```
2. Serve static files with server or a CDN. You can configure Express to serve `client/build` in production.

3. Configure environment variables as needed (`.env` in server).

4. Deploy both folders to your chosen platform (Heroku, Vercel, AWS, etc.).
