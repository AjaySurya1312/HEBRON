# Hebron Automotive Products Pvt. Ltd. — Corporate Website

Production corporate website built and deployed for **Hebron Automotive Products Pvt. Ltd.**, an IATF 16949:2016 certified Tier-1 manufacturer of precision aluminium die casting, CNC machining, and powder coating automotive components in Hosur, Tamil Nadu.

**Live Site:** [https://www.hebronautomotive.com/](https://www.hebronautomotive.com/)

## Key Features
- **8 Responsive Pages:** Home (`index.html`), About (`about.html`), Services (`services.html`), Products (`products.html`), Gallery (`gallery.html`), Internship (`internship.html`), Careers (`careers.html`), and Contact (`contact.html`)
- **Interactive Chatbot ("Hebro"):** Built-in knowledge-based conversational assistant (`chatbot.js`) covering company info, manufacturing processes, quality systems, materials, and careers
- **Interactive Forms:** Client-side validated Contact, Careers, and Internship application forms
- **Animations & UX:** Smooth scroll-driven motion powered by GSAP 3.12.5 (`ScrollTrigger`, `ScrollToPlugin`) and responsive navigation (`nav.js`)
- **SEO & Production Deployment:** Open Graph and Twitter Card metadata, embedded Google Maps, and Vercel clean-URL rewrites with security headers (`X-Content-Type-Options`, `X-Frame-Options`, `X-XSS-Protection`) and immutable static-asset caching (`vercel.json`)

## Tech Stack
- **Frontend:** HTML5, CSS3, Vanilla JavaScript, GSAP 3.12.5
- **Hosting & Config:** Vercel (`vercel.json`)
- **Local Dev:** `live-server` (`package.json`)

## Run Locally
```bash
npm run dev
```
Starts a local static preview server on `http://localhost:3000`.
