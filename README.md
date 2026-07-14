# 🌌 NovaChain Studio — Web3 Interface Portfolio

[![CI Status](https://github.com/Manoj-11-Dahal/portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/Manoj-11-Dahal/portfolio/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Node.js](https://img.shields.io/badge/Node.js-v18+-green.svg)](https://nodejs.org/)

**NovaChain Studio** is a high-performance, cinematic Web3 portfolio template built for developers and studios who prioritize speed, privacy, and visual impact. It features a custom-rendered 3D black hole background, data-driven content management, and a lightweight "No-Wallet" architecture.

> [!IMPORTANT]
> **Privacy-First Web3:** This project intentionally avoids heavy wallet libraries (Web3.js/Ethers.js) and MetaMask popups. It treats the absence of wallet tracking as a UX advantage, focusing on clarity and performance.

---

## ✨ Key Features

- **🚀 Performance-First:** Built with Express, EJS, and a tiny (~50 line) HTMX-inspired engine for seamless partial updates.
- **🕳️ 3D Cinematic Background:** Real-time rendered `blackhole.glb` with scroll-driven animation frames.
- **📊 Data-Driven:** 100% of the content (projects, skills, services, testimonials) is managed via simple JSON files in `/data`.
- **⌨️ Pro UX:** Includes a Command Palette (`⌘K`), keyboard shortcuts, and a global State Management system.
- **🛡️ Secure:** Hardened with `helmet.js`, honeypot spam protection on contact forms, and no third-party tracking.
- **📱 Responsive & Motion-Rich:** Smooth animations powered by the `motion` library, optimized for all devices.

---

## 🛠️ Tech Stack

- **Backend:** Node.js, Express.js
- **Templating:** EJS (Embedded JavaScript)
- **Frontend Logic:** Mini-HTMX (Custom), Vanilla JS
- **Styling:** Modern CSS (Variables, Grid, Flexbox)
- **3D Engine:** Three.js / Custom GLB Renderer
- **Animations:** Motion (formerly Framer Motion for vanilla JS)
- **Deployment:** Docker, Render, Railway, VPS (PM2)

---

## 🚀 Quick Start

### 1. Prerequisites
- Node.js (v18 or higher)
- Python 3 (required only for regenerating the 3D model)

### 2. Installation
```bash
# Clone the repository
git clone https://github.com/Manoj-11-Dahal/portfolio.git
cd portfolio

# Install dependencies
npm install
```

### 3. Run Development Server
```bash
npm start
```
The application will be live at `http://localhost:3000`.

---

## 📁 Project Structure

```text
├── data/               # JSON datasets (Edit your content here!)
├── public/
│   ├── js/             # Core logic: State, Three-bg, Mini-HTMX
│   ├── models/         # 3D assets (blackhole.glb)
│   └── css/            # Global styles and theme
├── scripts/            # Build & generation utilities
├── views/              # EJS templates and HTMX partials
└── server.js           # Express server configuration
```

---

## ✍️ Customizing Content

You don't need to touch the HTML to update your portfolio. Simply edit the JSON files in the `/data` directory:

| File | Updates |
| :--- | :--- |
| `profile.json` | Brand name, bio, social links, and hero stats. |
| `projects.json` | Project grid, categories, and case study details. |
| `services.json` | Your service offerings and value props. |
| `pricing.json` | Service packages and rate cards. |
| `skills.json` | Technical stack and expertise groups. |
| `site-meta.json` | Global metadata, versions, and animation settings. |

---

## 🕹️ Advanced Controls

The portfolio features a built-in **State Panel** and **Command Palette** for power users:

- **Command Palette:** Press `⌘K` (or `Ctrl+K`) to navigate sections or toggle features.
- **Motion Toggle:** Pause background animations for reduced motion preferences.
- **Quality Selector:** Cycle through `Low` to `Ultra` graphics settings for the 3D renderer.
- **State Observer:** Track real-time scroll progress and renderer frames.

---

## 🚢 Deployment

This repository is ready for production deployment:

### **Render / Railway**
The project includes `render.yaml` and `railway.json`. Simply connect your GitHub repo to either service.

### **Docker**
```bash
docker build -t novachain-portfolio .
docker run -p 3000:3000 novachain-portfolio
```

### **VPS (using SSH/PM2)**
A GitHub Action is included in `.github/workflows/deploy-vps.yml` to automate deployments to your own server.

---

## 📜 License

This project is currently provided as a custom portfolio starter. Please add your preferred license before publishing publicly.

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

Built with ❤️ by [Manoj Dahal](https://github.com/Manoj-11-Dahal)
