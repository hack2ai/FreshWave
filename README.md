<div align="center">

# 🌊 FreshWave

### A zero-dependency Node.js HTTP server

Built entirely on Node.js core modules — no frameworks, no external packages. Serves multiple HTML pages with custom routing, async file handling, and proper HTTP status codes.

[**Live Demo**](https://assignment6-ruddy.vercel.app/) · [**GitHub Repo**](https://github.com/hack2ai/assignment6)

</div>

---

## Overview

FreshWave is a lightweight static site server demonstrating how to build routing, error handling, and HTTP responses from scratch using only Node.js's built-in `http`, `fs`, and `path` modules.

## Features

- **Zero dependencies** — built entirely on Node.js core modules
- **Custom routing** — `/home`, `/about`, `/contact`
- **Proper status codes** — `200 OK` for valid routes, `404 Not Found` otherwise
- **Async file reading** — non-blocking `fs.readFile()`
- **Custom 404 page** — styled error page for unmatched routes
- **Cloud-ready** — dynamic port via `process.env.PORT` for Vercel deployment
- **Well-documented** — clean, commented source code

## Tech Stack

| Category | Details |
|---|---|
| Language | JavaScript, HTML5, CSS3 |
| Runtime | Node.js v18+ |
| Core Modules | `http`, `fs`, `path` |
| Hosting | Vercel |
| Tooling | Git, npm, VS Code |

## Project Structure

```
assignment6/
├── server.js        # Main HTTP server
├── package.json     # Project config & start script
├── vercel.json       # Vercel deployment config
├── home.html         # Home page (/home)
├── about.html         # About page (/about)
└── contact.html        # Contact page (/contact)
```

## Routes

| Method | Route | Status | Description |
|---|---|---|---|
| `GET` | `/` | `200` | Redirects to home page |
| `GET` | `/home` | `200` | Hero section, services, achievements |
| `GET` | `/about` | `200` | Team, values, company story |
| `GET` | `/contact` | `200` | Booking form & contact info |
| `GET` | `/*` | `404` | Custom not-found page |

## Getting Started

**Prerequisites:** [Node.js](https://nodejs.org/) v18 or higher

```bash
# Clone the repository
git clone https://github.com/hack2ai/assignment6.git
cd assignment6

# Run the server
node server.js
```

Then open in your browser:

```
http://localhost:3000/home
http://localhost:3000/about
http://localhost:3000/contact
```

## How It Works

```
Client Request
      │
      ▼
HTTP Server (http.createServer)
      │
      ▼
Route Matching (ROUTES object)
      │
      ├── Match found   → 200 OK + HTML response
      └── No match       → Custom 404 page
```

**Key concepts:**
- `http.createServer()` — creates the HTTP server
- `module.exports` — exports the handler for Vercel's serverless runtime
- `process.env.PORT` — dynamic port binding for cloud deployment
- `res.writeHead()` — sets HTTP status codes and headers
- A plain route-mapping object — clean, modular routing without a framework

## License

Built for educational purposes as part of a Web Development course assignment.

## Author

**hack2ai** · [GitHub](https://github.com/hack2ai)
