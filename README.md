# 🍛 Spice Garden — Local Restaurant Website

> A professional, fully responsive website built for a local Indian restaurant.  
> Built with pure **HTML · CSS · JavaScript** — no frameworks, no dependencies.

---

## 📁 Project Structure

```
spice-garden/
├── index.html       ← Complete website (single file)
└── README.md        ← You are here
```

---

## 🚀 How to Run the Project

### Option 1 — Open Directly (Quickest)

1. Download `index.html`
2. Double-click the file
3. It opens in your browser instantly ✅

### Option 2 — VS Code + Live Server (Recommended)

1. Open **VS Code**
2. Open the `spice-garden/` folder → `File > Open Folder`
3. Install the **Live Server** extension  
   _(Extensions panel → search "Live Server" by Ritwick Dey → Install)_
4. Right-click `index.html` → **"Open with Live Server"**
5. Browser opens at `http://127.0.0.1:5500` with auto-reload on save ✅

---

## 🌐 How to Deploy (Make it Live Online — Free)

### ▸ Netlify Drop (Easiest — 30 seconds)

1. Go to [https://app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop the `spice-garden/` folder onto the page
3. Your site is live at a free URL like `https://spicy-garden-abc123.netlify.app` ✅

### ▸ GitHub Pages (Free)

1. Create a free account at [https://github.com](https://github.com)
2. Create a new repository named `spice-garden`
3. Upload `index.html` to the repository
4. Go to **Settings → Pages → Source → main branch**
5. Your site is live at `https://yourusername.github.io/spice-garden` ✅

### ▸ Vercel (Free)

1. Go to [https://vercel.com](https://vercel.com)
2. Sign in with GitHub
3. Import the repository → Deploy
4. Live at `https://spice-garden.vercel.app` ✅

---

## 🎨 Website Sections

| Section                   | Description                                               |
| ------------------------- | --------------------------------------------------------- |
| **Navbar**                | Fixed top nav with smooth scroll links + mobile hamburger |
| **Hero**                  | Full-screen split layout with headline, stats & CTAs      |
| **Marquee Strip**         | Animated scrolling banner with key highlights             |
| **About**                 | Story, image stack, feature highlights                    |
| **Menu**                  | Filterable dish cards (All / Veg / Non-Veg / Desserts)    |
| **Testimonials**          | 3 customer reviews with star ratings                      |
| **Contact & Reservation** | Form + address + opening hours                            |
| **Google Maps**           | Embedded map with overlay location card                   |
| **Footer**                | Brand info, links, social icons                           |
| **Floating Buttons**      | WhatsApp + Call buttons fixed on screen                   |

---

## ✏️ How to Customize

### Change Restaurant Name

Search for `Spice Garden` in `index.html` and replace with your restaurant name.

### Change Phone Number

Search for `9876543210` — replace all occurrences with the real number.

### Change Address

Search for `Saheed Nagar` — update all address references.

### Change Colors

Edit the CSS variables at the top of the `<style>` block:

```css
:root {
  --cream: #faf6ee; /* Background */
  --gold: #c9933a; /* Accent color */
  --rust: #8b3a1e; /* Primary buttons */
  --brown: #3e2208; /* Headings */
}
```

### Add / Edit Menu Items

Find the `menuItems` array in the `<script>` section:

```js
const menuItems = [
  {
    name: "Your Dish Name",
    desc: "Short description of the dish.",
    price: "₹250",
    spice: "🌶️🌶️", // leave empty '' for no spice
    category: "veg", // 'veg' | 'nonveg' | 'dessert'
    badge: "Bestseller", // leave empty '' for no badge
    emoji: "🍛",
  },
  // ...
];
```

### Update Google Maps Location

Replace the `src` URL inside the `<iframe>` with your own Google Maps embed link:

1. Go to [https://maps.google.com](https://maps.google.com)
2. Search your restaurant location
3. Click **Share → Embed a map → Copy HTML**
4. Paste the `src="..."` URL into the iframe in `index.html`

### Update Opening Hours

Find the `.hours-grid` section and edit the day/time values directly in the HTML.

---

## 📱 Mobile Responsiveness

The site is fully responsive with breakpoints at:

- **900px** — tablet layout (single column, hamburger nav)
- **600px** — mobile layout (stacked forms, adjusted spacing)

---

## ✅ Features Checklist

- [x] Clean, professional design
- [x] Mobile-friendly & responsive
- [x] Fast loading (no external dependencies)
- [x] Clear services and contact details
- [x] Google Maps embed
- [x] WhatsApp floating button
- [x] Call floating button
- [x] Contact / Reservation form
- [x] Scroll animations
- [x] Filterable menu
- [x] Customer testimonials
- [x] Animated marquee strip
- [x] Fixed navigation with smooth scroll

---

## 💼 Business Pitch Summary

> **Problem:** The restaurant has no online presence, making it invisible to customers who search online before choosing where to eat.

> **Solution:** This website gives the business a professional digital storefront — showcasing the menu, building trust through reviews, and letting customers reserve tables 24/7 without calling.

> **Benefits:**
>
> - Customers can find the restaurant on Google
> - Menu is visible before customers arrive
> - Table reservations without phone calls
> - WhatsApp button drives direct orders
> - Builds credibility and professionalism

---

## 🛠 Technologies Used

| Technology         | Purpose                                      |
| ------------------ | -------------------------------------------- |
| HTML5              | Page structure and content                   |
| CSS3               | Styling, animations, responsive layout       |
| Vanilla JavaScript | Menu filtering, form handling, scroll reveal |
| Google Fonts       | Playfair Display + DM Sans typography        |
| Google Maps Embed  | Location display                             |

---

## 📄 License

Free to use for educational and business purposes.  
Built as part of a local business web presence project.

---

_Built with ❤️ for local business growth — Spice Garden, Bhubaneswar_
