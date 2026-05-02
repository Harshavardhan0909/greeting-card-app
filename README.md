# ✦ WishCraft – Personalized Greetings App

> Create beautiful, personalized greeting cards overlaid with your photo and name — shareable in one tap.

![WishCraft](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)

---

## 🖼️ Features

| Feature | Status |
|---|---|
| Google / Email / Guest login | ✅ |
| Profile setup (name + photo) | ✅ |
| 17 categorized templates | ✅ |
| Live canvas preview (name + avatar overlay) | ✅ |
| Free / Premium content distinction | ✅ |
| Premium subscription popup | ✅ |
| Image composer (canvas merge) | ✅ |
| Native share sheet (Web Share API) | ✅ |
| WhatsApp / Email / Download fallback | ✅ |
| Fully responsive (mobile + desktop) | ✅ |

---

## 🚀 Quick Start

### Prerequisites
- **Node.js** 18 or higher
- **npm** 9 or higher

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/yourusername/wishcraft-app.git
cd wishcraft-app

# 2. Install dependencies
npm install

# 3. Start the development server
npm start
```

The app will open at **http://localhost:3000**

### Production Build

```bash
npm run build
```

Output is in the `/build` folder — deploy to Vercel, Netlify, or Firebase Hosting.

---

## 📁 Project Structure

```
wishcraft-app/
├── public/
│   └── index.html                  # HTML shell + Google Fonts
├── src/
│   ├── context/
│   │   └── AuthContext.js          # Global auth state (React Context)
│   ├── pages/
│   │   ├── LoginPage.js / .css     # Login flow (Google, Email, Guest)
│   │   ├── ProfileSetupPage.js/.css # Avatar + name setup
│   │   └── HomePage.js / .css      # Main template grid
│   ├── components/
│   │   ├── TemplateCard.js/.css    # Canvas preview card
│   │   ├── PersonalizeModal.js/.css # Editor + share
│   │   ├── PremiumModal.js/.css    # Subscription upsell
│   │   └── ProtectedRoute.js       # Auth guard
│   ├── utils/
│   │   ├── templates.js            # Template definitions (17 templates)
│   │   └── imageComposer.js        # Canvas composition engine
│   ├── App.js                      # Router setup
│   ├── index.js                    # React entry point
│   └── index.css                   # Global design system
├── TECHNICAL_APPROACH.md           # Full technical documentation
├── package.json
└── README.md
```

---

## 🎨 App Flow

```
/ (Login)
  ├── Google Login ──┐
  ├── Email Login ───┤──► /setup (Profile) ──► /home (Templates)
  ├── Sign Up ───────┘
  └── Guest ─────────────────────────────────► /home (Templates)

/home
  ├── Browse categories & search
  ├── Click Free template ──────────► PersonalizeModal
  │                                      ├── Edit name
  │                                      ├── Upload photo
  │                                      ├── Live canvas preview
  │                                      └── Share / Download
  └── Click Premium template ──────► PremiumModal (upsell)
                                         └── Subscribe ──► unlock all
```

---

## 🛠️ Tech Stack

- **React 18** – UI framework
- **React Router v6** – Client-side routing
- **Context API** – Auth state management
- **HTML5 Canvas API** – Image composition engine (no external library)
- **Web Share API** – Native sharing on mobile
- **Google Fonts** – Playfair Display, DM Sans, Cormorant Garamond
- **Vanilla CSS** – Custom design system with CSS variables

---

## 📄 Template Categories

| Category | Templates | Free | Premium |
|---|---|---|---|
| 🎂 Birthday | 4 | 2 | 2 |
| 💕 Anniversary | 3 | 2 | 1 |
| 🎉 Festivals | 4 | 2 | 2 |
| 🏆 Congratulations | 2 | 1 | 1 |
| 🙏 Thank You | 2 | 1 | 1 |
| ❤️ Love | 2 | 1 | 1 |

---

## 🔮 Future Roadmap

- [ ] Firebase Auth (real Google OAuth)
- [ ] Razorpay subscription integration
- [ ] Firestore template CMS
- [ ] AI-generated backgrounds
- [ ] Animated GIF export
- [ ] PWA / installable app
- [ ] Multi-language support

---

## 📝 License

MIT © 2025 WishCraft
