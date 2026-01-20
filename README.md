# express
Project Structure
express-routing-assignment/
│
├── src/
│   ├── index.js
│   ├── db.json
│   └── routes/
│       ├── users.routes.js
│       └── todos.routes.js
│
├── package.json
└── README.md

1️⃣ Initialize Project
npm init -y
npm i express


👉 Add ESM support in package.json:

{
  "type": "module"
}

2️⃣ src/index.js (Clean Entry Point)
import express from "express";
import usersRouter from "./routes/users.routes.js";
import todosRouter from "./routes/todos.routes.js";

const app = express();
const PORT = 3000;

// Middleware
app.use(express.json());

// Routes
app.use("/users", usersRouter);
app.use("/todos", todosRouter);

// Server
app.listen(PORT, () => {
  console.log(`Server is running on http://localhost:${PORT}`);
});


✅ No CRUD logic here
✅ Uses Express Router
✅ Uses JSON middleware

3️⃣ src/db.json
{
  "users": [],
  "todos": []
}

4️⃣ src/routes/users.routes.js
import express from "express";
import fs from "fs";

const router = express.Router();
const DB_PATH = "./src/db.json";

// Helper functions
const readDB = () => JSON.parse(fs.readFileSync(DB_PATH, "utf-8"));
const writeDB = (data) =>
  fs.writeFileSync(DB_PATH, JSON.stringify(data, null, 2));

/* ================= USERS ROUTES ================= */

// CREATE USER
router.post("/add", (req, res) => {
  const { name, email } = req.body;

  if (!name || !email) {
    return res.status(400).json({ message: "Name and email are required" });
  }

  const db = readDB();
  const newUser = {
    id: Date.now(),
    name,
    email,
  };

  db.users.push(newUser);
  writeDB(db);

  res.status(201).json({ message: "User added", user: newUser });
});

// GET ALL USERS
router.get("/", (req, res) => {
  const db = readDB();
  res.status(200).json(db.users);
});

// GET SINGLE USER
router.get("/:userId", (req, res) => {
  const userId = Number(req.params.userId);
  const db = readDB();

  const user = db.users.find((u) => u.id === userId);

  if (!user) {
    return res.status(404).json({ message: "User not found" });
  }

  res.status(200).json(user);
});

// UPDATE USER
router.put("/update/:userId", (req, res) => {
  const userId = Number(req.params.userId);
  const db = readDB();

  const userIndex = db.users.findIndex((u) => u.id === userId);

  if (userIndex === -1) {
    return res.status(404).json({ message: "User not found" });
  }

  db.users[userIndex] = {
    ...db.users[userIndex],
    ...req.body,
  };

  writeDB(db);
  res.status(200).json({ message: "User updated", user: db.users[userIndex] });
});

// DELETE USER
router.delete("/delete/:userId", (req, res) => {
  const userId = Number(req.params.userId);
  const db = readDB();

  const userExists = db.users.some((u) => u.id === userId);

  if (!userExists) {
    return res.status(404).json({ message: "User not found" });
  }

  db.users = db.users.filter((u) => u.id !== userId);
  writeDB(db);

  res.status(200).json({ message: "User deleted" });
});

export default router;

5️⃣ src/routes/todos.routes.js
import express from "express";
import fs from "fs";

const router = express.Router();
const DB_PATH = "./src/db.json";

// Helpers
const readDB = () => JSON.parse(fs.readFileSync(DB_PATH, "utf-8"));
const writeDB = (data) =>
  fs.writeFileSync(DB_PATH, JSON.stringify(data, null, 2));

/* ================= TODOS ROUTES ================= */

// CREATE TODO
router.post("/add", (req, res) => {
  const { title, completed = false } = req.body;

  if (!title) {
    return res.status(400).json({ message: "Title is required" });
  }

  const db = readDB();
  const newTodo = {
    id: Date.now(),
    title,
    completed,
  };

  db.todos.push(newTodo);
  writeDB(db);

  res.status(201).json({ message: "Todo added", todo: newTodo });
});

// GET ALL TODOS
router.get("/", (req, res) => {
  const db = readDB();
  res.status(200).json(db.todos);
});

// GET SINGLE TODO
router.get("/:todoId", (req, res) => {
  const todoId = Number(req.params.todoId);
  const db = readDB();

  const todo = db.todos.find((t) => t.id === todoId);

  if (!todo) {
    return res.status(404).json({ message: "Todo not found" });
  }

  res.status(200).json(todo);
});

// UPDATE TODO
router.put("/update/:todoId", (req, res) => {
  const todoId = Number(req.params.todoId);
  const db = readDB();

  const todoIndex = db.todos.findIndex((t) => t.id === todoId);

  if (todoIndex === -1) {
    return res.status(404).json({ message: "Todo not found" });
  }

  db.todos[todoIndex] = {
    ...db.todos[todoIndex],
    ...req.body,
  };

  writeDB(db);
  res.status(200).json({ message: "Todo updated", todo: db.todos[todoIndex] });
});

// DELETE TODO
router.delete("/delete/:todoId", (req, res) => {
  const todoId = Number(req.params.todoId);
  const db = readDB();

  const todoExists = db.todos.some((t) => t.id === todoId);

  if (!todoExists) {
    return res.status(404).json({ message: "Todo not found" });
  }

  db.todos = db.todos.filter((t) => t.id !== todoId);
  writeDB(db);

  res.status(200).json({ message: "Todo deleted" });
});

export default router;

6️⃣ Proper HTTP Status Codes Used
Operation	Status
Create	201 Created
Read	200 OK
Invalid input	400 Bad Request
Not found	404 Not Found
7️⃣ Test Using Postman

Examples:

POST   http://localhost:3000/users/add
GET    http://localhost:3000/users
GET    http://localhost:3000/users/:userId
PUT    http://localhost:3000/users/update/:userId
DELETE http://localhost:3000/users/delete/:userId


Same pattern for /todos

8️⃣ README.md (Short)
# Express Routing Assignment

## Features
- Express.js with ES Modules
- CRUD for Users & Todos
- Express Router
- JSON file database (db.json)
- Proper status codes

## Run
npm install  
node src/index.js
