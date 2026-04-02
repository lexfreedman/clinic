<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="草木堂中医康养 - 针灸、草药调理、康养理疗、饮茶养生、偏瘫康复，传承千年中医之道">
<title>草木堂 · 中医康养</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@300;400;600;700&family=Noto+Sans+SC:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }

  :root {
    --ink: #1a1208;
    --gold: #b5832a;
    --gold-light: #d4a84b;
    --jade: #2d6a4f;
    --jade-light: #52b788;
    --cream: #f7f3ec;
    --parchment: #ede8de;
    --vermillion: #c1440e;
    --mist: #e8e2d5;
  }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'Noto Sans SC', sans-serif;
    background: var(--cream);
    color: var(--ink);
    overflow-x: hidden;
  }

  /* NAV */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    background: rgba(247,243,236,0.95);
    backdrop-filter: blur(8px);
    border-bottom: 1px solid rgba(181,131,42,0.2);
    display: flex; align-items: center; justify-content: space-between;
    padding: 0 3rem; height: 64px;
  }
  .nav-logo {
    font-family: 'Noto Serif SC', serif;
    font-size: 20px; font-weight: 700;
    color: var(--jade);
    letter-spacing: 3px;
    display: flex; align-items: center; gap: 10px;
    text-decoration: none;
  }
  .nav-logo::before {
    content: '';
    width: 26px; height: 26px;
    background: var(--jade);
    border-radius: 50% 50% 50% 0;
    transform: rotate(-45deg);
    display: inline-block;
    flex-shrink: 0;
  }
  .nav-links {
    display: flex; gap: 2rem; list-style: none;
  }
  .nav-links a {
    font-size: 14px; color: var(--ink); text-decoration: none;
    letter-spacing: 1px; padding-bottom: 2px;
    border-bottom: 1.5px solid transparent;
    transition: all 0.3s;
  }
  .nav-links a:hover { color: var(--jade); border-bottom-color: var(--jade); }
  .nav-btn {
    background: var(--jade); color: #fff;
    border: none; border-radius: 24px;
    padding: 8px 22px; font-size: 13px;
    font-family: 'Noto Sans SC', sans-serif;
    cursor: pointer; letter-spacing: 1px;
    transition: background 0.3s;
  }
  .nav-btn:hover { background: var(--jade-light); }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: flex; align-items: center;
    position: relative; overflow: hidden;
    padding: 100px 3rem 3rem;
  }
  .hero-bg {
    position: absolute; inset: 0;
    background:
      radial-gradient(ellipse 60% 80% at 80% 50%, rgba(82,183,136,0.08) 0%, transparent 70%),
      radial-gradient(ellipse 40% 60% at 20% 80%, rgba(181,131,42,0.06) 0%, transparent 60%);
  }
  .hero-brush {
    position: absolute; right: 0; top: 0; bottom: 0;
    width: 52%; overflow: hidden;
  }
  .hero-brush svg { width: 100%; height: 100%; }
  .hero-content {
    position: relative; z-index: 2;
    max-width: 560px;
  }
  .hero-tag {
    display: inline-flex; align-items: center; gap: 8px;
    background: rgba(45,106,79,0.1);
    border: 1px solid rgba(45,106,79,0.2);
    border-radius: 20px; padding: 5px 16px;
    font-size: 12px; color: var(--jade); letter-spacing: 2px;
    margin-bottom: 2rem;
  }
  .hero-tag::before {
    content: ''; width: 6px; height: 6px;
    border-radius: 50%; background: var(--jade);
    animation: pulse 2s infinite;
  }
  @keyframes pulse {
    0%,100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.5; transform: scale(0.8); }
  }
  .hero-title {
    font-family: 'Noto Serif SC', serif;
    font-size: clamp(42px, 6vw, 72px);
    font-weight: 700; line-height: 1.15;
    letter-spacing: 4px;
    color: var(--ink);
    margin-bottom: 1.5rem;
  }
  .hero-title span { color: var(--jade); display: block; }
  .hero-sub {
    font-size: 15px; color: #5a5040;
    line-height: 1.9; letter-spacing: 0.5px;
    margin-bottom: 2.5rem; max-width: 420px;
  }
  .hero-actions { display: flex; gap: 1rem; align-items: center; }
  .btn-primary {
    background: var(--jade); color: #fff;
    border: none; border-radius: 30px;
    padding: 14px 32px; font-size: 15px;
    font-family: 'Noto Sans SC', sans-serif;
    cursor: pointer; letter-spacing: 2px;
    transition: all 0.3s;
  }
  .btn-primary:hover { background: var(--jade-light); transform: translateY(-2px); }
  .btn-outline {
    background: transparent;
    border: 1.5px solid var(--gold);
    color: var(--gold); border-radius: 30px;
    padding: 14px 28px; font-size: 15px;
    font-family: 'Noto Sans SC', sans-serif;
    cursor: pointer; letter-spacing: 2px;
    transition: all 0.3s;
  }
  .btn-outline:hover { background: var(--gold); color: #fff; }
  .hero-stats {
    display: flex; gap: 2.5rem; margin-top: 4rem;
    padding-top: 2rem; border-top: 1px solid rgba(181,131,42,0.2);
  }
  .stat-item { text-align: left; }
  .stat-num {
    font-family: 'Noto Serif SC', serif;
    font-size: 28px; font-weight: 700;
    color: var(--jade); letter-spacing: 1px;
  }
  .stat-label { font-size: 12px; color: #888; letter-spacing: 1px; margin-top: 2px; }

  /* SERVICES */
  .services {
    padding: 6rem 3rem;
    background: var(--parchment);
    position: relative;
  }
  .services::before {
    content: '道';
    position: absolute; right: 3rem; top: 50%; transform: translateY(-50%);
    font-family: 'Noto Serif SC', serif;
    font-size: 240px; font-weight: 700;
    color: rgba(45,106,79,0.04);
    line-height: 1; pointer-events: none;
  }
  .section-header { text-align: center; margin-bottom: 4rem; }
  .section-tag {
    font-size: 12px; color: var(--gold); letter-spacing: 4px;
    margin-bottom: 1rem; display: block;
  }
  .section-title {
    font-family: 'Noto Serif SC', serif;
    font-size: 36px; font-weight: 700;
    letter-spacing: 3px; color: var(--ink); margin-bottom: 1rem;
  }
  .section-line {
    width: 60px; height: 2px;
    background: linear-gradient(90deg, var(--gold), var(--jade));
    margin: 1rem auto 0; border-radius: 2px;
  }
  .services-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.5rem;
    max-width: 1200px; margin: 0 auto;
    position: relative;
  }
  .service-card {
    background: var(--cream);
    border: 1px solid rgba(181,131,42,0.15);
    border-radius: 16px; padding: 2.5rem 2rem;
    transition: all 0.4s; cursor: pointer;
    position: relative; overflow: hidden;
  }
  .service-card::after {
    content: ''; position: absolute;
    bottom: 0; left: 0; right: 0; height: 3px;
    background: linear-gradient(90deg, var(--jade), var(--gold));
    transform: scaleX(0); transition: transform 0.4s;
  }
  .service-card:hover { transform: translateY(-6px); border-color: rgba(181,131,42,0.3); }
  .service-card:hover::after { transform: scaleX(1); }
  .service-icon {
    width: 52px; height: 52px;
    background: rgba(45,106,79,0.1);
    border-radius: 14px; display: flex;
    align-items: center; justify-content: center;
    margin-bottom: 1.5rem; font-size: 24px;
  }
  .service-name {
    font-family: 'Noto Serif SC', serif;
    font-size: 20px; font-weight: 700;
    letter-spacing: 2px; color: var(--ink); margin-bottom: 0.75rem;
  }
  .service-desc {
    font-size: 13px; color: #6b5f50;
    line-height: 1.8; letter-spacing: 0.3px; margin-bottom: 1.5rem;
  }
  .service-tags { display: flex; flex-wrap: wrap; gap: 6px; }
  .service-tag {
    font-size: 11px; color: var(--jade);
    background: rgba(45,106,79,0.08);
    border-radius: 12px; padding: 3px 10px; letter-spacing: 1px;
  }

  /* PHILOSOPHY */
  .philosophy {
    padding: 7rem 3rem;
    background: var(--jade);
    position: relative; overflow: hidden;
  }
  .philosophy::before {
    content: ''; position: absolute;
    top: -60px; right: -60px;
    width: 300px; height: 300px;
    background: rgba(255,255,255,0.05); border-radius: 50%;
  }
  .philosophy::after {
    content: '和'; position: absolute;
    left: 5%; bottom: -20px;
    font-family: 'Noto Serif SC', serif;
    font-size: 200px; font-weight: 700;
    color: rgba(255,255,255,0.05); line-height: 1;
  }
  .phil-inner {
    max-width: 1100px; margin: 0 auto;
    display: grid; grid-template-columns: 1fr 1fr;
    gap: 5rem; align-items: center;
  }
  .phil-text .section-tag { color: rgba(255,255,255,0.6); }
  .phil-text .section-title { color: #fff; }
  .phil-text .section-line { margin: 1rem 0; }
  .phil-body {
    color: rgba(255,255,255,0.8);
    font-size: 15px; line-height: 2; letter-spacing: 0.5px; margin-top: 1.5rem;
  }
  .phil-pillars { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }
  .pillar {
    background: rgba(255,255,255,0.1);
    border: 1px solid rgba(255,255,255,0.15);
    border-radius: 12px; padding: 1.5rem;
  }
  .pillar-char {
    font-family: 'Noto Serif SC', serif;
    font-size: 32px; font-weight: 700;
    color: var(--gold-light); margin-bottom: 0.5rem;
  }
  .pillar-name { font-size: 13px; color: rgba(255,255,255,0.9); letter-spacing: 1px; }
  .pillar-desc { font-size: 11px; color: rgba(255,255,255,0.55); margin-top: 4px; line-height: 1.6; }

  /* TEA */
  .tea-section { padding: 6rem 3rem; background: var(--cream); }
  .tea-inner {
    max-width: 1100px; margin: 0 auto;
    display: grid; grid-template-columns: 1.2fr 1fr;
    gap: 4rem; align-items: center;
  }
  .tea-visual {
    position: relative; height: 420px;
    display: flex; align-items: center; justify-content: center;
  }
  .tea-ring {
    position: absolute; border-radius: 50%;
    border: 1px solid rgba(181,131,42,0.2);
    animation: rotate 20s linear infinite;
  }
  @keyframes rotate {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
  }
  .tea-ring:nth-child(1) { width: 320px; height: 320px; }
  .tea-ring:nth-child(2) { width: 250px; height: 250px; animation-direction: reverse; animation-duration: 15s; border-color: rgba(45,106,79,0.15); }
  .tea-center {
    width: 160px; height: 160px;
    background: linear-gradient(135deg, var(--jade), #40916c);
    border-radius: 50%;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    color: #fff; z-index: 2;
    box-shadow: 0 8px 32px rgba(45,106,79,0.3);
  }
  .tea-center-char {
    font-family: 'Noto Serif SC', serif;
    font-size: 42px; font-weight: 700; line-height: 1;
  }
  .tea-center-sub { font-size: 11px; letter-spacing: 2px; opacity: 0.8; margin-top: 4px; }
  .tea-content .section-tag { text-align: left; }
  .tea-content .section-title { text-align: left; }
  .tea-content .section-line { margin: 1rem 0; }
  .tea-list { margin-top: 2rem; list-style: none; display: flex; flex-direction: column; gap: 1rem; }
  .tea-list li {
    display: flex; align-items: flex-start; gap: 12px;
    font-size: 14px; color: #5a5040; line-height: 1.7;
  }
  .tea-list li::before {
    content: ''; width: 20px; height: 20px; flex-shrink: 0;
    border: 1px solid rgba(45,106,79,0.2); border-radius: 50%;
    display: inline-block; margin-top: 2px;
    background: rgba(45,106,79,0.1);
    background-image: radial-gradient(circle at center, var(--jade) 3px, transparent 3px);
  }

  /* ACUPUNCTURE */
  .acu-section { padding: 6rem 3rem; background: var(--parchment); }
  .acu-grid {
    max-width: 1100px; margin: 3rem auto 0;
    display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.5rem;
  }
  .acu-card {
    border-radius: 16px; overflow: hidden;
    background: var(--cream);
    border: 1px solid rgba(181,131,42,0.12);
    transition: transform 0.3s;
  }
  .acu-card:hover { transform: translateY(-4px); }
  .acu-header {
    padding: 2rem;
    background: linear-gradient(135deg, var(--jade), #40916c);
    color: #fff; position: relative; overflow: hidden;
  }
  .acu-header::after {
    content: ''; position: absolute;
    bottom: -20px; right: -20px;
    width: 80px; height: 80px;
    border-radius: 50%; background: rgba(255,255,255,0.08);
  }
  .acu-number {
    font-family: 'Noto Serif SC', serif;
    font-size: 36px; font-weight: 700;
    color: rgba(255,255,255,0.25); line-height: 1; margin-bottom: 0.5rem;
  }
  .acu-title-en { font-size: 11px; letter-spacing: 3px; opacity: 0.7; margin-bottom: 0.25rem; }
  .acu-title-zh { font-family: 'Noto Serif SC', serif; font-size: 22px; font-weight: 700; letter-spacing: 2px; }
  .acu-body { padding: 1.5rem 2rem; }
  .acu-points { list-style: none; display: flex; flex-direction: column; gap: 8px; }
  .acu-points li {
    font-size: 13px; color: #5a5040;
    padding-left: 16px; position: relative; line-height: 1.6;
  }
  .acu-points li::before {
    content: '·'; position: absolute; left: 0;
    color: var(--gold); font-size: 18px; line-height: 1.2;
  }

  /* BOOKING */
  .booking {
    padding: 6rem 3rem;
    background: var(--ink);
    text-align: center; position: relative; overflow: hidden;
  }
  .booking::before {
    content: '福'; position: absolute;
    left: 50%; top: 50%; transform: translate(-50%,-50%);
    font-family: 'Noto Serif SC', serif;
    font-size: 400px; font-weight: 700;
    color: rgba(255,255,255,0.02); line-height: 1; pointer-events: none;
  }
  .booking-inner { position: relative; z-index: 2; }
  .booking .section-tag { color: var(--gold-light); display: block; margin-bottom: 1rem; }
  .booking .section-title { color: #fff; margin-bottom: 1rem; }
  .booking-sub { color: rgba(255,255,255,0.55); font-size: 15px; margin-bottom: 3rem; letter-spacing: 0.5px; }
  .booking-form {
    display: flex; gap: 1rem; justify-content: center;
    flex-wrap: wrap; max-width: 520px; margin: 0 auto;
  }
  .booking-input {
    background: rgba(255,255,255,0.06);
    border: 1px solid rgba(255,255,255,0.12);
    border-radius: 30px; padding: 14px 22px;
    color: #fff; font-size: 14px;
    font-family: 'Noto Sans SC', sans-serif;
    width: 100%; outline: none; transition: border-color 0.3s;
  }
  .booking-input::placeholder { color: rgba(255,255,255,0.3); }
  .booking-input:focus { border-color: var(--jade-light); }
  .booking-select {
    background: rgba(255,255,255,0.06);
    border: 1px solid rgba(255,255,255,0.12);
    border-radius: 30px; padding: 14px 22px;
    color: rgba(255,255,255,0.7); font-size: 14px;
    font-family: 'Noto Sans SC', sans-serif;
    width: 100%; outline: none; cursor: pointer; appearance: none;
  }
  .booking-select option { background: #1a1208; color: #fff; }
  .booking-form .btn-primary { width: 100%; font-size: 16px; padding: 16px; letter-spacing: 3px; }
  .booking-info {
    margin-top: 3rem;
    display: flex; justify-content: center; gap: 3rem;
    color: rgba(255,255,255,0.4); font-size: 13px; letter-spacing: 1px;
    flex-wrap: wrap;
  }

  /* FOOTER */
  footer {
    background: #110e08; padding: 3rem;
    border-top: 1px solid rgba(255,255,255,0.06);
    display: flex; align-items: center; justify-content: space-between;
    flex-wrap: wrap; gap: 1rem;
  }
  footer .nav-logo { color: var(--jade-light); }
  .footer-copy { font-size: 12px; color: rgba(255,255,255,0.2); letter-spacing: 1px; }
  .footer-links { display: flex; gap: 1.5rem; }
  .footer-links a { font-size: 12px; color: rgba(255,255,255,0.3); text-decoration: none; letter-spacing: 1px; }
  .footer-links a:hover { color: var(--gold-light); }

  /* ANIMATIONS */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .hero-content > * { animation: fadeUp 0.8s both; }
  .hero-tag { animation-delay: 0.1s; }
  .hero-title { animation-delay: 0.2s; }
  .hero-sub { animation-delay: 0.35s; }
  .hero-actions { animation-delay: 0.5s; }
  .hero-stats { animation-delay: 0.65s; }

  /* RESPONSIVE */
  @media (max-width: 768px) {
    nav { padding: 0 1.5rem; }
    .nav-links { display: none; }
    .hero { padding: 90px 1.5rem 3rem; }
    .hero-brush { display: none; }
    .services { padding: 4rem 1.5rem; }
    .phil-inner { grid-template-columns: 1fr; gap: 2rem; }
    .tea-inner { grid-template-columns: 1fr; }
    .tea-visual { height: 260px; }
    .acu-grid { grid-template-columns: 1fr; }
    .booking { padding: 4rem 1.5rem; }
    footer { flex-direction: column; text-align: center; }
  }
</style>
</head>
<body>

<!-- 导航栏 -->
<nav>
  <a class="nav-logo" href="#">草木堂</a>
  <ul class="nav-links">
    <li><a href="#acupuncture">针灸</a></li>
    <li><a href="#services">理疗调理</a></li>
    <li><a href="#philosophy">康养</a></li>
    <li><a href="#tea">饮茶养生</a></li>
    <li><a href="#booking">关于我</a></li>
  </ul>
  <button class="nav-btn" onclick="document.getElementById('booking').scrollIntoView({behavior:'smooth'})">预约问诊</button>
</nav>

<!-- 首页主视觉 -->
<section class="hero">
  <div class="hero-bg"></div>
  <div class="hero-brush">
    <svg viewBox="0 0 600 800" fill="none" preserveAspectRatio="xMidYMid slice">
      <ellipse cx="400" cy="400" rx="280" ry="340" fill="rgba(45,106,79,0.04)" />
      <ellipse cx="350" cy="380" rx="200" ry="260" fill="rgba(181,131,42,0.04)" />
      <path d="M300 150 Q380 200 360 300 Q340 400 280 350 Q200 300 220 220 Q240 140 300 150Z" fill="rgba(45,106,79,0.08)" />
      <path d="M380 200 Q460 260 430 360 Q400 460 340 400 Q280 340 310 260 Q340 180 380 200Z" fill="rgba(82,183,136,0.07)" />
      <path d="M250 280 Q330 330 310 430 Q290 530 220 480 Q150 430 180 340 Q210 250 250 280Z" fill="rgba(181,131,42,0.06)" />
      <path d="M300 600 Q310 500 340 400" stroke="rgba(45,106,79,0.15)" stroke-width="1.5" fill="none"/>
      <path d="M300 600 Q290 500 260 380" stroke="rgba(45,106,79,0.1)" stroke-width="1" fill="none"/>
      <circle cx="420" cy="180" r="4" fill="rgba(181,131,42,0.2)" />
      <circle cx="200" cy="320" r="3" fill="rgba(45,106,79,0.2)" />
      <circle cx="460" cy="420" r="5" fill="rgba(181,131,42,0.15)" />
      <circle cx="180" cy="500" r="3" fill="rgba(45,106,79,0.15)" />
    </svg>
  </div>
  <div class="hero-content">
    <div class="hero-tag">传承千年 · 自然疗愈</div>
    <h1 class="hero-title">
      草木有情<span>身心归和</span>
    </h1>
    <p class="hero-sub">
      融合中医针灸、草药调理、康养理疗与茶道养生，
      以天然之道，养护您的身心健康。
      个人诊所，专注每一位患者的整体调理方案。
    </p>
    <div class="hero-actions">
      <button class="btn-primary" onclick="document.getElementById('booking').scrollIntoView({behavior:'smooth'})">立即预约</button>
      <button class="btn-outline" onclick="document.getElementById('services').scrollIntoView({behavior:'smooth'})">了解服务</button>
    </div>
    <div class="hero-stats">
      <div class="stat-item">
        <div class="stat-num">15+</div>
        <div class="stat-label">年从业经验</div>
      </div>
      <div class="stat-item">
        <div class="stat-num">2000+</div>
        <div class="stat-label">服务患者</div>
      </div>
      <div class="stat-item">
        <div class="stat-num">98%</div>
        <div class="stat-label">好评满意度</div>
      </div>
    </div>
  </div>
</section>

<!-- 服务项目 -->
<section class="services" id="services">
  <div class="section-header">
    <span class="section-tag">SERVICES · 服务项目</span>
    <h2 class="section-title">五方调理 · 全面康养</h2>
    <div class="section-line"></div>
  </div>
  <div class="services-grid">
    <div class="service-card">
      <div class="service-icon">🪡</div>
      <div class="service-name">针灸理疗</div>
      <p class="service-desc">遵循经络学说，以银针刺激穴位，疏通气血，调和阴阳。适用于疼痛管理、神经调节、脏腑功能恢复。</p>
      <div class="service-tags">
        <span class="service-tag">经络针法</span>
        <span class="service-tag">穴位艾灸</span>
        <span class="service-tag">火罐疗法</span>
      </div>
    </div>
    <div class="service-card">
      <div class="service-icon">🌿</div>
      <div class="service-name">草药调理</div>
      <p class="service-desc">辨证论治，根据个人体质配制专属中药方剂。选用道地药材，慢养慢调，从根本改善亚健康状态。</p>
      <div class="service-tags">
        <span class="service-tag">个性配方</span>
        <span class="service-tag">道地药材</span>
        <span class="service-tag">膏方定制</span>
      </div>
    </div>
    <div class="service-card">
      <div class="service-icon">🛁</div>
      <div class="service-name">康养理疗</div>
      <p class="service-desc">融合推拿、药浴、热敷等多种理疗手段，放松筋骨，促进循环，修复损伤，恢复活力与精气神。</p>
      <div class="service-tags">
        <span class="service-tag">推拿正骨</span>
        <span class="service-tag">药浴熏蒸</span>
        <span class="service-tag">刮痧拔罐</span>
      </div>
    </div>
    <div class="service-card">
      <div class="service-icon">🍵</div>
      <div class="service-name">饮茶养生</div>
      <p class="service-desc">依据体质设计个人养生茶方，以茶载药，以茶养性。花草药茶日常饮用，温润脾胃，舒缓情志。</p>
      <div class="service-tags">
        <span class="service-tag">体质茶方</span>
        <span class="service-tag">花草本草</span>
        <span class="service-tag">茶道体验</span>
      </div>
    </div>
    <div class="service-card">
      <div class="service-icon">🧘</div>
      <div class="service-name">整体调养</div>
      <p class="service-desc">身心一体，制定涵盖饮食起居、情志调摄、运动导引的整体方案。从生活方式入手，实现长效康复。</p>
      <div class="service-tags">
        <span class="service-tag">体质评估</span>
        <span class="service-tag">饮食指导</span>
        <span class="service-tag">情志疏导</span>
      </div>
    </div>
    <div class="service-card">
      <div class="service-icon">♾️</div>
      <div class="service-name">偏瘫康复</div>
      <p class="service-desc">针对脑卒中及偏瘫患者，结合针灸、电刺激、推拿与功能训练，促进神经功能重塑，恢复肢体运动。</p>
      <div class="service-tags">
        <span class="service-tag">针灸康复</span>
        <span class="service-tag">肌电辅助</span>
        <span class="service-tag">功能重建</span>
      </div>
    </div>
  </div>
</section>

<!-- 理念 -->
<section class="philosophy" id="philosophy">
  <div class="phil-inner">
    <div class="phil-text">
      <span class="section-tag">PHILOSOPHY · 理念</span>
      <h2 class="section-title">天人合一<br>整体观治</h2>
      <div class="section-line"></div>
      <p class="phil-body">
        中医相信，人体是一个与自然相互感应的有机整体。
        每一次问诊，我都力求洞察您的整体状态——
        不只是症状，而是体质、情志、生活环境的全貌。
        以整体之道，还您身心平和。
      </p>
    </div>
    <div class="phil-pillars">
      <div class="pillar">
        <div class="pillar-char">阴</div>
        <div class="pillar-name">阴阳平衡</div>
        <div class="pillar-desc">调和机体阴阳，恢复自然平衡状态</div>
      </div>
      <div class="pillar">
        <div class="pillar-char">气</div>
        <div class="pillar-name">气血畅通</div>
        <div class="pillar-desc">疏导经络气血，保持流通无阻</div>
      </div>
      <div class="pillar">
        <div class="pillar-char">正</div>
        <div class="pillar-name">扶正祛邪</div>
        <div class="pillar-desc">增强正气，驱除外邪内毒</div>
      </div>
      <div class="pillar">
        <div class="pillar-char">和</div>
        <div class="pillar-name">身心合和</div>
        <div class="pillar-desc">情志与形体同调，内外皆安</div>
      </div>
    </div>
  </div>
</section>

<!-- 饮茶养生 -->
<section class="tea-section" id="tea">
  <div class="tea-inner">
    <div class="tea-visual">
      <div class="tea-ring"></div>
      <div class="tea-ring"></div>
      <div class="tea-center">
        <div class="tea-center-char">茶</div>
        <div class="tea-center-sub">以茶养生</div>
      </div>
    </div>
    <div class="tea-content">
      <span class="section-tag">TEA WELLNESS · 饮茶养生</span>
      <h2 class="section-title">一盏好茶<br>日日调养</h2>
      <div class="section-line"></div>
      <ul class="tea-list">
        <li>根据您的中医体质辨识结果，定制专属每日饮茶方案，让养生融入日常生活</li>
        <li>精选黄芪、枸杞、红枣、玫瑰、薏仁等道地本草，药食同源，安全温和</li>
        <li>提供四季养生茶方：春养肝、夏清暑、秋润燥、冬补肾，顺应节气规律</li>
        <li>茶道体验课程，学习煮茶之道，在宁静中疗愈身心、修养情志</li>
        <li>可邮寄定制茶包，居家也能坚持日常调理，方便持续养护健康</li>
      </ul>
    </div>
  </div>
</section>

<!-- 针灸专项 -->
<section class="acu-section" id="acupuncture">
  <div class="section-header">
    <span class="section-tag">ACUPUNCTURE · 针灸专项</span>
    <h2 class="section-title">针到病除 · 经络之道</h2>
    <div class="section-line"></div>
  </div>
  <div class="acu-grid">
    <div class="acu-card">
      <div class="acu-header">
        <div class="acu-number">01</div>
        <div class="acu-title-en">PAIN RELIEF</div>
        <div class="acu-title-zh">疼痛调理</div>
      </div>
      <div class="acu-body">
        <ul class="acu-points">
          <li>颈肩腰背慢性疼痛</li>
          <li>关节炎与骨关节病变</li>
          <li>头痛偏头痛</li>
          <li>坐骨神经痛</li>
          <li>运动损伤修复</li>
        </ul>
      </div>
    </div>
    <div class="acu-card">
      <div class="acu-header" style="background: linear-gradient(135deg, #7a4f1a, #b5832a)">
        <div class="acu-number">02</div>
        <div class="acu-title-en">INTERNAL CARE</div>
        <div class="acu-title-zh">内科调理</div>
      </div>
      <div class="acu-body">
        <ul class="acu-points">
          <li>失眠多梦、焦虑抑郁</li>
          <li>脾胃虚弱、消化不良</li>
          <li>月经不调、痛经</li>
          <li>免疫力低下体质</li>
          <li>亚健康综合调理</li>
        </ul>
      </div>
    </div>
    <div class="acu-card">
      <div class="acu-header" style="background: linear-gradient(135deg, #6b2020, #c1440e)">
        <div class="acu-number">03</div>
        <div class="acu-title-en">REHABILITATION</div>
        <div class="acu-title-zh">康复疗养</div>
      </div>
      <div class="acu-body">
        <ul class="acu-points">
          <li>脑卒中后遗症康复</li>
          <li>偏瘫肢体功能重建</li>
          <li>面瘫针灸治疗</li>
          <li>神经损伤修复</li>
          <li>术后恢复加速</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- 预约 -->
<section class="booking" id="booking">
  <div class="booking-inner">
    <span class="section-tag">APPOINTMENT · 预约问诊</span>
    <h2 class="section-title">开启您的康养之旅</h2>
    <p class="booking-sub">首次问诊提供免费体质辨识评估，制定个人专属调理方案</p>
    <div class="booking-form">
      <input class="booking-input" type="text" placeholder="您的姓名" id="name" />
      <input class="booking-input" type="tel" placeholder="联系电话" id="phone" />
      <select class="booking-select" id="service">
        <option value="" disabled selected>选择服务项目</option>
        <option>针灸理疗</option>
        <option>草药调理</option>
        <option>康养理疗</option>
        <option>饮茶养生咨询</option>
        <option>偏瘫康复</option>
        <option>整体调养方案</option>
      </select>
      <button class="btn-primary" onclick="submitBooking()">提交预约申请</button>
    </div>
    <div class="booking-info">
      <span>📍 到诊地址请来电确认</span>
      <span>📞 欢迎电话咨询</span>
      <span>⏰ 周一至周六 9:00–18:00</span>
    </div>
  </div>
</section>

<!-- 页脚 -->
<footer>
  <a class="nav-logo" href="#">草木堂</a>
  <div class="footer-copy">© 2025 草木堂中医康养 · 传承自然之道</div>
  <div class="footer-links">
    <a href="#">隐私政策</a>
    <a href="#">服务条款</a>
    <a href="#">联系我们</a>
  </div>
</footer>

<script>
  function submitBooking() {
    var name = document.getElementById('name').value;
    var phone = document.getElementById('phone').value;
    var service = document.getElementById('service').value;
    if (!name || !phone || !service) {
      alert('请填写完整信息后再提交');
      return;
    }
    alert('预约申请已提交！\n姓名：' + name + '\n服务：' + service + '\n我们将在24小时内与您联系确认时间。');
    document.getElementById('name').value = '';
    document.getElementById('phone').value = '';
    document.getElementById('service').value = '';
  }
</script>
</body>
</html># clinic
