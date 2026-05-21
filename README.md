# My-first-webpage-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Black & White Cashew | Janakpur</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700;900&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --black: #0a0a0a;
      --white: #ffffff;
      --cream: #faf8f4;
      --gray: #e8e5e0;
      --mid: #6b6560;
      --accent: #c8a96e;
    }

    html { scroll-behavior: smooth; }

    body {
      font-family: 'DM Sans', sans-serif;
      background: var(--white);
      color: var(--black);
      overflow-x: hidden;
    }

    /* ── NAVBAR ── */
    nav {
      position: fixed; top: 0; width: 100%; z-index: 100;
      display: flex; align-items: center; justify-content: space-between;
      padding: 1.2rem 4rem;
      background: rgba(255,255,255,0.92);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--gray);
    }

    .logo-mark {
      display: flex; align-items: center; gap: 0.6rem;
    }

    /* SVG LOGO */
    .logo-svg { width: 44px; height: 44px; }

    .brand-text {
      display: flex; flex-direction: column; line-height: 1;
    }
    .brand-text span:first-child {
      font-family: 'Playfair Display', serif;
      font-size: 1.1rem; font-weight: 900;
      letter-spacing: 0.05em; color: var(--black);
    }
    .brand-text span:last-child {
      font-size: 0.62rem; letter-spacing: 0.25em;
      text-transform: uppercase; color: var(--mid);
    }

    nav ul {
      display: flex; gap: 2.5rem; list-style: none;
    }
    nav ul a {
      text-decoration: none; color: var(--mid);
      font-size: 0.85rem; letter-spacing: 0.08em;
      text-transform: uppercase; font-weight: 500;
      transition: color 0.2s;
    }
    nav ul a:hover { color: var(--black); }

    .nav-btn {
      background: var(--black); color: var(--white);
      border: none; padding: 0.65rem 1.5rem;
      font-family: 'DM Sans', sans-serif;
      font-size: 0.8rem; letter-spacing: 0.1em;
      text-transform: uppercase; cursor: pointer;
      transition: background 0.2s;
    }
    .nav-btn:hover { background: var(--accent); }

    /* ── HERO ── */
    .hero {
      min-height: 100vh;
      display: grid; grid-template-columns: 1fr 1fr;
      padding-top: 80px;
    }

    .hero-left {
      background: var(--black);
      display: flex; flex-direction: column;
      justify-content: center; padding: 6rem 5rem;
      position: relative; overflow: hidden;
    }

    .hero-left::before {
      content: '';
      position: absolute; top: -100px; right: -100px;
      width: 400px; height: 400px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(200,169,110,0.15) 0%, transparent 70%);
    }

    .hero-tag {
      font-size: 0.72rem; letter-spacing: 0.3em;
      text-transform: uppercase; color: var(--accent);
      margin-bottom: 1.5rem;
    }

    .hero-title {
      font-family: 'Playfair Display', serif;
      font-size: clamp(2.8rem, 5vw, 4.5rem);
      font-weight: 900; color: var(--white);
      line-height: 1.05; margin-bottom: 1.5rem;
    }

    .hero-title em {
      font-style: italic; color: var(--accent);
    }

    .hero-desc {
      color: #999; font-size: 1rem;
      line-height: 1.7; max-width: 380px;
      margin-bottom: 2.5rem;
    }

    .hero-desc-ne {
      color: #777; font-size: 0.85rem;
      line-height: 1.8; margin-bottom: 2.5rem;
    }

    .hero-actions { display: flex; gap: 1rem; flex-wrap: wrap; }

    .btn-primary {
      background: var(--accent); color: var(--black);
      padding: 0.9rem 2rem; border: none;
      font-family: 'DM Sans', sans-serif;
      font-size: 0.85rem; font-weight: 600;
      letter-spacing: 0.08em; text-transform: uppercase;
      cursor: pointer; text-decoration: none;
      display: inline-block; transition: transform 0.2s, background 0.2s;
    }
    .btn-primary:hover { transform: translateY(-2px); background: #d4b87a; }

    .btn-secondary {
      background: transparent; color: var(--white);
      padding: 0.9rem 2rem;
      border: 1px solid rgba(255,255,255,0.3);
      font-family: 'DM Sans', sans-serif;
      font-size: 0.85rem; letter-spacing: 0.08em;
      text-transform: uppercase; cursor: pointer;
      text-decoration: none; display: inline-block;
      transition: border-color 0.2s, color 0.2s;
    }
    .btn-secondary:hover { border-color: var(--white); }

    .hero-right {
      background: var(--cream);
      display: flex; flex-direction: column;
      justify-content: center; align-items: center;
      padding: 4rem; position: relative;
    }

    .cashew-visual {
      width: 320px; height: 320px;
      border-radius: 50%;
      background: var(--white);
      display: flex; align-items: center; justify-content: center;
      box-shadow: 0 30px 80px rgba(0,0,0,0.12);
      position: relative;
      overflow: hidden;
    }

    .cashew-emoji { font-size: 9rem; }

    .badge {
      position: absolute; bottom: -20px; right: -10px;
      background: var(--black); color: var(--white);
      padding: 0.8rem 1.2rem; text-align: center;
    }
    .badge span:first-child {
      display: block; font-family: 'Playfair Display', serif;
      font-size: 1.8rem; font-weight: 900;
    }
    .badge span:last-child {
      font-size: 0.65rem; letter-spacing: 0.2em;
      text-transform: uppercase; color: var(--accent);
    }

    .stats {
      display: flex; gap: 3rem; margin-top: 3rem;
    }
    .stat { text-align: center; }
    .stat-num {
      font-family: 'Playfair Display', serif;
      font-size: 2rem; font-weight: 900;
    }
    .stat-label {
      font-size: 0.7rem; letter-spacing: 0.15em;
      text-transform: uppercase; color: var(--mid);
    }

    /* ── MARQUEE ── */
    .marquee-wrap {
      background: var(--black); padding: 1rem 0;
      overflow: hidden; white-space: nowrap;
    }
    .marquee-inner {
      display: inline-block;
      animation: marquee 18s linear infinite;
    }
    .marquee-inner span {
      color: var(--white); font-size: 0.75rem;
      letter-spacing: 0.25em; text-transform: uppercase;
      margin-right: 3rem;
    }
    .marquee-inner span.dot { color: var(--accent); }
    @keyframes marquee {
      from { transform: translateX(0); }
      to { transform: translateX(-50%); }
    }

    /* ── PRODUCTS ── */
    #products {
      padding: 7rem 4rem;
      background: var(--white);
    }

    .section-header {
      display: flex; justify-content: space-between;
      align-items: flex-end; margin-bottom: 4rem;
    }

    .section-tag {
      font-size: 0.72rem; letter-spacing: 0.3em;
      text-transform: uppercase; color: var(--accent);
      margin-bottom: 0.6rem;
    }

    .section-title {
      font-family: 'Playfair Display', serif;
      font-size: clamp(2rem, 4vw, 3rem);
      font-weight: 900; line-height: 1.1;
    }

    .section-title-ne {
      font-size: 0.9rem; color: var(--mid);
      margin-top: 0.4rem;
    }

    .products-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 2rem;
    }

    .product-card {
      border: 1px solid var(--gray);
      transition: transform 0.3s, box-shadow 0.3s;
      cursor: pointer;
    }
    .product-card:hover {
      transform: translateY(-6px);
      box-shadow: 0 20px 50px rgba(0,0,0,0.1);
    }

    .product-img {
      background: var(--white);
      height: 200px; display: flex;
      align-items: center; justify-content: center;
      font-size: 5rem; position: relative;
      border-bottom: 1px solid var(--gray);
    }

    .product-tag-badge {
      position: absolute; top: 1rem; left: 1rem;
      background: var(--black); color: var(--white);
      font-size: 0.65rem; letter-spacing: 0.15em;
      text-transform: uppercase; padding: 0.3rem 0.7rem;
    }

    .product-info { padding: 1.5rem; }

    .product-name {
      font-family: 'Playfair Display', serif;
      font-size: 1.2rem; font-weight: 700;
      margin-bottom: 0.3rem;
    }

    .product-name-ne {
      font-size: 0.8rem; color: var(--mid);
      margin-bottom: 0.8rem;
    }

    .product-desc {
      font-size: 0.85rem; color: var(--mid);
      line-height: 1.6; margin-bottom: 1.2rem;
    }

    .product-footer {
      display: flex; justify-content: space-between;
      align-items: center;
    }

    .product-price {
      font-family: 'Playfair Display', serif;
      font-size: 1.3rem; font-weight: 900;
    }

    .product-price span {
      font-family: 'DM Sans', sans-serif;
      font-size: 0.75rem; color: var(--mid);
      font-weight: 400;
    }

    .order-btn {
      background: var(--black); color: var(--white);
      border: none; padding: 0.6rem 1.2rem;
      font-family: 'DM Sans', sans-serif;
      font-size: 0.75rem; letter-spacing: 0.1em;
      text-transform: uppercase; cursor: pointer;
      transition: background 0.2s;
    }
    .order-btn:hover { background: var(--accent); color: var(--black); }

    /* ── WHY US ── */
    #about {
      background: var(--black);
      padding: 7rem 4rem;
      display: grid; grid-template-columns: 1fr 1fr;
      gap: 6rem; align-items: center;
    }

    #about .section-tag { color: var(--accent); }
    #about .section-title { color: var(--white); }
    #about .section-title-ne { color: #777; }

    .about-desc {
      color: #999; line-height: 1.8;
      margin: 1.5rem 0 2rem;
    }

    .features {
      display: grid; grid-template-columns: 1fr 1fr;
      gap: 2rem;
    }

    .feature {
      border-top: 1px solid rgba(255,255,255,0.1);
      padding-top: 1.2rem;
    }

    .feature-icon { font-size: 1.5rem; margin-bottom: 0.5rem; }

    .feature-title {
      font-family: 'Playfair Display', serif;
      font-size: 1rem; font-weight: 700;
      color: var(--white); margin-bottom: 0.3rem;
    }

    .feature-desc {
      font-size: 0.8rem; color: #777; line-height: 1.6;
    }

    .about-visual {
      display: grid; grid-template-columns: 1fr 1fr;
      gap: 1rem;
    }

    .about-box {
      background: rgba(255,255,255,0.04);
      border: 1px solid rgba(255,255,255,0.08);
      padding: 2rem; text-align: center;
    }

    .about-box-num {
      font-family: 'Playfair Display', serif;
      font-size: 2.5rem; font-weight: 900;
      color: var(--accent);
    }

    .about-box-label {
      font-size: 0.72rem; letter-spacing: 0.15em;
      text-transform: uppercase; color: #777;
      margin-top: 0.3rem;
    }

    /* ── ORDER / CONTACT ── */
    #order {
      padding: 7rem 4rem;
      background: var(--cream);
      display: grid; grid-template-columns: 1fr 1fr;
      gap: 6rem; align-items: start;
    }

    .order-info .section-title { margin-bottom: 1rem; }

    .order-desc {
      color: var(--mid); line-height: 1.8;
      margin-bottom: 2rem; font-size: 0.95rem;
    }

    .order-desc-ne {
      color: #999; font-size: 0.85rem;
      line-height: 1.8; margin-bottom: 2rem;
    }

    .contact-methods { display: flex; flex-direction: column; gap: 1rem; }

    .contact-item {
      display: flex; align-items: center; gap: 1rem;
      padding: 1.2rem 1.5rem;
      background: var(--white);
      border: 1px solid var(--gray);
      text-decoration: none; color: var(--black);
      transition: border-color 0.2s, transform 0.2s;
    }
    .contact-item:hover {
      border-color: var(--black);
      transform: translateX(4px);
    }

    .contact-icon { font-size: 1.4rem; }

    .contact-label {
      font-size: 0.7rem; letter-spacing: 0.15em;
      text-transform: uppercase; color: var(--mid);
    }

    .contact-value {
      font-family: 'Playfair Display', serif;
      font-size: 1rem; font-weight: 700;
    }

    /* ORDER FORM */
    .order-form {
      background: var(--white);
      border: 1px solid var(--gray);
      padding: 2.5rem;
    }

    .form-title {
      font-family: 'Playfair Display', serif;
      font-size: 1.5rem; font-weight: 700;
      margin-bottom: 0.3rem;
    }

    .form-title-ne {
      font-size: 0.8rem; color: var(--mid);
      margin-bottom: 2rem;
    }

    .form-group { margin-bottom: 1.2rem; }

    .form-group label {
      display: block; font-size: 0.72rem;
      letter-spacing: 0.15em; text-transform: uppercase;
      color: var(--mid); margin-bottom: 0.4rem;
    }

    .form-group input,
    .form-group select,
    .form-group textarea {
      width: 100%; padding: 0.85rem 1rem;
      border: 1px solid var(--gray);
      font-family: 'DM Sans', sans-serif;
      font-size: 0.9rem; background: var(--cream);
      outline: none; transition: border-color 0.2s;
      appearance: none;
    }

    .form-group input:focus,
    .form-group select:focus,
    .form-group textarea:focus {
      border-color: var(--black);
      background: var(--white);
    }

    .form-group textarea { height: 90px; resize: none; }

    .submit-btn {
      width: 100%; background: var(--black);
      color: var(--white); border: none;
      padding: 1rem; font-family: 'DM Sans', sans-serif;
      font-size: 0.85rem; letter-spacing: 0.1em;
      text-transform: uppercase; cursor: pointer;
      transition: background 0.2s;
    }
    .submit-btn:hover { background: var(--accent); color: var(--black); }

    /* SUCCESS MSG */
    .success-msg {
      display: none; background: #f0fdf4;
      border: 1px solid #bbf7d0; padding: 1rem;
      color: #166534; font-size: 0.85rem;
      margin-top: 1rem; text-align: center;
    }

    /* ── FOOTER ── */
    footer {
      background: var(--black); color: var(--white);
      padding: 3rem 4rem;
      display: flex; justify-content: space-between;
      align-items: center; flex-wrap: wrap; gap: 1rem;
    }

    .footer-brand {
      font-family: 'Playfair Display', serif;
      font-size: 1.2rem; font-weight: 900;
    }

    .footer-brand span { color: var(--accent); }

    .footer-text {
      font-size: 0.8rem; color: #777;
    }

    .footer-location {
      font-size: 0.8rem; color: #777;
      display: flex; align-items: center; gap: 0.4rem;
    }

    /* ── ANIMATIONS ── */
    .fade-in {
      opacity: 0; transform: translateY(30px);
      animation: fadeIn 0.8s ease forwards;
    }
    @keyframes fadeIn {
      to { opacity: 1; transform: translateY(0); }
    }
    .delay-1 { animation-delay: 0.1s; }
    .delay-2 { animation-delay: 0.25s; }
    .delay-3 { animation-delay: 0.4s; }
    .delay-4 { animation-delay: 0.55s; }

    /* ── RESPONSIVE ── */
    @media (max-width: 900px) {
      nav { padding: 1rem 1.5rem; }
      nav ul { display: none; }
      .hero { grid-template-columns: 1fr; }
      .hero-left { padding: 4rem 2rem; min-height: 60vh; }
      .hero-right { padding: 3rem 2rem; }
      #products { padding: 4rem 1.5rem; }
      .section-header { flex-direction: column; align-items: flex-start; gap: 1rem; }
      #about { grid-template-columns: 1fr; padding: 4rem 1.5rem; gap: 3rem; }
      #order { grid-template-columns: 1fr; padding: 4rem 1.5rem; gap: 3rem; }
      footer { flex-direction: column; text-align: center; padding: 2rem 1.5rem; }
    }
  </style>
