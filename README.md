# MERN Noteworthy

A full-stack note-taking web application built with the MERN stack (MongoDB, Express, React, Node.js), featuring full CRUD operations, responsive UI states, and API rate limiting powered by Upstash Redis.

## Features

- **Full CRUD Workflow:** Create, view, edit, and delete notes through a RESTful Express API backed by MongoDB and Mongoose.
- **API Rate Limiting & Feedback:** Server-side request throttling using Upstash Redis (`@upstash/ratelimit`) paired with a dedicated `RateLimitedUI` view on the client.
- **Responsive Modern UI:** Built with React 19, Tailwind CSS, DaisyUI, Lucide icons, and real-time toast notifications (`react-hot-toast`).
- **Clean UI States:** Dedicated views for empty note lists (`NotesNotFound`), note creation, and note editing.

## Screenshots

### Home / Notes Overview
![Notes Overview](project_images/Notes_page.png)

### Create a New Note
![Create Note Page](project_images/Create_Page.png)

### Edit / Note Details
![Note Detail Page](project_images/Note_Detail_Page.png)

## Tech Stack

- **Frontend:** React 19, Vite 7, React Router 7, Tailwind CSS, DaisyUI, Axios, Lucide React, React Hot Toast
- **Backend:** Node.js (ESM), Express.js, MongoDB, Mongoose, CORS
- **Rate Limiting:** Upstash Redis (`@upstash/redis`, `@upstash/ratelimit`)

## Project Structure

```text
mern-noteworthy/
├── backend/
│   ├── .env.example        # Environment variable template
│   ├── package.json
│   └── src/
│       ├── config/         # MongoDB and Upstash Redis configuration
│       ├── controllers/    # Note CRUD handlers
│       ├── middleware/     # Redis rate limiter middleware
│       ├── models/         # Mongoose Note schema
│       ├── routes/         # REST API routes
│       └── server.js       # Express entry point (default port: 5001)
├── frontend/
│   ├── package.json
│   └── src/
│       ├── components/     # Navbar, NoteCard, NotesNotFound, RateLimitedUI
│       ├── lib/            # Axios client and helper utilities
│       └── pages/          # HomePage, CreatePage, NoteDetailPage
├── project_images/         # Application screenshots
├── package.json            # Root build and start scripts
├── LICENSE
└── README.md
```

## Prerequisites

- **Node.js (LTS)** and **npm** (`node -v`, `npm -v`)
- **MongoDB:** Either a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster or a local MongoDB instance (e.g., via Docker)
- **Upstash Redis:** A free Redis database from [Upstash Console](https://console.upstash.com) for API rate limiting

## Local Setup

### 1. Clone the Repository
```bash
git clone [https://github.com/enescatagan/mern-noteworthy.git](https://github.com/enescatagan/mern-noteworthy.git)
cd mern-noteworthy
```

### 2. Configure Environment Variables (`backend/.env`)
Create `backend/.env` by copying `backend/.env.example` (do **not** place `.env` in the repository root):

```env
MONGO_URI=<your_mongodb_connection_string>
UPSTASH_REDIS_REST_URL=<your_upstash_redis_rest_url>
UPSTASH_REDIS_REST_TOKEN=<your_upstash_redis_rest_token>
NODE_ENV=development
```

#### External Service Setup Notes
- **MongoDB Atlas:**
  1. Add your current IP address under **Security → Network Access → IP Access List**.
  2. Create a database user with `Read and write to any database` permissions (use an alphanumeric password to avoid URL-encoding issues).
  3. Open **Connect → Drivers → Node.js** and paste the `mongodb+srv://...` URI into `MONGO_URI`.
  - *Local alternative (Docker):* Run `docker run -d --name noteworthy-mongo -p 27017:27017 mongo:7` and set `MONGO_URI=mongodb://localhost:27017/noteworthy`.
- **Upstash Redis:**
  1. Create an active Redis database in the Upstash Console.
  2. Copy `UPSTASH_REDIS_REST_URL` (`https://...`) and `UPSTASH_REDIS_REST_TOKEN` from the **REST API → `.env`** tab.

### 3. Run in Development Mode
Start the backend and frontend in two separate terminals:

```bash
# Terminal 1 — Backend (http://localhost:5001)
cd backend
npm install
npm run dev

# Terminal 2 — Frontend (http://localhost:5173)
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

### 4. Production Build & Start (Single Server)
From the repository root (with `NODE_ENV=production` in `backend/.env`):

```bash
npm run build
npm run start
```

## Troubleshooting

| Issue | Likely Cause | Fix |
| :--- | :--- | :--- |
| `Failed to fetch notes` in the browser | Backend server is not running or crashed on startup | Check the backend terminal for MongoDB or Upstash errors first. |
| `UrlError: Upstash Redis client was passed an invalid URL` | `backend/.env` still has placeholder text (`<your_...>`) | Replace placeholders with real values starting with `https://` and restart the server. |
| `Rate Limiter Error: getaddrinfo ENOTFOUND ...upstash.io` | Inactive Upstash free-tier database was deleted or URL has a typo | Create a new free Redis database in Upstash and update `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN`. |
| MongoDB connection timeout or auth error | Current IP is not whitelisted or password contains unencoded special characters | Add your current IP in Atlas **Network Access** and use an alphanumeric DB password (or switch to local Docker MongoDB). |
| `npm` blocked on Windows PowerShell | PowerShell script execution policy restriction | Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` and reopen the terminal. |
| `esbuild` install scripts blocked (`npm` 12+) | New npm install-script policy | Run `npm install-scripts approve esbuild` inside `frontend/`. |

## Potential Future Enhancements

- User authentication and per-user note isolation (JWT)
- Search, filtering, and category/tag organization
- Markdown editor support and note pinning

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.