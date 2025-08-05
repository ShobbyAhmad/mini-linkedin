# 🚀 MiniLinked - A Professional Community Platform

A sleek, LinkedIn-inspired community platform where users can sign up, manage their profiles, and share public posts. Built using modern technologies like **React**, **TypeScript**, **Tailwind CSS**, and **Supabase** – it’s responsive, real-time, and production-ready.

---

## ✨ Features

- 🔐 **Authentication** – Secure login & signup with Supabase
- 👤 **User Profiles** – Name, email, bio, and avatar support
- 📝 **Public Feed** – Real-time post sharing for all users
- 📄 **Profile Pages** – View your posts and others’ profiles
- 📱 **Responsive UI** – Optimized for all screen sizes
- ⚡ **Real-time Sync** – Automatic updates using Supabase
- 🎨 **Modern UI** – Minimalist, professional layout inspired by LinkedIn

---

## 🧰 Tech Stack

| Frontend  | Backend   | Styling       | Tools      |
|-----------|-----------|---------------|------------|
| React 18  | Supabase  | Tailwind CSS  | Vite       |
| TypeScript| PostgreSQL| Lucide Icons  | date-fns   |

---

## 📦 Prerequisites

- Node.js (v16+)
- Supabase account → [supabase.com](https://supabase.com)

---

## 🛠️ Installation Guide

### 1️⃣ Clone the Repo

```bash
git clone <your-repo-url>
cd mini-linkedin
```

### 2️⃣ Install Packages

```bash
npm install
```

### 3️⃣ Setup Supabase

1. Create a new project at [Supabase](https://supabase.com)
2. Go to **Settings → API**  
3. Copy your `Project URL` and `anon public key`

---

### 4️⃣ Create `.env` File

Inside project root:

```env
VITE_SUPABASE_URL=your_project_url
VITE_SUPABASE_ANON_KEY=your_anon_key
```

---

### 5️⃣ Supabase SQL Schema

Go to **SQL Editor** in Supabase and run:

```sql
-- USERS TABLE
CREATE TABLE IF NOT EXISTS users (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  email text UNIQUE NOT NULL,
  name text NOT NULL,
  bio text DEFAULT '',
  avatar_url text,
  created_at timestamptz DEFAULT now()
);

-- POSTS TABLE
CREATE TABLE IF NOT EXISTS posts (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  content text NOT NULL,
  author_id uuid REFERENCES users(id) ON DELETE CASCADE,
  created_at timestamptz DEFAULT now()
);

-- Enable RLS
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;

-- RLS Policies
-- Users Table
CREATE POLICY "Read all users" ON users FOR SELECT TO authenticated USING (true);
CREATE POLICY "Update own profile" ON users FOR UPDATE TO authenticated USING (auth.uid() = id);
CREATE POLICY "Insert own profile" ON users FOR INSERT TO authenticated WITH CHECK (auth.uid() = id);

-- Posts Table
CREATE POLICY "Read posts" ON posts FOR SELECT TO authenticated USING (true);
CREATE POLICY "Insert post" ON posts FOR INSERT TO authenticated WITH CHECK (auth.uid() = author_id);
CREATE POLICY "Update own posts" ON posts FOR UPDATE TO authenticated USING (auth.uid() = author_id);
CREATE POLICY "Delete own posts" ON posts FOR DELETE TO authenticated USING (auth.uid() = author_id);
```

---

### 6️⃣ Supabase Auth Settings

- Go to **Authentication → Settings**
- Turn OFF `Enable email confirmations`
- Save

---

### 7️⃣ Run Dev Server

```bash
npm run dev
```

Visit 👉 `http://localhost:5173`

---

## 📱 How to Use

1. **Signup** with name, email, password, and bio
2. **Login** and visit the post feed
3. **Create a Post** (limit: 500 characters)
4. **Edit Profile** anytime
5. **Visit Other Profiles** from feed

---

## 🗂️ Project Structure

```
src/
├── components/
│   ├── AuthForm.tsx
│   ├── CreatePost.tsx
│   ├── Feed.tsx
│   ├── Layout.tsx
│   ├── PostCard.tsx
│   └── ProfilePage.tsx
├── hooks/
│   ├── useAuth.ts
│   └── usePosts.ts
├── lib/
│   └── supabase.ts
├── types/
│   └── index.ts
├── App.tsx
└── main.tsx
```

---

## 🎨 Design Highlights

- LinkedIn-inspired UI
- Card-based post & profile layout
- Smooth hover transitions
- Graceful loading and empty states
- Clean typography and grid layout

---

## 🌐 Deployment

### Frontend: **Netlify**

1. Build the app:
```bash
npm run build
```
2. Deploy `/dist` folder
3. Set the same env vars in Netlify dashboard

### Backend: **Supabase**

- Hosted automatically by Supabase

---

## 🔧 Customization Tips

- Change theme via `tailwind.config.js`
- Add features by editing SQL schema and creating new components
- Create custom hooks for extra logic

---

## 🐞 Troubleshooting

| Issue                          | Fix                                                                 |
|-------------------------------|----------------------------------------------------------------------|
| Env variables not working      | Ensure `.env` file is in root and server is restarted               |
| Auth not working               | Disable email confirmation in Supabase settings                    |
| RLS errors                     | Double-check SQL policies                                           |
| CORS issues                    | Supabase handles CORS automatically                                |

---

## 📜 License

MIT License – Free for personal & commercial use.

---

## 🤝 Contributing

Pull requests, feature ideas, and improvements are always welcome!

---

Made with ❤️ by Shoaib Ahmad.
