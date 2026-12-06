# Movie Night Matcher

**Friends join a shared room → swipe movies → keep going until everyone matches on the same one.**

Real-time multiplayer movie night picker built with **React**, **Firebase** (Auth + Firestore), and the **TMDB API**.

---

## Features

- **Create / Join rooms** with short 6-character codes
- **Anonymous auth** (no accounts needed) + display names
- **Swipe interface** (drag cards or use ♥ / ✕ buttons)
- **Real-time sync** – everyone sees likes progress live
- **Match reveal** when *all* members like the same movie
- **Streaming providers** (Netflix, Disney+, etc.) via TMDB / JustWatch
- Clean, mobile-first dark UI

---

## Quick start

### 1. Clone & install

```bash
cd movie-night-matcher
npm install
```

### 2. Get API keys

**TMDB (free)**  
1. Create an account at https://www.themoviedb.org  
2. Settings → API → Request an API key  
3. Copy the **API Key (v3 auth)**

**Firebase (free Spark plan is enough)**  
1. Go to https://console.firebase.google.com  
2. Create a project → Add a web app  
3. Copy the config object  
4. Enable **Anonymous** authentication (Authentication → Sign-in method)  
5. Create a **Firestore** database (start in test mode for development)  
6. (Optional) security rule:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /rooms/{roomId} {
      allow read, write: if request.auth != null;
    }
  }
}
```

### 3. Configure environment

```bash
cp .env.example .env
```

Fill in:

```
VITE_TMDB_API_KEY=...
VITE_FIREBASE_API_KEY=...
VITE_FIREBASE_AUTH_DOMAIN=...
VITE_FIREBASE_PROJECT_ID=...
VITE_FIREBASE_STORAGE_BUCKET=...
VITE_FIREBASE_MESSAGING_SENDER_ID=...
VITE_FIREBASE_APP_ID=...
```

### 4. Run

```bash
npm run dev
```

Open two browser windows (or one normal + one private) and join the same room code to test multiplayer.

---

## How it works

```
Home → Create room (or Join with code)
     → Lobby (share code, host starts)
     → Swipe deck (each person votes independently)
     → When every member likes the same movie → Match reveal
     → Show poster + streaming providers
```

### Data model (Firestore rooms/{code})

- code, hostId
- members: { [uid]: { name, joinedAt } }
- status: waiting | swiping | matched
- movieQueue: number[] (TMDB IDs)
- votes: { [movieId]: { [uid]: "like" | "dislike" } }
- matchedMovieId
- createdAt

A match is detected the moment every current member has a "like" on the same movie.

---

## Project structure

```
src/
├── components/
│   ├── MovieCard.tsx          # Swipeable card (framer-motion)
│   ├── MatchReveal.tsx        # Celebration + streaming info
│   └── StreamingProviders.tsx
├── hooks/
│   ├── useAuth.ts
│   └── useRoom.ts
├── lib/
│   ├── firebase.ts
│   ├── tmdb.ts
│   └── rooms.ts
├── pages/
│   ├── Home.tsx
│   └── Room.tsx
├── types/
└── App.tsx
```

---

## Deploy

Any static host (Vercel, Netlify, Firebase Hosting, Cloudflare Pages):

```bash
npm run build
# deploy dist/
```

Add the same environment variables in the hosting dashboard.

---

Enjoy your movie night! 🍿
