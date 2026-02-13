<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Tic Tac Toe Pro</title>

<meta name="google-adsense-account" content="ca-app-pub-6851464163673391~5718396654">
<meta name="admob-app-id" content="ca-app-pub-6851464163673391~5718396654">
<meta name="theme-color" content="#764ba2">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">

<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-app-pub-6851464163673391" crossorigin="anonymous"></script>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    -webkit-tap-highlight-color: transparent;
    touch-action: manipulation;
}

:root {
    --primary: #667eea;
    --secondary: #764ba2;
    --success: #4ade80;
    --glass: rgba(255, 255, 255, 0.15);
    --bg-gradient: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    --ad-height: 60px;
}

[data-theme="dark"] {
    --primary: #818cf8;
    --secondary: #a78bfa;
    --glass: rgba(30, 41, 59, 0.6);
    --bg-gradient: linear-gradient(135deg, #1e1b4b 0%, #312e81 50%, #1e293b 100%);
}

[data-theme="light"] {
    --primary: #667eea;
    --secondary: #764ba2;
    --glass: rgba(255, 255, 255, 0.2);
    --bg-gradient: linear-gradient(135deg, #c084fc 0%, #818cf8 50%, #60a5fa 100%);
}

body {
    margin: 0;
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif;
    background: var(--bg-gradient);
    background-size: 400% 400%;
    animation: gradientShift 15s ease infinite;
    color: white;
    overflow: hidden;
    height: 100vh;
    height: 100dvh;
    user-select: none;
}

@keyframes gradientShift {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
}

/* Screens */
.screen {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    display: none;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    padding: 20px;
    padding-bottom: calc(20px + var(--ad-height));
}

.screen.active {
    display: flex;
}

/* Splash */
#splash {
    z-index: 1000;
    background: var(--bg-gradient);
}

#splash h1 {
    font-size: 36px;
    font-weight: 800;
    text-align: center;
    animation: slideUp 0.5s ease;
    text-shadow: 0 4px 10px rgba(0,0,0,0.2);
}

.loader {
    width: 50px;
    height: 50px;
    border: 5px solid rgba(255, 255, 255, 0.3);
    border-top: 5px solid white;
    border-radius: 50%;
    animation: spin 1s linear infinite;
    margin-top: 25px;
}

@keyframes spin {
    to { transform: rotate(360deg); }
}

@keyframes slideUp {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
}

/* Menu */
#menu h2 {
    font-size: 32px;
    margin-bottom: 10px;
    text-align: center;
    font-weight: 800;
}

#menu p {
    opacity: 0.9;
    margin-bottom: 30px;
    font-size: 16px;
}

.menu-btn {
    padding: 18px 50px;
    border: none;
    border-radius: 30px;
    font-size: 18px;
    font-weight: 700;
    background: white;
    color: var(--secondary);
    margin: 10px 0;
    cursor: pointer;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
    transition: all 0.2s;
    min-width: 220px;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
}

.menu-btn:active {
    transform: scale(0.95);
}

.difficulty-select {
    margin: 20px 0;
    display: none;
    animation: slideDown 0.3s ease;
}

.difficulty-select.active {
    display: block;
}

@keyframes slideDown {
    from { opacity: 0; transform: translateY(-10px); }
    to { opacity: 1; transform: translateY(0); }
}

.difficulty-label {
    text-align: center;
    margin-bottom: 10px;
    font-size: 14px;
    opacity: 0.9;
}

.difficulty-options {
    display: flex;
    gap: 10px;
    justify-content: center;
}

.diff-btn {
    padding: 10px 20px;
    border: 2px solid rgba(255,255,255,0.3);
    background: var(--glass);
    color: white;
    border-radius: 20px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s;
}

.diff-btn.active {
    background: white;
    color: var(--secondary);
    border-color: white;
}

.footer-links {
    position: absolute;
    bottom: calc(20px + var(--ad-height));
    left: 0;
    width: 100%;
    display: flex;
    justify-content: center;
    gap: 20px;
    padding: 10px;
}

.footer-links a {
    color: rgba(255,255,255,0.7);
    font-size: 12px;
    text-decoration: none;
}

/* Game */
#game {
    justify-content: flex-start;
    padding-top: 50px;
    padding-bottom: calc(80px + var(--ad-height));
}

.game-header {
    width: 100%;
    max-width: 380px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 10px;
    position: relative;
}

#game h2 {
    font-size: 22px;
    font-weight: 700;
    position: absolute;
    left: 50%;
    transform: translateX(-50%);
}

.top-btn {
    width: 44px;
    height: 44px;
    border-radius: 14px;
    background: var(--glass);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255,255,255,0.2);
    color: white;
    font-size: 20px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    box-shadow: 0 4px 15px rgba(0,0,0,0.1);
    transition: all 0.2s;
    z-index: 10;
}

.top-btn:active {
    transform: scale(0.9);
}

.settings-btn { margin-right: auto; }
.theme-btn { margin-left: auto; }

