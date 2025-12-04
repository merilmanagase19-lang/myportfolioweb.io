# **Meril — Developer Portfolio**

A modern, animated, responsive portfolio website built with **HTML**, **TailwindCSS**, and lightweight **JavaScript**.
Designed to showcase projects, skills, and contact information in a clean and delightful UI.

---

## 🚀 **Features**

### **🌈 Stunning Visual Design**

* Animated multi-layer gradient background
* Smooth floating and shine effects
* Clean, accessible typography using *General Sans* & *Inter*

### **📌 Sections Included**

* **Hero** — Introduction and quick stats
* **About** — Background and philosophy
* **Skills** — Detailed skill categories with progress bars
* **Projects** — Filterable project grid + modal previews
* **Contact** — Demo form + quick email link
* **Resume** — Built-in printable resume panel

### **🧩 Interactivity**

* Project viewer modal
* Filter projects by category
* Toast notifications
* Copy-email button
* Resume panel with print-to-PDF support
* Demo contact form with success message

### **⚡ No frameworks required**

Everything runs on:

* Standard HTML
* Tailwind CDN
* Pure JavaScript
* No backend needed

---

## 📂 **Project Structure**

```
/
├── index.html        # Main portfolio file
├── README.md         # Project documentation
└── assets/           # (Optional) Images, icons, etc.
```

> All CSS is handled via Tailwind CDN + custom inline styles.
> All JS is embedded in a `<script>` tag at the bottom.

---

## 🛠️ **Technologies Used**

* **TailwindCSS** (via CDN)
* **Google Fonts (General Sans, Inter)**
* **Vanilla JavaScript**
* **SVG-based illustrations**

---

## 📦 **Setup & Usage**

### **1️⃣ Clone or download**

```bash
git clone https://github.com/your-username/your-portfolio.git
cd your-portfolio
```

### **2️⃣ Open in browser**

Just open `index.html`:

* Double-click the file, **or**
* Serve with a local server (recommended): 

```bash
npx serve .
```

---

## 📝 **Customization**

### 🔹 Update personal info

Search for:

```html
Meril
hello@meril.dev
Programmer
```

Replace with your own name & details.

### 🔹 Change project cards

Projects live inside `#projectGrid`:

```html
<article class="project-card" data-tags="frontend">
  <h3>UI Component Library</h3>
  ...
</article>
```

Duplicate or remove cards as needed.

### 🔹 Change skills

Skills are inside the `<section id="skills">`.

### 🔹 Edit resume panel

Located under:

```html
<!-- Resume (Printable) -->
<div id="resumePanel">
```

Modify job history, links, and skills.

---

## ☁️ **Deploying**

### **GitHub Pages**

1. Push project to GitHub
2. Go to **Settings → Pages**
3. Select the `main` branch
4. Done!

### **Netlify**

Drag & drop the folder into:  https://merilmanagase19-lang.github.io/myportfolioweb.io/
### **Vercel**

```bash
vercel deploy
```

---

## 🎯 **Notes**

* The contact form is **demo only** (no backend).
* Cloudflare auto-script at bottom can be removed if not needed.

---

## 📄 License

Feel free to use, modify, or adapt this template for your own portfolio.

