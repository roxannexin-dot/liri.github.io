# liri.github.io
[liri_and_the_lost_lights.html](https://github.com/user-attachments/files/35882673/liri_and_the_lost_lights.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Liri and the Lost Lights — An Interactive Underwater Fairytale</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cinzel+Decorative:wght@700&family=Cormorant+Garamond:ital,wght@0,600;0,700;1,600&family=Quicksand:wght@500;600;700&display=swap" rel="stylesheet">
<style>
  :root {
    --navy-deep: #071026;
    --navy-mid: #0d1d42;
    --turquoise: #1ea896;
    --seafoam: #6ee7b7;
    --lavender: #9b87f5;
    --periwinkle: #c4b5fd;
    --pink: #f9a8d4;
    --peach: #fed7aa;
    --gold: #fde047;
    --ivory: #fefce8;
    --glass-bg: rgba(10, 22, 52, 0.78);
    --glass-border: rgba(196, 181, 253, 0.35);
  }

  * {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    user-select: none;
    -webkit-user-select: none;
    -webkit-touch-callout: none;
  }

  html, body {
    width: 100%;
    height: 100%;
    overflow: hidden;
    background-color: var(--navy-deep);
    font-family: 'Quicksand', sans-serif;
    color: var(--ivory);
  }

  #game-container {
    position: relative;
    width: 100vw;
    height: 100vh;
    overflow: hidden;
  }

  canvas#world {
    display: block;
    width: 100%;
    height: 100%;
  }

  /* Storybook Typography */
  .font-title {
    font-family: 'Cinzel Decorative', Georgia, serif;
    letter-spacing: 0.04em;
  }
  .font-story {
    font-family: 'Cormorant Garamond', Georgia, serif;
  }

  /* Top HUD */
  #hud-top {
    position: absolute;
    top: 12px;
    left: 14px;
    right: 14px;
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    pointer-events: none;
    z-index: 20;
    gap: 10px;
  }

  .hud-group {
    display: flex;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
    pointer-events: auto;
  }

  .glass-pill {
    background: var(--glass-bg);
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
    border: 1.5px solid var(--glass-border);
    border-radius: 999px;
    padding: 6px 14px;
    display: flex;
    align-items: center;
    gap: 8px;
    box-shadow: 0 6px 20px rgba(4, 10, 28, 0.45), inset 0 1px 0 rgba(255,255,255,0.12);
    transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
  }

  .hud-btn {
    cursor: pointer;
    color: var(--ivory);
    font-family: 'Quicksand', sans-serif;
    font-weight: 700;
    font-size: 0.85rem;
    background: var(--glass-bg);
    backdrop-filter: blur(10px);
    border: 1.5px solid var(--glass-border);
    border-radius: 999px;
    padding: 7px 13px;
    display: inline-flex;
    align-items: center;
    gap: 6px;
    box-shadow: 0 4px 14px rgba(4, 10, 28, 0.4);
    transition: all 0.2s ease;
  }

  .hud-btn:hover {
    transform: translateY(-1px);
    border-color: var(--gold);
    box-shadow: 0 6px 18px rgba(253, 224, 71, 0.22);
  }

  .hud-btn:active {
    transform: translateY(1px);
  }

  .hud-btn.active-listen {
    border-color: var(--seafoam);
    background: rgba(30, 168, 150, 0.35);
    box-shadow: 0 0 18px rgba(110, 231, 183, 0.5);
  }

  .chapter-badge {
    flex-direction: column;
    align-items: flex-start;
    border-radius: 18px;
    padding: 6px 16px;
    gap: 1px;
  }

  .chapter-sub {
    font-size: 0.68rem;
    text-transform: uppercase;
    letter-spacing: 0.14em;
    color: var(--periwinkle);
    font-weight: 700;
  }

  .chapter-name {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.15rem;
    font-weight: 700;
    color: var(--ivory);
    line-height: 1.1;
  }

  .stat-val {
    font-weight: 700;
    font-size: 0.95rem;
    color: var(--ivory);
  }

  .companion-pip {
    width: 28px;
    height: 28px;
    border-radius: 50%;
    border: 1.5px solid rgba(255,255,255,0.2);
    background: rgba(7, 16, 38, 0.6);
    display: flex;
    align-items: center;
    justify-content: center;
    opacity: 0.32;
    transition: all 0.4s ease;
    position: relative;
  }
  .companion-pip.rescued {
    opacity: 1;
    border-color: var(--gold);
    box-shadow: 0 0 12px rgba(253, 224, 71, 0.45);
  }
  .companion-pip.blessed {
    opacity: 0.92;
    border-color: var(--periwinkle);
    box-shadow: 0 0 12px rgba(196, 181, 253, 0.55);
  }

  /* Five-Heart Health Bar */
  .hearts-pill {
    padding: 6px 12px;
    gap: 5px;
    border-color: rgba(249, 168, 212, 0.45);
  }
  .heart-icon {
    width: 19px;
    height: 19px;
    transition: transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1), opacity 0.3s ease, filter 0.3s ease;
  }
  .heart-icon.full {
    filter: drop-shadow(0 0 6px rgba(251, 113, 133, 0.65));
    transform: scale(1);
  }
  .heart-icon.empty {
    opacity: 0.25;
    transform: scale(0.84);
    filter: grayscale(1);
  }
  @keyframes heartPulse {
    0% { transform: scale(1); }
    40% { transform: scale(1.32); }
    100% { transform: scale(1); }
  }
  .heart-pulse {
    animation: heartPulse 0.4s ease;
  }

  /* Chapter Title Announcement Banner */
  #chapter-banner {
    position: absolute;
    top: 22%;
    left: 50%;
    transform: translate(-50%, -50%) scale(0.95);
    text-align: center;
    pointer-events: none;
    opacity: 0;
    transition: opacity 0.9s ease, transform 0.9s ease;
    z-index: 25;
    padding: 20px 38px;
    background: radial-gradient(ellipse at center, rgba(13, 29, 66, 0.85) 0%, rgba(7, 16, 38, 0) 75%);
  }
  #chapter-banner.visible {
    opacity: 1;
    transform: translate(-50%, -50%) scale(1);
  }
  #chapter-banner .eyebrow {
    font-size: 0.85rem;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--seafoam);
    margin-bottom: 6px;
    font-weight: 700;
  }
  #chapter-banner h2 {
    font-family: 'Cinzel Decorative', serif;
    font-size: clamp(1.6rem, 3.6vw, 2.7rem);
    color: var(--ivory);
    text-shadow: 0 4px 24px rgba(155, 135, 245, 0.65);
  }
  #chapter-banner p {
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-size: 1.2rem;
    color: var(--peach);
    margin-top: 4px;
  }

  /* Toast Notification */
  #toast {
    position: absolute;
    top: 74px;
    left: 50%;
    transform: translateX(-50%) translateY(-10px);
    background: rgba(13, 29, 66, 0.88);
    border: 1px solid var(--seafoam);
    color: var(--ivory);
    padding: 8px 20px;
    border-radius: 999px;
    font-size: 0.9rem;
    font-weight: 600;
    opacity: 0;
    pointer-events: none;
    transition: all 0.35s ease;
    z-index: 28;
    box-shadow: 0 8px 24px rgba(0,0,0,0.45);
    text-align: center;
    max-width: 90vw;
  }
  #toast.show {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
  }

  /* Storybook Dialogue Box */
  #dialogue-panel {
    position: absolute;
    bottom: 18px;
    left: 50%;
    transform: translateX(-50%) translateY(120%);
    width: min(820px, 94vw);
    background: linear-gradient(165deg, rgba(15, 31, 69, 0.94), rgba(8, 17, 40, 0.96));
    backdrop-filter: blur(14px);
    border: 2px solid rgba(196, 181, 253, 0.45);
    border-radius: 24px;
    padding: 18px 22px;
    box-shadow: 0 18px 48px rgba(2, 6, 18, 0.75), inset 0 1px 0 rgba(255,255,255,0.16);
    z-index: 35;
    transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    display: flex;
    gap: 18px;
    align-items: flex-start;
  }

  #dialogue-panel.open {
    transform: translateX(-50%) translateY(0);
  }

  #dialogue-portrait {
    width: 78px;
    height: 78px;
    min-width: 78px;
    border-radius: 20px;
    background: radial-gradient(circle at 30% 30%, rgba(155, 135, 245, 0.35), rgba(7, 16, 38, 0.9));
    border: 1.5px solid var(--gold);
    overflow: hidden;
    box-shadow: 0 6px 18px rgba(0,0,0,0.4);
  }

  #dialogue-content {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  #dialogue-speaker {
    font-family: 'Cinzel Decorative', serif;
    font-size: 1.05rem;
    color: var(--gold);
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  #dialogue-role {
    font-family: 'Quicksand', sans-serif;
    font-size: 0.72rem;
    text-transform: uppercase;
    letter-spacing: 0.12em;
    color: var(--periwinkle);
    font-weight: 700;
  }

  #dialogue-text {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.24rem;
    line-height: 1.42;
    color: var(--ivory);
  }

  #dialogue-choices {
    display: flex;
    flex-direction: column;
    gap: 8px;
    margin-top: 6px;
  }

  .choice-btn {
    text-align: left;
    background: rgba(30, 168, 150, 0.16);
    border: 1.5px solid rgba(110, 231, 183, 0.4);
    color: var(--ivory);
    padding: 10px 15px;
    border-radius: 14px;
    font-family: 'Quicksand', sans-serif;
    font-size: 0.93rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s ease;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
  }

  .choice-btn:hover:not(:disabled) {
    background: rgba(30, 168, 150, 0.34);
    border-color: var(--gold);
    transform: translateX(4px);
  }

  .choice-btn:disabled {
    opacity: 0.45;
    cursor: not-allowed;
    border-color: rgba(255,255,255,0.15);
  }

  .choice-tag {
    font-size: 0.74rem;
    padding: 3px 9px;
    border-radius: 999px;
    background: rgba(253, 224, 71, 0.18);
    color: var(--gold);
    white-space: nowrap;
  }

  /* Modals (Title, Journal/Map, Pause, Ending) */
  .modal-overlay {
    position: absolute;
    inset: 0;
    background: rgba(5, 11, 28, 0.82);
    backdrop-filter: blur(10px);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 50;
    padding: 16px;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.35s ease;
  }

  .modal-overlay.active {
    opacity: 1;
    pointer-events: auto;
  }

  .storybook-card {
    background: linear-gradient(155deg, rgba(16, 33, 72, 0.96), rgba(8, 17, 40, 0.98));
    border: 2px solid rgba(196, 181, 253, 0.45);
    border-radius: 28px;
    max-width: 780px;
    width: 100%;
    max-height: 90vh;
    overflow-y: auto;
    padding: 28px 30px;
    box-shadow: 0 24px 64px rgba(0, 0, 0, 0.75), inset 0 1px 0 rgba(255,255,255,0.18);
    position: relative;
  }

  .primary-btn {
    background: linear-gradient(135deg, #1ea896, #2563eb);
    border: 1.5px solid var(--seafoam);
    color: var(--ivory);
    font-family: 'Quicksand', sans-serif;
    font-weight: 700;
    font-size: 1rem;
    padding: 12px 26px;
    border-radius: 999px;
    cursor: pointer;
    box-shadow: 0 8px 24px rgba(30, 168, 150, 0.35);
    transition: all 0.22s ease;
    display: inline-flex;
    align-items: center;
    gap: 8px;
  }

  .primary-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 12px 28px rgba(110, 231, 183, 0.48);
    border-color: var(--gold);
  }

  .secondary-btn {
    background: rgba(255, 255, 255, 0.08);
    border: 1.5px solid rgba(196, 181, 253, 0.35);
    color: var(--ivory);
    font-family: 'Quicksand', sans-serif;
    font-weight: 700;
    font-size: 0.92rem;
    padding: 10px 20px;
    border-radius: 999px;
    cursor: pointer;
    transition: all 0.2s ease;
  }

  .secondary-btn:hover {
    background: rgba(155, 135, 245, 0.22);
    border-color: var(--periwinkle);
  }

  /* Journal & Map Grid */
  .chapter-nodes {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
    gap: 10px;
    margin: 14px 0 20px;
  }

  .chapter-node {
    background: rgba(7, 16, 38, 0.65);
    border: 1.5px solid rgba(196, 181, 253, 0.25);
    border-radius: 16px;
    padding: 12px;
    text-align: center;
    cursor: pointer;
    transition: all 0.2s ease;
  }
  .chapter-node.unlocked:hover {
    border-color: var(--gold);
    transform: translateY(-2px);
  }
  .chapter-node.current {
    border-color: var(--seafoam);
    background: rgba(30, 168, 150, 0.2);
  }
  .chapter-node.locked {
    opacity: 0.45;
    cursor: not-allowed;
  }

  .lore-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(210px, 1fr));
    gap: 12px;
    margin-top: 12px;
  }

  .lore-card {
    background: rgba(13, 29, 66, 0.6);
    border: 1px solid rgba(253, 224, 71, 0.25);
    border-radius: 16px;
    padding: 12px 14px;
  }
  .lore-card.locked {
    border-color: rgba(255,255,255,0.1);
    opacity: 0.5;
  }

  /* Celebration Confetti Canvas & Quiz Card */
  #confetti-canvas {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    z-index: 51;
  }

  .quiz-insight-box {
    background: linear-gradient(145deg, rgba(30, 168, 150, 0.16), rgba(155, 135, 245, 0.18));
    border: 1.5px solid rgba(253, 224, 71, 0.45);
    border-radius: 20px;
    padding: 16px 20px;
    text-align: left;
    margin-bottom: 18px;
  }

  .quiz-archetype-badge {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    background: rgba(253, 224, 71, 0.18);
    border: 1px solid rgba(253, 224, 71, 0.5);
    color: var(--gold);
    font-size: 0.78rem;
    font-weight: 700;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    padding: 4px 12px;
    border-radius: 999px;
    margin-bottom: 6px;
  }

  .quiz-traits {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 6px;
    margin-top: 10px;
    font-size: 0.9rem;
    color: rgba(254, 252, 232, 0.92);
  }
  .quiz-traits li::before {
    content: "✦ ";
    color: var(--seafoam);
    font-weight: 700;
  }

  /* Touch Controls for Mobile / Tablet */
  #touch-controls {
    position: absolute;
    bottom: 16px;
    left: 16px;
    right: 16px;
    display: none;
    justify-content: space-between;
    align-items: flex-end;
    pointer-events: none;
    z-index: 22;
  }

  @media (pointer: coarse), (max-width: 820px) {
    #touch-controls {
      display: flex;
    }
    .desktop-hint {
      display: none !important;
    }
  }

  .touch-cluster {
    display: flex;
    gap: 10px;
    pointer-events: auto;
  }

  .touch-btn {
    width: 56px;
    height: 56px;
    border-radius: 50%;
    background: rgba(13, 29, 66, 0.72);
    backdrop-filter: blur(8px);
    border: 2px solid rgba(196, 181, 253, 0.45);
    color: var(--ivory);
    font-size: 1.25rem;
    font-weight: 700;
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 6px 18px rgba(0,0,0,0.45);
    touch-action: manipulation;
  }
  .touch-btn:active, .touch-btn.pressed {
    background: rgba(30, 168, 150, 0.55);
    border-color: var(--gold);
    transform: scale(0.94);
  }
  .touch-btn.listen-touch.pressed {
    background: rgba(110, 231, 183, 0.45);
    border-color: var(--seafoam);
  }

  /* Custom Scrollbar */
  ::-webkit-scrollbar { width: 6px; }
  ::-webkit-scrollbar-track { background: rgba(7,16,38,0.4); }
  ::-webkit-scrollbar-thumb { background: rgba(196,181,253,0.35); border-radius: 999px; }