.streak-counter {
    position: absolute;
    top: -35px;
    left: 50%;
    transform: translateX(-50%);
    background: linear-gradient(135deg, #fbbf24 0%, #f59e0b 100%);
    color: #1f2937;
    padding: 6px 16px;
    border-radius: 20px;
    font-weight: 800;
    font-size: 13px;
    display: none;
    align-items: center;
    gap: 6px;
    box-shadow: 0 4px 15px rgba(251, 191, 36, 0.4);
    animation: streakPulse 2s infinite;
    white-space: nowrap;
}

.streak-counter.active {
    display: flex;
}

@keyframes streakPulse {
    0%, 100% { transform: translateX(-50%) scale(1); }
    50% { transform: translateX(-50%) scale(1.05); }
}

.ad-container {
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    height: var(--ad-height);
    background: rgba(0,0,0,0.3);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 50;
    backdrop-filter: blur(5px);
    border-top: 1px solid rgba(255,255,255,0.1);
}

.ad-placeholder {
    color: rgba(255,255,255,0.6);
    font-size: 12px;
    font-weight: 600;
    display: flex;
    align-items: center;
    gap: 8px;
}

/* Settings Panel */
.settings-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0,0,0,0.5);
    backdrop-filter: blur(5px);
    z-index: 100;
    opacity: 0;
    visibility: hidden;
    transition: all 0.3s;
}

.settings-overlay.active {
    opacity: 1;
    visibility: visible;
}

.settings-panel {
    position: fixed;
    top: 0;
    left: -100%;
    width: 85%;
    max-width: 340px;
    height: 100%;
    background: white;
    z-index: 101;
    transition: left 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    display: flex;
    flex-direction: column;
    box-shadow: 10px 0 40px rgba(0,0,0,0.3);
    color: #333;
}

[data-theme="dark"] .settings-panel {
    background: #1e293b;
    color: white;
}

.settings-panel.active {
    left: 0;
}

.settings-header {
    padding: 60px 20px 20px;
    background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
    color: white;
    position: relative;
}

.settings-title {
    font-size: 24px;
    font-weight: 800;
    margin-bottom: 5px;
}

.close-settings {
    position: absolute;
    top: 15px;
    right: 15px;
    width: 36px;
    height: 36px;
    border-radius: 50%;
    background: rgba(255,255,255,0.2);
    border: none;
    color: white;
    font-size: 20px;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
}

.settings-content {
    flex: 1;
    overflow-y: auto;
    padding: 20px;
}

.settings-section {
    margin-bottom: 25px;
}

.settings-section-title {
    font-size: 12px;
    font-weight: 700;
    color: #999;
    text-transform: uppercase;
    letter-spacing: 1px;
    margin-bottom: 12px;
}

