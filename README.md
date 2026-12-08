# Ex01 Portfolio
## Date: 08-04-2026
## Name : KUKKADAPU CHARAN TEJ
## Reg No : 212224040167

## AIM
To create a Portfolio using HTML and CSS.

## ALGORITHM
### STEP 1
Create an HTML file (`index.html`).

### STEP 2
Create a CSS file (`style.css`).

### STEP 3
Include a navigation bar with links to different sections (`About`, `Skills`, `Projects`, `Contact`).

### STEP 4
Add structured sections for introduction, about, skills, projects, and contact details.

### STEP 5
Define global styles for fonts, colors, and layout using a minimalistic neutral palette.

### STEP 6
Style the header, navigation bar, cards, and footer (`KUKKADAPU CHARAN TEJ | 212224040167`).

### STEP 7
Use Flexbox for responsive layout design across desktop and mobile screens.

### STEP 8
Add hover effects and transitions for interactivity.

### STEP 9
Add images and media (`assets/profile.jpg`).

### STEP 10
Use optimized portrait media with clean framing (`object-fit: cover`).

### STEP 11
Open `index.html` in a browser to check layout and functionality.

### STEP 12
Fix styling issues and refine content placement.

### STEP 13
Deploy the Portfolio.

### STEP 14
Upload to GitHub / GitHub Pages for free hosting.

## PROGRAM

### `index.html`
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Ex01 - Portfolio | Kukkadapu Charan Tej</title>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <header class="site-header">
      <div class="container nav-inner">
        <a href="#home" class="brand">
          <span class="tag">EX.01</span>
          <span class="brand-name">Charan Tej</span>
        </a>
        <nav class="nav-links" aria-label="Primary">
          <a href="#about">About</a>
          <a href="#skills">Skills</a>
          <a href="#projects">Projects</a>
          <a href="#contact">Contact</a>
        </nav>
      </div>
    </header>

    <main>
      <section id="home" class="hero">
        <div class="container hero-inner">
          <div class="hero-text">
            <p class="eyebrow">Portfolio</p>
            <h1>Kukkadapu Charan Tej</h1>
            <p class="lead">
              Computer Science undergraduate focused on clean web interfaces,
              responsive design, and practical software engineering.
            </p>
            <div class="hero-actions">
              <a href="#projects" class="btn-primary">View Projects</a>
              <a href="#contact" class="btn-secondary">Get in Touch</a>
            </div>
          </div>
          <div class="hero-media">
            <img
              src="assets/profile.jpg"
              alt="Kukkadapu Charan Tej"
              width="240"
              height="240"
            />
          </div>
        </div>
      </section>

      <section id="about" class="section">
        <div class="container">
          <div class="card">
            <p class="eyebrow">About</p>
            <h2>Design with clarity and restraint</h2>
            <p class="body-text">
              I enjoy building fast, accessible web applications using modern HTML,
              CSS Flexbox, JavaScript, and React. My focus is on structured layouts,
              readable typography, and dependable code.
            </p>
          </div>
        </div>
      </section>

      <section id="skills" class="section">
        <div class="container">
          <p class="eyebrow">Capabilities</p>
          <h2>Core Skills</h2>
          <div class="skills-list">
            <span class="skill-pill">HTML5</span>
            <span class="skill-pill">CSS3 &amp; Flexbox</span>
            <span class="skill-pill">JavaScript (ES6+)</span>
            <span class="skill-pill">React</span>
            <span class="skill-pill">Python</span>
            <span class="skill-pill">Git &amp; GitHub</span>
          </div>
        </div>
      </section>

      <section id="projects" class="section">
        <div class="container">
          <p class="eyebrow">Selected Work</p>
          <h2>Projects</h2>
          <div class="projects-grid">
            <article class="card project-card">
              <span class="project-tag">React</span>
              <h3>Simple Calculator</h3>
              <p class="body-text">
                A responsive arithmetic calculator with keyboard input support,
                expression history, and a safe token parser.
              </p>
            </article>

            <article class="card project-card">
              <span class="project-tag">React Hooks</span>
              <h3>Image Carousel</h3>
              <p class="body-text">
                An interactive slide viewer built with useState and useEffect,
                supporting auto-rotation, dot indicators, and keyboard arrows.
              </p>
            </article>

            <article class="card project-card">
              <span class="project-tag">React Router</span>
              <h3>BMI Calculator</h3>
              <p class="body-text">
                A multi-route health metric app validating height and weight inputs
                to classify BMI status with a visual scale.
              </p>
            </article>
          </div>
        </div>
      </section>

      <section id="contact" class="section">
        <div class="container">
          <div class="card contact-card">
            <div class="contact-info">
              <p class="eyebrow">Contact</p>
              <h2>Let's Connect</h2>
              <p class="body-text">
                Open to academic collaborations, web development projects, and
                technical discussions.
              </p>
              <ul class="contact-list">
                <li><strong>Email:</strong> charanteja3530@gmail.com</li>
                <li><strong>GitHub:</strong> github.com/CHARANTEJ-KUKKADAPU</li>
                <li><strong>Register No:</strong> 212224040167</li>
              </ul>
            </div>

            <form class="contact-form" action="#" method="post">
              <label for="name">Name</label>
              <input id="name" type="text" placeholder="Your name" required />

              <label for="email">Email</label>
              <input id="email" type="email" placeholder="you@example.com" required />

              <label for="message">Message</label>
              <textarea id="message" rows="3" placeholder="Write a brief message"></textarea>

              <button type="submit" class="btn-primary">Send Message</button>
            </form>
          </div>
        </div>
      </section>
    </main>

    <footer class="site-footer">
      <div class="container footer-inner">
        <span>&copy; 2026 Portfolio</span>
        <span class="footer-identity">KUKKADAPU CHARAN TEJ | 212224040167</span>
      </div>
    </footer>
  </body>
