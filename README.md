# Tea Manager API

A simple Express.js REST API for managing different types of tea. This project provides endpoints to create, retrieve, and manage tea inventory with a lightweight server.

## 📋 Description

Tea Manager is a basic Node.js application built with Express.js that allows users to manage a collection of teas. Each tea item includes an ID, name, and price. The API supports basic CRUD operations (Create and Read) for managing tea data.

## ✨ Features

- **Create Tea**: Add new tea items to the inventory with name and price
- **Retrieve All Teas**: Get a list of all available teas
- **Retrieve Specific Tea**: Fetch details of a tea by its ID
- **JSON Support**: Full JSON request/response handling
- **Auto-incrementing IDs**: Automatic ID generation for each tea item
- **Error Handling**: Proper HTTP status codes and error messages

## 🛠️ Technologies Used

- **Node.js** - JavaScript runtime
- **Express.js** (v4.21.2) - Web framework
- **Nodemon** (v3.1.9) - Development tool for auto-restarting the server

## 📦 Installation

1. **Clone or download the project** to your local machine
   ```bash
   cd tea-manager
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

   This will install:
   - `express` - Web framework
   - `nodemon` - Development dependency for auto-reload

## 🚀 Running the Project

### Development Mode (with auto-reload)
```bash
npm run dev
```

### Production Mode
```bash
npm start
```

The server will start on **http://localhost:3000**

## 📚 API Endpoints

### 1. Create a New Tea
**POST** `/teas`

**Request Body:**
```json
{
  "name": "Green Tea",
  "price": 2.50
}
```

**Response (201 Created):**
```json
{
  "id": 1,
  "name": "Green Tea",
  "price": 2.50
}
```

### 2. Get All Teas
**GET** `/teas`

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "name": "Green Tea",
    "price": 2.50
  },
  {
    "id": 2,
    "name": "Black Tea",
    "price": 3.00
  }
]
```

### 3. Get a Specific Tea by ID
**GET** `/teas/:id`

**Example:** `GET /teas/1`

**Response (200 OK):**
```json
{
  "id": 1,
  "name": "Green Tea",
  "price": 2.50
}
```

**Response (404 Not Found):**
```
Tea not found
```

## 📁 Project Structure

```
tea-manager/
├── index.js           # Main application file
├── package.json       # Project dependencies and scripts
├── .gitignore         # Git ignore rules
└── README.md          # This file
```

## 🔧 Available Scripts

- `npm start` - Start the server in production mode
- `npm run dev` - Start the server in development mode with auto-reload (using nodemon)

## 📝 Example Usage

Using **curl** or **Postman**:

```bash
# Create a new tea
curl -X POST http://localhost:3000/teas \
  -H "Content-Type: application/json" \
  -d '{"name": "Chamomile", "price": 2.75}'

# Get all teas
curl http://localhost:3000/teas

# Get a specific tea
curl http://localhost:3000/teas/1
```

## 📄 License

This project is licensed under the ISC License - see `package.json` for details.

## 👤 Author

**Md Sameer**

---