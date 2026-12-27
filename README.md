<div align="center">
  <!-- SUPERIOR IRON MAN ARC REACTOR HUD BANNER (PURE SVG) -->
  <svg viewBox="0 0 1000 320" width="100%" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <linearGradient id="endo-glow" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" stop-color="#00F0FF" />
        <stop offset="50%" stop-color="#FFFFFF" />
        <stop offset="100%" stop-color="#0072FF" />
      </linearGradient>
      <linearGradient id="bg-grad" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" stop-color="#020813" />
        <stop offset="50%" stop-color="#05162E" />
        <stop offset="100%" stop-color="#01060D" />
      </linearGradient>
      <filter id="neon-glow" x="-20%" y="-20%" width="140%" height="140%">
        <feGaussianBlur stdDeviation="6" result="blur" />
        <feMerge>
          <feMergeNode in="blur" />
          <feMergeNode in="SourceGraphic" />
        </feMerge>
      </filter>
      <pattern id="grid" width="25" height="25" patternUnits="userSpaceOnUse">
        <path d="M 25 0 L 0 0 0 25" fill="none" stroke="#00F0FF" stroke-width="0.5" stroke-opacity="0.08" />
      </pattern>
    </defs>

    <!-- Base Canvas -->
    <rect width="1000" height="320" rx="16" fill="url(#bg-grad)" stroke="#00F0FF" stroke-width="2" stroke-opacity="0.6" />
    <rect width="1000" height="320" rx="16" fill="url(#grid)" />

    <!-- Left HUD Cyber Bracket -->
    <path d="M 40 45 L 350 45 L 370 65 L 370 275 L 350 275 L 40 275 Z" fill="#030E20" fill-opacity="0.75" stroke="#00F0FF" stroke-width="1.5" stroke-opacity="0.8" />
    <path d="M 40 45 L 120 45" stroke="#FFFFFF" stroke-width="3" />
    <path d="M 40 275 L 120 275" stroke="#00F0FF" stroke-width="3" />
    <line x1="55" y1="90" x2="140" y2="90" stroke="#00F0FF" stroke-width="1" stroke-opacity="0.5" />

    <!-- Text Layer -->
    <text x="55" y="80" font-family="'Segoe UI', Roboto, Helvetica, sans-serif" font-size="12" font-weight="800" fill="#FFFFFF" letter-spacing="2">HELLO, WORLD! I'M</text>
    <text x="55" y="140" font-family="'Segoe UI', Roboto, Helvetica, sans-serif" font-size="44" font-weight="900" fill="#FFFFFF" letter-spacing="1">Vansh Shetty</text>
    <text x="55" y="175" font-family="'Segoe UI', Roboto, Helvetica, sans-serif" font-size="17" font-weight="600" fill="#00F0FF" letter-spacing="1">Web Developer <tspan fill="#FFFFFF">|</tspan> Prompt Engineering</text>

    <!-- Status Badge -->
    <rect x="55" y="200" width="185" height="28" rx="14" fill="#051A35" stroke="#00F0FF" stroke-width="1.5" />
    <circle cx="70" cy="214" r="4.5" fill="#00FFCC" filter="url(#neon-glow)" />
    <text x="85" y="218" font-family="'Segoe UI', Roboto, Helvetica, sans-serif" font-size="11" font-weight="700" fill="#FFFFFF" letter-spacing="0.5">Open to Collaborations</text>

    <!-- Social Links (White/Cyan HUD Icons) -->
    <g transform="translate(55, 245)">
      <!-- Email -->
      <path d="M 0 4 L 14 4 L 14 14 L 0 14 Z M 0 4 L 7 9 L 14 4" fill="none" stroke="#FFFFFF" stroke-width="1.5" />
      <text x="20" y="13" font-family="'Segoe UI', sans-serif" font-size="11" font-weight="600" fill="#FFFFFF">Email</text>
      <text x="60" y="13" font-family="'Segoe UI', sans-serif" font-size="11" fill="#00F0FF">|</text>
      <!-- LinkedIn -->
      <g transform="translate(75, 0)">
        <rect x="0" y="2" width="12" height="12" rx="2" fill="none" stroke="#FFFFFF" stroke-width="1.5" />
        <text x="3" y="11" font-family="'Segoe UI', sans-serif" font-size="9" font-weight="900" fill="#FFFFFF">in</text>
        <text x="18" y="12" font-family="'Segoe UI', sans-serif" font-size="11" font-weight="600" fill="#FFFFFF">LinkedIn</text>
      </g>
    </g>

    <!-- Right Arc Reactor (Superior Iron Man Endo-Sym Theme) -->
    <g transform="translate(780, 160)">
      <!-- Outer Glowing Halo -->
      <circle r="125" fill="none" stroke="#00F0FF" stroke-width="1" stroke-opacity="0.25" />
      <circle r="115" fill="none" stroke="#00F0FF" stroke-width="1.5" stroke-dasharray="12 6" stroke-opacity="0.4" />
      <circle r="100" fill="none" stroke="#00F0FF" stroke-width="2" stroke-opacity="0.6" filter="url(#neon-glow)" />
      
      <!-- Stepped Armor Segment Rings -->
      <circle r="85" fill="none" stroke="#FFFFFF" stroke-width="4" stroke-opacity="0.15" />
      <circle r="85" fill="none" stroke="#00F0FF" stroke-width="5" stroke-dasharray="35 15" stroke-opacity="0.7" />
      <circle r="70" fill="none" stroke="#00F0FF" stroke-width="3" stroke-dasharray="5 5" stroke-opacity="0.6" />
      
      <!-- Energy Vents & Blades -->
      <g stroke="#FFFFFF" stroke-width="2" stroke-opacity="0.8">
        <line x1="0" y1="-85" x2="0" y2="-65" />
        <line x1="0" y1="65" x2="0" y2="85" />
        <line x1="-85" y1="0" x2="-65" y2="0" />
        <line x1="65" y1="0" x2="85" y2="0" />
        <line x1="-60" y1="-60" x2="-46" y2="-46" />
        <line x1="46" y1="46" x2="60" y2="60" />
        <line x1="46" y1="-46" x2="60" y2="-60" />
        <line x1="-60" y1="60" x2="-46" y2="46" />
      </g>
      
      <!-- Core Chamber -->
      <circle r="50" fill="#010A18" stroke="#00F0FF" stroke-width="3" />
      <circle r="42" fill="none" stroke="#FFFFFF" stroke-width="2" stroke-dasharray="10 4" />
      <circle r="32" fill="url(#endo-glow)" filter="url(#neon-glow)" />
      <circle r="20" fill="#FFFFFF" filter="url(#neon-glow)" />
      <circle r="10" fill="#FFFFFF" />
    </g>
  </svg>

  <!-- WHOAMI HUD PANEL -->
  <br>
  <table width="100%" style="border-collapse: collapse; border: 1.5px solid #00F0FF; border-radius: 12px; background: #030E20;">
    <tr>
      <td style="padding: 24px;">
        <div align="left">
          <strong style="color: #00F0FF; font-size: 18px; font-family: monospace;">/// whoami</strong>
          <hr style="border: 0; border-top: 1px solid #00F0FF; opacity: 0.3; margin: 12px 0;">
          <p style="color: #E2E8F0; font-size: 15px; line-height: 1.6; margin: 0 0 16px 0;">
            I'm a passionate developer who loves turning ideas into reality through code.<br>
            With a strong interest in <strong style="color: #00F0FF;">web development</strong>, <strong style="color: #00F0FF;">prompt engineering</strong>, and <strong style="color: #00F0FF;">game development</strong>, I enjoy exploring new technologies, solving problems, and building meaningful digital experiences.
          </p>
          <div style="display: flex; gap: 20px; flex-wrap: wrap;">
            <span style="color: #FFFFFF; font-size: 13px;">💻 Building with <strong>Modern Web Tech</strong></span>
            <span style="color: #FFFFFF; font-size: 13px;">🎮 Passionate about <strong>Game Development</strong></span>
            <span style="color: #FFFFFF; font-size: 13px;">⚙️ Exploring <strong>AI Tools & Innovation</strong></span>
          </div>
        </div>
      </td>
      <td width="30%" style="padding: 24px; border-left: 1px dashed rgba(0, 240, 255, 0.3); vertical-align: middle;">
        <div align="center">
          <span style="color: #00F0FF; font-size: 24px;">“</span>
          <p style="color: #FFFFFF; font-style: italic; font-size: 16px; margin: 4px 0 8px 0; font-weight: bold;">Turn Ideas Into Impact.</p>
          <span style="color: #00F0FF; font-size: 24px;">”</span>
        </div>
      </td>
    </tr>
  </table>
