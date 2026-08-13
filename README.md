# 🌍 Wanderlust

A full-stack travel accommodation marketplace where users can explore, create, and manage property listings.

Wanderlust is inspired by platforms like Airbnb and is built to provide a simple and responsive experience for discovering and managing travel stays.

## 🚀 Live Demo

🔗 **Live Project:** https://majorproject-3a7d.onrender.com/listings

## 📸 Features

* 🏠 Browse available property listings
* 🔍 View detailed information about each listing
* ➕ Create new listings
* ✏️ Edit existing listings
* 🗑️ Delete listings
* 🔐 User authentication and authorization
* ☁️ Cloud-based image storage
* 🗺️ Location and map integration
* 📱 Responsive design for mobile, tablet, and desktop
* 💾 MongoDB database for storing application data
* ⚡ RESTful backend using Express.js

## 🛠️ Tech Stack

### Frontend

* HTML
* CSS
* JavaScript
* Bootstrap
* EJS

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* Mongoose

### Other Technologies

* Cloudinary — Image storage
* Mapbox — Maps and location
* Passport.js — Authentication
* Git & GitHub — Version control
* Render — Deployment

## 📂 Project Structure

```text
Wanderlust/
│
├── controllers/
├── models/
├── routes/
├── views/
│   ├── layouts/
│   ├── listings/
│   └── users/
│
├── public/
│   ├── css/
│   └── js/
│
├── utils/
├── middleware.js
├── schema.js
├── app.js
├── package.json
├── package-lock.json
└── README.md
```

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/Anuragjaiswal99/MAJORPROJECT.git
```

### 2. Navigate to the project

```bash
cd MAJORPROJECT
```

### 3. Install dependencies

```bash
npm install
```

### 4. Create environment variables

Create a `.env` file in the root directory:

```env
ATLASDB_URL=your_mongodb_connection_string
SECRET=your_session_secret
CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret
MAP_TOKEN=your_mapbox_token
```

> Never upload your `.env` file or API keys to GitHub.

### 5. Start the application

For development:

```bash
npm run dev
```

Or:

```bash
node app.js
```

The application will run locally at:

```text
http://localhost:8080
```

## 🧑‍💻 How It Works

### 1. Explore Listings

Users can browse available properties and view their details.

### 2. Create a Listing

Authenticated users can add a new property by providing:

* Title
* Description
* Price
* Location
* Country
* Property image

### 3. Manage Listings

Users can edit or delete listings they have created.

### 4. Location

Listings can be displayed with location information using map integration.

## 🔐 Authentication

Wanderlust uses authentication to protect user-specific functionality.

Users can:

* Register
* Login
* Logout
* Create listings
* Edit their listings
* Delete their listings

## 📱 Responsive Design

The application is designed to work across:

* 📱 Mobile devices
* 📲 Tablets
* 💻 Laptops
* 🖥️ Desktop screens

## 🎯 Future Improvements

Some features that can be added in future versions:

* ⭐ Reviews and ratings
* 💳 Online payments
* 📅 Booking and reservation system
* ❤️ Wishlist
* 🔔 Notifications
* 🔎 Advanced search and filtering
* 👤 User profile management
* 📊 Admin dashboard
* 🤖 AI-powered travel recommendations

## 📚 What I Learned

While building Wanderlust, I practiced:

* Full-stack web development
* REST APIs
* CRUD operations
* MVC architecture
* MongoDB and Mongoose
* Authentication and authorization
* Express.js routing
* EJS templating
* Image upload and cloud storage
* API integration
* Responsive UI design
* Git and GitHub
* Deployment using Render

## 👨‍💻 Author

**Anurag Jaiswal**

GitHub:
https://github.com/Anuragjaiswal99

## ⭐ Support

If you like this project, consider giving it a ⭐ on GitHub.

---

Made with ❤️ by **Anurag Jaiswal**
