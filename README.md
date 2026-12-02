# Kasatria Junior Software Developer Assignment

An interactive 3D data visualization web application developed using **Three.js**, **JavaScript**, and **Google Sheets**.

## 🌐 Live Demo

**Website:** https://foonyx.github.io/kasatria-assignment/

## 📌 Project Overview

This project transforms Google Sheets data into an interactive 3D visualization inspired by the Three.js Periodic Table example.

The application retrieves information from a published Google Sheet and displays individual records as interactive cards. Users can explore the data through four different visualization layouts.

## ✨ Features

- **Google Authentication** – Sign in using a Google account.
- **Google Sheets Integration** – Retrieve data dynamically from Google Sheets in CSV format.
- **Interactive 3D Visualization** – Display 200 individual records as 3D cards.
- **Four Visualization Layouts:**
  - Table – Arranges records in 20 columns × 10 rows.
  - Sphere – Arranges records in a spherical formation.
  - Double Helix – Displays records in two spiral strands.
  - Grid – Arranges records in 5 columns × 4 rows × 10 layers.
- **Net Worth Colour Coding:**
  - Red – Below $100,000.
  - Orange – $100,000 to $200,000.
  - Green – Above $200,000.
- **Interactive Controls** – Switch between layouts and explore the visualization.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | Styling and layout |
| JavaScript | Application logic |
| Three.js | 3D visualization |
| Vite | Development server and production build |
| Google Sheets | Data source |
| Google Identity Services | Google Sign-In |
| GitHub Pages | Website hosting |
| GitHub Actions | Automated deployment |

## 📂 Project Structure

```text
kasatria-assignment/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── public/
├── src/
├── index.html
├── login.html
├── vite.config.js
├── package.json
├── package-lock.json
└── README.md
```

## 🚀 Run Locally

### Prerequisites

- Node.js and npm
- Git

### Installation

1. Clone the repository:

```bash
git clone https://github.com/foonyx/kasatria-assignment.git
```

2. Navigate to the project directory:

```bash
cd kasatria-assignment
```

3. Install dependencies:

```bash
npm install
```

4. Start the development server:

```bash
npm run dev
```

5. Open the local URL provided by Vite, usually:

```text
http://localhost:5173/
```

### Production Build

To generate the production files:

```bash
npm run build
```

The generated website files will be available in the `dist/` directory.

## 📊 Data Source

The application retrieves its data from a published Google Sheets worksheet in CSV format.

The dataset contains the following information:

- Name
- Photo
- Age
- Country
- Interest
- Net Worth

The CSV data is processed using JavaScript and converted into objects for the Three.js visualization.

## 🌍 Deployment

The application is hosted using **GitHub Pages**.

GitHub Actions automatically builds and deploys the application whenever changes are pushed to the `main` branch.

## 👨‍💻 Developer

**Foon Yul Xin**

GitHub: https://github.com/foonyx

---

*Developed as part of the Kasatria Junior Software Developer Assignment.*
