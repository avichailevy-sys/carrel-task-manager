# Carrel — standalone deploy guide

A single static file (`index.html`). No build step, no server. It runs in the browser and writes
directly to your Google Calendar via Google's API, so reminders fire natively from Google's apps.

## 1. Put it on GitHub Pages
1. Create a new GitHub repo, e.g. `carrel`.
2. Add `index.html` to it (drag-drop in the GitHub web UI is fine).
3. Repo **Settings → Pages → Source: Deploy from a branch → `main` / root → Save**.
4. After a minute it's live at `https://<your-username>.github.io/carrel/`.
   (Same pattern as your midrash-core and geniza-viewer pages.)

## 2. One-time Google setup (lets the app write to your calendar)
Do this once. The app's **⚙ Setup** panel repeats these steps and shows the exact origin to paste.
1. [Google Cloud Console](https://console.cloud.google.com/) → create a project.
2. **APIs & Services → Library →** enable **Google Calendar API**.
3. **OAuth consent screen →** External → add your own email under **Test users**.
4. **Credentials → Create credentials → OAuth client ID →** type **Web application**.
5. **Authorized JavaScript origins →** add your Pages origin exactly, e.g.
   `https://<your-username>.github.io`  (origin only — no path).
   For local testing you can also add `http://localhost:8000`.
6. Copy the **Client ID** → open the app → **⚙ Setup** → paste it → **Connect**.

## 3. Use it
- **Connect Google** (top right) once per session — Google issues a short-lived token.
- **📅** on any dated item → the event is created in your primary calendar immediately.
  - Has a time → timed event + 30-min popup reminder.
  - Date only → all-day event with your default reminder.
- Add to your phone home screen (Share → Add to Home Screen) for app-like access.

## Notes / honest limits
- Task list is stored in this browser (localStorage), so it's per-device for now.
  Next step if you want cross-device sync: back it with Google Tasks (a v2).
- The Client ID lives only in your browser. There's no client secret (browser OAuth doesn't use one).
- While the OAuth app is in "testing", tokens work for you (the test user) and expire after ~1 hour;
  just click Connect again. Publish the consent screen later if you want longer-lived sessions.

