# Mindful
A full-stack mental health journaling website — mood tracking, journal entries, curated books, and articles. Built with React, Node.js, and MongoDB.

# 🧘 Mindful — A Mental Health Journaling Website

Mindful is a full-stack mental wellness website that helps users check in
with their mood daily, journal their thoughts, track mood trends over time,
discover nearby mental health professionals, build a personal reading list
of calming books, and explore curated mental health articles.

## ✨ Features

- 🔐 **Simple login** — sign in with name and email to start journaling
- 😊 **Daily mood check-in** — log your mood, write a journal entry, and tag it
- 📜 **History** — revisit all your past journal entries
- 📊 **Mood trends** — a visual breakdown of your mood over time
- 🩺 **Nearby psychiatrists directory** — find local mental health professionals, with one-click Google Maps directions
- 📚 **Peaceful Reads** — add books to a personal reading list, with name, price, image, description, and an "already read" checkbox
- 📰 **Articles** — a curated list of trusted mental health articles, each with a source, a star rating, a short description, and a direct link to the original article

## 🛠️ Tech Stack

**Frontend**
- React
- Vite
- React Router

**Backend**
- Node.js
- Express

**Database**
- MongoDB
- Mongoose

## 📁 Project Structure

```
mindful-app/
  server/     Express API + MongoDB models
  client/     React (Vite) frontend
```

## 🚀 Getting Started

### 1. Set up MongoDB
Use a local MongoDB instance or a free [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) cluster.

### 2. Run the server
```bash
cd server
npm install
```
Set your connection string in `server/.env`:
```
MONGODB_URI=mongodb://localhost:27017/mindful
PORT=5000
```
Then start it:
```bash
npm start
```

### 3. Run the client
```bash
cd client
npm install
npm run dev
```

Open **http://localhost:5173** in your browser.

## 🌐 Live Website

(https://anirudhrajawat.github.io/Mindful/)

## 📄 API Routes

| Method | Route               | Purpose                          |
|--------|----------------------|-----------------------------------|
| POST   | /api/login           | Log in / create a user            |
| GET    | /api/doctors         | Static list of nearby doctors     |
| POST   | /api/entries          | Save a journal entry              |
| GET    | /api/entries/:email  | Get a user's entries              |
| GET    | /api/books            | List all books                    |
| POST   | /api/books            | Add a book                        |
| PUT    | /api/books/:id        | Update a book (e.g. toggle read)  |
| DELETE | /api/books/:id        | Remove a book                     |

## 🙋 Author

Built by Anirudh Singh Rajawat as part of an internship project.
