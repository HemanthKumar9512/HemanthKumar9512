<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hemanth Kumar S — AI & Data Science Engineer</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;500;600;700;800&family=DM+Mono:ital,wght@0,300;0,400;0,500;1,300&family=Outfit:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #050810;
    --bg2: #080d1a;
    --surface: #0d1424;
    --surface2: #111827;
    --accent: #00e5ff;
    --accent2: #7c3aed;
    --accent3: #10b981;
    --text: #e2e8f0;
    --text-muted: #64748b;
    --text-dim: #94a3b8;
    --border: rgba(255,255,255,0.07);
    --glow: 0 0 40px rgba(0,229,255,0.15);
    --glow2: 0 0 40px rgba(124,58,237,0.2);
  }
  *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }
  html { scroll-behavior: smooth; }
  body {
    font-family: 'Outfit', sans-serif;
    background: var(--bg);
    color: var(--text);
    overflow-x: hidden;
    cursor: none;
  }

  /* CUSTOM CURSOR */
  .cursor {
    position: fixed; width: 10px; height: 10px;
    background: var(--accent); border-radius: 50%;
    pointer-events: none; z-index: 9999;
    transform: translate(-50%,-50%);
    transition: transform 0.1s, width 0.2s, height 0.2s, opacity 0.2s;
    mix-blend-mode: screen;
  }
  .cursor-ring {
    position: fixed; width: 36px; height: 36px;
    border: 1.5px solid rgba(0,229,255,0.5);
    border-radius: 50%; pointer-events: none; z-index: 9998;
    transform: translate(-50%,-50%);
    transition: transform 0.12s ease, width 0.25s, height 0.25s;
  }
  body:hover .cursor { opacity: 1; }

  /* NOISE OVERLAY */
  body::before {
    content: '';
    position: fixed; inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none; z-index: 1; opacity: 0.4;
  }

  /* GRID BACKGROUND */
  body::after {
    content: '';
    position: fixed; inset: 0;
    background-image: linear-gradient(var(--border) 1px, transparent 1px),
      linear-gradient(90deg, var(--border) 1px, transparent 1px);
    background-size: 60px 60px;
    pointer-events: none; z-index: 0;
    mask-image: radial-gradient(ellipse 80% 60% at 50% 0%, black 0%, transparent 100%);
  }

  /* NAVBAR */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    padding: 20px 60px;
    display: flex; justify-content: space-between; align-items: center;
    backdrop-filter: blur(20px);
    border-bottom: 1px solid var(--border);
    background: rgba(5,8,16,0.7);
  }
  .nav-logo {
    font-family: 'Syne', sans-serif;
    font-weight: 800; font-size: 1.1rem;
    letter-spacing: -0.02em;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
  }
  .nav-links { display: flex; gap: 36px; list-style: none; }
  .nav-links a {
    font-family: 'DM Mono', monospace; font-size: 0.72rem;
    color: var(--text-dim); text-decoration: none;
    letter-spacing: 0.08em; text-transform: uppercase;
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--accent); }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: flex; align-items: center;
    padding: 120px 60px 80px;
    position: relative; z-index: 2;
  }
  .hero-content { max-width: 860px; }
  .hero-badge {
    display: inline-flex; align-items: center; gap: 8px;
    font-family: 'DM Mono', monospace; font-size: 0.72rem;
    color: var(--accent); letter-spacing: 0.1em;
    border: 1px solid rgba(0,229,255,0.3);
    padding: 6px 14px; border-radius: 100px;
    margin-bottom: 28px;
    background: rgba(0,229,255,0.05);
  }
  .hero-badge::before { content: '●'; font-size: 0.5rem; animation: blink 1.4s infinite; }
  @keyframes blink { 0%,100%{opacity:1} 50%{opacity:0.2} }

  .hero h1 {
    font-family: 'Syne', sans-serif;
    font-size: clamp(3rem, 7vw, 5.5rem);
    font-weight: 800; line-height: 1.0;
    letter-spacing: -0.04em;
    margin-bottom: 6px;
  }
  .hero h1 .name-line { display: block; }
  .hero h1 .accent-word {
    background: linear-gradient(135deg, var(--accent) 0%, var(--accent2) 60%, #f59e0b 100%);
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
  }
  .hero-sub {
    font-family: 'DM Mono', monospace; font-size: 0.9rem;
    color: var(--accent); letter-spacing: 0.04em;
    margin-bottom: 24px; margin-top: 12px;
  }
  .hero-desc {
    font-size: 1.05rem; color: var(--text-dim);
    line-height: 1.75; max-width: 600px;
    margin-bottom: 40px; font-weight: 300;
  }
  .hero-stats {
    display: flex; gap: 40px; margin-bottom: 44px;
    flex-wrap: wrap;
  }
  .stat { display: flex; flex-direction: column; gap: 3px; }
  .stat-num {
    font-family: 'Syne', sans-serif; font-size: 2rem; font-weight: 800;
    background: linear-gradient(135deg, #fff, var(--text-dim));
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
  }
  .stat-label {
    font-family: 'DM Mono', monospace; font-size: 0.65rem;
    color: var(--text-muted); letter-spacing: 0.1em; text-transform: uppercase;
  }
  .hero-cta { display: flex; gap: 16px; flex-wrap: wrap; }
  .btn-primary {
    padding: 13px 28px; border-radius: 8px; cursor: none;
    font-family: 'Syne', sans-serif; font-weight: 600; font-size: 0.9rem;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    color: #fff; border: none; text-decoration: none;
    display: inline-flex; align-items: center; gap: 8px;
    transition: transform 0.2s, box-shadow 0.2s;
    box-shadow: 0 4px 20px rgba(0,229,255,0.2);
  }
  .btn-primary:hover { transform: translateY(-2px); box-shadow: 0 8px 30px rgba(0,229,255,0.3); }
  .btn-ghost {
    padding: 13px 28px; border-radius: 8px; cursor: none;
    font-family: 'Syne', sans-serif; font-weight: 600; font-size: 0.9rem;
    background: transparent; color: var(--text);
    border: 1px solid var(--border); text-decoration: none;
    display: inline-flex; align-items: center; gap: 8px;
    transition: border-color 0.2s, color 0.2s, background 0.2s;
  }
  .btn-ghost:hover { border-color: var(--accent); color: var(--accent); background: rgba(0,229,255,0.05); }

  /* FLOATING ORBS */
  .orb {
    position: absolute; border-radius: 50%; pointer-events: none;
    filter: blur(80px); animation: drift 12s ease-in-out infinite;
  }
  .orb-1 { width: 500px; height: 500px; background: rgba(0,229,255,0.06); top: -100px; right: -100px; }
  .orb-2 { width: 350px; height: 350px; background: rgba(124,58,237,0.08); bottom: 100px; right: 200px; animation-delay: -4s; }
  .orb-3 { width: 250px; height: 250px; background: rgba(16,185,129,0.06); bottom: -50px; left: 100px; animation-delay: -8s; }
  @keyframes drift {
    0%,100% { transform: translate(0,0); }
    33% { transform: translate(20px,-20px); }
    66% { transform: translate(-15px,15px); }
  }

  /* SECTIONS */
  section { position: relative; z-index: 2; padding: 100px 60px; }
  .section-label {
    font-family: 'DM Mono', monospace; font-size: 0.68rem;
    color: var(--accent); letter-spacing: 0.15em; text-transform: uppercase;
    margin-bottom: 12px;
    display: flex; align-items: center; gap: 10px;
  }
  .section-label::before { content: '//'; opacity: 0.5; }
  .section-title {
    font-family: 'Syne', sans-serif; font-size: clamp(2rem, 4vw, 3rem);
    font-weight: 800; letter-spacing: -0.03em;
    margin-bottom: 16px; line-height: 1.1;
  }
  .section-title .hl {
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
  }
  .section-desc { color: var(--text-dim); font-size: 1rem; line-height: 1.7; max-width: 560px; font-weight: 300; margin-bottom: 56px; }
  hr.section-rule { border: none; border-top: 1px solid var(--border); margin-bottom: 60px; }

  /* ABOUT */
  .about-grid {
    display: grid; grid-template-columns: 1fr 1fr; gap: 60px; align-items: center;
  }
  .about-text p { color: var(--text-dim); font-size: 1rem; line-height: 1.8; font-weight: 300; margin-bottom: 20px; }
  .about-text p strong { color: var(--text); font-weight: 500; }
  .about-card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 16px; padding: 36px;
    position: relative; overflow: hidden;
  }
  .about-card::before {
    content: ''; position: absolute; inset: 0;
    background: linear-gradient(135deg, rgba(0,229,255,0.03), transparent);
    pointer-events: none;
  }
  .about-card-title {
    font-family: 'Syne', sans-serif; font-weight: 700; font-size: 1rem;
    color: var(--accent); margin-bottom: 20px;
    display: flex; align-items: center; gap: 8px;
  }
  .cgpa-big {
    font-family: 'Syne', sans-serif; font-size: 4rem; font-weight: 800;
    line-height: 1;
    background: linear-gradient(135deg, var(--accent3), var(--accent));
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
  }
  .cgpa-sub { font-family: 'DM Mono', monospace; font-size: 0.7rem; color: var(--text-muted); letter-spacing: 0.1em; margin-top: 4px; }
  .award-item {
    display: flex; align-items: flex-start; gap: 12px;
    padding: 12px 0; border-bottom: 1px solid var(--border);
    font-size: 0.88rem; color: var(--text-dim); font-weight: 300;
  }
  .award-item:last-child { border-bottom: none; }
  .award-icon { font-size: 1rem; flex-shrink: 0; margin-top: 2px; }

  /* SKILLS */
  .skills-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; }
  .skill-card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 12px; padding: 24px;
    transition: border-color 0.25s, transform 0.2s, box-shadow 0.25s;
    cursor: none;
  }
  .skill-card:hover {
    border-color: rgba(0,229,255,0.3);
    transform: translateY(-3px);
    box-shadow: 0 8px 30px rgba(0,229,255,0.08);
  }
  .skill-category {
    font-family: 'DM Mono', monospace; font-size: 0.65rem;
    color: var(--accent); letter-spacing: 0.12em; text-transform: uppercase;
    margin-bottom: 14px;
  }
  .skill-tags { display: flex; flex-wrap: wrap; gap: 7px; }
  .tag {
    font-family: 'DM Mono', monospace; font-size: 0.7rem;
    padding: 4px 10px; border-radius: 6px;
    background: rgba(255,255,255,0.04);
    border: 1px solid var(--border);
    color: var(--text-dim); letter-spacing: 0.03em;
    transition: background 0.2s, color 0.2s, border-color 0.2s;
  }
  .skill-card:hover .tag { background: rgba(0,229,255,0.06); }
  .tag.hot { border-color: rgba(0,229,255,0.25); color: var(--accent); background: rgba(0,229,255,0.05); }

  /* PROJECTS */
  .projects-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 24px; }
  .project-card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 16px; padding: 32px;
    display: flex; flex-direction: column; gap: 16px;
    transition: border-color 0.25s, transform 0.2s, box-shadow 0.25s;
    cursor: none; position: relative; overflow: hidden;
  }
  .project-card::after {
    content: ''; position: absolute;
    top: 0; left: 0; right: 0; height: 2px;
    background: linear-gradient(90deg, var(--accent), var(--accent2));
    transform: scaleX(0); transform-origin: left;
    transition: transform 0.3s ease;
  }
  .project-card:hover::after { transform: scaleX(1); }
  .project-card:hover {
    border-color: rgba(0,229,255,0.2);
    transform: translateY(-4px);
    box-shadow: 0 16px 40px rgba(0,0,0,0.4);
  }
  .project-header { display: flex; justify-content: space-between; align-items: flex-start; }
  .project-icon { font-size: 1.6rem; }
  .project-links { display: flex; gap: 10px; }
  .project-link {
    font-family: 'DM Mono', monospace; font-size: 0.65rem;
    color: var(--text-muted); text-decoration: none;
    border: 1px solid var(--border); padding: 4px 10px; border-radius: 6px;
    transition: color 0.2s, border-color 0.2s;
  }
  .project-link:hover { color: var(--accent); border-color: rgba(0,229,255,0.3); }
  .project-name {
    font-family: 'Syne', sans-serif; font-weight: 700; font-size: 1.05rem;
    color: var(--text);
  }
  .project-desc { font-size: 0.88rem; color: var(--text-dim); line-height: 1.65; font-weight: 300; }
  .project-stack { display: flex; flex-wrap: wrap; gap: 6px; margin-top: auto; }
  .stack-tag {
    font-family: 'DM Mono', monospace; font-size: 0.62rem;
    padding: 3px 9px; border-radius: 5px;
    background: rgba(124,58,237,0.1); border: 1px solid rgba(124,58,237,0.2);
    color: #a78bfa; letter-spacing: 0.03em;
  }
  .featured-badge {
    font-family: 'DM Mono', monospace; font-size: 0.6rem;
    color: var(--accent); border: 1px solid rgba(0,229,255,0.3);
    padding: 2px 8px; border-radius: 4px; background: rgba(0,229,255,0.05);
    letter-spacing: 0.08em;
  }

  /* CERTIFICATIONS */
  .certs-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }
  .cert-card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 12px; padding: 20px 22px;
    display: flex; flex-direction: column; gap: 8px;
    transition: border-color 0.25s, transform 0.2s;
    cursor: none;
  }
  .cert-card:hover { border-color: rgba(16,185,129,0.3); transform: translateY(-2px); }
  .cert-issuer {
    font-family: 'DM Mono', monospace; font-size: 0.62rem;
    color: var(--accent3); letter-spacing: 0.1em; text-transform: uppercase;
  }
  .cert-name { font-size: 0.88rem; color: var(--text); font-weight: 500; line-height: 1.4; }
  .cert-year { font-family: 'DM Mono', monospace; font-size: 0.62rem; color: var(--text-muted); }

  /* EXPERIENCE */
  .exp-card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 16px; padding: 36px; max-width: 800px;
    position: relative; overflow: hidden;
  }
  .exp-card::before {
    content: ''; position: absolute; left: 0; top: 0; bottom: 0;
    width: 3px; background: linear-gradient(180deg, var(--accent), var(--accent2));
  }
  .exp-header { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 20px; flex-wrap: wrap; gap: 12px; }
  .exp-title { font-family: 'Syne', sans-serif; font-weight: 700; font-size: 1.2rem; }
  .exp-company { font-size: 0.9rem; color: var(--accent); margin-top: 4px; }
  .exp-meta { display: flex; gap: 12px; flex-direction: column; align-items: flex-end; }
  .exp-date {
    font-family: 'DM Mono', monospace; font-size: 0.7rem;
    color: var(--text-muted); letter-spacing: 0.06em;
  }
  .exp-mode {
    font-family: 'DM Mono', monospace; font-size: 0.62rem;
    color: var(--accent3); border: 1px solid rgba(16,185,129,0.3);
    padding: 3px 10px; border-radius: 20px;
    background: rgba(16,185,129,0.05);
  }
  .exp-bullets { list-style: none; display: flex; flex-direction: column; gap: 10px; }
  .exp-bullets li {
    display: flex; gap: 12px;
    font-size: 0.9rem; color: var(--text-dim); line-height: 1.6; font-weight: 300;
  }
  .exp-bullets li::before {
    content: '→'; color: var(--accent); flex-shrink: 0;
    font-family: 'DM Mono', monospace; margin-top: 1px;
  }

  /* GITHUB README SECTION */
  .github-section {
    display: grid; grid-template-columns: 1fr 1fr; gap: 24px;
  }
  .github-card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 12px; padding: 24px;
  }
  .github-card-title {
    font-family: 'Syne', sans-serif; font-weight: 700; font-size: 0.95rem;
    margin-bottom: 16px; color: var(--text);
    display: flex; align-items: center; gap: 8px;
  }
  .github-stat-row {
    display: flex; justify-content: space-between; align-items: center;
    padding: 10px 0; border-bottom: 1px solid var(--border);
    font-size: 0.85rem;
  }
  .github-stat-row:last-child { border-bottom: none; }
  .github-stat-label { color: var(--text-dim); font-weight: 300; }
  .github-stat-val { font-family: 'DM Mono', monospace; font-size: 0.78rem; color: var(--accent); }

  /* CONTACT */
  .contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 24px; }
  .contact-card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 12px; padding: 24px 28px;
    display: flex; align-items: center; gap: 18px;
    text-decoration: none; cursor: none;
    transition: border-color 0.25s, transform 0.2s, box-shadow 0.25s;
  }
  .contact-card:hover {
    border-color: rgba(0,229,255,0.3);
    transform: translateY(-2px);
    box-shadow: 0 8px 24px rgba(0,0,0,0.3);
  }
  .contact-icon { font-size: 1.8rem; flex-shrink: 0; }
  .contact-label {
    font-family: 'DM Mono', monospace; font-size: 0.62rem;
    color: var(--text-muted); letter-spacing: 0.1em; text-transform: uppercase; margin-bottom: 4px;
  }
  .contact-val { font-size: 0.9rem; color: var(--text); font-weight: 500; }

  /* FOOTER */
  footer {
    padding: 40px 60px; border-top: 1px solid var(--border);
    display: flex; justify-content: space-between; align-items: center;
    position: relative; z-index: 2;
    font-family: 'DM Mono', monospace; font-size: 0.68rem;
    color: var(--text-muted); flex-wrap: wrap; gap: 12px;
  }
  .footer-logo {
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    font-family: 'Syne', sans-serif; font-weight: 800;
  }

  /* SCROLL ANIMATIONS */
  .fade-up {
    opacity: 0; transform: translateY(30px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }
  .fade-up.visible { opacity: 1; transform: translateY(0); }

  /* RESPONSIVE */
  @media (max-width: 900px) {
    nav { padding: 16px 24px; }
    .nav-links { gap: 20px; }
    .hero { padding: 100px 24px 60px; }
    section { padding: 70px 24px; }
    .about-grid, .projects-grid, .contact-grid, .github-section { grid-template-columns: 1fr; }
    .skills-grid, .certs-grid { grid-template-columns: repeat(2,1fr); }
    .hero-stats { gap: 24px; }
  }
  @media (max-width: 600px) {
    .skills-grid, .certs-grid { grid-template-columns: 1fr; }
    .nav-links { display: none; }
  }

  /* TYPING EFFECT */
  .typing-cursor::after {
    content: '|'; animation: blink 0.9s step-end infinite;
    color: var(--accent);
  }

  /* SECTION DIVIDER */
  .divider {
    height: 1px; background: linear-gradient(90deg, transparent, var(--border), transparent);
    margin: 0 60px;
  }
</style>
</head>
<body>

<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="ring"></div>

<!-- NAVBAR -->
<nav>
  <div class="nav-logo">HK∙S</div>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#experience">Experience</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#certifications">Certs</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="orb orb-1"></div>
  <div class="orb orb-2"></div>
  <div class="orb orb-3"></div>
  <div class="hero-content">
    <div class="hero-badge">Available for Internships & Research</div>
    <h1>
      <span class="name-line">Hemanth Kumar S</span>
      <span class="name-line accent-word">AI & ML Engineer</span>
    </h1>
    <p class="hero-sub">// B.Tech AI & Data Sciences · SIMATS Engineering · CGPA 9.55</p>
    <p class="hero-desc">
      Building production-grade AI systems — from real-time computer vision and federated learning to quantum-inspired deep networks. 7+ deployed applications, national hackathon winner, MAANG-bound.
    </p>
    <div class="hero-stats">
      <div class="stat"><span class="stat-num">7+</span><span class="stat-label">Deployed Apps</span></div>
      <div class="stat"><span class="stat-num">9.55</span><span class="stat-label">CGPA / 10.0</span></div>
      <div class="stat"><span class="stat-num">6</span><span class="stat-label">Certifications</span></div>
      <div class="stat"><span class="stat-num">2</span><span class="stat-label">Hackathon Wins</span></div>
    </div>
    <div class="hero-cta">
      <a href="#projects" class="btn-primary">↓ View Projects</a>
      <a href="mailto:venki009512@gmail.com" class="btn-ghost">✉ Get in Touch</a>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- ABOUT -->
<section id="about">
  <div class="section-label">About Me</div>
  <div class="section-title">Second-year. <span class="hl">Research-first.</span> Builder.</div>
  <div class="section-desc">The kind of developer who ships, publishes, and competes — not just studies.</div>
  <div class="about-grid fade-up">
    <div class="about-text">
      <p>I'm a <strong>B.Tech AI & Data Sciences student</strong> at SIMATS Engineering (Saveetha University), Chennai, currently in my second year with a CGPA of 9.55. I don't wait for the semester to end before I build things — I've shipped 7+ production applications across Flutter, React, Python, and TypeScript stacks, all live and accessible on the web.</p>
      <p>Right now I'm working as a <strong>Machine Learning Intern at Istudio Technologies</strong> — training models on real-world datasets, deploying to Google Cloud and Oracle Cloud, and integrating ML pipelines with REST APIs. I'm also the author of the <strong>QF-CNN research paper</strong> targeting SCOPUS-indexed journals, blending quantum-inspired encoding with fuzzy logic for medical image analysis.</p>
      <p>My goal is simple and direct: a role at a <strong>top product company</strong> in AI/ML/GenAI, earning in line with my skills — and I'm building toward that systematically, one deployment and one paper at a time.</p>
    </div>
    <div style="display:flex;flex-direction:column;gap:20px;">
      <div class="about-card">
        <div class="about-card-title">🎓 Academic Performance</div>
        <div class="cgpa-big">9.55</div>
        <div class="cgpa-sub">CGPA / 10.0 · SIMATS ENGINEERING · 2024–2028</div>
      </div>
      <div class="about-card">
        <div class="about-card-title">🏆 Awards & Recognition</div>
        <div class="award-item"><span class="award-icon">🥉</span><span>3rd Place & ₹10,000 — Tech Devarena 24hr National Hackathon (TVS Next × Easwari Engineering)</span></div>
        <div class="award-item"><span class="award-icon">🌍</span><span>14th / 70 Teams (Top 20%) — International Protothon, DSU University Bengaluru · 500+ teams competed</span></div>
        <div class="award-item"><span class="award-icon">📄</span><span>QF-CNN Research Paper — SCOPUS-indexed journal target (in submission)</span></div>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- SKILLS -->
<section id="skills">
  <div class="section-label">Technical Skills</div>
  <div class="section-title">Full-stack to <span class="hl">LLMs.</span></div>
  <div class="section-desc">Languages, frameworks, and AI/ML tools I work with in production.</div>
  <div class="skills-grid fade-up">
    <div class="skill-card">
      <div class="skill-category">🤖 AI / ML / DL</div>
      <div class="skill-tags">
        <span class="tag hot">TensorFlow</span><span class="tag hot">PyTorch</span>
        <span class="tag hot">scikit-learn</span><span class="tag">Deep Learning</span>
        <span class="tag">Computer Vision</span><span class="tag hot">Generative AI</span>
        <span class="tag">NLP</span><span class="tag">OpenCV</span>
        <span class="tag">Pandas</span><span class="tag">NumPy</span>
      </div>
    </div>
    <div class="skill-card">
      <div class="skill-category">💻 Languages</div>
      <div class="skill-tags">
        <span class="tag hot">Python</span><span class="tag hot">TypeScript</span>
        <span class="tag">Dart</span><span class="tag">JavaScript</span>
        <span class="tag">C</span><span class="tag">C++</span>
        <span class="tag">HTML5</span><span class="tag">CSS3</span>
      </div>
    </div>
    <div class="skill-card">
      <div class="skill-category">🏗 Frameworks</div>
      <div class="skill-tags">
        <span class="tag hot">Flutter</span><span class="tag">React Native</span>
        <span class="tag">Node.js</span><span class="tag">Express.js</span>
        <span class="tag">Angular.js</span>
      </div>
    </div>
    <div class="skill-card">
      <div class="skill-category">☁ Cloud & DevOps</div>
      <div class="skill-tags">
        <span class="tag hot">Google Cloud</span><span class="tag hot">Oracle Cloud</span>
        <span class="tag">Docker</span><span class="tag">Git</span>
        <span class="tag">Netlify</span><span class="tag">Vercel</span>
        <span class="tag">CI/CD</span><span class="tag">REST API</span><span class="tag">GraphQL</span>
      </div>
    </div>
    <div class="skill-card">
      <div class="skill-category">🗄 Databases</div>
      <div class="skill-tags">
        <span class="tag">MySQL</span><span class="tag">MongoDB</span>
        <span class="tag hot">Firebase Firestore</span>
      </div>
    </div>
    <div class="skill-card">
      <div class="skill-category">🛠 Tools</div>
      <div class="skill-tags">
        <span class="tag">VS Code</span><span class="tag">Android Studio</span>
        <span class="tag">Jupyter</span><span class="tag">Google Colab</span>
        <span class="tag">Postman</span><span class="tag">Figma</span>
        <span class="tag">Firebase Console</span>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- EXPERIENCE -->
<section id="experience">
  <div class="section-label">Experience</div>
  <div class="section-title">Real work. <span class="hl">Real data.</span></div>
  <div class="section-desc">Professional ML experience alongside academic research.</div>
  <div class="exp-card fade-up">
    <div class="exp-header">
      <div>
        <div class="exp-title">Machine Learning Intern</div>
        <div class="exp-company">Istudio Technologies</div>
      </div>
      <div class="exp-meta">
        <div class="exp-date">February 2026 – Present</div>
        <div class="exp-mode">● Remote</div>
      </div>
    </div>
    <ul class="exp-bullets">
      <li>Developed and trained ML models using Python, TensorFlow, and scikit-learn on real-world datasets, improving prediction accuracy and model performance.</li>
      <li>Performed data preprocessing, feature engineering, and exploratory data analysis (EDA) to enhance model efficiency and reliability.</li>
      <li>Built and evaluated multiple classification and regression models, optimizing hyperparameters for improved accuracy.</li>
      <li>Deployed models to Google Cloud and Oracle Cloud infrastructure using REST APIs and collaborated with development teams for seamless integration.</li>
      <li>Participated in agile development cycles, contributing to model experimentation, testing, and performance evaluation.</li>
    </ul>
  </div>
</section>

<div class="divider"></div>

<!-- PROJECTS -->
<section id="projects">
  <div class="section-label">Projects</div>
  <div class="section-title">7+ apps. <span class="hl">All deployed.</span></div>
  <div class="section-desc">Production applications — not just GitHub repos, actually live on the internet.</div>
  <div class="projects-grid fade-up">
    <div class="project-card">
      <div class="project-header">
        <div style="display:flex;flex-direction:column;gap:6px;">
          <span class="project-icon">🏥</span>
          <span class="featured-badge">FEATURED</span>
        </div>
        <div class="project-links">
          <a href="https://nexus-vishwas.web.app/auth" class="project-link" target="_blank">↗ Live</a>
          <a href="https://github.com/HemanthKumar9512/CHOS-AI" class="project-link" target="_blank">GitHub</a>
        </div>
      </div>
      <div class="project-name">NEXUS-VISHWAS 360° — Healthcare OS</div>
      <div class="project-desc">Architected a comprehensive healthcare operating system connecting 500M+ users, 1,000+ hospitals, and 10,000+ doctors on a unified real-time platform with AI-powered clinical and operational modules. Role-based access control, real-time data pipelines, and cross-department dashboards.</div>
      <div class="project-stack">
        <span class="stack-tag">TypeScript</span><span class="stack-tag">Firebase</span>
        <span class="stack-tag">Full-Stack</span><span class="stack-tag">Cloud</span><span class="stack-tag">AI</span>
      </div>
    </div>

    <div class="project-card">
      <div class="project-header">
        <span class="project-icon">💪</span>
        <div class="project-links">
          <a href="https://wellness-assistant-hk.web.app/" class="project-link" target="_blank">↗ Live</a>
          <a href="https://github.com/HemanthKumar9512/Wellness_Application" class="project-link" target="_blank">GitHub</a>
        </div>
      </div>
      <div class="project-name">Wellness Assistant App</div>
      <div class="project-desc">Cross-platform Flutter app ingesting smart wearable data (heart rate, sleep, activity) and applying AI pattern recognition to generate personalized health insights. Firebase Firestore for real-time data sync and dynamic dashboard visualizations.</div>
      <div class="project-stack">
        <span class="stack-tag">Flutter</span><span class="stack-tag">Dart</span>
        <span class="stack-tag">Firebase</span><span class="stack-tag">AI</span><span class="stack-tag">Wearable Data</span>
      </div>
    </div>

    <div class="project-card">
      <div class="project-header">
        <span class="project-icon">🛒</span>
        <div class="project-links">
          <a href="https://smartgroceryapps.netlify.app/" class="project-link" target="_blank">↗ Live</a>
          <a href="https://github.com/HemanthKumar9512/Smart-Grocery-App" class="project-link" target="_blank">GitHub</a>
        </div>
      </div>
      <div class="project-name">Smart Grocery Website</div>
      <div class="project-desc">AI-driven grocery platform with intelligent purchase recommendations, real-time stockout alerts, and automated inventory optimization. Deployed on Netlify; supports multi-category product management, smart reminders, and user preference tracking.</div>
      <div class="project-stack">
        <span class="stack-tag">HTML</span><span class="stack-tag">CSS</span>
        <span class="stack-tag">JavaScript</span><span class="stack-tag">AI</span><span class="stack-tag">Netlify</span>
      </div>
    </div>

    <div class="project-card">
      <div class="project-header">
        <span class="project-icon">🤚</span>
        <div class="project-links">
          <a href="https://github.com/HemanthKumar9512/Mudra_Identifier" class="project-link" target="_blank">GitHub</a>
        </div>
      </div>
      <div class="project-name">Mudra Identifier — Computer Vision</div>
      <div class="project-desc">Real-time hand gesture recognition app using a custom ML model for image classification from live camera feed and gallery input. Achieves high accuracy across 20+ mudra classes using Flutter with computer vision pipeline.</div>
      <div class="project-stack">
        <span class="stack-tag">Flutter</span><span class="stack-tag">Computer Vision</span>
        <span class="stack-tag">ML</span><span class="stack-tag">Dart</span>
      </div>
    </div>

    <div class="project-card">
      <div class="project-header">
        <span class="project-icon">👤</span>
        <div class="project-links">
          <a href="https://github.com/HemanthKumar9512/Attendance-Tracker" class="project-link" target="_blank">GitHub</a>
        </div>
      </div>
      <div class="project-name">Attendance Tracker — Facial Recognition</div>
      <div class="project-desc">Automated student attendance system using facial recognition with OpenCV. Includes admin dashboard with attendance analytics, export functionality, and configurable minimum-attendance alert thresholds.</div>
      <div class="project-stack">
        <span class="stack-tag">Python</span><span class="stack-tag">OpenCV</span>
        <span class="stack-tag">Facial Recognition</span><span class="stack-tag">Jupyter</span>
      </div>
    </div>

    <div class="project-card">
      <div class="project-header">
        <span class="project-icon">🔭</span>
        <div class="project-links">
          <a href="https://jantar-mantar-astronomical.web.app/" class="project-link" target="_blank">↗ Live</a>
          <a href="https://github.com/HemanthKumar9512/Jantar_Mantar_Astronomical" class="project-link" target="_blank">GitHub</a>
        </div>
      </div>
      <div class="project-name">Astronomical Instrument Calculator</div>
      <div class="project-desc">Cross-platform app computing Jantar Mantar instrument dimensions for any Indian location using domain-specific astronomical formulas. Adopted by educators and researchers for teaching ancient astronomical calculations.</div>
      <div class="project-stack">
        <span class="stack-tag">Flutter</span><span class="stack-tag">Dart</span>
        <span class="stack-tag">Astronomical Formulas</span>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- CERTIFICATIONS -->
<section id="certifications">
  <div class="section-label">Certifications</div>
  <div class="section-title">Learning from <span class="hl">the best.</span></div>
  <div class="section-desc">Industry-recognized credentials from Oracle, Google, Microsoft, IIT, and more.</div>
  <div class="certs-grid fade-up">
    <div class="cert-card">
      <div class="cert-issuer">Oracle</div>
      <div class="cert-name">Cloud Infrastructure Generative AI Professional</div>
      <div class="cert-year">2025</div>
    </div>
    <div class="cert-card">
      <div class="cert-issuer">IIT Ropar · NPTEL</div>
      <div class="cert-name">Deep Learning</div>
      <div class="cert-year">2025</div>
    </div>
    <div class="cert-card">
      <div class="cert-issuer">Microsoft & LinkedIn</div>
      <div class="cert-name">Career Essentials in Data Analysis</div>
      <div class="cert-year">2025</div>
    </div>
    <div class="cert-card">
      <div class="cert-issuer">Deloitte</div>
      <div class="cert-name">Data Analytics Job Simulation</div>
      <div class="cert-year">2025</div>
    </div>
    <div class="cert-card">
      <div class="cert-issuer">Google</div>
      <div class="cert-name">Google Analytics Certification</div>
      <div class="cert-year">2025</div>
    </div>
    <div class="cert-card">
      <div class="cert-issuer">Cognitive Class · IBM</div>
      <div class="cert-name">Python 101 for Data Science</div>
      <div class="cert-year">2025</div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- CONTACT -->
<section id="contact">
  <div class="section-label">Contact</div>
  <div class="section-title">Let's <span class="hl">connect.</span></div>
  <div class="section-desc">Open to internships, research collaborations, and ML project discussions.</div>
  <div class="contact-grid fade-up">
    <a href="mailto:venki009512@gmail.com" class="contact-card">
      <span class="contact-icon">✉</span>
      <div><div class="contact-label">Email</div><div class="contact-val">venki009512@gmail.com</div></div>
    </a>
    <a href="https://linkedin.com/in/hemanth-kumar-s-b02561228" class="contact-card" target="_blank">
      <span class="contact-icon">💼</span>
      <div><div class="contact-label">LinkedIn</div><div class="contact-val">hemanth-kumar-s-b02561228</div></div>
    </a>
    <a href="https://github.com/HemanthKumar9512" class="contact-card" target="_blank">
      <span class="contact-icon">⚙</span>
      <div><div class="contact-label">GitHub</div><div class="contact-val">HemanthKumar9512</div></div>
    </a>
    <div class="contact-card" style="cursor:default;">
      <span class="contact-icon">📍</span>
      <div><div class="contact-label">Location</div><div class="contact-val">Nagari, Andhra Pradesh, India</div></div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-logo">HEMANTH KUMAR S</div>
  <div>B.Tech AI & DS · SIMATS Engineering · Chennai</div>
  <div>Built with precision · 2026</div>
</footer>

<script>
  // CURSOR
  const cursor = document.getElementById('cursor');
  const ring = document.getElementById('ring');
  let mx = 0, my = 0, rx = 0, ry = 0;
  document.addEventListener('mousemove', e => { mx = e.clientX; my = e.clientY; cursor.style.left = mx+'px'; cursor.style.top = my+'px'; });
  function animateRing() {
    rx += (mx - rx) * 0.12; ry += (my - ry) * 0.12;
    ring.style.left = rx+'px'; ring.style.top = ry+'px';
    requestAnimationFrame(animateRing);
  }
  animateRing();
  document.querySelectorAll('a, button, .project-card, .skill-card, .cert-card, .contact-card').forEach(el => {
    el.addEventListener('mouseenter', () => { cursor.style.width='18px'; cursor.style.height='18px'; ring.style.width='52px'; ring.style.height='52px'; });
    el.addEventListener('mouseleave', () => { cursor.style.width='10px'; cursor.style.height='10px'; ring.style.width='36px'; ring.style.height='36px'; });
  });

  // SCROLL ANIMATIONS
  const observer = new IntersectionObserver(entries => {
    entries.forEach(e => { if(e.isIntersecting) { e.target.classList.add('visible'); } });
  }, { threshold: 0.12 });
  document.querySelectorAll('.fade-up').forEach(el => observer.observe(el));

  // ACTIVE NAV
  const sections = document.querySelectorAll('section[id]');
  const navLinks = document.querySelectorAll('.nav-links a');
  window.addEventListener('scroll', () => {
    let current = '';
    sections.forEach(s => { if (window.scrollY >= s.offsetTop - 140) current = s.getAttribute('id'); });
    navLinks.forEach(a => {
      a.style.color = a.getAttribute('href') === '#'+current ? 'var(--accent)' : '';
    });
  });
</script>
</body>
</html>