</style>
</head>
<body>
<div id="game-container">
  <canvas id="world"></canvas>

  <!-- Top Storybook HUD -->
  <div id="hud-top">
    <div class="hud-group">
      <div class="glass-pill chapter-badge">
        <span class="chapter-sub" id="hud-chapter-num">Chapter I</span>
        <span class="chapter-name" id="hud-chapter-title">The Coral Reef</span>
      </div>

      <div class="glass-pill hearts-pill" id="hud-hearts" title="Liri's Hearts — Lose all 5 and the tide carries you back to Chapter I"></div>

      <div class="glass-pill" title="Sea Stars — Unlock Memory Pearls in your Journal">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="#fde047" stroke="#fefce8" stroke-width="1.2">
          <path d="M12 2l2.9 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l7.1-1.01L12 2z"/>
        </svg>
        <span class="stat-val" id="hud-stars">0 / 12</span>
      </div>

      <div class="glass-pill" title="Drift Spores — Restore Coral Shrines & Soothe Creatures">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
          <circle cx="12" cy="12" r="5" fill="#6ee7b7"/>
          <circle cx="12" cy="12" r="9" stroke="#6ee7b7" stroke-width="1.5" stroke-dasharray="3 3"/>
        </svg>
        <span class="stat-val" id="hud-spores">2</span>
      </div>

      <div class="glass-pill" title="Rescued Friends">
        <div class="companion-pip" id="pip-badge" title="Pip the Lantern-Fish">🐟</div>
        <div class="companion-pip" id="bramble-badge" title="Master Bramble">🐢</div>
        <div class="companion-pip" id="vespera-badge" title="Vespera of the Grove">🧜‍♀️</div>
      </div>
    </div>

    <div class="hud-group">
      <button class="hud-btn" id="btn-listen" title="Hold [L] or [Shift] to Become Still & Listen">
        <span>✨</span> <span class="btn-label">Listen</span>
      </button>
      <button class="hud-btn" id="btn-journal" title="Storybook Map & Memory Pearls [J]">
        <span>📖</span> <span class="btn-label">Journal</span>
      </button>
      <button class="hud-btn" id="btn-audio" title="Toggle Sound & Music">
        <span id="audio-icon">🔊</span>
      </button>
      <button class="hud-btn" id="btn-pause" title="Pause & Options [Esc]">
        <span>⏸</span>
      </button>
    </div>
  </div>

  <!-- Chapter Announcement Banner -->
  <div id="chapter-banner">
    <div class="eyebrow" id="banner-eyebrow">Chapter I</div>
    <h2 id="banner-title">The Coral Reef</h2>
    <p id="banner-sub">Where golden lantern-light lingers among swaying anemones</p>
  </div>

  <!-- Floating Toast -->
  <div id="toast"></div>

  <!-- Bottom Storybook Dialogue Panel -->
  <div id="dialogue-panel" role="dialog" aria-live="polite">
    <canvas id="dialogue-portrait" width="156" height="156"></canvas>
    <div id="dialogue-content">
      <div id="dialogue-speaker">
        <span id="speaker-name">Pip</span>
        <span id="dialogue-role">Lantern-Fish Friend</span>
      </div>
      <div id="dialogue-text">...</div>
      <div id="dialogue-choices"></div>
    </div>
  </div>

  <!-- Mobile / Tablet Touch Controls -->
  <div id="touch-controls">
    <div class="touch-cluster">
      <button class="touch-btn" id="t-left" aria-label="Move Left">◀</button>
      <button class="touch-btn" id="t-right" aria-label="Move Right">▶</button>
    </div>
    <div class="touch-cluster">
      <button class="touch-btn listen-touch" id="t-listen" aria-label="Stillness and Listening">✨</button>
      <button class="touch-btn" id="t-interact" aria-label="Interact">💬</button>
      <button class="touch-btn" id="t-jump" aria-label="Jump">▲</button>
    </div>
  </div>

  <!-- Title Screen Modal -->
  <div class="modal-overlay active" id="modal-title">
    <div class="storybook-card" style="text-align:center; max-width:680px;">
      <div style="font-size:0.82rem; letter-spacing:0.24em; text-transform:uppercase; color:var(--seafoam); font-weight:700; margin-bottom:8px;">
        An Interactive Underwater Fairytale
      </div>
      <h1 class="font-title" style="font-size:clamp(1.8rem, 4.4vw, 3rem); color:var(--ivory); text-shadow:0 4px 28px rgba(155,135,245,0.65); line-height:1.15;">
        Liri and the Lost Lights
      </h1>
      <p class="font-story" style="font-size:1.32rem; font-style:italic; color:var(--peach); margin:12px auto 18px; max-width:540px;">
        "Every pearl in the deep reflects every other pearl. When fear dims one lantern, the whole ocean feels the shadow."
      </p>
      <p style="font-size:0.95rem; line-height:1.6; color:rgba(254,252,232,0.88); max-width:560px; margin:0 auto 22px;">
        Journey with young <strong>Liri</strong> across four hand-painted underwater realms to find her missing friends—<strong>Pip</strong>, <strong>Master Bramble</strong>, and <strong>Vespera</strong>. Gather glowing <strong>Drift Spores</strong> to heal coral shrines, collect hidden <strong>Sea Stars</strong>, and practice <strong>Stillness &amp; Listening</strong> to see beyond illusions.
      </p>

      <div style="display:flex; flex-wrap:wrap; justify-content:center; gap:10px; margin-bottom:24px; font-size:0.82rem; color:var(--periwinkle);">
        <span class="glass-pill">⬅️➡️ / A D : Swim &amp; Walk</span>
        <span class="glass-pill">⬆️ / W / Space : Double Jump</span>
        <span class="glass-pill">✨ Hold L / Shift : Stillness &amp; Listen</span>
        <span class="glass-pill">💬 E / Enter : Speak &amp; Restore</span>
      </div>

      <div style="display:flex; justify-content:center; gap:14px; flex-wrap:wrap;">
        <button class="primary-btn" id="btn-start-game">
          <span>🌊</span> Begin the Journey
        </button>
      </div>
    </div>
  </div>

  <!-- Storybook Journal & Map Modal -->
  <div class="modal-overlay" id="modal-journal">
    <div class="storybook-card">
      <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
        <div>
          <span style="font-size:0.75rem; text-transform:uppercase; letter-spacing:0.16em; color:var(--seafoam); font-weight:700;">Indra's Net &amp; Memories</span>
          <h2 class="font-title" style="font-size:1.55rem; color:var(--ivory);">Liri's Sea-Glass Journal</h2>
        </div>
        <button class="secondary-btn" id="btn-close-journal">Close ✕</button>
      </div>

      <p style="font-size:0.9rem; color:var(--periwinkle); margin-bottom:8px;">
        <strong>Oceanic Chart:</strong> Select any unlocked chapter to revisit its waters, or view the living threads connecting the forest.
      </p>
      <div class="chapter-nodes" id="journal-chapters"></div>

      <div style="display:flex; justify-content:space-between; align-items:center; margin-top:18px;">
        <h3 class="font-story" style="font-size:1.3rem; color:var(--gold);">Memory Pearls (Unlocked by Sea Stars)</h3>
        <span style="font-size:0.85rem; color:var(--peach);" id="journal-star-count">0 / 12 Stars Found</span>
      </div>
      <div class="lore-grid" id="journal-lore"></div>
    </div>
  </div>

  <!-- Pause & Settings Modal -->
  <div class="modal-overlay" id="modal-pause">
    <div class="storybook-card" style="max-width:480px; text-align:center;">
      <h2 class="font-title" style="font-size:1.65rem; color:var(--ivory); margin-bottom:8px;">Quiet Currents</h2>
      <p class="font-story" style="font-size:1.15rem; font-style:italic; color:var(--periwinkle); margin-bottom:20px;">
        "Even the swiftest tide pauses between wave and shore."
      </p>

      <div style="display:flex; flex-direction:column; gap:12px; margin-bottom:22px; text-align:left;">
        <label class="glass-pill" style="justify-content:space-between; border-radius:14px; padding:10px 16px;">
          <span>🎵 Fairytale Music Volume</span>
          <input type="range" id="slider-music" min="0" max="1" step="0.05" value="0.55" style="accent-color:#6ee7b7;">
        </label>
        <label class="glass-pill" style="justify-content:space-between; border-radius:14px; padding:10px 16px;">
          <span>🔔 Water &amp; Chime SFX</span>
          <input type="range" id="slider-sfx" min="0" max="1" step="0.05" value="0.75" style="accent-color:#fde047;">
        </label>
      </div>

      <div style="display:flex; flex-direction:column; gap:10px;">
        <button class="primary-btn" style="justify-content:center;" id="btn-resume">Resume Adventure</button>
        <button class="secondary-btn" id="btn-respawn">Return to Last Pearl Lantern</button>
        <button class="secondary-btn" id="btn-restart-chapter">Restart Current Chapter</button>
      </div>
    </div>
  </div>

  <!-- Ending Storybook Modal -->
  <div class="modal-overlay" id="modal-ending">
    <canvas id="confetti-canvas"></canvas>
    <div class="storybook-card" style="max-width:700px; text-align:center; z-index:52;">
      <div id="ending-eyebrow" style="font-size:0.8rem; letter-spacing:0.2em; text-transform:uppercase; color:var(--gold); font-weight:700; margin-bottom:6px;">
        Epilogue
      </div>
      <h2 id="ending-title" class="font-title" style="font-size:clamp(1.5rem, 3.5vw, 2.3rem); color:var(--ivory); margin-bottom:12px;">
        The Tapestry Rekindled
      </h2>
      <p id="ending-story" class="font-story" style="font-size:1.22rem; line-height:1.5; color:var(--ivory); margin-bottom:16px; text-align:left;"></p>

      <!-- Problem-Solving Style Quiz Insight Card -->
      <div class="quiz-insight-box" id="ending-quiz-box">
        <div class="quiz-archetype-badge" id="quiz-badge">✨ Problem-Solving Archetype</div>
        <h3 class="font-title" id="quiz-archetype-title" style="font-size:1.2rem; color:var(--ivory); margin-bottom:6px;">
          The Collaborative Weaver
        </h3>
        <p id="quiz-archetype-desc" style="font-size:0.93rem; line-height:1.48; color:var(--peach);"></p>
        <ul class="quiz-traits" id="quiz-traits-list"></ul>
      </div>

      <div id="ending-summary" class="glass-pill" style="border-radius:16px; padding:10px 18px; justify-content:center; flex-wrap:wrap; gap:16px; margin-bottom:20px; font-size:0.88rem; color:var(--seafoam);"></div>
      <div style="display:flex; justify-content:center; gap:12px; flex-wrap:wrap;">
        <button class="primary-btn" id="btn-play-again">🎉 Play Again &amp; Explore Another Path</button>
        <button class="secondary-btn" id="btn-explore-more">Continue Exploring Waters</button>
      </div>
    </div>
  </div>
</div>

<script>
/**
 * ============================================================================
 * LIRI AND THE LOST LIGHTS — AN INTERACTIVE UNDERWATER FAIRYTALE ADVENTURE
 * ============================================================================
 * Architecture:
 *  1. SoundEngine: Pure Web Audio API procedural music & watery SFX per chapter
 *  2. StoryState & LoreData: Persistent flags, choices, dialogue trees, endings
 *  3. LevelBuilder: Hand-crafted multi-chapter platforming worlds & puzzles
 *  4. Renderer: Watercolor washes, parallax layers, Indra's Net, animated Liri & friends
 *  5. Physics & Gameplay Loop: Smooth platforming, coyote time, Listening aura, AI
 * ============================================================================
 */

