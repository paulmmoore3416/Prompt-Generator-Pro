# 🚀 PromptVault Pro — AI Prompt Library & Tester

<div align="center">
  <img src="siteimages/Screenshot From 2026-06-09 09-24-30.png" alt="PromptVault Pro Hero" width="100%" />
  <br />
  <p align="center">
    <strong>The AI prompts that actually ship work.</strong>
    <br />
    A curated vault of battle-tested prompts for business, content, marketing, and productivity.
  </p>
  
  <p align="center">
    <a href="https://www.promptvaultpro.live"><strong>www.promptvaultpro.live</strong></a>
    <br />
    <em>(Alternate link: <a href="https://prompt-vault-pro.lovable.app">prompt-vault-pro.lovable.app</a>)</em>
  </p>

  <p align="center">
    <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19" />
    <img src="https://img.shields.io/badge/TanStack-Start-FF4154?style=for-the-badge&logo=tanstack&logoColor=white" alt="TanStack Start" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-4.0-06B6D4?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS 4" />
    <img src="https://img.shields.io/badge/Supabase-Auth_%26_DB-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
    <img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  </p>
</div>

---

## ✨ Overview

**PromptVault Pro** is a comprehensive platform designed for creators, founders, and marketers who want to leverage AI without the friction. It provides a curated library of high-performing prompts that are ready to use. Unlike static lists, PromptVault Pro features a **built-in AI tester**, allowing users to run prompts instantly with custom variables—no API keys or complex setup required.

Built with the latest cutting-edge web technologies, it offers a blazing-fast, type-safe, and visually stunning experience.

## 🛠️ Key Features

- **📚 Curated Library:** Hand-picked prompts categorized for real-world use cases (Business, Marketing, Content, etc.).
- **⚡ Instant Testing:** Run any prompt live with built-in AI. See the output in seconds without leaving the app.
- **🎯 Dynamic Variables:** Auto-detects `{{variables}}` in prompts and generates fillable UI fields automatically.
- **💖 Personal Toolkit:** Save your favorite prompts to your private library for quick access later.
- **🛡️ Secure Auth:** Robust authentication and database management powered by Supabase.
- **📈 Analytics & Dashboard:** Track your prompt usage and manage your collection from a central hub.

---

## 🖼️ Visual Showcase

### 🏠 Landing Page & Hero
The gateway to the vault, designed for conversion and clarity.
<img src="siteimages/Screenshot From 2026-06-09 09-24-30.png" width="100%" />

### 🔍 Prompt Library
Browse through hundreds of battle-tested prompts with advanced filtering.
<img src="siteimages/Screenshot From 2026-06-09 09-25-10.png" width="100%" />

### 🧪 Live AI Tester
Test prompts in real-time. Fill in variables and get instant AI-generated results.
<img src="siteimages/Screenshot From 2026-06-09 09-25-43.png" width="100%" />

### 📊 User Dashboard
Manage your saved prompts, favorites, and account settings in one place.
<img src="siteimages/Screenshot From 2026-06-09 09-25-21.png" width="100%" />

### 🔐 Auth & Onboarding
Seamless sign-up and login experience powered by Supabase and Lovable.
<img src="siteimages/Screenshot From 2026-06-09 09-25-04.png" width="100%" />

### 📱 More From The App
<div align="center">
  <img src="siteimages/Screenshot From 2026-06-09 09-25-16.png" width="48%" />
  <img src="siteimages/Screenshot From 2026-06-09 09-25-18.png" width="48%" />
  <br />
  <img src="siteimages/Screenshot From 2026-06-09 09-25-56.png" width="48%" />
  <img src="siteimages/Screenshot From 2026-06-09 09-26-24.png" width="48%" />
  <br />
  <img src="siteimages/Screenshot From 2026-06-09 09-26-54.png" width="48%" />
  <img src="siteimages/Screenshot From 2026-06-09 09-27-00.png" width="48%" />
</div>

---

## 🏗️ Technical Deep Dive

### Database Schema (Supabase/PostgreSQL)
The application uses a robust relational schema with Row Level Security (RLS) to ensure data integrity and user privacy.

- **`profiles`:** User metadata and subscription tier tracking.
- **`prompts`:** The core curated library accessible to all users.
- **`favorites`:** Many-to-many relationship mapping users to their saved prompts.
- **`user_prompts`:** Private prompts created by users for their own use.

### Prompt Variable Engine
The "Live Tester" uses a custom regex-based parser to identify `{{variables}}` within prompt strings. These are then dynamically mapped to React Hook Form inputs, allowing for a seamless user experience when testing complex AI instructions.

---

## 💻 Tech Stack

- **Frontend Framework:** [React 19](https://react.dev/)
- **Full-stack Framework:** [TanStack Start](https://tanstack.com/start)
- **Routing:** [TanStack Router](https://tanstack.com/router)
- **Data Fetching:** [TanStack Query](https://tanstack.com/query)
- **Styling:** [Tailwind CSS 4.0](https://tailwindcss.com/) & [Shadcn UI](https://ui.shadcn.com/)
- **Icons:** [Lucide React](https://lucide.dev/)
- **Backend/Database:** [Supabase](https://supabase.com/)
- **Runtime:** [Bun](https://bun.sh/)
- **Build Tool:** [Vite](https://vitejs.dev/)

---

## 🚀 Getting Started

To run PromptVault Pro locally, follow these steps:

### Prerequisites
- [Bun](https://bun.sh/) (preferred) or Node.js
- Supabase account (for environment variables)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/paulmmoore3416/Prompt-Generator-Pro.git
   cd Prompt-Generator-Pro/codebase
   ```

2. **Install dependencies:**
   ```bash
   bun install
   ```

3. **Set up Environment Variables:**
   Create a `.env` file in the `codebase` directory and add your Supabase credentials:
   ```env
   VITE_SUPABASE_URL=your_supabase_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. **Run the development server:**
   ```bash
   bun dev
   ```
   The site will be available at `http://localhost:3000`.

---

## 💎 Pricing Models

PromptVault Pro offers flexible plans to suit your needs:

| Feature | Free ($0) | Premium ($3/mo) |
| :--- | :---: | :---: |
| Curated Prompts | 7 Prompts | **Full Library** |
| AI Tests | 5 per day | **Unlimited** |
| Save Favorites | ✅ | ✅ |
| Personal Prompts | ✅ | ✅ |
| CSV Export | ❌ | ✅ |
| Priority Support | ❌ | ✅ |

---

## 👨‍💻 Author

**Paul Moore**
- GitHub: [@paulmmoore3416](https://github.com/paulmmoore3416)
- Email: [paulmmoore3416@gmail.com](mailto:paulmmoore3416@gmail.com)
- Website: [www.promptvaultpro.live](https://www.promptvaultpro.live)

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<div align="center">
  Built with ❤️ for AI Creators and Makers.
</div>
