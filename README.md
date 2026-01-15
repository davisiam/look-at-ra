# look-at-ra
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Raheed Davis | IT Support • Program Management • Operations</title>
  <meta name="description" content="Portfolio of Raheed Davis — IT Support, Program Management, Operations & Logistics. CompTIA A+ and Google IT certified." />
  <style>
    :root{
      --bg:#0b0f17; --card:#111827; --muted:#94a3b8; --text:#e5e7eb;
      --accent:#22c55e; --border:#1f2937; --link:#60a5fa;
      --shadow: 0 10px 30px rgba(0,0,0,.35);
      --radius: 18px;
      --max: 1100px;
    }
    *{box-sizing:border-box}
    body{
      margin:0; font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Arial, "Apple Color Emoji","Segoe UI Emoji";
      background: radial-gradient(1200px 600px at 20% 10%, rgba(34,197,94,.18), transparent 55%),
                  radial-gradient(900px 500px at 90% 0%, rgba(96,165,250,.16), transparent 55%),
                  var(--bg);
      color:var(--text);
    }
    a{color:var(--link); text-decoration:none}
    a:hover{text-decoration:underline}
    header{
      position:sticky; top:0; z-index:50;
      backdrop-filter: blur(10px);
      background: rgba(11,15,23,.72);
      border-bottom: 1px solid var(--border);
    }
    nav{
      max-width:var(--max);
      margin:0 auto;
      padding:14px 18px;
      display:flex; align-items:center; justify-content:space-between; gap:16px;
    }
    .brand{display:flex; flex-direction:column; gap:2px}
    .brand strong{font-size:16px; letter-spacing:.2px}
    .brand span{color:var(--muted); font-size:12px}
    .navlinks{display:flex; flex-wrap:wrap; gap:10px; align-items:center; justify-content:flex-end}
    .chip{
      padding:8px 10px;
      border:1px solid var(--border);
      border-radius:999px;
      color:var(--text);
      background: rgba(17,24,39,.6);
      font-size:13px;
    }
    .chip:hover{border-color: rgba(34,197,94,.6)}
    main{max-width:var(--max); margin:0 auto; padding:34px 18px 80px}
    .hero{
      display:grid;
      grid-template-columns: 1.35fr .65fr;
      gap:18px;
      align-items:stretch;
    }
    @media (max-width: 900px){
      .hero{grid-template-columns:1fr}
      .navlinks{justify-content:flex-start}
    }
    .card{
      background: rgba(17,24,39,.82);
      border:1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding:18px;
    }
    h1{margin:0 0 8px; font-size:34px; line-height:1.15}
    .subtitle{color:var(--muted); margin:0 0 14px; font-size:15px; line-height:1.5}
    .ctaRow{display:flex; gap:10px; flex-wrap:wrap; margin-top:12px}
    .btn{
      display:inline-flex; align-items:center; justify-content:center;
      padding:10px 12px;
      border-radius:12px;
      border:1px solid var(--border);
      background:#0f172a;
      color:var(--text);
      font-weight:600;
      font-size:14px;
    }
    .btn.primary{
      background: linear-gradient(135deg, rgba(34,197,94,.95), rgba(34,197,94,.55));
      color:#06110a;
      border-color: rgba(34,197,94,.4);
    }
    .btn:hover{filter:brightness(1.05)}
    .list{margin:10px 0 0; padding-left:18px; color:var(--text)}
    .list li{margin:7px 0; color:var(--text)}
    .muted{color:var(--muted)}
    section{margin-top:18px}
    section h2{margin:0 0 10px; font-size:18px}
    .grid{
      display:grid;
      grid-template-columns: 1fr 1fr;
      gap:14px;
    }
    @media (max-width: 900px){
      .grid{grid-template-columns:1fr}
    }
    .tagRow{display:flex; flex-wrap:wrap; gap:8px; margin-top:10px}
    .tag{
      font-size:12px;
      padding:6px 8px;
      border-radius:999px;
      border:1px solid var(--border);
      color:var(--text);
      background: rgba(2,6,23,.35);
    }
    .kpi{
      display:grid;
      grid-template-columns: 1fr 1fr;
      gap:10px;
      margin-top:10px;
    }
    .kpi div{
      border:1px solid var(--border);
      background: rgba(2,6,23,.35);
      border-radius:14px;
      padding:10px;
    }
    .kpi strong{display:block; font-size:12px; color:var(--muted)}
    .kpi span{font-size:14px; font-weight:700}
    footer{
      margin-top:30px;
      padding-top:14px;
      border-top:1px solid var(--border);
      color:var(--muted);
      font-size:13px;
    }
    .twoCol{display:grid; grid-template-columns: 1fr 1fr; gap:14px}
    @media (max-width:900px){.twoCol{grid-template-columns:1fr}}
  </style>
