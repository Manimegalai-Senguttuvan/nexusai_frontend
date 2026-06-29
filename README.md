# NexusAI Pro

> AI-Powered Productivity Platform with Cinematic Scroll Animations, 3D Effects & Real-Time Collaboration

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Netlify-00C7B7?style=for-the-badge&logo=netlify)](https://agent-6a415eea2f37f--profound-hummingbird-dd1a15.netlify.app/)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/Manimegalai-Senguttuvan/nexusAI_frontend)

---

## ✨ Overview

**NexusAI Pro** is a next-generation productivity platform that combines AI assistance, task management, and real-time analytics in one visually stunning interface. Built with cinematic scroll animations, 3D effects, and glassmorphism design — it transforms boring productivity tools into an immersive experience.

---

## 🚀 Live Demo

**[🔗 Open Live Demo](https://agent-6a415eea2f37f--profound-hummingbird-dd1a15.netlify.app/)**

---

## 🎬 Features

| Feature | Description |
|---------|-------------|
| **🤖 6 AI Tools** | Chat, Write, Code, Image, Docs, Voice — switchable AI assistants |
| **📊 Real-Time Dashboard** | Auto-updating tasks with status tracking |
| **📈 Animated Analytics** | Live charts with scroll-triggered animations |
| **🎨 Glassmorphism UI** | Backdrop blur cards with gradient accents |
| **✨ Cinematic Animations** | 3D parallax, morphing backgrounds, floating orbs |
| **🖱️ Cursor Effects** | 400px radial glow following your mouse |
| **🌐 Particle Network** | 80 interactive particles with mouse repulsion |
| **🧲 Magnetic Buttons** | Spring physics buttons that follow cursor |

---

## 🛠 Tech Stack

| Category | Technologies |
|----------|-------------|
| **Frontend** | Next.js 15, React 19, TypeScript |
| **Styling** | Tailwind CSS, CSS 3D Transforms, Glassmorphism |
| **Animations** | Framer Motion, GSAP ScrollTrigger, Canvas API |
| **State** | Zustand |
| **Icons** | Lucide React |
| **Backend** | Next.js API Routes, Mock JWT Auth |

---

## 📦 Installation

```bash```
# Clone the repository
git clone https://github.com/Manimegalai-Senguttuvan/nexusAI_frontend.git

# Navigate to project
cd nexusAI_frontend

# Install dependencies
npm install

# Run development server
npm run dev

# Open http://localhost:3000

**Project Structure:**

nexusAI_frontend/
├── app/
│   ├── page.tsx              # Main landing page
│   ├── layout.tsx            # Root layout + providers
│   ├── globals.css           # Custom animations
│   ├── sections/             # Hero, Features, Chat, Dashboard, Analytics, Pricing, CTA
│   ├── components/           # Reusable UI components
│   ├── hooks/                # useScrollProgress, useMouse
│   └── api/                  # AI chat, tasks, analytics endpoints
├── components/ui/            # shadcn components
├── lib/                      # Utils, Zustand store
├── public/                   # Static assets
└── package.json

**Animation showcash**

| Animation           | Tech Used          |
| ------------------- | ------------------ |
| Cursor Glow         | CSS + JavaScript   |
| Parallax Scroll     | GSAP ScrollTrigger |
| 3D Card Flip        | Framer Motion      |
| Text Reveal         | CSS Keyframes      |
| Magnetic Buttons    | Framer Motion      |
| Particle Network    | Canvas API         |
| Morphing Background | SVG + CSS          |
| Floating Orbs       | CSS Animations     |

**🌐 Deployment**
# Build for production
npm run build

# Deploy to Netlify
netlify deploy --prod
