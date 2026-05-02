<html><head></head><body><h1>Developer Guide — AWS Cloud Club Website</h1><p>A practical guide for developers on what to edit, what not to touch, and how the project is structured.</p><hr><h2>🚀 Getting Started</h2><pre><code class="language-bash">npm install       # install dependencies (run once)
npm run dev       # start local dev server at http://localhost:3000
npm run build     # build for production
npm run lint      # check code quality
</code></pre><p>👉 Always run <code inline="">npm run dev</code> while making changes so you can see updates live.</p><hr><h2>📁 Project Structure</h2><pre><code>app/
  page.tsx           → Home page (main content)
  about/page.tsx     → About page
  team/page.tsx      → Team page
  events/page.tsx    → Events page
  join/page.tsx      → Join page
  globals.css        → Global styles + design tokens

components/
  Navbar.tsx         → Top navigation bar
  Footer.tsx         → Footer
  HeroVisual.tsx     → 3D globe (Three.js)
  CloudMascot.tsx    → 3D mascot
  JoinForm.tsx       → Join form (client-side)

public/
  aws-icons/         → AWS icons
  cloud_mascot.glb   → 3D model
  earth-day.jpg      → Static image
</code></pre><hr><h2>📍 Where Content Lives (IMPORTANT)</h2><p>There is <strong>NO CMS</strong> — everything is hardcoded.</p>
Section | File
-- | --
Home content | app/page.tsx
About page | app/about/page.tsx
Team members | app/team/page.tsx
Events | app/events/page.tsx
Join form logic | components/JoinForm.tsx

<hr></body></html>