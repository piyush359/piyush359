<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Piyush Kumar - Full Stack Developer</title>
  <style>
    :root {
      --bg: #0d1117;
      --bg-subtle: #161b22;
      --card: #21262d;
      --border: #30363d;
      --fg: #c9d1d9;
      --muted: #8b949e;
      --accent: #e35322;
      --accent-hover: #f68c5e;
      --success: #43b581;
      --warning: #d2a847;
      --info: #1e90ff;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--fg);
      line-height: 1.6;
    }

    .container {
      max-width: 800px;
      margin: 0 auto;
      padding: 2rem;
    }

    h1 {
      font-size: 2.5rem;
      font-weight: 700;
      margin-bottom: 0.5rem;
      background: linear-gradient(135deg, #ff512f, #dd2476);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }

    .title-sub {
      color: var(--muted);
      font-size: 1.1rem;
      margin-bottom: 2rem;
    }

    /* Header wave */
    .header-wave {
      text-align: center;
      margin: 2rem 0;
    }

    .header-wave img {
      max-width: 100%;
      height: auto;
    }

    /* Divider */
    .divider {
      height: 1px;
      background: linear-gradient(90deg, transparent, var(--accent), transparent);
      margin: 2rem 0;
    }

    /* Section */
    .section {
      margin-bottom: 2.5rem;
    }

    .section-title {
      font-size: 1.3rem;
      font-weight: 600;
      color: var(--fg);
      margin-bottom: 1rem;
      padding-bottom: 0.5rem;
      border-bottom: 1px solid var(--border);
    }

    /* About me */
    .about-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 1.5rem;
    }

    .about-card pre {
      background: var(--bg-subtle);
      border-radius: 4px;
      padding: 1rem;
      overflow-x: auto;
      margin: 0;
    }

    .about-card code {
      font-family: "Fira Code", "Source Code Pro", monospace;
      color: var(--info);
      font-size: 0.9rem;
    }

    .about-card ul {
      margin: 0.5rem 0 0 1.2rem;
    }

    .about-card li {
      margin-bottom: 0.3rem;
    }

    /* Tech stack */
    .tech-stack {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .tech-tag {
      background: var(--bg-subtle);
      border: 1px solid var(--border);
      border-radius: 4px;
      padding: 0.3rem 0.6rem;
      font-size: 0.8rem;
      color: var(--muted);
      transition: all 0.2s;
    }

    .tech-tag:hover {
      border-color: var(--accent);
      color: var(--fg);
    }

    .tech-tag.active {
      border-color: var(--success);
      color: var(--success);
    }

    /* Badges */
    .badges {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-top: 1rem;
    }

    .badge {
      background: var(--bg-subtle);
      border: 1px solid var(--border);
      border-radius: 4px;
      padding: 0.4rem 0.8rem;
      font-size: 0.75rem;
      color: var(--muted);
      white-space: nowrap;
      transition: all 0.2s;
    }

    .badge:hover {
      border-color: var(--accent);
      color: var(--fg);
    }

    .badge.success {
      border-color: var(--success);
      color: var(--success);
    }

    .badge.warning {
      border-color: var(--warning);
      color: var(--warning);
    }

    .badge.info {
      border-color: var(--info);
      color: var(--info);
    }

    /* Platform cards */
    .platform-cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 1rem;
      margin-top: 1rem;
    }

    .platform-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 1rem;
      text-align: center;
      transition: all 0.3s;
    }

    .platform-card:hover {
      border-color: var(--accent);
      transform: translateY(-2px);
    }

    .platform-card h3 {
      font-size: 0.85rem;
      font-weight: 600;
      margin: 0.5rem 0 0.2rem;
      color: var(--fg);
    }

    .platform-card .value {
      font-size: 1.2rem;
      font-weight: 700;
      color: var(--accent);
    }

    .platform-card .label {
      font-size: 0.7rem;
      color: var(--muted);
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }

    /* Contribution calendar */
    .contribution-calendar {
      text-align: center;
      margin: 2rem 0;
    }

    .contribution-calendar h3 {
      font-size: 1rem;
      color: var(--muted);
      margin-bottom: 1rem;
    }

    .calendars {
      display: flex;
      gap: 1rem;
      justify-content: center;
      flex-wrap: wrap;
    }

    .calendar-card {
      background: var(--bg-subtle);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 0.75rem;
      width: 150px;
    }

    .calendar-card h4 {
      font-size: 0.75rem;
      color: var(--muted);
      margin: 0.2rem 0 0.5rem;
      text-align: center;
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }

    .calendar-card svg {
      width: 100%;
      height: 100px;
      margin: 0 auto;
    }

    /* Stats grid */
    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
      gap: 0.75rem;
      margin-top: 1rem;
    }

    .stat-item {
      background: var(--bg-subtle);
      border: 1px solid var(--border);
      border-radius: 6px;
      padding: 0.75rem;
      text-align: center;
    }

    .stat-number {
      font-size: 1.5rem;
      font-weight: 700;
      color: var(--fg);
      margin-bottom: 0.25rem;
    }

    .stat-label {
      font-size: 0.7rem;
      color: var(--muted);
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }

    /* Footer */
    .footer {
      text-align: center;
      margin-top: 3rem;
      padding: 2rem 0;
      color: var(--muted);
      font-size: 0.85rem;
    }

    .footer a {
      color: var(--accent);
      text-decoration: none;
    }

    .footer a:hover {
      text-decoration: underline;
    }

    /* Reduced motion */
    @media (prefers-reduced-motion: reduce) {
      .tech-tag:hover,
      .platform-card:hover,
      .badge:hover {
        transition: none;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- Header -->
    <div class="header-wave">
      <!-- Animated header - keep your existing wave -->
      <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,40:203A43,100:2C5364&height=210&section=header&text=Piyush%20Kumar&fontSize=68&fontColor=FFFFFF&fontAlignY=36&animation=fadeIn&desc=MERN%20Stack%20%E2%80%A2%20DSA%20%E2%80%A2%20AI%2FML%20%E2%80%A2%20Databases%20%E2%80%A2%20Networks&descAlignY=56&descSize=17" alt="header" />
    </div>

    <h1>Piyush Kumar</h1>
    <div class="title-sub">Full Stack Developer & CS Undergrad</div>

    <hr class="divider" />

    <!-- About Me -->
    <section class="section" id="about">
      <h2 class="section-title">About Me</h2>
      <div class="about-card">
        <pre>
name: Piyush Kumar
role: Full Stack Developer & CS Undergrad
focus:
  - Building end-to-end products with the MERN stack
  - Grinding DSA in C++ and Java
  - Applied AI/ML with Python, TensorFlow and Pandas
learning: [System Design, DevOps, Advanced ML]
ask_me_about: [React, Node.js, MongoDB, DSA, Computer Networks]
fun_fact: "It's not a bug — it's an undocumented feature."
        </pre>
        <ul>
          <li>🔭 Currently building full-stack apps with React, Node and MongoDB</li>
          <li>🌱 Deep-diving into System Design and Machine Learning</li>
          <li>💬 Ask me about MERN, DSA, Databases and Computer Networks</li>
          <li>⚡ I debug with console.log and I'm not ashamed</li>
          <li>📫 Reach me at piyushkumar200421@gmail.com</li>
        </ul>
      </div>
    </section>

    <hr class="divider" />

    <!-- Tech Stack -->
    <section class="section" id="tech">
      <h2 class="section-title">Tech Stack</h2>
      <div class="tech-stack">
        <!-- Languages -->
        <span class="tech-tag active">C, C++</span>
        <span class="tech-tag">Java</span>
        <span class="tech-tag">Python</span>
        <span class="tech-tag">JavaScript</span>
        <span class="tech-tag">TypeScript</span>
        <!-- Frontend -->
        <span class="tech-tag">React</span>
        <span class="tech-tag">Redux</span>
        <span class="tech-tag">Tailwind CSS</span>
        <span class="tech-tag">Vite</span>
        <span class="tech-tag">Three.js</span>
        <span class="tech-tag">Bootstrap</span>
        <span class="tech-tag">Sass</span>
        <!-- Backend & APIs -->
        <span class="tech-tag">Node.js</span>
        <span class="tech-tag">Express</span>
        <span class="tech-tag">FastAPI</span>
        <span class="tech-tag">Flask</span>
        <span class="tech-tag">GraphQL</span>
        <span class="tech-tag">NGINX</span>
        <span class="tech-tag">Postman</span>
        <!-- Databases -->
        <span class="tech-tag">MongoDB</span>
        <span class="tech-tag">MySQL</span>
        <span class="tech-tag">PostgreSQL</span>
        <span class="tech-tag">Redis</span>
        <span class="tech-tag">Supabase</span>
        <span class="tech-tag">Firebase</span>
        <span class="tech-tag">Prisma</span>
        <!-- AI/ML & Data -->
        <span class="tech-tag">TensorFlow</span>
        <span class="tech-tag">PyTorch</span>
        <span class="tech-tag">scikit-learn</span>
        <span class="tech-tag">OpenCV</span>
        <span class="tech-tag">Pandas</span>
        <span class="tech-tag">NumPy</span>
        <span class="tech-tag">SciPy</span>
        <span class="tech-tag">Matplotlib</span>
        <span class="tech-tag">Jupyter</span>
        <!-- Tools & DevOps -->
        <span class="tech-tag">Git</span>
        <span class="tech-tag">GitHub</span>
        <span class="tech-tag">Docker</span>
        <span class="tech-tag">Linux</span>
        <span class="tech-tag">VS Code</span>
        <span class="tech-tag">Vercel</span>
        <span class="tech-tag">Netlify</span>
        <span class="tech-tag">AWS</span>
        <span class="tech-tag">Bash</span>
      </div>
    </section>

    <hr class="divider" />

    <!-- Platform Stats -->
    <section class="section" id="stats">
      <h2 class="section-title">Platform Stats</h2>
      <div class="badges">
        <!-- LeetCode Badge -->
        <a href="https://leetcode.com/piyush359/" target="_blank" class="badge info" title="LeetCode">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor" style="vertical-align: middle; margin-right: 4px;">
            <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/>
          </svg>
          LeetCode
        </a>
        <img src="https://leetcard.jacoblin.cool/piyush359?theme=dark&ext=activity&fontSize=13&area=medium" alt="LeetCode Activity" style="vertical-align: middle; margin-left: 8px;" />
        <!-- Codeforces Badge -->
        <a href="https://codeforces.com/profile/piyush359" target="_blank" class="badge warning" title="Codeforces">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor" style="vertical-align: middle; margin-right: 4px;">
            <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/>
          </svg>
          Codeforces
        </a>
        <img src="https://codeforces-readme-stats.vercel.app/api/card?username=piyush359&theme=tokyonight" alt="Codeforces Stats" style="vertical-align: middle; margin-left: 8px;" />
        <!-- GFG Badge -->
        <a href="https://auth.geeksforgeeks.org/user/piyush359/" target="_blank" class="badge success" title="GFG">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor" style="vertical-align: middle; margin-right: 4px;">
            <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm5 10.36-2.1 2.05 2.06 3.86-3.14 1.87L12 18.88l-6.86-2.07 1.87-3.86 2.1-2.05L12 11.25z"/>
          </svg>
          GFG
        </a>
        <img src="https://gfgstatscard.vercel.app/piyush359" alt="GFG Stats" style="vertical-align: middle; margin-left: 8px;" />
      </div>

      <div class="stats-grid">
        <div class="stat-item">
          <div class="stat-number">850+</div>
          <div class="stat-label">Problems Solved</div>
        </div>
        <div class="stat-item">
          <div class="stat-number">1250+</div>
          <div class="stat-label">Submissions</div>
        </div>
        <div class="stat-item">
          <div class="stat-number">#1.8k</div>
          <div class="stat-label">Global Rank</div>
        </div>
        <div class="stat-item">
          <div class="stat-number">#67</div>
          <div class="stat-label">India Rank</div>
        </div>
      </div>
    </section>

    <hr class="divider" />

    <!-- Contribution Calendars -->
    <section class="section" id="contribution">
      <h2 class="section-title">Contribution Calendars</h2>
      <div class="contribution-calendar">
        <h3>Activity Streaks</h3>
        <div class="calendars">
          <div class="calendar-card">
            <h4>LeetCode</h4>
            <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
              <rect width="100" height="100" fill="#0d1117" />
              <g fill="#e35322">
                <rect x="0" y="0" width="10" height="10" />
                <rect x="12" y="0" width="10" height="10" />
                <rect x="24" y="0" width="10" height="10" />
                <rect x="36" y="0" width="10" height="10" />
                <rect x="48" y="0" width="10" height="10" />
                <rect x="0" y="12" width="10" height="10" />
                <rect x="12" y="12" width="10" height="10" />
                <rect x="24" y="12" width="10" height="10" />
                <rect x="36" y="12" width="10" height="10" />
                <rect x="48" y="12" width="10" height="10" />
                <!-- ... more cells -->
              </g>
            </svg>
          </div>
          <div class="calendar-card">
            <h4>Codeforces</h4>
            <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
              <rect width="100" height="100" fill="#0d1117" />
              <g fill="#d2a847">
                <rect x="0" y="0" width="10" height="10" />
                <rect x="12" y="0" width="10" height="10" />
                <rect x="24" y="0" width="10" height="10" />
                <!-- ... -->
              </g>
            </svg>
          </div>
          <div class="calendar-card">
            <h4>GFG</h4>
            <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
              <rect width="100" height="100" fill="#0d1117" />
              <g fill="#43b581">
                <rect x="0" y="0" width="10" height="10" />
                <rect x="12" y="0" width="10" height="10" />
                <rect x="24" y="0" width="10" height="10" />
                <!-- ... -->
              </g>
            </svg>
          </div>
        </div>
      </div>
    </section>

    <hr class="divider" />

    <!-- GitHub Pinned Projects -->
    <section class="section" id="projects">
      <h2 class="section-title">Pinned Projects</h2>
      <div align="center">
        <a href="https://github.com/piyush359?tab=repositories&sort=stargazers">
          <img width="49%" src="https://github-readme-stats.shion.dev/api/pin/?username=piyush359&repo=REPO_NAME_1&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=22D3EE&icon_color=22D3EE&text_color=C9D1D9" alt="repo 1" />
        </a>
        <a href="https://github.com/piyush359?tab=repositories&sort=stargazers">
          <img width="49%" src="https://github-readme-stats.shion.dev/api/pin/?username=piyush359&repo=REPO_NAME_2&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=22D3EE&icon_color=22D3EE&text_color=C9D1D9" alt="repo 2" />
        </a>
      </div>
      <div align="center">
        <a href="https://github.com/piyush359?tab=repositories">
          <img src="https://img.shields.io/badge/Browse%20All%20Repositories-0D1117?style=for-the-badge&logo=github&logoColor=22D3EE" alt="all repos" />
        </a>
      </div>
    </section>

    <hr class="divider" />

    <!-- Socials -->
    <section class="section" id="socials">
      <h2 class="section-title">Connect With Me</h2>
      <div align="center">
        <a href="https://linkedin.com/in/piyush-kumar" target="_blank">
          <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="linkedin" />
        </a>
        <a href="mailto:piyushkumar200421@gmail.com">
          <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="gmail" />
        </a>
        <a href="https://github.com/piyush359" target="_blank">
          <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="github" />
        </a>
        <a href="https://leetcode.com/u/piyush359" target="_blank">
          <img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="leetcode" />
        </a>
        <a href="https://codeforces.com/profile/piyush359" target="_blank">
          <img src="https://img.shields.io/badge/Codeforces-188A5A?style=for-the-badge&logoCodeforces&logoColor=white" alt="codeforces" />
        </a>
        <a href="https://auth.geeksforgeeks.org/user/piyush359/" target="_blank">
          <img src="https://img.shields.io/badge/GFG-EA4335?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="gfg" />
        </a>
        <a href="https://x.com/piyush359" target="_blank">
          <img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="x" />
        </a>
        <a href="https://buymeacoffee.com/piyush359" target="_blank">
          <img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black" alt="bmc" />
        </a>
        <a href="https://holopin.io/@piyush359" target="_blank">
          <img src="https://holopin.me/piyush359" alt="holopin badges" />
        </a>
      </div>
    </section>

    <hr class="divider" />

    <!-- Footer -->
    <footer class="footer">
      <div>⭐ If you like my work, consider starring a repo — it genuinely helps!</div>
      <div>Thanks for visiting!</div>
    </footer>
  </div>
</body>
</html>
