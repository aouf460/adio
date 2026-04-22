# ADIO Logo Wall

A MERN application for collecting participant photos or signatures, approving them in an admin console, and showing approved submissions on a custom-resolution LED wall. The wall floats approved media until an admin launches the finale, where the media accelerates and forms the ADIO logo.

## Run

```bash
npm install
npm run dev
```

The app uses MongoDB when `MONGO_URI` is available. If MongoDB is not running, it falls back to local JSON storage in `server/data/db.json` so the experience remains demoable.

## Pages

- Participant upload: `http://localhost:5173/`
- Touchscreen: `http://localhost:5173/#/touch`
- LED wall: `http://localhost:5173/#/wall`
- Admin: `http://localhost:5173/#/admin`

## Environment

Copy `.env.example` to `.env` if you want to change the server port, MongoDB URL, or admin PIN.

```bash
cp .env.example .env
```

The default admin PIN is `adio`.

## LED Wall Sizing

The wall view is responsive and works on non-16:9 displays. You can add width and height query parameters to preview a custom canvas:

```text
/#/wall?w=3840&h=1080
```
