# ☁️ AWS Cloud Club Website — Developer Guide

This repository contains the source code for the AWS Cloud Club website. This guide provides a practical overview for developers on project structure, content management, and deployment.

---

## 🚀 Getting Started

Follow these commands to get your local environment running:

*   **Install Dependencies:** `npm install` (run once)
*   **Local Development:** `npm run dev` (starts server at `http://localhost:3000`)
*   **Production Build:** `npm run build`
*   **Linting:** `npm run lint` (checks code quality)

> **Note:** Always keep `npm run dev` running while making changes to see updates live in the browser.

---

## 📁 Project Structure

### Page Routes (`app/`)
*   `page.tsx`: The main Home page.
*   `about/page.tsx`: Club mission and history.
*   `team/page.tsx`: Member profiles.
*   `events/page.tsx`: Upcoming and past event listings.
*   `join/page.tsx`: Membership application page.
*   `globals.css`: Design tokens, theme variables, and global styles.

### Key Components (`components/`)
*   `Navbar.tsx`: Global navigation.
*   `Footer.tsx`: Social links and contact info.
*   `HeroVisual.tsx`: Three.js 3D globe animation.
*   `CloudMascot.tsx`: 3D AWS Cloud Club mascot.
*   `JoinForm.tsx`: Client-side logic for membership sign-ups.

### Static Assets (`public/`)
*   `aws-icons/`: Official AWS service icons.[cite: 8]
*   `cloud_mascot.glb`: The 3D model file for the mascot.[cite: 8]
*   `earth-day.jpg`: Texture for the 3D globe.[cite: 8]

---

## 📍 Where Content Lives

**Important:** This project does **not** use a CMS. All data is hardcoded into the respective files.[cite: 8]

| Section | File Path |
| :--- | :--- |
| **Home Content** | `app/page.tsx` |
| **About Details** | `app/about/page.tsx` |
| **Team Members** | `app/team/page.tsx` |
| **Events List** | `app/events/page.tsx` |
| **Join Form Logic** | `components/JoinForm.tsx` |

---

## ✅ What You SHOULD Edit

### 1. General Content
*   **Home Page:** Edit hero text, stats, and feature highlights in `app/page.tsx`.[cite: 8]
*   **About Page:** Update the timeline, values, and sponsors in `app/about/page.tsx`.[cite: 8]
*   **Footer:** Update email and social links in `components/Footer.tsx`.[cite: 8]

### 2. Lists & Arrays
Most dynamic content is stored in constant arrays. Simply add or edit objects in these files:
*   **Navigation:** Update the `links` array in `components/Navbar.tsx`.[cite: 8]
*   **Team:** Update the `team` array in `app/team/page.tsx`.[cite: 8]
*   **Events:** Update `upcomingEvents` or `pastEvents` in `app/events/page.tsx`.[cite: 8]

### 3. Join Form Backend
The form is currently simulated. To connect a database, update the `onSubmit` function in `components/JoinForm.tsx`:
```javascript
async function onSubmit(data) {
  await fetch("/api/join", {
    method: "POST",
    body: JSON.stringify(data),
  });
}
```

#### Edit the design tokens in app/globals.css to change the look and feel:

```
:root {
  --primary: #00e5ff;
  --background: #0a0a0a;
  --text: #ffffff;
}
```