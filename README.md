# invisible-money
A tool to help users reconnect with their finances
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>看不见的钱</title>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin/>
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@300;400;500;600&family=Noto+Sans+SC:wght@300;400;500&display=swap" rel="stylesheet"/>
<style>
  :root {
    --cream: #F7F5F0;
    --cream-dark: #EDE9E1;
    --ink: #1A1A18;
    --ink-light: #5A5A54;
    --ink-faint: #9A9A90;
    --green: #2A4A30;
    --green-light: #3D6B45;
    --green-pale: #EBF2EC;
    --white: #FFFFFF;
    --border: rgba(26,26,24,0.10);
    --serif: 'Noto Serif SC', serif;
    --sans: 'Noto Sans SC', sans-serif;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { font-size: 16px; scroll-behavior: smooth; }

  body {
    background: var(--cream);
    color: var(--ink);
    font-family: var(--sans);
    font-weight: 300;
    line-height: 1.7;
    min-height: 100vh;
    overflow-x: hidden;
    -webkit-font-smoothing: antialiased;
  }

  /* ── SCREEN SYSTEM ── */
  .screen {
    display: none;
    min-height: 100vh;
    flex-direction: column;
  }
  .screen.active { display: flex; }

  /* ── ANIMATIONS ── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to   { opacity: 1; transform: translateY(0); }
  }
  @keyframes fadeIn {
    from { opacity: 0; }
    to   { opacity: 1; }
  }
  @keyframes scaleIn {
    from { opacity: 0; transform: scale(0.94); }
    to   { opacity: 1; transform: scale(1); }
  }

  .anim-1 { animation: fadeUp 0.6s ease both; }
  .anim-2 { animation: fadeUp 0.6s 0.12s ease both; }
  .anim-3 { animation: fadeUp 0.6s 0.24s ease both; }
  .anim-4 { animation: fadeUp 0.6s 0.36s ease both; }
  .anim-5 { animation: fadeUp 0.6s 0.48s ease both; }

  /* ── TYPOGRAPHY ── */
  .serif { font-family: var(--serif); }
  .t-display {
    font-family: var(--serif);
    font-size: clamp(2.4rem, 8vw, 4rem);
    font-weight: 400;
    line-height: 1.2;
    letter-spacing: -0.02em;
    color: var(--ink);
  }
  .t-heading {
    font-family: var(--serif);
    font-size: clamp(1.5rem, 5vw, 2.2rem);
    font-weight: 400;
    line-height: 1.35;
    letter-spacing: -0.01em;
  }
  .t-sub {
    font-size: 1.0rem;
    color: var(--ink-light);
    line-height: 1.8;
    font-weight: 300;
  }
  .t-label {
    font-size: 0.75rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--ink-faint);
    font-weight: 400;
  }

  /* ── LAYOUT ── */
  .container {
    width: 100%;
    max-width: 480px;
    margin: 0 auto;
    padding: 0 24px;
  }

  /* ── DIVIDER ── */
  .divider {
    width: 32px;
    height: 1px;
    background: var(--ink);
    margin: 0;
  }
  .divider-center { margin: 0 auto; }

  /* ── BUTTON ── */
  .btn-primary {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    background: var(--ink);
    color: var(--cream);
    border: none;
    border-radius: 100px;
    padding: 16px 40px;
    font-family: var(--sans);
    font-size: 0.95rem;
    font-weight: 400;
    letter-spacing: 0.04em;
    cursor: pointer;
    transition: background 0.2s, transform 0.15s;
    -webkit-tap-highlight-color: transparent;
  }
  .btn-primary:hover { background: var(--green); }
  .btn-primary:active { transform: scale(0.97); }

  .btn-ghost {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    background: transparent;
    color: var(--ink-light);
    border: none;
    font-family: var(--sans);
    font-size: 0.85rem;
    font-weight: 300;
    cursor: pointer;
    padding: 8px 0;
    transition: color 0.2s;
    -webkit-tap-highlight-color: transparent;
  }
  .btn-ghost:hover { color: var(--ink); }

  /* ── HOME SCREEN ── */
  #screen-home {
    align-items: center;
    justify-content: space-between;
    padding: 0;
  }

  .home-top {
    width: 100%;
    max-width: 480px;
    margin: 0 auto;
    padding: 80px 28px 0;
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: center;
    gap: 28px;
  }

  .home-label { margin-bottom: 8px; }

  .home-headline {
    font-family: var(--serif);
    font-size: clamp(3rem, 12vw, 5rem);
    font-weight: 300;
    line-height: 1.1;
    letter-spacing: -0.03em;
  }

  .home-tagline {
    font-size: 1.05rem;
    color: var(--ink-light);
    line-height: 1.9;
    font-weight: 300;
    border-left: 2px solid var(--green);
    padding-left: 16px;
  }

  .home-bottom {
    width: 100%;
    max-width: 480px;
    margin: 0 auto;
    padding: 40px 28px 64px;
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  .time-badge {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    background: var(--green-pale);
    color: var(--green);
    border-radius: 100px;
    padding: 6px 14px;
    font-size: 0.8rem;
    font-weight: 400;
    letter-spacing: 0.02em;
    width: fit-content;
  }

  .time-dot {
    width: 6px; height: 6px;
    border-radius: 50%;
    background: var(--green);
  }

  /* ── GOAL SCREEN ── */
  #screen-goal {
    align-items: stretch;
  }

  .screen-inner {
    display: flex;
    flex-direction: column;
    flex: 1;
    max-width: 480px;
    width: 100%;
    margin: 0 auto;
    padding: 60px 24px 48px;
    gap: 40px;
  }

  .goal-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
  }

  .goal-card {
    border: 1.5px solid var(--border);
    border-radius: 16px;
    padding: 20px 16px;
    background: var(--white);
    cursor: pointer;
    transition: border-color 0.2s, background 0.2s, transform 0.15s;
    display: flex;
    flex-direction: column;
    gap: 8px;
    -webkit-tap-highlight-color: transparent;
  }
  .goal-card:hover { border-color: rgba(26,26,24,0.3); transform: translateY(-1px); }
  .goal-card.selected {
    border-color: var(--green);
    background: var(--green-pale);
  }

  .goal-icon {
    font-size: 1.4rem;
    line-height: 1;
  }
  .goal-name {
    font-size: 0.9rem;
    font-weight: 400;
    color: var(--ink);
  }

  /* ── QUESTION SCREEN ── */
  #screen-quiz {
    align-items: stretch;
  }

  .quiz-header {
    padding: 24px 24px 0;
    max-width: 480px;
    width: 100%;
    margin: 0 auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .progress-bar-wrap {
    flex: 1;
    height: 2px;
    background: var(--cream-dark);
    border-radius: 2px;
    overflow: hidden;
    margin: 0 16px;
  }
  .progress-bar-fill {
    height: 100%;
    background: var(--ink);
    border-radius: 2px;
    transition: width 0.4s ease;
  }

  .quiz-inner {
    flex: 1;
    display: flex;
    flex-direction: column;
    max-width: 480px;
    width: 100%;
    margin: 0 auto;
    padding: 40px 24px 48px;
    gap: 32px;
  }

  .question-block {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  .q-num {
    font-size: 0.72rem;
    letter-spacing: 0.16em;
    color: var(--green);
    font-weight: 400;
    text-transform: uppercase;
  }

  .q-text {
    font-family: var(--serif);
    font-size: clamp(1.25rem, 4.5vw, 1.5rem);
    font-weight: 400;
    line-height: 1.55;
    color: var(--ink);
  }

  .q-note {
    font-size: 0.82rem;
    color: var(--ink-faint);
    line-height: 1.7;
    font-weight: 300;
  }

  .options-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .option-btn {
    width: 100%;
    text-align: left;
    background: var(--white);
    border: 1.5px solid var(--border);
    border-radius: 14px;
    padding: 16px 20px;
    font-family: var(--sans);
    font-size: 0.9rem;
    font-weight: 300;
    color: var(--ink);
    cursor: pointer;
    transition: border-color 0.2s, background 0.2s, transform 0.15s;
    display: flex;
    align-items: center;
    gap: 14px;
    -webkit-tap-highlight-color: transparent;
  }
  .option-btn:hover { border-color: rgba(26,26,24,0.3); transform: translateY(-1px); }
  .option-btn.selected {
    border-color: var(--ink);
    background: var(--ink);
    color: var(--cream);
  }

  .option-letter {
    width: 24px;
    height: 24px;
    border-radius: 50%;
    border: 1px solid currentColor;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 0.72rem;
    flex-shrink: 0;
    opacity: 0.6;
  }

  .quiz-footer {
    max-width: 480px;
    width: 100%;
    margin: 0 auto;
    padding: 0 24px 40px;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  /* ── RESULT SCREEN ── */
  #screen-result {
    display: none;
    flex-direction: column;
    align-items: stretch;
    background: var(--cream);
  }

  /* RESULT sections */
  .result-section {
    width: 100%;
    max-width: 480px;
    margin: 0 auto;
    padding: 72px 24px;
    display: flex;
    flex-direction: column;
    gap: 36px;
  }

  .result-section + .result-section {
    border-top: 1px solid var(--cream-dark);
  }

  /* Section 1 - shock */
  .amount-display {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  .amount-figure {
    font-family: var(--serif);
    font-size: clamp(2.6rem, 11vw, 4.5rem);
    font-weight: 300;
    letter-spacing: -0.03em;
    line-height: 1;
    color: var(--ink);
  }

  .amount-label {
    font-size: 0.85rem;
    color: var(--ink-faint);
    font-weight: 300;
  }

  .equiv-cards {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .equiv-card {
    background: var(--white);
    border-radius: 14px;
    padding: 16px 20px;
    display: flex;
    align-items: center;
    gap: 16px;
    border: 1px solid var(--border);
  }

  .equiv-icon-wrap {
    width: 36px;
    height: 36px;
    border-radius: 10px;
    background: var(--green-pale);
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }

  .equiv-icon-wrap svg {
    width: 16px;
    height: 16px;
    stroke: var(--green);
    fill: none;
    stroke-width: 1.5;
  }

  .equiv-text {
    font-size: 0.88rem;
    color: var(--ink-light);
    font-weight: 300;
  }

  .equiv-text strong {
    color: var(--ink);
    font-weight: 500;
    display: block;
    font-size: 0.95rem;
  }

  /* Section 2 - leak types */
  .leak-list {
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  .leak-item {
    display: flex;
    align-items: flex-start;
    gap: 16px;
    padding: 20px;
    background: var(--white);
    border-radius: 16px;
    border: 1px solid var(--border);
  }

  .leak-rank {
    font-family: var(--serif);
    font-size: 0.75rem;
    color: var(--ink-faint);
    flex-shrink: 0;
    padding-top: 2px;
  }

  .leak-rank.rank-1 { color: var(--ink); font-weight: 500; }

  .leak-content { flex: 1; }

  .leak-name {
    font-size: 0.95rem;
    font-weight: 500;
    color: var(--ink);
    margin-bottom: 4px;
  }

  .leak-desc {
    font-size: 0.8rem;
    color: var(--ink-faint);
    line-height: 1.7;
    font-weight: 300;
  }

  .leak-bar-wrap {
    height: 3px;
    background: var(--cream-dark);
    border-radius: 3px;
    margin-top: 12px;
    overflow: hidden;
  }

  .leak-bar {
    height: 100%;
    background: var(--green);
    border-radius: 3px;
  }

  /* Section 3 - personality */
  .personality-card {
    background: var(--ink);
    color: var(--cream);
    border-radius: 20px;
    padding: 28px 24px;
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  .personality-tag {
    font-size: 0.7rem;
    letter-spacing: 0.14em;
    color: rgba(247,245,240,0.45);
    text-transform: uppercase;
    font-weight: 400;
  }

  .personality-name {
    font-family: var(--serif);
    font-size: 1.6rem;
    font-weight: 400;
    line-height: 1.2;
  }

  .personality-desc {
    font-size: 0.88rem;
    line-height: 1.85;
    color: rgba(247,245,240,0.7);
    font-weight: 300;
    padding-top: 4px;
  }

  .sub-personality-card {
    background: var(--white);
    border-radius: 16px;
    padding: 20px;
    border: 1px solid var(--border);
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  .awareness-score {
    background: var(--green-pale);
    border-radius: 16px;
    padding: 20px;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .awareness-left {}

  .awareness-num {
    font-family: var(--serif);
    font-size: 2.4rem;
    font-weight: 300;
    color: var(--green);
    line-height: 1;
  }

  .awareness-label {
    font-size: 0.8rem;
    color: var(--green-light);
    margin-top: 4px;
  }

  .awareness-rating {
    font-size: 0.85rem;
    color: var(--green);
    font-weight: 500;
    background: rgba(42,74,48,0.1);
    padding: 6px 14px;
    border-radius: 100px;
  }

  /* Section 4 - hope */
  .hope-big {
    font-family: var(--serif);
    font-size: clamp(1.8rem, 7vw, 2.8rem);
    font-weight: 300;
    line-height: 1.3;
    letter-spacing: -0.02em;
  }

  .hope-amount-card {
    background: var(--white);
    border-radius: 16px;
    padding: 24px;
    border: 1px solid var(--border);
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  .hope-amount {
    font-family: var(--serif);
    font-size: 2rem;
    font-weight: 400;
    color: var(--green);
  }

  .goal-chip {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    background: var(--green-pale);
    color: var(--green);
    border-radius: 100px;
    padding: 8px 16px;
    font-size: 0.85rem;
    font-weight: 400;
    width: fit-content;
  }

  /* Section 5 - coming soon */
  .coming-cards {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
  }

  .coming-card {
    background: var(--white);
    border-radius: 16px;
    padding: 24px 18px;
    border: 1px solid var(--border);
    display: flex;
    flex-direction: column;
    gap: 10px;
    opacity: 0.85;
  }

  .coming-title {
    font-family: var(--serif);
    font-size: 0.95rem;
    font-weight: 400;
    line-height: 1.4;
    color: var(--ink);
  }

  .coming-subtitle {
    font-size: 0.75rem;
    color: var(--ink-faint);
    font-weight: 300;
    line-height: 1.6;
  }

  .coming-badge {
    display: inline-flex;
    align-items: center;
    background: var(--cream-dark);
    color: var(--ink-faint);
    border-radius: 100px;
    padding: 4px 10px;
    font-size: 0.7rem;
    width: fit-content;
    margin-top: auto;
  }

  .result-footer {
    padding: 24px;
    max-width: 480px;
    width: 100%;
    margin: 0 auto;
    text-align: center;
  }

  .restart-btn {
    font-family: var(--sans);
    font-size: 0.82rem;
    color: var(--ink-faint);
    background: none;
    border: none;
    cursor: pointer;
    padding: 8px;
    transition: color 0.2s;
    letter-spacing: 0.04em;
  }
  .restart-btn:hover { color: var(--ink); }

  /* ── BACK CHEVRON ── */
  .back-chevron {
    display: inline-block;
    width: 8px;
    height: 8px;
    border-left: 1.5px solid currentColor;
    border-bottom: 1.5px solid currentColor;
    transform: rotate(45deg);
    margin-right: 2px;
  }

  /* nav bar top */
  .nav-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 20px 24px 0;
    max-width: 480px;
    width: 100%;
    margin: 0 auto;
  }

  .nav-brand {
    font-family: var(--serif);
    font-size: 0.9rem;
    color: var(--ink-faint);
    font-weight: 300;
  }

  /* ── DECORATIVE RULE ── */
  .section-rule {
    width: 100%;
    height: 1px;
    background: var(--cream-dark);
  }

</style>
</head>
<body>

<!-- ══════════════════════════════════════ -->
<!-- SCREEN 0 — HOME                        -->
<!-- ══════════════════════════════════════ -->
<section id="screen-home" class="screen active">
  <div class="home-top">
    <div>
      <div class="t-label home-label anim-1">金钱感知测试</div>
      <h1 class="home-headline anim-2">看不见<br/>的钱</h1>
    </div>
    <p class="home-tagline anim-3">我们失去的从来不是钱。<br/>而是对钱离开的感知。</p>
  </div>
  <div class="home-bottom anim-4">
    <div class="time-badge">
      <div class="time-dot"></div>
      约 60 秒完成
    </div>
    <button class="btn-primary" onclick="goToGoal()" style="width:100%; padding:18px;">
      开始测试
    </button>
  </div>
</section>

<!-- ══════════════════════════════════════ -->
<!-- SCREEN 1 — GOAL                        -->
<!-- ══════════════════════════════════════ -->
<section id="screen-goal" class="screen">
  <div class="nav-bar">
    <button class="btn-ghost" onclick="goTo('screen-home')">
      <span class="back-chevron"></span> 返回
    </button>
    <span class="nav-brand">看不见的钱</span>
  </div>
  <div class="screen-inner">
    <div class="anim-1">
      <div class="t-label" style="margin-bottom:12px">第一步</div>
      <h2 class="t-heading">如果留住这些看不见的钱，<br/>你最希望把它用在哪里？</h2>
    </div>
    <div class="goal-grid anim-2" id="goal-grid">
      <button class="goal-card" data-goal="travel" onclick="selectGoal(this)">
        <div class="goal-icon">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07A19.5 19.5 0 013.07 8.81 19.79 19.79 0 01.01 2.23 2 2 0 012 .04h3a2 2 0 012 1.72c.127.96.361 1.903.7 2.81a2 2 0 01-.45 2.11L6.09 7.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0122 14.9v2.02z"/></svg>
        </div>
        <div class="goal-name">旅行</div>
      </button>
      <button class="goal-card" data-goal="learning" onclick="selectGoal(this)">
        <div class="goal-icon">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4"><path d="M2 3h6a4 4 0 014 4v14a3 3 0 00-3-3H2z"/><path d="M22 3h-6a4 4 0 00-4 4v14a3 3 0 013-3h7z"/></svg>
        </div>
        <div class="goal-name">学习</div>
      </button>
      <button class="goal-card" data-goal="hobby" onclick="selectGoal(this)">
        <div class="goal-icon">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4"><circle cx="12" cy="12" r="10"/><polygon points="10 8 16 12 10 16 10 8"/></svg>
        </div>
        <div class="goal-name">兴趣爱好</div>
      </button>
      <button class="goal-card" data-goal="moving" onclick="selectGoal(this)">
        <div class="goal-icon">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4"><path d="M3 9l9-7 9 7v11a2 2 0 01-2 2H5a2 2 0 01-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/></svg>
        </div>
        <div class="goal-name">搬家/租房</div>
      </button>
      <button class="goal-card" data-goal="saving" onclick="selectGoal(this)">
        <div class="goal-icon">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/></svg>
        </div>
        <div class="goal-name">储蓄</div>
      </button>
      <button class="goal-card" data-goal="future" onclick="selectGoal(this)">
        <div class="goal-icon">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4"><path d="M20.84 4.61a5.5 5.5 0 00-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 00-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 000-7.78z"/></svg>
        </div>
        <div class="goal-name">给未来的自己</div>
      </button>
    </div>
    <div class="anim-3">
      <button class="btn-primary" id="goal-next-btn" onclick="goToQuiz()" style="width:100%; padding:18px; opacity:0.3; pointer-events:none;" disabled>
        下一步
      </button>
    </div>
  </div>
</section>

<!-- ══════════════════════════════════════ -->
<!-- SCREEN 2 — QUIZ                        -->
<!-- ══════════════════════════════════════ -->
<section id="screen-quiz" class="screen">
  <div class="quiz-header">
    <button class="btn-ghost" onclick="prevQuestion()">
      <span class="back-chevron"></span>
    </button>
    <div class="progress-bar-wrap">
      <div class="progress-bar-fill" id="progress-fill" style="width:0%"></div>
    </div>
    <span class="t-label" id="q-counter">1 / 8</span>
  </div>

  <div class="quiz-inner" id="quiz-inner">
    <!-- injected by JS -->
  </div>

  <div class="quiz-footer">
    <div></div>
    <button class="btn-primary" id="quiz-next-btn" onclick="nextQuestion()" style="opacity:0.3; pointer-events:none;" disabled>
      下一题
    </button>
  </div>
</section>

<!-- ══════════════════════════════════════ -->
<!-- SCREEN 3 — RESULT                      -->
<!-- ══════════════════════════════════════ -->
<section id="screen-result" class="screen">

  <!-- SECTION 1: SHOCK -->
  <div class="result-section" style="padding-top:80px;">
    <div class="anim-1">
      <div class="t-label" style="margin-bottom:16px">你的测试结果</div>
      <div class="t-sub" style="margin-bottom:16px">我一年有</div>
      <div class="amount-figure" id="res-amount">¥15,000~30,000</div>
      <div class="amount-label" style="margin-top:8px">看不见的钱</div>
    </div>
    <p class="t-sub anim-2">这是你每年可能忽略的消费。</p>
    <div class="equiv-cards anim-3" id="equiv-cards">
      <!-- injected -->
    </div>
  </div>

  <!-- SECTION 2: AWARENESS -->
  <div class="result-section">
    <div>
      <div class="t-label" style="margin-bottom:12px">钱的流失轨迹</div>
      <h3 class="t-heading">你的钱最容易在<br/>哪些时刻离开你</h3>
    </div>
    <div class="leak-list" id="leak-list">
      <!-- injected -->
    </div>
  </div>

  <!-- SECTION 3: PERSONALITY -->
  <div class="result-section">
    <div>
      <div class="t-label" style="margin-bottom:12px">消费人格</div>
      <h3 class="t-heading">你的消费方式，<br/>有一个名字。</h3>
    </div>
    <div class="personality-card" id="main-personality">
      <!-- injected -->
    </div>
    <div class="sub-personality-card" id="sub-personality">
      <!-- injected -->
    </div>
    <div class="awareness-score" id="awareness-score">
      <!-- injected -->
    </div>
  </div>

  <!-- SECTION 4: HOPE -->
  <div class="result-section">
    <div>
      <div class="t-label" style="margin-bottom:12px">好消息</div>
      <div class="hope-big" id="hope-heading">这些钱并没有消失。<br/>它只是流向了你没有注意到的地方。</div>
    </div>
    <div class="hope-amount-card">
      <div class="t-label" style="margin-bottom:8px">如果留住其中 20%，你明年将多留下</div>
      <div class="hope-amount" id="hope-amount">¥3,000+</div>
    </div>
    <div class="goal-chip" id="goal-chip">
      <!-- injected -->
    </div>
  </div>

  <!-- SECTION 5: COMING SOON -->
  <div class="result-section">
    <div>
      <div class="t-label" style="margin-bottom:12px">即将上线</div>
      <h3 class="t-heading">下一步</h3>
    </div>
    <div class="coming-cards">
      <div class="coming-card">
        <div class="coming-title">我该不该买</div>
        <div class="coming-subtitle">购物前的冷静室</div>
        <div class="coming-badge">敬请期待</div>
      </div>
      <div class="coming-card">
        <div class="coming-title">守住的钱</div>
        <div class="coming-subtitle">记录那些你没有买下来的东西</div>
        <div class="coming-badge">敬请期待</div>
      </div>
    </div>
  </div>

  <div class="result-footer">
    <button class="restart-btn" onclick="restart()">重新测试</button>
  </div>

</section>

<script>
// ════════════════════════════════════════
// DATA
// ════════════════════════════════════════

const QUESTIONS = [
  {
    id: 1,
    num: 'Q1',
    text: '过去7天，你有多少次说过："反正也不贵。"然后完成了一次消费？',
    note: '',
    options: [
      { letter: 'A', text: '几乎没有' },
      { letter: 'B', text: '1-3次' },
      { letter: 'C', text: '4-7次' },
      { letter: 'D', text: '8次以上' }
    ]
  },
  {
    id: 2,
    num: 'Q2',
    text: '当你觉得累、压力大或心情不好时，你会通过消费来奖励自己吗？',
    note: '奶茶、咖啡、小零食、网购等',
    options: [
      { letter: 'A', text: '几乎不会' },
      { letter: 'B', text: '偶尔' },
      { letter: 'C', text: '经常' },
      { letter: 'D', text: '非常频繁' }
    ]
  },
  {
    id: 3,
    num: 'Q3',
    text: '为了省时间或图方便，你平均每周会花几次钱？',
    note: '外卖、打车、即时配送、跑腿等',
    options: [
      { letter: 'A', text: '几乎没有' },
      { letter: 'B', text: '1-3次' },
      { letter: 'C', text: '4-7次' },
      { letter: 'D', text: '8次以上' }
    ]
  },
  {
    id: 4,
    num: 'Q4',
    text: '你有多少个正在自动扣费，但平时很少主动想起的订阅？',
    note: '音乐、视频、云盘、AI工具等',
    options: [
      { letter: 'A', text: '没有' },
      { letter: 'B', text: '1-2个' },
      { letter: 'C', text: '3-5个' },
      { letter: 'D', text: '6个以上' }
    ]
  },
  {
    id: 5,
    num: 'Q5',
    text: '刷短视频、直播或社交媒体时，你多久会被种草一次？',
    note: '',
    options: [
      { letter: 'A', text: '几乎不会' },
      { letter: 'B', text: '偶尔' },
      { letter: 'C', text: '经常' },
      { letter: 'D', text: '几乎每周都有' }
    ]
  },
  {
    id: 6,
    num: 'Q6',
    text: '如果让你回忆过去7天的消费，你觉得自己能记住多少？',
    note: '',
    options: [
      { letter: 'A', text: '90%以上' },
      { letter: 'B', text: '一半左右' },
      { letter: 'C', text: '不到三分之一' },
      { letter: 'D', text: '几乎记不住' }
    ]
  },
  {
    id: 7,
    num: 'Q7',
    text: '如果看到一个很喜欢的东西，但今天不买也不会影响生活，你通常会？',
    note: '',
    options: [
      { letter: 'A', text: '放进购物车，过几天再决定' },
      { letter: 'B', text: '等有需要的时候再买' },
      { letter: 'C', text: '喜欢的话大概率会买' },
      { letter: 'D', text: '经常买完才开始思考值不值得' }
    ]
  },
  {
    id: 8,
    num: 'Q8',
    text: '你是否有过这样的经历：买一个东西时觉得"以后我一定会经常用它"，但买回来后几乎没怎么用过？',
    note: '榨汁机、Kindle、课程、健身卡、摄影器材',
    options: [
      { letter: 'A', text: '几乎没有' },
      { letter: 'B', text: '偶尔' },
      { letter: 'C', text: '经常' },
      { letter: 'D', text: '非常符合我' }
    ]
  }
];

const LEAK_NAMES = {
  A: '为方便买单',
  B: '小奖励消费',
  C: '无感知消费',
  D: '被种草消费',
  E: '为理想中的自己买单'
};

const LEAK_DESC = {
  A: '你经常为节省时间和精力付出额外费用，这是一种隐性成本。',
  B: '用消费来照顾情绪，是最温柔的漏钱方式，也是最难察觉的。',
  C: '订阅、自动续费、小额支出——钱悄悄地走了，你几乎不会回头看。',
  D: '内容种草让你产生需求，购买发生得比决定还要快。',
  E: '你买下的是一个版本的自己，但那个自己需要习惯，不只是商品。'
};

const PERSONALITY_NAMES = {
  A: '便利至上型',
  B: '情绪买单型',
  C: '小漏勺型',
  D: '指纹支付型',
  E: '理想自我型',
  MEMBER: '会员养成型'
};

const PERSONALITY_DESC = {
  A: '你经常在为时间买单。方便本身也是一种价值。',
  B: '你买的不是东西，而是一种感受。消费是你照顾自己的方式之一。',
  C: '你的钱不是一下子没的，而是一点一点漏掉的。你很少冲动消费，但总觉得："我最近没买什么啊。"',
  D: '付款速度比思考速度快一点。很多消费发生得太自然，等反应过来时，订单已经生成了。',
  E: '你买的往往不是商品，而是期待中的自己。商品可以买回来，习惯却不能。',
  MEMBER: '你花钱的方式很安静。自动续费往往比想象中更容易被忽略。'
};

const GOAL_LABELS = {
  travel: '旅行基金',
  learning: '学习基金',
  hobby: '兴趣基金',
  moving: '租房/搬家基金',
  saving: '储蓄目标',
  future: '给未来自己的礼物'
};

const GOAL_EQUIV = {
  travel: { label: '次旅行', unit: 3500 },
  learning: { label: '门精品课程', unit: 1200 },
  hobby: { label: '个兴趣基金', unit: 2000 },
  moving: { label: '个月租金', unit: 3000 },
  saving: { label: '个月储蓄', unit: 2500 },
  future: { label: '份未来礼物', unit: 1500 }
};

const AMOUNT_RANGES = [
  { max: 6,  label: '¥8,000 ~ ¥15,000', mid: 11500 },
  { max: 12, label: '¥15,000 ~ ¥30,000', mid: 22500 },
  { max: 18, label: '¥30,000 ~ ¥50,000', mid: 40000 },
  { max: 99, label: '¥50,000 ~ ¥80,000', mid: 65000 }
];

// ════════════════════════════════════════
// STATE
// ════════════════════════════════════════
let selectedGoal = null;
let currentQ = 0;
let answers = new Array(8).fill(null); // 'A','B','C','D'

// ════════════════════════════════════════
// NAVIGATION
// ════════════════════════════════════════
function goTo(id) {
  document.querySelectorAll('.screen').forEach(s => {
    s.classList.remove('active');
    s.style.display = '';
  });
  const target = document.getElementById(id);
  target.classList.add('active');
  target.style.display = 'flex';
  window.scrollTo(0, 0);
}

function goToGoal() { goTo('screen-goal'); }

function selectGoal(el) {
  document.querySelectorAll('.goal-card').forEach(c => c.classList.remove('selected'));
  el.classList.add('selected');
  selectedGoal = el.dataset.goal;
  const btn = document.getElementById('goal-next-btn');
  btn.style.opacity = '1';
  btn.style.pointerEvents = 'auto';
  btn.disabled = false;
}

function goToQuiz() {
  currentQ = 0;
  answers = new Array(8).fill(null);
  renderQuestion();
  goTo('screen-quiz');
}

function prevQuestion() {
  if (currentQ === 0) { goTo('screen-goal'); return; }
  currentQ--;
  renderQuestion();
}

function nextQuestion() {
  if (answers[currentQ] === null) return;
  if (currentQ < 7) {
    currentQ++;
    renderQuestion();
  } else {
    computeAndShowResult();
  }
}

// ════════════════════════════════════════
// QUIZ RENDER
// ════════════════════════════════════════
function renderQuestion() {
  const q = QUESTIONS[currentQ];
  const chosen = answers[currentQ];

  // progress
  const pct = (currentQ / 8) * 100;
  document.getElementById('progress-fill').style.width = pct + '%';
  document.getElementById('q-counter').textContent = (currentQ + 1) + ' / 8';

  // next btn
  const nxtBtn = document.getElementById('quiz-next-btn');
  if (chosen !== null) {
    nxtBtn.style.opacity = '1';
    nxtBtn.style.pointerEvents = 'auto';
    nxtBtn.disabled = false;
  } else {
    nxtBtn.style.opacity = '0.3';
    nxtBtn.style.pointerEvents = 'none';
    nxtBtn.disabled = true;
  }
  nxtBtn.textContent = currentQ === 7 ? '查看结果' : '下一题';

  const inner = document.getElementById('quiz-inner');
  inner.innerHTML = '';

  // question block
  const qBlock = document.createElement('div');
  qBlock.className = 'question-block anim-1';
  qBlock.innerHTML = `
    <div class="q-num">${q.num}</div>
    <div class="q-text">${q.text}</div>
    ${q.note ? `<div class="q-note">${q.note}</div>` : ''}
  `;
  inner.appendChild(qBlock);

  // options
  const optList = document.createElement('div');
  optList.className = 'options-list anim-2';
  q.options.forEach(opt => {
    const btn = document.createElement('button');
    btn.className = 'option-btn' + (chosen === opt.letter ? ' selected' : '');
    btn.innerHTML = `<span class="option-letter">${opt.letter}</span><span>${opt.text}</span>`;
    btn.onclick = () => selectOption(opt.letter);
    optList.appendChild(btn);
  });
  inner.appendChild(optList);
}

function selectOption(letter) {
  answers[currentQ] = letter;
  // update UI
  document.querySelectorAll('.option-btn').forEach(btn => {
    btn.classList.remove('selected');
  });
  document.querySelectorAll('.option-btn').forEach(btn => {
    if (btn.querySelector('.option-letter').textContent === letter) {
      btn.classList.add('selected');
    }
  });
  const nxtBtn = document.getElementById('quiz-next-btn');
  nxtBtn.style.opacity = '1';
  nxtBtn.style.pointerEvents = 'auto';
  nxtBtn.disabled = false;

  // auto advance after short delay
  setTimeout(() => { nextQuestion(); }, 500);
}

// ════════════════════════════════════════
// SCORING
// ════════════════════════════════════════
function computeAndShowResult() {
  // Dimension scores: A B C D E
  const scores = { A: 0, B: 0, C: 0, D: 0, E: 0 };

  // Q1 — C → C+3
  if (answers[0] === 'C') scores.C += 3;
  if (answers[0] === 'D') scores.C += 4; // heavier for D

  // Q2 — B → B+3
  if (answers[1] === 'B') scores.B += 3;
  if (answers[1] === 'C') scores.B += 4;
  if (answers[1] === 'D') scores.B += 5;

  // Q3 — A → A+3 (means inverse: more convenience = more A)
  if (answers[2] === 'B') scores.A += 2;
  if (answers[2] === 'C') scores.A += 3;
  if (answers[2] === 'D') scores.A += 4;

  // Q4 — C → C+3
  if (answers[3] === 'B') scores.C += 1;
  if (answers[3] === 'C') scores.C += 3;
  if (answers[3] === 'D') scores.C += 4;

  // Q5 — D → D+3
  if (answers[4] === 'B') scores.D += 1;
  if (answers[4] === 'C') scores.D += 2;
  if (answers[4] === 'D') scores.D += 3;

  // Q6 — C → C+4
  if (answers[5] === 'C') scores.C += 4;
  if (answers[5] === 'D') scores.C += 5;

  // Q7 — D+2, B+1 (impulse or planning)
  if (answers[6] === 'A') scores.E += 1;
  if (answers[6] === 'C') scores.D += 2;
  if (answers[6] === 'D') scores.D += 3;

  // Q8 — E+4
  if (answers[7] === 'B') scores.E += 2;
  if (answers[7] === 'C') scores.E += 3;
  if (answers[7] === 'D') scores.E += 4;

  // Sort dimensions
  const ranked = Object.entries(scores).sort((a, b) => b[1] - a[1]);
  const top1 = ranked[0][0];
  const top2 = ranked[1][0];

  // Special rule: if Q4 >= C and C is top dimension → MEMBER
  let mainPersonality = top1;
  const q4GtC = ['C', 'D'].includes(answers[3]);
  if (q4GtC && top1 === 'C') {
    mainPersonality = 'MEMBER';
  }

  // Total score for amount
  const totalScore = Object.values(scores).reduce((s, v) => s + v, 0);

  // Amount range
  let amountRange = AMOUNT_RANGES[AMOUNT_RANGES.length - 1];
  for (const range of AMOUNT_RANGES) {
    if (totalScore <= range.max) { amountRange = range; break; }
  }

  // Money awareness score
  const q1Val = ['A','B','C','D'].indexOf(answers[0]); // 0-3
  const q4Val = ['A','B','C','D'].indexOf(answers[3]);
  const q6Val = ['A','B','C','D'].indexOf(answers[5]);
  const awarenessScore = Math.max(0, 100 - q1Val * 5 - q4Val * 5 - q6Val * 10);

  // Top 3 leaks
  const top3 = ranked.slice(0, 3).map(r => r[0]);

  renderResult({
    amountRange,
    mainPersonality,
    subPersonality: top2,
    top3Leaks: top3,
    awarenessScore,
    goal: selectedGoal
  });
}

// ════════════════════════════════════════
// RESULT RENDER
// ════════════════════════════════════════
function renderResult({ amountRange, mainPersonality, subPersonality, top3Leaks, awarenessScore, goal }) {
  // Amount
  document.getElementById('res-amount').textContent = amountRange.label;

  // Equiv cards
  const equiv = GOAL_EQUIV[goal] || GOAL_EQUIV['travel'];
  const count1 = Math.floor(amountRange.mid * 0.2 / equiv.unit) || 1;
  const count2 = Math.floor(amountRange.mid * 0.3 / equiv.unit) || 1;
  const count3 = Math.floor(amountRange.mid / 2500) || 3;

  const equivEl = document.getElementById('equiv-cards');
  equivEl.innerHTML = `
    <div class="t-label" style="margin-bottom:4px">相当于</div>
    <div class="equiv-card">
      ${svgIcon('plane')}
      <div class="equiv-text"><strong>${count1} ${equiv.label}</strong>以你的目标换算</div>
    </div>
    <div class="equiv-card">
      ${svgIcon('savings')}
      <div class="equiv-text"><strong>${count3} 个月</strong>额外储蓄空间</div>
    </div>
  `;

  // Leak list
  const leakEl = document.getElementById('leak-list');
  const ranks = ['第一', '第二', '第三'];
  leakEl.innerHTML = top3Leaks.map((key, i) => `
    <div class="leak-item">
      <div class="leak-rank ${i === 0 ? 'rank-1' : ''}">${ranks[i]}</div>
      <div class="leak-content">
        <div class="leak-name">${LEAK_NAMES[key]}</div>
        <div class="leak-desc">${LEAK_DESC[key]}</div>
        <div class="leak-bar-wrap">
          <div class="leak-bar" style="width:${100 - i * 28}%"></div>
        </div>
      </div>
    </div>
  `).join('');

  // Main personality
  const mainKey = mainPersonality;
  document.getElementById('main-personality').innerHTML = `
    <div class="personality-tag">主人格</div>
    <div class="personality-name">${PERSONALITY_NAMES[mainKey]}</div>
    <div class="personality-desc">${PERSONALITY_DESC[mainKey]}</div>
  `;

  // Sub personality
  const subKey = subPersonality;
  document.getElementById('sub-personality').innerHTML = `
    <div class="t-label" style="margin-bottom:6px">副人格</div>
    <div style="font-size:0.95rem; font-weight:500; color:var(--ink)">${PERSONALITY_NAMES[subKey]}</div>
    <div style="font-size:0.82rem; color:var(--ink-faint); font-weight:300; line-height:1.7; margin-top:4px">${PERSONALITY_DESC[subKey]}</div>
  `;

  // Awareness
  let awarenessRating = '需要关注';
  if (awarenessScore >= 80) awarenessRating = '优秀';
  else if (awarenessScore >= 60) awarenessRating = '良好';
  else if (awarenessScore >= 40) awarenessRating = '偏低';

  document.getElementById('awareness-score').innerHTML = `
    <div class="awareness-left">
      <div class="awareness-num">${awarenessScore}</div>
      <div class="awareness-label">金钱感知力</div>
    </div>
    <div class="awareness-rating">${awarenessRating}</div>
  `;

  // Hope
  const saved = Math.round(amountRange.mid * 0.2 / 1000) * 1000;
  const savedStr = saved >= 10000 ? `¥${(saved/10000).toFixed(1)}万` : `¥${saved.toLocaleString()}`;
  document.getElementById('hope-amount').textContent = savedStr;

  const goalLabel = GOAL_LABELS[goal] || '目标基金';
  const gap = Math.round(amountRange.mid * 0.15 / 100) * 100;
  const gapStr = gap >= 10000 ? `¥${(gap/10000).toFixed(1)}万` : `¥${gap.toLocaleString()}`;

  document.getElementById('goal-chip').innerHTML = `
    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><polyline points="20 6 9 17 4 12"/></svg>
    距离你的${goalLabel}，还差 ${gapStr}
  `;

  goTo('screen-result');
}

function svgIcon(name) {
  const icons = {
    plane: `<div class="equiv-icon-wrap"><svg viewBox="0 0 24 24" stroke-linecap="round" stroke-linejoin="round"><path d="M21 16v-2l-8-5V3.5a1.5 1.5 0 00-3 0V9l-8 5v2l8-2.5V19l-2 1.5V22l3.5-1 3.5 1v-1.5L13 19v-5.5z"/></svg></div>`,
    savings: `<div class="equiv-icon-wrap"><svg viewBox="0 0 24 24" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="7" width="20" height="14" rx="2" ry="2"/><path d="M16 7V5a2 2 0 00-2-2h-4a2 2 0 00-2 2v2"/></svg></div>`
  };
  return icons[name] || icons['plane'];
}

function restart() {
  selectedGoal = null;
  currentQ = 0;
  answers = new Array(8).fill(null);
  document.querySelectorAll('.goal-card').forEach(c => c.classList.remove('selected'));
  const btn = document.getElementById('goal-next-btn');
  btn.style.opacity = '0.3';
  btn.style.pointerEvents = 'none';
  btn.disabled = true;
  goTo('screen-home');
}

// Init
goTo('screen-home');
</script>
</body>
</html>
