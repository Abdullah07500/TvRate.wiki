# TvRate

A community-powered movie and TV show rating web application.  
Built for Web Application Development course.

---

## Overview

TvRate allows users to search for movies and TV shows, write reviews, save items to a personal watchlist, follow other users, and explore reviews from the community. The app runs locally and uses the TMDb API for real movie and TV show data including posters and metadata.

---

## Project Goals

- Build a full-stack web application using Node.js, Express, and MongoDB
- Implement user authentication with secure sessions and password hashing
- Allow users to search and review movies and TV shows
- Create a social layer where users can follow each other and view community reviews
- Use the TMDb API to fetch real movie and TV show data

---

## Features

- User registration and login with session-based authentication
- Combined movies and TV shows search
- People search by username
- Submit reviews with a rating from 1 to 10
- Add movies or TV shows to a personal watchlist
- Follow and unfollow other users
- View user profiles with reviews, watchlist, followers, and following
- Review Space feed — everyone tab or followed users only
- Top Movies page with Top 10, Top 100, and Popular tabs
- Coming Soon page for upcoming releases
- Movie posters loaded from TMDb at runtime

---

## Flow Chart

User  
|  
|-- Register / Login  
|  
|-- Browse  
|     |-- Search Movies & TV Shows  
|     |-- Search People by username  
|     |-- Open Review Modal  
|     |-- Add to Watchlist  
|     |-- Follow / Unfollow user  
|  
|-- Review Space  
|     |-- Everyone tab  
|     |-- Following tab  
|  
|-- Top Movies  
|     |-- Top 10  
|     |-- Top 100  
|     |-- Popular  
|  
|-- Coming Soon  
|     |-- Upcoming releases  
|  
|-- Profile Page  
|     |-- Reviews tab  
|     |-- Watchlist tab  
|     |-- Followers / Following  
|     |-- Edit bio  
|  
|-- My List  
      |-- Personal watchlist  

---

## Setup Instructions

1. Install dependencies

npm install

2. Create a `.env` file in the project root:

PORT=3002  
MONGO_URI=mongodb://127.0.0.1:27017/tvrate  
SESSION_SECRET=your_session_secret  
TMDB_API_KEY=your_tmdb_api_key  
TMDB_ACCESS_TOKEN=your_tmdb_access_token  

Do not commit the `.env` file.

3. Start MongoDB locally.

4. Start the server

npm start

5. Open the app

http://localhost:3002

---

## Technologies Used

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript, ES6 Classes |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | express-session, bcrypt |
| Movie Data | TMDb API |
| Security | Helmet, DOMPurify |

Movie images are not stored in MongoDB. The app stores poster paths and loads images directly from TMDb.

---

## Screenshots

**Review Space**

![Review Space](https://raw.githubusercontent.com/Abdullah07500/TvRate/main/screenshots/review-space.png)

**Top Movies**

![Top Movies](https://raw.githubusercontent.com/Abdullah07500/TvRate/main/screenshots/top-movies.png)

---

## Future Work

- Add pagination for search results
- Allow users to edit or delete their own reviews
- Show average community rating per movie
- Add email verification on registration
- Deploy to a cloud hosting service

---

## Resources

- TMDb API Documentation
- Express.js Documentation
- Mongoose Documentation
- MongoDB Documentation
- bcrypt npm package

---

## Team Members

| Name | Student ID | Contribution |
|---|---|---|
| Abdullah Alhagbani | 443018344 |
| Abdullah Alwehaibi | Student ID |
| Member 3 Name | Student ID |

> Web Application Development course