</div>

---

### `///` Featured Projects

<table>
  <tr>
    <td width="50%" valign="top" style="border: 1px solid #00F0FF; background-color: #020A16; border-radius: 8px; padding: 16px;">
      <h4 align="left" style="color: #FFFFFF;"><span style="color: #00F0FF;">📦</span> Legal Metrology Compliance Tool (SIH26034)</h4>
      <p style="color: #C9D1D9; font-size: 13.5px;">Automated verification prototype that scans packaged commodity labels using OCR & computer vision to check compliance against the Legal Metrology Rules, 2011.</p>
      <p>
        <img src="https://img.shields.io/badge/React-05162E?style=flat-square&logo=react&logoColor=00F0FF" />
        <img src="https://img.shields.io/badge/Node.js-05162E?style=flat-square&logo=nodedotjs&logoColor=00F0FF" />
        <img src="https://img.shields.io/badge/MySQL-05162E?style=flat-square&logo=mysql&logoColor=00F0FF" />
        <img src="https://img.shields.io/badge/OpenCV-05162E?style=flat-square&logo=opencv&logoColor=00F0FF" />
      </p>
      <a href="https://github.com/van1406" style="color: #00F0FF; text-decoration: none; font-weight: bold; font-size: 13px;">View Repository →</a>
    </td>
    <td width="50%" valign="top" style="border: 1px solid #00F0FF; background-color: #020A16; border-radius: 8px; padding: 16px;">
      <h4 align="left" style="color: #FFFFFF;"><span style="color: #00F0FF;">🎬</span> CineBot — Movie Recommender AI</h4>
      <p style="color: #C9D1D9; font-size: 13.5px;">Conversational Python chatbot that recommends movies by matching user prompts with Jaccard token similarity and NLP preprocessing.</p>
      <p>
        <img src="https://img.shields.io/badge/Python-05162E?style=flat-square&logo=python&logoColor=00F0FF" />
        <img src="https://img.shields.io/badge/NLP-05162E?style=flat-square&logo=probot&logoColor=00F0FF" />
      </p>
      <a href="https://github.com/van1406" style="color: #00F0FF; text-decoration: none; font-weight: bold; font-size: 13px;">View Repository →</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" style="border: 1px solid #00F0FF; background-color: #020A16; border-radius: 8px; padding: 16px;">
      <h4 align="left" style="color: #FFFFFF;"><span style="color: #00F0FF;">⚖️</span> ClauseIQ <span style="font-size: 11px; color: #00F0FF; border: 1px solid #00F0FF; padding: 1px 4px; border-radius: 4px;">In Dev</span></h4>
      <p style="color: #C9D1D9; font-size: 13.5px;">RAG-based contract risk auditor designed to parse legal documents and surface high-risk clauses automatically.</p>
      <p>
        <img src="https://img.shields.io/badge/Python-05162E?style=flat-square&logo=python&logoColor=00F0FF" />
        <img src="https://img.shields.io/badge/RAG-05162E?style=flat-square&logo=openai&logoColor=00F0FF" />
      </p>
    </td>
    <td width="50%" valign="top" style="border: 1px solid #00F0FF; background-color: #020A16; border-radius: 8px; padding: 16px;">
      <h4 align="left" style="color: #FFFFFF;"><span style="color: #00F0FF;">🔐</span> EnvSync <span style="font-size: 11px; color: #00F0FF; border: 1px solid #00F0FF; padding: 1px 4px; border-radius: 4px;">In Dev</span></h4>
      <p style="color: #C9D1D9; font-size: 13.5px;">Encrypted microservice <code>.env</code> secret manager built to keep API keys and config files synced securely across dev teams.</p>
      <p>
        <img src="https://img.shields.io/badge/Node.js-05162E?style=flat-square&logo=nodedotjs&logoColor=00F0FF" />
        <img src="https://img.shields.io/badge/Security-05162E?style=flat-square&logo=letsencrypt&logoColor=00F0FF" />
      </p>
    </td>
  </tr>
