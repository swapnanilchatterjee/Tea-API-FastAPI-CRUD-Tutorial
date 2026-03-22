# 🍵 Tea API — FastAPI CRUD Tutorial

> A beginner-friendly REST API built with **FastAPI** and **Python** — covering full CRUD operations with clean, minimal code.

---

## 📌 What You'll Learn

- Setting up a **FastAPI** project from scratch
- Defining data models with **Pydantic**
- Building **GET, POST, PUT, DELETE** endpoints
- Testing your API with the **auto-generated Swagger UI**

---

## 🚀 Quick Start

### 1. Clone the repo

```bash
git clone https://github.com/your-username/tea-api.git
cd tea-api
```

### 2. Install dependencies

```bash
pip install fastapi uvicorn
```

### 3. Run the server

```bash
uvicorn main:app --reload
```

### 4. Open the interactive docs

```
http://127.0.0.1:8000/docs
```

---

## 📁 Project Structure

```
tea-api/
│
├── main.py       # All routes and app logic
└── README.md     # You are here
```

---

## 🧱 Data Model

Each **Tea** object has the following fields:

| Field    | Type  | Description              |
|----------|-------|--------------------------|
| `id`     | `int` | Unique identifier        |
| `name`   | `str` | Name of the tea          |
| `origin` | `str` | Country or region origin |

```python
class Tea(BaseModel):
    id: int
    name: str
    origin: str
```

---

## 🔗 API Endpoints

| Method   | Endpoint          | Description          |
|----------|-------------------|----------------------|
| `GET`    | `/`               | Welcome message      |
| `GET`    | `/teas`           | List all teas        |
| `POST`   | `/teas`           | Add a new tea        |
| `PUT`    | `/teas/{tea_id}`  | Update a tea by ID   |
| `DELETE` | `/teas/{tea_id}`  | Delete a tea by ID   |

---

## 🧪 Example Usage

### ➕ Add a Tea

```bash
curl -X POST "http://127.0.0.1:8000/teas" \
  -H "Content-Type: application/json" \
  -d '{"id": 1, "name": "Darjeeling", "origin": "India"}'
```

**Response:**
```json
{
  "id": 1,
  "name": "Darjeeling",
  "origin": "India"
}
```

---

### 📋 Get All Teas

```bash
curl http://127.0.0.1:8000/teas
```

**Response:**
```json
[
  { "id": 1, "name": "Darjeeling", "origin": "India" },
  { "id": 2, "name": "Matcha", "origin": "Japan" }
]
```

---

### ✏️ Update a Tea

```bash
curl -X PUT "http://127.0.0.1:8000/teas/1" \
  -H "Content-Type: application/json" \
  -d '{"id": 1, "name": "Assam", "origin": "India"}'
```

---

### 🗑️ Delete a Tea

```bash
curl -X DELETE "http://127.0.0.1:8000/teas/1"
```

---

## 📸 Swagger UI Preview

Once the server is running, visit:

```
http://127.0.0.1:8000/docs
```

FastAPI auto-generates an interactive UI where you can test all endpoints without writing a single line of frontend code.

---

## 📖 Key Concepts Covered

**FastAPI** — A modern, fast web framework for building APIs with Python.

**Pydantic** — Used to define and validate request/response data models.

**In-memory storage** — This tutorial stores data in a Python list (`teas = []`). Data resets on server restart. For persistence, swap it with a database like SQLite or PostgreSQL.

**Path parameters** — Endpoints like `/teas/{tea_id}` use dynamic URL segments to target specific records.

---

## ⚠️ Note on Data Persistence

This project stores teas **in memory** (a Python list). When you restart the server, all data is lost. This is intentional for tutorial simplicity.

To add persistence, consider:
- **SQLite** with `SQLAlchemy` or `Tortoise ORM`
- **PostgreSQL** for production use
- **JSON file** for lightweight persistence

---

## 🛠️ Built With

- [FastAPI](https://fastapi.tiangolo.com/) — Web framework
- [Pydantic](https://docs.pydantic.dev/) — Data validation
- [Uvicorn](https://www.uvicorn.org/) — ASGI server

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

> Made with ☕ and Python — Happy coding!
