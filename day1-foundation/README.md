# Day 1 (Wed) — Backend: Tables + Config + Scales CRUD

## LEARN (1 hour)

### Required Knowledge
- Express.js route handling (app.get, app.post, req.params, res.json)
- SQLite via better-sqlite3 (.prepare, .run, .get, .all)
- REST conventions (GET = read, POST = create, 200/201/400/404 status codes)
- JSON.parse / JSON.stringify for storing arrays in SQLite TEXT columns

### Free Resources (read in this order)
1. **Express basics** (15 min):
   https://expressjs.com/en/starter/hello-world.html
   → Hello World + Basic Routing pages

2. **better-sqlite3 API** (15 min):
   https://github.com/WiseLibs/better-sqlite3/blob/master/docs/api.md
   → Focus on: .prepare(), .run(), .get(), .all()

3. **MDN — Express routes** (15 min):
   https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Server-side/Express_Nodejs/routes
   → Route parameters, HTTP methods, status codes

4. **Study existing server.js** (15 min):
   Open `Backend-API-Sandbox/server.js` (93 lines). Read every line.
   Your new code follows the EXACT same pattern as the `projects` endpoints.

---

## CODE (1 hour)

### File: `Backend-API-Sandbox/server.js`

Write these yourself after line 25 (after the projects table):

1. **CREATE TABLE `scales`** — columns: id (INTEGER PK AUTOINCREMENT), name (TEXT UNIQUE), intervals (TEXT for JSON array)

2. **CREATE TABLE `config`** — columns: key (TEXT PK), value (TEXT for JSON blob)

3. **CREATE TABLE `effect_presets`** — columns: id (INTEGER PK AUTOINCREMENT), name (TEXT UNIQUE), type (TEXT), params (TEXT for JSON object)

4. **Seed scales** — INSERT OR IGNORE the 5 scales: chromatic, major, minor, pentatonic, blues

5. **Seed config** — INSERT OR IGNORE 4 keys: "channels", "toneMap", "noteFreq", "playlistTracks" (values = JSON.stringify of the hardcoded data from constants.ts and Browser.tsx)

6. **Seed effect_presets** — INSERT OR IGNORE 4 defaults: reverb, delay, eq, compressor

7. **GET /api/config** — query all rows from config table, build response object with parsed JSON values

8. **GET /api/scales** — query all scales, parse intervals from JSON string

9. **GET /api/scales/:name** — query by name, return 404 if not found

10. **POST /api/scales** — validate { name, intervals }, INSERT, return 201

### Test with curl
```bash
node server.js
curl http://localhost:3000/api/config
curl http://localhost:3000/api/scales
curl http://localhost:3000/api/scales/major
curl -X POST http://localhost:3000/api/scales \
  -H "Content-Type: application/json" \
  -d '{"name":"dorian","intervals":[0,2,3,5,7,9,10]}'
```

### Deliverable
- 4 working endpoints on localhost
- Git commit + push (Render auto-deploys)
