<div align="center">
  <img src="https://via.placeholder.com/150/09f/fff.png?text=Urban+Sight&font=roboto" alt="Urban Sight Logo" width="120" />
  <h1>🌆 Urban Sight (Frontend)</h1>
  <p><em>React 19 & Vite user interface for Urban Sight platform.</em></p>
</div>

<p align="center">
  <img src="https://img.shields.io/badge/React-19.2.0-blue?style=for-the-badge&logo=react" alt="React" />
  <img src="https://img.shields.io/badge/Vite-7.3.1-646CFF?style=for-the-badge&logo=vite" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?style=for-the-badge&logo=tailwind-css" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Leaflet-1.9.4-199900?style=for-the-badge&logo=leaflet" alt="Leaflet" />
</p>

---

## 📌 Frontend Overview
This directory contains the client-side code for **Urban Sight**, featuring a dynamic and responsive user interface built with the latest React 19 standards and bundled via Vite. 

It provides seamless interaction with the backend AI engine, allowing users to select destinations, interact with high-performance localized heatmaps, switch application themes (Dark/Light/Neon), and receive explainable intelligent routing metrics.

## 🚀 Running Locally

Ensure you are using at least Node v18+ to leverage the full React ecosystem utilized in this project.

```bash
# Install all required dependencies
npm install

# Start the Vite development server
npm run dev

# Build for production
npm run build
```

*(Note: Ensure the Python FastAPI backend is running concurrently on port 8000 for the AI integration to properly feed the UI).*

## 🧩 Key Architecture Details
- **Routing & Maps:** Uses `react-leaflet` to manage a multi-layer persistent map system.
- **Global Themes:** Deep support for dynamic CSS variables and native light/dark/neon system themes without disrupting map rendering or triggering remounting issues.
- **Responsive Animations:** Tailwind powered fluid layout transitions.

*Please refer to the main repository `README.md` in the root folder for full full-stack architecture context!*
