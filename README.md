# MERN + OAuth Image Search & Multi-Select

Complete project boilerplate and instructions for the internship task you posted.

---

## ✅ Project Overview

Features implemented in this boilerplate:

* OAuth authentication using **Passport.js** (Google, GitHub, Facebook).
* Auth-required routes — only logged-in users can search and view history.
* Backend proxies search requests to **Unsplash** and stores search records in MongoDB.
* `GET /api/top-searches` returns top 5 most frequent search terms across all users.
* Frontend React app: search bar, top-searches banner, 4-column image grid with checkbox overlay, client-side multi-select counter, and user search history.

---

## Repo structure

```
/ (repo root)
├─ /server
│  ├─ package.json
│  ├─ index.js
│  ├─ config/passport.js
│  ├─ models/Search.js
│  ├─ routes/auth.js
│  ├─ routes/search.js
│  ├─ routes/topSearches.js
│  ├─ routes/history.js
│  └─ .env.example
└─ /client
   ├─ package.json
   ├─ src/
   │  ├─ index.jsx
   │  ├─ App.jsx
   │  ├─ services/api.js
   │  ├─ hooks/useAuth.js
   │  ├─ components/LoginButtons.jsx
   │  ├─ components/TopSearchesBanner.jsx
   │  ├─ components/SearchBar.jsx
   │  ├─ components/ImageGrid.jsx
   │  └─ components/HistoryPanel.jsx
   └─ .env.example

README.md
POSTMAN-collection.json
```

---

## Environment / .env (examples)

### server/.env.example

```
PORT=5000
MONGO_URI=mongodb://localhost:27017/image_search_db
SESSION_SECRET=someLongSecret
# OAuth credentials - fill these from providers
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret
FACEBOOK_CLIENT_ID=your_facebook_client_id
FACEBOOK_CLIENT_SECRET=your_facebook_client_secret
# Unsplash
UNSPLASH_ACCESS_KEY=your_unsplash_access_key
# For OAuth callbacks use correct domain + port, example http://localhost:5000
BASE_URL=http://localhost:5000
CLIENT_URL=http://localhost:3000
```

### client/.env.example

```
VITE_API_BASE_URL=http://localhost:5000
```

---

## Server (Express + Passport + Mongoose)

### server/package.json (scripts only)

```json
{
  "name": "image-search-server",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js"
  },
  "dependencies": {
    "axios": "^1.0.0",
    "connect-mongo": "^4.6.0",
    "cors": "^2.8.5",
    "dotenv": "^16.0.0",
    "express": "^4.18.0",
    "express-session": "^1.17.0",
    "mongoose": "^6.0.0",
    "passport": "^0.6.0",
    "passport-facebook": "^3.0.0",
    "passport-github2": "^0.1.12",
    "passport-google-oauth20": "^2.0.0"
  }
}
```

### server/index.js

```js
require('dotenv').config();
const express = require('express');
const session = require('express-session');
const MongoStore = require('connect-mongo');
const mongoose = require('mongoose');
const passport = require('passport');
const cors = require('cors');

const authRoutes = require('./routes/auth');
const searchRoutes = require('./routes/search');
const topSearchesRoutes = require('./routes/topSearches');
const historyRoutes = require('./routes/history');

const app = express();
app.use(express.json());

const CLIENT_URL = process.env.CLIENT_URL || 'http://localhost:3000';
app.use(cors({ origin: CLIENT_URL, credentials: true }));

// DB
mongoose.connect(process.env.MONGO_URI, { useNewUrlParser: true, useUnifiedTopology: true })
  .then(() => console.log('Mongo connected'))
  .catch(err => console.error(err));

// Session
app.use(session({
  secret: process.env.SESSION_SECRET || 'secret',
  resave: false,
  saveUninitialized: false,
  store: MongoStore.create({ mongoUrl: process.env.MONGO_URI }),
  cookie: { maxAge: 1000 * 60 * 60 * 24 } // 1 day
}));

// Passport
require('./config/passport');
app.use(passport.initialize());
app.use(passport.session());

// Routes
app.use('/auth', authRoutes);
app.use('/api/search', searchRoutes);
app.use('/api/top-searches', topSearchesRoutes);
app.use('/api/history', historyRoutes);

// route to get current user
app.get('/api/me', (req, res) => {
  if (!req.user) return res.json({ user: null });
  return res.json({ user: { id: req.user.id, displayName: req.user.displayName, provider: req.user.provider } });
});

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`Server listening on ${PORT}`));
```

### server/config/passport.js