.setting-item {
    background: #f8f9fa;
    border-radius: 16px;
    padding: 16px;
    margin-bottom: 12px;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

[data-theme="dark"] .setting-item {
    background: #334155;
}

.setting-info {
    flex: 1;
}

.setting-label {
    font-weight: 700;
    font-size: 15px;
    display: flex;
    align-items: center;
    gap: 8px;
    margin-bottom: 4px;
}

.setting-desc {
    font-size: 12px;
    color: #888;
}

.toggle {
    width: 50px;
    height: 30px;
    background: #ddd;
    border-radius: 30px;
    position: relative;
    cursor: pointer;
    transition: background 0.3s;
    flex-shrink: 0;
}

.toggle.active {
    background: var(--primary);
}

.toggle-knob {
    position: absolute;
    top: 3px;
    left: 3px;
    width: 24px;
    height: 24px;
    background: white;
    border-radius: 50%;
    transition: transform 0.3s;
    box-shadow: 0 2px 8px rgba(0,0,0,0.2);
}

.toggle.active .toggle-knob {
    transform: translateX(20px);
}

.volume-control {
    margin-top: 12px;
    padding: 0 5px;
}

.volume-slider {
    width: 100%;
    height: 6px;
    border-radius: 3px;
    background: #ddd;
    outline: none;
    -webkit-appearance: none;
}

.volume-slider::-webkit-slider-thumb {
    -webkit-appearance: none;
    width: 18px;
    height: 18px;
    border-radius: 50%;
    background: var(--primary);
    cursor: pointer;
}

.volume-value {
    text-align: center;
    font-size: 13px;
    color: #666;
    margin-top: 8px;
}

.current-difficulty {
    background: var(--primary);
    color: white;
    padding: 4px 12px;
    border-radius: 12px;
    font-size: 12px;
    font-weight: 700;
}

.settings-actions {
    padding: 20px;
    border-top: 1px solid #eee;
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.settings-btn-action {
    padding: 14px;
    border: none;
    border-radius: 12px;
    font-weight: 700;
    font-size: 15px;
    cursor: pointer;
    transition: all 0.2s;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
}

.settings-btn-action.primary {
    background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
    color: white;
}

.settings-btn-action.secondary {
    background: #f0f0f0;
    color: #333;
}

.settings-btn-action.danger {
    background: #fee2e2;
    color: #dc2626;
}

/* Score Board */
.score-board {
    display: flex;
    gap: 8px;
    margin-bottom: 12px;
    width: 100%;
    max-width: 380px;
}

.score-box {
    flex: 1;
    background: var(--glass);
    backdrop-filter: blur(10px);
    border-radius: 16px;
    padding: 12px 6px;
    text-align: center;
    border: 1px solid rgba(255,255,255,0.2);
}

.score-label {
    font-size: 9px;
    opacity: 0.8;
    margin-bottom: 4px;
    font-weight: 600;
    text-transform: uppercase;
}

.score-value {
    font-size: 22px;
    font-weight: 800;
}

.score-x { color: #60a5fa; }
.score-o { color: #f472b6; }

/* Turn Indicator */
.turn-indicator {
    background: var(--glass);
    backdrop-filter: blur(10px);
    padding: 8px 20px;
    border-radius: 50px;
    margin-bottom: 12px;
    display: flex;
    align-items: center;
    gap: 8px;
    border: 1px solid rgba(255,255,255,0.2);
}

.turn-text {
    font-weight: 600;
    font-size: 14px;
}

.turn-player {
    width: 28px;
    height: 28px;
    background: white;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 800;
    font-size: 14px;
}

.turn-player.x { color: var(--primary); }
.turn-player.o { color: var(--secondary); }

/* Board */
.board {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
    width: 100%;
    max-width: 340px;
    aspect-ratio: 1;
    background: var(--glass);
    padding: 12px;
    border-radius: 24px;
    backdrop-filter: blur(20px);
    border: 1px solid rgba(255,255,255,0.2);
}

.cell {
    background: rgba(255, 255, 255, 0.95);
    color: var(--secondary);
    font-size: 36px;
    font-weight: 800;
    display: flex;
    justify-content: center;
    align-items: center;
    border-radius: 16px;
    cursor: pointer;
    transition: all 0.2s;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
    border: none;
}

.cell:active:not(.taken) {
    transform: scale(0.92);
}

.cell.taken {
    cursor: default;
}

.cell.x {
    color: var(--primary);
    animation: popIn 0.4s;
}

.cell.o {
    color: var(--secondary);
    animation: popIn 0.4s;
}

@keyframes popIn {
    0% { transform: scale(0); opacity: 0; }
    100% { transform: scale(1); opacity: 1; }
}

.cell.winner {
    background: linear-gradient(135deg, var(--success) 0%, #22c55e 100%);
    color: white;
    animation: winnerPulse 1s infinite;
}

@keyframes winnerPulse {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.05); }
}

.status {
    margin-top: 15px;
    font-size: 16px;
    font-weight: 700;
    text-align: center;
}

/* Celebration */
.celebration-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    z-index: 2000;
    display: none;
}

.celebration-overlay.active {
    display: block;
}

.big-win-text {
    position: absolute;
    top: 40%;
    left: 50%;
    transform: translate(-50%, -50%);
    font-size: 60px;
    font-weight: 900;
    text-shadow: 0 0 50px rgba(255,255,255,0.8);
    animation: bigWinPop 1s;
    z-index: 2001;
}

@keyframes bigWinPop {
    0% { transform: translate(-50%, -50%) scale(0); }
    50% { transform: translate(-50%, -50%) scale(1.2); }
    100% { transform: translate(-50%, -50%) scale(1); }
}

/* Winner Popup */
.winner-popup {
    position: fixed;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%) scale(0);
    background: white;
    color: #333;
    padding: 30px;
    border-radius: 30px;
    text-align: center;
    z-index: 1000;
    box-shadow: 0 25px 50px rgba(0,0,0,0.3);
    transition: transform 0.4s;
    min-width: 260px;
    max-width: 85%;
}

.winner-popup.show {
    transform: translate(-50%, -50%) scale(1);
}

.winner-popup .icon {
    font-size: 50px;
    margin-bottom: 12px;
}

.winner-popup h3 {
    font-size: 24px;
    margin-bottom: 8px;
    color: var(--secondary);
}

.popup-btn {
    width: 100%;
    padding: 14px;
    background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
    color: white;
    border: none;
    border-radius: 16px;
    font-weight: 700;
    font-size: 16px;
    cursor: pointer;
}

.overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0,0,0,0.6);
    z-index: 999;
    opacity: 0;
    visibility: hidden;
    transition: all 0.3s;
}

.overlay.show {
    opacity: 1;
    visibility: visible;
}

/* Confetti */
.confetti {
    position: fixed;
    width: 12px;
    height: 12px;
    pointer-events: none;
    z-index: 998;
    animation: confetti-fall 3s linear forwards;
}

@keyframes confetti-fall {
    to { transform: translateY(100vh) rotate(1000deg); opacity: 0; }
}

/* Policy Screens */
.policy-screen {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: white;
    z-index: 200;
    display: none;
    flex-direction: column;
    color: #333;
}

.policy-screen.active {
    display: flex;
}

