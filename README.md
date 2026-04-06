<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Enfermería a Domicilio 24hrs – Cristian Vega Núñez</title>
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;600;700;800&family=Lato:wght@300;400;700&display=swap" rel="stylesheet">
<style>
  :root {
    --navy: #0d1b3e;
    --navy-mid: #1a2e5a;
    --red: #e02020;
    --red-dark: #b01515;
    --gold: #f5a623;
    --white: #ffffff;
    --off-white: #f7f8fc;
    --gray-light: #eef0f5;
    --gray: #8a94a6;
    --text: #1c2333;
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html { scroll-behavior: smooth; }
  body { font-family: 'Lato', sans-serif; color: var(--text); background: var(--white); overflow-x: hidden; }

  /* ── NAV ────────────────────────────────────────────── */
  nav {
    position: fixed; top: 0; width: 100%; z-index: 100;
    background: rgba(13,27,62,0.97); backdrop-filter: blur(8px);
    border-bottom: 2px solid var(--red);
  }
  .nav-inner {
    max-width: 1100px; margin: 0 auto;
    display: flex; align-items: center; justify-content: space-between;
    padding: 14px 24px;
  }
  .nav-brand {
    display: flex; align-items: center; gap: 12px;
  }
  .nav-cross {
    width: 34px; height: 34px; background: var(--red);
    border-radius: 4px; display: flex; align-items: center; justify-content: center;
    font-size: 20px; color: white; font-weight: 900; line-height: 1;
    flex-shrink: 0;
  }
  .nav-brand-text { color: white; }
  .nav-brand-text .name { font-family: 'Barlow Condensed', sans-serif; font-weight: 700; font-size: 18px; letter-spacing: 0.5px; }
  .nav-brand-text .tagline { font-size: 11px; color: rgba(255,255,255,0.55); letter-spacing: 1.5px; text-transform: uppercase; }
  .nav-cta {
    background: var(--red); color: white; border: none; cursor: pointer;
    padding: 10px 22px; border-radius: 4px; font-family: 'Barlow Condensed', sans-serif;
    font-weight: 700; font-size: 16px; letter-spacing: 0.5px; text-decoration: none;
    transition: background 0.2s; white-space: nowrap;
  }
  .nav-cta:hover { background: var(--red-dark); }

  /* ── HERO ────────────────────────────────────────────── */
  .hero {
    min-height: 100vh;
    background: var(--navy);
    background-image:
      radial-gradient(ellipse 80% 60% at 70% 40%, rgba(26,46,90,0.9) 0%, transparent 70%),
      linear-gradient(135deg, #0d1b3e 0%, #1a2e5a 50%, #0d1b3e 100%);
    display: flex; align-items: center;
    padding: 120px 24px 80px;
    position: relative; overflow: hidden;
  }
  .hero::before {
    content: '';
    position: absolute; top: 0; right: 0; bottom: 0; left: 0;
    background-image: repeating-linear-gradient(
      0deg, transparent, transparent 39px,
      rgba(255,255,255,0.02) 39px, rgba(255,255,255,0.02) 40px
    ),
    repeating-linear-gradient(
      90deg, transparent, transparent 39px,
      rgba(255,255,255,0.02) 39px, rgba(255,255,255,0.02) 40px
    );
    pointer-events: none;
  }
  .hero-stripe {
    position: absolute; top: 0; left: 0; width: 6px; height: 100%;
    background: linear-gradient(180deg, var(--red) 0%, var(--gold) 100%);
  }
  .hero-inner {
    max-width: 1100px; margin: 0 auto; width: 100%;
    display: grid; grid-template-columns: 1fr 1fr; gap: 60px; align-items: center;
  }
  .hero-badge {
    display: inline-flex; align-items: center; gap: 8px;
    background: rgba(224,32,32,0.15); border: 1px solid rgba(224,32,32,0.4);
    color: #ff6b6b; padding: 6px 14px; border-radius: 3px;
    font-size: 12px; font-weight: 700; letter-spacing: 2px; text-transform: uppercase;
    margin-bottom: 20px;
  }
  .pulse-dot {
    width: 8px; height: 8px; border-radius: 50%; background: #ff6b6b;
    animation: pulse 1.5s ease-in-out infinite;
  }
  @keyframes pulse { 0%,100% { opacity: 1; transform: scale(1); } 50% { opacity: 0.5; transform: scale(0.7); } }
  .hero h1 {
    font-family: 'Barlow Condensed', sans-serif;
    font-weight: 800; font-size: clamp(40px, 5vw, 64px);
    color: white; line-height: 1.0; letter-spacing: -1px;
    margin-bottom: 12px;
  }
  .hero h1 span { color: var(--red); }
  .hero-sub {
    font-family: 'Barlow Condensed', sans-serif;
    font-weight: 400; font-size: clamp(18px, 2.5vw, 26px);
    color: rgba(255,255,255,0.65); letter-spacing: 1px; text-transform: uppercase;
    margin-bottom: 24px;
  }
  .hero-desc {
    color: rgba(255,255,255,0.7); font-size: 16px; line-height: 1.7;
    margin-bottom: 36px; max-width: 480px;
  }
  .hero-actions { display: flex; gap: 14px; flex-wrap: wrap; }
  .btn-primary {
    background: var(--red); color: white; border: none; cursor: pointer;
    padding: 16px 32px; border-radius: 4px; font-family: 'Barlow Condensed', sans-serif;
    font-weight: 700; font-size: 18px; letter-spacing: 0.5px; text-decoration: none;
    display: inline-flex; align-items: center; gap: 8px;
    transition: background 0.2s, transform 0.1s;
  }
  .btn-primary:hover { background: var(--red-dark); transform: translateY(-1px); }
  .btn-secondary {
    background: transparent; color: white;
    border: 1.5px solid rgba(255,255,255,0.3); cursor: pointer;
    padding: 16px 32px; border-radius: 4px; font-family: 'Barlow Condensed', sans-serif;
    font-weight: 600; font-size: 18px; letter-spacing: 0.5px; text-decoration: none;
    display: inline-flex; align-items: center; gap: 8px;
    transition: border-color 0.2s, background 0.2s;
  }
  .btn-secondary:hover { border-color: white; background: rgba(255,255,255,0.07); }
  .hero-right { position: relative; }
  .hero-card {
    background: rgba(255,255,255,0.05); border: 1px solid rgba(255,255,255,0.1);
    border-radius: 8px; padding: 28px; backdrop-filter: blur(4px);
  }
  .hero-card-title {
    font-family: 'Barlow Condensed', sans-serif; font-weight: 700;
    font-size: 13px; letter-spacing: 2px; text-transform: uppercase;
    color: rgba(255,255,255,0.45); margin-bottom: 20px;
  }
  .service-list { list-style: none; display: flex; flex-direction: column; gap: 12px; }
  .service-list li {
    display: flex; align-items: center; gap: 12px;
    color: rgba(255,255,255,0.85); font-size: 15px;
  }
  .service-icon {
    width: 36px; height: 36px; border-radius: 6px;
    background: rgba(224,32,32,0.15); border: 1px solid rgba(224,32,32,0.25);
    display: flex; align-items: center; justify-content: center; flex-shrink: 0;
  }
  .service-icon svg { width: 18px; height: 18px; fill: #ff7070; }
  .hero-fonasa {
    margin-top: 20px; padding: 14px 18px;
    background: rgba(245,166,35,0.1); border: 1px solid rgba(245,166,35,0.3);
    border-radius: 6px; display: flex; align-items: center; gap: 10px;
  }
  .hero-fonasa-icon { font-size: 22px; }
  .hero-fonasa-text { font-size: 13px; color: var(--gold); font-weight: 700; letter-spacing: 0.5px; }
  .hero-fonasa-sub { font-size: 11px; color: rgba(245,166,35,0.65); }
  .stats-bar {
    position: absolute; bottom: -1px; left: 0; right: 0;
    background: var(--white);
  }
  .stats-inner {
    max-width: 1100px; margin: 0 auto;
    display: grid; grid-template-columns: repeat(4, 1fr);
    border-top: 3px solid var(--red);
  }
  .stat-item {
    padding: 24px 28px; border-right: 1px solid var(--gray-light);
    display: flex; flex-direction: column; gap: 4px;
  }
  .stat-item:last-child { border-right: none; }
  .stat-num {
    font-family: 'Barlow Condensed', sans-serif; font-weight: 800;
    font-size: 32px; color: var(--navy); letter-spacing: -1px;
  }
  .stat-num span { color: var(--red); }
  .stat-label { font-size: 13px; color: var(--gray); font-weight: 400; }

  /* ── SERVICES ────────────────────────────────────────────── */
  .section { padding: 90px 24px; }
  .section-alt { background: var(--off-white); }
  .section-inner { max-width: 1100px; margin: 0 auto; }
  .section-tag {
    font-size: 11px; font-weight: 700; letter-spacing: 2.5px; text-transform: uppercase;
    color: var(--red); margin-bottom: 10px;
  }
  .section-title {
    font-family: 'Barlow Condensed', sans-serif; font-weight: 800;
    font-size: clamp(30px, 4vw, 46px); color: var(--navy); line-height: 1.1;
    margin-bottom: 16px; letter-spacing: -0.5px;
  }
  .section-desc { font-size: 16px; color: var(--gray); line-height: 1.7; max-width: 600px; }
  .section-header { margin-bottom: 50px; }
  .services-grid {
    display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px;
  }
  .service-card {
    background: white; border: 1px solid var(--gray-light);
    border-radius: 8px; padding: 28px; position: relative; overflow: hidden;
    transition: box-shadow 0.2s, transform 0.2s;
  }
  .service-card:hover { box-shadow: 0 8px 32px rgba(13,27,62,0.1); transform: translateY(-2px); }
  .service-card::before {
    content: ''; position: absolute; top: 0; left: 0; right: 0; height: 3px;
    background: var(--red);
  }
  .service-card-icon {
    width: 48px; height: 48px; border-radius: 8px;
    background: #fff0f0; display: flex; align-items: center;
    justify-content: center; margin-bottom: 16px;
  }
  .service-card-icon svg { width: 24px; height: 24px; fill: var(--red); }
  .service-card h3 {
    font-family: 'Barlow Condensed', sans-serif; font-weight: 700;
    font-size: 20px; color: var(--navy); margin-bottom: 8px;
  }
  .service-card p { font-size: 14px; color: var(--gray); line-height: 1.6; }
  .service-card .price {
    margin-top: 16px; padding-top: 16px; border-top: 1px solid var(--gray-light);
    font-family: 'Barlow Condensed', sans-serif; font-weight: 700;
    font-size: 16px; color: var(--navy);
  }
  .price-val { color: var(--red); font-size: 22px; }

  /* ── WHY US ────────────────────────────────────────────── */
  .why-grid {
    display: grid; grid-template-columns: 1fr 1fr; gap: 60px; align-items: center;
  }
  .why-list { list-style: none; display: flex; flex-direction: column; gap: 20px; }
  .why-item { display: flex; gap: 16px; align-items: flex-start; }
  .why-num {
    width: 40px; height: 40px; border-radius: 4px; flex-shrink: 0;
    background: var(--navy); color: white; display: flex; align-items: center;
    justify-content: center; font-family: 'Barlow Condensed', sans-serif;
    font-weight: 800; font-size: 18px;
  }
  .why-text h4 { font-weight: 700; font-size: 16px; color: var(--navy); margin-bottom: 4px; }
  .why-text p { font-size: 14px; color: var(--gray); line-height: 1.6; }
  .why-visual {
    background: var(--navy); border-radius: 10px; padding: 40px;
    color: white; text-align: center; position: relative; overflow: hidden;
  }
  .why-visual::before {
    content: ''; position: absolute; top: -40px; right: -40px;
    width: 160px; height: 160px; border-radius: 50%;
    background: rgba(224,32,32,0.1);
  }
  .availability-ring {
    width: 160px; height: 160px; border-radius: 50%;
    border: 3px solid rgba(255,255,255,0.1);
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    margin: 0 auto 30px; position: relative;
  }
  .availability-ring::before {
    content: ''; position: absolute; inset: -8px; border-radius: 50%;
    border: 2px solid var(--red); border-top-color: transparent;
    animation: spin 4s linear infinite;
  }
  @keyframes spin { to { transform: rotate(360deg); } }
  .ring-num {
    font-family: 'Barlow Condensed', sans-serif; font-weight: 800; font-size: 48px;
    color: white; line-height: 1;
  }
  .ring-label { font-size: 12px; color: rgba(255,255,255,0.5); letter-spacing: 1px; text-transform: uppercase; }
  .why-visual h3 {
    font-family: 'Barlow Condensed', sans-serif; font-weight: 700; font-size: 22px;
    margin-bottom: 8px;
  }
  .why-visual p { font-size: 14px; color: rgba(255,255,255,0.55); line-height: 1.6; }
  .coverage-tags { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 20px; justify-content: center; }
  .coverage-tag {
    background: rgba(255,255,255,0.07); border: 1px solid rgba(255,255,255,0.12);
    color: rgba(255,255,255,0.65); font-size: 12px; padding: 4px 12px; border-radius: 3px;
  }

  /* ── CONTACT ────────────────────────────────────────────── */
  .contact-section {
    background: var(--navy);
    background-image: linear-gradient(135deg, #0d1b3e 0%, #1a2e5a 100%);
    padding: 90px 24px;
  }
  .contact-inner { max-width: 1100px; margin: 0 auto; }
  .contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 60px; align-items: start; }
  .contact-section .section-tag { color: var(--gold); }
  .contact-section .section-title { color: white; }
  .contact-section .section-desc { color: rgba(255,255,255,0.55); }
  .contact-cards { display: flex; flex-direction: column; gap: 14px; margin-top: 36px; }
  .contact-card {
    background: rgba(255,255,255,0.05); border: 1px solid rgba(255,255,255,0.1);
    border-radius: 8px; padding: 20px 24px;
    display: flex; align-items: center; gap: 16px;
    text-decoration: none; transition: background 0.2s, border-color 0.2s;
  }
  .contact-card:hover { background: rgba(255,255,255,0.09); border-color: rgba(255,255,255,0.2); }
  .contact-card-icon {
    width: 48px; height: 48px; border-radius: 8px; flex-shrink: 0;
    display: flex; align-items: center; justify-content: center;
  }
  .contact-card-icon.green { background: rgba(37,211,102,0.15); }
  .contact-card-icon.blue { background: rgba(29,161,242,0.15); }
  .contact-card-icon.google { background: rgba(255,255,255,0.1); }
  .contact-card-icon svg { width: 24px; height: 24px; }
  .contact-card-text .label { font-size: 12px; color: rgba(255,255,255,0.4); letter-spacing: 1px; text-transform: uppercase; margin-bottom: 2px; }
  .contact-card-text .value { font-family: 'Barlow Condensed', sans-serif; font-weight: 700; font-size: 22px; color: white; }
  .contact-card-text .sub { font-size: 13px; color: rgba(255,255,255,0.4); margin-top: 2px; }
  .emergency-box {
    background: var(--red); border-radius: 8px; padding: 32px;
    text-align: center;
  }
  .emergency-box h3 {
    font-family: 'Barlow Condensed', sans-serif; font-weight: 800;
    font-size: 28px; color: white; margin-bottom: 8px;
  }
  .emergency-box p { font-size: 15px; color: rgba(255,255,255,0.8); margin-bottom: 24px; line-height: 1.6; }
  .emergency-number {
    font-family: 'Barlow Condensed', sans-serif; font-weight: 800;
    font-size: 42px; color: white; letter-spacing: -1px;
    display: block; margin-bottom: 20px;
  }
  .emergency-box .btn-white {
    background: white; color: var(--red); border: none; cursor: pointer;
    padding: 14px 30px; border-radius: 4px; font-family: 'Barlow Condensed', sans-serif;
    font-weight: 700; font-size: 18px; text-decoration: none; display: inline-block;
    transition: opacity 0.2s;
  }
  .emergency-box .btn-white:hover { opacity: 0.9; }
  .fonasa-notice {
    margin-top: 20px; background: rgba(255,255,255,0.12); border-radius: 6px;
    padding: 14px 18px; display: flex; align-items: center; gap: 10px;
  }
  .fonasa-notice span { font-size: 13px; color: rgba(255,255,255,0.85); }
  .fonasa-check { font-size: 18px; }

  /* ── FOOTER ────────────────────────────────────────────── */
  footer {
    background: #080f1f; padding: 30px 24px;
    border-top: 2px solid var(--red);
  }
  .footer-inner {
    max-width: 1100px; margin: 0 auto;
    display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 16px;
  }
  .footer-brand {
    font-family: 'Barlow Condensed', sans-serif; font-weight: 700;
    font-size: 18px; color: white;
  }
  .footer-brand span { color: var(--red); }
  .footer-copy { font-size: 13px; color: rgba(255,255,255,0.3); }
  .footer-links { display: flex; gap: 20px; }
  .footer-links a {
    font-size: 13px; color: rgba(255,255,255,0.4); text-decoration: none;
    transition: color 0.2s;
  }
  .footer-links a:hover { color: white; }

  /* ── WHATSAPP FLOAT ────────────────────────────────────── */
  .wa-float {
    position: fixed; bottom: 28px; right: 28px; z-index: 999;
    width: 60px; height: 60px; border-radius: 50%;
    background: #25D366; box-shadow: 0 4px 20px rgba(37,211,102,0.4);
    display: flex; align-items: center; justify-content: center;
    text-decoration: none; animation: wa-bounce 2s ease-in-out infinite;
    transition: transform 0.2s;
  }
  .wa-float:hover { transform: scale(1.1); animation: none; }
  @keyframes wa-bounce { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-6px); } }
  .wa-float svg { width: 32px; height: 32px; fill: white; }

  /* ── RESPONSIVE ────────────────────────────────────────── */
  @media (max-width: 768px) {
    .hero-inner { grid-template-columns: 1fr; gap: 40px; }
    .hero-right { display: none; }
    .stats-inner { grid-template-columns: repeat(2, 1fr); }
    .services-grid { grid-template-columns: 1fr; }
    .why-grid { grid-template-columns: 1fr; }
    .contact-grid { grid-template-columns: 1fr; }
    .nav-cta { display: none; }
  }
</style>
</head>
<body>

<!-- FLOATING WHATSAPP -->
<a class="wa-float" href="https://wa.me/56988973087" target="_blank" aria-label="WhatsApp">
  <svg viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
</a>

<!-- NAV -->
<nav>
  <div class="nav-inner">
    <div class="nav-brand">
      <div class="nav-cross">+</div>
      <div class="nav-brand-text">
        <div class="name">Cristian Vega Núñez</div>
        <div class="tagline">Enfermería a Domicilio</div>
      </div>
    </div>
    <a class="nav-cta" href="https://wa.me/56988973087">Llamar ahora</a>
  </div>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-stripe"></div>
  <div class="hero-inner">
    <div>
      <div class="hero-badge">
        <div class="pulse-dot"></div>
        Disponible ahora · 24 horas
      </div>
      <h1>Enfermería<br><span>a Domicilio</span><br>24 hrs</h1>
      <div class="hero-sub">Cristian Vega Núñez · Región Metropolitana</div>
      <p class="hero-desc">Atención paramédica y de enfermería profesional directamente en tu hogar. Sin traslados, sin esperas. Respuesta rápida en toda la Región Metropolitana.</p>
      <div class="hero-actions">
        <a class="btn-primary" href="https://wa.me/56988973087">
          <svg width="18" height="18" fill="white" viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
          Contactar por WhatsApp
        </a>
        <a class="btn-secondary" href="tel:+56988973087">
          <svg width="18" height="18" fill="white" viewBox="0 0 24 24"><path d="M6.62 10.79c1.44 2.83 3.76 5.14 6.59 6.59l2.2-2.2c.27-.27.67-.36 1.02-.24 1.12.37 2.33.57 3.57.57.55 0 1 .45 1 1V20c0 .55-.45 1-1 1-9.39 0-17-7.61-17-17 0-.55.45-1 1-1h3.5c.55 0 1 .45 1 1 0 1.25.2 2.45.57 3.57.11.35.03.74-.25 1.02l-2.2 2.2z"/></svg>
          +56 9 8897 3087
        </a>
      </div>
    </div>
    <div class="hero-right">
      <div class="hero-card">
        <div class="hero-card-title">Servicios disponibles</div>
        <ul class="service-list">
          <li>
            <div class="service-icon"><svg viewBox="0 0 24 24"><path d="M19 3H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V5c0-1.1-.9-2-2-2zm-7 14l-5-5 1.41-1.41L12 14.17l7.59-7.59L21 8l-9 9z"/></svg></div>
            Inyecciones intramusculares y endovenosas
          </li>
          <li>
            <div class="service-icon"><svg viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 14.5v-9l6 4.5-6 4.5z"/></svg></div>
            Electrocardiograma (ECG) a domicilio
          </li>
          <li>
            <div class="service-icon"><svg viewBox="0 0 24 24"><path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/></svg></div>
            Instalación de sondas Foley y nasogástrica
          </li>
          <li>
            <div class="service-icon"><svg viewBox="0 0 24 24"><path d="M20 6h-2.18c.07-.44.18-.88.18-1.34C18 2.54 15.78.5 13 .5S8 2.54 8 4.66C8 5.12 8.11 5.56 8.18 6H6c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V8c0-1.1-.9-2-2-2z"/></svg></div>
            Curaciones simples y avanzadas
          </li>
          <li>
            <div class="service-icon"><svg viewBox="0 0 24 24"><path d="M20 8h-2.81c-.45-.78-1.07-1.45-1.82-1.96L17 4.41 15.59 3l-2.17 2.17C12.96 5.06 12.49 5 12 5s-.96.06-1.41.17L8.41 3 7 4.41l1.62 1.63C7.88 6.55 7.26 7.22 6.81 8H4v2h2.09c-.05.33-.09.66-.09 1v1H4v2h2v1c0 .34.04.67.09 1H4v2h2.81c1.04 1.79 2.97 3 5.19 3s4.15-1.21 5.19-3H20v-2h-2.09c.05-.33.09-.66.09-1v-1h2v-2h-2v-1c0-.34-.04-.67-.09-1H20V8zm-6 8h-4v-2h4v2zm0-4h-4v-2h4v2z"/></svg></div>
            Traslado en ambulancia
          </li>
        </ul>
        <div class="hero-fonasa">
          <div class="hero-fonasa-icon">🏥</div>
          <div>
            <div class="hero-fonasa-text">Convenio FONASA</div>
            <div class="hero-fonasa-sub">Bonificación disponible para pacientes Fonasa</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- STATS BAR -->
<div class="stats-bar">
  <div class="stats-inner">
    <div class="stat-item">
      <div class="stat-num">24<span>hrs</span></div>
      <div class="stat-label">Disponibilidad continua</div>
    </div>
    <div class="stat-item">
      <div class="stat-num"><span>&lt;</span>30<span>min</span></div>
      <div class="stat-label">Tiempo de respuesta</div>
    </div>
    <div class="stat-item">
      <div class="stat-num">RM</div>
      <div class="stat-label">Cobertura Región Metropolitana</div>
    </div>
    <div class="stat-item">
      <div class="stat-num">Fonasa</div>
      <div class="stat-label">Convenio activo</div>
    </div>
  </div>
</div>

<!-- SERVICES -->
<section class="section" style="padding-top: 130px;">
  <div class="section-inner">
    <div class="section-header">
      <div class="section-tag">Prestaciones</div>
      <h2 class="section-title">Servicios que ofrecemos</h2>
      <p class="section-desc">Atención paramédica certificada con equipamiento profesional, directamente en la comodidad de tu hogar.</p>
    </div>
    <div class="services-grid">
      <div class="service-card">
        <div class="service-card-icon">
          <svg viewBox="0 0 24 24"><path d="M12 2a10 10 0 100 20A10 10 0 0012 2zm1 15h-2v-6h2v6zm0-8h-2V7h2v2z"/></svg>
        </div>
        <h3>Inyecciones a domicilio</h3>
        <p>Administración de medicamentos inyectables intramusculares y endovenosos. Vacunas, anticonceptivos, corticoides y más. Sin traslados ni esperas en clínica.</p>
        <div class="price">Desde <span class="price-val">$18.000</span></div>
      </div>
      <div class="service-card">
        <div class="service-card-icon">
          <svg viewBox="0 0 24 24"><path d="M3 12h2l2.5-6 3 12 2.5-9 2 5 1.5-3H21"/><path d="M3 12h2l2.5-6 3 12 2.5-9 2 5 1.5-3H21" fill="none" stroke="#e02020" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
        </div>
        <h3>Electrocardiograma (ECG)</h3>
        <p>Registro de actividad cardíaca en tu domicilio con informe médico. Ideal para control cardiovascular, preoperatorio y urgencias. Reembolsable por Isapre y Fonasa.</p>
        <div class="price">Desde <span class="price-val">$30.000</span></div>
      </div>
      <div class="service-card">
        <div class="service-card-icon">
          <svg viewBox="0 0 24 24"><path d="M12 22c1.1 0 2-.9 2-2h-4c0 1.1.9 2 2 2zm6-6v-5c0-3.07-1.64-5.64-4.5-6.32V4c0-.83-.67-1.5-1.5-1.5s-1.5.67-1.5 1.5v.68C7.63 5.36 6 7.92 6 11v5l-2 2v1h16v-1l-2-2z"/></svg>
        </div>
        <h3>Instalación de sondas</h3>
        <p>Colocación y recambio de sonda Foley y nasogástrica por profesional acreditado. Procedimiento seguro, sin necesidad de hospitalización.</p>
        <div class="price">Desde <span class="price-val">$45.000</span></div>
      </div>
      <div class="service-card">
        <div class="service-card-icon">
          <svg viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 14H9V8h2v8zm4 0h-2V8h2v8z"/></svg>
        </div>
        <h3>Curaciones</h3>
        <p>Curaciones simples y avanzadas: pie diabético, lesiones por presión, escaras, heridas operatorias, quemaduras y úlceras. Materiales incluidos.</p>
        <div class="price">Desde <span class="price-val">$20.000</span></div>
      </div>
      <div class="service-card">
        <div class="service-card-icon">
          <svg viewBox="0 0 24 24"><path d="M19 8H5c-1.66 0-3 1.34-3 3v6h4v4h12v-4h4v-6c0-1.66-1.34-3-3-3zm-3 11H8v-5h8v5zm3-7c-.55 0-1-.45-1-1s.45-1 1-1 1 .45 1 1-.45 1-1 1zm-1-9H6v4h12V3z"/></svg>
        </div>
        <h3>Toma de muestras</h3>
        <p>Extracción de exámenes de sangre, orina y otros laboratorios en tu domicilio. Resultados rápidos sin necesidad de ir a un centro médico.</p>
        <div class="price">Desde <span class="price-val">$15.000</span></div>
      </div>
      <div class="service-card">
        <div class="service-card-icon">
          <svg viewBox="0 0 24 24"><path d="M18.92 6.01C18.72 5.42 18.16 5 17.5 5h-11c-.66 0-1.21.42-1.42 1.01L3 12v8c0 .55.45 1 1 1h1c.55 0 1-.45 1-1v-1h12v1c0 .55.45 1 1 1h1c.55 0 1-.45 1-1v-8l-2.08-5.99zM6.5 16c-.83 0-1.5-.67-1.5-1.5S5.67 13 6.5 13s1.5.67 1.5 1.5S7.33 16 6.5 16zm11 0c-.83 0-1.5-.67-1.5-1.5s.67-1.5 1.5-1.5 1.5.67 1.5 1.5-.67 1.5-1.5 1.5zM5 11l1.5-4.5h11L19 11H5z"/></svg>
        </div>
        <h3>Traslado en ambulancia</h3>
        <p>Traslado médico seguro y asistido entre domicilios, clínicas y hospitales. Atención de urgencia en ruta. Cobertura en toda la Región Metropolitana.</p>
        <div class="price">Consultar <span class="price-val">tarifa</span></div>
      </div>
    </div>
  </div>
</section>

<!-- WHY US -->
<section class="section section-alt">
  <div class="section-inner">
    <div class="why-grid">
      <div>
        <div class="section-tag">¿Por qué elegirnos?</div>
        <h2 class="section-title">Atención profesional<br>cuando más la necesitas</h2>
        <p class="section-desc" style="margin-bottom: 36px;">Más que un servicio, somos el respaldo médico que tú y tu familia merecen tener disponible en cualquier momento.</p>
        <ul class="why-list">
          <li class="why-item">
            <div class="why-num">01</div>
            <div class="why-text">
              <h4>Profesional certificado</h4>
              <p>Técnico paramédico con formación y acreditación vigente. Atención con protocolos clínicos de seguridad en cada procedimiento.</p>
            </div>
          </li>
          <li class="why-item">
            <div class="why-num">02</div>
            <div class="why-text">
              <h4>Respuesta rápida en emergencias</h4>
              <p>Tiempo de respuesta inferior a 30 minutos en comunas centrales de la RM. Disponible los 365 días del año, incluyendo feriados.</p>
            </div>
          </li>
          <li class="why-item">
            <div class="why-num">03</div>
            <div class="why-text">
              <h4>Convenio Fonasa</h4>
              <p>Permite bonificar una parte del costo de las prestaciones para pacientes con cobertura Fonasa, haciendo el servicio más accesible.</p>
            </div>
          </li>
          <li class="why-item">
            <div class="why-num">04</div>
            <div class="why-text">
              <h4>Pago flexible</h4>
              <p>Aceptamos efectivo, transferencia bancaria y tarjeta de crédito/débito al momento de la atención.</p>
            </div>
          </li>
        </ul>
      </div>
      <div>
        <div class="why-visual">
          <div class="availability-ring">
            <div class="ring-num">24</div>
            <div class="ring-label">horas</div>
          </div>
          <h3>Siempre disponible</h3>
          <p>Servicio activo las 24 horas del día, los 7 días de la semana, los 365 días del año. Sin horarios de atención limitados.</p>
          <div class="coverage-tags">
            <span class="coverage-tag">Providencia</span>
            <span class="coverage-tag">Las Condes</span>
            <span class="coverage-tag">Ñuñoa</span>
            <span class="coverage-tag">Santiago Centro</span>
            <span class="coverage-tag">La Florida</span>
            <span class="coverage-tag">Maipú</span>
            <span class="coverage-tag">Vitacura</span>
            <span class="coverage-tag">La Reina</span>
            <span class="coverage-tag">Peñalolén</span>
            <span class="coverage-tag">+ Toda la RM</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section class="contact-section">
  <div class="contact-inner">
    <div class="contact-grid">
      <div>
        <div class="section-tag">Contáctanos</div>
        <h2 class="section-title">¿Necesitas atención<br>ahora mismo?</h2>
        <p class="section-desc">Escríbenos o llama directamente. Respondemos en menos de 15 minutos por WhatsApp.</p>
        <div class="contact-cards">
          <a class="contact-card" href="https://wa.me/56988973087" target="_blank">
            <div class="contact-card-icon green">
              <svg viewBox="0 0 24 24" fill="#25D366" width="24" height="24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
            </div>
            <div class="contact-card-text">
              <div class="label">WhatsApp</div>
              <div class="value">+56 9 8897 3087</div>
              <div class="sub">Respuesta en menos de 15 min</div>
            </div>
          </a>
          <a class="contact-card" href="tel:+56988973087">
            <div class="contact-card-icon blue">
              <svg viewBox="0 0 24 24" fill="#1DA1F2" width="24" height="24"><path d="M6.62 10.79c1.44 2.83 3.76 5.14 6.59 6.59l2.2-2.2c.27-.27.67-.36 1.02-.24 1.12.37 2.33.57 3.57.57.55 0 1 .45 1 1V20c0 .55-.45 1-1 1-9.39 0-17-7.61-17-17 0-.55.45-1 1-1h3.5c.55 0 1 .45 1 1 0 1.25.2 2.45.57 3.57.11.35.03.74-.25 1.02l-2.2 2.2z"/></svg>
            </div>
            <div class="contact-card-text">
              <div class="label">Llamada directa</div>
              <div class="value">+56 9 8897 3087</div>
              <div class="sub">Disponible las 24 hrs</div>
            </div>
          </a>
          <a class="contact-card" href="https://www.instagram.com/paramedico_a_domicilio" target="_blank">
            <div class="contact-card-icon google">
              <svg viewBox="0 0 24 24" width="24" height="24" fill="none">
                <defs><linearGradient id="ig" x1="0%" y1="100%" x2="100%" y2="0%"><stop offset="0%" stop-color="#f09433"/><stop offset="25%" stop-color="#e6683c"/><stop offset="50%" stop-color="#dc2743"/><stop offset="75%" stop-color="#cc2366"/><stop offset="100%" stop-color="#bc1888"/></linearGradient></defs>
                <rect width="24" height="24" rx="5" fill="url(#ig)"/>
                <path d="M12 7.5a4.5 4.5 0 100 9 4.5 4.5 0 000-9zm0 7.5a3 3 0 110-6 3 3 0 010 6zm4.5-8.25a1.125 1.125 0 100 2.25 1.125 1.125 0 000-2.25z" fill="white"/>
              </svg>
            </div>
            <div class="contact-card-text">
              <div class="label">Instagram</div>
              <div class="value">@paramedico_a_domicilio</div>
              <div class="sub">Síguenos para más información</div>
            </div>
          </a>
        </div>
      </div>
      <div>
        <div class="emergency-box">
          <h3>Urgencia médica</h3>
          <p>Si necesitas atención de emergencia domiciliaria ahora mismo, contáctanos de inmediato. Estamos disponibles para responder las 24 horas.</p>
          <span class="emergency-number">+56 9 8897 3087</span>
          <a class="btn-white" href="https://wa.me/56988973087?text=Hola%2C%20necesito%20atenci%C3%B3n%20de%20urgencia%20a%20domicilio" target="_blank">
            Solicitar atención urgente
          </a>
          <div class="fonasa-notice">
            <span class="fonasa-check">✓</span>
            <span>Atención con convenio <strong>Fonasa</strong> disponible — consulta tu cobertura al momento de contactarnos.</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-inner">
    <div class="footer-brand">Cristian Vega <span>Núñez</span> · Enfermería a Domicilio</div>
    <div class="footer-links">
      <a href="tel:+56988973087">Llamar</a>
      <a href="https://wa.me/56988973087" target="_blank">WhatsApp</a>
      <a href="https://www.instagram.com/paramedico_a_domicilio" target="_blank">Instagram</a>
    </div>
    <div class="footer-copy">© 2025 · Región Metropolitana, Chile · Disponible 24/7</div>
  </div>
</footer>

</body>
</html>