</head>
<body>

<!-- NAVBAR -->
<nav>
  <div class="logo-mark">
    <svg class="logo-svg" viewBox="0 0 44 44" fill="none" xmlns="http://www.w3.org/2000/svg">
      <circle cx="22" cy="22" r="21" fill="#0a0a0a" stroke="#0a0a0a" stroke-width="1"/>
      <circle cx="22" cy="22" r="21" fill="none" stroke="#c8a96e" stroke-width="1" stroke-dasharray="4 2"/>
      <!-- B letter -->
      <text x="7" y="30" font-family="Georgia,serif" font-size="18" font-weight="900" fill="white">B</text>
      <!-- W letter -->
      <text x="22" y="30" font-family="Georgia,serif" font-size="18" font-weight="900" fill="#c8a96e">&amp;W</text>
    </svg>
    <div class="brand-text">
      <span>Black &amp; White</span>
      <span>Cashew · Janakpur</span>
    </div>
  </div>
  <ul>
    <li><a href="#products">Products</a></li>
    <li><a href="#about">About</a></li>
    <li><a href="#order">Order</a></li>
  </ul>
  <a href="#order"><button class="nav-btn">Order Now</button></a>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-left">
    <p class="hero-tag fade-in">Premium Cashew Nuts (काजू) · Janakpur, Nepal 🇳🇵</p>
    <h1 class="hero-title fade-in delay-1">
      Nature's Finest <em>Cashew Nuts</em> in Janakpur
    </h1>
    <p class="hero-desc fade-in delay-2">
      Carefully packed, premium quality plain cashew nuts (काजू). Fresh from source, rich in taste — delivered only within Janakpur.
    </p>
    <p class="hero-desc-ne fade-in delay-2">
      ताजा र उच्च गुणस्तरको काजू — जनकपुरभित्र मात्र डेलिभरी उपलब्ध।
    </p>
    <div class="hero-actions fade-in delay-3">
      <a href="#order" class="btn-primary">Order Now / अर्डर गर्नुहोस्</a>
      <a href="#products" class="btn-secondary">View Products</a>
    </div>
  </div>
  <div class="hero-right">
    <div class="cashew-visual fade-in delay-2">
      