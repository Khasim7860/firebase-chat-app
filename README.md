Firebase Chat App

A simple real-time chat application built using HTML, CSS, and JavaScript with Firebase Realtime Database as the backend.
This app allows users to send and receive messages instantly — just like WhatsApp or Messenger, but lightweight and easy to understand.

🚀 Features

Real-time chat updates using Firebase

Send and receive messages instantly

Clean and responsive UI

Supports multiple users chatting simultaneously

Automatically stores chat messages in Firebase Realtime Database

🧰 Technologies Used

HTML5

CSS3

JavaScript (ES6)

Firebase Realtime Database

⚙️ Setup Instructions

Follow these steps to run the app on your local machine:

1. Clone the Repository
git clone https://github.com/your-username/firebase-chatapp.git
cd firebase-chatapp

2. Create a Firebase Project

Go to Firebase Console

Click Add Project → give a name (e.g., ChatApp)

Go to Build → Realtime Database → Create Database

Set rules to public for testing (you can secure later):

{
  "rules": {
    ".read": true,
    ".write": true
  }
}

3. Add Firebase SDK to Your Project

Go to Project Settings → Your apps → Web app

Register your app and copy the Firebase Config

In your project folder, open firebase.js and replace with your config:

// firebase.js
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_APP.firebaseapp.com",
  databaseURL: "https://YOUR_APP.firebaseio.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_APP.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};

// Initialize Firebase
firebase.initializeApp(firebaseConfig);

🖥️ How to Run the Project

Open the folder in VS Code

Use Live Server or open index.html directly in a browser

Enter your name and start chatting 💬

📂 Folder Structure
firebase-chatapp/
│
├── index.html
├── style.css
├── script.js
├── firebase.js
└── README.md

🌐 Deployment (Optional)

You can easily deploy your chat app using Firebase Hosting:

npm install -g firebase-tools
firebase login
firebase init
firebase deploy