.policy-header {
    padding: 20px;
    background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
    color: white;
    display: flex;
    align-items: center;
    gap: 15px;
}

.policy-content {
    flex: 1;
    overflow-y: auto;
    padding: 20px;
    line-height: 1.6;
}

.policy-content h3 {
    color: var(--primary);
    margin: 20px 0 10px;
}

/* Cookie Consent */
.cookie-consent {
    position: fixed;
    bottom: 70px;
    left: 20px;
    right: 20px;
    background: white;
    color: #333;
    padding: 20px;
    border-radius: 20px;
    box-shadow: 0 10px 40px rgba(0,0,0,0.3);
    z-index: 150;
    display: none;
}

.cookie-consent.show {
    display: block;
}

.cookie-buttons {
    display: flex;
    gap: 10px;
    margin-top: 15px;
}

.cookie-btn {
    flex: 1;
    padding: 12px;
    border: none;
    border-radius: 12px;
    font-weight: 700;
    cursor: pointer;
}

.cookie-btn.accept {
    background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
    color: white;
}

.cookie-btn.decline {
    background: #f0f0f0;
    color: #666;
}

/* Responsive */
@media (max-height: 700px) {
    #game { padding-top: 40px; }
    .board { max-width: 300px; }
    .cell { font-size: 28px; }
    .big-win-text { font-size: 48px; }
}
</style>
</head>
<body>

<!-- Splash Screen -->
<div id="splash" class="screen active">
    <h1>✕ Tic Tac Toe ○</h1>
    <div class="loader"></div>
    <p style="margin-top: 20px; font-size: 14px; opacity: 0.8;">Loading...</p>
</div>

<!-- Menu Screen -->
<div id="menu" class="screen">
    <h2>Choose Mode</h2>
    <p>Select your game mode</p>
    
    <button class="menu-btn" onclick="selectMode('pvp')">
        <span>👥</span> 2 Players
    </button>
    <button class="menu-btn" onclick="selectMode('ai')">
        <span>🤖</span> vs Computer
    </button>
    
    <div class="difficulty-select" id="difficultySelect">
        <div class="difficulty-label">Select Difficulty</div>
        <div class="difficulty-options">
            <button class="diff-btn" onclick="setDifficulty('easy')">😊 Easy</button>
            <button class="diff-btn active" onclick="setDifficulty('medium')">😐 Medium</button>
            <button class="diff-btn" onclick="setDifficulty('hard')">😈 Hard</button>
        </div>
    </div>
    
    <button class="menu-btn" id="startBtn" onclick="startGame()" style="margin-top: 20px; display: none;">
        <span>▶</span> Start Game
    </button>
    
    <div class="footer-links">
        <a onclick="showPolicy('privacy')">Privacy Policy</a>
        <a onclick="showPolicy('terms')">Terms</a>
        <a onclick="showPolicy('cookies')">Cookies</a>
    </div>
    
    <div class="ad-container">
        <div class="ad-placeholder"><span>📢</span> Advertisement</div>
        <ins class="adsbygoogle" style="display:block; width:100%; height:60px;" data-ad-client="ca-app-pub-6851464163673391" data-ad-slot="6824536710" data-ad-format="banner"></ins>
    </div>
</div>

<!-- Game Screen -->
<div id="game" class="screen">
    <div class="streak-counter" id="streakCounter">
        <span>🔥</span> Streak: <span id="streakValue">0</span>
    </div>
    
    <button class="top-btn settings-btn" onclick="openSettings()">⚙️</button>
    <button class="top-btn theme-btn" onclick="toggleTheme()">🌓</button>
    
    <div class="game-header">
        <h2>Tic Tac Toe</h2>
    </div>

    <div class="score-board">
        <div class="score-box">
            <div class="score-label">Player X</div>
            <div class="score-value score-x" id="scoreX">0</div>
        </div>
        <div class="score-box">
            <div class="score-label">Draws</div>
            <div class="score-value" id="scoreDraw">0</div>
        </div>
        <div class="score-box">
            <div class="score-label" id="scoreLabelO">Player O</div>
            <div class="score-value score-o" id="scoreO">0</div>
        </div>
    </div>

    <div class="turn-indicator">
        <span class="turn-text">Turn</span>
        <div class="turn-player x" id="currentPlayer">✕</div>
    </div>

    <div class="board" id="board"></div>
    <div class="status" id="status">Player X Turn</div>
    
    <div class="ad-container">
        <div class="ad-placeholder"><span>📢</span> Advertisement</div>
        <ins class="adsbygoogle" style="display:block; width:100%; height:60px;" data-ad-client="ca-app-pub-6851464163673391" data-ad-slot="6824536710" data-ad-format="banner"></ins>
    </div>
</div>