```js
const passport = require('passport');
const GoogleStrategy = require('passport-google-oauth20').Strategy;
const GitHubStrategy = require('passport-github2').Strategy;
const FacebookStrategy = require('passport-facebook').Strategy;

// For this project we store minimal user in session (no separate users collection required)
passport.serializeUser((user, done) => done(null, user));
passport.deserializeUser((obj, done) => done(null, obj));

const BASE_URL = process.env.BASE_URL || 'http://localhost:5000';

passport.use(new GoogleStrategy({
  clientID: process.env.GOOGLE_CLIENT_ID,
  clientSecret: process.env.GOOGLE_CLIENT_SECRET,
  callbackURL: `${BASE_URL}/auth/google/callback`
}, (accessToken, refreshToken, profile, done) => {
  // profile contains id and displayName
  done(null, { id: `google:${profile.id}`, displayName: profile.displayName, provider: 'google' });
}));

passport.use(new GitHubStrategy({
  clientID: process.env.GITHUB_CLIENT_ID,
  clientSecret: process.env.GITHUB_CLIENT_SECRET,
  callbackURL: `${BASE_URL}/auth/github/callback`
}, (accessToken, refreshToken, profile, done) => {
  done(null, { id: `github:${profile.id}`, displayName: profile.displayName || profile.username, provider: 'github' });
}));

passport.use(new FacebookStrategy({
  clientID: process.env.FACEBOOK_CLIENT_ID,
  clientSecret: process.env.FACEBOOK_CLIENT_SECRET,
  callbackURL: `${BASE_URL}/auth/facebook/callback`,
  profileFields: ['id', 'displayName', 'emails']
}, (accessToken, refreshToken, profile, done) => {
  done(null, { id: `facebook:${profile.id}`, displayName: profile.displayName, provider: 'facebook' });
}));
```

---

## MongoDB model

### server/models/Search.js

```js
const mongoose = require('mongoose');

const SearchSchema = new mongoose.Schema({
  userId: { type: String, required: true },
  term: { type: String, required: true, index: true },
  timestamp: { type: Date, default: Date.now }
});

module.exports = mongoose.model('Search', SearchSchema);
```

---

## Routes

### server/routes/auth.js

```js
const express = require('express');
const passport = require('passport');
const router = express.Router();

// Google
router.get('/google', passport.authenticate('google', { scope: ['profile'] }));
router.get('/google/callback', passport.authenticate('google', { failureRedirect: '/' }), (req, res) => {
  res.redirect(process.env.CLIENT_URL || 'http://localhost:3000');
});

// GitHub
router.get('/github', passport.authenticate('github', { scope: ['user:email'] }));
router.get('/github/callback', passport.authenticate('github', { failureRedirect: '/' }), (req, res) => {
  res.redirect(process.env.CLIENT_URL || 'http://localhost:3000');
});

// Facebook
router.get('/facebook', passport.authenticate('facebook'));
router.get('/facebook/callback', passport.authenticate('facebook', { failureRedirect: '/' }), (req, res) => {
  res.redirect(process.env.CLIENT_URL || 'http://localhost:3000');
});

// logout
router.post('/logout', (req, res) => {
  req.logout(() => {
    res.json({ ok: true });
  });
});

module.exports = router;
```

### server/routes/search.js

```js
const express = require('express');
const axios = require('axios');
const Search = require('../models/Search');
const router = express.Router();

function ensureAuth(req, res, next) {
  if (req.user) return next();
  return res.status(401).json({ error: 'Unauthorized' });
}

router.post('/', ensureAuth, async (req, res) => {
  const { term } = req.body;
  if (!term) return res.status(400).json({ error: 'term required' });

  // store search
  await Search.create({ userId: req.user.id, term });

  // call unsplash
  try {
    const resp = await axios.get('https://api.unsplash.com/search/photos', {
      params: { query: term, per_page: 30 },
      headers: { Authorization: `Client-ID ${process.env.UNSPLASH_ACCESS_KEY}` }
    });

    return res.json({ term, total: resp.data.total, results: resp.data.results });
  } catch (err) {
    console.error(err.response?.data || err.message);
    return res.status(500).json({ error: 'Failed to fetch images' });
  }
});

module.exports = router;
```

### server/routes/topSearches.js

```js
const express = require('express');
const Search = require('../models/Search');
const router = express.Router();

// return top 5 terms across all users
router.get('/', async (req, res) => {
  const agg = await Search.aggregate([
    { $group: { _id: '$term', count: { $sum: 1 } } },
    { $sort: { count: -1 } },
    { $limit: 5 }
  ]);
  return res.json({ top: agg.map(a => ({ term: a._id, count: a.count })) });
});

module.exports = router;
```

### server/routes/history.js

