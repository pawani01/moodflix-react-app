# 🎬 Moodflix

A sleek, responsive movie discovery app built with React, Vite, and Tailwind CSS. Powered by the TMDB API, Moodflix lets you search for movies you'll love — fast, elegant, and hassle-free.

> ✨ Includes search tracking using Appwrite to log how often a movie is searched (for local insights).

---

## 🚀 Features

- 🔍 **Instant Movie Search** — type and get results in real time with debounce
- 🎥 **Popular Movies by Default** — shows trending picks when no search is active
- 🧠 **Search Metrics** — logs search terms with count and movie poster to Appwrite backend
- ⚡ **Vite + Tailwind** — fast dev environment and modern styling
- 📱 **Mobile-first Design** — fully responsive layout

---

## 📁 Folder Structure

---

## 🛠️ Setup & Installation

1. **Clone the repo**
   ```bash
   git clone https://github.com/your-username/moodflix.git
   cd moodflix

   ```
2. Install dependencies

npm install

3. Configure environment variables
   VITE_TMDB_API_KEY=your_tmdb_api_key
   VITE_APPWRITE_PROJECT_ID=your_appwrite_project_id
   VITE_APPWRITE_DATABASE_ID=your_appwrite_db_id
   VITE_APPWRITE_COLLECTION_ID=your_appwrite_collection_id

4. Start the development server

npm run dev

Powered By
TMDB API — for movie data

Appwrite — for local backend analytics

Tailwind CSS — utility-first styling

React — UI and logic

Vite — dev server and build tool

Built by Naval Chawan
Just a fun personal project to explore movie data + local analytics 📊