<!-- Settings Panel -->
<div class="settings-overlay" id="settingsOverlay" onclick="closeSettings()"></div>
<div class="settings-panel" id="settingsPanel">
    <div class="settings-header">
        <button class="close-settings" onclick="closeSettings()">✕</button>
        <div class="settings-title">⚙️ Settings</div>
    </div>
    
    <div class="settings-content">
        <div class="settings-section">
            <div class="settings-section-title">Audio</div>
            
            <div class="setting-item">
                <div class="setting-info">
                    <div class="setting-label">🔊 Sound Effects</div>
                </div>
                <div class="toggle active" id="soundToggle" onclick="toggleSound()">
                    <div class="toggle-knob"></div>
                </div>
            </div>
            
            <div class="volume-control" id="volumeControl">
                <input type="range" class="volume-slider" id="volumeSlider" min="0" max="100" value="70" oninput="updateVolume(this.value)">
                <div class="volume-value">Volume: <span id="volumeValue">70</span>%</div>
            </div>
        </div>

        <div class="settings-section">
            <div class="settings-section-title">Game</div>
            <div class="setting-item">
                <div class="setting-info">
                    <div class="setting-label">🎯 Difficulty</div>
                </div>
                <div class="current-difficulty" id="difficultyDisplay">MEDIUM</div>
            </div>
        </div>
    </div>

    <div class="settings-actions">
        <button class="settings-btn-action primary" onclick="resetGame(); closeSettings();">🔄 New Game</button>
        <button class="settings-btn-action secondary" onclick="resetScores(); closeSettings();">🗑️ Reset Scores</button>
        <button class="settings-btn-action danger" onclick="backToMenu(); closeSettings();">🏠 Exit to Menu</button>
    </div>
</div>

<!-- Policy Screens -->
<div class="policy-screen" id="privacyPolicy">
    <div class="policy-header">
        <button class="back-btn" onclick="hidePolicy()">←</button>
        <h2>Privacy Policy</h2>
    </div>
    <div class="policy-content">
        <h3>Information We Collect</h3>
        <p>We save game scores and settings locally on your device only.</p>
        <h3>Advertising</h3>
        <p>We use Google AdMob to display ads. AdMob may collect device info and IP address.</p>
    </div>
</div>

<div class="policy-screen" id="termsPolicy">
    <div class="policy-header">
        <button class="back-btn" onclick="hidePolicy()">←</button>
        <h2>Terms of Use</h2>
    </div>
    <div class="policy-content">
        <p>By using this game, you agree to play fairly and not exploit bugs.</p>
    </div>
</div>

<div class="policy-screen" id="cookiesPolicy">
    <div class="policy-header">
        <button class="back-btn" onclick="hidePolicy()">←</button>
        <h2>Cookie Policy</h2>
    </div>
    <div class="policy-content">
        <p>We use cookies for game functionality and advertising.</p>
    </div>
</div>

<!-- Cookie Consent -->
<div class="cookie-consent" id="cookieConsent">
    <h4>🍪 Cookie Consent</h4>
    <p>We use cookies to enhance your experience and show ads.</p>
    <div class="cookie-buttons">
        <button class="cookie-btn accept" onclick="acceptCookies()">Accept</button>
        <button class="cookie-btn decline" onclick="declineCookies()">Decline</button>
    </div>
</div>

<!-- Winner Popup -->
<div class="overlay" id="overlay"></div>
<div class="winner-popup" id="winnerPopup">
    <div class="icon" id="winIcon">🏆</div>
    <h3 id="winTitle">Player X Wins!</h3>
    <p id="winMessage">Congratulations!</p>
    <button class="popup-btn" onclick="playAgain()">▶ Play Again</button>
    <div class="next-game-text">Auto-starting in <span id="countdown">3</span>s...</div>
</div>

<!-- Celebration Overlay -->
<div class="celebration-overlay" id="celebrationOverlay">
    <div class="big-win-text" id="bigWinText">🏆 WIN! 🏆</div>
</div>

<script>
// ===== FIXED GAME CODE =====

// Audio
const AudioContext = window.AudioContext || window.webkitAudioContext;
let audioCtx = null;

// Game State
let currentPlayer = 'X';
let gameActive = true;
let gameState = ['', '', '', '', '', '', '', '', ''];
let gameMode = 'pvp';
let difficulty = 'medium';
let scores = { X: 0, O: 0, draw: 0 };
let streak = { player: null, count: 0 };
let cells = [];
let selectedMode = null;
let autoResetTimer = null;
let countdownInterval = null;

// Settings
let settings = {
    sound: true,
    volume: 0.7,
    darkMode: false,
    cookiesAccepted: false
};

const winConditions = [
    [0, 1, 2], [3, 4, 5], [6, 7, 8],
    [0, 3, 6], [1, 4, 7], [2, 5, 8],
    [0, 4, 8], [2, 4, 6]
];

// ===== INITIALIZATION - FIXED =====
window.onload = function() {
    console.log("Game loading...");
    loadState();
    
    // Force show menu after 2 seconds
    setTimeout(function() {
        console.log("Switching to menu...");
        document.getElementById('splash').classList.remove('active');
        document.getElementById('menu').classList.add('active');
    }, 2000);
};