```js
const express = require('express');
const Search = require('../models/Search');
const router = express.Router();

function ensureAuth(req, res, next) {
  if (req.user) return next();
  return res.status(401).json({ error: 'Unauthorized' });
}

router.get('/', ensureAuth, async (req, res) => {
  const results = await Search.find({ userId: req.user.id }).sort({ timestamp: -1 }).limit(100);
  res.json({ history: results });
});

module.exports = router;
```

---

## Frontend (React + Vite)

### client/package.json (scripts only)

```json
{
  "name": "image-search-client",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

### client/src/services/api.js

```js
const API_BASE = import.meta.env.VITE_API_BASE_URL || 'http://localhost:5000';

export async function getMe() {
  const res = await fetch(`${API_BASE}/api/me`, { credentials: 'include' });
  return res.json();
}

export async function loginProviderUrl(provider) {
  // redirect user to /auth/:provider
  return `${API_BASE}/auth/${provider}`;
}

export async function postSearch(term) {
  const res = await fetch(`${API_BASE}/api/search`, {
    method: 'POST',
    credentials: 'include',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ term })
  });
  return res.json();
}

export async function getTopSearches() {
  const res = await fetch(`${API_BASE}/api/top-searches`, { credentials: 'include' });
  return res.json();
}

export async function getHistory() {
  const res = await fetch(`${API_BASE}/api/history`, { credentials: 'include' });
  return res.json();
}

export async function logout() {
  const res = await fetch(`${API_BASE}/auth/logout`, { method: 'POST', credentials: 'include' });
  return res.json();
}
```

### client/src/hooks/useAuth.js

```js
import { useEffect, useState } from 'react';
import { getMe } from '../services/api';

export default function useAuth() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    (async () => {
      const { user: u } = await getMe();
      setUser(u);
      setLoading(false);
    })();
  }, []);

  return { user, setUser, loading };
}
```

### client/src/App.jsx (main app)

```jsx
import React, { useState, useEffect } from 'react';
import useAuth from './hooks/useAuth';
import LoginButtons from './components/LoginButtons';
import TopSearchesBanner from './components/TopSearchesBanner';
import SearchBar from './components/SearchBar';
import ImageGrid from './components/ImageGrid';
import HistoryPanel from './components/HistoryPanel';
import { getTopSearches, postSearch, getHistory, logout } from './services/api';

export default function App() {
  const { user, loading } = useAuth();
  const [topSearches, setTopSearches] = useState([]);
  const [images, setImages] = useState([]);
  const [term, setTerm] = useState('');
  const [total, setTotal] = useState(0);
  const [selectedIds, setSelectedIds] = useState(new Set());
  const [history, setHistory] = useState([]);

  useEffect(() => {
    (async () => {
      const t = await getTopSearches();
      setTopSearches(t.top || []);
    })();
  }, []);

  async function handleSearch(q) {
    setTerm(q);
    const resp = await postSearch(q);
    if (resp?.results) {
      setImages(resp.results);
      setTotal(resp.total || resp.results.length);
      // reset selection
      setSelectedIds(new Set());
      // fetch history
      const h = await getHistory();
      setHistory(h.history || []);
      // refresh top searches
      const t = await getTopSearches();
      setTopSearches(t.top || []);
    }
  }

  if (loading) return <div>Loading...</div>;

  if (!user) return <div style={{padding:20}}><h2>Please login to search images</h2><LoginButtons /></div>;

  return (
    <div style={{ maxWidth: 1200, margin: '0 auto', padding: 20 }}>
      <header style={{ display:'flex', justifyContent:'space-between', alignItems:'center' }}>
        <h1>Vibe Image Search</h1>
        <div>
          <span>Signed in as {user.displayName}</span>
          <button onClick={logout} style={{ marginLeft: 10 }}>Logout</button>
        </div>
      </header>

      <TopSearchesBanner topSearches={topSearches} onClickTerm={(t) => handleSearch(t)} />

      <SearchBar onSearch={handleSearch} />

      <div style={{ marginTop: 10 }}>You searched for <strong>{term}</strong> — {total} results.</div>

      <div style={{ marginTop: 10, marginBottom: 6 }}>Selected: {selectedIds.size} images</div>

      <ImageGrid images={images} selectedIds={selectedIds} setSelectedIds={setSelectedIds} />

      <hr />

      <HistoryPanel history={history} />
    </div>
  );
}
```

### client/src/components/LoginButtons.jsx

```jsx
import React from 'react';
import { loginProviderUrl } from '../services/api';

