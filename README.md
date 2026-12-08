# 🎯 Where Is The Tank? — Challenge

Find the hidden tanks as fast as you can, then compare your time with other players on the cloud leaderboard.

## 1. Set up the leaderboard database (once, about 5 minutes, free)
1. Go to https://console.firebase.google.com → **Create a project** (you can turn Analytics off).
2. In the left menu: **Build → Realtime Database → Create Database**. Pick a location → **Start in locked mode** → Enable.
3. Open the **Rules** tab, delete everything, paste in the contents of `database.rules.json` → **Publish**.
4. Back on the **Data** tab, copy the URL at the top (for example `https://my-game-default-rtdb.firebaseio.com`).
5. Open `index.html`, search for `PASTE_FIREBASE_URL_HERE` and replace it with that URL.

## 2. Publish on GitHub
1. Create a **public** repo and upload all the files.
2. **Settings → Pages** → Deploy from a branch → `main` / `(root)` → Save.
3. Open `https://<your-username>.github.io/<repo-name>/`.

Scores save the moment a player clicks **Submit to leaderboard**. Players don't need an account.
To delete a score, open it in the Firebase **Data** tab and click the trash icon.
Until the URL is pasted in, the game uses a leaderboard saved in that browser only.