// ===== SCREEN NAVIGATION - FIXED =====
function showScreen(screenName) {
    // Hide all screens
    document.querySelectorAll('.screen').forEach(function(screen) {
        screen.classList.remove('active');
    });
    
    // Show target screen
    const target = document.getElementById(screenName);
    if (target) {
        target.classList.add('active');
        console.log("Showing screen: " + screenName);
    }
    
    // Refresh ads
    if (window.adsbygoogle) {
        try {
            (adsbygoogle = window.adsbygoogle || []).push({});
        } catch (e) {}
    }
}

// ===== LOAD/SAVE STATE =====
function loadState() {
    try {
        const saved = localStorage.getItem('ticTacToeState');
        if (saved) {
            const data = JSON.parse(saved);
            scores = data.scores || { X: 0, O: 0, draw: 0 };
            streak = data.streak || { player: null, count: 0 };
            settings = { ...settings, ...data.settings };
            difficulty = data.difficulty || 'medium';
            
            // Apply theme
            if (settings.darkMode) {
                document.documentElement.setAttribute('data-theme', 'dark');
            }
            
            // Update UI
            document.getElementById('volumeSlider').value = Math.round(settings.volume * 100);
            document.getElementById('volumeValue').textContent = Math.round(settings.volume * 100);
            updateDifficultyDisplay();
        }
    } catch (e) {
        console.log("No saved state");
    }
}

function saveState() {
    const data = {
        scores: scores,
        streak: streak,
        settings: settings,
        difficulty: difficulty
    };
    localStorage.setItem('ticTacToeState', JSON.stringify(data));
}

// ===== MENU FUNCTIONS =====
function selectMode(mode) {
    selectedMode = mode;
    playSound('click');
    
    // Visual feedback
    document.querySelectorAll('.menu-btn').forEach(function(btn, i) {
        if (i < 2) btn.style.opacity = '0.6';
    });
    event.target.style.opacity = '1';
    
    // Show/hide difficulty
    const diffSelect = document.getElementById('difficultySelect');
    if (mode === 'ai') {
        diffSelect.classList.add('active');
    } else {
        diffSelect.classList.remove('active');
    }
    
    // Show start button
    document.getElementById('startBtn').style.display = 'flex';
}

function setDifficulty(level) {
    difficulty = level;
    playSound('click');
    
    // Update UI
    document.querySelectorAll('.diff-btn').forEach(function(btn) {
        btn.classList.remove('active');
    });
    event.target.classList.add('active');
    
    saveState();
}

function startGame() {
    if (!selectedMode) return;
    
    initAudio();
    gameMode = selectedMode;
    
    // Update labels
    document.getElementById('scoreLabelO').textContent = gameMode === 'ai' ? 'Computer' : 'Player O';
    
    // Switch screen
    showScreen('game');
    
    // Init game
    initBoard();
    resetGame();
    updateStreakDisplay();
}

// ===== AUDIO =====
function initAudio() {
    if (!audioCtx) {
        audioCtx = new AudioContext();
    }
}

function playSound(type) {
    if (!settings.sound || !audioCtx) return;
    
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.connect(gain);
    gain.connect(audioCtx.destination);
    
    const now = audioCtx.currentTime;
    const vol = settings.volume * 0.3;
    
    if (type === 'click') {
        osc.frequency.setValueAtTime(800, now);
        gain.gain.setValueAtTime(vol, now);
        gain.gain.exponentialRampToValueAtTime(0.01, now + 0.1);
        osc.start(now);
        osc.stop(now + 0.1);
    } else if (type === 'move') {
        osc.frequency.setValueAtTime(600, now);
        osc.frequency.exponentialRampToValueAtTime(300, now + 0.1);
        gain.gain.setValueAtTime(vol, now);
        gain.gain.exponentialRampToValueAtTime(0.01, now + 0.1);
        osc.start(now);
        osc.stop(now + 0.1);
    } else if (type === 'win') {
        // Victory sound
        [523.25, 659.25, 783.99, 1046.50].forEach(function(freq, i) {
            const o = audioCtx.createOscillator();
            const g = audioCtx.createGain();
            o.connect(g);
            g.connect(audioCtx.destination);
            o.frequency.value = freq;
            g.gain.setValueAtTime(vol, now + i * 0.1);
            g.gain.exponentialRampToValueAtTime(0.01, now + i * 0.1 + 0.3);
            o.start(now + i * 0.1);
            o.stop(now + i * 0.1 + 0.3);
        });
    }
}

// ===== SETTINGS =====
function openSettings() {
    playSound('click');
    document.getElementById('settingsOverlay').classList.add('active');
    document.getElementById('settingsPanel').classList.add('active');
}

function closeSettings() {
    playSound('click');
    document.getElementById('settingsOverlay').classList.remove('active');
    document.getElementById('settingsPanel').classList.remove('active');
}

function toggleSound() {
    settings.sound = !settings.sound;
    document.getElementById('soundToggle').classList.toggle('active');
    document.getElementById('volumeControl').style.display = settings.sound ? 'block' : 'none';
    playSound('click');
    saveState();
}

