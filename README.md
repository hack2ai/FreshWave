<div align="center">

# 🌊 FreshWave

**A zero-dependency Node.js HTTP server**

Built entirely on Node.js core modules — no frameworks, no external packages — with custom routing, async file handling, and proper HTTP status codes.

![Node.js](https://img.shields.io/badge/Node.js-v18%2B-339933?style=flat-square&logo=node.js&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-none-success?style=flat-square)
![License](https://img.shields.io/badge/license-Educational-blue?style=flat-square)

[**Live Demo**](https://assignment6-ruddy.vercel.app/) · [**Report Bug**](https://github.com/hack2ai/assignment6/issues) · [**Repository**](https://github.com/hack2ai/assignment6)

</div>

<br>

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Routes](#routes)
- [Getting Started](#getting-started)
- [How It Works](#how-it-works)
- [License](#license)
- [Author](#author)

<br>

## Overview

FreshWave is a lightweight static site server that demonstrates how to build routing, error handling, and HTTP responses from scratch — using nothing but Node.js's built-in `http`, `fs`, and `path` modules. No Express, no middleware, no bloat.

<br>

## Features

| | |
|---|---|
| 🪶 **Zero dependencies** | Built entirely on Node.js core modules |
| 🧭 **Custom routing** | `/home`, `/about`, `/contact` handled manually |
| ✅ **Proper status codes** | `200 OK` for valid routes, `404 Not Found` otherwise |
| ⚡ **Async file reading** | Non-blocking `fs.readFile()` |
| 🎨 **Custom 404 page** | Styled error page for unmatched routes |
| ☁️ **Cloud-ready** | Dynamic port binding via `process.env.PORT` |
| 📝 **Well-documented** | Clean, commented source code throughout |

<br>

## Tech Stack

<table>
<tr>
<td><b>Language</b></td>
<td>JavaScript · HTML5 · CSS3</td>
</tr>
<tr>
<td><b>Runtime</b></td>
<td>Node.js v18+</td>
</tr>
<tr>
<td><b>Core Modules</b></td>
<td><code>http</code> · <code>fs</code> · <code>path</code></td>
</tr>
<tr>
<td><b>Hosting</b></td>
<td>Vercel</td>
</tr>
<tr>
<td><b>Tooling</b></td>
<td>Git · npm · VS Code</td>
</tr>
</table>

<br>

## Project Structure

```
assignment6/
├── server.js         # Main HTTP server
├── package.json      # Project config & start script
├── vercel.json        # Vercel deployment config
├── home.html          # Home page (/home)
├── about.html          # About page (/about)
└── contact.html         # Contact page (/contact)
```

<br>

## Routes

| Method | Route | Status | Description |
|:------:|-------|:------:|-------------|
| `GET` | `/` | `200` | Redirects to home page |
| `GET` | `/home` | `200` | Hero section, services, achievements |
| `GET` | `/about` | `200` | Team, values, company story |
| `GET` | `/contact` | `200` | Booking form & contact info |
| `GET` | `/*` | `404` | Custom not-found page |

<br>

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

<br>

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
      ├── Match found   →  200 OK + HTML response
      └── No match       →  Custom 404 page
```

**Key concepts:**

- `http.createServer()` — creates the HTTP server
- `module.exports` — exports the handler for Vercel's serverless runtime
- `process.env.PORT` — dynamic port binding for cloud deployment
- `res.writeHead()` — sets HTTP status codes and headers
- A plain route-mapping object — clean, modular routing without a framework

<br>

## License

Built for educational purposes as part of a Web Development course assignment.

<br>

## Author

**hack2ai**

[![GitHub](https://img.shields.io/badge/GitHub-hack2ai-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/hack2ai)

<br>

<div align="center">

⭐ **If you found this useful, consider starring the repo!** ⭐

</div>
