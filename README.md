<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Ahmed SAIH | Full Stack Developer</title>
<meta name="description" content="Ahmed SAIH - Digital Full Stack Developer building Web, Mobile and Desktop products." />
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;600&family=Poppins:wght@300;400;600;700;800&display=swap" rel="stylesheet" />
<style>
/* =============================================================
   1. THEME VARIABLES
   ============================================================= */
:root {
  --pink: #FF6B8B;
  --purple: #6A67CE;
  --blue: #61DAFB;
  --teal: #4ECDC4;
  --yellow: #FFD166;
  --bg: #0b0d17;
  --bg-2: #12152a;
  --card: rgba(255, 255, 255, 0.05);
  --card-border: rgba(255, 255, 255, 0.1);
  --text: #eef0ff;
  --muted: #9aa0c3;
  --grad: linear-gradient(135deg, var(--pink), var(--purple) 50%, var(--blue));
  --radius: 20px;
  --shadow: 0 20px 50px rgba(0, 0, 0, 0.45);
}
[data-theme="light"] {
  --bg: #f4f6ff;
  --bg-2: #e8ebff;
  --card: rgba(255, 255, 255, 0.75);
  --card-border: rgba(106, 103, 206, 0.2);
  --text: #1a1d3a;
  --muted: #5a6086;
  --shadow: 0 20px 50px rgba(106, 103, 206, 0.2);
}

/* =============================================================
   2. RESET + BASE
   ============================================================= */
* { margin: 0; padding: 0; box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  font-family: 'Poppins', sans-serif;
  background: var(--bg);
  color: var(--text);
  overflow-x: hidden;
  transition: background 0.4s, color 0.4s;
  cursor: none;
}
a { color: inherit; text-decoration: none; cursor: none; }
button, input, textarea { font-family: inherit; cursor: none; }
ul { list-style: none; }
::selection { background: var(--pink); color: #fff; }
::-webkit-scrollbar { width: 10px; }
::-webkit-scrollbar-track { background: var(--bg); }
::-webkit-scrollbar-thumb { background: var(--grad); border-radius: 10px; }
section { padding: 110px 8% 60px; position: relative; z-index: 2; }
.container { max-width: 1200px; margin: 0 auto; }
.gradient-text {
  background: linear-gradient(90deg, var(--pink), var(--purple), var(--blue), var(--teal), var(--pink));
  background-size: 300% 100%;
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  animation: gradMove 6s linear infinite;
}
@keyframes gradMove { to { background-position: 300% 0; } }

/* =============================================================
   3. PRELOADER
   ============================================================= */
#preloader {
  position: fixed; inset: 0; z-index: 99999;
  background: #070812;
  display: flex; flex-direction: column;
  align-items: center; justify-content: center; gap: 28px;
  transition: opacity 0.7s, visibility 0.7s;
}
#preloader.hide { opacity: 0; visibility: hidden; }
.loader-ring {
  width: 110px; height: 110px; border-radius: 50%;
  border: 4px solid transparent;
  border-top-color: var(--pink);
  border-right-color: var(--blue);
  animation: spin 1s linear infinite;
  position: relative;
}
.loader-ring::after {
  content: ''; position: absolute; inset: 10px; border-radius: 50%;
  border: 4px solid transparent;
  border-bottom-color: var(--yellow);
  border-left-color: var(--teal);
  animation: spin 1.6s linear infinite reverse;
}
@keyframes spin { to { transform: rotate(360deg); } }
.loader-text { font-family: 'Fira Code', monospace; font-size: 18px; color: var(--blue); }
.loader-bar { width: 260px; height: 6px; background: #1b1e36; border-radius: 10px; overflow: hidden; }
.loader-bar span { display: block; height: 100%; width: 0; background: var(--grad); transition: width 0.2s; }

/* =============================================================
   4. CURSOR, SCROLL BAR, CANVAS BG
   ============================================================= */
.cursor-dot, .cursor-ring {
  position: fixed; top: 0; left: 0; pointer-events: none; z-index: 100000;
  border-radius: 50%; transform: translate(-50%, -50%);
}
.cursor-dot { width: 8px; height: 8px; background: var(--pink); }
.cursor-ring {
  width: 38px; height: 38px; border: 2px solid var(--blue);
  transition: width 0.25s, height 0.25s, background 0.25s, border-color 0.25s;
}
.cursor-ring.active { width: 64px; height: 64px; background: rgba(255, 107, 139, 0.15); border-color: var(--pink); }
.trail {
  position: fixed; width: 10px; height: 10px; border-radius: 50%;
  pointer-events: none; z-index: 99998; opacity: 0.7;
  animation: trailFade 0.7s forwards;
}
@keyframes trailFade { to { opacity: 0; transform: scale(0); } }
#progress {
  position: fixed; top: 0; left: 0; height: 4px; width: 0; z-index: 9999;
  background: var(--grad); box-shadow: 0 0 12px var(--pink);
}
#bg-canvas { position: fixed; inset: 0; z-index: 0; pointer-events: none; }
.blob {
  position: fixed; border-radius: 50%; filter: blur(90px);
  opacity: 0.25; z-index: 0; pointer-events: none;
  animation: floatBlob 14s ease-in-out infinite alternate;
}
.blob.b1 { width: 420px; height: 420px; background: var(--pink); top: -100px; left: -100px; }
.blob.b2 { width: 480px; height: 480px; background: var(--purple); bottom: -150px; right: -120px; animation-delay: -4s; }
.blob.b3 { width: 320px; height: 320px; background: var(--blue); top: 40%; left: 55%; animation-delay: -8s; }
@keyframes floatBlob { to { transform: translate(80px, 60px) scale(1.2); } }

/* =============================================================
   5. NAVBAR
   ============================================================= */
nav {
  position: fixed; top: 0; width: 100%; z-index: 1000;
  padding: 16px 8%; display: flex; justify-content: space-between; align-items: center;
  transition: 0.4s;
}
nav.scrolled {
  background: var(--card); backdrop-filter: blur(16px);
  border-bottom: 1px solid var(--card-border); padding: 10px 8%;
}
.logo { font-size: 26px; font-weight: 800; letter-spacing: 1px; }
.logo span { color: var(--pink); }
.nav-links { display: flex; gap: 28px; align-items: center; }
.nav-links a { font-size: 14px; font-weight: 600; position: relative; color: var(--muted); transition: 0.3s; }
.nav-links a::after {
  content: ''; position: absolute; left: 0; bottom: -6px; width: 0; height: 2px;
  background: var(--grad); transition: 0.3s;
}
.nav-links a:hover, .nav-links a.active { color: var(--text); }
.nav-links a:hover::after, .nav-links a.active::after { width: 100%; }
.nav-actions { display: flex; gap: 12px; align-items: center; }
.icon-btn {
  width: 42px; height: 42px; border-radius: 50%; border: 1px solid var(--card-border);
  background: var(--card); color: var(--text); font-size: 18px; transition: 0.3s;
}
.icon-btn:hover { transform: rotate(20deg) scale(1.1); border-color: var(--pink); }
.burger { display: none; }

/* =============================================================
   6. BUTTONS
   ============================================================= */
.btn {
  display: inline-flex; align-items: center; gap: 10px;
  padding: 14px 32px; border-radius: 50px; border: none;
  font-weight: 600; font-size: 15px; color: #fff;
  background: var(--grad); background-size: 200% 200%;
  box-shadow: 0 10px 30px rgba(255, 107, 139, 0.35);
  position: relative; overflow: hidden; transition: 0.3s;
  animation: gradMove2 5s ease infinite;
}
@keyframes gradMove2 { 0%,100% { background-position: 0 50%; } 50% { background-position: 100% 50%; } }
.btn:hover { transform: translateY(-4px) scale(1.04); box-shadow: 0 16px 40px rgba(97, 218, 251, 0.4); }
.btn.outline { background: transparent; border: 2px solid var(--pink); box-shadow: none; color: var(--text); }
.btn .ripple {
  position: absolute; border-radius: 50%; background: rgba(255, 255, 255, 0.5);
  transform: scale(0); animation: ripple 0.7s linear; pointer-events: none;
}
@keyframes ripple { to { transform: scale(4); opacity: 0; } }

/* =============================================================
   7. HERO
   ============================================================= */
