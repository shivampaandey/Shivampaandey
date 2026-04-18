<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Shivam Pandey | Senior AR & RCM Professional</title>
<meta name="description" content="4+ years experienced US Healthcare Revenue Cycle Management Specialist. Expert in AR Follow-up, Denial Management, Appeals & Reconsiderations.">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700;900&family=Outfit:wght@300;400;500;600&family=JetBrains+Mono:wght@300;400;500&display=swap" rel="stylesheet">
<style>
:root {
  --cream: #faf8f3;
  --warm: #f5f0e8;
  --ink: #1a1612;
  --ink2: #3d3530;
  --muted: #8a7f76;
  --gold: #c9a84c;
  --gold-light: #e8d5a3;
  --teal: #2a6b6b;
  --teal-light: #e8f4f4;
  --border: #e8e0d4;
  --shadow: rgba(26,22,18,0.08);
}

* { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }

body {
  background: var(--cream);
  color: var(--ink);
  font-family: 'Outfit', sans-serif;
  font-size: 16px;
  line-height: 1.7;
  overflow-x: hidden;
}

/* ANIMATIONS */
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(28px); }
  to { opacity: 1; transform: translateY(0); }
}
@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.4; }
}

.animate { animation: fadeUp 0.7s ease forwards; opacity: 0; }
.delay-1 { animation-delay: 0.1s; }
.delay-2 { animation-delay: 0.2s; }
.delay-3 { animation-delay: 0.3s; }
.delay-4 { animation-delay: 0.4s; }
.delay-5 { animation-delay: 0.5s; }

/* HERO */
.hero {
  background: var(--ink);
  color: var(--cream);
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  position: relative;
  overflow: hidden;
}

.hero-bg-pattern {
  position: absolute;
  inset: 0;
  background-image:
    radial-gradient(circle at 20% 50%, rgba(201,168,76,0.06) 0%, transparent 50%),
    radial-gradient(circle at 80% 20%, rgba(42,107,107,0.08) 0%, transparent 50%),
    repeating-linear-gradient(45deg, transparent, transparent 40px, rgba(255,255,255,0.012) 40px, rgba(255,255,255,0.012) 41px);
  pointer-events: none;
}

.hero-nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 28px 60px;
  border-bottom: 1px solid rgba(255,255,255,0.08);
  z-index: 2;
}

.nav-logo {
  font-family: 'JetBrains Mono', monospace;
  font-size: 12px;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: var(--gold);
}

.nav-links {
  display: flex;
  gap: 32px;
  list-style: none;
}

.nav-links a {
  font-size: 13px;
  color: rgba(250,248,243,0.55);
  text-decoration: none;
  letter-spacing: 0.5px;
  transition: color 0.2s;
}
.nav-links a:hover { color: var(--gold); }

.hero-body {
  flex: 1;
  display: flex;
  align-items: center;
  padding: 60px 60px 80px;
  gap: 60px;
  z-index: 2;
}

.hero-left { flex: 1; }

.hero-tag {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: var(--gold);
  margin-bottom: 24px;
}
.hero-tag::before {
  content: '';
  width: 24px; height: 1px;
  background: var(--gold);
}

.hero-name {
  font-family: 'Playfair Display', serif;
  font-size: clamp(42px, 6vw, 76px);
  font-weight: 900;
  line-height: 1.0;
  letter-spacing: -2px;
  margin-bottom: 20px;
}
.hero-name span {
  color: transparent;
  -webkit-text-stroke: 1px var(--gold);
}

.hero-title {
  font-size: 18px;
  color: rgba(250,248,243,0.7);
  font-weight: 300;
  margin-bottom: 36px;
  line-height: 1.5;
}
.hero-title strong { color: var(--cream); font-weight: 600; }

.hero-stats {
  display: flex;
  gap: 40px;
  margin-bottom: 40px;
  padding-bottom: 40px;
  border-bottom: 1px solid rgba(255,255,255,0.1);
}
.hstat-num {
  font-family: 'Playfair Display', serif;
  font-size: 36px;
  font-weight: 700;
  color: var(--gold);
  line-height: 1;
  display: block;
}
.hstat-label {
  font-size: 11px;
  color: rgba(250,248,243,0.45);
  letter-spacing: 1.5px;
  text-transform: uppercase;
  font-family: 'JetBrains Mono', monospace;
}

.hero-contact {
  display: flex;
  gap: 24px;
  flex-wrap: wrap;
}
.contact-item {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 13px;
  color: rgba(250,248,243,0.6);
  font-family: 'JetBrains Mono', monospace;
}
.contact-item svg { width: 14px; height: 14px; color: var(--gold); flex-shrink: 0; }

.hero-right {
  width: 320px;
  flex-shrink: 0;
}

