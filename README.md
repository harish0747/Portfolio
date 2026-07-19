# Harish Kumar K — Cybersecurity Portfolio

A single-page, dark-themed portfolio site for **Harish Kumar K**, cybersecurity postgraduate specializing in Cyber Forensics & Information Security.

🔗 **Live demo:** enable GitHub Pages (see below) and this line will point to it.

## ✨ Features

- Animated hero, scroll-reveal sections, and a particle/scanline background
- Skills, projects, certifications, and experience timeline sections
- Command palette (press `Ctrl/Cmd + K`) for quick navigation
- "Matrix mode" easter egg
- Fully responsive, single-file build (HTML + CSS + JS in one `index.html`)
- Contact section with email, phone, and social links

## 📁 Project Structure

```
.
├── index.html                          # The site (markup, styles, and scripts)
├── assets/
│   ├── profile.jpg                     # Profile photo (optimized, ~54 KB)
│   └── Harish_Kumar_K_Resume.pdf       # Downloadable resume
├── README.md                           # This file
└── LICENSE                             # MIT License
```

## 🚀 Getting Started

### View locally
Just open `index.html` in any modern browser — no build step or dependencies required.

### Deploy with GitHub Pages
1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Source**, select the `main` branch and `/ (root)` folder.
4. Save. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

## ⚡ Performance Notes

- Profile photo is served as a standalone optimized JPEG (`assets/profile.jpg`) instead of an inline Base64 blob — cuts the HTML file size by ~40% and lets the browser cache the image separately.
- Custom animated cursor was removed in favor of the native system cursor — this both restores normal cursor visibility and removes a constantly-running animation loop.
- Resume download button links directly to `assets/Harish_Kumar_K_Resume.pdf`.

## 🛠️ Tech Stack

- HTML5 / CSS3 (custom properties, no framework)
- Vanilla JavaScript (Intersection Observer for scroll reveals, Canvas for effects)
- [Google Fonts](https://fonts.google.com/): Space Grotesk, Inter, JetBrains Mono

## 📬 Contact

- **Email:** [harishhj0007@gmail.com](mailto:harishhj0007@gmail.com)
- **Phone:** +91 93604 89871
- **LinkedIn:** [linkedin.com/in/2k-harish](https://www.linkedin.com/in/2k-harish)
- **Location:** Chennai, India

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
