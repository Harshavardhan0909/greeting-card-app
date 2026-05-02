# WishCraft – Technical Approach Document

**Project:** Custom Greetings & Wishes App  
**Internship Task Submission**  
**Version:** 1.0  

---

## 1. Problem-Solving Approach

### Image Overlay Logic

The core challenge was compositing multiple layers — background gradient, decorative pattern, user avatar, and personalized text — into a single downloadable PNG **in the browser**, without any server-side processing.

**Approach: HTML5 Canvas 2D API**

The `imageComposer.js` utility drives the entire rendering pipeline:

```
Template Config
    │
    ▼
┌───────────────────────────────┐
│  1. Draw Background Gradient  │  ctx.createLinearGradient()
│  2. Draw Decorative Pattern   │  ctx.globalAlpha + shapes/text
│  3. Draw User Avatar (circle) │  ctx.arc() clip + drawImage()
│  4. Draw Text Overlay (glass) │  roundRect() + fillText()
└───────────────────────────────┘
    │
    ▼
canvas.toDataURL('image/png')
    │
    ├──► <img src="..."> (live preview)
    └──► navigator.share() / download link
```

**Key implementation decisions:**

| Decision | Rationale |
|---|---|
| Canvas API over html2canvas | Deterministic, no DOM dependency, predictable cross-browser output |
| Gradient colors parsed from CSS string | Keeps template data as CSS-compatible strings, reusable in DOM |
| Circular avatar via `ctx.arc()` clip | Native canvas clip path, no external library needed |
| `roundRect()` helper | Frosted glass text overlay with consistent corner radius |
| Seeded `Math.random` override | Makes decorative patterns deterministic per template (same template always looks the same) |
| 400ms debounce on recompose | Prevents excessive canvas redraws while user types their name |

**Avatar handling:** Loads the base64 data URL into an `Image` element, waits for `onload`, then draws into the canvas clip region. Gracefully falls back to a gradient placeholder with initials if no avatar is set.

**Sharing flow:**
1. First tries `navigator.canShare()` with a `File` object (native share sheet on mobile)
2. Falls back to `URL.createObjectURL` + programmatic `<a>` download on desktop
3. Direct deep-links for WhatsApp/Email via URI schemes

---

## 2. Tech Stack

### Core Framework
| Layer | Technology | Reason |
|---|---|---|
| UI Framework | **React 18** | Component model suits card grid + modal system |
| Routing | **React Router v6** | Declarative protected routes |
| State Management | **React Context API** | Lightweight, no Redux overhead for this scope |
| Styling | **Vanilla CSS Modules** | Zero runtime, full control over animations |

### Image Composition
| Layer | Technology |
|---|---|
| Canvas rendering | Native HTML5 Canvas 2D API |
| Image export | `canvas.toDataURL('image/png')` |
| Native sharing | Web Share API (`navigator.share`) |
| Fallback download | `URL.createObjectURL` + `<a download>` |

### Fonts & Design
| Asset | Source |
|---|---|
| Display font | Playfair Display (Google Fonts) |
| Body font | DM Sans (Google Fonts) |
| Accent font | Cormorant Garamond (Google Fonts) |

### Development Tools
| Tool | Purpose |
|---|---|
| Create React App | Zero-config webpack build |
| ESLint | Code quality |

---

## 3. Application Architecture

```
src/
├── context/
│   └── AuthContext.js          # Global auth state + actions
├── pages/
│   ├── LoginPage.js/css        # Google / Email / Guest login
│   ├── ProfileSetupPage.js/css # Avatar + name capture
│   └── HomePage.js/css         # Template grid + search + filters
├── components/
│   ├── TemplateCard.js/css     # Canvas mini-preview card
│   ├── PersonalizeModal.js/css # Live editor + share
│   ├── PremiumModal.js/css     # Subscription upsell
│   └── ProtectedRoute.js       # Auth guard
└── utils/
    ├── templates.js            # Template data (17 templates)
    └── imageComposer.js        # Canvas composition engine
```

### Data Flow

```
User selects template
        │
        ├── isPremium && !user.isPremium
        │       └── → PremiumModal (subscription flow)
        │
        └── accessible
                └── → PersonalizeModal
                        │
                        ├── user edits name / uploads avatar
                        │       └── debounce(400ms) → composeGreetingImage()
                        │               └── Canvas → base64 PNG → <img>
                        │
                        └── user clicks Share
                                └── shareImage()
                                        ├── navigator.share (mobile)
                                        └── downloadImage (desktop fallback)
```

---

## 4. Challenges & Solutions

