# TRIVIA BUZZER

A mobile-first, real-time house-trivia buzzer. Static frontend (GitHub Pages) + Firebase Realtime Database + anonymous Firebase Authentication.

## What's included

- Separate host and player screens
- Six-character room codes and shareable join links
- Live player roster and buzz order
- One buzz per player per round
- Atomic position assignment using a Realtime Database transaction
- Host lock/unlock and next-question reset
- Arcade-style red buzzer, sound effect, and mobile vibration where supported
- Realtime Database security rules

## 1. Create and configure Firebase

1. Open [Firebase Console](https://console.firebase.google.com/) and create a project.
2. In the project, add a **Web app**. Registering the app does not require enabling Hosting.
3. Copy the web app configuration shown by Firebase.
4. Go to **Build → Authentication → Get started → Sign-in method** and enable **Anonymous**.
5. Go to **Build → Realtime Database → Create Database**. Choose a region close to your players. Start in **locked mode**.
6. Copy the database URL shown on the Realtime Database page. It usually looks like `https://YOUR-PROJECT-DEFAULT-rtdb.REGION.firebasedatabase.app` or `https://YOUR-PROJECT.firebaseio.com`.
7. Open `firebase-config.js` in this project and replace all `PASTE_...` values with the values from **Project settings → General → Your apps**. Set `databaseURL` to the exact URL shown on the Realtime Database page.
8. In Realtime Database → **Rules**, replace the rules with the contents of `database.rules.json`, then click **Publish**.

Do not use Firebase's temporary test-mode rules for a public website.

## 2. Publish on GitHub Pages

1. Create a new GitHub repository, for example `trivia-buzzer`.
2. Upload `index.html`, `firebase-config.js`, and `database.rules.json` to the repository root.
3. Commit the files to the `main` branch.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then save.
7. Wait for GitHub Pages to publish. Your site will be at `https://YOUR-USERNAME.github.io/trivia-buzzer/`.

If you use a custom domain, make sure the site is served over HTTPS. Firebase web SDKs require a secure context (localhost is also supported for local testing).

## 3. Play a game

1. Open your published site on the host's device.
2. Tap **Create Host Room**. Keep this browser/device open as the host dashboard.
3. Copy the **Player Link** or share the six-character room code.
4. Players open the link on their phones, enter their names, and tap **Join the Game**.
5. The host can lock the buzzer at any time. Tap **Next Question** to clear the order and reopen the buzzer.

The host identity is tied to the anonymous Firebase session in the browser that created the room. Keep the host browser's site data intact; clearing browser data can remove that anonymous identity and prevent host recovery. Do not share the host dashboard URL with players.

## 4. Test before game night

- Open the host page in one browser.
- Open the player link in two private/incognito windows or two phones.
- Join with two different names.
- Tap the buzzer on both devices and verify the order is consistent.
- Lock the buzzer and verify further taps are rejected.
- Reset and verify the next round starts at position 1.

## Notes and limitations

- This is designed for a friendly private game night, not a high-stakes competition. The transaction assigns a single ordered sequence at the database, but a determined user with developer tools could attempt to tamper with client-side requests. For a tamper-resistant competitive system, move buzz assignment into a trusted server endpoint (for example, a Cloud Function) and protect it with App Check/rate limiting.
- Anyone who knows a room code can attempt to join it. Share codes privately.
- Anonymous sign-in creates a temporary Firebase identity. It does not require players to create accounts.
- Room cleanup is manual in this starter version. Old rooms remain in the database until deleted from the Firebase console. For occasional use, delete old room nodes periodically.
- The frontend uses the Firebase JavaScript SDK from Google's CDN; no build step or package manager is needed.

## Files

- `index.html` — entire app UI and client logic
- `firebase-config.js` — your Firebase web app settings
- `database.rules.json` — Realtime Database access rules
