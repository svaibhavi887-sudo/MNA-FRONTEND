# M&A Conquest – Frontend

GitHub Pages frontend for Shri Ram M&A Conquest Finance Wordle.

## ⚠️ One-Time Setup: Point to Your Backend

Before deploying, open **both** `index.html` and `admin.html` and replace:

```js
const BACKEND_URL = "https://YOUR-APP-NAME.onrender.com";
```

with your actual Render backend URL, e.g.:

```js
const BACKEND_URL = "https://conquest-backend-xxxx.onrender.com";
```

This appears near the bottom of each file inside a `<script>` tag.

---

## Deploy to GitHub Pages

1. Make sure you've updated `BACKEND_URL` in both HTML files (above)
2. Push this folder to a **new GitHub repo** (e.g. `conquest-frontend`)
3. Go to repo **Settings → Pages**
4. Set Source: **Deploy from a branch** → `main` → `/ (root)`
5. Click **Save**
6. Your game URL will be: `https://YOUR-USERNAME.github.io/conquest-frontend/`

Share `index.html` URL with all 10 teams.  
Use `admin.html` URL yourself to host the game.

---

## URLs after deployment

| Page       | URL                                                        |
|------------|------------------------------------------------------------|
| Game       | `https://YOUR-USERNAME.github.io/conquest-frontend/`       |
| Admin      | `https://YOUR-USERNAME.github.io/conquest-frontend/admin.html` |

---

## How to Play

1. Teams open the game URL and enter their team name
2. Host opens admin URL, enters the admin key, clicks **▶ Start Game**
3. 5-second countdown → all teams get the same hidden finance word
4. Guess the 5-letter word in 6 attempts within 2 minutes
5. Scoring: `100 - (extra_guesses × 10) - seconds_taken`
6. 3 rounds, cumulative leaderboard