.expertise-card {
  background: rgba(255,255,255,0.04);
  border: 1px solid rgba(255,255,255,0.1);
  border-radius: 16px;
  padding: 28px;
  backdrop-filter: blur(10px);
}
.expertise-card h3 {
  font-family: 'JetBrains Mono', monospace;
  font-size: 10px;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: var(--gold);
  margin-bottom: 20px;
}
.exp-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 0;
  border-bottom: 1px solid rgba(255,255,255,0.06);
}
.exp-item:last-child { border-bottom: none; }
.exp-dot {
  width: 8px; height: 8px;
  border-radius: 50%;
  background: var(--gold);
  flex-shrink: 0;
  animation: pulse 2s ease infinite;
}
.exp-dot.teal { background: #4ecdc4; }
.exp-dot.blue { background: #74b9ff; }
.exp-dot.pink { background: #fd79a8; }
.exp-dot.green { background: #55efc4; }
.exp-dot.orange { background: #e17055; }
.exp-text { font-size: 13px; color: rgba(250,248,243,0.8); }

/* SECTIONS */
section {
  padding: 80px 60px;
}

.section-label {
  font-family: 'JetBrains Mono', monospace;
  font-size: 10px;
  letter-spacing: 4px;
  text-transform: uppercase;
  color: var(--gold);
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 48px;
}
.section-label::after {
  content: '';
  flex: 1;
  height: 1px;
  background: var(--border);
}

/* TIMELINE */
.timeline {
  position: relative;
}

.timeline::before {
  content: '';
  position: absolute;
  left: 200px;
  top: 0; bottom: 0;
  width: 1px;
  background: var(--border);
}

.timeline-item {
  display: grid;
  grid-template-columns: 200px 1fr;
  gap: 0;
  margin-bottom: 0;
  position: relative;
}

.timeline-meta {
  padding: 40px 40px 40px 0;
  text-align: right;
}

.t-years {
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  color: var(--muted);
  display: block;
  margin-bottom: 6px;
}
.t-duration {
  font-family: 'Playfair Display', serif;
  font-size: 13px;
  font-weight: 600;
  color: var(--ink2);
}

.timeline-dot {
  position: absolute;
  left: 200px;
  top: 48px;
  width: 14px; height: 14px;
  border-radius: 50%;
  background: var(--cream);
  border: 2px solid var(--gold);
  transform: translateX(-50%);
  z-index: 2;
}
.timeline-dot.current {
  background: var(--gold);
  box-shadow: 0 0 0 4px rgba(201,168,76,0.2);
}

.timeline-content {
  padding: 40px 0 40px 48px;
  border-bottom: 1px solid var(--border);
}
.timeline-item:last-child .timeline-content { border-bottom: none; }

.company-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: var(--teal-light);
  border: 1px solid rgba(42,107,107,0.15);
  color: var(--teal);
  padding: 4px 14px;
  border-radius: 100px;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 1px;
  text-transform: uppercase;
  margin-bottom: 12px;
  font-family: 'JetBrains Mono', monospace;
}
.company-badge.current {
  background: rgba(201,168,76,0.12);
  border-color: rgba(201,168,76,0.3);
  color: #a0832a;
}
.company-badge .badge-dot {
  width: 6px; height: 6px;
  border-radius: 50%;
  background: currentColor;
}

.job-role {
  font-family: 'Playfair Display', serif;
  font-size: 22px;
  font-weight: 700;
  color: var(--ink);
  margin-bottom: 4px;
  line-height: 1.3;
}
.job-company {
  font-size: 15px;
  color: var(--teal);
  font-weight: 600;
  margin-bottom: 16px;
}

.job-summary {
  font-size: 14px;
  color: var(--ink2);
  line-height: 1.7;
  margin-bottom: 20px;
  padding: 16px 20px;
  background: var(--warm);
  border-left: 3px solid var(--gold);
  border-radius: 0 8px 8px 0;
  font-style: italic;
}

.responsibilities {
  list-style: none;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin-bottom: 20px;
}
.responsibilities li {
  font-size: 13.5px;
  color: var(--ink2);
  padding-left: 20px;
  position: relative;
  line-height: 1.5;
}
.responsibilities li::before {
  content: '→';
  position: absolute;
  left: 0;
  color: var(--gold);
  font-weight: 600;
}

.job-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}
.job-tag {
  background: var(--warm);
  border: 1px solid var(--border);
  color: var(--ink2);
  padding: 3px 10px;
  border-radius: 4px;
  font-size: 11px;
  font-family: 'JetBrains Mono', monospace;
}

/* RESPONSIVE */
@media (max-width: 900px) {
  .hero-nav { padding: 20px 24px; }
  .nav-links { display: none; }
  .hero-body { flex-direction: column; padding: 40px 24px 60px; gap: 40px; }
  .hero-right { width: 100%; }
  .hero-stats { gap: 24px; }
  section { padding: 60px 24px; }
  .timeline::before { left: 0; }
  .timeline-item { grid-template-columns: 1fr; }
  .timeline-meta { padding: 32px 0 0; text-align: left; }
  .timeline-dot { left: 0; top: 32px; }
  .timeline-content { padding: 24px 0 32px 20px; }
  .responsibilities { grid-template-columns: 1fr; }
}
</style>
</head>
<body>

<!-- HERO -->
<section class="hero">
  <div class="hero-bg-pattern"></div>

  <nav class="hero-nav">
    <div class="nav-logo">SHIVAM PANDEY</div>
    <ul class="nav-links">
      <li><a href="#experience">Experience</a></li>
      <li><a href="#skills">Skills</a></li>
      <li><a href="#education">Education</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>

  <div class="hero-body">
    <div class="hero-left">
      <div class="hero-tag animate">US Healthcare RCM Specialist</div>
      <h1 class="hero-name animate delay-1">Shivam<br><span>Pandey</span></h1>
      <p class="hero-title animate delay-2">
        <strong>Senior AR & Revenue Cycle Professional</strong><br>
        4+ years specializing in Accounts Receivable Follow-up, Denial Management,<br>
        Appeals & Reconsiderations for US Healthcare Providers
      </p>

      <div class="hero-stats animate delay-3">
        <div>
          <span class="hstat-num">4+</span>
          <span class="hstat-label">Years Experience</span>
        </div>
        <div>
          <span class="hstat-num">4</span>
          <span class="hstat-label">Companies</span>
        </div>
        <div>
          <span class="hstat-num">100+</span>
          <span class="hstat-label">Claims Managed Monthly</span>
        </div>
      </div>

      <div class="hero-contact animate delay-4">
        <div class="contact-item">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07A19.5 19.5 0 013.07 11a19.79 19.79 0 01-3.07-8.67A2 2 0 012 .18h3a2 2 0 012 1.72c.127.96.361 1.903.7 2.81a2 2 0 01-.45 2.11L6.09 7.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0122 16.92z"/></svg>
          +91 70377 57327
        </div>
        <div class="contact-item">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>
          shivampandeyat@outlook.com
        </div>
        <div class="contact-item">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg>
          Lucknow, Uttar Pradesh, India
        </div>
      </div>
    </div>

    <div class="hero-right animate delay-5">
      <div class="expertise-card">
        <h3>Core Expertise</h3>
        <div class="exp-item"><div class="exp-dot"></div><span class="exp-text">AR Follow-up & Aging Claims</span></div>
        <div class="exp-item"><div class="exp-dot teal"></div><span class="exp-text">Denial Management & Root Cause Analysis</span></div>
        <div class="exp-item"><div class="exp-dot blue"></div><span class="exp-text">Appeals & Reconsiderations</span></div>
        <div class="exp-item"><div class="exp-dot pink"></div><span class="exp-text">Medicare & Medicaid Expertise</span></div>
        <div class="exp-item"><div class="exp-dot green"></div><span class="exp-text">Commercial Insurance Follow-up</span></div>
        <div class="exp-item"><div class="exp-dot orange"></div><span class="exp-text">Therapy Billing (PT/OT/ST)</span></div>
      </div>
    </div>
  </div>

  <div class="scroll-hint" style="text-align:center;padding:20px;color:rgba(250,248,243,0.3);font-family:'JetBrains Mono',monospace;font-size:10px;letter-spacing:3px;">
    ↓ Scroll to explore experience ↓
  </div>
</section>

<!-- EXPERIENCE -->
<section class="experience-section" id="experience" style="background:var(--cream);">
  <div class="section-label">Professional Experience</div>

  <div class="timeline">

    <!-- Current Role -->
    <div class="timeline-item animate">
      <div class="timeline-meta">
        <span class="t-years">Apr 2025 – Present</span>
        <span class="t-duration">Current</span>
      </div>
      <div class="timeline-dot current"></div>
      <div class="timeline-content">
        <div class="company-badge current"><span class="badge-dot"></span>Current</div>
        <div class="job-role">Senior Process Associate</div>
        <div class="job-company">EClat Health Solutions — Lucknow, UP</div>
        <div class="job-summary">
          Managing end-to-end AR follow-up and denial management for DuPage Medical Group (Illinois). Focused on timely claim resolution, appeals, and improving reimbursement rates through effective payer coordination.
        </div>
        <ul class="responsibilities">
          <li>End-to-end AR follow-up for high-volume claims of DuPage Medical Group (Illinois)</li>
          <li>Handling claim denials through appeals, reconsiderations & corrective actions</li>
          <li>Performing root cause analysis to reduce future denials</li>
          <li>Updating claim status, appeal tracking & payment posting in internal systems</li>
          <li>Coordinating with coding and billing teams for required documentation</li>
          <li>Prioritizing aging AR and high-dollar accounts</li>
        </ul>
        <div class="job-tags">
          <span class="job-tag">DuPage Medical Group</span>
          <span class="job-tag">Denial Management</span>
          <span class="job-tag">Appeals</span>
          <span class="job-tag">AR Follow-up</span>
          <span class="job-tag">Medicare/Medicaid</span>
        </div>
      </div>
    </div>

    <!-- You can add previous roles here in the same format -->

  
<!-- Add more sections (Skills, Software, Education, Contact) as needed. Let me know if you want me to complete the full website with all sections. -->
