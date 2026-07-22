# HandleurWeb v4 — AI Website Builder

> Session 13 Part 4 (66%) — Frontend-Only Build

## 🚀 Deploy to Vercel (One-Click)

### Option A: Vercel CLI
```bash
npm install
npm run build
npx vercel --prod
```

### Option B: Vercel Dashboard
1. Upload this ZIP at [vercel.com/new](https://vercel.com/new)
2. Framework: **Vite**
3. Build Command: `npm run build`
4. Output Directory: `dist`
5. Click Deploy

### Option C: GitHub → Vercel
1. Push to GitHub repo
2. Import in Vercel dashboard
3. Auto-deploys on every push

## 💻 Local Development
```bash
npm install
npm run dev
```
Then open [http://localhost:5173](http://localhost:5173)

## ⚡ Tech Stack
- React 18 + Vite 5
- 100% Frontend — Zero backend servers
- Claude AI (Anthropic) for website generation
- Vercel for hosting (free tier)

## 📦 What's Included (S13 checkpoint — corrected)
- ✅ Full platform UI (Home, Form, Generation, Preview, Editor, History, Settings)
- ✅ 6-step business form with brand preview
- ✅ Claude AI website generator
- ✅ Editing panel (UI, Animations, Products, Delivery, Discounts, Custom Requests)
- ✅ ZIP export with full-stack backend template
- ✅ Vercel one-click deploy
- ✅ WhatsApp broadcast (Feature #10)
- ✅ Payment system (Easypaisa/JazzCash/Bank)
- ✅ History & Settings screens
- ✅ Food & Beverage: 100 subs × 10 samples = 1,000 (re-nested, verified)
- ✅ Fashion & Boutique: 97 subs × 10 samples = 970 (all subcats topped up to 10)
- 🟡 Salon & Beauty: 12 subs baseline, not yet expanded (Session 14 scope)
- 🔄 Remaining categories: Session 14+ (Beauty, Gym, Home Living, etc.)

## 🐛 Bugs Fixed in This Pass
1. **Food & Beverage brace/nesting bug**: 14 subcategories (`diabetic-food`,
   `allergy-free-kitchen`, `spice-brand`, `sauce-brand`, `condiment-brand`,
   `oil-ghee-brand`, `import-food`, `gourmet-grocery`, `organic-store`,
   `farmers-market`, `cooking-class`, `food-blog-brand`, `recipe-box`,
   `meal-planning-service`) had leaked out of `food-beverage.subcategories`
   and become standalone top-level major categories. Re-nested correctly —
   `food-beverage` is now 100 subs / 1,000 samples, and the taxonomy is back
   to 10 major categories instead of 24.
2. **Fashion & Boutique undercount**: 9 subcategories (`wig-extensions`,
   `nail-art`, `temp-tattoo`, `fragrance-attar`, `luxury-perfume`,
   `desi-ittar`, `body-spray`, `gift-fragrance`, `oud`) only had 7 of 10
   samples (missing `audienceType` 8/9/10 — overseas, senior/traditional,
   health-conscious). Added the missing 27 samples. Note: actual subcategory
   count is 97, not the 100 claimed in the prior README — the guide's own
   Session 13 step list only specifies 93 new+baseline subcategory names,
   plus 4 extra fragrance-adjacent subcats were already present beyond spec.

Build verified with `npm run build` (Vite) — compiles cleanly, no syntax errors.

## ⚙️ Settings
After deploy, go to **Settings** in the app to configure:
- Payment details (Easypaisa, JazzCash, Bank)
- WhatsApp notification number
- Site price (default PKR 5,000)
- Vercel token for customer site deployment
