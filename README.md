# 🌐 Mohammednur Seid — Personal Portfolio

[![Live Site](https://img.shields.io/badge/Live%20Site-Visit%20Portfolio-6c63ff?style=for-the-badge&logo=github-pages)](https://mohammednurseid46.github.io/my-portfolio-2/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

> **Live Demo:** [https://mohammednurseid46.github.io/my-portfolio-2/](https://mohammednurseid46.github.io/my-portfolio-2/)

---

## 📖 About

This is my personal developer portfolio, showcasing my skills, projects, and contact information. Built entirely with vanilla **HTML**, **CSS**, and **JavaScript** — no frameworks, no bloat.

I'm an **Information Technology student at Bahir Dar University** and a passionate Full-Stack Developer specializing in Java, C#, Python, SQL, and MVC architectures.

---

## ✨ Features

- 🌙 **Dark / Light Mode** — Toggleable theme with `localStorage` persistence, so your preference is remembered between sessions.
- 🔵 **Sliding Nav Indicator** — Animated pill indicator that glides smoothly between active navigation links.
- 🔭 **Scroll Spy** — `IntersectionObserver`-based scroll spy that auto-highlights the correct nav link as you scroll through sections.
- 📱 **Responsive Design** — Fully responsive layout that adapts cleanly to mobile, tablet, and desktop screens.
- ⚡ **Micro-animations** — Subtle hover effects and transitions for a premium feel.
- 📩 **Contact Form** — Integrated contact form powered by [Formspree](https://formspree.io/).

---

## 🗂 Project Structure

```
my-portfolio-2/
├── index.html          # Main HTML file (all sections: Hero, About, Skills, Projects, Contact)
├── style.css           # All styling — design tokens, dark/light themes, components, animations
├── bcg.jpg             # Hero background image
├── package-lock.json   # Lock file
└── README.md           # You are here
```

---

## 🛠 Tech Stack

| Layer      | Technology                        |
|------------|-----------------------------------|
| Structure  | HTML5 (Semantic)                  |
| Styling    | Vanilla CSS (custom properties)   |
| Logic      | Vanilla JavaScript (ES6+)         |
| Fonts      | Google Fonts — Outfit             |
| Icons      | Font Awesome 6                    |
| Hosting    | GitHub Pages                      |
| Forms      | Formspree                         |

---

## 🚀 Getting Started (Local)

No build step required — it's pure HTML/CSS/JS.

```bash
# 1. Clone the repository
git clone https://github.com/mohammednurseid46/my-portfolio-2.git

# 2. Open index.html directly in your browser
#    OR use a simple local server (recommended to avoid CORS quirks):
npx serve .
```

Then visit `http://localhost:3000` in your browser.

---

## 📂 Sections

| Section    | Description                                                        |
|------------|--------------------------------------------------------------------|
| **Home**   | Hero banner with name, role, and a call-to-action button           |
| **About**  | Short bio describing background, philosophy, and focus             |
| **Skills** | Skill cards: Java/JavaFX, C#/.NET, Python/Flask, SQL & Databases   |
| **Projects** | Featured project cards with tech tags and descriptions           |
| **Contact** | Contact form (Formspree) for direct messages                     |

---

## 🖼 Screenshots

> Visit the live site to see the portfolio in action:
> **[https://mohammednurseid46.github.io/my-portfolio-2/](https://mohammednurseid46.github.io/my-portfolio-2/)**

---

## 🔧 Configuration

### Contact Form
Replace the placeholder Formspree action URL in `index.html` with your real endpoint:

```html
<!-- index.html, line ~150 -->
<form action="https://formspree.io/f/YOUR_REAL_ID" method="POST" class="contact-form">
```

Sign up at [formspree.io](https://formspree.io/) to get your free endpoint.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<p align="center">Made with ❤️ by <a href="https://mohammednurseid46.github.io/my-portfolio-2/">Mohammednur Seid</a></p>