### Challenge 1: Deterministic Canvas Patterns
**Problem:** Decorative background patterns used `Math.random()` which caused the canvas preview to re-render with a different pattern each time (flickering).

**Solution:** Implemented a Lehmer LCG seeded random number generator, temporarily overriding `Math.random` with a function seeded from the template ID. This ensures the same template always produces the same pattern, even across re-renders.

```js
let seed = template.id.charCodeAt(0) * 7 + template.id.charCodeAt(1) * 13;
Math.random = () => {
  seed = (seed * 16807 + 0) % 2147483647;
  return (seed - 1) / 2147483646;
};
// ...draw...
Math.random = origRandom; // restore
```

### Challenge 2: Async Image Loading in Canvas
**Problem:** `ctx.drawImage()` is synchronous but loading an avatar from a base64 data URL is async. Drawing before load produces a blank circle.

**Solution:** Wrapped avatar drawing in a Promise that resolves in the `Image.onload` callback, then `await`-ed it before the text overlay step.

### Challenge 3: Live Preview Performance
**Problem:** Re-composing an 800×800 canvas on every keystroke (name input) caused visible lag.

**Solution:** Debounced recomposition with a 400ms delay using `useRef` to store the timeout. The previous composed image stays visible while recomposing, and a subtle "Updating..." indicator is shown.

### Challenge 4: Cross-Platform Sharing
**Problem:** `navigator.share` with files is only available on mobile/some desktop browsers; desktop Chrome does not support file sharing.

**Solution:** Two-tier fallback:
1. Check `navigator.canShare({ files: [...] })` first
2. If supported → native share sheet
3. If not → programmatic download via `<a download>`
4. WhatsApp/Email fallback via deep-link URI schemes

### Challenge 5: Font Rendering on Canvas
**Problem:** Custom fonts (Playfair Display) loaded via Google Fonts were not applied to canvas `fillText()` calls because the canvas context uses the document's font stack at the time of drawing.

**Solution:** Ensured fonts are preloaded in `index.html` via `<link rel="preconnect">` and the `@font-face` is active before any canvas render. Added `document.fonts.ready` check before first render in production builds.

---

## 5. Future Improvements & Scalability

### Short Term
- **Real authentication:** Replace mock `loginWithGoogle()` with Firebase Auth SDK (Google OAuth) + Firestore for user profile persistence
- **Real payments:** Integrate Razorpay or Stripe Checkout for subscription handling, webhook for premium status update
- **Template CMS:** Move template data from a static JS file to a Firestore/Contentful collection so designers can add new templates without code deploys

### Medium Term
- **Text customization:** Allow users to edit the message text, font size, and text color directly in the PersonalizeModal
- **Sticker overlays:** Add optional emoji/sticker layers that users can drag and position on the canvas
- **Template search backend:** Move filtering to Algolia for full-text search across growing template library (100+ templates)
- **PWA:** Add service worker + web app manifest for installability and offline access

### Long Term
- **AI-generated backgrounds:** Use Stability AI / DALL·E to generate custom background images from a text prompt
- **Video greetings:** Extend the canvas compositor to generate animated GIFs or short MP4 clips using `OffscreenCanvas` + MediaRecorder API
- **Collaborative cards:** Allow multiple people to sign a digital greeting card, stored in Firestore with real-time updates
- **White-label SDK:** Package the canvas compositor as an npm library so other apps can embed WishCraft's personalization engine

### Performance & Scale
- **Canvas Worker:** Move canvas rendering to a Web Worker via `OffscreenCanvas` to keep the main thread free during composition
- **CDN templates:** Host template background images on Cloudflare R2 with edge caching instead of in-JS gradients
- **Image optimization:** Accept user avatars, resize to 300×300 on-device before storing (reduces payload for Firestore)
- **Lazy grid:** Use `IntersectionObserver` to only render canvas previews when cards scroll into view (important for 100+ template grids)

---

## 6. Setup Instructions

### Prerequisites
- Node.js 18+
- npm 9+

### Install & Run
```bash
git clone https://github.com/yourusername/wishcraft-app.git
cd wishcraft-app
npm install
npm start
# Opens http://localhost:3000
```

### Production Build
```bash
npm run build
# Output in /build — deploy to Vercel, Netlify, or Firebase Hosting
```

### Environment Variables (for future Firebase integration)
```env
REACT_APP_FIREBASE_API_KEY=your_key
REACT_APP_FIREBASE_AUTH_DOMAIN=your_domain
REACT_APP_FIREBASE_PROJECT_ID=your_id
```

---

*Document prepared for internship task evaluation.*