export default function LoginButtons() {
  const openProvider = (p) => { window.location.href = loginProviderUrl(p); };
  return (
    <div>
      <button onClick={() => openProvider('google')}>Sign in with Google</button>
      <button onClick={() => openProvider('github')}>Sign in with GitHub</button>
      <button onClick={() => openProvider('facebook')}>Sign in with Facebook</button>
    </div>
  );
}
```

### client/src/components/TopSearchesBanner.jsx

```jsx
import React from 'react';

export default function TopSearchesBanner({ topSearches = [], onClickTerm }) {
  return (
    <div style={{ display: 'flex', gap: 8, padding: 8, overflowX: 'auto', background: '#f4f4f4', marginTop: 12 }}>
      {topSearches.map(ts => (
        <button key={ts.term} onClick={() => onClickTerm(ts.term)} style={{ padding: '8px 12px', borderRadius: 6 }}>
          {ts.term} ({ts.count})
        </button>
      ))}
    </div>
  );
}
```

### client/src/components/SearchBar.jsx

```jsx
import React, { useState } from 'react';
export default function SearchBar({ onSearch }) {
  const [q, setQ] = useState('');
  return (
    <form onSubmit={e => { e.preventDefault(); if (q.trim()) onSearch(q.trim()); }} style={{ marginTop: 12 }}>
      <input value={q} onChange={e => setQ(e.target.value)} placeholder="Search images (Unsplash)" />
      <button type="submit">Search</button>
    </form>
  );
}
```

### client/src/components/ImageGrid.jsx

```jsx
import React from 'react';

// simple 4-column grid
export default function ImageGrid({ images = [], selectedIds, setSelectedIds }) {
  const toggle = (id) => {
    const next = new Set(selectedIds);
    if (next.has(id)) next.delete(id); else next.add(id);
    setSelectedIds(next);
  };

  return (
    <div style={{ display:'grid', gridTemplateColumns: 'repeat(4, 1fr)', gap: 8, marginTop: 12 }}>
      {images.map(img => (
        <div key={img.id} style={{ position: 'relative', overflow: 'hidden' }}>
          <img src={img.urls.small} alt={img.alt_description} style={{ width: '100%', height: 200, objectFit: 'cover' }} />
          <label style={{ position:'absolute', top:8, left:8, background:'rgba(255,255,255,0.8)', padding:4, borderRadius:4 }}>
            <input type="checkbox" checked={selectedIds.has(img.id)} onChange={() => toggle(img.id)} />
          </label>
        </div>
      ))}
    </div>
  );
}
```

### client/src/components/HistoryPanel.jsx

```jsx
import React from 'react';

export default function HistoryPanel({ history = [] }) {
  return (
    <div>
      <h3>Your search history</h3>
      <ul>
        {history.map(h => (
          <li key={h._id}>{h.term} — {new Date(h.timestamp).toLocaleString()}</li>
        ))}
      </ul>
    </div>
  );
}
```

---

## Postman / cURL examples

### 1) Get current user

```bash
curl -i -c cookies.txt http://localhost:5000/api/me
```

### 2) Start OAuth (open in browser)

`GET http://localhost:5000/auth/google` (or `/auth/github`, `/auth/facebook`)

### 3) POST /api/search (requires session cookie from OAuth login)

```bash
curl -i -b cookies.txt -H "Content-Type: application/json" -X POST http://localhost:5000/api/search -d '{"term":"street style"}'
```

### 4) GET /api/top-searches

```bash
curl -i http://localhost:5000/api/top-searches
```

### 5) GET /api/history

```bash
curl -i -b cookies.txt http://localhost:5000/api/history
```

---

## Visual Proof (what to capture)

Put these screenshots/GIFs in `/visuals` in the repo or attach to PR:

1. OAuth login screen (a screenshot of provider popup or after redirect showing `Signed in as ...`).
2. Top Searches banner visible in the app.
3. Search results with 4-column grid and checkbox overlays. — show selected states.
4. Search history panel showing user's past searches with timestamps.

Tip: use a GIF to show the multi-select behaviour (check boxes + selected counter changing).

---

## README snippet (for your repo root)

Include this `README.md` content at the project root — update env values and OAuth redirect URIs.

> See the repository for full details and sample `.env.example` files.

---

## Security & Next steps

* **Do not commit** real `.env` files or secrets to GitHub. Use GitHub secrets for CI.
* Consider storing full user profiles and adding an explicit `User` collection if you need more features.
* Add rate-limiting (to protect Unsplash and your server) and error handling for failed Unsplash calls.
* Move session store to Redis in production for performance.
* Add tests and linting.

---

If you'd like, I can:

* Generate the full file tree with files populated and provide a downloadable zip.
* Create a ready-to-paste GitHub repo scaffold (git init + all files) and a short commit history.

Tell me which one you'd prefer and I'll prepare it next.