</table>

---

### `///` Tech Stack

| Category | Tools & Technologies |
| :--- | :--- |
| **Languages** | ![Python](https://img.shields.io/badge/Python-05162E?style=for-the-badge&logo=python&logoColor=00F0FF) ![Java](https://img.shields.io/badge/Java-05162E?style=for-the-badge&logo=openjdk&logoColor=00F0FF) ![C](https://img.shields.io/badge/C-05162E?style=for-the-badge&logo=c&logoColor=00F0FF) ![JavaScript](https://img.shields.io/badge/JavaScript-05162E?style=for-the-badge&logo=javascript&logoColor=00F0FF) |
| **Frontend** | ![React](https://img.shields.io/badge/React.js-05162E?style=for-the-badge&logo=react&logoColor=00F0FF) ![HTML5](https://img.shields.io/badge/HTML5-05162E?style=for-the-badge&logo=html5&logoColor=00F0FF) ![CSS3](https://img.shields.io/badge/CSS3-05162E?style=for-the-badge&logo=css3&logoColor=00F0FF) |
| **Backend & DB** | ![Node.js](https://img.shields.io/badge/Node.js-05162E?style=for-the-badge&logo=nodedotjs&logoColor=00F0FF) ![Express.js](https://img.shields.io/badge/Express.js-05162E?style=for-the-badge&logo=express&logoColor=00F0FF) ![MySQL](https://img.shields.io/badge/MySQL-05162E?style=for-the-badge&logo=mysql&logoColor=00F0FF) |
| **Tools & Cloud** | ![Git](https://img.shields.io/badge/Git-05162E?style=for-the-badge&logo=git&logoColor=00F0FF) ![VS Code](https://img.shields.io/badge/VS_Code-05162E?style=for-the-badge&logo=visualstudiocode&logoColor=00F0FF) ![Vercel](https://img.shields.io/badge/Vercel-05162E?style=for-the-badge&logo=vercel&logoColor=00F0FF) |

---

### `///` GitHub Telemetry

<div align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=van1406&show_icons=true&hide_border=true&bg_color=020A16&title_color=00F0FF&icon_color=FFFFFF&text_color=E2E8F0" />
  <img height="170" src="https://streak-stats.demolab.com/?user=van1406&hide_border=true&background=020A16&ring=00F0FF&fire=FFFFFF&currStreakLabel=00F0FF&sideLabels=E2E8F0&dates=00F0FF" />
</div>

<br>

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=van1406&layout=compact&hide_border=true&bg_color=020A16&title_color=00F0FF&text_color=E2E8F0" />
</div>

---

<div align="center">
  <sub style="color: #00F0FF;"><b>/// ENDO-SYM SYSTEM PROTOCOL ONLINE</b> • Designed by Vansh Shetty</sub>
</div>
