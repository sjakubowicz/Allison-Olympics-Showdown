# Allison's Olympics Showdown

A real-time schedule, team roster, scoreboard, and leaderboard for the party —
built so every guest's phone stays in sync automatically.

This is a normal website (React + Vite) that stores its data in a Firebase
Firestore database in real time, instead of the Claude-artifact-only storage
used earlier. **GitHub** hosts the code. **Firebase** hosts the live site and
the real-time database. Neither costs anything at this scale — the free tiers
comfortably cover a one-day party with a few dozen guests.

---

## 1. One-time setup

You'll need:
- [Node.js](https://nodejs.org) 18 or newer installed
- A free [GitHub account](https://github.com)
- A free [Firebase account](https://firebase.google.com) (uses your Google login)

### Create the Firebase project

1. Go to [console.firebase.google.com](https://console.firebase.google.com) → **Add project** → give it any name (e.g. `allisons-olympics`) → finish the wizard (you can decline Google Analytics).
2. In the left sidebar: **Build → Firestore Database → Create database**. Choose **Start in production mode**, pick any region, click **Enable**.
3. In the left sidebar: **Project settings** (gear icon) → scroll to **Your apps** → click the **</>** (web) icon → give it a nickname → **Register app**. You *don't* need Firebase Hosting checked at this step.
4. Copy the `firebaseConfig` object it shows you — you'll need it in step 3 below.

### Get the code

1. Unzip the project folder you downloaded from this chat.
2. Open a terminal in that folder.
3. Open `src/firebase.js` and replace the placeholder values with the real ones from your `firebaseConfig`:

   ```js
   const firebaseConfig = {
     apiKey: "AIza...",
     authDomain: "allisons-olympics.firebaseapp.com",
     projectId: "allisons-olympics",
     storageBucket: "allisons-olympics.appspot.com",
     messagingSenderId: "123456789",
     appId: "1:123456789:web:abcdef",
   };
   ```

4. Also open `.firebaserc` and `.github/workflows/deploy.yml` and replace `YOUR_PROJECT_ID` with your actual Firebase project ID (the `projectId` value above).

### Install dependencies

```bash
npm install
```

### Try it locally

```bash
npm run dev
```

Open the URL it prints (usually `http://localhost:5173`). Everything should work exactly like the version in this chat, except it's now a real, standalone site.

---

## 2. Put the code on GitHub

```bash
git init
git add .
git commit -m "Olympics showdown site"
```

Create a new empty repository on [github.com/new](https://github.com/new) (don't initialize it with a README), then:

```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git branch -M main
git push -u origin main
```

GitHub now has your code. It's not live on the internet yet — that's Firebase Hosting's job.

---

## 3. Deploy the site with Firebase Hosting

Install the Firebase CLI once, globally:

```bash
npm install -g firebase-tools
firebase login
```

This opens a browser to log in with the same Google account you used for the Firebase project.

Then, from the project folder:

```bash
npm run build
firebase deploy
```

The CLI will print your live URL — something like:

```
https://allisons-olympics.web.app
```

**That's the link you share with guests.** Send it in your party group chat or text.

### Lock down the database

The included `firestore.rules` file allows anyone with the link to read and write party data (no login required — simplest for guests). Deploy those rules once:

```bash
firebase deploy --only firestore:rules
```

### Making changes later

Whenever you edit the schedule defaults, styling, etc. in the code:

```bash
npm run build
firebase deploy
```

---

## 4. (Optional) Auto-deploy on every GitHub push

A workflow file is already included at `.github/workflows/deploy.yml` — it rebuilds and redeploys automatically whenever you push to `main`. To turn it on:

1. Generate a service account key: `firebase init hosting:github` (run once, follow the prompts — it can set this up for you automatically, including the GitHub secret).
2. Or manually: Firebase Console → Project settings → **Service accounts** → **Generate new private key** → in your GitHub repo, go to **Settings → Secrets and variables → Actions** → add a secret named `FIREBASE_SERVICE_ACCOUNT` with the full contents of that JSON file.

After that, `git push` alone will update the live site.

---

## Notes

- **Multiple parties from one deployment:** the app reads a `?party=` URL parameter, so `https://your-site.web.app/?party=allison2026` and `?party=test` are two totally separate datasets. Everyone needs the exact same link (including the `?party=...` part, if you use one) to see the same data.
- **Cost:** Firebase's free "Spark" plan includes generous daily quotas for Hosting and Firestore — a single-day party is nowhere close to the limit.
- **After the party:** since the database rules are open (no login), consider deleting the Firestore data, or the whole Firebase project, once you're done — otherwise the link stays writable indefinitely.
- **Local-only testing:** `npm run dev` never touches your live deployed site — it's just for previewing changes before you deploy them.
