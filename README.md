🌐 Mini Social Media App

A small Node.js + Express + MongoDB + EJS + TailwindCSS project that mimics the basic features of a social media platform. Users can register, log in, create posts, like/unlike posts, edit posts, and upload profile pictures.

🚀 Features

👤 User Authentication

Register with username, email, password, and profile info

Login/Logout with JWT + cookies

Passwords securely hashed with bcrypt

📝 Posts

Create text posts

Edit existing posts

Like/Unlike functionality

🖼️ Profile

Upload and update profile picture (via Multer)

See your posts and likes

Personalized dashboard

🎨 UI

Responsive, modern design using TailwindCSS

Clean and minimal layout with EJS templates

🛠️ Tech Stack

Backend: Node.js, Express.js

Database: MongoDB (Mongoose ODM)

Auth: JWT, bcrypt, cookie-parser

File Uploads: Multer + crypto for secure filenames

Frontend: EJS + TailwindCSS


⚡ Setup

Clone the repository

git clone https://github.com/your-username/mini-social-media.git
cd mini-social-media


Install dependencies

npm install


Start MongoDB (local or Atlas) and update your connection string in user.js

mongoose.connect("mongodb://127.0.0.1:27017/miniproject");


Run the app

node server.js


App runs at 👉 http://localhost:3000

💡 This project is perfect for learning authentication, file uploads, and CRUD operations with Node.js + MongoDB.
