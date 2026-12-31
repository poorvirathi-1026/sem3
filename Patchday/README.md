# Patchday — repair tracker
## Run
1. Install Node.js 20+ and MongoDB Community Server (or use Atlas).
2. Open this folder in VS Code terminal.
3. Run `npm install`.
4. Copy `.env.example` to `.env` and set MONGODB_URI if using Atlas.
5. Run `npm start`, then open http://localhost:3000.

MongoDB must be running for database and GraphQL routes. Restart server after starting MongoDB. Event loop route and static pages work without MongoDB.
## Practical mapping
- EventEmitter greet/exit and event loop: GET /api/events (actual ordering can vary).
- fs CRUD: repair notes in notes.json, via GET/POST/PUT/DELETE /api/notes.
- HTTP createServer requirement: see http-demo.js (separate native HTTP server, port 3001).
- GraphQL: /graphql (query repairs; mutation addRepair).
- Express CRUD: /api/repairs; /api/students routes also support GET/POST/PUT/DELETE.
- Express static pages: /, /about, /contact.
- MongoDB studentDB.students: POST /api/students/seed inserts five records only when empty; GET /api/students returns ages >20; PUT /api/students/Asha with JSON {"age":22}; DELETE /api/students/Asha.
Do not commit .env or real credentials. This is a classroom demo, not production; no authentication.
