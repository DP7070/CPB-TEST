# CPB Events — Complete Setup Guide

## What you're building
A full web app for CMC's CPB that replaces the Google Forms system.
Students log in with @cmc.edu Google accounts, sign up for events (FCFS or raffle),
get confirmation emails with one-click cancellation, and auto-promoted from waitlists.
Directors have a portal to create events and view rosters.

---

## Step 1 — Create a Firebase Project

1. Go to https://console.firebase.google.com
2. Click **Add project** → name it `cpb-events`
3. Disable Google Analytics (not needed)
4. Click **Create project**

---

## Step 2 — Enable Firebase Services

### Authentication
1. In Firebase Console → **Authentication** → **Get started**
2. Click **Sign-in method** → **Google** → Enable
3. Set Project support email to your CPB email
4. Under **Authorized domains**, add your deployed URL later

### Firestore Database
1. Firebase Console → **Firestore Database** → **Create database**
2. Choose **Start in production mode**
3. Pick region: `us-west2` (closest to Claremont, CA)

### Hosting
1. Firebase Console → **Hosting** → **Get started** (follow the wizard, just click through)

---

## Step 3 — Get your Firebase Config

1. Firebase Console → **Project Settings** (gear icon) → **General**
2. Scroll to **Your apps** → Click **</>** (Web app)
3. Name it `CPB Events Web`, click **Register app**
4. Copy the config object — it looks like:

```js
const firebaseConfig = {
  apiKey: "AIza...",
  authDomain: "cpb-events.firebaseapp.com",
  projectId: "cpb-events",
  storageBucket: "cpb-events.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123:web:abc123"
};
```

5. Open `public/js/config.js` and paste your values in.

---

## Step 4 — Set Up Resend (Email)

1. Go to https://resend.com → Sign up (free: 3,000 emails/month)
2. **Domains** → Add domain → Follow DNS verification for your domain
   - If you don't have a domain, use https://resend.com/onboarding to get a free @resend.dev address for testing
3. **API Keys** → Create API Key → copy it

---

## Step 5 — Install Firebase CLI & Deploy

```bash
# Install Firebase CLI
npm install -g firebase-tools

# Log in
firebase login

# In your project folder
cd cpb-app
firebase use --add   # select your cpb-events project

# Install function dependencies
cd functions
npm install
cd ..

# Set your Resend API key as a Firebase secret
firebase functions:config:set resend.key="re_YOUR_KEY_HERE"
firebase functions:config:set resend.from="CPB Events <events@yourdomain.com>"
firebase functions:config:set app.url="https://cpb-events.web.app"

# Deploy everything
firebase deploy
```

Firebase will give you a URL like `https://cpb-events.web.app`.

---

## Step 6 — Make yourself a Director

After deploying, sign in to the app with your @cmc.edu account.
Then in **Firebase Console → Firestore**:

1. Browse to `users` collection
2. Find your document (it's your Firebase UID)
3. Click the document → **Edit** → Add field:
   - Field: `isDirector`  Type: `boolean`  Value: `true`
4. Save

Now when you reload the app, you'll see the **Director Portal** in the nav.

You can also mark other directors the same way, or build an admin panel later.

---

## Step 7 — Add Firestore Indexes

Some queries need composite indexes. Firebase will prompt you in the console
when a query fails — just click the link it provides to auto-create the index.

The most common ones needed:
- `events`: `status ASC, eventDate ASC`
- `events/{id}/registrations`: `status ASC, createdAt ASC`
- `events/{id}/registrations`: `status ASC, waitlistPosition ASC`
- `userRegistrations`: `uid ASC, createdAt DESC`

---

## File Structure

```
cpb-app/
├── public/
│   ├── index.html          ← Login page
│   ├── events.html         ← Student events listing
│   ├── my-events.html      ← Student's registrations
│   ├── director.html       ← Director portal
│   ├── action.html         ← Email cancel/action handler
│   ├── css/
│   │   └── shared.css      ← All shared styles
│   └── js/
│       ├── config.js       ← 🔧 YOUR FIREBASE CONFIG GOES HERE
│       └── app.js          ← Shared auth + utilities
├── functions/
│   ├── package.json
│   └── src/
│       └── index.js        ← All Cloud Functions (signup, cancel, email, raffle)
├── firebase.json
└── firestore.rules
```

---

## How Each Feature Works

### FCFS Signup
Student clicks Sign Up → `signupForEvent` Cloud Function runs →
checks capacity → if space: marks `accepted`, sends confirmation email with cancel link →
if full: checks waitlist capacity → if space: marks `waitlist`, sends waitlist email

### DOS Driver Priority (FCFS)
If `requiresDriver: true` on event, DOS-certified users bypass the full check
and get accepted even when the regular queue is full (up to capacity).

### Raffle
Student clicks Enter Raffle → marked as `pending`, no email yet →
Director clicks Draw Winners in portal → `drawRaffleWinners` function shuffles pool,
pulls DOS drivers first, assigns accepted/waitlist/rejected → emails all entrants

### Cancellation via Email
Confirmation email contains a one-click cancel link →
`action.html?action=cancel&token=xxx&event=yyy` →
`cancelViaToken` Cloud Function validates token → removes registration →
if someone was on waitlist, promotes them and emails them

### Automatic Waitlist Promotion
Happens inside `doCancellation` transaction → queries first waitlist entry →
updates their status to `accepted` → emails them their promotion

---

## Customization

### Change waitlist size per event
Set in the **Create Event** form — the `Waitlist Size` field (default 5)

### Change email sender name/address
Update `firebase functions:config:set resend.from="..."` and redeploy

### Add more directors
In Firestore console, set `isDirector: true` on their user document

### Events that need no waitlist
Set **Waitlist Size** to `0` when creating the event

---

## Local Development

```bash
# Start local emulators (functions + firestore + hosting)
firebase emulators:start

# App will be at http://localhost:5000
# Functions at http://localhost:5001
# Firestore UI at http://localhost:4000
```

Note: Google Auth won't work locally with `localhost` —
add `localhost` to authorized domains in Firebase Auth settings for local testing.
