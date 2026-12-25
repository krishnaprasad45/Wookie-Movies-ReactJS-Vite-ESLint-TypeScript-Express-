# Wookie Movies: Movie Listing App 🌟

## Description
A movie listing app built with React, TypeScript, Vite, Express, Node.js and MongoDB. Users can browse movies by category and search for a title. The API is protected with bearer token authentication.


### Instructions to Run the App
1. Clone the repository. It contains both the frontend and the backend.
2. Run `npm install` in each of the two folders.
3. Create your own `.env` file in each folder. Secret values are not included in this repository.
   - Backend: `HOST`, `PORT`, `MONGO_URL` and `BEARER_TOKEN`
   - Frontend: `VITE_APIURL`, `VITE_BASE_URL` and `VITE_BEARER_TOKEN`
4. Start the backend: `npm start`
5. Start the frontend: `npm run dev`
6. Open the URL shown in the terminal.

### Authentication
The API uses bearer token authentication. Each request must include a valid token.

### State Management
State is managed with React hooks and passed between components through props.

### Search and Filtering
Users can search for a movie by name, and the list is filtered to show the matching titles.

### Clean Architecture
The backend follows clean architecture. Business logic, adapters and frameworks are kept separate, which makes the code easier to maintain.

---

### Demo video

[![Thumbnail](https://drive.google.com/uc?export=view&id=1ogzkncBm85eq_-2aTDtB9L6mMh6YmyS5)](https://drive.google.com/file/d/1PJGfNZf8N17MDbUaJvuv8-zR9Fja0HJd/view?usp=sharing)
