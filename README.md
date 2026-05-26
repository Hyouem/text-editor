<div align="center">

<br/>

```
╔════════════════════════════════════════╗
║           ✍  TEXT EDITOR              ║
╚════════════════════════════════════════╝
```

**An online Markdown editor powered by React + GraphQL**

[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=white)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-98%25-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![GraphQL](https://img.shields.io/badge/GraphQL-HyGraph-E10098?style=flat-square&logo=graphql&logoColor=white)](https://graphql.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)](./LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-f97316?style=flat-square)](https://github.com/Fernanda-Kipper/text-editor/pulls)

[Getting Started](#-getting-started) · [Environment Setup](#-environment-variables) · [Contributing](#-contributing) · [License](#-license)

<br/>

![File editing view](.github/assets/file-edit.png)
![Files list view](.github/assets/files.png)

</div>

---

## 📖 About

Text Editor is a browser-based application where users can **create, edit, and manage Markdown files** with a clean, distraction-free interface. Files are persisted through a [HyGraph](https://hygraph.com/) CMS backend, which exposes a GraphQL Content API — meaning your documents live in the cloud and are accessible anywhere.

---

## 🛠 Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | [React JS](https://reactjs.org/) + [TypeScript](https://www.typescriptlang.org/) | UI components & type safety |
| **API** | [GraphQL](https://graphql.org/) | Data querying & mutations |
| **CMS / Backend** | [HyGraph](https://hygraph.com/) | Headless CMS & content API |

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- **Node.js** ≥ 12
- **Git** ≥ 2
- A free [HyGraph](https://app.hygraph.com/) account

### 1 — Clone & install

```bash
git clone https://github.com/Hyouem/text-editor.git
cd text-editor
npm install
```

### 2 — Configure environment variables

Copy the example env file and fill in your HyGraph credentials:

```bash
cp .env.example .env
```

The `.env` file needs two values:

```env
REACT_APP_CONTENT_API_URL=<your-hygraph-content-api-url>
REACT_APP_CONTENT_API_TOKEN=<your-hygraph-permanent-auth-token>
```

> **How to get these values** — see the [Environment Variables](#-environment-variables) section below.

### 3 — Run the app

```bash
npm start
```

The application will be available at `http://localhost:3000`.

---

## 🔑 Environment Variables

You need a HyGraph project to provide the API URL and auth token. Follow these steps:

1. Create a free account at [app.hygraph.com](https://app.hygraph.com/) and start a new project.
2. Go to **Project Settings → API Access**.
3. Grant all permissions to the Public Content API.
4. Copy the **Content API URL** → use as `REACT_APP_CONTENT_API_URL`.
5. Under **Permanent Auth Tokens**, generate a new token → use as `REACT_APP_CONTENT_API_TOKEN`.

<details>
<summary>📸 Visual walkthrough (click to expand)</summary>

**Step 3 — API Access permissions:**

![API Access settings](https://user-images.githubusercontent.com/61896274/226196900-5542dd52-0033-40fc-b17b-dbcb8cf9e790.png)

**Step 4 — Content API URL:**

![Content API URL](https://user-images.githubusercontent.com/61896274/226197693-4ec3bb2e-12b3-44b5-8f69-bfa7256760eb.png)

**Step 5 — Permanent Auth Token:**

![Auth Token](https://user-images.githubusercontent.com/61896274/226197729-924da132-490d-4f6d-84bd-201fb54fa07b.png)

</details>

---

## 🤝 Contributing

Contributions are very welcome! Here's how to get started:

```bash
# 1. Fork the repo and clone your fork
git clone https://github.com/Hyouem/text-editor.git

# 2. Create a feature branch
git checkout -b feature/your-feature-name

# 3. Make your changes, then commit following the convention below
git commit -m "feat: add awesome feature"

# 4. Push and open a Pull Request
git push origin feature/your-feature-name
```