<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>KEY GENERATOR</title>
<link href="https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Rajdhani:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #080b10;
    --bg2: #0c1018;
    --bg3: #111622;
    --border: #1e2d45;
    --accent: #00d4ff;
    --accent2: #7b2fff;
    --accent3: #ff2f6e;
    --green: #00ff88;
    --text: #c8d8e8;
    --muted: #4a6080;
    --glow: 0 0 20px rgba(0,212,255,0.3);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Rajdhani', sans-serif;
    min-height: 100vh;
    overflow-x: hidden;
    position: relative;
  }

  /* Grid background */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image:
      linear-gradient(rgba(0,212,255,0.03) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0,212,255,0.03) 1px, transparent 1px);
    background-size: 40px 40px;
    pointer-events: none;
    z-index: 0;
  }

  /* Scanlines */
  body::after {
    content: '';
    position: fixed;
    inset: 0;
    background: repeating-linear-gradient(
      0deg,
      transparent,
      transparent 2px,
      rgba(0,0,0,0.08) 2px,
      rgba(0,0,0,0.08) 4px
    );
    pointer-events: none;
    z-index: 0;
  }

  .container {
    max-width: 780px;
    margin: 0 auto;
    padding: 60px 24px;
    position: relative;
    z-index: 1;
  }

  /* HEADER */
  .header {
    text-align: center;
    margin-bottom: 60px;
  }

  .header-badge {
    display: inline-block;
    font-family: 'Share Tech Mono', monospace;
    font-size: 11px;
    color: var(--accent);
    letter-spacing: 4px;
    border: 1px solid rgba(0,212,255,0.3);
    padding: 4px 14px;
    margin-bottom: 20px;
    position: relative;
  }

  .header-badge::before,
  .header-badge::after {
    content: '';
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    width: 30px;
    height: 1px;
    background: rgba(0,212,255,0.3);
  }
  .header-badge::before { right: 100%; margin-right: 8px; }
  .header-badge::after  { left:  100%; margin-left:  8px; }

  .header h1 {
    font-size: 52px;
    font-weight: 700;
    letter-spacing: 6px;
    text-transform: uppercase;
    line-height: 1;
    background: linear-gradient(135deg, #fff 0%, var(--accent) 60%, var(--accent2) 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin-bottom: 12px;
  }

  .header p {
    color: var(--muted);
    font-size: 15px;
    letter-spacing: 1px;
    font-weight: 400;
  }

  /* PLAN SELECTOR */
  .section-label {
    font-family: 'Share Tech Mono', monospace;
    font-size: 11px;
    color: var(--muted);
    letter-spacing: 3px;
    text-transform: uppercase;
    margin-bottom: 16px;
  }

  .plans {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 16px;
    margin-bottom: 36px;
  }

  .plan-card {
    background: var(--bg2);
    border: 1px solid var(--border);
    padding: 24px 16px;
    text-align: center;
    cursor: pointer;
    transition: all 0.2s ease;
    position: relative;
    overflow: hidden;
    clip-path: polygon(0 0, calc(100% - 12px) 0, 100% 12px, 100% 100%, 12px 100%, 0 calc(100% - 12px));
  }

  .plan-card::before {
    content: '';
    position: absolute;
    inset: 0;
    opacity: 0;
    transition: opacity 0.2s;
  }

  .plan-card.d1::before { background: linear-gradient(135deg, rgba(0,212,255,0.06), transparent); }
  .plan-card.d3::before { background: linear-gradient(135deg, rgba(123,47,255,0.06), transparent); }
  .plan-card.d7::before { background: linear-gradient(135deg, rgba(0,255,136,0.06), transparent); }

  .plan-card:hover::before,
  .plan-card.active::before { opacity: 1; }

  .plan-card.active.d1 { border-color: var(--accent); box-shadow: 0 0 24px rgba(0,212,255,0.15), inset 0 0 24px rgba(0,212,255,0.03); }
  .plan-card.active.d3 { border-color: var(--accent2); box-shadow: 0 0 24px rgba(123,47,255,0.2), inset 0 0 24px rgba(123,47,255,0.03); }
  .plan-card.active.d7 { border-color: var(--green); box-shadow: 0 0 24px rgba(0,255,136,0.15), inset 0 0 24px rgba(0,255,136,0.03); }

  .plan-card:hover { transform: translateY(-2px); }

  .plan-days {
    font-size: 42px;
    font-weight: 700;
    line-height: 1;
    margin-bottom: 4px;
  }
  .plan-card.d1 .plan-days { color: var(--accent); }
  .plan-card.d3 .plan-days { color: var(--accent2); }
  .plan-card.d7 .plan-days { color: var(--green); }

  .plan-unit {
    font-size: 12px;
    letter-spacing: 3px;
    color: var(--muted);
    text-transform: uppercase;
  }

  .plan-tag {
    display: inline-block;
    font-family: 'Share Tech Mono', monospace;
    font-size: 10px;
    margin-top: 10px;
    padding: 2px 8px;
    border-radius: 2px;
    letter-spacing: 1px;
  }
  .plan-card.d1 .plan-tag { background: rgba(0,212,255,0.1); color: var(--accent); }
  .plan-card.d3 .plan-tag { background: rgba(123,47,255,0.15); color: var(--accent2); }
  .plan-card.d7 .plan-tag { background: rgba(0,255,136,0.1); color: var(--green); }

  .active-indicator {
    position: absolute;
    top: 8px;
    right: 8px;
    width: 8px;
    height: 8px;
    border-radius: 50%;
    opacity: 0;
    transition: opacity 0.2s;
  }
  .plan-card.active.d1 .active-indicator { background: var(--accent); opacity: 1; box-shadow: 0 0 8px var(--accent); }
  .plan-card.active.d3 .active-indicator { background: var(--accent2); opacity: 1; box-shadow: 0 0 8px var(--accent2); }
  .plan-card.active.d7 .active-indicator { background: var(--green); opacity: 1; box-shadow: 0 0 8px var(--green); }

  /* GENERATE BUTTON */
  .gen-wrap {
    margin-bottom: 40px;
  }

  .gen-btn {
    width: 100%;
    padding: 18px;
    background: transparent;
    border: 1px solid var(--accent);
    color: var(--accent);
    font-family: 'Share Tech Mono', monospace;
    font-size: 14px;
    letter-spacing: 4px;
    text-transform: uppercase;
    cursor: pointer;
    transition: all 0.2s ease;
    position: relative;
    overflow: hidden;
    clip-path: polygon(0 0, calc(100% - 16px) 0, 100% 16px, 100% 100%, 16px 100%, 0 calc(100% - 16px));
  }

  .gen-btn::before {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(90deg, transparent, rgba(0,212,255,0.08), transparent);
    transform: translateX(-100%);
    transition: transform 0.4s ease;
  }

  .gen-btn:hover::before { transform: translateX(100%); }
  .gen-btn:hover {
    background: rgba(0,212,255,0.06);
    box-shadow: var(--glow);
  }

  .gen-btn:active { transform: scale(0.99); }

  .gen-btn.d3-active { border-color: var(--accent2); color: var(--accent2); }
  .gen-btn.d3-active:hover { background: rgba(123,47,255,0.06); box-shadow: 0 0 20px rgba(123,47,255,0.3); }

  .gen-btn.d7-active { border-color: var(--green); color: var(--green); }
  .gen-btn.d7-active:hover { background: rgba(0,255,136,0.06); box-shadow: 0 0 20px rgba(0,255,136,0.3); }

  /* RESULT */
  .result-panel {
    background: var(--bg2);
    border: 1px solid var(--border);
    padding: 0;
    overflow: hidden;
    clip-path: polygon(0 0, calc(100% - 20px) 0, 100% 20px, 100% 100%, 20px 100%, 0 calc(100% - 20px));
    display: none;
    animation: fadeSlide 0.4s ease forwards;
  }

  @keyframes fadeSlide {
    from { opacity: 0; transform: translateY(12px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .result-panel.show { display: block; }

  .result-header {
    background: var(--bg3);
    border-bottom: 1px solid var(--border);
    padding: 14px 24px;
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .result-header-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: var(--green);
    box-shadow: 0 0 8px var(--green);
    animation: pulse 2s infinite;
  }

  @keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.4; }
  }

  .result-header-text {
    font-family: 'Share Tech Mono', monospace;
    font-size: 11px;
    color: var(--muted);
    letter-spacing: 3px;
  }

  .result-body {
    padding: 28px 24px;
  }

  /* KEY display */
  .key-display-label {
    font-family: 'Share Tech Mono', monospace;
    font-size: 10px;
    color: var(--muted);
    letter-spacing: 3px;
    margin-bottom: 10px;
  }

  .key-display {
    background: var(--bg);
    border: 1px solid var(--border);
    padding: 16px 20px;
    font-family: 'Share Tech Mono', monospace;
    font-size: 20px;
    letter-spacing: 3px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 28px;
    position: relative;
    overflow: hidden;
  }

  .key-display::before {
    content: '';
    position: absolute;
    left: 0;
    top: 0;
    bottom: 0;
    width: 3px;
  }

  .key-display.d1-key { color: var(--accent); }
  .key-display.d1-key::before { background: var(--accent); box-shadow: 0 0 12px var(--accent); }

  .key-display.d3-key { color: var(--accent2); }
  .key-display.d3-key::before { background: var(--accent2); box-shadow: 0 0 12px var(--accent2); }

  .key-display.d7-key { color: var(--green); }
  .key-display.d7-key::before { background: var(--green); box-shadow: 0 0 12px var(--green); }

  .copy-btn {
    background: transparent;
    border: 1px solid var(--border);
    color: var(--muted);
    font-family: 'Share Tech Mono', monospace;
    font-size: 10px;
    letter-spacing: 2px;
    padding: 6px 12px;
    cursor: pointer;
    transition: all 0.2s;
    white-space: nowrap;
  }

  .copy-btn:hover { border-color: var(--accent); color: var(--accent); }
  .copy-btn.copied { border-color: var(--green); color: var(--green); }

  /* STATUS GRID */
  .status-grid {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 12px;
  }

  .status-item {
    background: var(--bg);
    border: 1px solid var(--border);
    padding: 16px;
    position: relative;
  }

  .status-item-label {
    font-family: 'Share Tech Mono', monospace;
    font-size: 9px;
    color: var(--muted);
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 10px;
    display: flex;
    align-items: center;
    gap: 6px;
  }

  .status-item-label::before {
    content: '';
    display: inline-block;
    width: 4px;
    height: 4px;
    border-radius: 50%;
    background: var(--muted);
  }

  .status-item-value {
    font-size: 18px;
    font-weight: 600;
    letter-spacing: 1px;
  }

  .status-item-sub {
    font-family: 'Share Tech Mono', monospace;
    font-size: 10px;
    color: var(--muted);
    margin-top: 4px;
  }

  .val-red    { color: var(--accent3); }
  .val-green  { color: var(--green); }
  .val-blue   { color: var(--accent); }
  .val-purple { color: var(--accent2); }

  /* HISTORY */
  .history-section {
    margin-top: 40px;
  }

  .history-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 14px;
  }

  .clear-btn {
    background: transparent;
    border: none;
    color: var(--muted);
    font-family: 'Share Tech Mono', monospace;
    font-size: 10px;
    letter-spacing: 2px;
    cursor: pointer;
    transition: color 0.2s;
  }
  .clear-btn:hover { color: var(--accent3); }

  .history-list {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  .history-item {
    background: var(--bg2);
    border: 1px solid var(--border);
    padding: 12px 16px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    animation: fadeSlide 0.3s ease;
  }

  .history-key {
    font-family: 'Share Tech Mono', monospace;
    font-size: 13px;
  }
  .history-key.d1 { color: var(--accent); }
  .history-key.d3 { color: var(--accent2); }
  .history-key.d7 { color: var(--green); }

  .history-meta {
    display: flex;
    align-items: center;
    gap: 16px;
  }

  .history-plan {
    font-family: 'Share Tech Mono', monospace;
    font-size: 10px;
    color: var(--muted);
    letter-spacing: 1px;
  }

  .history-time {
    font-family: 'Share Tech Mono', monospace;
    font-size: 10px;
    color: var(--muted);
  }

  .history-copy {
    background: transparent;
    border: 1px solid var(--border);
    color: var(--muted);
    font-family: 'Share Tech Mono', monospace;
    font-size: 9px;
    letter-spacing: 1px;
    padding: 4px 8px;
    cursor: pointer;
    transition: all 0.2s;
  }
  .history-copy:hover { border-color: var(--accent); color: var(--accent); }

  .empty-history {
    text-align: center;
    padding: 30px;
    color: var(--muted);
    font-family: 'Share Tech Mono', monospace;
    font-size: 11px;
    letter-spacing: 2px;
    border: 1px dashed var(--border);
  }

  /* FOOTER */
  .footer {
    text-align: center;
    margin-top: 60px;
    padding-top: 24px;
    border-top: 1px solid var(--border);
    font-family: 'Share Tech Mono', monospace;
    font-size: 11px;
    color: var(--muted);
    letter-spacing: 2px;
  }

  /* TYPING ANIMATION */
  @keyframes typing {
    from { width: 0; }
    to   { width: 100%; }
  }

  .typing-key {
    overflow: hidden;
    white-space: nowrap;
    animation: typing 0.4s steps(20) forwards;
  }
</style>
</head>
<body>

<div class="container">

  <!-- HEADER -->
  <div class="header">
    <div class="header-badge">SYSTEM v1.0</div>
    <h1>Key Generator</h1>
    <p>Selecione o plano e gere sua chave de acesso segura</p>
  </div>

  <!-- PLAN SELECTOR -->
  <div class="section-label">// selecione o plano</div>
  <div class="plans">
    <div class="plan-card d1 active" onclick="selectPlan('d1', this)">
      <div class="active-indicator"></div>
      <div class="plan-days">1</div>
      <div class="plan-unit">DIA</div>
      <div class="plan-tag">D1-XXXXXX</div>
    </div>
    <div class="plan-card d3" onclick="selectPlan('d3', this)">
      <div class="active-indicator"></div>
      <div class="plan-days">3</div>
      <div class="plan-unit">DIAS</div>
      <div class="plan-tag">D3-XXXXXX</div>
    </div>
    <div class="plan-card d7" onclick="selectPlan('d7', this)">
      <div class="active-indicator"></div>
      <div class="plan-days">7</div>
      <div class="plan-unit">DIAS</div>
      <div class="plan-tag">D7-XXXXXX</div>
    </div>
  </div>

  <!-- GENERATE -->
  <div class="gen-wrap">
    <button class="gen-btn" id="genBtn" onclick="generateKey()">
      GERAR KEY
    </button>
  </div>

  <!-- RESULT -->
  <div class="result-panel" id="resultPanel">
    <div class="result-header">
      <div class="result-header-dot"></div>
      <div class="result-header-text">KEY GERADA COM SUCESSO</div>
    </div>
    <div class="result-body">
      <div class="key-display-label">// chave de acesso</div>
      <div class="key-display" id="keyDisplay">
        <span class="typing-key" id="keyText"></span>
        <button class="copy-btn" id="copyBtn" onclick="copyKey()">COPIAR</button>
      </div>

      <div class="status-grid">
        <div class="status-item">
          <div class="status-item-label">Vinculada</div>
          <div class="status-item-value val-red" id="statusVinculada">Nao</div>
          <div class="status-item-sub" id="subVinculada">Aguardando uso</div>
        </div>
        <div class="status-item">
          <div class="status-item-label">Duracao</div>
          <div class="status-item-value" id="statusTempo">—</div>
          <div class="status-item-sub" id="subTempo">—</div>
        </div>
        <div class="status-item">
          <div class="status-item-label">Tipo</div>
          <div class="status-item-value" id="statusTipo">—</div>
          <div class="status-item-sub" id="subTipo">—</div>
        </div>
      </div>
    </div>
  </div>

  <!-- HISTORY -->
  <div class="history-section">
    <div class="history-header">
      <div class="section-label" style="margin:0">// keys geradas</div>
      <button class="clear-btn" onclick="clearHistory()">LIMPAR</button>
    </div>
    <div class="history-list" id="historyList">
      <div class="empty-history" id="emptyMsg">NENHUMA KEY GERADA AINDA</div>
    </div>
  </div>

  <div class="footer">KEY SYSTEM &nbsp;|&nbsp; vazaram o script vai si fude kkk</div>

</div>

<script>
  let selectedPlan = 'd1';
  let history = [];
  let currentKey = '';

  const keyPools = {
    d1: [
      "D1-AA11BB22CC","D1-CC33DD44EE","D1-EE55FF66GG","D1-GG77HH88II",
      "D1-II99JJ00KK","D1-KK11LL22MM","D1-MM33NN44OO","D1-OO55PP66QQ",
      "D1-QQ77RR88SS","D1-SS99TT00UU","D1-UU11VV22WW","D1-WW33XX44YY",
      "D1-YY55ZZ66AB","D1-AB77CD88EF","D1-EF99GH00IJ","D1-IJ11KL22MN",
      "D1-MN33OP44QR"
    ],
    d3: [
      "D3-BA11CB22DC","D3-DC33ED44FE","D3-FE55GF66HG","D3-HG77IH88JI",
      "D3-JI99KJ00LK","D3-LK11ML22NM","D3-NM33ON44PO","D3-PO55QP66RQ",
      "D3-RQ77SR88TS","D3-TS99UT00VU","D3-VU11WV22XW","D3-XW33YX44ZY",
      "D3-ZY55AZ66BA","D3-BA77CB88DC","D3-DC99ED00FE","D3-FE11GF22HG",
      "D3-HG33IH44JI"
    ],
    d7: [
      "D7-ZA11YB22XC","D7-XC33WD44VE","D7-VE55UF66TG","D7-TG77SH88RI",
      "D7-RI99QJ00PK","D7-PK11OL22NM","D7-NM33MN44LO","D7-LO55KP66JQ",
      "D7-JQ77IR88HS","D7-HS99GT00FU","D7-FU11EV22DW","D7-DW33CX44BY",
      "D7-BY55AZ66ZA","D7-ZA77YB88XC","D7-XC99WD00VE","D7-VE11UF22TG"
    ]
  };

  const planInfo = {
    d1: { label: '1 Dia',   days: 1, color: 'val-blue',   tipo: 'BASICO',   prefix: 'D1-' },
    d3: { label: '3 Dias',  days: 3, color: 'val-purple', tipo: 'AVANCADO', prefix: 'D3-' },
    d7: { label: '7 Dias',  days: 7, color: 'val-green',  tipo: 'PREMIUM',  prefix: 'D7-' },
  };

  function selectPlan(plan, el) {
    selectedPlan = plan;
    document.querySelectorAll('.plan-card').forEach(c => c.classList.remove('active'));
    el.classList.add('active');

    const btn = document.getElementById('genBtn');
    btn.className = 'gen-btn';
    if (plan === 'd3') btn.classList.add('d3-active');
    if (plan === 'd7') btn.classList.add('d7-active');
  }

  function generateKey() {
    const pool = keyPools[selectedPlan];
    const info = planInfo[selectedPlan];
    const key  = pool[Math.floor(Math.random() * pool.length)];
    currentKey = key;

    const panel     = document.getElementById('resultPanel');
    const keyText   = document.getElementById('keyText');
    const keyDisplay = document.getElementById('keyDisplay');

    // Reset
    panel.classList.remove('show');
    void panel.offsetWidth;

    // Update key display
    keyText.textContent = key;
    keyDisplay.className = 'key-display ' + selectedPlan + '-key';
    keyText.className = 'typing-key';

    // Trigger reflow for animation
    void keyText.offsetWidth;
    keyText.style.animation = 'none';
    setTimeout(() => { keyText.style.animation = ''; }, 10);

    // Status
    document.getElementById('statusVinculada').textContent = 'Nao';
    document.getElementById('statusVinculada').className = 'status-item-value val-red';
    document.getElementById('subVinculada').textContent = 'Aguardando uso';

    const tempoEl = document.getElementById('statusTempo');
    tempoEl.textContent = info.label;
    tempoEl.className = 'status-item-value ' + info.color;
    document.getElementById('subTempo').textContent = info.days + (info.days === 1 ? ' dia de acesso' : ' dias de acesso');

    const tipoEl = document.getElementById('statusTipo');
    tipoEl.textContent = info.tipo;
    tipoEl.className = 'status-item-value ' + info.color;
    document.getElementById('subTipo').textContent = 'Plano ' + info.label;

    // Copy btn reset
    const copyBtn = document.getElementById('copyBtn');
    copyBtn.textContent = 'COPIAR';
    copyBtn.className = 'copy-btn';

    panel.classList.add('show');

    // Add to history
    addToHistory(key, info, selectedPlan);
  }

  function copyKey() {
    navigator.clipboard.writeText(currentKey).then(() => {
      const btn = document.getElementById('copyBtn');
      btn.textContent = 'COPIADO';
      btn.classList.add('copied');
      setTimeout(() => {
        btn.textContent = 'COPIAR';
        btn.classList.remove('copied');
      }, 2000);
    });
  }

  function addToHistory(key, info, plan) {
    const now = new Date();
    const time = now.toLocaleTimeString('pt-BR', { hour: '2-digit', minute: '2-digit' });

    history.unshift({ key, info, plan, time });
    if (history.length > 10) history.pop();

    renderHistory();
  }

  function renderHistory() {
    const list = document.getElementById('historyList');
    const empty = document.getElementById('emptyMsg');

    if (history.length === 0) {
      list.innerHTML = '<div class="empty-history" id="emptyMsg">NENHUMA KEY GERADA AINDA</div>';
      return;
    }

    list.innerHTML = history.map((item, i) => `
      <div class="history-item">
        <span class="history-key ${item.plan}">${item.key}</span>
        <div class="history-meta">
          <span class="history-plan">${item.info.label.toUpperCase()}</span>
          <span class="history-time">${item.time}</span>
          <button class="history-copy" onclick="copyHistoryKey('${item.key}', this)">COPIAR</button>
        </div>
      </div>
    `).join('');
  }

  function copyHistoryKey(key, btn) {
    navigator.clipboard.writeText(key).then(() => {
      btn.textContent = 'OK';
      setTimeout(() => { btn.textContent = 'COPIAR'; }, 1500);
    });
  }

  function clearHistory() {
    history = [];
    renderHistory();
  }
</script>
</body>
</html>
