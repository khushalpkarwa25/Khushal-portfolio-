<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Samarth Patil — Portfolio Resume</title>
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet">
  <style>
    :root {
      --navy: #0D1B2A;
      --indigo: #1A2E4A;
      --blue: #2563EB;
      --accent: #38BDF8;
      --gold: #F59E0B;
      --light: #F0F4FF;
      --muted: #94A3B8;
      --white: #FFFFFF;
    }
 
    * { box-sizing: border-box; margin: 0; padding: 0; }
 
    html { scroll-behavior: smooth; }
 
    body {
      font-family: 'DM Sans', sans-serif;
      background: var(--navy);
      color: var(--white);
      overflow-x: hidden;
    }
 
    /* ── BACKGROUND GRID ── */
    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background-image:
        linear-gradient(rgba(37,99,235,0.04) 1px, transparent 1px),
        linear-gradient(90deg, rgba(37,99,235,0.04) 1px, transparent 1px);
      background-size: 48px 48px;
      pointer-events: none;
      z-index: 0;
    }
 
    /* ── HERO HEADER ── */
    header {
      position: relative;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 80px 60px;
      overflow: hidden;
      z-index: 1;
    }
 
    header::before {
      content: '';
      position: absolute;
      top: -200px; right: -200px;
      width: 700px; height: 700px;
      background: radial-gradient(circle, rgba(37,99,235,0.25) 0%, transparent 70%);
      pointer-events: none;
    }
 
    header::after {
      content: '';
      position: absolute;
      bottom: -150px; left: -100px;
      width: 500px; height: 500px;
      background: radial-gradient(circle, rgba(56,189,248,0.12) 0%, transparent 70%);
      pointer-events: none;
    }
 
    .hero-tag {
      font-family: 'Syne', sans-serif;
      font-size: 0.78rem;
      font-weight: 600;
      letter-spacing: 0.3em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 20px;
      opacity: 0;
      animation: fadeUp 0.6s ease forwards 0.2s;
    }
 
    header h1 {
      font-family: 'Syne', sans-serif;
      font-size: clamp(3rem, 8vw, 6.5rem);
      font-weight: 800;
      line-height: 1;
      letter-spacing: -0.03em;
      opacity: 0;
      animation: fadeUp 0.7s ease forwards 0.4s;
    }
 
    header h1 span {
      display: block;
      background: linear-gradient(135deg, var(--accent), var(--blue));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }
 
    .hero-sub {
      margin-top: 24px;
      font-size: 1.1rem;
      font-weight: 300;
      color: var(--muted);
      max-width: 500px;
      line-height: 1.6;
      opacity: 0;
      animation: fadeUp 0.7s ease forwards 0.6s;
    }
 
    .contact-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 16px;
      margin-top: 36px;
      opacity: 0;
      animation: fadeUp 0.7s ease forwards 0.8s;
    }
 
    .contact-bar a {
      display: flex;
      align-items: center;
      gap: 8px;
      background: rgba(255,255,255,0.05);
      border: 1px solid rgba(255,255,255,0.1);
      color: var(--white);
      text-decoration: none;
      padding: 10px 18px;
      border-radius: 50px;
      font-size: 0.88rem;
      font-weight: 500;
      transition: all 0.25s ease;
      backdrop-filter: blur(6px);
    }
 
    .contact-bar a:hover {
      background: rgba(37,99,235,0.3);
      border-color: var(--blue);
      color: var(--accent);
      transform: translateY(-2px);
    }
 
    .scroll-hint {
      position: absolute;
      bottom: 40px;
      left: 60px;
      display: flex;
      align-items: center;
      gap: 10px;
      color: var(--muted);
      font-size: 0.78rem;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      opacity: 0;
      animation: fadeUp 0.7s ease forwards 1.2s;
    }
 
    .scroll-line {
      width: 40px;
      height: 1px;
      background: var(--muted);
    }
 
    /* ── MAIN CONTENT ── */
    main {
      position: relative;
      z-index: 1;
      max-width: 980px;
      margin: 0 auto;
      padding: 60px 30px 80px;
    }
 
    /* ── SECTION ── */
    .section {
      margin-bottom: 64px;
      opacity: 0;
      transform: translateY(30px);
      animation: fadeUp 0.6s ease forwards;
    }
 
    .section:nth-child(1) { animation-delay: 0.1s; }
    .section:nth-child(2) { animation-delay: 0.2s; }
    .section:nth-child(3) { animation-delay: 0.3s; }
    .section:nth-child(4) { animation-delay: 0.4s; }
    .section:nth-child(5) { animation-delay: 0.5s; }
 
    .section-label {
      font-family: 'Syne', sans-serif;
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 0.35em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 12px;
    }
 
    .section h2 {
      font-family: 'Syne', sans-serif;
      font-size: 2rem;
      font-weight: 800;
      color: var(--white);
      margin-bottom: 28px;
      position: relative;
    }
 
    .section h2::after {
      content: '';
      display: block;
      width: 48px;
      height: 3px;
      background: linear-gradient(90deg, var(--blue), var(--accent));
      margin-top: 10px;
      border-radius: 2px;
    }
 
    /* ── CARD ── */
    .card {
      background: rgba(255,255,255,0.03);
      border: 1px solid rgba(255,255,255,0.07);
      border-radius: 16px;
      padding: 28px 32px;
      margin-bottom: 16px;
      backdrop-filter: blur(8px);
      transition: all 0.3s ease;
    }
 
    .card:hover {
      background: rgba(37,99,235,0.08);
      border-color: rgba(37,99,235,0.35);
      transform: translateX(6px);
    }
 
    /* ── OBJECTIVE ── */
    .objective-text {
      font-size: 1.1rem;
      line-height: 1.8;
      color: #CBD5E1;
      font-weight: 300;
    }
 
    /* ── EDUCATION ── */
    .edu-item {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 16px;
    }
 
    .edu-left h3 {
      font-family: 'Syne', sans-serif;
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--white);
    }
 
    .edu-left p {
      font-size: 0.9rem;
      color: var(--muted);
      margin-top: 4px;
    }
 
    .edu-badge {
      font-family: 'Syne', sans-serif;
      font-size: 0.78rem;
      font-weight: 700;
      background: rgba(37,99,235,0.2);
      border: 1px solid rgba(37,99,235,0.4);
      color: var(--accent);
      padding: 4px 12px;
      border-radius: 50px;
      white-space: nowrap;
    }
 
    /* ── SKILLS ── */
    .skills-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
    }
 
    .skill-group h4 {
      font-family: 'Syne', sans-serif;
      font-size: 0.78rem;
      font-weight: 700;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 12px;
    }
 
    .skill-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }
 
    .tag {
      font-size: 0.83rem;
      font-weight: 500;
      padding: 6px 16px;
      border-radius: 50px;
      transition: all 0.2s ease;
      cursor: default;
    }
 
    .tag-primary {
      background: rgba(37,99,235,0.18);
      border: 1px solid rgba(37,99,235,0.4);
      color: var(--accent);
    }
 
    .tag-secondary {
      background: rgba(245,158,11,0.12);
      border: 1px solid rgba(245,158,11,0.35);
      color: var(--gold);
    }
 
    .tag:hover { transform: scale(1.05); filter: brightness(1.2); }
 
    /* ── PROJECTS ── */
    .project-card {
      background: rgba(255,255,255,0.03);
      border: 1px solid rgba(255,255,255,0.07);
      border-radius: 16px;
      padding: 28px 32px;
      margin-bottom: 16px;
      transition: all 0.3s ease;
      position: relative;
      overflow: hidden;
    }
 
    .project-card::before {
      content: '';
      position: absolute;
      top: 0; left: 0;
      width: 4px;
      height: 100%;
      background: linear-gradient(180deg, var(--blue), var(--accent));
      border-radius: 4px 0 0 4px;
      transform: scaleY(0);
      transform-origin: top;
      transition: transform 0.3s ease;
    }
 
    .project-card:hover::before { transform: scaleY(1); }
 
    .project-card:hover {
      background: rgba(37,99,235,0.07);
      border-color: rgba(37,99,235,0.3);
      padding-left: 36px;
    }
 
    .project-card h3 {
      font-family: 'Syne', sans-serif;
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--white);
      margin-bottom: 8px;
    }
 
    .project-card p {
      font-size: 0.9rem;
      color: #94A3B8;
      line-height: 1.6;
    }
 
    .project-year {
      display: inline-block;
      margin-top: 12px;
      font-size: 0.75rem;
      font-weight: 600;
      letter-spacing: 0.15em;
      color: var(--accent);
      text-transform: uppercase;
    }
 
    /* ── CERTIFICATIONS ── */
    .cert-item {
      display: flex;
      align-items: center;
      gap: 16px;
    }
 
    .cert-icon {
      width: 42px; height: 42px;
      border-radius: 10px;
      background: linear-gradient(135deg, var(--blue), var(--accent));
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.1rem;
      flex-shrink: 0;
    }
 
    .cert-info h4 {
      font-family: 'Syne', sans-serif;
      font-size: 0.97rem;
      font-weight: 700;
      color: var(--white);
    }
 
    .cert-info p {
      font-size: 0.83rem;
      color: var(--muted);
      margin-top: 2px;
    }
 
    /* ── FOOTER ── */
    footer {
      position: relative;
      z-index: 1;
      text-align: center;
      padding: 32px 20px;
      border-top: 1px solid rgba(255,255,255,0.06);
      color: var(--muted);
      font-size: 0.83rem;
      font-weight: 300;
    }
 
    footer strong {
      color: var(--accent);
      font-weight: 500;
    }
 
    /* ── ANIMATIONS ── */
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(24px); }
      to   { opacity: 1; transform: translateY(0); }
    }
 
    /* ── RESPONSIVE ── */
    @media (max-width: 640px) {
      header { padding: 60px 24px; min-height: auto; padding-top: 120px; padding-bottom: 80px; }
      .scroll-hint { left: 24px; }
      main { padding: 40px 16px 60px; }
      .skills-grid { grid-template-columns: 1fr; }
      .edu-item { flex-direction: column; }
      .card { padding: 20px; }
    }
  </style>
