# Real-time-device-tracker
Backend project

A web application to track devices in real-time on an interactive map. Built with Node.js, Express, Socket.IO, and Leaflet.js, this app allows multiple clients to see device locations update live.

🌟 Features

Real-time device location updates using WebSockets (Socket.IO)

Interactive map display with Leaflet.js

Multi-client support – all users see live updates simultaneously

Simple REST API to add or update devices

Lightweight backend with Node.js and Express

💻 Technologies Used

Node.js – JavaScript runtime for backend

Express.js – Web framework for API and server

Socket.IO – Real-time communication between server and clients

Leaflet.js – Interactive mapping library

HTML/CSS/JS – Frontend interface

🚀 Getting Started
1️⃣ Clone the Repository
git clone https://github.com/O9ne8ayuu/Real-time-device-tracker.git
cd Real-time-device-tracker

2️⃣ Install Dependencies
npm install

3️⃣ Run the Server
node server.js

or, if using nodemon:
npx nodemon server.js
4️⃣ Open in Browser
Go to:

arduino
Copy code
http://localhost:3000
You’ll see the live map with devices updating in real-time.

🗂 Project Structure
Real-time-device-tracker/
│
├── public/           # Frontend files (HTML, CSS, JS)
│   ├── css > style.css 
│   ├── js > script.js     # Socket.IO client + Leaflet map
|
├── views > index.ejs    # html typs content
|
├── app.js     # Node.js + Express server with Socket.IO
├── package.json
└── README.md

⚡ How It Works

Server receives device location updates via Socket.IO
Server broadcasts the updated locations to all connected clients
Clients render device positions on the Leaflet map instantly
This allows multiple users to see devices moving in real-time.

🔧 Future Improvements

Add user authentication
Store device history in a database
Cluster markers for better map performance
Mobile-friendly interface