#home { min-height: 100vh; display: flex; align-items: center; padding-top: 120px; }
.hero { display: grid; grid-template-columns: 1.2fr 1fr; gap: 50px; align-items: center; width: 100%; }
.hero .badge {
  display: inline-flex; gap: 8px; align-items: center;
  padding: 8px 18px; border-radius: 50px; background: var(--card);
  border: 1px solid var(--card-border); font-size: 13px; margin-bottom: 20px;
}
.pulse-dot { width: 10px; height: 10px; border-radius: 50%; background: var(--teal); animation: pulse 1.6s infinite; }
@keyframes pulse {
  0% { box-shadow: 0 0 0 0 rgba(78, 205, 196, 0.8); }
  100% { box-shadow: 0 0 0 14px rgba(78, 205, 196, 0); }
}
.hero h1 { font-size: clamp(40px, 7vw, 78px); font-weight: 800; line-height: 1.05; }
.glitch { position: relative; display: inline-block; }
.glitch::before, .glitch::after {
  content: attr(data-text); position: absolute; left: 0; top: 0; width: 100%;
  background: var(--bg); overflow: hidden;
}
.glitch::before { left: 3px; text-shadow: -2px 0 var(--pink); animation: glitch1 3s infinite linear alternate-reverse; }
.glitch::after { left: -3px; text-shadow: -2px 0 var(--blue); animation: glitch2 2.5s infinite linear alternate-reverse; }
@keyframes glitch1 {
  0% { clip-path: inset(10% 0 80% 0); } 20% { clip-path: inset(60% 0 10% 0); }
  40% { clip-path: inset(30% 0 50% 0); } 60% { clip-path: inset(80% 0 5% 0); }
  80% { clip-path: inset(5% 0 70% 0); } 100% { clip-path: inset(45% 0 35% 0); }
}
@keyframes glitch2 {
  0% { clip-path: inset(70% 0 10% 0); } 25% { clip-path: inset(15% 0 60% 0); }
  50% { clip-path: inset(50% 0 30% 0); } 75% { clip-path: inset(5% 0 85% 0); }
  100% { clip-path: inset(35% 0 45% 0); }
}
.typing-line { font-family: 'Fira Code', monospace; font-size: clamp(16px, 2.4vw, 24px); margin: 18px 0; min-height: 36px; color: var(--blue); }
.typing-line .caret { display: inline-block; width: 3px; height: 1.1em; background: var(--pink); margin-left: 4px; vertical-align: middle; animation: blink 0.8s infinite; }
@keyframes blink { 50% { opacity: 0; } }
.hero p.lead { color: var(--muted); max-width: 560px; line-height: 1.8; margin-bottom: 30px; }
.hero-btns { display: flex; gap: 16px; flex-wrap: wrap; margin-bottom: 34px; }
.socials { display: flex; gap: 14px; }
.socials a {
  width: 46px; height: 46px; border-radius: 50%; display: grid; place-items: center;
  background: var(--card); border: 1px solid var(--card-border); font-size: 18px; transition: 0.3s;
}
.socials a:hover { background: var(--grad); transform: translateY(-6px) rotate(360deg); }

/* avatar card */
.avatar-wrap { perspective: 1000px; display: grid; place-items: center; }
.avatar-card {
  position: relative; width: 340px; height: 340px; border-radius: 50%;
  transform-style: preserve-3d; transition: transform 0.15s;
  animation: floatY 5s ease-in-out infinite;
}
@keyframes floatY { 50% { translate: 0 -20px; } }
.avatar-card .ring {
  position: absolute; inset: -14px; border-radius: 50%;
  background: conic-gradient(var(--pink), var(--purple), var(--blue), var(--teal), var(--yellow), var(--pink));
  animation: spin 6s linear infinite; filter: blur(2px);
}
.avatar-card .inner {
  position: absolute; inset: 0; border-radius: 50%; background: var(--bg-2);
  display: grid; place-items: center; font-size: 120px; font-weight: 800; overflow: hidden;
  border: 6px solid var(--bg);
}
.avatar-card .inner::after {
  content: ''; position: absolute; inset: 0;
  background: linear-gradient(120deg, transparent 30%, rgba(255,255,255,0.25) 50%, transparent 70%);
  transform: translateX(-100%); animation: shine 4s infinite;
}
@keyframes shine { 60%, 100% { transform: translateX(100%); } }
.orbit-icon {
  position: absolute; top: 50%; left: 50%; width: 54px; height: 54px; margin: -27px;
  border-radius: 50%; background: var(--card); backdrop-filter: blur(10px);
  border: 1px solid var(--card-border); display: grid; place-items: center;
  font-size: 22px; box-shadow: var(--shadow);
  animation: orbit 14s linear infinite; animation-delay: var(--d);
}
@keyframes orbit {
  from { transform: rotate(0deg) translateX(220px) rotate(0deg); }
  to { transform: rotate(360deg) translateX(220px) rotate(-360deg); }
}

/* =============================================================
   8. SECTION TITLES + CARDS
   ============================================================= */
.section-title { text-align: center; margin-bottom: 60px; }
.section-title small { color: var(--pink); font-family: 'Fira Code', monospace; letter-spacing: 3px; }
.section-title h2 { font-size: clamp(30px, 5vw, 48px); font-weight: 800; margin-top: 8px; }
.section-title .line { width: 90px; height: 5px; margin: 16px auto 0; border-radius: 10px; background: var(--grad); }
.card {
  background: var(--card); border: 1px solid var(--card-border);
  border-radius: var(--radius); backdrop-filter: blur(14px);
  padding: 28px; transition: transform 0.3s, box-shadow 0.3s, border-color 0.3s;
  position: relative; overflow: hidden;
}
.card:hover { box-shadow: var(--shadow); border-color: var(--pink); }
.card::before {
  content: ''; position: absolute; width: 200px; height: 200px; border-radius: 50%;
  background: radial-gradient(circle, rgba(255,107,139,0.25), transparent 70%);
  top: var(--my, -100px); left: var(--mx, -100px); transform: translate(-50%, -50%);
  pointer-events: none; transition: opacity 0.3s; opacity: 0;
}
.card:hover::before { opacity: 1; }

/* reveal */
.reveal { opacity: 0; transform: translateY(60px) scale(0.96); transition: 1s cubic-bezier(.2,.8,.2,1); }
.reveal.left { transform: translateX(-80px); }
.reveal.right { transform: translateX(80px); }
.reveal.show { opacity: 1; transform: none; }

/* =============================================================
   9. ABOUT + STATS
   ============================================================= */