</head>
<body>
 
  <!-- ── HERO HEADER ── -->
  <header>
    <div class="hero-tag">Portfolio &amp; Resume · 2024</div>
    <h1>
      Samarth
      <span>Patil.</span>
    </h1>
    <p class="hero-sub">
      Third-Year B.Tech student in Electronics &amp; Telecommunication Engineering at
      Walchand Institute of Technology, Solapur — passionate about Python, problem
      solving, and building real-world systems.
    </p>
    <div class="contact-bar">
      <a href="mailto:samarthpatil000264@gmail.com">✉ samarthpatil000264@gmail.com</a>
      <a href="tel:+919322103450">📞 +91 93221 03450</a>
      <a href="https://linkedin.com/in/samarthpatil" target="_blank">🔗 linkedin.com/in/samarthpatil</a>
      <a href="https://github.com/samarthpatil000264-hub" target="_blank">⌥ samarthpatil000264-hub</a>
    </div>
    <div class="scroll-hint">
      <div class="scroll-line"></div>
      Scroll to explore
    </div>
  </header>
 
  <!-- ── MAIN ── -->
  <main>
 
    <!-- OBJECTIVE -->
    <div class="section">
      <div class="section-label">About Me</div>
      <h2>Objective</h2>
      <div class="card">
        <p class="objective-text">
          Motivated Electronics and Telecommunication Engineering student (TY B.Tech) seeking
          opportunities to apply my skills in Python programming, analytical problem solving,
          and software development. I thrive on breaking down complex challenges into elegant
          solutions and am eager to contribute to impactful, technology-driven projects in a
          collaborative environment.
        </p>
      </div>
    </div>
 
    <!-- EDUCATION -->
    <div class="section">
      <div class="section-label">Academic Background</div>
      <h2>Education</h2>
 
      <div class="card">
        <div class="edu-item">
          <div class="edu-left">
            <h3>B.Tech — Electronics &amp; Telecommunication Engineering</h3>
            <p>Walchand Institute of Technology, Solapur</p>
          </div>
          <span class="edu-badge">2022 – 2026</span>
        </div>
      </div>
 
      <div class="card">
        <div class="edu-item">
          <div class="edu-left">
            <h3>HSC (12th Standard)</h3>
            <p>Board Name — Year | Percentage: XX%</p>
          </div>
          <span class="edu-badge">12th</span>
        </div>
      </div>
 
      <div class="card">
        <div class="edu-item">
          <div class="edu-left">
            <h3>SSC (10th Standard)</h3>
            <p>Board Name — Year | Percentage: XX%</p>
          </div>
          <span class="edu-badge">10th</span>
        </div>
      </div>
    </div>
 
    <!-- SKILLS -->
    <div class="section">
      <div class="section-label">What I Know</div>
      <h2>Technical Skills</h2>
      <div class="card">
        <div class="skills-grid">
          <div class="skill-group">
            <h4>💻 Programming</h4>
            <div class="skill-tags">
              <span class="tag tag-primary">Python</span>
              <span class="tag tag-primary">C / C++</span>
              <span class="tag tag-primary">Bash Scripting</span>
              <span class="tag tag-primary">HTML5</span>
            </div>
          </div>
          <div class="skill-group">
            <h4>🧠 Core Strengths</h4>
            <div class="skill-tags">
              <span class="tag tag-secondary">Problem Solving</span>
              <span class="tag tag-secondary">Data Structures</span>
              <span class="tag tag-secondary">Logical Reasoning</span>
            </div>
          </div>
          <div class="skill-group" style="margin-top:16px;">
            <h4>🛠 Tools &amp; Platforms</h4>
            <div class="skill-tags">
              <span class="tag tag-primary">Linux</span>
              <span class="tag tag-primary">Git &amp; GitHub</span>
              <span class="tag tag-primary">SSH</span>
              <span class="tag tag-primary">VS Code</span>
            </div>
          </div>
          <div class="skill-group" style="margin-top:16px;">
            <h4>📡 Domain Knowledge</h4>
            <div class="skill-tags">
              <span class="tag tag-secondary">Networking</span>
              <span class="tag tag-secondary">Embedded Systems</span>
              <span class="tag tag-secondary">Signal Processing</span>
            </div>
          </div>
        </div>
      </div>
    </div>
 
    <!-- PROJECTS -->
    <div class="section">
      <div class="section-label">What I've Built</div>
      <h2>Projects</h2>
 
      <div class="project-card">
        <h3>Linux Lab Portfolio</h3>
        <p>Hands-on experiments covering the Linux CLI, shell scripting, SSH configuration, and Git workflows. Documented each experiment with notes and scripts hosted on GitHub.</p>
        <span class="project-year">📅 2024</span>
      </div>
 
      <div class="project-card">
        <h3>Python Problem Solving Toolkit</h3>
        <p>A curated collection of Python scripts solving algorithmic challenges — covering sorting, searching, recursion, and dynamic programming. Consistently practised on competitive platforms.</p>
        <span class="project-year">📅 2023 – 2024</span>
      </div>
 
      <div class="project-card">
        <h3>Academic Project — E&TC</h3>
        <p>Brief description of your third-year or lab-based electronics / telecom project here. Update with actual project name, tech used, and outcomes.</p>
        <span class="project-year">📅 2024</span>
      </div>
    </div>
 
    <!-- CERTIFICATIONS -->
    <div class="section">
      <div class="section-label">Credentials</div>
      <h2>Certifications</h2>
 
      <div class="card">
        <div class="cert-item">
          <div class="cert-icon">🐧</div>
          <div class="cert-info">
            <h4>NPTEL — The Linux Command Line</h4>
            <p>National Programme on Technology Enhanced Learning · 2024</p>
          </div>
        </div>
      </div>
 
      <div class="card">
        <div class="cert-item">
          <div class="cert-icon">🐍</div>
          <div class="cert-info">
            <h4>Python for Everybody (or equivalent)</h4>
            <p>Add your certification platform and year here</p>
          </div>
        </div>
      </div>
 
      <div class="card">
        <div class="cert-item">
          <div class="cert-icon">🏅</div>
          <div class="cert-info">
            <h4>Other Certification</h4>
            <p>Add any additional certifications as applicable</p>
          </div>
        </div>
      </div>
    </div>
 
  </main>
 
  <!-- ── FOOTER ── -->
  <footer>
    <p>© 2024 <strong>Samarth Patil</strong> · B.Tech E&TC · Walchand Institute of Technology, Solapur · Built with HTML5</p>
  </footer>
 
</body>
</html>
 