(() => {
  'use strict';

  /* --------------------------------------------------------------------------
   * 1. PROCEDURAL WEB AUDIO ENGINE (Music & Watery Soundscapes)
   * -------------------------------------------------------------------------- */
  class SoundEngine {
    constructor() {
      this.ctx = null;
      this.masterGain = null;
      this.musicGain = null;
      this.sfxGain = null;
      this.muted = false;
      this.musicVol = 0.55;
      this.sfxVol = 0.75;
      this.isPlaying = false;
      this.currentChapter = 0;
      this.stepIndex = 0;
      this.nextNoteTime = 0;
      this.listeningDucked = false;

      // Pentatonic / Lydian fairytale scales per chapter (Hz)
      this.chapterThemes = [
        // Ch 1: Coral Reef (F Lydian / warm whimsical harp & bells)
        { tempo: 0.48, notes: [349.23, 392.00, 440.00, 523.25, 587.33, 659.25, 783.99, 880.00], bass: [174.61, 130.81, 146.83, 196.00], wave: 'sine' },
        // Ch 2: Sunken Ship (D Dorian / mysterious low echoes)
        { tempo: 0.62, notes: [293.66, 329.63, 349.23, 440.00, 493.88, 523.25, 659.25], bass: [146.83, 110.00, 130.81, 98.00], wave: 'triangle' },
        // Ch 3: Mermaid Grove (E Major Pentatonic / dreamy chimes)
        { tempo: 0.44, notes: [329.63, 369.99, 415.30, 493.88, 554.37, 659.25, 739.99, 830.61], bass: [164.81, 123.47, 138.59, 110.00], wave: 'sine' },
        // Ch 4: Heart of the Tide (C Major 9 / expansive celestial)
        { tempo: 0.52, notes: [261.63, 329.63, 392.00, 493.88, 587.33, 659.25, 783.99, 987.77], bass: [130.81, 164.81, 196.00, 146.83], wave: 'sine' }
      ];
    }

    init() {
      if (this.ctx) {
        if (this.ctx.state === 'suspended') this.ctx.resume();
        return;
      }
      const AudioCtx = window.AudioContext || window.webkitAudioContext;
      this.ctx = new AudioCtx();
      this.masterGain = this.ctx.createGain();
      this.musicGain = this.ctx.createGain();
      this.sfxGain = this.ctx.createGain();

      this.musicGain.gain.value = this.musicVol;
      this.sfxGain.gain.value = this.sfxVol;

      this.musicGain.connect(this.masterGain);
      this.sfxGain.connect(this.masterGain);
      this.masterGain.connect(this.ctx.destination);

      this.isPlaying = true;
      this.nextNoteTime = this.ctx.currentTime + 0.1;
    }

    setChapter(ch) {
      this.currentChapter = ch;
    }

    setListening(active) {
      this.listeningDucked = active;
      if (!this.ctx || !this.musicGain) return;
      const target = this.muted ? 0 : (active ? this.musicVol * 0.25 : this.musicVol);
      this.musicGain.gain.setTargetAtTime(target, this.ctx.currentTime, 0.25);
    }

    updateVolumes(music, sfx) {
      this.musicVol = music;
      this.sfxVol = sfx;
      if (!this.ctx) return;
      const mTarget = this.muted ? 0 : (this.listeningDucked ? this.musicVol * 0.25 : this.musicVol);
      this.musicGain.gain.setTargetAtTime(mTarget, this.ctx.currentTime, 0.1);
      this.sfxGain.gain.setTargetAtTime(this.muted ? 0 : this.sfxVol, this.ctx.currentTime, 0.1);
    }

    toggleMute() {
      this.muted = !this.muted;
      this.updateVolumes(this.musicVol, this.sfxVol);
      return this.muted;
    }

    tick(nearSecret = false) {
      if (!this.ctx || !this.isPlaying || this.muted) return;
      while (this.nextNoteTime < this.ctx.currentTime + 0.15) {
        this.scheduleStep(this.nextNoteTime, nearSecret);
        const theme = this.chapterThemes[this.currentChapter] || this.chapterThemes[0];
        this.nextNoteTime += theme.tempo;
        this.stepIndex++;
      }
    }

    scheduleStep(time, nearSecret) {
      const theme = this.chapterThemes[this.currentChapter] || this.chapterThemes[0];
      const pattern = [0, 2, 4, 3, 5, 4, 2, 1, 0, 4, 6, 5, 3, 2, 4, 7];
      const idx = pattern[this.stepIndex % pattern.length] % theme.notes.length;
      const freq = theme.notes[idx];

      // Harp / Bell melodic voice
      const osc = this.ctx.createOscillator();
      const gain = this.ctx.createGain();
      osc.type = theme.wave;
      osc.frequency.setValueAtTime(freq, time);

      gain.gain.setValueAtTime(0.0001, time);
      gain.gain.exponentialRampToValueAtTime(0.075, time + 0.04);
      gain.gain.exponentialRampToValueAtTime(0.0001, time + 1.45);

      osc.connect(gain);
      gain.connect(this.musicGain);
      osc.start(time);
      osc.stop(time + 1.5);

      // Warm underwater bass pad every 4 steps
      if (this.stepIndex % 4 === 0) {
        const bassFreq = theme.bass[(this.stepIndex / 4) % theme.bass.length];
        const bOsc = this.ctx.createOscillator();
        const bGain = this.ctx.createGain();
        bOsc.type = 'sine';
        bOsc.frequency.setValueAtTime(bassFreq, time);

        bGain.gain.setValueAtTime(0.0001, time);
        bGain.gain.exponentialRampToValueAtTime(0.09, time + 0.35);
        bGain.gain.exponentialRampToValueAtTime(0.0001, time + 2.2);

        bOsc.connect(bGain);
        bGain.connect(this.musicGain);
        bOsc.start(time);
        bOsc.stop(time + 2.3);
      }

      // When Liri listens near secrets, play crystalline harmonic whispers
      if (this.listeningDucked && nearSecret && this.stepIndex % 2 === 0) {
        const hOsc = this.ctx.createOscillator();
        const hGain = this.ctx.createGain();
        hOsc.type = 'sine';
        hOsc.frequency.setValueAtTime(freq * 2, time);
        hGain.gain.setValueAtTime(0.0001, time);
        hGain.gain.exponentialRampToValueAtTime(0.055, time + 0.05);
        hGain.gain.exponentialRampToValueAtTime(0.0001, time + 0.9);
        hOsc.connect(hGain);
        hGain.connect(this.sfxGain);
        hOsc.start(time);
        hOsc.stop(time + 0.95);
      }
    }

    playSFX(type) {
      if (!this.ctx || this.muted) return;
      const now = this.ctx.currentTime;

      if (type === 'jump') {
        const osc = this.ctx.createOscillator();
        const g = this.ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(260, now);
        osc.frequency.exponentialRampToValueAtTime(520, now + 0.18);
        g.gain.setValueAtTime(0.14, now);
        g.gain.exponentialRampToValueAtTime(0.001, now + 0.22);
        osc.connect(g); g.connect(this.sfxGain);
        osc.start(now); osc.stop(now + 0.23);
      } else if (type === 'doubleJump') {
        const osc = this.ctx.createOscillator();
        const g = this.ctx.createGain();
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(390, now);
        osc.frequency.exponentialRampToValueAtTime(760, now + 0.22);
        g.gain.setValueAtTime(0.14, now);
        g.gain.exponentialRampToValueAtTime(0.001, now + 0.25);
        osc.connect(g); g.connect(this.sfxGain);
        osc.start(now); osc.stop(now + 0.26);
      } else if (type === 'star') {
        [523.25, 659.25, 783.99, 1046.50].forEach((f, i) => {
          const osc = this.ctx.createOscillator();
          const g = this.ctx.createGain();
          osc.type = 'sine';
          osc.frequency.setValueAtTime(f, now + i * 0.07);
          g.gain.setValueAtTime(0.15, now + i * 0.07);
          g.gain.exponentialRampToValueAtTime(0.001, now + i * 0.07 + 0.55);
          osc.connect(g); g.connect(this.sfxGain);
          osc.start(now + i * 0.07); osc.stop(now + i * 0.07 + 0.6);
        });
      } else if (type === 'spore') {
        const osc = this.ctx.createOscillator();
        const g = this.ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(620, now);
        osc.frequency.exponentialRampToValueAtTime(930, now + 0.25);
        g.gain.setValueAtTime(0.12, now);
        g.gain.exponentialRampToValueAtTime(0.001, now + 0.3);
        osc.connect(g); g.connect(this.sfxGain);
        osc.start(now); osc.stop(now + 0.32);
      } else if (type === 'shrine') {
        [329.63, 415.30, 493.88, 659.25, 830.61].forEach((f, i) => {
          const osc = this.ctx.createOscillator();
          const g = this.ctx.createGain();
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(f, now + i * 0.09);
          g.gain.setValueAtTime(0.16, now + i * 0.09);
          g.gain.exponentialRampToValueAtTime(0.001, now + i * 0.09 + 0.9);
          osc.connect(g); g.connect(this.sfxGain);
          osc.start(now + i * 0.09); osc.stop(now + i * 0.09 + 0.95);
        });
      } else if (type === 'hurt') {
        const osc = this.ctx.createOscillator();
        const g = this.ctx.createGain();
        osc.type = 'sawtooth';
        osc.frequency.setValueAtTime(190, now);
        osc.frequency.exponentialRampToValueAtTime(85, now + 0.32);
        g.gain.setValueAtTime(0.16, now);
        g.gain.exponentialRampToValueAtTime(0.001, now + 0.35);
        osc.connect(g); g.connect(this.sfxGain);
        osc.start(now); osc.stop(now + 0.36);
      } else if (type === 'talk') {
        const osc = this.ctx.createOscillator();
        const g = this.ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(440 + Math.random() * 140, now);
        g.gain.setValueAtTime(0.06, now);
        g.gain.exponentialRampToValueAtTime(0.001, now + 0.09);
        osc.connect(g); g.connect(this.sfxGain);
        osc.start(now); osc.stop(now + 0.1);
      }
    }
  }

  const audio = new SoundEngine();

  /* --------------------------------------------------------------------------
   * 2. STORY STATE, LORE PEARLS & BRANCHING DIALOGUE DATA
   * -------------------------------------------------------------------------- */
  const MEMORY_PEARLS = [
    { id: 0, title: "The Net of Pearls", text: "Long ago, the elders wove Indra's Net across the abyss—each glowing polyp mirroring the light of its neighbors so no corner of the sea was ever truly dark." },
    { id: 1, title: "Pip's Small Flame", text: "Lantern-fish carry only a thimble of starlight, yet Pip always shared his glow with lost sea-snails before sunset." },
    { id: 2, title: "Why the Sentinel Trembles", text: "The Armored Seahorse was not born fierce; he watched three coral gardens turn to gray chalk when greedy currents swept away their spores." },
    { id: 3, title: "The Gilded Galleon", text: "Surface sailors once dropped mirrors and brass bells into the deep. Over centuries, octopuses and moss turned their pride into a library of tides." },
    { id: 4, title: "Bramble's Moss-Clock", text: "Master Bramble's shell grows one tiny flower for every century he listens without interrupting." },
    { id: 5, title: "The Nature of Echoes", text: "In the sunken hold, shadows mimic footsteps—yet Master Bramble teaches that an echo has no weight of its own." },
    { id: 6, title: "Songs of the Mermaid Grove", text: "Mermaids do not build walls of stone; they braid living kelp and crystal chimes that open only to unhurried hearts." },
    { id: 7, title: "Lure-Lights & Discernment", text: "Angler-blooms shimmer brighter than any star, hoping travelers will mistake loud brightness for true warmth." },
    { id: 8, title: "Vespera's Hearing", text: "Vespera discovered that when you cease chasing sights and simply listen, the ocean reveals hidden paths beneath your feet." },
    { id: 9, title: "Roots Beneath the Silt", text: "Every kelp forest, sunken rib, and coral spire rests upon the same ancient root-web breathing beneath the seafloor." },
    { id: 10, title: "Fear of Letting Go", text: "Each guardian hoarded light out of love—forgetting that trapped water grows stagnant while shared rivers stay clear." },
    { id: 11, title: "One Light, Many Lanterns", text: "When Liri's friends unite at the Heart of the Tide, a single spark leaps across a thousand threads at once." }
  ];

  const gameState = {
    currentChapter: 0,
    unlockedChapters: [true, false, false, false],
    hearts: 5,
    maxHearts: 5,
    starsCollected: new Set(), // 'ch-idx'
    spores: 2,
    shrinesRestored: new Set(), // 'ch-idx'
    gatesOpened: new Set(),
    // 'none' | 'joined' (Avatamsaka Uniting) | 'blessed' (Shurangama Solitary Lens)
    companions: { pip: 'none', bramble: 'none', vespera: 'none' },
    scores: {
      uniting: 0,     // Avatamsaka / Indra's Net points
      discernment: 0, // Shurangama / Stillness points
      haste: 0        // Rushed / Unlit Tide points
    },
    choices: {
      sentinelApproach: null,
      helpedStranger: false,
      shipIllusionPassed: false,
      mermaidApproach: null,
      finalChoice: null
    },
    checkpoints: [
      { x: 110, y: 420 },
      { x: 110, y: 420 },
      { x: 110, y: 420 },
      { x: 110, y: 420 }
    ]
  };

  /* --------------------------------------------------------------------------
   * 3. DIALOGUE TREES (3 Distinct Storylines: Uniting, Solitary Emptiness, Unlit Tide)
   * -------------------------------------------------------------------------- */
  const DIALOGUES = {
    // Chapter 1: Pip & Armored Seahorse Sentinel
    ch1_intro_clue: {
      speaker: "Drifting Shell-Chime",
      role: "Echo of Pip",
      portrait: "pip",
      text: "A warm golden ribbon floats beside this coral arch—it smells of roasted kelp-seeds and Pip's nervous giggles! Trail markers lead deeper toward the Sentinel's Ridge, though thorny kelp has woken along the way.",
      choices: [
        { label: "Hold Stillness & Listen [L / Shift] to sense hidden paths", action: () => closeDialogue() }
      ]
    },
    ch1_wounded_turtle: {
      speaker: "Pebble the Reef-Snail",
      role: "Frightened Neighbor",
      portrait: "snail",
      text: "Oh, Liri! When the reef's lights began flickering out, my shell cracked against the basalt rocks. If I had just one Drift Spore, my spiral would mend—and I could share what I overheard near the Armored Sentinel.",
      choices: [
        {
          label: "Share 1 Drift Spore to mend Pebble's shell",
          tag: "Uniting • 1 Spore",
          disabled: () => gameState.spores < 1 || gameState.choices.helpedStranger,
          action: () => {
            gameState.spores -= 1;
            gameState.choices.helpedStranger = true;
            gameState.scores.uniting += 1;
            audio.playSFX('shrine');
            updateHUD();
            openDialogue('ch1_wounded_turtle_thanks');
          }
        },
        {
          label: "Pause quietly beside Pebble to calm his trembling",
          tag: "Stillness",
          action: () => {
            gameState.scores.discernment += 1;
            openDialogue('ch1_wounded_turtle_thanks');
          }
        },
        {
          label: "Hurry past—there is no time to lose!",
          tag: "Haste",
          action: () => {
            gameState.scores.haste += 1;
            closeDialogue();
          }
        }
      ]
    },
    ch1_wounded_turtle_thanks: {
      speaker: "Pebble the Reef-Snail",
      role: "Grateful Friend",
      portrait: "snail",
      text: "Thank you, Liri! Listen closely: the Armored Sentinel only charges when he feels threatened by sudden movement. Stand still and Listen near his coral bridge, or share a spore with his fading anemone—he only wants to protect what he loves.",
      choices: [
        { label: "Thank you, Pebble! I will remember.", action: () => closeDialogue() }
      ]
    },
    ch1_sentinel: {
      speaker: "Commander Corallux",
      role: "Armored Seahorse Sentinel",
      portrait: "seahorse",
      text: "HALT, small traveler! Behind me lies the Lantern-Fish boy—and the last glowing anemone of this ridge. Outsiders come, take our brightness, and leave gray stone behind! Why should I lower my tail-blade?",
      choices: [
        {
          label: "Offer 2 Drift Spores to relight his fading anemone together",
          tag: "Avatamsaka • 2 Spores",
          disabled: () => gameState.spores < 2,
          action: () => {
            gameState.spores -= 2;
            gameState.choices.sentinelApproach = 'compassion';
            gameState.scores.uniting += 2;
            audio.playSFX('shrine');
            updateHUD();
            openDialogue('ch1_sentinel_resolved');
          }
        },
        {
          label: "Become completely still and Listen to the fear beneath his armor",
          tag: "Shurangama Stillness",
          action: () => {
            gameState.choices.sentinelApproach = 'listen';
            gameState.scores.discernment += 2;
            audio.playSFX('spore');
            openDialogue('ch1_sentinel_resolved');
          }
        },
        {
          label: "Slip past the gate while he argues—no time to linger",
          tag: "Rushed Path",
          action: () => {
            gameState.choices.sentinelApproach = 'bold';
            gameState.scores.haste += 2;
            openDialogue('ch1_sentinel_resolved');
          }
        }
      ]
    },
    ch1_sentinel_resolved: {
      speaker: "Commander Corallux",
      role: "Sentinel of the Reef",
      portrait: "seahorse",
      text: () => {
        if (gameState.choices.sentinelApproach === 'compassion') {
          return "You... gave your own light away? Look how the pink anemone blooms again! Forgive my lowered lance, young Liri. Perhaps light grows stronger when shared across the reef.";
        } else if (gameState.choices.sentinelApproach === 'listen') {
          return "You did not flinch or grasp... you stood as quiet as deep water. In your stillness, I hear my own fear echoing back at me. Pass in peace, child.";
        }
        return "Wait—you dart past without answering! Very well, go if you must, though the deep currents forgive no haste...";
      },
      choices: [
        {
          label: "Swim forward to find Pip!",
          action: () => {
            const lvl = levels[0];
            if (lvl && lvl.guardian) lvl.guardian.pacified = true;
            closeDialogue();
          }
        }
      ]
    },
    ch1_pip_rescue: {
      speaker: "Pip",
      role: "Lantern-Fish Friend",
      portrait: "pip",
      text: "LIRI! My whiskers nearly tangled into knots! When the reef dimmed, I tried to guard our lantern-moss alone. Now that you're here—how should we face the dark waters ahead?",
      choices: [
        {
          label: "Unite our lights! Come swim beside me, Pip!",
          tag: "Uniting Path • Pip Joins",
          action: () => {
            gameState.companions.pip = 'joined';
            gameState.scores.uniting += 2;
            gameState.unlockedChapters[1] = true;
            updateHUD();
            closeDialogue();
            loadChapter(1);
          }
        },
        {
          label: "Stay and tend the reef's lantern-moss; teach me how to see in the dark",
          tag: "Solitary Path • Lens of Light",
          action: () => {
            gameState.companions.pip = 'blessed';
            gameState.scores.discernment += 2;
            gameState.unlockedChapters[1] = true;
            showToast("✨ Pip stays to heal the reef, gifting you the Lantern-Sight Blessing!");
            updateHUD();
            closeDialogue();
            loadChapter(1);
          }
        },
        {
          label: "I must hurry ahead alone before the darkness spreads!",
          tag: "Unlit Path • Leave Quickly",
          action: () => {
            gameState.companions.pip = 'none';
            gameState.scores.haste += 2;
            gameState.unlockedChapters[1] = true;
            updateHUD();
            closeDialogue();
            loadChapter(1);
          }
        }
      ]
    },

    // Chapter 2: The Sunken Ship & Master Bramble
    ch2_mirror_hint: {
      speaker: () => gameState.companions.pip === 'joined' ? "Pip" : "Echo of Pip's Lantern",
      role: () => gameState.companions.pip === 'joined' ? "Lantern-Fish Companion" : "Memory Ripple",
      portrait: "pip",
      text: () => gameState.companions.pip === 'joined'
        ? "Brrr, this sunken galleon is full of dusty mirrors! Look—some wooden planks shimmer weirdly. Hold Stillness and Listen [L / Shift] so we don't step onto an illusion!"
        : "Pip's distant chime echoes in your memory: 'Eyes get fooled by reflections, Liri—hold Stillness and Listen [L / Shift] to tell solid timber from mirage!'",
      choices: [
        { label: "Use Stillness [L / Shift] to spot illusion planks", action: () => closeDialogue() }
      ]
    },
    ch2_wraith: {
      speaker: "The Mirage Wraith",
      role: "Shadow of the Captain's Hold",
      portrait: "wraith",
      text: "Turn back, little swimmer... Your friend Master Bramble has already turned to stone! Look into my silver mirror—see the false bridges, hear the voices calling you into the abyss!",
      choices: [
        {
          label: "Close your eyes and Listen past the false voices",
          tag: "Shurangama Discernment",
          action: () => {
            gameState.choices.shipIllusionPassed = true;
            gameState.scores.discernment += 2;
            audio.playSFX('shrine');
            openDialogue('ch2_wraith_dispelled');
          }
        },
        {
          label: "Share 1 Drift Spore with the mirror to warm the cold shadow",
          tag: "Avatamsaka • 1 Spore",
          disabled: () => gameState.spores < 1,
          action: () => {
            gameState.spores -= 1;
            gameState.choices.shipIllusionPassed = true;
            gameState.scores.uniting += 2;
            updateHUD();
            audio.playSFX('shrine');
            openDialogue('ch2_wraith_dispelled');
          }
        },
        {
          label: "Charge blindly through the mirror curtain!",
          tag: "Rushed Path",
          action: () => {
            gameState.scores.haste += 2;
            openDialogue('ch2_wraith_dispelled');
          }
        }
      ]
    },
    ch2_wraith_dispelled: {
      speaker: "The Mirage Wraith",
      role: "Fading Echo",
      portrait: "wraith",
      text: () => gameState.scores.haste > gameState.scores.uniting + gameState.scores.discernment
        ? "Hahahaha... you broke the glass, yet carry the shadow's haste inside your own chest! Pass through..."
        : "Ahhhh... without fear or grasping to feed it, an illusion dissolves like salt in water. The old tortoise awaits behind the stern bulkhead.",
      choices: [
        {
          label: "Step through to Master Bramble",
          action: () => {
            const lvl = levels[1];
            if (lvl && lvl.guardian) lvl.guardian.pacified = true;
            closeDialogue();
          }
        }
      ]
    },
    ch2_bramble_rescue: {
      speaker: "Master Bramble",
      role: "Ancient Moss-Tortoise",
      portrait: "bramble",
      text: "Ah, Liri! Look at the brass astrolabe beside me: the ocean's light was never stored in one chest. Every coral, fish, and root reflects the others—yet each creature must also discover its own stillness. How shall we proceed to the Mermaid Grove?",
      choices: [
        {
          label: "Join us, Master Bramble! Together we will weave Indra's Net!",
          tag: "Uniting Path • Bramble Joins",
          action: () => {
            gameState.companions.bramble = 'joined';
            gameState.scores.uniting += 2;
            gameState.unlockedChapters[2] = true;
            updateHUD();
            closeDialogue();
            loadChapter(2);
          }
        },
        {
          label: "Guard the ship's ancient roots here; grant me your Wisdom of Emptiness",
          tag: "Solitary Path • Lens of Stillness",
          action: () => {
            gameState.companions.bramble = 'blessed';
            gameState.scores.discernment += 2;
            gameState.unlockedChapters[2] = true;
            showToast("✨ Master Bramble stays to tend the hull, gifting you the Mirror-Wisdom Blessing!");
            updateHUD();
            closeDialogue();
            loadChapter(2);
          }
        },
        {
          label: "Stay safe here—I will race to the Grove before it's too late!",
          tag: "Unlit Path • Race Ahead",
          action: () => {
            gameState.companions.bramble = 'none';
            gameState.scores.haste += 2;
            gameState.unlockedChapters[2] = true;
            updateHUD();
            closeDialogue();
            loadChapter(2);
          }
        }
      ]
    },

    // Chapter 3: The Mermaid Grove & Vespera
    ch3_lure_warning: {
      speaker: () => gameState.companions.bramble === 'joined' ? "Master Bramble" : "Whisper of Ancient Moss",
      role: () => gameState.companions.bramble === 'joined' ? "Ancient Moss-Tortoise" : "Memory of Bramble",
      portrait: "bramble",
      text: "Observe those dazzling violet lure-blossoms, Liri. In troubled times, fearful plants mimic starlight to trap wanderers. Yet true crystal chimes hum softly when you pause and Listen.",
      choices: [
        { label: "I will test every path with Listening", action: () => closeDialogue() }
      ]
    },
    ch3_mermaid_guardian: {
      speaker: "Lady Nerissa",
      role: "Warden of the Pearl Grove",
      portrait: "mermaid",
      text: "No further! I sealed Vespera inside the Singing Shell so the outer currents cannot steal our last pearl-song. If we open the grove to the whole sea, what will remain for us?",
      choices: [
        {
          label: "Share 2 Drift Spores with the Grove's dry crystal roots",
          tag: "Avatamsaka • 2 Spores",
          disabled: () => gameState.spores < 2,
          action: () => {
            gameState.spores -= 2;
            gameState.choices.mermaidApproach = 'compassion';
            gameState.scores.uniting += 2;
            updateHUD();
            audio.playSFX('shrine');
            openDialogue('ch3_mermaid_resolved');
          }
        },
        {
          label: "Listen silently so she hears the distant reef echoing her own song",
          tag: "Shurangama Listening",
          action: () => {
            gameState.choices.mermaidApproach = 'listen';
            gameState.scores.discernment += 2;
            audio.playSFX('shrine');
            openDialogue('ch3_mermaid_resolved');
          }
        },
        {
          label: "Force open the shell-latch before the tide turns",
          tag: "Rushed Path",
          action: () => {
            gameState.choices.mermaidApproach = 'haste';
            gameState.scores.haste += 2;
            openDialogue('ch3_mermaid_resolved');
          }
        }
      ]
    },
    ch3_mermaid_resolved: {
      speaker: "Lady Nerissa",
      role: "Warden of the Pearl Grove",
      portrait: "mermaid",
      text: () => {
        if (gameState.choices.mermaidApproach === 'compassion') {
          return "You poured your own gathered light into our roots without asking for a single pearl in return... Hoarding silence only starves the song. Go to Vespera.";
        } else if (gameState.choices.mermaidApproach === 'listen') {
          return "Hark... in your stillness, I can hear the Coral Reef and Sunken Ship humming the very same melody! We were never separate at all. Enter, Liri.";
        }
        return "You pry open the pearl-gate in haste... Go then, though a song forced open cannot easily be tuned.";
      },
      choices: [
        {
          label: "Speak with Vespera",
          action: () => {
            const lvl = levels[2];
            if (lvl && lvl.guardian) lvl.guardian.pacified = true;
            closeDialogue();
          }
        }
      ]
    },
    ch3_vespera_rescue: {
      speaker: "Vespera",
      role: "Keeper of Grove Harmonies",
      portrait: "vespera",
      text: "Liri! You came! Beyond this trench lies the Heart of the Tide. Every guardian locked their doors out of fear—and snuffed out the very web that fed them. How will you approach the Heart of the Tide?",
      choices: [
        {
          label: "Come with me, Vespera! All of us together will relight the ocean!",
          tag: "Uniting Path • Vespera Joins",
          action: () => {
            gameState.companions.vespera = 'joined';
            gameState.scores.uniting += 2;
            gameState.unlockedChapters[3] = true;
            updateHUD();
            closeDialogue();
            loadChapter(3);
          }
        },
        {
          label: "Keep the Grove's chimes ringing here; teach me to hear Emptiness",
          tag: "Solitary Path • Lens of Resonance",
          action: () => {
            gameState.companions.vespera = 'blessed';
            gameState.scores.discernment += 2;
            gameState.unlockedChapters[3] = true;
            showToast("✨ Vespera stays to tune the Grove, gifting you the Resonance Blessing!");
            updateHUD();
            closeDialogue();
            loadChapter(3);
          }
        },
        {
          label: "Stay hidden here—I'll try to spark the Heart myself before dark!",
          tag: "Unlit Path • Go Alone",
          action: () => {
            gameState.companions.vespera = 'none';
            gameState.scores.haste += 2;
            gameState.unlockedChapters[3] = true;
            updateHUD();
            closeDialogue();
            loadChapter(3);
          }
        }
      ]
    },

    // Chapter 4: The Heart of the Tide Finale (Dynamically reflects the 3 Storylines!)
    ch4_heart_nexus: {
      speaker: "The Heart of Indra's Net",
      role: "Ancient Root-Constellation",
      portrait: "heart",
      text: () => {
        const joinedCount = ['pip', 'bramble', 'vespera'].filter(k => gameState.companions[k] === 'joined').length;
        const blessedCount = ['pip', 'bramble', 'vespera'].filter(k => gameState.companions[k] === 'blessed').length;
        if (joinedCount >= 2) {
          return `At the center of the abyss stands the Great Pearl Nexus. Your friends swim beside you, their lanterns and songs weaving silver threads across the dark water. Together, you can ignite the Net of a Thousand Lights!`;
        } else if (blessedCount >= 2 || gameState.scores.discernment >= 5) {
          return `You stand alone before the silent Great Pearl Nexus. Though your friends remained to tend their own waters, their three Lenses of Perception hum inside your stillness—revealing that darkness and light are reflections of one boundless awareness.`;
        }
        return `You reach the Great Pearl Nexus out of breath as the last upper sunbeams vanish into deep indigo. Without your friends' united lanterns or the deep stillness to tune the crystal roots, the ancient beacon refuses to catch fire...`;
      },
      choices: [
        {
          label: "Weave Pip, Bramble & Vespera's lights together into Indra's Net!",
          tag: "Ending I • Avatamsaka Uniting",
          disabled: () => {
            const joinedCount = ['pip', 'bramble', 'vespera'].filter(k => gameState.companions[k] === 'joined').length;
            return joinedCount < 2 && gameState.scores.uniting < 5;
          },
          action: () => {
            gameState.choices.finalChoice = 'avatamsaka_net';
            closeDialogue();
            triggerEnding('avatamsaka_net');
          }
        },
        {
          label: "Dissolve all grasping in Stillness—awaken the Mirror of Emptiness!",
          tag: "Ending II • Shurangama Realization",
          disabled: () => {
            const blessedCount = ['pip', 'bramble', 'vespera'].filter(k => gameState.companions[k] === 'blessed').length;
            return blessedCount < 2 && gameState.scores.discernment < 5;
          },
          action: () => {
            gameState.choices.finalChoice = 'shurangama_emptiness';
            closeDialogue();
            triggerEnding('shurangama_emptiness');
          }
        },
        {
          label: "Let the old beacon go dark—and watch what awakens in the deep abyss...",
          tag: "Ending III • The Unlit Tide (Fresh Perspective)",
          action: () => {
            gameState.choices.finalChoice = 'unlit_perspective';
            closeDialogue();
            triggerEnding('unlit_perspective');
          }
        }
      ]
    }
  };

  /* --------------------------------------------------------------------------
   * 4. LEVEL DEFINITIONS (4 Rich, Multi-Layered Platforming Chapters)
   * -------------------------------------------------------------------------- */
  const CHAPTER_META = [
    {
      num: "Chapter I",
      title: "The Coral Reef",
      subtitle: "Where golden lantern-light lingers among swaying anemones",
      width: 3400,
      height: 820,
      palette: { top: '#0c2454', mid: '#144474', bot: '#071026', accent: '#38d9c0', flora: '#f9a8d4' }
    },
    {
      num: "Chapter II",
      title: "The Sunken Ship",
      subtitle: "Moonlit ribs of an ancient galleon where echoes pretend to be real",
      width: 3600,
      height: 860,
      palette: { top: '#081530', mid: '#132854', bot: '#050b1a', accent: '#9b87f5', flora: '#fed7aa' }
    },
    {
      num: "Chapter III",
      title: "The Mermaid Grove",
      subtitle: "Crystal chimes, luminous blossoms, and the wisdom of careful listening",
      width: 3700,
      height: 860,
      palette: { top: '#131b4d', mid: '#233575', bot: '#09112b', accent: '#c4b5fd', flora: '#6ee7b7' }
    },
    {
      num: "Chapter IV",
      title: "The Heart of the Tide",
      subtitle: "Where every root, star, and living heart reflects in Indra's Net",
      width: 3900,
      height: 900,
      palette: { top: '#0b1338', mid: '#1d2b6b', bot: '#060a1f', accent: '#fde047', flora: '#f9a8d4' }
    }
  ];

  function createLevels() {
    return [
      // ==================== CHAPTER 1: THE CORAL REEF ====================
      {
        spawn: { x: 110, y: 520 },
        platforms: [
          // Starting sunlit reef terrace
          { x: 0, y: 620, w: 560, h: 220, type: 'solid', theme: 'coral' },
          { x: 250, y: 500, w: 140, h: 24, type: 'oneway', theme: 'mushroom' },
          { x: 420, y: 400, w: 140, h: 24, type: 'oneway', theme: 'mushroom' },
          // First gap with swaying kelp platform
          { x: 640, y: 560, w: 140, h: 24, type: 'moving', vx: 55, rangeX: 90, baseX: 640, baseY: 560, theme: 'kelp' },
          { x: 860, y: 600, w: 540, h: 240, type: 'solid', theme: 'coral' },
          { x: 960, y: 470, w: 130, h: 24, type: 'oneway', theme: 'shell' },
          { x: 1150, y: 360, w: 140, h: 24, type: 'oneway', theme: 'mushroom' },
          // Hidden Listening bridge high above for secret Sea Star #1
          { x: 1330, y: 270, w: 160, h: 22, type: 'listen', theme: 'crystal' },
          // Bubble lift & upper coral ridge
          { x: 1520, y: 620, w: 580, h: 220, type: 'solid', theme: 'coral' },
          { x: 1660, y: 480, w: 130, h: 22, type: 'brittle', theme: 'coral' },
          { x: 1840, y: 390, w: 150, h: 24, type: 'oneway', theme: 'shell' },
          // Ravine with Listening-revealed stepping stones
          { x: 2150, y: 540, w: 130, h: 22, type: 'listen', theme: 'crystal' },
          { x: 2340, y: 460, w: 130, h: 22, type: 'listen', theme: 'crystal' },
          // Sentinel Ridge & Pip's Grotto
          { x: 2520, y: 580, w: 880, h: 260, type: 'solid', theme: 'coral' },
          { x: 2680, y: 440, w: 150, h: 24, type: 'oneway', theme: 'mushroom' }
        ],
        bubbles: [
          { x: 1450, y: 610, h: 310, r: 34 }
        ],
        checkpoints: [
          { x: 910, y: 556 },
          { x: 1580, y: 576 },
          { x: 2560, y: 536 }
        ],
        stars: [
          { id: '0-0', x: 1410, y: 220, pearlId: 0 }, // Secret high listening star
          { id: '0-1', x: 1915, y: 335, pearlId: 1 },
          { id: '0-2', x: 2755, y: 385, pearlId: 2 }
        ],
        spores: [
          { id: '0-s0', x: 315, y: 455 },
          { id: '0-s1', x: 1020, y: 425 },
          { id: '0-s2', x: 1720, y: 435 },
          { id: '0-s3', x: 2215, y: 495 }
        ],
        shrines: [
          { id: '0-sh0', x: 1210, y: 548, cost: 1, label: "Pink Anemone Shrine" }
        ],
        hazards: [
          { x: 1060, y: 565, type: 'kelp', phase: 0 },
          { x: 1790, y: 585, type: 'anemone', phase: 1.2 }
        ],
        enemies: [
          { x: 1920, y: 580, minX: 1620, maxX: 2040, type: 'crab', speed: 65 }
        ],
        npcs: [
          { x: 470, y: 575, id: 'ch1_intro_clue', kind: 'chime', label: "Pip's Ribbon" },
          { x: 1560, y: 580, id: 'ch1_wounded_turtle', kind: 'snail', label: "Pebble" }
        ],
        guardian: {
          x: 2920, y: 525, id: 'ch1_sentinel', kind: 'seahorse', name: "Commander Corallux", pacified: false, gateX: 3020
        },
        friendGoal: {
          x: 3210, y: 530, id: 'ch1_pip_rescue', kind: 'pip', name: "Pip"
        }
      },

      // ==================== CHAPTER 2: THE SUNKEN SHIP ====================
      {
        spawn: { x: 110, y: 560 },
        platforms: [
          { x: 0, y: 650, w: 580, h: 230, type: 'solid', theme: 'wood' },
          { x: 320, y: 520, w: 140, h: 22, type: 'oneway', theme: 'wood' },
          { x: 490, y: 400, w: 140, h: 22, type: 'brittle', theme: 'wood' },
          // Floating wreckage platforms
          { x: 700, y: 460, w: 140, h: 22, type: 'moving', vy: 65, rangeY: 110, baseX: 700, baseY: 460, theme: 'wood' },
          { x: 920, y: 620, w: 620, h: 250, type: 'solid', theme: 'wood' },
          // Hall of Mirrors (illusions vs listening platforms)
          { x: 1080, y: 490, w: 130, h: 22, type: 'illusion', theme: 'wood' }, // Fake!
          { x: 1080, y: 370, w: 140, h: 22, type: 'listen', theme: 'crystal' },   // Real!
          { x: 1300, y: 310, w: 150, h: 22, type: 'oneway', theme: 'wood' },
          // Upper Mast Deck
          { x: 1620, y: 580, w: 660, h: 280, type: 'solid', theme: 'wood' },
          { x: 1740, y: 440, w: 130, h: 22, type: 'brittle', theme: 'wood' },
          { x: 1930, y: 330, w: 140, h: 22, type: 'oneway', theme: 'shell' },
          { x: 2120, y: 240, w: 150, h: 22, type: 'listen', theme: 'crystal' },
          // Hold Abyss
          { x: 2360, y: 520, w: 140, h: 22, type: 'moving', vx: 70, rangeX: 110, baseX: 2360, baseY: 520, theme: 'wood' },
          // Captain's Stern Chamber
          { x: 2640, y: 600, w: 960, h: 280, type: 'solid', theme: 'wood' },
          { x: 2780, y: 460, w: 150, h: 22, type: 'oneway', theme: 'wood' }
        ],
        bubbles: [
          { x: 1560, y: 620, h: 320, r: 36 }
        ],
        checkpoints: [
          { x: 960, y: 576 },
          { x: 1680, y: 536 },
          { x: 2690, y: 556 }
        ],
        stars: [
          { id: '1-0', x: 1375, y: 255, pearlId: 3 },
          { id: '1-1', x: 2195, y: 185, pearlId: 4 },
          { id: '1-2', x: 2855, y: 405, pearlId: 5 }
        ],
        spores: [
          { id: '1-s0', x: 385, y: 470 },
          { id: '1-s1', x: 1150, y: 320 },
          { id: '1-s2', x: 1995, y: 280 },
          { id: '1-s3', x: 2430, y: 470 }
        ],
        shrines: [
          { id: '1-sh0', x: 1430, y: 568, cost: 1, label: "Astrolabe Lantern" }
        ],
        hazards: [
          { x: 1210, y: 585, type: 'kelp', phase: 0.4 },
          { x: 2050, y: 545, type: 'anemone', phase: 2.1 }
        ],
        enemies: [
          { x: 1850, y: 540, minX: 1660, maxX: 2200, type: 'jellyfish', speed: 55 },
          { x: 2880, y: 560, minX: 2700, maxX: 3000, type: 'eel', speed: 85 }
        ],
        npcs: [
          { x: 990, y: 575, id: 'ch2_mirror_hint', kind: 'pip_hint', label: "Ask Pip" }
        ],
        guardian: {
          x: 3100, y: 535, id: 'ch2_wraith', kind: 'wraith', name: "The Mirage Wraith", pacified: false, gateX: 3200
        },
        friendGoal: {
          x: 3400, y: 548, id: 'ch2_bramble_rescue', kind: 'bramble', name: "Master Bramble"
        }
      },

      // ==================== CHAPTER 3: THE MERMAID GROVE ====================
      {
        spawn: { x: 110, y: 560 },
        platforms: [
          { x: 0, y: 650, w: 600, h: 230, type: 'solid', theme: 'grove' },
          { x: 340, y: 510, w: 140, h: 24, type: 'oneway', theme: 'flower' },
          { x: 520, y: 390, w: 140, h: 24, type: 'oneway', theme: 'flower' },
          // Musical swaying blossoms
          { x: 740, y: 430, w: 135, h: 24, type: 'moving', vx: 65, rangeX: 100, baseX: 740, baseY: 430, theme: 'flower' },
          { x: 980, y: 340, w: 135, h: 24, type: 'moving', vy: 60, rangeY: 95, baseX: 980, baseY: 340, theme: 'flower' },
          // Crystal Chime Sanctuary
          { x: 1190, y: 610, w: 660, h: 260, type: 'solid', theme: 'grove' },
          { x: 1340, y: 470, w: 130, h: 22, type: 'listen', theme: 'crystal' },
          { x: 1540, y: 360, w: 140, h: 24, type: 'oneway', theme: 'flower' },
          { x: 1730, y: 260, w: 150, h: 22, type: 'listen', theme: 'crystal' },
          // Deceptive Lure-Light Chasm
          { x: 1960, y: 510, w: 130, h: 22, type: 'illusion', theme: 'flower' }, // Trap illusion
          { x: 2150, y: 460, w: 130, h: 22, type: 'illusion', theme: 'flower' }, // Trap illusion
          { x: 1980, y: 390, w: 145, h: 22, type: 'listen', theme: 'crystal' },   // True path
          { x: 2200, y: 340, w: 145, h: 22, type: 'listen', theme: 'crystal' },   // True path
          // Singing Shell Terrace
          { x: 2440, y: 590, w: 1260, h: 280, type: 'solid', theme: 'grove' },
          { x: 2640, y: 440, w: 150, h: 24, type: 'oneway', theme: 'flower' },
          { x: 2860, y: 330, w: 150, h: 24, type: 'oneway', theme: 'shell' }
        ],
        bubbles: [
          { x: 1900, y: 610, h: 310, r: 36 }
        ],
        checkpoints: [
          { x: 1240, y: 566 },
          { x: 2490, y: 546 }
        ],
        stars: [
          { id: '2-0', x: 1805, y: 205, pearlId: 6 },
          { id: '2-1', x: 2270, y: 285, pearlId: 7 },
          { id: '2-2', x: 2935, y: 275, pearlId: 8 }
        ],
        spores: [
          { id: '2-s0', x: 410, y: 460 },
          { id: '2-s1', x: 1405, y: 420 },
          { id: '2-s2', x: 2050, y: 340 },
          { id: '2-s3', x: 2715, y: 390 }
        ],
        shrines: [
          { id: '2-sh0', x: 1620, y: 558, cost: 1, label: "Crystal Harp Shrine" },
          { id: '2-sh1', x: 2740, y: 538, cost: 1, label: "Pearl Blossom Shrine" }
        ],
        hazards: [
          { x: 1480, y: 575, type: 'anemone', phase: 0.7 },
          { x: 2600, y: 555, type: 'kelp', phase: 1.5 }
        ],
        enemies: [
          { x: 1550, y: 565, minX: 1260, maxX: 1800, type: 'jellyfish', speed: 65 },
          { x: 2850, y: 545, minX: 2540, maxX: 3040, type: 'eel', speed: 90 }
        ],
        npcs: [
          { x: 1280, y: 565, id: 'ch3_lure_warning', kind: 'bramble_hint', label: "Ask Master Bramble" }
        ],
        guardian: {
          x: 3160, y: 525, id: 'ch3_mermaid_guardian', kind: 'mermaid', name: "Lady Nerissa", pacified: false, gateX: 3260
        },
        friendGoal: {
          x: 3490, y: 530, id: 'ch3_vespera_rescue', kind: 'vespera', name: "Vespera"
        }
      },

      // ==================== CHAPTER 4: THE HEART OF THE TIDE ====================
      {
        spawn: { x: 110, y: 580 },
        platforms: [
          { x: 0, y: 670, w: 620, h: 240, type: 'solid', theme: 'celestial' },
          { x: 350, y: 530, w: 150, h: 24, type: 'oneway', theme: 'crystal' },
          { x: 540, y: 400, w: 150, h: 24, type: 'oneway', theme: 'crystal' },
          // Constellation Islands
          { x: 780, y: 440, w: 150, h: 24, type: 'moving', vx: 75, rangeX: 120, baseX: 780, baseY: 440, theme: 'crystal' },
          { x: 1060, y: 360, w: 140, h: 22, type: 'listen', theme: 'crystal' },
          { x: 1290, y: 450, w: 140, h: 22, type: 'brittle', theme: 'crystal' },
          // Great Root Bridge
          { x: 1520, y: 620, w: 740, h: 280, type: 'solid', theme: 'celestial' },
          { x: 1680, y: 470, w: 150, h: 24, type: 'oneway', theme: 'flower' },
          { x: 1890, y: 350, w: 150, h: 24, type: 'oneway', theme: 'flower' },
          { x: 2100, y: 240, w: 160, h: 22, type: 'listen', theme: 'crystal' },
          // Starlight Ascent
          { x: 2380, y: 520, w: 140, h: 22, type: 'listen', theme: 'crystal' },
          { x: 2600, y: 430, w: 140, h: 24, type: 'moving', vy: 70, rangeY: 100, baseX: 2600, baseY: 430, theme: 'crystal' },
          { x: 2840, y: 360, w: 140, h: 22, type: 'listen', theme: 'crystal' },
          // The Great Pearl Nexus
          { x: 3080, y: 580, w: 820, h: 320, type: 'solid', theme: 'celestial' }
        ],
        bubbles: [
          { x: 2310, y: 630, h: 340, r: 40 }
        ],
        checkpoints: [
          { x: 1570, y: 576 },
          { x: 3140, y: 536 }
        ],
        stars: [
          { id: '3-0', x: 1130, y: 305, pearlId: 9 },
          { id: '3-1', x: 2180, y: 185, pearlId: 10 },
          { id: '3-2', x: 2910, y: 305, pearlId: 11 }
        ],
        spores: [
          { id: '3-s0', x: 425, y: 480 },
          { id: '3-s1', x: 1755, y: 420 },
          { id: '3-s2', x: 2450, y: 470 },
          { id: '3-s3', x: 3240, y: 530 }
        ],
        shrines: [
          { id: '3-sh0', x: 1960, y: 568, cost: 1, label: "Root-Thread Node" }
        ],
        hazards: [
          { x: 1810, y: 585, type: 'kelp', phase: 0.2 },
          { x: 2050, y: 585, type: 'anemone', phase: 1.8 }
        ],
        enemies: [
          { x: 1820, y: 575, minX: 1560, maxX: 2200, type: 'jellyfish', speed: 65 }
        ],
        npcs: [],
        guardian: null,
        friendGoal: {
          x: 3540, y: 510, id: 'ch4_heart_nexus', kind: 'heart', name: "The Heart of Indra's Net"
        }
      }
    ];
  }

  let levels = createLevels();

  /* --------------------------------------------------------------------------
   * 5. PLAYER, CAMERA & PHYSICS ENGINE
   * -------------------------------------------------------------------------- */
  const canvas = document.getElementById('world');
  const ctx = canvas.getContext('2d');

  let viewW = window.innerWidth;
  let viewH = window.innerHeight;
  let dpr = Math.min(window.devicePixelRatio || 1, 2);

  function resizeCanvas() {
    viewW = window.innerWidth;
    viewH = window.innerHeight;
    dpr = Math.min(window.devicePixelRatio || 1, 2);
    canvas.width = Math.floor(viewW * dpr);
    canvas.height = Math.floor(viewH * dpr);
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  }
  window.addEventListener('resize', resizeCanvas);
  resizeCanvas();

  const keys = {
    left: false,
    right: false,
    up: false,
    listen: false
  };

  const player = {
    x: 110,
    y: 520,
    w: 32,
    h: 48,
    vx: 0,
    vy: 0,
    facing: 1,
    grounded: false,
    coyoteTimer: 0,
    jumpBufferTimer: 0,
    jumpsRemaining: 2,
    isListening: false,
    listenRadius: 0,
    invulnTimer: 0,
    hurtFlash: 0,
    walkCycle: 0,
    scarfPoints: Array.from({ length: 7 }, () => ({ x: 110, y: 530 })),
    companionsPos: {
      pip: { x: 80, y: 500 },
      bramble: { x: 60, y: 530 },
      vespera: { x: 70, y: 490 }
    }
  };

  const camera = { x: 0, y: 0 };
  let particles = [];
  let ambientFish = [];
  let ambientBubbles = [];
  let worldTime = 0;
  let isPaused = false;
  let isDialogueOpen = false;
  let nearbyInteractable = null;

  function initAmbientLife() {
    ambientFish = Array.from({ length: 24 }, (_, i) => ({
      x: Math.random() * 3800,
      y: 90 + Math.random() * 540,
      speed: (18 + Math.random() * 28) * (i % 2 === 0 ? 1 : -1),
      size: 5 + Math.random() * 7,
      hue: i % 3 === 0 ? '#6ee7b7' : (i % 3 === 1 ? '#f9a8d4' : '#c4b5fd'),
      wobble: Math.random() * Math.PI * 2
    }));

    ambientBubbles = Array.from({ length: 42 }, () => ({
      x: Math.random() * 3800,
      y: Math.random() * 850,
      r: 2 + Math.random() * 5,
      speed: 22 + Math.random() * 35,
      sway: Math.random() * Math.PI * 2
    }));
  }
  initAmbientLife();

  function spawnBurst(x, y, color, count = 16) {
    for (let i = 0; i < count; i++) {
      const ang = (Math.PI * 2 * i) / count + Math.random() * 0.4;
      const spd = 40 + Math.random() * 130;
      particles.push({
        x, y,
        vx: Math.cos(ang) * spd,
        vy: Math.sin(ang) * spd - 30,
        r: 2.5 + Math.random() * 3.5,
        color,
        life: 0.7 + Math.random() * 0.5,
        maxLife: 1.2
      });
    }
  }

  /* --------------------------------------------------------------------------
   * 6. UI HELPERS, DIALOGUE & MODALS
   * -------------------------------------------------------------------------- */
  let toastTimeout = null;
  function showToast(msg) {
    const el = document.getElementById('toast');
    el.textContent = msg;
    el.classList.add('show');
    clearTimeout(toastTimeout);
    toastTimeout = setTimeout(() => el.classList.remove('show'), 3200);
  }

  function updateHUD() {
    const meta = CHAPTER_META[gameState.currentChapter];
    document.getElementById('hud-chapter-num').textContent = meta.num;
    document.getElementById('hud-chapter-title').textContent = meta.title;
    document.getElementById('hud-stars').textContent = `${gameState.starsCollected.size} / 12`;
    document.getElementById('hud-spores').textContent = gameState.spores;

    // Render 5-Heart Health Bar
    const heartsContainer = document.getElementById('hud-hearts');
    heartsContainer.innerHTML = '';
    for (let i = 0; i < gameState.maxHearts; i++) {
      const isFull = i < gameState.hearts;
      const svg = document.createElementNS('http://www.w3.org/2000/svg', 'svg');
      svg.setAttribute('viewBox', '0 0 24 24');
      svg.setAttribute('class', `heart-icon ${isFull ? 'full' : 'empty'}`);
      svg.innerHTML = `<path fill="${isFull ? '#fb7185' : '#64748b'}" stroke="${isFull ? '#fefce8' : 'none'}" stroke-width="1.4" d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>`;
      heartsContainer.appendChild(svg);
    }

    const setBadgeState = (id, state) => {
      const el = document.getElementById(id);
      el.classList.toggle('rescued', state === 'joined');
      el.classList.toggle('blessed', state === 'blessed');
    };
    setBadgeState('pip-badge', gameState.companions.pip);
    setBadgeState('bramble-badge', gameState.companions.bramble);
    setBadgeState('vespera-badge', gameState.companions.vespera);
  }

  function damagePlayer(reasonMsg, isAbyssFall = false) {
    if (player.invulnTimer > 0 && !isAbyssFall) return;

    audio.playSFX('hurt');
    gameState.hearts = Math.max(0, gameState.hearts - 1);
    player.hurtFlash = 0.45;
    player.invulnTimer = 1.6;
    updateHUD();

    // Animate heart pulse
    const icons = document.querySelectorAll('#hud-hearts .heart-icon');
    if (icons[gameState.hearts]) {
      icons[gameState.hearts].classList.add('heart-pulse');
    }

    if (gameState.hearts <= 0) {
      // All 5 hearts depleted -> Respawn at the very start of the game (Chapter 1)
      showToast("💔 All 5 hearts faded! The ocean tide carries Liri back to the start of Chapter I...");
      setTimeout(() => {
        resetFullRun();
      }, 950);
    } else {
      showToast(`${reasonMsg} (${gameState.hearts} / ${gameState.maxHearts} hearts left)`);
      if (isAbyssFall) {
        respawnAtCheckpoint();
      }
    }
  }

  function resetFullRun() {
    gameState.hearts = gameState.maxHearts;
    gameState.starsCollected.clear();
    gameState.shrinesRestored.clear();
    gameState.spores = 2;
    gameState.unlockedChapters = [true, false, false, false];
    gameState.companions = { pip: 'none', bramble: 'none', vespera: 'none' };
    gameState.scores = { uniting: 0, discernment: 0, haste: 0 };
    gameState.choices = {
      sentinelApproach: null,
      helpedStranger: false,
      shipIllusionPassed: false,
      mermaidApproach: null,
      finalChoice: null
    };
    levels = createLevels();
    loadChapter(0);
  }

  function announceChapter(idx) {
    const meta = CHAPTER_META[idx];
    const banner = document.getElementById('chapter-banner');
    document.getElementById('banner-eyebrow').textContent = meta.num;
    document.getElementById('banner-title').textContent = meta.title;
    document.getElementById('banner-sub').textContent = meta.subtitle;
    banner.classList.add('visible');
    setTimeout(() => banner.classList.remove('visible'), 3600);
  }

  function renderPortrait(kind) {
    const pCanvas = document.getElementById('dialogue-portrait');
    const pCtx = pCanvas.getContext('2d');
    pCtx.clearRect(0, 0, 156, 156);

    // Soft glowing backdrop
    const grad = pCtx.createRadialGradient(78, 70, 10, 78, 78, 78);
    grad.addColorStop(0, 'rgba(196, 181, 253, 0.35)');
    grad.addColorStop(1, 'rgba(7, 16, 38, 0.9)');
    pCtx.fillStyle = grad;
    pCtx.fillRect(0, 0, 156, 156);

    pCtx.save();
    pCtx.translate(78, 82);

    if (kind === 'pip') {
      // Cheerful Lantern-Fish
      pCtx.fillStyle = '#38d9c0';
      pCtx.beginPath();
      pCtx.ellipse(0, 6, 36, 26, 0, 0, Math.PI * 2);
      pCtx.fill();
      // Tail
      pCtx.fillStyle = '#f9a8d4';
      pCtx.beginPath();
      pCtx.moveTo(-32, 6);
      pCtx.lineTo(-54, -14);
      pCtx.lineTo(-48, 24);
      pCtx.closePath();
      pCtx.fill();
      // Lantern lure
      pCtx.strokeStyle = '#fefce8';
      pCtx.lineWidth = 3;
      pCtx.beginPath();
      pCtx.moveTo(12, -16);
      pCtx.quadraticCurveTo(34, -44, 44, -22);
      pCtx.stroke();
      pCtx.fillStyle = '#fde047';
      pCtx.beginPath();
      pCtx.arc(44, -20, 9, 0, Math.PI * 2);
      pCtx.fill();
      // Eye
      pCtx.fillStyle = '#071026';
      pCtx.beginPath();
      pCtx.arc(16, 0, 6, 0, Math.PI * 2);
      pCtx.fill();
      pCtx.fillStyle = '#fff';
      pCtx.beginPath();
      pCtx.arc(18, -2, 2.2, 0, Math.PI * 2);
      pCtx.fill();
    } else if (kind === 'seahorse') {
      pCtx.fillStyle = '#c4b5fd';
      pCtx.beginPath();
      pCtx.ellipse(0, 4, 24, 38, -0.15, 0, Math.PI * 2);
      pCtx.fill();
      pCtx.fillStyle = '#fde047';
      pCtx.beginPath();
      pCtx.moveTo(-10, -34); pCtx.lineTo(0, -52); pCtx.lineTo(12, -32);
      pCtx.fill();
      pCtx.fillStyle = '#071026';
      pCtx.beginPath();
      pCtx.arc(10, -14, 5, 0, Math.PI * 2);
      pCtx.fill();
    } else if (kind === 'bramble') {
      // Moss-Tortoise
      pCtx.fillStyle = '#1ea896';
      pCtx.beginPath();
      pCtx.arc(-4, 14, 42, Math.PI, 0);
      pCtx.fill();
      pCtx.fillStyle = '#6ee7b7';
      pCtx.beginPath();
      pCtx.arc(-18, -14, 12, 0, Math.PI * 2);
      pCtx.arc(8, -18, 14, 0, Math.PI * 2);
      pCtx.fill();
      pCtx.fillStyle = '#f9a8d4';
      pCtx.beginPath();
      pCtx.arc(8, -24, 6, 0, Math.PI * 2);
      pCtx.fill();
      // Head
      pCtx.fillStyle = '#fed7aa';
      pCtx.beginPath();
      pCtx.ellipse(42, 6, 16, 12, 0, 0, Math.PI * 2);
      pCtx.fill();
      pCtx.fillStyle = '#071026';
      pCtx.beginPath();
      pCtx.arc(46, 3, 3.5, 0, Math.PI * 2);
      pCtx.fill();
    } else if (kind === 'vespera' || kind === 'mermaid') {
      pCtx.fillStyle = kind === 'vespera' ? '#f9a8d4' : '#9b87f5';
      pCtx.beginPath();
      pCtx.arc(0, -12, 22, 0, Math.PI * 2);
      pCtx.fill();
      pCtx.fillStyle = '#fed7aa';
      pCtx.beginPath();
      pCtx.arc(0, -8, 15, 0, Math.PI * 2);
      pCtx.fill();
      pCtx.fillStyle = '#fde047';
      pCtx.beginPath();
      pCtx.arc(0, -28, 6, 0, Math.PI * 2);
      pCtx.fill();
      pCtx.fillStyle = '#071026';
      pCtx.beginPath();
      pCtx.arc(-5, -8, 2.5, 0, Math.PI * 2);
      pCtx.arc(5, -8, 2.5, 0, Math.PI * 2);
      pCtx.fill();
    } else if (kind === 'wraith') {
      pCtx.fillStyle = 'rgba(155, 135, 245, 0.7)';
      pCtx.beginPath();
      pCtx.moveTo(0, -42);
      pCtx.quadraticCurveTo(36, 0, 22, 38);
      pCtx.quadraticCurveTo(0, 22, -22, 38);
      pCtx.quadraticCurveTo(-36, 0, 0, -42);
      pCtx.fill();
      pCtx.fillStyle = '#fde047';
      pCtx.beginPath();
      pCtx.arc(-9, -8, 4, 0, Math.PI * 2);
      pCtx.arc(9, -8, 4, 0, Math.PI * 2);
      pCtx.fill();
    } else {
      // Snail / Heart / Chime
      pCtx.fillStyle = '#fde047';
      pCtx.beginPath();
      pCtx.arc(0, 0, 26, 0, Math.PI * 2);
      pCtx.fill();
      pCtx.strokeStyle = '#6ee7b7';
      pCtx.lineWidth = 3;
      pCtx.beginPath();
      pCtx.arc(0, 0, 38, 0, Math.PI * 2);
      pCtx.stroke();
    }
    pCtx.restore();
  }

  function openDialogue(dialogueKey) {
    const node = DIALOGUES[dialogueKey];
    if (!node) return;
    isDialogueOpen = true;
    keys.left = false;
    keys.right = false;
    audio.playSFX('talk');

    document.getElementById('speaker-name').textContent = node.speaker;
    document.getElementById('dialogue-role').textContent = node.role || '';
    const txt = typeof node.text === 'function' ? node.text() : node.text;
    document.getElementById('dialogue-text').textContent = txt;
    renderPortrait(node.portrait);

    const choicesBox = document.getElementById('dialogue-choices');
    choicesBox.innerHTML = '';
    node.choices.forEach(ch => {
      const btn = document.createElement('button');
      btn.className = 'choice-btn';
      const isDisabled = ch.disabled ? ch.disabled() : false;
      btn.disabled = isDisabled;
      btn.innerHTML = `<span>${ch.label}</span>${ch.tag ? `<span class="choice-tag">${ch.tag}</span>` : ''}`;
      btn.addEventListener('click', () => {
        audio.init();
        ch.action();
      });
      choicesBox.appendChild(btn);
    });

    document.getElementById('dialogue-panel').classList.add('open');
  }

  function closeDialogue() {
    isDialogueOpen = false;
    document.getElementById('dialogue-panel').classList.remove('open');
  }

  function loadChapter(idx) {
    gameState.currentChapter = idx;
    audio.setChapter(idx);
    const lvl = levels[idx];
    player.x = lvl.spawn.x;
    player.y = lvl.spawn.y;
    player.vx = 0;
    player.vy = 0;
    player.scarfPoints.forEach(pt => { pt.x = player.x; pt.y = player.y; });
    gameState.checkpoints[idx] = { x: lvl.spawn.x, y: lvl.spawn.y };
    particles = [];
    updateHUD();
    announceChapter(idx);
  }

  function respawnAtCheckpoint() {
    const cp = gameState.checkpoints[gameState.currentChapter];
    player.x = cp.x;
    player.y = cp.y;
    player.vx = 0;
    player.vy = 0;
    player.invulnTimer = 1.2;
    spawnBurst(player.x + 16, player.y + 24, '#6ee7b7', 18);
  }

  function renderJournalModal() {
    const chGrid = document.getElementById('journal-chapters');
    chGrid.innerHTML = '';
    CHAPTER_META.forEach((meta, i) => {
      const unlocked = gameState.unlockedChapters[i];
      const div = document.createElement('div');
      div.className = `chapter-node ${unlocked ? 'unlocked' : 'locked'} ${gameState.currentChapter === i ? 'current' : ''}`;
      div.innerHTML = `
        <div style="font-size:0.72rem; text-transform:uppercase; color:var(--periwinkle); font-weight:700;">${meta.num}</div>
        <div class="font-story" style="font-size:1.1rem; font-weight:700; margin:2px 0;">${meta.title}</div>
        <div style="font-size:0.75rem; color:${unlocked ? 'var(--seafoam)' : 'rgba(255,255,255,0.4)'};">
          ${unlocked ? (gameState.currentChapter === i ? 'Current Waters' : 'Travel Here') : 'Locked'}
        </div>
      `;
      if (unlocked) {
        div.addEventListener('click', () => {
          document.getElementById('modal-journal').classList.remove('active');
          isPaused = false;
          loadChapter(i);
        });
      }
      chGrid.appendChild(div);
    });

    document.getElementById('journal-star-count').textContent = `${gameState.starsCollected.size} / 12 Stars Found`;
    const loreGrid = document.getElementById('journal-lore');
    loreGrid.innerHTML = '';

    // Unlock lore pearls sequentially as Sea Stars are gathered
    const unlockedCount = gameState.starsCollected.size;
    MEMORY_PEARLS.forEach((pearl, idx) => {
      const isOpen = idx < unlockedCount;
      const card = document.createElement('div');
      card.className = `lore-card ${isOpen ? '' : 'locked'}`;
      card.innerHTML = `
        <div style="font-size:0.75rem; color:var(--gold); font-weight:700; margin-bottom:4px;">
          ${isOpen ? `✦ Memory Pearl #${idx + 1}: ${pearl.title}` : `✧ Sealed Memory Pearl #${idx + 1}`}
        </div>
        <div style="font-size:0.84rem; line-height:1.45; color:rgba(254,252,232,0.88);">
          ${isOpen ? pearl.text : 'Collect another golden Sea Star to awaken this reflection.'}
        </div>
      `;
      loreGrid.appendChild(card);
    });
  }

  function triggerEnding(endingKey) {
    const endings = {
      avatamsaka_net: {
        eyebrow: "Ending I • The Avatamsaka Sutra (Indra's Net)",
        title: "The Web of a Thousand Lights",
        story: "Liri joins hands with Pip, Master Bramble, and Vespera around the Great Pearl Nexus. As Pip's golden lantern, Bramble's mossy patience, and Vespera's crystal song touch the central pearl, silver threads of light leap across the entire seabed! Every coral polyp, sunken mast, and mermaid chime reflects the glow of every other—proving that when living beings care for one another, no single creature ever has to carry the darkness alone.",
        archetype: "🤝 The Collaborative Weaver",
        desc: "You solve challenges through empathy, coalition-building, and mutual support! Like the jewel-web of Indra's Net, you naturally look for how people's strengths connect and lift everyone together.",
        traits: [
          "You willingly shared resources and kindness even when the path ahead looked uncertain.",
          "You recognized that guardians acted out of fear rather than malice, turning obstacles into allies.",
          "In real life, you thrive when uniting friends, listening to different perspectives, and building shared solutions."
        ]
      },
      shurangama_emptiness: {
        eyebrow: "Ending II • The Shurangama Sutra (Boundless Awareness)",
        title: "The Mirror of Boundless Stillness",
        story: "Alone at the Heart of the Tide, Liri kneels in deep, unshakable stillness. She remembers the three Lenses of Perception gifted by Pip, Master Bramble, and Vespera—and stops trying to grasp or force a flame. In that vast underwater quiet, illusion falls away: Liri realizes that 'darkness' and 'light' were never enemies, only shifting waves upon the same clear, boundless ocean. From that realization, a serene radiance blooms effortlessly from within.",
        archetype: "🧘 The Mindful Observer",
        desc: "You solve problems through patience, deep listening, and questioning surface appearances! Rather than reacting impulsively, you step back to understand the root cause of a challenge.",
        traits: [
          "You respected your friends' own paths while cultivating inner clarity and self-reliance.",
          "You used Stillness & Listening to look past deceptive mirages and noisy distractions.",
          "In real life, you excel at staying calm under pressure, spotting hidden assumptions, and finding clarity in silence."
        ]
      },
      unlit_perspective: {
        eyebrow: "Ending III • Alternate Ending: The Unlit Tide",
        title: "Seeds in the Deep Dark",
        story: "The ancient beacon flickers once—and goes out. Liri did not succeed in relighting the ocean's great light, and a hushed, indigo twilight settles across the reef. At first, sadness fills the water. Yet as Liri sits quietly in the unlit deep, she notices something nobody foresaw: tiny dormant abyssal seeds and bioluminescent moss—species that can only sprout when the bright surface glare rests—are opening their petals for the very first time. Darkness was not the end of the ocean's story, only an unexpected new season of growth.",
        archetype: "🌱 The Lateral Innovator",
        desc: "You chart your own unconventional course and stay adaptable when plans take an unexpected turn! Even when a traditional goal isn't met, you discover hidden possibilities others overlook.",
        traits: [
          "You explored swiftly without feeling bound to follow conventional expectations.",
          "When the primary mission went unaccomplished, you uncovered a fresh perspective hidden inside the outcome.",
          "In real life, you are resilient, original, and able to reframe setbacks into brand-new discoveries."
        ]
      }
    };

    const e = endings[endingKey] || endings.avatamsaka_net;
    document.getElementById('ending-eyebrow').textContent = e.eyebrow;
    document.getElementById('ending-title').textContent = e.title;
    document.getElementById('ending-story').textContent = e.story;

    document.getElementById('quiz-badge').textContent = `✨ Problem-Solving Style Assessment`;
    document.getElementById('quiz-archetype-title').textContent = e.archetype;
    document.getElementById('quiz-archetype-desc').textContent = e.desc;

    const traitsList = document.getElementById('quiz-traits-list');
    traitsList.innerHTML = '';
    e.traits.forEach(t => {
      const li = document.createElement('li');
      li.textContent = t;
      traitsList.appendChild(li);
    });

    document.getElementById('ending-summary').innerHTML = `
      <span>❤️ ${gameState.hearts} / ${gameState.maxHearts} Hearts Remaining</span>
      <span>⭐ ${gameState.starsCollected.size} / 12 Sea Stars</span>
      <span>✨ ${gameState.shrinesRestored.size} Shrines Awakened</span>
    `;
    audio.playSFX('shrine');
    document.getElementById('modal-ending').classList.add('active');
    startConfettiCelebration(endingKey);
  }

  /* --------------------------------------------------------------------------
   * 6B. CELEBRATION CONFETTI SYSTEM (Party Finale Overlay)
   * -------------------------------------------------------------------------- */
  let confettiPieces = [];
  let confettiAnimId = null;

  function startConfettiCelebration(endingKey) {
    const cCanvas = document.getElementById('confetti-canvas');
    const cCtx = cCanvas.getContext('2d');
    cCanvas.width = window.innerWidth;
    cCanvas.height = window.innerHeight;

    const palettes = {
      avatamsaka_net: ['#fde047', '#6ee7b7', '#f9a8d4', '#38d9c0', '#fefce8'],
      shurangama_emptiness: ['#c4b5fd', '#9b87f5', '#6ee7b7', '#fefce8', '#fed7aa'],
      unlit_perspective: ['#6ee7b7', '#38d9c0', '#c4b5fd', '#f9a8d4', '#fde047']
    };
    const colors = palettes[endingKey] || palettes.avatamsaka_net;

    confettiPieces = Array.from({ length: 130 }, () => ({
      x: Math.random() * cCanvas.width,
      y: -20 - Math.random() * cCanvas.height * 0.6,
      w: 6 + Math.random() * 8,
      h: 4 + Math.random() * 6,
      vx: (Math.random() - 0.5) * 90,
      vy: 75 + Math.random() * 140,
      rot: Math.random() * Math.PI * 2,
      vRot: (Math.random() - 0.5) * 6,
      color: colors[Math.floor(Math.random() * colors.length)],
      shape: Math.random() > 0.45 ? 'ribbon' : 'star'
    }));

    cancelAnimationFrame(confettiAnimId);
    let lastC = performance.now();

    function stepConfetti(now) {
      if (!document.getElementById('modal-ending').classList.contains('active')) return;
      const dt = Math.min(0.05, (now - lastC) / 1000);
      lastC = now;

      cCtx.clearRect(0, 0, cCanvas.width, cCanvas.height);
      confettiPieces.forEach(p => {
        p.x += (p.vx + Math.sin(now * 0.002 + p.y * 0.02) * 28) * dt;
        p.y += p.vy * dt;
        p.rot += p.vRot * dt;
        if (p.y > cCanvas.height + 20) {
          p.y = -15;
          p.x = Math.random() * cCanvas.width;
        }

        cCtx.save();
        cCtx.translate(p.x, p.y);
        cCtx.rotate(p.rot);
        cCtx.fillStyle = p.color;
        if (p.shape === 'ribbon') {
          cCtx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h);
        } else {
          cCtx.beginPath();
          cCtx.arc(0, 0, p.w * 0.45, 0, Math.PI * 2);
          cCtx.fill();
        }
        cCtx.restore();
      });

      confettiAnimId = requestAnimationFrame(stepConfetti);
    }
    confettiAnimId = requestAnimationFrame(stepConfetti);
  }

  /* --------------------------------------------------------------------------
   * 7. INPUT HANDLING (Keyboard, Touch, UI Buttons)
   * -------------------------------------------------------------------------- */
  function triggerJump() {
    if (isDialogueOpen || isPaused) return;
    audio.init();
    player.jumpBufferTimer = 0.14;
  }

  function setListening(state) {
    if (isDialogueOpen || isPaused) state = false;
    if (player.isListening !== state) {
      player.isListening = state;
      audio.setListening(state);
      document.getElementById('btn-listen').classList.toggle('active-listen', state);
      document.getElementById('t-listen').classList.toggle('pressed', state);
    }
  }

  function triggerInteract() {
    if (isDialogueOpen || isPaused) return;
    audio.init();
    if (!nearbyInteractable) return;

    const obj = nearbyInteractable;
    if (obj.kind === 'shrine') {
      const key = `${gameState.currentChapter}-${obj.id}`;
      if (!gameState.shrinesRestored.has(key)) {
        if (gameState.spores >= obj.cost) {
          gameState.spores -= obj.cost;
          gameState.shrinesRestored.add(key);
          audio.playSFX('shrine');
          spawnBurst(obj.x, obj.y - 20, '#fde047', 26);
          updateHUD();
          showToast(`✨ ${obj.label} awakened! A thread in Indra's Net shines brighter.`);
        } else {
          showToast(`Needs ${obj.cost} Drift Spore to awaken ${obj.label}.`);
        }
      } else {
        showToast(`${obj.label} hums warmly with shared light.`);
      }
    } else if (obj.dialogueId) {
      openDialogue(obj.dialogueId);
    }
  }

  window.addEventListener('keydown', (e) => {
    if (['ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight', 'Space'].includes(e.code)) {
      e.preventDefault();
    }
    audio.init();

    if (e.code === 'ArrowLeft' || e.code === 'KeyA') keys.left = true;
    if (e.code === 'ArrowRight' || e.code === 'KeyD') keys.right = true;
    if (e.code === 'ArrowUp' || e.code === 'KeyW' || e.code === 'Space') {
      if (!keys.up) triggerJump();
      keys.up = true;
    }
    if (e.code === 'KeyL' || e.code === 'ShiftLeft' || e.code === 'ShiftRight') {
      keys.listen = true;
      setListening(true);
    }
    if (e.code === 'KeyE' || e.code === 'Enter') {
      triggerInteract();
    }
    if (e.code === 'KeyJ') {
      const m = document.getElementById('modal-journal');
      if (m.classList.contains('active')) {
        m.classList.remove('active');
        isPaused = false;
      } else if (!isDialogueOpen) {
        renderJournalModal();
        m.classList.add('active');
        isPaused = true;
      }
    }
    if (e.code === 'Escape') {
      const p = document.getElementById('modal-pause');
      if (p.classList.contains('active')) {
        p.classList.remove('active');
        isPaused = false;
      } else if (!isDialogueOpen) {
        p.classList.add('active');
        isPaused = true;
      }
    }
  });

  window.addEventListener('keyup', (e) => {
    if (e.code === 'ArrowLeft' || e.code === 'KeyA') keys.left = false;
    if (e.code === 'ArrowRight' || e.code === 'KeyD') keys.right = false;
    if (e.code === 'ArrowUp' || e.code === 'KeyW' || e.code === 'Space') keys.up = false;
    if (e.code === 'KeyL' || e.code === 'ShiftLeft' || e.code === 'ShiftRight') {
      keys.listen = false;
      setListening(false);
    }
  });

  // UI Button Listeners
  document.getElementById('btn-start-game').addEventListener('click', () => {
    audio.init();
    document.getElementById('modal-title').classList.remove('active');
    loadChapter(0);
  });

  const btnListen = document.getElementById('btn-listen');
  btnListen.addEventListener('mousedown', () => { audio.init(); setListening(true); });
  btnListen.addEventListener('mouseup', () => setListening(false));
  btnListen.addEventListener('mouseleave', () => setListening(false));
  btnListen.addEventListener('touchstart', (e) => { e.preventDefault(); audio.init(); setListening(true); });
  btnListen.addEventListener('touchend', (e) => { e.preventDefault(); setListening(false); });

  document.getElementById('btn-journal').addEventListener('click', () => {
    audio.init();
    renderJournalModal();
    document.getElementById('modal-journal').classList.add('active');
    isPaused = true;
  });
  document.getElementById('btn-close-journal').addEventListener('click', () => {
    document.getElementById('modal-journal').classList.remove('active');
    isPaused = false;
  });

  document.getElementById('btn-audio').addEventListener('click', () => {
    audio.init();
    const muted = audio.toggleMute();
    document.getElementById('audio-icon').textContent = muted ? '🔇' : '🔊';
  });

  document.getElementById('btn-pause').addEventListener('click', () => {
    document.getElementById('modal-pause').classList.add('active');
    isPaused = true;
  });
  document.getElementById('btn-resume').addEventListener('click', () => {
    document.getElementById('modal-pause').classList.remove('active');
    isPaused = false;
  });
  document.getElementById('btn-respawn').addEventListener('click', () => {
    document.getElementById('modal-pause').classList.remove('active');
    isPaused = false;
    respawnAtCheckpoint();
  });
  document.getElementById('btn-restart-chapter').addEventListener('click', () => {
    document.getElementById('modal-pause').classList.remove('active');
    isPaused = false;
    levels = createLevels();
    loadChapter(gameState.currentChapter);
  });

  document.getElementById('slider-music').addEventListener('input', (e) => {
    audio.updateVolumes(parseFloat(e.target.value), audio.sfxVol);
  });
  document.getElementById('slider-sfx').addEventListener('input', (e) => {
    audio.updateVolumes(audio.musicVol, parseFloat(e.target.value));
  });

  document.getElementById('btn-play-again').addEventListener('click', () => {
    document.getElementById('modal-ending').classList.remove('active');
    resetFullRun();
  });
  document.getElementById('btn-explore-more').addEventListener('click', () => {
    document.getElementById('modal-ending').classList.remove('active');
  });

  // Mobile Touch Bindings
  function bindTouchHold(id, onDown, onUp) {
    const el = document.getElementById(id);
    el.addEventListener('touchstart', (e) => { e.preventDefault(); audio.init(); el.classList.add('pressed'); onDown(); });
    el.addEventListener('touchend', (e) => { e.preventDefault(); el.classList.remove('pressed'); onUp(); });
    el.addEventListener('touchcancel', () => { el.classList.remove('pressed'); onUp(); });
  }
  bindTouchHold('t-left', () => { keys.left = true; }, () => { keys.left = false; });
  bindTouchHold('t-right', () => { keys.right = true; }, () => { keys.right = false; });
  bindTouchHold('t-listen', () => { setListening(true); }, () => { setListening(false); });
  document.getElementById('t-jump').addEventListener('touchstart', (e) => { e.preventDefault(); triggerJump(); });
  document.getElementById('t-interact').addEventListener('touchstart', (e) => { e.preventDefault(); triggerInteract(); });

  /* --------------------------------------------------------------------------
   * 8. UPDATE LOOP (Physics, Moving Platforms, Enemies, Collectibles)
   * -------------------------------------------------------------------------- */
  function update(dt) {
    worldTime += dt;
    const lvl = levels[gameState.currentChapter];
    const meta = CHAPTER_META[gameState.currentChapter];

    // Check if Liri is near any secret / listen platform for audio harmonic hint
    const nearSecret = lvl.platforms.some(p =>
      (p.type === 'listen' || p.type === 'illusion') &&
      Math.hypot((p.x + p.w / 2) - player.x, p.y - player.y) < 340
    );
    audio.tick(nearSecret);

    // Update ambient sea creatures & bubbles even when paused/talking
    ambientFish.forEach(f => {
      f.x += f.speed * dt;
      if (f.x > meta.width + 80) f.x = -80;
      if (f.x < -80) f.x = meta.width + 80;
    });
    ambientBubbles.forEach(b => {
      b.y -= b.speed * dt;
      if (b.y < -20) {
        b.y = meta.height + 20;
        b.x = Math.random() * meta.width;
      }
    });

    // Update particles
    particles = particles.filter(pt => {
      pt.x += pt.vx * dt;
      pt.y += pt.vy * dt;
      pt.vy += 120 * dt;
      pt.life -= dt;
      return pt.life > 0;
    });

    if (isPaused || isDialogueOpen) return;

    // Update moving & brittle platforms
    lvl.platforms.forEach(p => {
      p.prevX = p.x;
      p.prevY = p.y;
      if (p.type === 'moving') {
        if (p.rangeX) {
          p.x = p.baseX + Math.sin(worldTime * 1.35) * p.rangeX;
        }
        if (p.rangeY) {
          p.y = p.baseY + Math.cos(worldTime * 1.25) * p.rangeY;
        }
      } else if (p.type === 'brittle') {
        if (p.triggered) {
          p.timer -= dt;
          if (p.timer <= 0 && !p.broken) {
            p.broken = true;
            p.respawnTimer = 3.2;
            spawnBurst(p.x + p.w / 2, p.y, '#fed7aa', 12);
          }
        }
        if (p.broken) {
          p.respawnTimer -= dt;
          if (p.respawnTimer <= 0) {
            p.broken = false;
            p.triggered = false;
          }
        }
      }
    });

    // Listening aura expansion
    if (player.isListening) {
      player.listenRadius = Math.min(260, player.listenRadius + 540 * dt);
    } else {
      player.listenRadius = Math.max(0, player.listenRadius - 680 * dt);
    }

    // Horizontal movement (slower, serene movement when Listening)
    const moveSpeed = player.isListening ? 115 : 265;
    let targetVx = 0;
    if (keys.left) { targetVx -= moveSpeed; player.facing = -1; }
    if (keys.right) { targetVx += moveSpeed; player.facing = 1; }

    player.vx += (targetVx - player.vx) * Math.min(1, dt * 14);
    if (Math.abs(player.vx) > 15 && player.grounded) {
      player.walkCycle += dt * 9;
    }

    // Buoyant underwater gravity
    let gravity = 820;
    // Check magical rising bubble columns
    lvl.bubbles.forEach(b => {
      if (Math.abs((player.x + player.w / 2) - b.x) < b.r + 14 &&
          player.y + player.h > b.y - b.h && player.y < b.y) {
        gravity = -360;
        player.vy = Math.max(player.vy - 920 * dt, -280);
        player.jumpsRemaining = 2;
      }
    });

    player.vy += gravity * dt;
    player.vy = Math.min(player.vy, 540);

    // Coyote time & Jump Buffer
    if (player.grounded) {
      player.coyoteTimer = 0.13;
      player.jumpsRemaining = 2;
    } else {
      player.coyoteTimer -= dt;
    }

    if (player.jumpBufferTimer > 0) {
      player.jumpBufferTimer -= dt;
      if (player.coyoteTimer > 0) {
        player.vy = -420;
        player.grounded = false;
        player.coyoteTimer = 0;
        player.jumpBufferTimer = 0;
        player.jumpsRemaining = 1;
        audio.playSFX('jump');
        spawnBurst(player.x + player.w / 2, player.y + player.h, '#6ee7b7', 8);
      } else if (player.jumpsRemaining > 0) {
        player.vy = -385;
        player.jumpsRemaining = 0;
        player.jumpBufferTimer = 0;
        audio.playSFX('doubleJump');
        spawnBurst(player.x + player.w / 2, player.y + player.h, '#c4b5fd', 12);
      }
    }

    // Move & Collide X
    player.x += player.vx * dt;
    player.x = Math.max(12, Math.min(meta.width - player.w - 12, player.x));

    // Guardian barrier check
    if (lvl.guardian && !lvl.guardian.pacified) {
      if (player.x + player.w > lvl.guardian.gateX) {
        player.x = lvl.guardian.gateX - player.w;
        player.vx = 0;
      }
    }

    lvl.platforms.forEach(p => {
      if (p.type !== 'solid') return;
      if (rectsOverlap(player.x, player.y, player.w, player.h, p.x, p.y, p.w, p.h)) {
        if (player.vx > 0) player.x = p.x - player.w;
        else if (player.vx < 0) player.x = p.x + p.w;
        player.vx = 0;
      }
    });

    // Move & Collide Y
    const prevBottom = player.y + player.h;
    player.y += player.vy * dt;
    player.grounded = false;

    lvl.platforms.forEach(p => {
      if (p.broken) return;
      // Illusion platforms never hold weight!
      if (p.type === 'illusion') return;
      // Listening platforms only become solid when Liri is actively Listening!
      if (p.type === 'listen' && player.listenRadius < 60) return;

      if (p.type === 'solid') {
        if (rectsOverlap(player.x, player.y, player.w, player.h, p.x, p.y, p.w, p.h)) {
          if (player.vy > 0) {
            player.y = p.y - player.h;
            player.vy = 0;
            player.grounded = true;
          } else if (player.vy < 0) {
            player.y = p.y + p.h;
            player.vy = 0;
          }
        }
      } else {
        // One-way top landing
        if (player.vy >= 0 &&
            prevBottom <= p.y + 12 &&
            player.y + player.h >= p.y &&
            player.x + player.w > p.x + 4 &&
            player.x < p.x + p.w - 4) {
          player.y = p.y - player.h;
          player.vy = 0;
          player.grounded = true;

          // Carry player on moving platform
          if (p.type === 'moving') {
            player.x += (p.x - p.prevX);
          }
          // Trigger brittle platform collapse timer
          if (p.type === 'brittle' && !p.triggered) {
            p.triggered = true;
            p.timer = 0.75;
          }
        }
      }
    });

    // Abyss fall check (Deducts 1 Heart!)
    if (player.y > meta.height + 60) {
      damagePlayer("The abyssal current swept Liri under!", true);
    }

    // Update flowing scarf trail
    let anchorX = player.x + player.w / 2 - player.facing * 6;
    let anchorY = player.y + 18;
    player.scarfPoints.forEach((pt, idx) => {
      const targetX = anchorX - player.facing * (idx + 1) * 5;
      const targetY = anchorY + Math.sin(worldTime * 6 + idx * 0.7) * 2.5;
      pt.x += (targetX - pt.x) * Math.min(1, dt * 16);
      pt.y += (targetY - pt.y) * Math.min(1, dt * 16);
    });

    // Update companion followers smoothly (Only when physically 'joined' on the Uniting Path!)
    const followTargets = [
      { key: 'pip', ox: -36 * player.facing, oy: -18 + Math.sin(worldTime * 3.5) * 6 },
      { key: 'bramble', ox: -62 * player.facing, oy: 12 },
      { key: 'vespera', ox: -48 * player.facing, oy: -38 + Math.cos(worldTime * 2.8) * 7 }
    ];
    followTargets.forEach(ft => {
      if (gameState.companions[ft.key] === 'joined') {
        const pos = player.companionsPos[ft.key];
        pos.x += ((player.x + ft.ox) - pos.x) * Math.min(1, dt * 4.5);
        pos.y += ((player.y + ft.oy) - pos.y) * Math.min(1, dt * 4.5);
      }
    });

    // Hazards & Enemies (Deduct 1 Heart on contact)
    if (player.invulnTimer > 0) player.invulnTimer -= dt;
    if (player.hurtFlash > 0) player.hurtFlash -= dt;

    lvl.hazards.forEach(hz => {
      const activeCycle = Math.sin(worldTime * 2.4 + hz.phase);
      const isDangerous = activeCycle > 0.35;
      if (isDangerous && player.invulnTimer <= 0 &&
          Math.hypot((player.x + 16) - hz.x, (player.y + 28) - hz.y) < 30) {
        player.vy = -260;
        player.vx = -player.facing * 220;
        spawnBurst(player.x + 16, player.y + 24, '#fb7185', 16);
        damagePlayer("Ouch! Thorned reef flora stung Liri!");
      }
    });

    lvl.enemies.forEach(en => {
      // Listening calms creatures so they slow down!
      const spdMult = player.isListening ? 0.25 : 1;
      en.x += en.speed * spdMult * dt;
      if (en.x > en.maxX) { en.x = en.maxX; en.speed = -Math.abs(en.speed); }
      if (en.x < en.minX) { en.x = en.minX; en.speed = Math.abs(en.speed); }

      if (!player.isListening && player.invulnTimer <= 0 &&
          Math.hypot((player.x + 16) - en.x, (player.y + 24) - en.y) < 30) {
        player.vy = -250;
        player.vx = (player.x < en.x ? -1 : 1) * 230;
        spawnBurst(player.x + 16, player.y + 24, '#fb7185', 16);
        damagePlayer("Startled sea creature bumped Liri! Hold [L/Shift] to calm them.");
      }
    });

    // Collect Sea Stars
    lvl.stars.forEach(st => {
      if (!gameState.starsCollected.has(st.id) &&
          Math.hypot((player.x + 16) - st.x, (player.y + 24) - st.y) < 38) {
        gameState.starsCollected.add(st.id);
        audio.playSFX('star');
        spawnBurst(st.x, st.y, '#fde047', 24);
        updateHUD();
        const pearlNum = gameState.starsCollected.size;
        showToast(`⭐ Sea Star found! Memory Pearl #${pearlNum} unlocked in your Journal.`);
      }
    });

    // Collect Drift Spores
    lvl.spores.forEach(sp => {
      if (!sp.collected &&
          Math.hypot((player.x + 16) - sp.x, (player.y + 24) - sp.y) < 34) {
        sp.collected = true;
        gameState.spores += 1;
        audio.playSFX('spore');
        spawnBurst(sp.x, sp.y, '#6ee7b7', 14);
        updateHUD();
        showToast("✨ Gathered a glowing Drift Spore!");
      }
    });

    // Determine nearest interactable prompt
    nearbyInteractable = null;
    const candidates = [];
    lvl.shrines.forEach(sh => candidates.push({ x: sh.x, y: sh.y, kind: 'shrine', id: sh.id, cost: sh.cost, label: sh.label }));
    lvl.npcs.forEach(npc => candidates.push({ x: npc.x, y: npc.y, kind: npc.kind, dialogueId: npc.id, label: npc.label }));
    if (lvl.guardian && !lvl.guardian.pacified) {
      candidates.push({ x: lvl.guardian.x, y: lvl.guardian.y, kind: lvl.guardian.kind, dialogueId: lvl.guardian.id, label: lvl.guardian.name });
    }
    if (lvl.friendGoal) {
      candidates.push({ x: lvl.friendGoal.x, y: lvl.friendGoal.y, kind: lvl.friendGoal.kind, dialogueId: lvl.friendGoal.id, label: lvl.friendGoal.name });
    }

    let bestDist = 78;
    candidates.forEach(c => {
      const d = Math.hypot((player.x + 16) - c.x, (player.y + 24) - c.y);
      if (d < bestDist) {
        bestDist = d;
        nearbyInteractable = c;
      }
    });

    // Smooth Side-Scrolling Camera
    const targetCamX = player.x + player.w / 2 - viewW * 0.42;
    const targetCamY = player.y + player.h / 2 - viewH * 0.56;
    camera.x += (Math.max(0, Math.min(meta.width - viewW, targetCamX)) - camera.x) * Math.min(1, dt * 6.5);
    camera.y += (Math.max(0, Math.min(meta.height - viewH, targetCamY)) - camera.y) * Math.min(1, dt * 5.5);
  }

  function rectsOverlap(ax, ay, aw, ah, bx, by, bw, bh) {
    return ax < bx + bw && ax + aw > bx && ay < by + bh && ay + ah > by;
  }

  /* --------------------------------------------------------------------------
   * 9. ILLUSTRATED WATERCOLOR & CELESTIAL RENDERER
   * -------------------------------------------------------------------------- */
  function render() {
    const chIdx = gameState.currentChapter;
    const meta = CHAPTER_META[chIdx];
    const lvl = levels[chIdx];
    const pal = meta.palette;

    // 1. Rich Watercolor Deep Ocean Sky Wash
    const skyGrad = ctx.createLinearGradient(0, 0, 0, viewH);
    skyGrad.addColorStop(0, pal.top);
    skyGrad.addColorStop(0.55, pal.mid);
    skyGrad.addColorStop(1, pal.bot);
    ctx.fillStyle = skyGrad;
    ctx.fillRect(0, 0, viewW, viewH);

    // 2. Soft Sunbeams / Moonlight Rays filtering through water
    ctx.save();
    for (let i = 0; i < 6; i++) {
      const rx = ((i * 340 - camera.x * 0.18) % (viewW + 400)) - 150;
      const sway = Math.sin(worldTime * 0.6 + i) * 35;
      const rayGrad = ctx.createLinearGradient(rx, 0, rx + 120 + sway, viewH * 0.85);
      rayGrad.addColorStop(0, 'rgba(254, 252, 232, 0.11)');
      rayGrad.addColorStop(1, 'rgba(254, 252, 232, 0)');
      ctx.fillStyle = rayGrad;
      ctx.beginPath();
      ctx.moveTo(rx, 0);
      ctx.lineTo(rx + 95, 0);
      ctx.lineTo(rx + 230 + sway, viewH * 0.85);
      ctx.lineTo(rx + 60 + sway, viewH * 0.85);
      ctx.closePath();
      ctx.fill();
    }
    ctx.restore();

    // 3. Chapter-Specific Far Parallax Silhouettes & Indra's Net Constellations
    renderParallaxBackground(chIdx, pal);

    // Begin World Camera Transform
    ctx.save();
    ctx.translate(-camera.x, -camera.y);

    // 4. Indra's Net Threads connecting awakened shrines & friends
    renderIndrasNetThreads(lvl);

    // 5. Ambient Schools of Tiny Fish & Rising Bubbles
    ambientFish.forEach(f => {
      const fy = f.y + Math.sin(worldTime * 3 + f.wobble) * 5;
      ctx.save();
      ctx.translate(f.x, fy);
      if (f.speed < 0) ctx.scale(-1, 1);
      ctx.fillStyle = f.hue;
      ctx.globalAlpha = 0.42;
      ctx.beginPath();
      ctx.ellipse(0, 0, f.size, f.size * 0.48, 0, 0, Math.PI * 2);
      ctx.moveTo(-f.size, 0);
      ctx.lineTo(-f.size * 1.6, -f.size * 0.45);
      ctx.lineTo(-f.size * 1.6, f.size * 0.45);
      ctx.fill();
      ctx.restore();
    });

    ambientBubbles.forEach(b => {
      const bx = b.x + Math.sin(worldTime * 2 + b.sway) * 8;
      ctx.strokeStyle = 'rgba(254, 252, 232, 0.25)';
      ctx.lineWidth = 1.2;
      ctx.beginPath();
      ctx.arc(bx, b.y, b.r, 0, Math.PI * 2);
      ctx.stroke();
    });

    // 6. Magical Rising Bubble Columns
    lvl.bubbles.forEach(b => {
      const bGrad = ctx.createLinearGradient(b.x, b.y, b.x, b.y - b.h);
      bGrad.addColorStop(0, 'rgba(110, 231, 183, 0.24)');
      bGrad.addColorStop(1, 'rgba(196, 181, 253, 0.04)');
      ctx.fillStyle = bGrad;
      ctx.beginPath();
      ctx.roundRect(b.x - b.r, b.y - b.h, b.r * 2, b.h, 20);
      ctx.fill();

      for (let i = 0; i < 6; i++) {
        const py = b.y - ((worldTime * 110 + i * 55) % b.h);
        const px = b.x + Math.sin(worldTime * 4 + i) * (b.r * 0.55);
        ctx.fillStyle = 'rgba(254, 252, 232, 0.5)';
        ctx.beginPath();
        ctx.arc(px, py, 4 + (i % 3), 0, Math.PI * 2);
        ctx.fill();
      }
    });

    // 7. Platforms (Watercolor Organic Ledges, Mushrooms, Brittle Planks, Listening Bridges)
    lvl.platforms.forEach(p => renderPlatform(p));

    // 8. Checkpoints (Pearl Lanterns)
    lvl.checkpoints.forEach(cp => {
      const active = gameState.checkpoints[chIdx].x === cp.x;
      ctx.strokeStyle = '#c4b5fd';
      ctx.lineWidth = 3;
      ctx.beginPath();
      ctx.moveTo(cp.x + 12, cp.y + 44);
      ctx.quadraticCurveTo(cp.x + 4, cp.y + 18, cp.x + 14, cp.y + 4);
      ctx.stroke();

      if (active) {
        const glow = ctx.createRadialGradient(cp.x + 14, cp.y + 6, 2, cp.x + 14, cp.y + 6, 36);
        glow.addColorStop(0, 'rgba(253, 224, 71, 0.65)');
        glow.addColorStop(1, 'rgba(253, 224, 71, 0)');
        ctx.fillStyle = glow;
        ctx.beginPath();
        ctx.arc(cp.x + 14, cp.y + 6, 36, 0, Math.PI * 2);
        ctx.fill();
      }
      ctx.fillStyle = active ? '#fde047' : 'rgba(254, 252, 232, 0.45)';
      ctx.beginPath();
      ctx.arc(cp.x + 14, cp.y + 6, 8, 0, Math.PI * 2);
      ctx.fill();
    });

    // 9. Coral Shrines (Indra's Net Nodes)
    lvl.shrines.forEach(sh => {
      const lit = gameState.shrinesRestored.has(`${chIdx}-${sh.id}`);
      ctx.save();
      ctx.translate(sh.x, sh.y);
      if (lit) {
        const g = ctx.createRadialGradient(0, -14, 4, 0, -14, 58);
        g.addColorStop(0, 'rgba(249, 168, 212, 0.65)');
        g.addColorStop(1, 'rgba(249, 168, 212, 0)');
        ctx.fillStyle = g;
        ctx.beginPath();
        ctx.arc(0, -14, 58, 0, Math.PI * 2);
        ctx.fill();
      }
      // Pedestal
      ctx.fillStyle = '#1e3a5f';
      ctx.beginPath();
      ctx.roundRect(-18, -6, 36, 18, 6);
      ctx.fill();
      // Blooming Coral Lotus
      ctx.fillStyle = lit ? '#f9a8d4' : '#475569';
      for (let a = -2; a <= 2; a++) {
        ctx.beginPath();
        ctx.ellipse(a * 6, -16 - Math.abs(a) * -2, 6, 14, a * 0.25, 0, Math.PI * 2);
        ctx.fill();
      }
      ctx.restore();
    });

    // 10. Collectibles: Sea Stars & Drift Spores
    lvl.stars.forEach(st => {
      if (gameState.starsCollected.has(st.id)) return;
      const bob = Math.sin(worldTime * 3.2 + st.x) * 6;
      renderSeaStar(st.x, st.y + bob, 14 + Math.sin(worldTime * 5) * 1.5);
    });

    lvl.spores.forEach(sp => {
      if (sp.collected) return;
      const bob = Math.cos(worldTime * 3.5 + sp.x) * 5;
      const g = ctx.createRadialGradient(sp.x, sp.y + bob, 2, sp.x, sp.y + bob, 22);
      g.addColorStop(0, 'rgba(110, 231, 183, 0.85)');
      g.addColorStop(1, 'rgba(110, 231, 183, 0)');
      ctx.fillStyle = g;
      ctx.beginPath();
      ctx.arc(sp.x, sp.y + bob, 22, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = '#fefce8';
      ctx.beginPath();
      ctx.arc(sp.x, sp.y + bob, 5, 0, Math.PI * 2);
      ctx.fill();
    });

    // 11. Hazards (Telegraphed Thorned Kelp & Pulsing Anemones)
    lvl.hazards.forEach(hz => {
      const cycle = Math.sin(worldTime * 2.4 + hz.phase);
      const danger = cycle > 0.35;
      ctx.save();
      ctx.translate(hz.x, hz.y);
      ctx.strokeStyle = danger ? '#fb7185' : '#6ee7b7';
      ctx.lineWidth = danger ? 5 : 3;
      for (let i = -2; i <= 2; i++) {
        const reach = danger ? 36 : 16;
        ctx.beginPath();
        ctx.moveTo(i * 6, 14);
        ctx.quadraticCurveTo(i * 12, -reach * 0.5, i * 16, -reach);
        ctx.stroke();
      }
      ctx.restore();
    });

    // 12. Creatures / Enemies (Calmed when Liri Listens)
    lvl.enemies.forEach(en => renderCreature(en));

    // 13. NPCs, Guardians & Missing Friends
    lvl.npcs.forEach(npc => renderCharacterMarker(npc.x, npc.y, npc.kind, npc.label));
    if (lvl.guardian && !lvl.guardian.pacified) {
      // Shimmering barrier veil
      ctx.strokeStyle = 'rgba(249, 168, 212, 0.55)';
      ctx.lineWidth = 3;
      ctx.setLineDash([8, 8]);
      ctx.beginPath();
      ctx.moveTo(lvl.guardian.gateX, lvl.guardian.y - 160);
      ctx.lineTo(lvl.guardian.gateX, lvl.guardian.y + 55);
      ctx.stroke();
      ctx.setLineDash([]);
      renderCharacterMarker(lvl.guardian.x, lvl.guardian.y, lvl.guardian.kind, lvl.guardian.name);
    }
    if (lvl.friendGoal) {
      renderCharacterMarker(lvl.friendGoal.x, lvl.friendGoal.y, lvl.friendGoal.kind, lvl.friendGoal.name);
    }

    // 14. Rescued Companions physically swimming with Liri (Uniting Path)
    if (gameState.companions.pip === 'joined') {
      renderCharacterMarker(player.companionsPos.pip.x, player.companionsPos.pip.y, 'pip', '');
    }
    if (gameState.companions.bramble === 'joined') {
      renderCharacterMarker(player.companionsPos.bramble.x, player.companionsPos.bramble.y, 'bramble', '');
    }
    if (gameState.companions.vespera === 'joined') {
      renderCharacterMarker(player.companionsPos.vespera.x, player.companionsPos.vespera.y, 'vespera', '');
    }

    // 15. Main Heroine: LIRI
    renderLiri();

    // 16. Particle Sparkles
    particles.forEach(pt => {
      ctx.globalAlpha = Math.max(0, pt.life / pt.maxLife);
      ctx.fillStyle = pt.color;
      ctx.beginPath();
      ctx.arc(pt.x, pt.y, pt.r, 0, Math.PI * 2);
      ctx.fill();
    });
    ctx.globalAlpha = 1;

    // 17. Floating Interaction Prompt Bubble
    if (nearbyInteractable && !isDialogueOpen) {
      const ix = nearbyInteractable.x;
      const iy = nearbyInteractable.y - 58 + Math.sin(worldTime * 4) * 4;
      ctx.fillStyle = 'rgba(10, 22, 52, 0.9)';
      ctx.strokeStyle = '#fde047';
      ctx.lineWidth = 1.5;
      ctx.beginPath();
      ctx.roundRect(ix - 64, iy - 16, 128, 28, 14);
      ctx.fill();
      ctx.stroke();

      ctx.fillStyle = '#fefce8';
      ctx.font = '700 12px Quicksand, sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText(`💬 ${nearbyInteractable.label}`, ix, iy + 2);
    }

    // End World Camera Transform
    ctx.restore();

    // 18. Pip's Warm Lantern Glow in Darker Waters (Joined or Lens Blessing)
    if (gameState.companions.pip === 'joined' || gameState.companions.pip === 'blessed') {
      const px = (gameState.companions.pip === 'joined' ? player.companionsPos.pip.x : player.x + 16) - camera.x;
      const py = (gameState.companions.pip === 'joined' ? player.companionsPos.pip.y : player.y + 10) - camera.y;
      const pGlow = ctx.createRadialGradient(px, py, 10, px, py, 195);
      pGlow.addColorStop(0, gameState.companions.pip === 'joined' ? 'rgba(253, 224, 71, 0.18)' : 'rgba(196, 181, 253, 0.16)');
      pGlow.addColorStop(1, 'rgba(253, 224, 71, 0)');
      ctx.fillStyle = pGlow;
      ctx.fillRect(0, 0, viewW, viewH);
    }

    // 19. Hurt Flash Vignette
    if (player.hurtFlash > 0) {
      ctx.fillStyle = `rgba(251, 113, 133, ${player.hurtFlash * 0.45})`;
      ctx.fillRect(0, 0, viewW, viewH);
    }
  }

  function renderParallaxBackground(chIdx, pal) {
    ctx.save();
    // Distant watercolor hills / coral silhouettes
    ctx.fillStyle = 'rgba(13, 29, 66, 0.45)';
    ctx.beginPath();
    ctx.moveTo(0, viewH);
    for (let x = 0; x <= viewW + 120; x += 120) {
      const wx = x + camera.x * 0.22;
      const h = Math.sin(wx * 0.003) * 75 + Math.cos(wx * 0.007) * 45 + 210;
      ctx.lineTo(x, viewH - h);
    }
    ctx.lineTo(viewW, viewH);
    ctx.closePath();
    ctx.fill();

    // Chapter-specific iconic silhouettes
    if (chIdx === 1) {
      // Sunken Ship giant wooden ribs in background
      ctx.strokeStyle = 'rgba(196, 181, 253, 0.1)';
      ctx.lineWidth = 14;
      for (let i = 0; i < 9; i++) {
        const rx = ((i * 280 - camera.x * 0.32) % (viewW + 400));
        ctx.beginPath();
        ctx.moveTo(rx, viewH);
        ctx.quadraticCurveTo(rx - 40, viewH * 0.42, rx + 70, viewH * 0.12);
        ctx.stroke();
      }
    } else if (chIdx === 2) {
      // Mermaid Grove giant crystal arches & floating petals
      ctx.strokeStyle = 'rgba(110, 231, 183, 0.14)';
      ctx.lineWidth = 4;
      for (let i = 0; i < 6; i++) {
        const ax = ((i * 360 - camera.x * 0.28) % (viewW + 420));
        ctx.beginPath();
        ctx.arc(ax, viewH - 60, 160, Math.PI, 0);
        ctx.stroke();
      }
    } else if (chIdx === 3) {
      // Heart of the Tide: Indra's Net Celestial Web in the Underwater Sky
      const nodes = [];
      for (let i = 0; i < 14; i++) {
        nodes.push({
          x: ((i * 190 - camera.x * 0.15 + viewW * 2) % (viewW + 200)) - 100,
          y: 90 + (i % 4) * 75 + Math.sin(worldTime + i) * 12
        });
      }
      ctx.strokeStyle = 'rgba(253, 224, 71, 0.16)';
      ctx.lineWidth = 1.2;
      for (let i = 0; i < nodes.length; i++) {
        for (let j = i + 1; j < nodes.length; j++) {
          if (Math.hypot(nodes[i].x - nodes[j].x, nodes[i].y - nodes[j].y) < 230) {
            ctx.beginPath();
            ctx.moveTo(nodes[i].x, nodes[i].y);
            ctx.lineTo(nodes[j].x, nodes[j].y);
            ctx.stroke();
          }
        }
      }
      nodes.forEach(n => {
        ctx.fillStyle = '#fde047';
        ctx.beginPath();
        ctx.arc(n.x, n.y, 3.5, 0, Math.PI * 2);
        ctx.fill();
      });
    }

    // Midground swaying kelp forest
    ctx.strokeStyle = pal.accent;
    ctx.globalAlpha = 0.16;
    ctx.lineWidth = 7;
    ctx.lineCap = 'round';
    for (let i = 0; i < 18; i++) {
      const kx = ((i * 140 - camera.x * 0.45 + 2000) % (viewW + 200)) - 60;
      const sway = Math.sin(worldTime * 1.4 + i) * 28;
      ctx.beginPath();
      ctx.moveTo(kx, viewH);
      ctx.quadraticCurveTo(kx + sway, viewH - 150, kx - sway * 0.6, viewH - 290);
      ctx.stroke();
    }
    ctx.restore();
  }

  function renderIndrasNetThreads(lvl) {
    // Draw glowing threads linking Liri to awakened shrines in the chapter
    lvl.shrines.forEach(sh => {
      if (gameState.shrinesRestored.has(`${gameState.currentChapter}-${sh.id}`)) {
        ctx.save();
        ctx.strokeStyle = 'rgba(253, 224, 71, 0.28)';
        ctx.lineWidth = 1.5;
        ctx.setLineDash([5, 6]);
        ctx.beginPath();
        ctx.moveTo(sh.x, sh.y - 16);
        ctx.quadraticCurveTo((sh.x + player.x) / 2, Math.min(sh.y, player.y) - 90, player.x + 16, player.y + 20);
        ctx.stroke();
        ctx.restore();
      }
    });
  }

  function renderPlatform(p) {
    if (p.broken) return;
    ctx.save();

    // Listening-revealed platform visibility logic
    if (p.type === 'listen') {
      const dist = Math.hypot((p.x + p.w / 2) - (player.x + 16), p.y - (player.y + 24));
      const revealed = player.listenRadius > 50 && dist < player.listenRadius + 140;
      ctx.globalAlpha = revealed ? 0.92 : 0.14;
      ctx.fillStyle = '#6ee7b7';
      ctx.strokeStyle = '#fde047';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.roundRect(p.x, p.y, p.w, p.h, 12);
      ctx.fill();
      if (revealed) ctx.stroke();
      ctx.restore();
      return;
    }

    // Illusion platform (flickers subtly when Liri Listens!)
    if (p.type === 'illusion') {
      const dist = Math.hypot((p.x + p.w / 2) - (player.x + 16), p.y - (player.y + 24));
      const exposed = player.listenRadius > 50 && dist < player.listenRadius + 150;
      ctx.globalAlpha = exposed ? 0.22 : (0.75 + Math.sin(worldTime * 8) * 0.12);
      ctx.fillStyle = '#f9a8d4';
      ctx.beginPath();
      ctx.roundRect(p.x, p.y, p.w, p.h, 12);
      ctx.fill();
      if (exposed) {
        ctx.fillStyle = '#fefce8';
        ctx.font = '600 11px Quicksand, sans-serif';
        ctx.textAlign = 'center';
        ctx.fillText('Mirage', p.x + p.w / 2, p.y - 6);
      }
      ctx.restore();
      return;
    }

    const shakeX = (p.type === 'brittle' && p.triggered) ? Math.sin(worldTime * 48) * 3 : 0;

    if (p.type === 'solid') {
      const grad = ctx.createLinearGradient(p.x, p.y, p.x, p.y + p.h);
      grad.addColorStop(0, p.theme === 'wood' ? '#3b2f4a' : (p.theme === 'grove' ? '#1e3b68' : '#163560'));
      grad.addColorStop(1, '#071026');
      ctx.fillStyle = grad;
      ctx.beginPath();
      ctx.roundRect(p.x, p.y, p.w, p.h, [18, 18, 0, 0]);
      ctx.fill();

      // Soft moss / coral top rim
      ctx.fillStyle = p.theme === 'wood' ? '#fed7aa' : (p.theme === 'celestial' ? '#fde047' : '#38d9c0');
      ctx.globalAlpha = 0.65;
      ctx.beginPath();
      ctx.roundRect(p.x + 4, p.y, p.w - 8, 7, 6);
      ctx.fill();
    } else {
      // One-way mushroom / shell / flower / brittle ledge
      ctx.fillStyle = p.type === 'brittle' ? '#fed7aa' :
                      (p.theme === 'flower' ? '#f9a8d4' :
                      (p.theme === 'shell' ? '#c4b5fd' : '#38d9c0'));
      ctx.beginPath();
      ctx.roundRect(p.x + shakeX, p.y, p.w, p.h, 14);
      ctx.fill();

      ctx.strokeStyle = 'rgba(254, 252, 232, 0.5)';
      ctx.lineWidth = 1.5;
      ctx.stroke();
    }
    ctx.restore();
  }

  function renderSeaStar(x, y, radius) {
    ctx.save();
    ctx.translate(x, y);
    ctx.rotate(Math.sin(worldTime * 2 + x) * 0.18);

    const glow = ctx.createRadialGradient(0, 0, 2, 0, 0, radius * 2.1);
    glow.addColorStop(0, 'rgba(253, 224, 71, 0.7)');
    glow.addColorStop(1, 'rgba(253, 224, 71, 0)');
    ctx.fillStyle = glow;
    ctx.beginPath();
    ctx.arc(0, 0, radius * 2.1, 0, Math.PI * 2);
    ctx.fill();

    ctx.fillStyle = '#fde047';
    ctx.strokeStyle = '#fefce8';
    ctx.lineWidth = 1.4;
    ctx.beginPath();
    for (let i = 0; i < 10; i++) {
      const r = i % 2 === 0 ? radius : radius * 0.46;
      const a = (Math.PI * i) / 5 - Math.PI / 2;
      if (i === 0) ctx.moveTo(Math.cos(a) * r, Math.sin(a) * r);
      else ctx.lineTo(Math.cos(a) * r, Math.sin(a) * r);
    }
    ctx.closePath();
    ctx.fill();
    ctx.stroke();
    ctx.restore();
  }

  function renderCreature(en) {
    ctx.save();
    ctx.translate(en.x, en.y);
    const calmed = player.isListening;
    if (calmed) {
      ctx.strokeStyle = 'rgba(110, 231, 183, 0.6)';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.arc(0, 0, 24, 0, Math.PI * 2);
      ctx.stroke();
    }

    if (en.type === 'jellyfish') {
      const pulse = Math.sin(worldTime * 4) * 3;
      ctx.fillStyle = calmed ? 'rgba(110, 231, 183, 0.75)' : 'rgba(196, 181, 253, 0.85)';
      ctx.beginPath();
      ctx.arc(0, -4, 16 + pulse, Math.PI, 0);
      ctx.fill();
      ctx.strokeStyle = '#fde047';
      ctx.lineWidth = 2;
      for (let t = -10; t <= 10; t += 6) {
        ctx.beginPath();
        ctx.moveTo(t, -4);
        ctx.lineTo(t + Math.sin(worldTime * 6 + t) * 4, 18);
        ctx.stroke();
      }
    } else if (en.type === 'crab') {
      ctx.fillStyle = calmed ? '#6ee7b7' : '#f9a8d4';
      ctx.beginPath();
      ctx.ellipse(0, 4, 18, 11, 0, 0, Math.PI * 2);
      ctx.fill();
    } else {
      // Shadow Eel
      ctx.strokeStyle = calmed ? '#6ee7b7' : '#9b87f5';
      ctx.lineWidth = 8;
      ctx.lineCap = 'round';
      ctx.beginPath();
      ctx.moveTo(-20, Math.sin(worldTime * 7) * 5);
      ctx.quadraticCurveTo(0, -Math.sin(worldTime * 7) * 7, 20, Math.sin(worldTime * 7) * 5);
      ctx.stroke();
    }
    ctx.restore();
  }

  function renderCharacterMarker(x, y, kind, label) {
    ctx.save();
    ctx.translate(x, y);
    const bob = Math.sin(worldTime * 2.6 + x) * 4;

    // Soft aura
    const g = ctx.createRadialGradient(0, bob, 4, 0, bob, 42);
    g.addColorStop(0, 'rgba(253, 224, 71, 0.32)');
    g.addColorStop(1, 'rgba(253, 224, 71, 0)');
    ctx.fillStyle = g;
    ctx.beginPath();
    ctx.arc(0, bob, 42, 0, Math.PI * 2);
    ctx.fill();

    if (kind === 'pip' || kind === 'pip_hint') {
      ctx.fillStyle = '#38d9c0';
      ctx.beginPath();
      ctx.ellipse(0, bob, 14, 10, 0, 0, Math.PI * 2);
      ctx.fill();
      ctx.fillStyle = '#fde047';
      ctx.beginPath();
      ctx.arc(14, bob - 10, 4.5, 0, Math.PI * 2);
      ctx.fill();
    } else if (kind === 'bramble' || kind === 'bramble_hint') {
      ctx.fillStyle = '#1ea896';
      ctx.beginPath();
      ctx.arc(0, bob + 8, 22, Math.PI, 0);
      ctx.fill();
      ctx.fillStyle = '#f9a8d4';
      ctx.beginPath();
      ctx.arc(-4, bob - 14, 5, 0, Math.PI * 2);
      ctx.fill();
    } else if (kind === 'vespera' || kind === 'mermaid') {
      ctx.fillStyle = kind === 'vespera' ? '#f9a8d4' : '#9b87f5';
      ctx.beginPath();
      ctx.ellipse(0, bob, 13, 22, 0, 0, Math.PI * 2);
      ctx.fill();
      ctx.fillStyle = '#fde047';
      ctx.beginPath();
      ctx.arc(0, bob - 24, 5, 0, Math.PI * 2);
      ctx.fill();
    } else if (kind === 'seahorse') {
      ctx.fillStyle = '#c4b5fd';
      ctx.beginPath();
      ctx.ellipse(0, bob, 15, 28, -0.1, 0, Math.PI * 2);
      ctx.fill();
      ctx.fillStyle = '#fde047';
      ctx.beginPath();
      ctx.moveTo(-6, bob - 28); ctx.lineTo(0, bob - 40); ctx.lineTo(6, bob - 28);
      ctx.fill();
    } else if (kind === 'wraith') {
      ctx.fillStyle = 'rgba(155, 135, 245, 0.8)';
      ctx.beginPath();
      ctx.arc(0, bob - 6, 20, 0, Math.PI * 2);
      ctx.fill();
    } else if (kind === 'heart') {
      // Great Pearl Nexus
      const pulse = 22 + Math.sin(worldTime * 3) * 4;
      ctx.strokeStyle = '#fde047';
      ctx.lineWidth = 3;
      ctx.beginPath();
      ctx.arc(0, bob - 12, pulse + 10, 0, Math.PI * 2);
      ctx.stroke();
      ctx.fillStyle = '#fefce8';
      ctx.beginPath();
      ctx.arc(0, bob - 12, pulse, 0, Math.PI * 2);
      ctx.fill();
    } else {
      // Snail / Chime
      ctx.fillStyle = '#fed7aa';
      ctx.beginPath();
      ctx.arc(0, bob + 4, 13, 0, Math.PI * 2);
      ctx.fill();
    }

    if (label) {
      ctx.fillStyle = 'rgba(254, 252, 232, 0.85)';
      ctx.font = '600 11px Quicksand, sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText(label, 0, bob - 34);
    }
    ctx.restore();
  }

  function renderLiri() {
    ctx.save();
    if (player.invulnTimer > 0 && Math.floor(worldTime * 16) % 2 === 0) {
      ctx.globalAlpha = 0.45;
    }

    // Stillness & Listening Ripples (Shurangama Awareness Aura)
    if (player.listenRadius > 2) {
      const cx = player.x + player.w / 2;
      const cy = player.y + player.h / 2;
      for (let r = 0; r < 3; r++) {
        const rad = ((player.listenRadius + r * 65 + worldTime * 50) % Math.max(40, player.listenRadius));
        ctx.strokeStyle = `rgba(110, 231, 183, ${0.42 * (1 - rad / Math.max(41, player.listenRadius))})`;
        ctx.lineWidth = 2;
        ctx.beginPath();
        ctx.arc(cx, cy, rad, 0, Math.PI * 2);
        ctx.stroke();
      }
    }

    // Flowing Sea-Silk Scarf Trail
    ctx.strokeStyle = '#f9a8d4';
    ctx.lineWidth = 7;
    ctx.lineCap = 'round';
    ctx.beginPath();
    ctx.moveTo(player.x + player.w / 2, player.y + 18);
    player.scarfPoints.forEach(pt => ctx.lineTo(pt.x, pt.y));
    ctx.stroke();

    const cx = player.x + player.w / 2;
    const cy = player.y + player.h / 2;
    ctx.translate(cx, cy);
    if (player.facing < 0) ctx.scale(-1, 1);

    // Gentle swimming / walking bob
    const stepBob = player.grounded ? Math.abs(Math.sin(player.walkCycle)) * -3 : -2;

    // Cloak / Tunic
    ctx.fillStyle = '#1ea896';
    ctx.beginPath();
    ctx.moveTo(-10, -4 + stepBob);
    ctx.lineTo(10, -4 + stepBob);
    ctx.lineTo(14, 20 + stepBob);
    ctx.lineTo(-14, 20 + stepBob);
    ctx.closePath();
    ctx.fill();

    // Boots
    const legSwing = player.grounded ? Math.sin(player.walkCycle) * 5 : 4;
    ctx.fillStyle = '#0d1d42';
    ctx.beginPath();
    ctx.arc(-5 + legSwing, 22, 4, 0, Math.PI * 2);
    ctx.arc(5 - legSwing, 22, 4, 0, Math.PI * 2);
    ctx.fill();

    // Head
    ctx.fillStyle = '#fed7aa';
    ctx.beginPath();
    ctx.arc(0, -13 + stepBob, 11, 0, Math.PI * 2);
    ctx.fill();

    // Flowing Lavender Hair
    ctx.fillStyle = '#c4b5fd';
    ctx.beginPath();
    ctx.arc(-2, -15 + stepBob, 11.5, Math.PI * 0.85, Math.PI * 2.15);
    ctx.quadraticCurveTo(-16, -2 + stepBob, -12, 8 + stepBob);
    ctx.closePath();
    ctx.fill();

    // Expressive Eyes (Closed peacefully when Listening!)
    ctx.fillStyle = '#071026';
    if (player.isListening) {
      ctx.strokeStyle = '#071026';
      ctx.lineWidth = 1.8;
      ctx.beginPath();
      ctx.arc(5, -13 + stepBob, 3, 0, Math.PI);
      ctx.stroke();
    } else {
      ctx.beginPath();
      ctx.arc(5, -13 + stepBob, 2.3, 0, Math.PI * 2);
      ctx.fill();
    }

    // Small Glowing Sea-Pearl Hairpin
    ctx.fillStyle = '#fde047';
    ctx.beginPath();
    ctx.arc(4, -22 + stepBob, 3.2, 0, Math.PI * 2);
    ctx.fill();

    ctx.restore();
  }

  /* --------------------------------------------------------------------------
   * 10. MAIN ANIMATION LOOP
   * -------------------------------------------------------------------------- */
  let lastTimestamp = performance.now();

  function gameLoop(now) {
    const dt = Math.min(0.05, (now - lastTimestamp) / 1000);
    lastTimestamp = now;

    update(dt);
    render();

    requestAnimationFrame(gameLoop);
  }

  updateHUD();
  requestAnimationFrame(gameLoop);
})();
</script>
</body>
</html>