</html>
```

### `style.css`
```css
:root {
  --bg: #f7f7f5;
  --surface: #ffffff;
  --surface-muted: #f1f1ed;
  --border: #e4e4de;
  --text: #18181b;
  --text-muted: #71717a;
  --accent: #18181b;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background-color: var(--bg);
  color: var(--text);
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
}

.container {
  width: 100%;
  max-width: 960px;
  margin: 0 auto;
  padding: 0 20px;
}

.site-header {
  position: sticky;
  top: 0;
  z-index: 10;
  background: rgba(247, 247, 245, 0.92);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--border);
}

.nav-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 14px 20px;
  flex-wrap: wrap;
}

.brand {
  display: flex;
  align-items: center;
  gap: 8px;
  text-decoration: none;
  color: var(--text);
}

.tag {
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  color: var(--text-muted);
  border: 1px solid var(--border);
  background: var(--surface);
  padding: 2px 9px;
  border-radius: 999px;
}

.brand-name {
  font-size: 1rem;
  font-weight: 600;
  letter-spacing: -0.01em;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
}

.nav-links a {
  text-decoration: none;
  font-size: 0.9rem;
  color: var(--text-muted);
  padding: 6px 12px;
  border-radius: 999px;
  transition: background-color 0.15s ease, color 0.15s ease;
}

.nav-links a:hover {
  color: var(--text);
  background: var(--surface-muted);
}

.hero {
  padding: 56px 0 36px;
}

.hero-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 36px;
}

.hero-text {
  flex: 1;
}

.eyebrow {
  font-size: 0.74rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--text-muted);
  margin-bottom: 8px;
}

.hero h1 {
  font-size: 2.25rem;
  font-weight: 600;
  letter-spacing: -0.03em;
  line-height: 1.15;
  margin-bottom: 14px;
}

.lead {
  font-size: 1rem;
  color: var(--text-muted);
  max-width: 520px;
  margin-bottom: 24px;
}

.hero-actions {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}

.hero-media {
  flex-shrink: 0;
}

.hero-media img {
  display: block;
  width: 240px;
  height: 240px;
  object-fit: cover;
  object-position: top center;
  border-radius: 24px;
  border: 1px solid var(--border);
  background: var(--surface);
}

.btn-primary,
.btn-secondary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  font-family: inherit;
  font-size: 0.9rem;
  font-weight: 500;
  padding: 10px 18px;
  border-radius: 12px;
  cursor: pointer;
  transition: background-color 0.15s ease, transform 0.1s ease;
}

.btn-primary {
  background: var(--accent);
  color: #ffffff;
  border: 1px solid var(--accent);
}

.btn-primary:hover {
  background: #27272a;
}

.btn-secondary {
  background: var(--surface);
  color: var(--text);
  border: 1px solid var(--border);
}

.btn-secondary:hover {
  background: var(--surface-muted);
}

.section {
  padding: 24px 0;
}

.section h2 {
  font-size: 1.35rem;
  font-weight: 600;
  letter-spacing: -0.02em;
  margin-bottom: 14px;
}

.card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 18px;
  padding: 26px;
}

.body-text {
  font-size: 0.94rem;
  color: var(--text-muted);
}

.skills-list {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.skill-pill {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 999px;
  padding: 7px 15px;
  font-size: 0.86rem;
  font-weight: 500;
  transition: border-color 0.15s ease, transform 0.15s ease;
}

.skill-pill:hover {
  border-color: var(--accent);
  transform: translateY(-1px);
}

.projects-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 18px;
}

.project-card {
  flex: 1 1 260px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}

.project-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 24px rgba(24, 24, 27, 0.05);
}

.project-tag {
  align-self: flex-start;
  font-size: 0.74rem;
  font-weight: 600;
  color: var(--text-muted);
  background: var(--surface-muted);
  padding: 3px 10px;
  border-radius: 999px;
}

.project-card h3 {
  font-size: 1.05rem;
  font-weight: 600;
}

.contact-card {
  display: flex;
  gap: 32px;
  align-items: flex-start;
}

.contact-info {
  flex: 1;
}

.contact-list {
  list-style: none;
  margin-top: 16px;
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-size: 0.9rem;
}

.contact-form {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.contact-form label {
  font-size: 0.84rem;
  font-weight: 500;
}

.contact-form input,
.contact-form textarea {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid var(--border);
  border-radius: 10px;
  background: var(--bg);
  color: var(--text);
  font-family: inherit;
  font-size: 0.92rem;
  outline: none;
}

.contact-form input:focus,
.contact-form textarea:focus {
  border-color: var(--accent);
  background: var(--surface);
}

.site-footer {
  margin-top: 36px;
  border-top: 1px solid var(--border);
  padding: 20px 0;
}

.footer-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;
  font-size: 0.84rem;
  color: var(--text-muted);
}

.footer-identity {
  font-weight: 500;
  color: var(--text);
  letter-spacing: 0.02em;
}

@media (max-width: 720px) {
  .hero-inner {
    flex-direction: column-reverse;
    text-align: center;
  }

  .hero-actions {
    justify-content: center;
  }

  .lead {
    margin-left: auto;
    margin-right: auto;
  }

  .contact-card {
    flex-direction: column;
  }
}
```

## OUTPUT
The responsive Portfolio webpage renders a sticky navigation header, Hero introduction with profile graphic, About section, Skills pills, Flexbox Projects showcase, Contact section with inquiry form, and a footer displaying `KUKKADAPU CHARAN TEJ | 212224040167`.

## RESULT
The program for creating Portfolio using HTML and CSS is executed successfully.