function updateVolume(val) {
    settings.volume = val / 100;
    document.getElementById('volumeValue').textContent = val;
    saveState();
}

function toggleTheme() {
    settings.darkMode = !settings.darkMode;
    document.getElementById('themeToggle').classList.toggle('active');
    
    if (settings.darkMode) {
        document.documentElement.setAttribute('data-theme', 'dark');
    } else {
        document.documentElement.setAttribute('data-theme', 'light');
    }
    
    playSound('click');
    saveState();
}

function updateDifficultyDisplay() {
    const display = document.getElementById('difficultyDisplay');
    if (display) {
        display.textContent = difficulty.toUpperCase();
    }
}

// ===== GAME BOARD =====
function initBoard() {
    const board = document.getElementById('board');
    board.innerHTML = '';
    cells = [];
    
    for (let i = 0; i < 9; i++) {
        const cell = document.createElement('button');
        cell.className = 'cell';
        cell.setAttribute('data-index', i);
        cell.addEventListener('click', handleClick);
        board.appendChild(cell);
        cells.push(cell);
    }
}

function handleClick(e) {
    const index = parseInt(e.target.getAttribute('data-index'));
    
    if (gameState[index] !== '' || !gameActive) return;
    if (gameMode === 'ai' && currentPlayer === 'O') return;
    
    makeMove(index);
    
    // AI turn
    if (gameMode === 'ai' && gameActive && currentPlayer === 'O') {
        setTimeout(makeAIMove, 600);
    }
}

function makeMove(index) {
    gameState[index] = currentPlayer;
    cells[index].textContent = currentPlayer === 'X' ? '✕' : '○';
    cells[index].classList.add('taken', currentPlayer.toLowerCase());
    
    playSound('move');
    
    checkResult();
}

function checkResult() {
    let roundWon = false;
    let winningCombo = [];
    
    // Check wins
    for (let i = 0; i < winConditions.length; i++) {
        const [a, b, c] = winConditions[i];
        if (gameState[a] && gameState[a] === gameState[b] && gameState[a] === gameState[c]) {
            roundWon = true;
            winningCombo = [a, b, c];
            break;
        }
    }
    
    if (roundWon) {
        handleWin(winningCombo);
        return;
    }
    
    // Check draw
    if (!gameState.includes('')) {
        handleDraw();
        return;
    }
    
    // Switch player
    currentPlayer = currentPlayer === 'X' ? 'O' : 'X';
    updateTurnDisplay();
}

function updateTurnDisplay() {
    const playerEl = document.getElementById('currentPlayer');
    const statusEl = document.getElementById('status');
    
    playerEl.textContent = currentPlayer === 'X' ? '✕' : '○';
    playerEl.className = 'turn-player ' + currentPlayer.toLowerCase();
    
    if (gameMode === 'ai' && currentPlayer === 'O') {
        statusEl.textContent = 'Computer thinking...';
    } else {
        statusEl.textContent = 'Player ' + currentPlayer + ' Turn';
    }
}

function handleWin(winningCombo) {
    gameActive = false;
    scores[currentPlayer]++;
    
    // Update streak
    if (streak.player === currentPlayer) {
        streak.count++;
    } else {
        streak.player = currentPlayer;
        streak.count = 1;
    }
    
    updateStreakDisplay();
    saveState();
    
    // Highlight winning cells
    winningCombo.forEach(function(i) {
        cells[i].classList.add('winner');
    });
    
    playSound('win');
    
    // Show popup
    const isAI = gameMode === 'ai' && currentPlayer === 'O';
    document.getElementById('winIcon').textContent = currentPlayer === 'X' ? '✕' : '○';
    document.getElementById('winTitle').textContent = isAI ? 'Computer Wins!' : 'Player ' + currentPlayer + ' Wins!';
    document.getElementById('winMessage').textContent = 'Streak: ' + streak.count;
    
    document.getElementById('overlay').classList.add('show');
    document.getElementById('winnerPopup').classList.add('show');
    
    // Celebration
    createConfetti();
    
    // Auto reset
    startAutoReset();
}

function handleDraw() {
    gameActive = false;
    scores.draw++;
    streak = { player: null, count: 0 };
    updateStreakDisplay();
    saveState();
    
    document.getElementById('winIcon').textContent = '🤝';
    document.getElementById('winTitle').textContent = 'Draw!';
    document.getElementById('winMessage').textContent = 'Good game!';
    
    document.getElementById('overlay').classList.add('show');
    document.getElementById('winnerPopup').classList.add('show');
    
    startAutoReset();
}

function updateStreakDisplay() {
    const counter = document.getElementById('streakCounter');
    const value = document.getElementById('streakValue');
    
    if (streak.count > 1) {
        counter.classList.add('active');
        value.textContent = streak.count;
    } else {
        counter.classList.remove('active');
    }
}

