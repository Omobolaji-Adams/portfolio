# Omobolaji Adams - Portfolio

My personal portfolio showcasing projects in robotics, digital twins, DevOps automation, and manufacturing systems.

## What's Inside

- **5 Major Projects**: HAAS TL-2 Digital Twin, Jenkins CI/CD automation, hybrid wheelchair control, cloud infrastructure, and adaptive pneumatic gripper
- **Real Project Media**: Video of gripper assembly process, system architecture flowcharts, and actual hardware photos
- **Interactive Features**: Project filtering (DevOps vs Engineering), image carousel, and smooth scrolling
- **Built with**: Vanilla HTML, CSS, and JavaScript (no frameworks)

## Running Locally

Just open `index.html` in your browser, or run a local server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`

## 📦 GitHub Pages Deployment

### Option 1: Using GitHub Desktop or Git CLI

1. **Initialize Git repository** (if not already done):

```bash
cd portfolio
git init
git add .
git commit -m "Initial portfolio commit"
```

2. **Create a new repository** on GitHub:

   - Go to [github.com/new](https://github.com/new)
   - Name it `portfolio` (or any name you prefer)
   - **Do NOT** initialize with README, .gitignore, or license
   - Click "Create repository"
3. **Push your code** to GitHub:

```bash
git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
git branch -M main
git push -u origin main
```

4. **Enable GitHub Pages**:
   - Go to your repository on GitHub
   - Click **Settings** → **Pages**
   - Under "Source", select **main** branch
   - Click **Save**
   - Your site will be live at: `https://YOUR_USERNAME.github.io/portfolio`

### Option 2: Custom Domain (Optional)

1. Purchase a domain from a registrar (e.g., Namecheap, Google Domains)
2. In your repository settings → Pages → Custom domain, enter your domain
3. Configure DNS records at your registrar:
   - Add a CNAME record pointing to `YOUR_USERNAME.github.io`
4. Wait for DNS propagation (can take up to 24 hours)

## 🎨 Customization Guide

### Update Personal Information

**Contact Details** (`index.html` lines 380-410):

```html
<a href="mailto:YOUR_EMAIL@example.com">
<a href="https://www.linkedin.com/in/YOUR_PROFILE/">
<a href="tel:+1234567890">
```

### Add New Projects

1. **Add project image** to `assets/images/`
2. **Add project card** in `index.html` (copy existing `<article class="project-card">` structure)
3. **Update data-category** attribute: `devops` or `engineering`

### Change Color Scheme

Edit CSS custom properties in `styles.css` (lines 1-20):

```css
:root {
    --color-accent-cyan: #06b6d4;      /* Primary accent */
    --color-accent-purple: #a855f7;    /* Secondary accent */
    --color-accent-pink: #ec4899;      /* Tertiary accent */
}
```

### Modify Typing Animation

Edit titles in `script.js` (lines 30-35):

```javascript
const titles = [
    'Your Title 1',
    'Your Title 2',
    'Your Title 3'
];
```

## 📁 Project Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # CSS styling
├── script.js           # JavaScript interactions
├── README.md           # This file
└── assets/
    ├── images/         # Project screenshots and photos
    │   ├── digital-twin-architecture.png
    │   ├── dt-ammeter.png
    │   ├── wheelchair-robot.png
    │   ├── adaptive-gripper.png
    │   ├── cicd-pipeline.png
    │   └── cloud-infrastructure.png
    └── icons/          # Tech stack and social icons (optional)
```

## Technologies

- HTML5, CSS3, JavaScript (vanilla - no frameworks)
- Google Fonts (Inter & Space Grotesk)
- GitHub Pages for hosting

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Feel free to fork this project and customize it for your own portfolio!

## 📧 Contact

**Omobolaji Adams**

- Email: obadams@mtu.edu
- LinkedIn: [adams-omobolaji](https://www.linkedin.com/in/adams-omobolaji/)
- Phone: (906) 231-5346

---

Built with ❤️ using vanilla HTML, CSS, and JavaScript
