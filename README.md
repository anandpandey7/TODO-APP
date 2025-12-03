## 📝 Todo App (MERN Stack)

- A simple and clean Todo List Application built using:

- Node.js + Express (Backend)

- MongoDB + Mongoose (Database)

- React (Frontend)

- Zod (Validation)

## 🚀 Features

✔ Create a new todo\
✔ View all todos\
✔ Mark todo as completed\
✔ Delete a todo\
✔ Form validation using Zod\
✔ Clean API structure\
✔ Simple React UI\

## 📦 Backend Setup

### 1️⃣ Install dependencies

``` bash
npm install
```

### 2️⃣ Start the backend

``` bash
node index.js
```

### Backend Runs On:

    http://localhost:3000

## 📁 API Endpoints

### ➤ **Create Todo**

`POST /todos`

``` json
{
  "title": "Learn React",
  "description": "Build a todo app"
}
```

### ➤ **Get All Todos**

`GET /todos`

### ➤ **Mark Todo Completed**

`PUT /completed`

``` json
{
  "id": "todoIdHere"
}
```

### ➤ **Delete Todo**

`DELETE /delete`

``` json
{
  "id": "todoIdHere"
}
```

## 🎨 Frontend Setup (React)

### 1️⃣ Install frontend packages

``` bash
npm install
```

### 2️⃣ Run React app

``` bash
npm run dev
```

### Frontend Runs On

    http://localhost:5173

## 🏗 Folder Structure

    /backend
      ├── db.js
      ├── index.js
      ├── types.js
      ├── routes.js

    /frontend
      ├── src
      │   ├── App.jsx
      │   ├── TodoInput.jsx
      │   ├── TodoList.jsx
      │   └── index.css

## 🛠 Tech Used

-   React
-   Express.js
-   MongoDB / Mongoose
-   Zod
-   CORS
-   Fetch API


## 🤝 Contributing

Pull requests are welcome.
For major changes, open an issue first to discuss what you'd like to change.

## 📜 License

This project is free to use.