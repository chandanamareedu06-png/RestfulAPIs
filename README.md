# RESTful-APIs
Understanding and Implementation of Restful-APIs 
# RESTful APIs – CRUD Operations

## About the Project

This project is built to understand and implement RESTful APIs using Node.js and Express.js. It demonstrates basic CRUD (Create, Read, Update, Delete) operations on posts using HTTP methods and dynamic routing.

The application uses EJS templates to render dynamic web pages and stores post data in an in-memory JavaScript array.

## Technologies Used

- **Node.js** – JavaScript runtime environment.
- **Express.js** – Backend web framework.
- **EJS** – Embedded JavaScript templating.
- **UUID** – Generates unique IDs for posts.
- **Method-Override** – Supports PATCH and DELETE requests through HTML forms.
- **HTML & CSS** – Frontend structure and styling.

## Features

- Create new posts.
- View all posts.
- View individual posts using unique IDs.
- Edit existing posts.
- Delete posts.
- Dynamic routing using Express.js.
- EJS templates for dynamic rendering.
- HTTP methods: GET, POST, PATCH and DELETE.

## Project Structure

```text
RESTfulAPIs/
│
├── public/
│   └── style.css
│
├── views/
│   ├── index.ejs
│   ├── new.ejs
│   ├── show.ejs
│   └── edit.ejs
│
├── index.js
├── package.json
├── package-lock.json
└── .gitignore
```

## Installation and Setup

1. Clone the repository:

```bash
git clone 
```

2. Navigate to the project directory:

```bash
cd RESTfulAPIs
```

3. Install dependencies:

```bash
npm install
```

4. Start the server:

```bash
node index.js
```

5. Open your browser and visit:

```text
http://localhost:8080/posts
```

## API Routes

| HTTP Method | Route | Description |
|---|---|---|
| GET | /posts | View all posts |
| GET | /posts/new | Display create post form |
| POST | /posts | Create a new post |
| GET | /posts/:id | View a specific post |
| GET | /posts/:id/edit | Display edit form |
| PATCH | /posts/:id | Update a post |
| DELETE | /posts/:id | Delete a post |

## Learning Outcomes

Through this project, I practised:

- Understanding RESTful API principles.
- Implementing CRUD operations.
- Working with Express.js routing.
- Understanding HTTP request methods.
- Handling dynamic route parameters.
- Using EJS for server-side rendering.
- Working with UUID and Method-Override.

## Future Improvements

- Integrate MongoDB for persistent data storage.
- Implement user authentication and authorization.
- Add input validation and error handling.
- Improve the user interface.


**Chandana Mareedu**

GitHub: https://github.com/chandanamareedu06-png
