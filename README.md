# 🔖 Linknest – The Ultimate Bookmark Manager

**Linknest** is a beautifully designed, feature-rich bookmark manager that helps you organize, search, and manage your saved links efficiently. Built with modern web technologies, it delivers a seamless and responsive experience across devices.

---

## ✨ Features

- 📌 **Smart Bookmarking** — Save bookmarks with metadata (title, description, favicon).
- 🗂️ **Folders & Tags** — Organize your bookmarks with folders or tag-based grouping.
- 🔍 **Powerful Search** — Full-text search across all bookmarks.
- ⭐ **Favorites** — Pin important bookmarks for quick access.
- 🔄 **Real-time Sync** — Sync your bookmarks across devices.
- 🧠 **Minimal, Fast UI** — Clean interface built with modern design principles.
- 📤 **Import / Export** — Easily move bookmarks in/out from other services.

---

## 🛠 Tech Stack

| Layer        | Tech                          |
|--------------|-------------------------------|
| Frontend     | Next.js, React, TypeScript    |
| UI           | shadcn/ui, Tailwind CSS       |
| Backend      | tRPC (typesafe API layer)     |
| ORM          | Prisma                        |
| Database     | NeonDB                        |
| Auth (Optional) | NextAuth.js or Custom JWT |
| Deployment   | Vercel / Custom Hosting       |

---

## 📦 Getting Started

Clone the repository and set up your environment:

```bash
git clone https://github.com/yourusername/linknest.git
cd linknest

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Update .env with your values

# Run migrations
npx prisma migrate dev

# Start the dev server
npm run dev