</head>

<body>
<header>
  <nav>
    <div class="brand">
      <strong>Raheed Davis</strong>
      <span>IT Support • Program Management • Operations</span>
    </div>
    <div class="navlinks">
      <a class="chip" href="#about">About</a>
      <a class="chip" href="#skills">Skills</a>
      <a class="chip" href="#certs">Certifications</a>
      <a class="chip" href="#experience">Experience</a>
      <a class="chip" href="#education">Education</a>
      <a class="chip" href="#contact">Contact</a>
    </div>
  </nav>
</header>

<main>
  <!-- HERO -->
  <div class="hero">
    <div class="card">
      <h1>IT Support + Operations leader who delivers in fast-paced environments.</h1>
      <p class="subtitle">
        IT and operations professional with CompTIA A+ and Google IT certifications, hands-on experience in
        workstation deployment, network troubleshooting, endpoint security, and program operations. :contentReference[oaicite:2]{index=2}
      </p>

      <div class="ctaRow">
        <!-- Replace # with your real links -->
        <a class="btn primary" href="#contact">Hire / Connect</a>
        <a class="btn" href="https://www.linkedin.com/in/ramdavis" target="_blank" rel="noreferrer">LinkedIn</a>
        <a class="btn" href="mailto:Raheedd@outlook.com">Email Me</a>
      </div>

      <div class="tagRow" aria-label="Top strengths">
        <span class="tag">Problem Solving</span>
        <span class="tag">Ticketing (ServiceNow)</span>
        <span class="tag">Imaging & Deployment</span>
        <span class="tag">Network Troubleshooting</span>
        <span class="tag">Program Ops</span>
      </div>
    </div>

    <div class="card">
      <h2>Quick Snapshot</h2>
      <div class="kpi">
        <div>
          <strong>Location</strong>
          <span>Chicago, IL</span>
        </div>
        <div>
          <strong>Focus</strong>
          <span>IT Support / Ops</span>
        </div>
        <div>
          <strong>Certs</strong>
          <span>CompTIA A+</span>
        </div>
        <div>
          <strong>Tools</strong>
          <span>O365 / Google WS</span>
        </div>
      </div>

      <p class="muted" style="margin-top:12px; line-height:1.5">
        This site is built from your resume and highlights your IT Support role at Per Scholas,
        Program Manager work at Lumity, and logistics leadership in the U.S. Army. :contentReference[oaicite:3]{index=3}
      </p>
    </div>
  </div>

  <!-- ABOUT -->
  <section id="about" class="card">
    <h2>About</h2>
    <p class="subtitle" style="margin-bottom:0">
      I bring a mix of hands-on IT support and operational leadership — supporting end users, managing assets,
      documenting work through ticketing, and leading programs and teams with clear communication and accountability. :contentReference[oaicite:4]{index=4}
    </p>
  </section>

  <!-- SKILLS -->
  <section id="skills" class="card">
    <h2>Technical Knowledge</h2>
    <div class="grid">
      <div>
        <h3 style="margin:0 0 6px; font-size:14px; color:var(--muted)">Hardware</h3>
        <div class="tagRow">
          <span class="tag">Desktops</span>
          <span class="tag">Laptops</span>
          <span class="tag">Mobile Devices</span>
          <span class="tag">Printers</span>
          <span class="tag">VR Devices</span>
        </div>
      </div>
      <div>
        <h3 style="margin:0 0 6px; font-size:14px; color:var(--muted)">Operating Systems</h3>
        <div class="tagRow">
          <span class="tag">Windows 11</span>
          <span class="tag">MacOS</span>
          <span class="tag">Linux</span>
          <span class="tag">iOS</span>
          <span class="tag">Android</span>
        </div>
      </div>
      <div>
        <h3 style="margin:0 0 6px; font-size:14px; color:var(--muted)">Software & Tools</h3>
        <div class="tagRow">
          <span class="tag">Office 365</span>
          <span class="tag">Google Workspace</span>
          <span class="tag">ServiceNow</span>
          <span class="tag">Smartsheet</span>
          <span class="tag">Blender</span>
          <span class="tag">Unreal Engine</span>
          <span class="tag">Krita</span>
        </div>
      </div>
      <div>
        <h3 style="margin:0 0 6px; font-size:14px; color:var(--muted)">Core Competencies</h3>
        <div class="tagRow">
          <span class="tag">Team Leadership</span>
          <span class="tag">Account Management</span>
          <span class="tag">Risk Management</span>
          <span class="tag">Clear Communication</span>
          <span class="tag">Process Improvement</span>
        </div>
      </div>
    </div>
    <p class="muted" style="margin-top:12px">
      Source: resume technical knowledge + competencies. :contentReference[oaicite:5]{index=5}
    </p>
  </section>

  <!-- CERTIFICATIONS -->
  <section id="certs" class="card">
    <h2>Certifications</h2>
    <ul class="list">
      <li>CompTIA A+</li>
      <li>Google IT Support Certification</li>
      <li>Google AI Essentials</li>
      <li>NCCER Certification</li>
      <li>OSHA 10</li>
      <li>ServiceNow Certification</li>
    </ul>
    <p class="muted">Source: certifications list from resume. :contentReference[oaicite:6]{index=6}</p>
  </section>

  <!-- EXPERIENCE -->
  <section id="experience" class="card">
    <h2>Experience</h2>

    <div class="twoCol">
      <div class="card" style="box-shadow:none; background:rgba(2,6,23,.35)">
        <h3 style="margin:0 0 4px">Per Scholas — IT Support</h3>
        <div class="muted" style="font-size:13px">Chicago, IL • Dec 2025 – Mar 2026</div>
        <ul class="list">
          <li>Installed, configured, imaged, and deployed workstations, mobile devices, and peripherals.</li>
          <li>Troubleshot Wi-Fi/Ethernet connectivity and basic IP configuration issues.</li>
          <li>Supported Windows 10/11 updates, patching, and performance optimization.</li>
          <li>Configured and supported printers/scanners (drivers + connectivity).</li>
          <li>Used ServiceNow to document, track, and resolve incidents.</li>
          <li>Maintained asset inventory and supported onboarding/offboarding processes.</li>
          <li>Applied endpoint security best practices (malware removal, MFA awareness).</li>
        </ul>
        <div class="muted">:contentReference[oaicite:7]{index=7}</div>
      </div>

      <div class="card" style="box-shadow:none; background:rgba(2,6,23,.35)">
        <h3 style="margin:0 0 4px">Lumity — Program Manager</h3>
        <div class="muted" style="font-size:13px">Chicago, IL • Oct 2019 – Nov 2025</div>
        <ul class="list">
          <li>Designed STEM-based lesson plans using digital learning platforms and e-learning tools.</li>
          <li>Managed participant progress through LMS tools and Office 365; removed barriers to completion.</li>
          <li>Facilitated career readiness + NCCER curriculum with technology-based skills assessments.</li>
          <li>Served as point-of-contact for program tracking software via Google Workspace.</li>
          <li>Built relationships with DOL-approved employers; coordinated placements and transitions.</li>
          <li>Led program team operations and used metrics to improve outcomes.</li>
          <li>Integrated SEL technologies and interactive tools to increase engagement.</li>
        </ul>
        <div class="muted">:contentReference[oaicite:8]{index=8}</div>
      </div>
    </div>

    <div class="card" style="margin-top:14px; box-shadow:none; background:rgba(2,6,23,.35)">
      <h3 style="margin:0 0 4px">U.S. Army — Motor Transport Operator</h3>
      <div class="muted" style="font-size:13px">Crestwood, IL • Aug 2012 – Sep 2020</div>
      <ul class="list">
        <li>Operated/maintained cargo transport vehicles and specialized equipment across varied conditions.</li>
        <li>Managed logistics: loading/unloading and securing sensitive cargo with safety + compliance.</li>
        <li>Led and trained a squad; delegated tasks and maintained standards in high-pressure environments.</li>
        <li>Performed inspections and preventive maintenance; reported deficiencies for recovery/repair.</li>
        <li>Used fleet management tools: electronic maintenance logs, GPS, and inventory tracking.</li>
      </ul>
      <div class="muted">:contentReference[oaicite:9]{index=9}</div>
    </div>
  </section>

  <!-- EDUCATION -->
  <section id="education" class="card">
    <h2>Education</h2>
    <ul class="list">
      <li>Illinois State University — Kinesiology and Recreation (2016–2018)</li>
      <li>Heartland Community College — Sports Management (2017)</li>
      <li>Harold Washington College — General Education Courses (2015)</li>
    </ul>
    <div class="muted">:contentReference[oaicite:10]{index=10}</div>
  </section>

  <!-- CONTACT -->
  <section id="contact" class="card">
    <h2>Contact</h2>
    <p class="subtitle">
      Want to connect about IT Support roles, operations work, or program management? Reach out:
    </p>
    <ul class="list">
      <li>Email: <a href="mailto:Raheedd@outlook.com">Raheedd@outlook.com</a></li>
      <li>Phone: (773) 920-8203</li>
      <li>LinkedIn: <a href="https://www.linkedin.com/in/ramdavis" target="_blank" rel="noreferrer">linkedin.com/in/ramdavis</a></li>
    </ul>
  </section>

  <footer>
    Built by Raheed Davis • Last updated: 2026 • Clean, ATS-friendly portfolio layout
  </footer>
</main>
</body>
</html>