function startAutoReset() {
    let count = 3;
    document.getElementById('countdown').textContent = count;
    
    countdownInterval = setInterval(function() {
        count--;
        document.getElementById('countdown').textContent = count;
        if (count <= 0) clearInterval(countdownInterval);
    }, 1000);
    
    autoResetTimer = setTimeout(function() {
        document.getElementById('overlay').classList.remove('show');
        document.getElementById('winnerPopup').classList.remove('show');
        resetGame();
    }, 3000);
}

function playAgain() {
    clearTimeout(autoResetTimer);
    clearInterval(countdownInterval);
    document.getElementById('overlay').classList.remove('show');
    document.getElementById('winnerPopup').classList.remove('show');
    resetGame();
}

function resetGame() {
    currentPlayer = 'X';
    gameActive = true;
    gameState = ['', '', '', '', '', '', '', '', ''];
    
    cells.forEach(function(cell) {
        cell.textContent = '';
        cell.className = 'cell';
    });
    
    updateTurnDisplay();
    updateScoreBoard();
}

function resetScores() {
    scores = { X: 0, O: 0, draw: 0 };
    streak = { player: null, count: 0 };
    updateStreakDisplay();
    updateScoreBoard();
    saveState();
}

function updateScoreBoard() {
    document.getElementById('scoreX').textContent = scores.X;
    document.getElementById('scoreO').textContent = scores.O;
    document.getElementById('scoreDraw').textContent = scores.draw;
}

function backToMenu() {
    clearTimeout(autoResetTimer);
    clearInterval(countdownInterval);
    document.getElementById('overlay').classList.remove('show');
    document.getElementById('winnerPopup').classList.remove('show');
    
    selectedMode = null;
    document.getElementById('difficultySelect').classList.remove('active');
    document.getElementById('startBtn').style.display = 'none';
    
    document.querySelectorAll('.menu-btn').forEach(function(btn) {
        btn.style.opacity = '1';
    });
    
    showScreen('menu');
}

// ===== AI =====
function makeAIMove() {
    if (!gameActive) return;
    
    let move;
    if (difficulty === 'easy') {
        move = getRandomMove();
    } else if (difficulty === 'medium') {
        move = Math.random() > 0.4 ? getBestMove() : getRandomMove();
    } else {
        move = getBestMove();
    }
    
    if (move !== -1) makeMove(move);
}

function getRandomMove() {
    const available = [];
    for (let i = 0; i < 9; i++) {
        if (gameState[i] === '') available.push(i);
    }
    return available.length > 0 ? available[Math.floor(Math.random() * available.length)] : -1;
}

function getBestMove() {
    // Try to win
    for (let i = 0; i < 9; i++) {
        if (gameState[i] === '') {
            gameState[i] = 'O';
            if (checkWinFor('O')) {
                gameState[i] = '';
                return i;
            }
            gameState[i] = '';
        }
    }
    
    // Block player
    for (let i = 0; i < 9; i++) {
        if (gameState[i] === '') {
            gameState[i] = 'X';
            if (checkWinFor('X')) {
                gameState[i] = '';
                return i;
            }
            gameState[i] = '';
        }
    }
    
    // Take center
    if (gameState[4] === '') return 4;
    
    // Take corners
    const corners = [0, 2, 6, 8].filter(function(i) { return gameState[i] === ''; });
    if (corners.length > 0) {
        return corners[Math.floor(Math.random() * corners.length)];
    }
    
    return getRandomMove();
}

function checkWinFor(player) {
    return winConditions.some(function(condition) {
        const [a, b, c] = condition;
        return gameState[a] === player && gameState[b] === player && gameState[c] === player;
    });
}

// ===== EFFECTS =====
function createConfetti() {
    const colors = ['#667eea', '#764ba2', '#f093fb', '#4ade80', '#fbbf24'];
    for (let i = 0; i < 50; i++) {
        setTimeout(function() {
            const confetti = document.createElement('div');
            confetti.className = 'confetti';
            confetti.style.left = Math.random() * 100 + 'vw';
            confetti.style.top = '-10px';
            confetti.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
            confetti.style.animationDuration = (2 + Math.random() * 2) + 's';
            document.body.appendChild(confetti);
            setTimeout(function() { confetti.remove(); }, 4000);
        }, i * 20);
    }
}

// ===== POLICY =====
function showPolicy(type) {
    playSound('click');
    document.querySelectorAll('.policy-screen').forEach(function(s) {
        s.classList.remove('active');
    });
    document.getElementById(type + 'Policy').classList.add('active');
}

function hidePolicy() {
    playSound('click');
    document.querySelectorAll('.policy-screen').forEach(function(s) {
        s.classList.remove('active');
    });
}

// ===== COOKIES =====
function acceptCookies() {
    settings.cookiesAccepted = true;
    saveState();
    document.getElementById('cookieConsent').classList.remove('show');
}

function declineCookies() {
    settings.cookiesAccepted = true;
    saveState();
    document.getElementById('cookieConsent').classList.remove('show');
}

// Prevent zoom
document.addEventListener('dblclick', function(e) { e.preventDefault(); });
</script>
</body>
</html>