.about-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 40px; align-items: center; }
.terminal { background: #0d1020; border-radius: 16px; overflow: hidden; border: 1px solid var(--card-border); box-shadow: var(--shadow); }
.terminal .bar { display: flex; gap: 8px; padding: 12px 16px; background: #181b33; }
.terminal .bar i { width: 12px; height: 12px; border-radius: 50%; }
.terminal pre { padding: 20px; font-family: 'Fira Code', monospace; font-size: 13px; line-height: 1.8; color: #cdd3ff; overflow-x: auto; }
.k { color: var(--pink); } .s { color: var(--teal); } .n { color: var(--yellow); } .c { color: #6c7293; }
.about-text p { color: var(--muted); line-height: 1.9; margin-bottom: 18px; }
.chips { display: flex; flex-wrap: wrap; gap: 10px; }
.chip { padding: 8px 16px; border-radius: 50px; font-size: 13px; background: var(--card); border: 1px solid var(--card-border); transition: 0.3s; }
.chip:hover { background: var(--grad); transform: scale(1.1) rotate(-3deg); color: #fff; }
.stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 24px; margin-top: 70px; }
.stat { text-align: center; }
.stat .ico { font-size: 38px; margin-bottom: 8px; display: inline-block; animation: bounce 2.4s infinite; }
@keyframes bounce { 50% { transform: translateY(-10px) rotate(8deg); } }
.stat .num { font-size: 46px; font-weight: 800; }
.stat .lbl { color: var(--muted); font-size: 14px; }
.live-tag { font-size: 11px; color: var(--teal); font-family: 'Fira Code', monospace; }

/* =============================================================
   10. SKILLS
   ============================================================= */
.tabs { display: flex; justify-content: center; flex-wrap: wrap; gap: 12px; margin-bottom: 40px; }
.tab {
  padding: 10px 24px; border-radius: 50px; border: 1px solid var(--card-border);
  background: var(--card); color: var(--text); font-weight: 600; transition: 0.3s;
}
.tab.active, .tab:hover { background: var(--grad); color: #fff; transform: translateY(-3px); }
.skills-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 22px; }
.skill { transition: 0.5s; }
.skill.hidden { display: none; }
.skill .top { display: flex; justify-content: space-between; margin-bottom: 12px; font-weight: 600; }
.bar-bg { height: 10px; border-radius: 10px; background: rgba(255,255,255,0.08); overflow: hidden; }
.bar-fill { height: 100%; width: 0; border-radius: 10px; background: var(--grad); position: relative; transition: width 1.6s cubic-bezier(.2,.8,.2,1); }
.bar-fill::after {
  content: ''; position: absolute; inset: 0;
  background: linear-gradient(90deg, transparent, rgba(255,255,255,0.6), transparent);
  animation: barShine 2s infinite;
}
@keyframes barShine { from { transform: translateX(-100%); } to { transform: translateX(100%); } }
.marquee { overflow: hidden; margin-top: 70px; mask-image: linear-gradient(90deg, transparent, #000 15%, #000 85%, transparent); }
.marquee-track { display: flex; gap: 50px; width: max-content; animation: marquee 28s linear infinite; }
.marquee:hover .marquee-track { animation-play-state: paused; }
.marquee-track span { font-size: 22px; font-weight: 700; color: var(--muted); white-space: nowrap; }
.marquee-track span:hover { color: var(--pink); }
@keyframes marquee { to { transform: translateX(-50%); } }

/* =============================================================
   11. SERVICES + TIMELINE
   ============================================================= */
.services-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 24px; }
.service .big { font-size: 46px; margin-bottom: 14px; display: inline-block; transition: 0.5s; }
.service:hover .big { transform: scale(1.3) rotate(15deg); }
.service h3 { margin-bottom: 10px; }
.service p { color: var(--muted); font-size: 14px; line-height: 1.7; }
.timeline { position: relative; max-width: 800px; margin: 0 auto; }
.timeline::before { content: ''; position: absolute; left: 20px; top: 0; bottom: 0; width: 4px; background: var(--grad); border-radius: 4px; }
.t-item { position: relative; padding-left: 70px; margin-bottom: 36px; }
.t-item::before {
  content: ''; position: absolute; left: 8px; top: 24px; width: 28px; height: 28px; border-radius: 50%;
  background: var(--bg); border: 5px solid var(--pink); animation: pulse 2s infinite;
}
.t-item .date { color: var(--teal); font-family: 'Fira Code', monospace; font-size: 13px; }
.t-item h3 { margin: 6px 0; }
.t-item p { color: var(--muted); font-size: 14px; line-height: 1.7; }

/* =============================================================
   12. PROJECTS + MODAL
   ============================================================= */
.projects-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 26px; }
.project { padding: 0; cursor: none; }
.project .thumb {
  height: 170px; display: grid; place-items: center; font-size: 64px;
  background-size: 200% 200%; animation: gradMove2 6s ease infinite;
}
.project .body { padding: 22px; }
.project h3 { margin-bottom: 8px; }
.project p { color: var(--muted); font-size: 14px; line-height: 1.6; margin-bottom: 14px; }
.project.hidden { display: none; }
.tag { display: inline-block; font-size: 11px; padding: 4px 12px; border-radius: 50px; background: rgba(97,218,251,0.15); color: var(--blue); margin: 0 6px 6px 0; }
.modal-overlay {
  position: fixed; inset: 0; z-index: 20000; background: rgba(5, 6, 15, 0.8); backdrop-filter: blur(8px);
  display: grid; place-items: center; opacity: 0; visibility: hidden; transition: 0.4s; padding: 20px;
}
.modal-overlay.open { opacity: 1; visibility: visible; }
.modal {
  width: min(560px, 100%); background: var(--bg-2); border: 1px solid var(--card-border);
  border-radius: 26px; padding: 36px; position: relative; text-align: center;
  transform: scale(0.6) rotate(-6deg); transition: 0.5s cubic-bezier(.2,1.4,.4,1);
  box-shadow: 0 0 60px rgba(255, 107, 139, 0.35);
}
.modal-overlay.open .modal { transform: none; }
.modal .close { position: absolute; top: 14px; right: 14px; }
.modal .emoji { font-size: 70px; animation: bounce 2s infinite; display: inline-block; }
.modal h3 { font-size: 26px; margin: 10px 0; }
.modal p { color: var(--muted); line-height: 1.8; margin-bottom: 20px; }

/* =============================================================
   13. ANALYTICS (heatmap + donut)
   ============================================================= */
.analytics-grid { display: grid; grid-template-columns: 1.6fr 1fr; gap: 26px; }
.heatmap { display: grid; grid-template-rows: repeat(7, 1fr); grid-auto-flow: column; gap: 4px; margin-top: 16px; }
.heatmap i { width: 100%; aspect-ratio: 1; border-radius: 3px; background: rgba(255,255,255,0.06); animation: popIn 0.5s backwards; }
@keyframes popIn { from { transform: scale(0); opacity: 0; } }
.donut-wrap { display: grid; place-items: center; gap: 16px; }
.legend { display: flex; flex-wrap: wrap; gap: 10px 18px; justify-content: center; font-size: 13px; }
.legend i { display: inline-block; width: 10px; height: 10px; border-radius: 50%; margin-right: 6px; }

/* =============================================================
   14. TESTIMONIALS
   ============================================================= */
.slider { max-width: 720px; margin: 0 auto; position: relative; }
.slide { display: none; text-align: center; animation: slideIn 0.8s; }
.slide.active { display: block; }
@keyframes slideIn { from { opacity: 0; transform: translateX(60px); } }
.slide .quote { font-size: 20px; line-height: 1.8; font-style: italic; margin-bottom: 18px; }
.slide .who { color: var(--pink); font-weight: 600; }
.dots { display: flex; justify-content: center; gap: 10px; margin-top: 24px; }
.dots span { width: 12px; height: 12px; border-radius: 50%; background: var(--card-border); transition: 0.3s; }
.dots span.active { width: 34px; border-radius: 10px; background: var(--grad); }

/* =============================================================
   15. CONTACT + FOOTER
   ============================================================= */
.contact-grid { display: grid; grid-template-columns: 1fr 1.3fr; gap: 30px; }
.info-item { display: flex; gap: 16px; align-items: center; margin-bottom: 22px; }
.info-item .ic { width: 52px; height: 52px; border-radius: 16px; display: grid; place-items: center; background: var(--grad); font-size: 22px; }
.info-item small { color: var(--muted); display: block; }
form { display: grid; gap: 16px; }
.field { position: relative; }
.field input, .field textarea {
  width: 100%; padding: 16px; border-radius: 14px; border: 1px solid var(--card-border);
  background: var(--card); color: var(--text); font-size: 15px; outline: none; transition: 0.3s;
}
.field input:focus, .field textarea:focus { border-color: var(--blue); box-shadow: 0 0 0 4px rgba(97,218,251,0.15); }
.field.error input, .field.error textarea { border-color: var(--pink); animation: shake 0.4s; }
@keyframes shake { 25% { transform: translateX(-8px); } 75% { transform: translateX(8px); } }
footer { text-align: center; padding: 50px 8% 40px; position: relative; z-index: 2; border-top: 1px solid var(--card-border); color: var(--muted); }
#toTop {
  position: fixed; right: 26px; bottom: 26px; z-index: 900; width: 54px; height: 54px; border-radius: 50%;
  border: none; background: var(--grad); color: #fff; font-size: 22px;
  transform: scale(0); transition: 0.4s; box-shadow: 0 10px 30px rgba(255,107,139,0.5);
}
#toTop.show { transform: scale(1); animation: floatY 3s infinite; }

/* =============================================================
   16. TOASTS, COMMAND PALETTE, CONFETTI
   ============================================================= */
#toasts { position: fixed; top: 90px; right: 20px; z-index: 30000; display: grid; gap: 12px; }
.toast {
  min-width: 260px; max-width: 340px; padding: 16px 20px; border-radius: 16px; font-size: 14px;
  background: var(--bg-2); color: var(--text); border: 1px solid var(--card-border);
  border-left: 5px solid var(--pink); box-shadow: var(--shadow);
  animation: toastIn 0.6s cubic-bezier(.2,1.4,.4,1), toastOut 0.5s 4s forwards;
}
.toast.ok { border-left-color: var(--teal); }
.toast.warn { border-left-color: var(--yellow); }
@keyframes toastIn { from { transform: translateX(120%); opacity: 0; } }
@keyframes toastOut { to { transform: translateX(120%); opacity: 0; } }
#palette .modal { text-align: left; padding: 20px; }
#palette input {
  width: 100%; padding: 14px; border-radius: 12px; border: 1px solid var(--card-border);
  background: var(--card); color: var(--text); font-size: 16px; outline: none; margin-bottom: 10px;
}
#palette li { padding: 12px 14px; border-radius: 10px; transition: 0.2s; }
#palette li:hover, #palette li.sel { background: var(--grad); color: #fff; }
.confetti { position: fixed; width: 10px; height: 14px; z-index: 40000; pointer-events: none; animation: fall 2.6s ease-out forwards; }
@keyframes fall {
  to { transform: translate(var(--tx), 105vh) rotate(var(--rot)); opacity: 0.2; }
}
.shake-page { animation: shake 0.6s; }

/* =============================================================
   17. RESPONSIVE
   ============================================================= */
@media (max-width: 900px) {
  .hero, .about-grid, .analytics-grid, .contact-grid { grid-template-columns: 1fr; }
  .avatar-card { width: 260px; height: 260px; }
  .avatar-card .inner { font-size: 90px; }
  @keyframes orbit {
    from { transform: rotate(0deg) translateX(170px) rotate(0deg); }
    to { transform: rotate(360deg) translateX(170px) rotate(-360deg); }
  }
  .burger { display: block; }
  .nav-links {
    position: fixed; top: 0; right: -100%; width: 70%; height: 100vh; flex-direction: column;
    justify-content: center; background: var(--bg-2); transition: 0.5s; gap: 34px;
  }
  .nav-links.open { right: 0; }
  body, a, button, input, textarea { cursor: auto; }
  .cursor-dot, .cursor-ring { display: none; }
}
</style>
</head>
<body>

<!-- ============ PRELOADER ============ -->
<div id="preloader">
  <div class="loader-ring"></div>
  <div class="loader-text" id="loaderText">Booting universe...</div>
  <div class="loader-bar"><span id="loaderBar"></span></div>
</div>

<!-- ============ FX LAYERS ============ -->
<div id="progress"></div>
<div class="cursor-dot" id="cDot"></div>
<div class="cursor-ring" id="cRing"></div>
<canvas id="bg-canvas"></canvas>
<div class="blob b1"></div><div class="blob b2"></div><div class="blob b3"></div>
<div id="toasts"></div>

<!-- ============ NAV ============ -->
<nav id="nav">
  <a href="#home" class="logo">Ahmed<span>.</span>SAIH</a>
  <ul class="nav-links" id="navLinks">
    <li><a href="#home" class="active">Home</a></li>
    <li><a href="#about">About</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#services">Services</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#analytics">Stats</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <div class="nav-actions">
    <button class="icon-btn" id="paletteBtn" title="Search (Ctrl+K)">🔍</button>
    <button class="icon-btn" id="themeBtn" title="Toggle theme">🌙</button>
    <button class="icon-btn burger" id="burger">☰</button>
  </div>
</nav>

<!-- ============ HERO ============ -->
<section id="home">
  <div class="container hero">
    <div class="reveal left">
      <div class="badge"><span class="pulse-dot"></span> Open to work &amp; freelance</div>
      <h1>Hi, I'm <br /><span class="glitch gradient-text" data-text="Ahmed SAIH">Ahmed SAIH</span></h1>
      <div class="typing-line"><span id="typed"></span><span class="caret"></span></div>
      <p class="lead">I turn ideas into fast, beautiful and scalable products across Web, Mobile and Desktop. Clean code, great UX and a little bit of magic. 🇲🇦</p>
      <div class="hero-btns">
        <a href="#projects" class="btn">🚀 See My Work</a>
        <a href="#contact" class="btn outline">💬 Hire Me</a>
        <button class="btn outline" id="partyBtn">🎉 Surprise</button>
      </div>
      <div class="socials">
        <a href="https://github.com/Swadah2025" target="_blank" rel="noopener">🐙</a>
        <a href="#contact">✉️</a>
        <a href="#" data-toast="LinkedIn coming soon!">💼</a>
        <a href="#" data-toast="X / Twitter coming soon!">🐦</a>
      </div>
    </div>
    <div class="avatar-wrap reveal right">
      <div class="avatar-card" id="avatarCard">
        <div class="ring"></div>
        <div class="inner gradient-text">AS</div>
        <div class="orbit-icon" style="--d:0s">⚛️</div>
        <div class="orbit-icon" style="--d:-2.3s">🟢</div>
        <div class="orbit-icon" style="--d:-4.6s">📱</div>
        <div class="orbit-icon" style="--d:-7s">🐳</div>
        <div class="orbit-icon" style="--d:-9.3s">🐘</div>
        <div class="orbit-icon" style="--d:-11.6s">🖥️</div>
      </div>
    </div>
  </div>
</section>

<!-- ============ ABOUT ============ -->
<section id="about">
  <div class="container">
    <div class="section-title reveal"><small>&lt;about /&gt;</small><h2>Who is <span class="gradient-text">Ahmed?</span></h2><div class="line"></div></div>
    <div class="about-grid">
      <div class="terminal reveal left">
        <div class="bar"><i style="background:#ff5f56"></i><i style="background:#ffbd2e"></i><i style="background:#27c93f"></i></div>
<pre><span class="k">const</span> ahmed = {
  <span class="n">role</span>:     <span class="s">"Digital Full Stack Developer"</span>,
  <span class="n">location</span>: <span class="s">"🇲🇦 Morocco"</span>,
  <span class="n">frontend</span>: [<span class="s">"React"</span>, <span class="s">"Next.js"</span>, <span class="s">"TypeScript"</span>],
  <span class="n">backend</span>:  [<span class="s">"Node"</span>, <span class="s">"Laravel"</span>, <span class="s">"FastAPI"</span>],
  <span class="n">mobile</span>:   [<span class="s">"React Native"</span>, <span class="s">"Flutter"</span>],
  <span class="n">desktop</span>:  [<span class="s">"Electron"</span>, <span class="s">"Tauri"</span>],
  <span class="n">devops</span>:   [<span class="s">"Docker"</span>, <span class="s">"Linux"</span>, <span class="s">"CI/CD"</span>],
  <span class="n">learning</span>: [<span class="s">"Kubernetes"</span>, <span class="s">"System Design"</span>],
  <span class="n">motto</span>:    <span class="s">"Simple &gt; Complex. Ship, measure, improve."</span>,
  <span class="n">funFact</span>:  <span class="s">"I debug with console.log 😄"</span>
};
<span class="c">// status: always shipping 🚀</span></pre>
      </div>
      <div class="about-text reveal right">
        <p>I'm a passionate full stack developer who loves building complete products from the first sketch to the final deployment. I work with modern tools to ship apps that are fast, accessible and a joy to use.</p>
        <p>Whether it's a SaaS dashboard, a cross-platform mobile app or a desktop tool, I focus on clean architecture, performance and delightful details.</p>
        <div class="chips">
          <span class="chip">⚡ Performance</span><span class="chip">🎨 UI / UX</span><span class="chip">🧱 Clean Architecture</span>
          <span class="chip">🔐 Security</span><span class="chip">🤖 AI Integrations</span><span class="chip">🌍 Open Source</span>
        </div>
      </div>
    </div>

    <div class="stats-grid">
      <div class="card stat reveal"><div class="ico">⏳</div><div class="num gradient-text" data-count="4">0</div><div class="lbl">Years of Experience</div></div>
      <div class="card stat reveal"><div class="ico">📦</div><div class="num gradient-text" data-count="35" data-suffix="+">0</div><div class="lbl">Projects Delivered</div></div>
      <div class="card stat reveal"><div class="ico">☕</div><div class="num gradient-text" data-count="1280" data-suffix="+">0</div><div class="lbl">Cups of Coffee</div></div>
      <div class="card stat reveal"><div class="ico">🐙</div><div class="num gradient-text" id="liveRepos" data-count="12">0</div><div class="lbl">GitHub Repos <span class="live-tag" id="liveTag">● demo</span></div></div>
      <div class="card stat reveal"><div class="ico">👥</div><div class="num gradient-text" id="liveFollowers" data-count="25">0</div><div class="lbl">GitHub Followers</div></div>
      <div class="card stat reveal"><div class="ico">😊</div><div class="num gradient-text" data-count="100" data-suffix="%">0</div><div class="lbl">Client Satisfaction</div></div>
    </div>
  </div>
</section>

<!-- ============ SKILLS ============ -->
<section id="skills">
  <div class="container">
    <div class="section-title reveal"><small>&lt;skills /&gt;</small><h2>My <span class="gradient-text">Tech Arsenal</span></h2><div class="line"></div></div>
    <div class="tabs reveal">
      <button class="tab active" data-filter="all">All</button>
      <button class="tab" data-filter="frontend">Frontend</button>
      <button class="tab" data-filter="backend">Backend</button>
      <button class="tab" data-filter="mobile">Mobile</button>
      <button class="tab" data-filter="devops">DevOps</button>
    </div>
    <div class="skills-grid" id="skillsGrid"></div>
    <div class="marquee reveal"><div class="marquee-track" id="marquee"></div></div>
  </div>
</section>

<!-- ============ SERVICES ============ -->
<section id="services">
  <div class="container">
    <div class="section-title reveal"><small>&lt;services /&gt;</small><h2>What I <span class="gradient-text">Build</span></h2><div class="line"></div></div>
    <div class="services-grid" id="servicesGrid"></div>
  </div>
</section>

<!-- ============ EXPERIENCE ============ -->
<section id="experience">
  <div class="container">
    <div class="section-title reveal"><small>&lt;journey /&gt;</small><h2>My <span class="gradient-text">Journey</span></h2><div class="line"></div></div>
    <div class="timeline" id="timeline"></div>
  </div>
</section>

<!-- ============ PROJECTS ============ -->
<section id="projects">
  <div class="container">
    <div class="section-title reveal"><small>&lt;projects /&gt;</small><h2>Featured <span class="gradient-text">Projects</span></h2><div class="line"></div></div>
    <div class="tabs reveal" id="projTabs">
      <button class="tab active" data-filter="all">All</button>
      <button class="tab" data-filter="web">Web</button>
      <button class="tab" data-filter="mobile">Mobile</button>
      <button class="tab" data-filter="desktop">Desktop</button>
    </div>
    <div class="projects-grid" id="projectsGrid"></div>
  </div>
</section>

<!-- ============ ANALYTICS ============ -->
<section id="analytics">
  <div class="container">
    <div class="section-title reveal"><small>&lt;statistics /&gt;</small><h2>Coding <span class="gradient-text">Analytics</span></h2><div class="line"></div></div>
    <div class="analytics-grid">
      <div class="card reveal left">
        <h3>📅 Contribution Activity</h3>
        <div class="heatmap" id="heatmap"></div>
      </div>
      <div class="card reveal right">
        <h3>🧬 Language Usage</h3>
        <div class="donut-wrap">
          <canvas id="donut" width="240" height="240"></canvas>
          <div class="legend" id="legend"></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ============ TESTIMONIALS ============ -->
<section id="reviews">
  <div class="container">
    <div class="section-title reveal"><small>&lt;reviews /&gt;</small><h2>Kind <span class="gradient-text">Words</span></h2><div class="line"></div></div>
    <div class="slider card reveal" id="slider"></div>
    <div class="dots" id="dots"></div>
  </div>
</section>

<!-- ============ CONTACT ============ -->
<section id="contact">
  <div class="container">
    <div class="section-title reveal"><small>&lt;contact /&gt;</small><h2>Let's <span class="gradient-text">Work Together</span></h2><div class="line"></div></div>
    <div class="contact-grid">
      <div class="reveal left">
        <div class="info-item"><div class="ic">📍</div><div><small>Location</small><b>Morocco 🇲🇦</b></div></div>
        <div class="info-item"><div class="ic">✉️</div><div><small>Email (click to copy)</small><b id="emailCopy" style="cursor:none">you@example.com</b></div></div>
        <div class="info-item"><div class="ic">🐙</div><div><small>GitHub</small><b>@Swadah2025</b></div></div>
        <div class="info-item"><div class="ic">🕒</div><div><small>Local time</small><b id="clock">--:--:--</b></div></div>
      </div>
      <form class="card reveal right" id="form" novalidate>
        <div class="field"><input type="text" id="fName" placeholder="Your name" /></div>
        <div class="field"><input type="email" id="fEmail" placeholder="Your email" /></div>
        <div class="field"><textarea id="fMsg" rows="5" placeholder="Tell me about your project..."></textarea></div>
        <button class="btn" type="submit">📨 Send Message</button>
      </form>
    </div>
  </div>
</section>

<footer>
  <p>Made with 💖, ☕ and way too much <span class="gradient-text">console.log</span> by Ahmed SAIH</p>
  <p style="font-size:12px;margin-top:8px">Tip: press <b>Ctrl + K</b> for the command palette or try the Konami code 😉</p>
</footer>

<button id="toTop">⬆</button>

<!-- ============ MODALS ============ -->
<div class="modal-overlay" id="welcome">
  <div class="modal">
    <button class="icon-btn close" data-close>✕</button>
    <div class="emoji">👋</div>
    <h3 class="gradient-text">Welcome, traveler!</h3>
    <p>You just landed on Ahmed's digital universe. Scroll down for animations, live stats and cool projects. Enjoy the ride!</p>
    <button class="btn" data-close id="welcomeGo">Let's go 🚀</button>
  </div>
</div>
<div class="modal-overlay" id="projectModal">
  <div class="modal">
    <button class="icon-btn close" data-close>✕</button>
    <div class="emoji" id="pmEmoji"></div>
    <h3 id="pmTitle"></h3>
    <p id="pmDesc"></p>
    <div id="pmTags"></div>
    <br /><a href="https://github.com/Swadah2025" target="_blank" rel="noopener" class="btn">🐙 View on GitHub</a>
  </div>
</div>
<div class="modal-overlay" id="palette">
  <div class="modal">
    <input id="palInput" placeholder="Type a command... (Esc to close)" />
    <ul id="palList"></ul>
  </div>
</div>

<script>
/* =============================================================
   DATA  (edit this part to personalise everything)
   ============================================================= */
const USERNAME = 'Swadah2025';
const ROLES = [
  '🚀 Full Stack Developer',
  '⚛️ React • Next.js • React Native',
  '🔥 Node.js • Laravel • FastAPI',
  '🧠 Turning ideas into products',
  '✨ Clean code. Fast apps. Great UX.'
];
const SKILLS = [
  { n: 'React / Next.js', v: 94, c: 'frontend', i: '⚛️' },
  { n: 'TypeScript',      v: 90, c: 'frontend', i: '🔷' },
  { n: 'Tailwind / CSS',  v: 92, c: 'frontend', i: '🎨' },
  { n: 'Node.js / Express', v: 91, c: 'backend', i: '🟢' },
  { n: 'Laravel / PHP',   v: 88, c: 'backend',  i: '🐘' },
  { n: 'FastAPI / Python', v: 82, c: 'backend', i: '🐍' },
  { n: 'SQL / MongoDB',   v: 87, c: 'backend',  i: '🗄️' },
  { n: 'React Native',    v: 89, c: 'mobile',   i: '📱' },
  { n: 'Flutter',         v: 76, c: 'mobile',   i: '🦋' },
  { n: 'Docker / CI-CD',  v: 85, c: 'devops',   i: '🐳' },
  { n: 'Linux / Nginx',   v: 83, c: 'devops',   i: '🐧' },
  { n: 'Kubernetes',      v: 60, c: 'devops',   i: '☸️' }
];
const SERVICES = [
  { i: '🌐', t: 'Web Applications', d: 'Fast, SEO-friendly and scalable web apps with React, Next.js and modern backends.' },
  { i: '📱', t: 'Mobile Apps', d: 'Smooth cross-platform iOS and Android apps using React Native, Expo or Flutter.' },
  { i: '🖥️', t: 'Desktop Software', d: 'Powerful desktop tools with Electron and Tauri that feel truly native.' },
  { i: '🔌', t: 'APIs & Backends', d: 'Secure REST and GraphQL APIs, auth, payments, real-time and databases.' },
  { i: '🐳', t: 'DevOps & Deploy', d: 'Docker, CI/CD pipelines and cloud deployment so shipping is painless.' },
  { i: '🤖', t: 'AI Integrations', d: 'Add chatbots, automation and smart features to your product with modern AI APIs.' }
];
const JOURNEY = [
  { d: '2025 - Now', t: 'Freelance Full Stack Developer', p: 'Building web, mobile and desktop products for clients around the world.' },
  { d: '2024', t: 'Mobile & Desktop Expansion', p: 'Shipped React Native and Electron apps, deepened knowledge in DevOps.' },
  { d: '2023', t: 'Backend Mastery', p: 'Built APIs with Node.js, Laravel and FastAPI, learned Docker and CI/CD.' },
  { d: '2022', t: 'Started the Coding Adventure', p: 'Fell in love with the web, HTML, CSS and JavaScript. No way back!' }
];
/* Replace with your real projects */
const PROJECTS = [
  { t: 'ShopWave', c: 'web', e: '🛒', d: 'Full e-commerce platform with cart, payments and an admin dashboard.', tags: ['Next.js', 'Stripe', 'Prisma'], g: ['#FF6B8B', '#6A67CE'] },
  { t: 'FitTrack', c: 'mobile', e: '🏋️', d: 'Workout and nutrition tracker with charts, streaks and reminders.', tags: ['React Native', 'Expo', 'Firebase'], g: ['#61DAFB', '#4ECDC4'] },
  { t: 'DeskNotes', c: 'desktop', e: '📝', d: 'Lightning-fast markdown notes app with offline sync.', tags: ['Electron', 'React', 'SQLite'], g: ['#FFD166', '#FF6B8B'] },
  { t: 'ChatPulse', c: 'web', e: '💬', d: 'Real-time chat with rooms, typing indicators and file sharing.', tags: ['Node.js', 'Socket.io', 'Redis'], g: ['#6A67CE', '#61DAFB'] },
  { t: 'TaskFlow API', c: 'web', e: '⚙️', d: 'Scalable REST API for team task management with JWT auth.', tags: ['Laravel', 'MySQL', 'Docker'], g: ['#4ECDC4', '#6A67CE'] },
  { t: 'PocketBank', c: 'mobile', e: '💳', d: 'Personal finance app with budgets, insights and secure login.', tags: ['Flutter', 'FastAPI', 'Postgres'], g: ['#FF6B8B', '#FFD166'] }
];
const LANGS = [
  { n: 'JavaScript', v: 32, c: '#FFD166' },
  { n: 'TypeScript', v: 26, c: '#61DAFB' },
  { n: 'PHP', v: 14, c: '#6A67CE' },
  { n: 'Python', v: 12, c: '#4ECDC4' },
  { n: 'Dart', v: 8, c: '#FF6B8B' },
  { n: 'Other', v: 8, c: '#9aa0c3' }
];
const REVIEWS = [
  { q: 'Ahmed delivered our app ahead of schedule and the quality was outstanding. Highly recommended!', w: '— Happy Client, Startup Founder' },
  { q: 'Super clean code, great communication and an eye for design. A true full stack professional.', w: '— Product Manager' },
  { q: 'He turned a messy idea into a beautiful, fast product. We will definitely work together again.', w: '— Agency Owner' }
];
const COMMANDS = [
  { t: '🏠 Go to Home', f: () => go('#home') },
  { t: '👤 Go to About', f: () => go('#about') },
  { t: '🛠️ Go to Skills', f: () => go('#skills') },
  { t: '🚀 Go to Projects', f: () => go('#projects') },
  { t: '📊 Go to Statistics', f: () => go('#analytics') },
  { t: '📨 Go to Contact', f: () => go('#contact') },
  { t: '🌗 Toggle theme', f: () => toggleTheme() },
  { t: '🎉 Launch confetti', f: () => confetti(160) },
  { t: '🐙 Open GitHub', f: () => window.open('https://github.com/' + USERNAME, '_blank') }
];

/* =============================================================
   HELPERS
   ============================================================= */
const $ = (s, p = document) => p.querySelector(s);
const $$ = (s, p = document) => [...p.querySelectorAll(s)];
const go = sel => { $(sel).scrollIntoView({ behavior: 'smooth' }); };

function toast(msg, type = '') {
  const t = document.createElement('div');
  t.className = 'toast ' + type;
  t.innerHTML = msg;
  $('#toasts').appendChild(t);
  setTimeout(() => t.remove(), 4600);
}
function openModal(id) { $(id).classList.add('open'); }
function closeModals() { $$('.modal-overlay').forEach(m => m.classList.remove('open')); }

/* =============================================================
   PRELOADER
   ============================================================= */
(function preload() {
  const msgs = ['Booting universe...', 'Compiling awesomeness...', 'Brewing coffee...', 'Polishing pixels...', 'Almost there...'];
  let p = 0;
  const iv = setInterval(() => {
    p += Math.random() * 14 + 4;
    if (p >= 100) { p = 100; clearInterval(iv); finish(); }
    $('#loaderBar').style.width = p + '%';
    $('#loaderText').textContent = msgs[Math.min(msgs.length - 1, Math.floor(p / 21))];
  }, 160);
  function finish() {
    setTimeout(() => {
      $('#preloader').classList.add('hide');
      setTimeout(() => confetti(90), 500);
      setTimeout(() => openModal('#welcome'), 1400);
      setTimeout(() => toast('👀 Psst... try pressing <b>Ctrl + K</b>', 'warn'), 6000);
      setTimeout(() => toast('🎯 Scroll down, there is a lot to see!', 'ok'), 11000);
    }, 400);
  }
})();

/* =============================================================
   CUSTOM CURSOR + TRAIL
   ============================================================= */
(function cursor() {
  const dot = $('#cDot'), ring = $('#cRing');
  let rx = 0, ry = 0, mx = 0, my = 0, last = 0;
  const colors = ['#FF6B8B', '#6A67CE', '#61DAFB', '#4ECDC4', '#FFD166'];
  window.addEventListener('mousemove', e => {
    mx = e.clientX; my = e.clientY;
    dot.style.left = mx + 'px'; dot.style.top = my + 'px';
    const now = performance.now();
    if (now - last > 40) {
      last = now;
      const t = document.createElement('div');
      t.className = 'trail';
      t.style.left = mx + 'px'; t.style.top = my + 'px';
      t.style.background = colors[Math.floor(Math.random() * colors.length)];
      document.body.appendChild(t);
      setTimeout(() => t.remove(), 700);
    }
  });
  (function loop() {
    rx += (mx - rx) * 0.15; ry += (my - ry) * 0.15;
    ring.style.left = rx + 'px'; ring.style.top = ry + 'px';
    requestAnimationFrame(loop);
  })();
  document.addEventListener('mouseover', e => {
    if (e.target.closest('a, button, .card, .chip, .tab')) ring.classList.add('active');
    else ring.classList.remove('active');
  });
  window.addEventListener('click', e => { if (!e.target.closest('input,textarea')) sparkBurst(e.clientX, e.clientY); });
})();

/* =============================================================
   PARTICLE NETWORK BACKGROUND
   ============================================================= */
(function particles() {
  const cv = $('#bg-canvas'), ctx = cv.getContext('2d');
  let w, h, pts = [];
  const mouse = { x: -999, y: -999 };
  const cols = ['#FF6B8B', '#6A67CE', '#61DAFB', '#4ECDC4'];
  function resize() {
    w = cv.width = innerWidth; h = cv.height = innerHeight;
    pts = Array.from({ length: Math.min(110, Math.floor(w / 12)) }, () => ({
      x: Math.random() * w, y: Math.random() * h,
      vx: (Math.random() - 0.5) * 0.6, vy: (Math.random() - 0.5) * 0.6,
      r: Math.random() * 2 + 1, c: cols[Math.floor(Math.random() * cols.length)]
    }));
  }
  resize(); addEventListener('resize', resize);
  addEventListener('mousemove', e => { mouse.x = e.clientX; mouse.y = e.clientY; });
  (function draw() {
    ctx.clearRect(0, 0, w, h);
    pts.forEach((p, i) => {
      p.x += p.vx; p.y += p.vy;
      if (p.x < 0 || p.x > w) p.vx *= -1;
      if (p.y < 0 || p.y > h) p.vy *= -1;
      const dx = mouse.x - p.x, dy = mouse.y - p.y, d = Math.hypot(dx, dy);
      if (d < 140) { p.x -= dx * 0.012; p.y -= dy * 0.012; }
      ctx.beginPath(); ctx.arc(p.x, p.y, p.r, 0, 7); ctx.fillStyle = p.c; ctx.fill();
      for (let j = i + 1; j < pts.length; j++) {
        const q = pts[j], dd = Math.hypot(p.x - q.x, p.y - q.y);
        if (dd < 120) {
          ctx.strokeStyle = `rgba(97,218,251,${0.18 * (1 - dd / 120)})`;
          ctx.beginPath(); ctx.moveTo(p.x, p.y); ctx.lineTo(q.x, q.y); ctx.stroke();
        }
      }
      if (d < 160) {
        ctx.strokeStyle = `rgba(255,107,139,${0.4 * (1 - d / 160)})`;
        ctx.beginPath(); ctx.moveTo(p.x, p.y); ctx.lineTo(mouse.x, mouse.y); ctx.stroke();
      }
    });
    requestAnimationFrame(draw);
  })();
})();

/* =============================================================
   CONFETTI + SPARKS
   ============================================================= */
function confetti(n = 120) {
  const cols = ['#FF6B8B', '#6A67CE', '#61DAFB', '#4ECDC4', '#FFD166', '#ffffff'];
  for (let i = 0; i < n; i++) {
    const c = document.createElement('div');
    c.className = 'confetti';
    c.style.left = Math.random() * 100 + 'vw';
    c.style.top = '-20px';
    c.style.background = cols[Math.floor(Math.random() * cols.length)];
    c.style.setProperty('--tx', (Math.random() - 0.5) * 300 + 'px');
    c.style.setProperty('--rot', Math.random() * 900 + 'deg');
    c.style.animationDuration = 1.8 + Math.random() * 1.8 + 's';
    c.style.borderRadius = Math.random() > 0.5 ? '50%' : '2px';
    document.body.appendChild(c);
    setTimeout(() => c.remove(), 4000);
  }
}
function sparkBurst(x, y) {
  const cols = ['#FF6B8B', '#61DAFB', '#FFD166', '#4ECDC4'];
  for (let i = 0; i < 12; i++) {
    const s = document.createElement('div');
    s.className = 'confetti';
    s.style.cssText = `left:${x}px;top:${y}px;width:7px;height:7px;border-radius:50%;background:${cols[i % 4]};animation-duration:.9s`;
    s.style.setProperty('--tx', (Math.random() - 0.5) * 160 + 'px');
    s.style.setProperty('--rot', '0deg');
    s.style.animationName = 'none';
    document.body.appendChild(s);
    const ang = (Math.PI * 2 * i) / 12, dist = 40 + Math.random() * 50;
    s.animate([
      { transform: 'translate(0,0) scale(1)', opacity: 1 },
      { transform: `translate(${Math.cos(ang) * dist}px,${Math.sin(ang) * dist}px) scale(0)`, opacity: 0 }
    ], { duration: 700, easing: 'ease-out' });
    setTimeout(() => s.remove(), 720);
  }
}

/* =============================================================
   TYPING EFFECT
   ============================================================= */
(function typing() {
  const el = $('#typed');
  let r = 0, c = 0, del = false;
  (function tick() {
    const txt = ROLES[r];
    el.textContent = txt.slice(0, c);
    if (!del && c < txt.length) c++;
    else if (!del) { del = true; return setTimeout(tick, 1500); }
    else if (c > 0) c--;
    else { del = false; r = (r + 1) % ROLES.length; }
    setTimeout(tick, del ? 28 : 65);
  })();
})();

/* =============================================================
   NAVBAR, PROGRESS, ACTIVE LINK, THEME, MENU
   ============================================================= */
const sections = $$('section');
addEventListener('scroll', () => {
  const sc = scrollY, max = document.body.scrollHeight - innerHeight;
  $('#progress').style.width = (sc / max) * 100 + '%';
  $('#nav').classList.toggle('scrolled', sc > 50);
  $('#toTop').classList.toggle('show', sc > 500);
  let cur = 'home';
  sections.forEach(s => { if (sc >= s.offsetTop - 220) cur = s.id; });
  $$('.nav-links a').forEach(a => a.classList.toggle('active', a.getAttribute('href') === '#' + cur));
});
$('#toTop').onclick = () => scrollTo({ top: 0, behavior: 'smooth' });
$('#burger').onclick = () => $('#navLinks').classList.toggle('open');
$$('.nav-links a').forEach(a => a.addEventListener('click', () => $('#navLinks').classList.remove('open')));
function toggleTheme() {
  const html = document.documentElement;
  const light = html.dataset.theme === 'dark';
  html.dataset.theme = light ? 'light' : 'dark';
  $('#themeBtn').textContent = light ? '☀️' : '🌙';
  toast(light ? '☀️ Light mode on' : '🌙 Dark mode on', 'ok');
}
$('#themeBtn').onclick = toggleTheme;

/* =============================================================
   RENDER DYNAMIC SECTIONS
   ============================================================= */
function renderSkills() {
  $('#skillsGrid').innerHTML = SKILLS.map(s => `
    <div class="card skill reveal" data-cat="${s.c}">
      <div class="top"><span>${s.i} ${s.n}</span><span class="gradient-text">${s.v}%</span></div>
      <div class="bar-bg"><div class="bar-fill" data-w="${s.v}"></div></div>
    </div>`).join('');
  const names = ['React', 'Next.js', 'TypeScript', 'Node.js', 'Laravel', 'FastAPI', 'React Native', 'Flutter', 'Electron', 'Tauri', 'Docker', 'PostgreSQL', 'MongoDB', 'Tailwind', 'Linux'];
  const html = names.map(n => `<span>✦ ${n}</span>`).join('');
  $('#marquee').innerHTML = html + html;
}
function renderServices() {
  $('#servicesGrid').innerHTML = SERVICES.map(s => `
    <div class="card service reveal"><div class="big">${s.i}</div><h3>${s.t}</h3><p>${s.d}</p></div>`).join('');
}
function renderTimeline() {
  $('#timeline').innerHTML = JOURNEY.map((j, i) => `
    <div class="t-item reveal ${i % 2 ? 'right' : 'left'}"><div class="card"><div class="date">${j.d}</div><h3>${j.t}</h3><p>${j.p}</p></div></div>`).join('');
}
function renderProjects() {
  $('#projectsGrid').innerHTML = PROJECTS.map((p, i) => `
    <div class="card project reveal" data-cat="${p.c}" data-i="${i}">
      <div class="thumb" style="background-image:linear-gradient(135deg,${p.g[0]},${p.g[1]},${p.g[0]})">${p.e}</div>
      <div class="body"><h3>${p.t}</h3><p>${p.d}</p>${p.tags.map(t => `<span class="tag">${t}</span>`).join('')}</div>
    </div>`).join('');
  $$('.project').forEach(card => card.addEventListener('click', () => {
    const p = PROJECTS[card.dataset.i];
    $('#pmEmoji').textContent = p.e;
    $('#pmTitle').textContent = p.t;
    $('#pmDesc').textContent = p.d;
    $('#pmTags').innerHTML = p.tags.map(t => `<span class="tag">${t}</span>`).join('');
    openModal('#projectModal');
    confetti(40);
  }));
}
function renderHeatmap() {
  const hm = $('#heatmap');
  const cols = ['rgba(255,255,255,0.06)', '#2d3a6b', '#6A67CE', '#61DAFB', '#4ECDC4'];
  let html = '';
  for (let i = 0; i < 7 * 26; i++) {
    const r = Math.random();
    const lvl = r < 0.3 ? 0 : r < 0.55 ? 1 : r < 0.75 ? 2 : r < 0.9 ? 3 : 4;
    html += `<i style="background:${cols[lvl]};animation-delay:${(i * 8) % 1500}ms" title="${lvl * 3} contributions"></i>`;
  }
  hm.innerHTML = html;
  hm.style.gridTemplateColumns = 'repeat(26, 1fr)';
}
function renderDonut() {
  const cv = $('#donut'), ctx = cv.getContext('2d');
  const total = LANGS.reduce((a, b) => a + b.v, 0);
  let progress = 0;
  function draw() {
    ctx.clearRect(0, 0, 240, 240);
    let start = -Math.PI / 2;
    LANGS.forEach(l => {
      const ang = (l.v / total) * Math.PI * 2 * progress;
      ctx.beginPath(); ctx.arc(120, 120, 95, start, start + ang);
      ctx.strokeStyle = l.c; ctx.lineWidth = 32; ctx.stroke();
      start += ang;
    });
    ctx.fillStyle = getComputedStyle(document.body).color;
    ctx.font = '700 34px Poppins'; ctx.textAlign = 'center';
    ctx.fillText(Math.round(progress * 100) + '%', 120, 130);
    if (progress < 1) { progress += 0.02; requestAnimationFrame(draw); }
  }
  let started = false;
  new IntersectionObserver((en, ob) => {
    if (en[0].isIntersecting && !started) { started = true; draw(); ob.disconnect(); }
  }).observe(cv);
  $('#legend').innerHTML = LANGS.map(l => `<span><i style="background:${l.c}"></i>${l.n} ${l.v}%</span>`).join('');
}
function renderSlider() {
  $('#slider').innerHTML = REVIEWS.map((r, i) => `
    <div class="slide ${i === 0 ? 'active' : ''}"><div class="quote">"${r.q}"</div><div class="who">${r.w}</div></div>`).join('');
  $('#dots').innerHTML = REVIEWS.map((_, i) => `<span class="${i === 0 ? 'active' : ''}" data-i="${i}"></span>`).join('');
  let cur = 0;
  function show(n) {
    cur = n;
    $$('.slide').forEach((s, i) => s.classList.toggle('active', i === n));
    $$('#dots span').forEach((s, i) => s.classList.toggle('active', i === n));
  }
  $$('#dots span').forEach(d => d.onclick = () => show(+d.dataset.i));
  setInterval(() => show((cur + 1) % REVIEWS.length), 5500);
}
renderSkills(); renderServices(); renderTimeline();
renderProjects(); renderHeatmap(); renderDonut(); renderSlider();

/* =============================================================
   FILTERS
   ============================================================= */
function setupFilter(tabSel, itemSel) {
  $$(tabSel + ' .tab').forEach(tab => tab.addEventListener('click', () => {
    $$(tabSel + ' .tab').forEach(t => t.classList.remove('active'));
    tab.classList.add('active');
    const f = tab.dataset.filter;
    $$(itemSel).forEach(it => it.classList.toggle('hidden', f !== 'all' && it.dataset.cat !== f));
  }));
}
setupFilter('#skills', '.skill');
setupFilter('#projTabs', '.project');
$('#skills .tabs').addEventListener('click', () => setTimeout(animateBars, 50));

/* =============================================================
   SCROLL REVEAL + COUNTERS + BARS
   ============================================================= */
function animateBars() { $$('.bar-fill').forEach(b => { b.style.width = '0'; setTimeout(() => b.style.width = b.dataset.w + '%', 40); }); }
function countUp(el) {
  const target = +el.dataset.count, suffix = el.dataset.suffix || '';
  let cur = 0; const step = Math.max(1, target / 90);
  (function tick() {
    cur = Math.min(target, cur + step);
    el.textContent = Math.floor(cur).toLocaleString() + suffix;
    if (cur < target) requestAnimationFrame(tick);
  })();
}
const io = new IntersectionObserver(entries => {
  entries.forEach(e => {
    if (!e.isIntersecting) return;
    e.target.classList.add('show');
    $$('.bar-fill', e.target).forEach(b => b.style.width = b.dataset.w + '%');
    $$('[data-count]', e.target).forEach(countUp);
    if (e.target.classList.contains('stat')) countUp($('.num', e.target));
    io.unobserve(e.target);
  });
}, { threshold: 0.18 });
$$('.reveal').forEach(r => io.observe(r));

/* =============================================================
   CARD SPOTLIGHT + AVATAR 3D TILT
   ============================================================= */
document.addEventListener('mousemove', e => {
  const card = e.target.closest('.card');
  if (card) {
    const r = card.getBoundingClientRect();
    card.style.setProperty('--mx', e.clientX - r.left + 'px');
    card.style.setProperty('--my', e.clientY - r.top + 'px');
  }
});
(function tilt() {
  const av = $('#avatarCard');
  document.addEventListener('mousemove', e => {
    const x = (e.clientX / innerWidth - 0.5) * 30;
    const y = (e.clientY / innerHeight - 0.5) * -30;
    av.style.transform = `rotateY(${x}deg) rotateX(${y}deg)`;
  });
})();

/* =============================================================
   BUTTON RIPPLE + MISC CLICKS
   ============================================================= */
$$('.btn').forEach(b => b.addEventListener('click', e => {
  const r = document.createElement('span');
  const rect = b.getBoundingClientRect();
  const size = Math.max(rect.width, rect.height);
  r.className = 'ripple';
  r.style.cssText = `width:${size}px;height:${size}px;left:${e.clientX - rect.left - size / 2}px;top:${e.clientY - rect.top - size / 2}px`;
  b.appendChild(r); setTimeout(() => r.remove(), 700);
}));
$('#partyBtn').onclick = () => { confetti(200); toast('🎉 Party time! You found the surprise button.', 'ok'); };
$$('[data-toast]').forEach(a => a.addEventListener('click', e => { e.preventDefault(); toast('🚧 ' + a.dataset.toast, 'warn'); }));
$$('[data-close]').forEach(b => b.addEventListener('click', closeModals));
$$('.modal-overlay').forEach(o => o.addEventListener('click', e => { if (e.target === o) closeModals(); }));
$('#welcomeGo').addEventListener('click', () => confetti(80));
$('#emailCopy').addEventListener('click', () => {
  navigator.clipboard?.writeText($('#emailCopy').textContent);
  toast('📋 Email copied to clipboard!', 'ok');
});

/* =============================================================
   CONTACT FORM
   ============================================================= */
$('#form').addEventListener('submit', e => {
  e.preventDefault();
  let ok = true;
  [['#fName', v => v.trim().length > 1], ['#fEmail', v => /^\S+@\S+\.\S+$/.test(v)], ['#fMsg', v => v.trim().length > 9]].forEach(([id, test]) => {
    const input = $(id), field = input.parentElement;
    const valid = test(input.value);
    field.classList.remove('error'); void field.offsetWidth;
    if (!valid) { field.classList.add('error'); ok = false; }
  });
  if (!ok) return toast('⚠️ Please fill all fields correctly.', 'warn');
  confetti(150);
  toast('✅ Message sent! (demo) Connect a backend or Formspree to make it real.', 'ok');
  e.target.reset();
});

/* =============================================================
   LIVE CLOCK
   ============================================================= */
setInterval(() => {
  $('#clock').textContent = new Date().toLocaleTimeString('en-GB', { timeZone: 'Africa/Casablanca' });
}, 1000);

/* =============================================================
   LIVE GITHUB STATS (falls back to demo numbers)
   ============================================================= */
fetch('https://api.github.com/users/' + USERNAME)
  .then(r => r.ok ? r.json() : Promise.reject())
  .then(d => {
    $('#liveRepos').dataset.count = d.public_repos;
    $('#liveFollowers').dataset.count = d.followers;
    $('#liveTag').textContent = '● live';
    toast('📡 Live GitHub stats loaded!', 'ok');
  })
  .catch(() => { /* keep demo numbers */ });

/* =============================================================
   COMMAND PALETTE (Ctrl+K)
   ============================================================= */
let palSel = 0;
function renderPalette() {
  const q = $('#palInput').value.toLowerCase();
  const list = COMMANDS.filter(c => c.t.toLowerCase().includes(q));
  palSel = Math.min(palSel, Math.max(0, list.length - 1));
  $('#palList').innerHTML = list.map((c, i) => `<li class="${i === palSel ? 'sel' : ''}" data-i="${COMMANDS.indexOf(c)}">${c.t}</li>`).join('');
  $$('#palList li').forEach(li => li.onclick = () => { closeModals(); COMMANDS[li.dataset.i].f(); });
  return list;
}
function openPalette() { openModal('#palette'); $('#palInput').value = ''; palSel = 0; renderPalette(); setTimeout(() => $('#palInput').focus(), 100); }
$('#paletteBtn').onclick = openPalette;
$('#palInput').addEventListener('input', renderPalette);
$('#palInput').addEventListener('keydown', e => {
  const list = renderPalette();
  if (e.key === 'ArrowDown') { palSel = (palSel + 1) % list.length; renderPalette(); }
  if (e.key === 'ArrowUp') { palSel = (palSel - 1 + list.length) % list.length; renderPalette(); }
  if (e.key === 'Enter' && list[palSel]) { closeModals(); list[palSel].f(); }
});

/* =============================================================
   KEYBOARD: shortcuts + Konami code
   ============================================================= */
const konami = ['ArrowUp','ArrowUp','ArrowDown','ArrowDown','ArrowLeft','ArrowRight','ArrowLeft','ArrowRight','b','a'];
let kPos = 0;
addEventListener('keydown', e => {
  if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'k') { e.preventDefault(); openPalette(); }
  if (e.key === 'Escape') closeModals();
  kPos = e.key === konami[kPos] ? kPos + 1 : (e.key === konami[0] ? 1 : 0);
  if (kPos === konami.length) {
    kPos = 0;
    document.body.classList.add('shake-page');
    setTimeout(() => document.body.classList.remove('shake-page'), 700);
    confetti(300);
    toast('🕹️ <b>KONAMI UNLOCKED!</b> You are a true legend.', 'ok');
    document.documentElement.style.filter = 'hue-rotate(120deg)';
    setTimeout(() => document.documentElement.style.filter = '', 4000);
  }
});

/* =============================================================
   EXTRA: visitor greetings & tab title
   ============================================================= */
(function greeting() {
  const h = new Date().getHours();
  const g = h < 12 ? 'Good morning ☀️' : h < 18 ? 'Good afternoon 🌤️' : 'Good evening 🌙';
  setTimeout(() => toast(g + '! Thanks for visiting.', 'ok'), 3500);
})();
let origTitle = document.title;
document.addEventListener('visibilitychange', () => {
  document.title = document.hidden ? '👀 Come back! | Ahmed SAIH' : origTitle;
});
console.log('%c👋 Hey developer! Welcome to Ahmed\'s portfolio.', 'color:#FF6B8B;font-size:18px;font-weight:bold');
</script>
</body>
</html>
