# Pickle-Rick-Sewer
Pickle Rick fights off waves of rats, flies and robots. Made with Gemini.
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <meta name="screen-orientation" content="landscape">
    <meta name="x5-orientation" content="landscape">
    <title>Pickle Rick: Sewer Survivor</title>
    <!-- Load Google Fonts for retro-cartoon sci-fi styling -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Bangers&family=Rubik:wght@500;700;900&display=swap" rel="stylesheet">
    <style>
        /* ==========================================================================
           CSS VARIABLES & RESET
           ========================================================================== */
        :root {
            --portal-green: #39ff14;
            --portal-dark: #15803d;
            --slime-yellow: #ccff00;
            --pickle-green: #65a30d;
            --sewer-bg: #0f1712;
            --sewer-brick: #1c2921;
            --danger-red: #ef4444;
            --laser-cyan: #06b6d4;
            --ui-bg: rgba(12, 20, 15, 0.88);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            user-select: none;
            -webkit-user-select: none;
            -webkit-touch-callout: none;
            -webkit-tap-highlight-color: transparent;
        }

        html, body {
            width: 100%;
            height: 100%;
            overflow: hidden;
            background-color: var(--sewer-bg);
            font-family: 'Rubik', sans-serif;
            color: #ffffff;
            touch-action: none; /* Prevents pinch-zoom and scrolling on Android */
        }

        /* ==========================================================================
           GAME CONTAINER & RESPONSIVE CANVAS
           ========================================================================== */
        #game-wrapper {
            position: relative;
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            background: radial-gradient(circle at center, #1b2e22 0%, #090e0b 100%);
            touch-action: none;
        }

        #gameCanvas {
            display: block;
            width: 100%;
            height: 100%;
            background-color: #111c16;
            touch-action: none;
        }

        /* Subtle Portrait Orientation Banner (Remains playable in portrait!) */
        #rotate-hint {
            display: none;
            position: fixed;
            top: 56px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(20, 35, 26, 0.92);
            border: 1.5px solid var(--portal-green);
            color: #fef08a;
            font-size: 11px;
            font-weight: 700;
            padding: 4px 12px;
            border-radius: 999px;
            z-index: 25;
            white-space: nowrap;
            pointer-events: none;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.6);
        }

        @media (orientation: portrait) and (max-width: 768px) {
            #rotate-hint {
                display: flex;
                align-items: center;
                gap: 6px;
            }
        }

        /* ==========================================================================
           ERGONOMIC LANDSCAPE HUD OVERLAY (TOP BAR)
           ========================================================================== */
        #hud {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            padding: max(8px, env(safe-area-inset-top, 8px)) max(14px, env(safe-area-inset-right, 14px)) 6px max(14px, env(safe-area-inset-left, 14px));
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            pointer-events: none;
            z-index: 10;
            gap: 8px;
        }

        .hud-group {
            display: flex;
            flex-direction: row;
            flex-wrap: wrap;
            align-items: center;
            gap: 8px;
        }

        .stat-pill {
            background: var(--ui-bg);
            border: 2px solid #2e4a38;
            border-radius: 12px;
            padding: 3px 10px;
            display: flex;
            align-items: center;
            gap: 6px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.5);
        }

        .bar-container {
            width: 96px;
            height: 13px;
            background: #1a1a1a;
            border-radius: 8px;
            overflow: hidden;
            border: 2px solid #000;
            position: relative;
        }

        @media (min-width: 640px) {
            .bar-container {
                width: 135px;
                height: 15px;
            }
        }

        #hp-fill {
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, #dc2626, #22c55e);
            transition: width 0.15s ease-out;
        }

        #energy-fill {
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, #0284c7, #38bdf8);
            transition: width 0.1s linear;
        }

        .hud-label {
            font-size: 11px;
            font-weight: 900;
            letter-spacing: 0.5px;
            text-transform: uppercase;
            color: #a3e635;
        }

        .hud-value {
            font-family: 'Bangers', cursive;
            font-size: 19px;
            letter-spacing: 1px;
            color: #fff;
            text-shadow: 1px 1px 0 #000;
        }

        #gamepad-badge {
            display: none;
            background: rgba(6, 78, 59, 0.92);
            border: 1.5px solid #34d399;
            color: #a7f3d0;
            font-size: 11px;
            font-weight: 900;
            padding: 4px 10px;
            border-radius: 12px;
            letter-spacing: 0.5px;
            box-shadow: 0 0 10px rgba(52, 211, 153, 0.4);
        }

        #gamepad-badge.connected {
            display: flex;
            align-items: center;
            gap: 5px;
        }

        #combo-badge {
            background: linear-gradient(135deg, #f59e0b, #ea580c);
            color: #fff;
            font-family: 'Bangers', cursive;
            font-size: 17px;
            padding: 2px 10px;
            border-radius: 12px;
            border: 2px solid #fff;
            transform: scale(0);
            transition: transform 0.15s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            box-shadow: 0 0 12px rgba(245, 158, 11, 0.7);
        }

        #combo-badge.active {
            transform: scale(1);
        }

        /* Mute & Pause Buttons in HUD */
        .hud-btn {
            pointer-events: auto;
            background: var(--ui-bg);
            border: 2px solid var(--portal-green);
            color: var(--portal-green);
            border-radius: 12px;
            padding: 5px 10px;
            font-family: 'Rubik', sans-serif;
            font-weight: 700;
            font-size: 13px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 4px;
            box-shadow: 0 3px 0 var(--portal-dark);
            touch-action: manipulation;
        }

        .hud-btn:active {
            transform: translateY(2px);
            box-shadow: 0 1px 0 var(--portal-dark);
        }

        /* ==========================================================================
           ANDROID LANDSCAPE TOUCH CONTROLS (BOTTOM CORNERS, OUT OF ACTION LANE)
           ========================================================================== */
        #touch-controls {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            padding: 8px max(18px, env(safe-area-inset-right, 18px)) max(12px, env(safe-area-inset-bottom, 12px)) max(18px, env(safe-area-inset-left, 18px));
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
            pointer-events: none;
            z-index: 15;
            transition: opacity 0.25s ease;
        }

        #touch-controls.gamepad-hidden {
            opacity: 0;
            pointer-events: none !important;
        }

        #touch-controls.gamepad-hidden .control-cluster {
            pointer-events: none !important;
        }

        .control-cluster {
            display: flex;
            gap: 12px;
            pointer-events: auto;
            align-items: flex-end;
        }

        .touch-btn {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: rgba(15, 28, 20, 0.56);
            border: 2.5px solid rgba(57, 255, 20, 0.55);
            color: #ffffff;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            font-family: 'Bangers', cursive;
            font-size: 14px;
            letter-spacing: 0.8px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.5), inset 0 2px 5px rgba(255, 255, 255, 0.12);
            backdrop-filter: blur(3px);
            -webkit-backdrop-filter: blur(3px);
            transition: transform 0.06s, background-color 0.06s, border-color 0.06s;
            touch-action: none;
        }

        @media (min-width: 700px) and (min-height: 420px) {
            .touch-btn {
                width: 68px;
                height: 68px;
            }
        }

        .touch-btn.pressed {
            transform: scale(0.91);
            background: rgba(57, 255, 20, 0.42);
            border-color: var(--portal-green);
            box-shadow: 0 0 18px rgba(57, 255, 20, 0.65);
        }

        .touch-btn.btn-slash {
            border-color: rgba(249, 115, 22, 0.78);
            background: rgba(45, 22, 12, 0.58);
        }
        .touch-btn.btn-slash.pressed {
            background: rgba(249, 115, 22, 0.5);
            border-color: #fb923c;
            box-shadow: 0 0 18px rgba(249, 115, 22, 0.85);
        }

        .touch-btn.btn-laser {
            border-color: rgba(6, 182, 212, 0.82);
            background: rgba(10, 32, 42, 0.6);
            margin-bottom: 14px;
        }
        .touch-btn.btn-laser.pressed {
            background: rgba(6, 182, 212, 0.5);
            border-color: #22d3ee;
            box-shadow: 0 0 20px rgba(34, 211, 238, 0.85);
        }

        .touch-btn.btn-jump {
            margin-bottom: 14px;
        }

        .touch-btn svg {
            width: 24px;
            height: 24px;
            fill: currentColor;
        }

        /* ==========================================================================
           LANDSCAPE-ADAPTIVE MODAL SCREENS (START, UPGRADE SHOP, PAUSE, GAME OVER)
           ========================================================================== */
        .overlay-screen {
            position: fixed;
            inset: 0;
            background: rgba(8, 14, 10, 0.88);
            backdrop-filter: blur(6px);
            -webkit-backdrop-filter: blur(6px);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 12px;
            z-index: 50;
            text-align: center;
            pointer-events: auto;
            touch-action: manipulation;
        }

        .overlay-screen.hidden {
            display: none !important;
            pointer-events: none !important;
        }

        .modal-card {
            background: linear-gradient(180deg, #17261d 0%, #0d1611 100%);
            border: 3px solid var(--portal-green);
            border-radius: 22px;
            padding: 16px 20px;
            max-width: 680px;
            width: 100%;
            max-height: 92vh;
            overflow-y: auto;
            box-shadow: 0 0 35px rgba(57, 255, 20, 0.25), 0 12px 28px rgba(0, 0, 0, 0.85);
            pointer-events: auto;
        }

        /* Two-column landscape layout for compact screens */
        .start-landscape-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 12px;
            align-items: center;
        }

        @media (min-width: 560px) and (orientation: landscape) {
            .start-landscape-grid {
                grid-template-columns: 0.95fr 1.25fr;
                text-align: left;
            }
        }

        .game-title {
            font-family: 'Bangers', cursive;
            font-size: 40px;
            line-height: 0.95;
            color: var(--slime-yellow);
            text-shadow: 0 4px 0 #15803d, 0 0 20px rgba(57, 255, 20, 0.6);
            letter-spacing: 2px;
            margin-bottom: 2px;
        }

        .game-subtitle {
            font-family: 'Bangers', cursive;
            font-size: 19px;
            color: #4ade80;
            letter-spacing: 1.5px;
            margin-bottom: 8px;
        }

        .lore-box {
            background: rgba(0, 0, 0, 0.45);
            border: 1px solid #2d4a38;
            border-radius: 12px;
            padding: 8px 10px;
            font-size: 12px;
            line-height: 1.35;
            color: #d1fae5;
            margin-bottom: 10px;
        }

        .controls-legend {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 6px;
            margin-bottom: 12px;
            font-size: 11px;
            text-align: left;
        }

        .legend-item {
            background: rgba(255, 255, 255, 0.06);
            padding: 5px 8px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .badge-key {
            background: #22c55e;
            color: #052e16;
            font-weight: 900;
            padding: 2px 5px;
            border-radius: 5px;
            font-size: 10px;
            white-space: nowrap;
        }

        .primary-btn {
            width: 100%;
            padding: 12px 18px;
            border: 3px solid #fef08a;
            border-radius: 16px;
            background: linear-gradient(180deg, #4ade80 0%, #16a34a 100%);
            color: #052e16;
            font-family: 'Bangers', cursive;
            font-size: 26px;
            letter-spacing: 1.5px;
            cursor: pointer;
            box-shadow: 0 5px 0 #14532d, 0 0 20px rgba(74, 222, 128, 0.55);
            transition: transform 0.08s;
            touch-action: manipulation;
            pointer-events: auto;
        }

        .primary-btn:active, .primary-btn.controller-selected {
            transform: translateY(2px);
            box-shadow: 0 2px 0 #14532d, 0 0 25px #fef08a;
            border-color: #ffffff;
        }

        .tap-hint {
            margin-top: 8px;
            font-size: 11px;
            font-weight: 700;
            color: #86efac;
            letter-spacing: 0.6px;
            text-transform: uppercase;
            text-align: center;
            animation: pulseText 1.4s infinite ease-in-out;
        }

        @keyframes pulseText {
            0%, 100% { opacity: 0.65; }
            50% { opacity: 1; }
        }

        /* Upgrade Cards between Waves (2-column grid in landscape) */
        .upgrade-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 8px;
            margin: 10px 0 12px 0;
        }

        @media (min-width: 560px) and (orientation: landscape) {
            .upgrade-grid {
                grid-template-columns: 1fr 1fr;
            }
        }

        .upgrade-card {
            background: rgba(255, 255, 255, 0.07);
            border: 2px solid #334155;
            border-radius: 14px;
            padding: 10px 12px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            text-align: left;
            cursor: pointer;
            transition: border-color 0.15s, background 0.15s, transform 0.1s;
            touch-action: manipulation;
            gap: 8px;
        }

        .upgrade-card:hover, .upgrade-card:active, .upgrade-card.controller-selected {
            border-color: var(--slime-yellow);
            background: rgba(57, 255, 20, 0.18);
            transform: scale(1.02);
            box-shadow: 0 0 14px rgba(57, 255, 20, 0.35);
        }

        .upgrade-card.disabled {
            opacity: 0.45;
        }

        .upgrade-title {
            font-weight: 700;
            font-size: 14px;
            color: #fef08a;
        }

        .upgrade-desc {
            font-size: 11px;
            color: #cbd5e1;
        }

        .upgrade-cost {
            background: #f59e0b;
            color: #451a03;
            font-family: 'Bangers', cursive;
            font-size: 17px;
            padding: 4px 9px;
            border-radius: 10px;
            white-space: nowrap;
        }

        .stats-summary {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 8px;
            margin: 10px 0 14px 0;
        }

        .stat-box {
            background: rgba(0, 0, 0, 0.45);
            border: 1px solid #2e4a38;
            border-radius: 12px;
            padding: 8px 4px;
        }

        .stat-box-label {
            font-size: 10px;
            text-transform: uppercase;
            color: #94a3b8;
            font-weight: 700;
        }

        .stat-box-val {
            font-family: 'Bangers', cursive;
            font-size: 24px;
            color: var(--slime-yellow);
        }

        .controller-prompt-bar {
            margin-top: 8px;
            font-size: 11px;
            color: #a7f3d0;
            font-weight: 700;
        }

        /* Wave Banner Toast */
        #wave-banner {
            position: absolute;
            top: 22%;
            left: 50%;
            transform: translate(-50%, -50%) scale(0.5);
            font-family: 'Bangers', cursive;
            font-size: 38px;
            color: var(--slime-yellow);
            text-shadow: 0 4px 0 #000, 0 0 24px var(--portal-green);
            pointer-events: none;
            opacity: 0;
            z-index: 20;
            transition: all 0.35s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            white-space: nowrap;
        }

        #wave-banner.show {
            opacity: 1;
            transform: translate(-50%, -50%) scale(1);
        }
    </style>
</head>
<body>
    <div id="game-wrapper">
        <!-- Main HTML5 Game Canvas -->
        <canvas id="gameCanvas"></canvas>

        <!-- Subtle Portrait Mode Hint -->
        <div id="rotate-hint">🔄 Rotate phone to Landscape for best view</div>

        <!-- Dynamic Wave Notification Banner -->
        <div id="wave-banner">WAVE 1: SEWER RATS!</div>

        <!-- Top Ergonomic Landscape HUD Overlay -->
        <div id="hud">
            <div class="hud-group">
                <!-- Health Bar -->
                <div class="stat-pill">
                    <span class="hud-label">HP</span>
                    <div class="bar-container">
                        <div id="hp-fill"></div>
                    </div>
                </div>
                <!-- Shoulder Laser Battery -->
                <div class="stat-pill">
                    <span class="hud-label" style="color:#38bdf8;">LASER</span>
                    <div class="bar-container">
                        <div id="energy-fill"></div>
                    </div>
                </div>
                <!-- Scrap Currency -->
                <div class="stat-pill">
                    <span class="hud-label">SCRAP</span>
                    <span class="hud-value" id="scrap-val">0</span>
                </div>
            </div>

            <div class="hud-group" style="justify-content: flex-end;">
                <div id="gamepad-badge">🎮 CONTROLLER</div>
                <div id="combo-badge">2X COMBO!</div>
                <div class="stat-pill">
                    <span class="hud-label">WAVE</span>
                    <span class="hud-value" id="wave-val">1</span>
                </div>
                <div class="stat-pill">
                    <span class="hud-label">SCORE</span>
                    <span class="hud-value" id="score-val">0</span>
                </div>
                <button class="hud-btn" id="pause-btn" aria-label="Pause Game">⏸️</button>
                <button class="hud-btn" id="mute-btn" aria-label="Toggle Sound">🔊</button>
            </div>
        </div>

        <!-- On-Screen Android Landscape Touch Controls -->
        <div id="touch-controls">
            <!-- Left Cluster: Movement -->
            <div class="control-cluster">
                <button class="touch-btn" id="btn-left" aria-label="Move Left">
                    <svg viewBox="0 0 24 24"><path d="M15.41 7.41L14 6l-6 6 6 6 1.41-1.41L10.83 12z"/></svg>
                    <span>LEFT</span>
                </button>
                <button class="touch-btn" id="btn-right" aria-label="Move Right">
                    <svg viewBox="0 0 24 24"><path d="M10 6L8.59 7.41 13.17 12l-4.58 4.59L10 18l6-6z"/></svg>
                    <span>RIGHT</span>
                </button>
            </div>

            <!-- Right Cluster: Combat & Jump -->
            <div class="control-cluster">
                <button class="touch-btn btn-slash" id="btn-slash" aria-label="Rat-Claw Slash">
                    <svg viewBox="0 0 24 24"><path d="M7 2v11h3v9l7-12h-4l4-8z"/></svg>
                    <span>SLASH</span>
                </button>
                <button class="touch-btn btn-laser" id="btn-laser" aria-label="Shoulder Laser">
                    <svg viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 18c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8zm-1-13h2v6h-2zm0 8h2v2h-2z"/></svg>
                    <span>LASER</span>
                </button>
                <button class="touch-btn btn-jump" id="btn-jump" aria-label="Jump">
                    <svg viewBox="0 0 24 24"><path d="M7.41 15.41L12 10.83l4.59 4.58L18 14l-6-6-6 6z"/></svg>
                    <span>JUMP</span>
                </button>
            </div>
        </div>

        <!-- START SCREEN MODAL -->
        <div id="start-screen" class="overlay-screen">
            <div class="modal-card" id="start-card">
                <div class="start-landscape-grid">
                    <!-- Left Column: Emblem & Title -->
                    <div style="text-align: center;">
                        <svg width="64" height="64" viewBox="0 0 100 100" style="margin: 0 auto 4px auto; display: block;">
                            <ellipse cx="50" cy="50" rx="22" ry="42" fill="#65a30d" stroke="#1a2e05" stroke-width="4"/>
                            <circle cx="40" cy="25" r="3" fill="#4d7c0f"/>
                            <circle cx="62" cy="65" r="3.5" fill="#4d7c0f"/>
                            <circle cx="38" cy="72" r="2.5" fill="#4d7c0f"/>
                            <!-- Unibrow -->
                            <path d="M34 33 Q50 38 66 33" stroke="#7dd3fc" stroke-width="5" stroke-linecap="round" fill="none"/>
                            <!-- Eyes -->
                            <circle cx="42" cy="41" r="6" fill="#fff" stroke="#000" stroke-width="2"/>
                            <circle cx="58" cy="41" r="6" fill="#fff" stroke="#000" stroke-width="2"/>
                            <circle cx="42" cy="41" r="1.5" fill="#000"/>
                            <circle cx="58" cy="41" r="1.5" fill="#000"/>
                            <!-- Grimace Mouth -->
                            <path d="M38 56 Q50 51 62 56 Q60 63 50 61 Q40 63 38 56 Z" fill="#fef08a" stroke="#000" stroke-width="2"/>
                        </svg>
                        <div class="game-title">PICKLE RICK</div>
                        <div class="game-subtitle">SEWER SURVIVOR</div>
                        <div class="lore-box">
                            "I'm <strong>PICKLE RIIIICK!</strong>" Slash sewer mice in 1 hit with your rat-claws or blast them with your downward-angled AA-battery laser!
                        </div>
                    </div>

                    <!-- Right Column: Controls & Play Action -->
                    <div>
                        <div class="controls-legend">
                            <div class="legend-item"><span class="badge-key">STICK / D-PAD</span> Move</div>
                            <div class="legend-item"><span class="badge-key">[A] / JUMP</span> Double Jump</div>
                            <div class="legend-item"><span class="badge-key">[X] / SLASH</span> 1-Hit Rat Kill</div>
                            <div class="legend-item"><span class="badge-key">[B] / LASER</span> Ground Beam</div>
                        </div>

                        <button type="button" class="primary-btn" id="start-btn">PLAY [A / START]</button>
                        <div class="tap-hint">Tap screen, press [A], or press [START]</div>
                    </div>
                </div>
            </div>
        </div>

        <!-- PAUSE SCREEN MODAL -->
        <div id="pause-screen" class="overlay-screen hidden">
            <div class="modal-card" style="max-width: 420px;">
                <div class="game-title" style="font-size: 38px;">GAME PAUSED</div>
                <div class="game-subtitle">"Hold on Morty, I'm recalibrating my rat legs!"</div>
                <div style="display: flex; flex-direction: column; gap: 10px; margin-top: 14px;">
                    <button type="button" class="primary-btn" id="resume-btn">RESUME [A / START]</button>
                    <button type="button" class="primary-btn" id="pause-restart-btn" style="background: linear-gradient(180deg, #f59e0b 0%, #b45309 100%); font-size: 22px;">RESTART RUN</button>
                </div>
            </div>
        </div>

        <!-- EXOSUIT WORKBENCH (UPGRADE SHOP BETWEEN WAVES) -->
        <div id="upgrade-screen" class="overlay-screen hidden">
            <div class="modal-card">
                <div class="game-title" style="font-size: 32px;">EXOSUIT WORKBENCH</div>
                <div class="game-subtitle" style="font-size: 17px; margin-bottom: 4px;">
                    AVAILABLE SCRAP: <span id="shop-scrap" style="color:#fef08a;">0</span> ⚙️
                </div>

                <div class="upgrade-grid" id="upgrade-grid">
                    <div class="upgrade-card" id="upg-claw" data-shop-idx="0">
                        <div>
                            <div class="upgrade-title">Razor Rat-Claws (Lv.<span id="lvl-claw">1</span>)</div>
                            <div class="upgrade-desc">+25% Slash Reach &amp; Armor Damage</div>
                        </div>
                        <div class="upgrade-cost" id="cost-claw">15 ⚙️</div>
                    </div>

                    <div class="upgrade-card" id="upg-laser" data-shop-idx="1">
                        <div>
                            <div class="upgrade-title">Overclocked AA-Laser (Lv.<span id="lvl-laser">1</span>)</div>
                            <div class="upgrade-desc">+30% Laser Damage &amp; Recharge</div>
                        </div>
                        <div class="upgrade-cost" id="cost-laser">20 ⚙️</div>
                    </div>

                    <div class="upgrade-card" id="upg-thruster" data-shop-idx="2">
                        <div>
                            <div class="upgrade-title">Rat-Tendon Thrusters (Lv.<span id="lvl-thruster">1</span>)</div>
                            <div class="upgrade-desc">+12% Move Speed &amp; Jump Height</div>
                        </div>
                        <div class="upgrade-cost" id="cost-thruster">16 ⚙️</div>
                    </div>

                    <div class="upgrade-card" id="upg-serum" data-shop-idx="3">
                        <div>
                            <div class="upgrade-title">Anti-Pickle Serum Vial</div>
                            <div class="upgrade-desc">Restore +50 HP &amp; +15 Max HP</div>
                        </div>
                        <div class="upgrade-cost" id="cost-serum">12 ⚙️</div>
                    </div>
                </div>

                <button type="button" class="primary-btn" id="next-wave-btn" data-shop-idx="4" style="font-size: 23px;">START NEXT WAVE [B / START] ▶</button>
                <div class="controller-prompt-bar">🎮 D-Pad: Select • [A]: Buy / Confirm • [B] / [Start]: Next Wave</div>
            </div>
        </div>

        <!-- GAME OVER SCREEN -->
        <div id="gameover-screen" class="overlay-screen hidden">
            <div class="modal-card" style="max-width: 480px;">
                <div class="game-title" style="color: #ef4444; text-shadow: 0 4px 0 #7f1d1d;">SOLENYA FALLS!</div>
                <div class="game-subtitle" id="gameover-quote">"I'm drying out in here!"</div>

                <div class="stats-summary">
                    <div class="stat-box">
                        <div class="stat-box-label">Final Score</div>
                        <div class="stat-box-val" id="final-score">0</div>
                    </div>
                    <div class="stat-box">
                        <div class="stat-box-label">Wave Reached</div>
                        <div class="stat-box-val" id="final-wave">1</div>
                    </div>
                    <div class="stat-box">
                        <div class="stat-box-label">Best Score</div>
                        <div class="stat-box-val" id="high-score">0</div>
                    </div>
                </div>

                <button type="button" class="primary-btn" id="restart-btn">CLONE NEW PICKLE [A / START]</button>
            </div>
        </div>
    </div>

    <script>
        /**
         * ==========================================================================
         * PICKLE RICK: SEWER SURVIVOR - LANDSCAPE & CONTROLLER ENGINE
         * Self-contained HTML5 Canvas + Web Audio API + Touch + Standard Gamepad API
         * ==========================================================================
         */
        (function () {
            'use strict';

            // ----------------------------------------------------------------------
            // 1. WEB AUDIO API RETRO SYNTHESIZER (Safe against Android gesture locks)
            // ----------------------------------------------------------------------
            class SoundFX {
                constructor() {
                    this.ctx = null;
                    this.muted = false;
                }

                init() {
                    try {
                        if (!this.ctx) {
                            const AudioCtx = window.AudioContext || window.webkitAudioContext;
                            if (AudioCtx) {
                                this.ctx = new AudioCtx();
                            }
                        }
                        if (this.ctx && this.ctx.state === 'suspended') {
                            this.ctx.resume().catch(() => {});
                        }
                    } catch (e) {
                        // Never block gameplay on audio initialization errors
                    }
                }

                toggleMute() {
                    this.muted = !this.muted;
                    return this.muted;
                }

                playTone(freq, endFreq, duration, type = 'sawtooth', volume = 0.15) {
                    if (this.muted || !this.ctx) return;
                    try {
                        if (this.ctx.state === 'suspended') {
                            this.ctx.resume().catch(() => {});
                        }
                        const now = this.ctx.currentTime;
                        const osc = this.ctx.createOscillator();
                        const gain = this.ctx.createGain();
                        osc.type = type;
                        osc.frequency.setValueAtTime(freq, now);
                        if (endFreq) {
                            osc.frequency.exponentialRampToValueAtTime(Math.max(20, endFreq), now + duration);
                        }
                        gain.gain.setValueAtTime(volume, now);
                        gain.gain.exponentialRampToValueAtTime(0.001, now + duration);

                        osc.connect(gain);
                        gain.connect(this.ctx.destination);
                        osc.start(now);
                        osc.stop(now + duration);
                    } catch (e) {}
                }

                jump() {
                    this.playTone(180, 460, 0.16, 'square', 0.12);
                }

                slash() {
                    this.playTone(440, 95, 0.13, 'sawtooth', 0.19);
                }

                laser() {
                    this.playTone(980, 220, 0.18, 'square', 0.16);
                    setTimeout(() => this.playTone(720, 160, 0.12, 'sawtooth', 0.1), 30);
                }

                enemyShot() {
                    this.playTone(320, 110, 0.12, 'triangle', 0.11);
                }

                hit() {
                    this.playTone(160, 55, 0.14, 'triangle', 0.22);
                }

                enemyDie() {
                    this.playTone(260, 65, 0.22, 'sawtooth', 0.18);
                }

                pickup() {
                    this.playTone(520, 880, 0.12, 'sine', 0.15);
                    setTimeout(() => this.playTone(780, 1180, 0.14, 'sine', 0.15), 60);
                }

                nav() {
                    this.playTone(420, 520, 0.06, 'sine', 0.08);
                }

                playerHurt() {
                    this.playTone(140, 45, 0.28, 'sawtooth', 0.28);
                }

                waveStart() {
                    this.playTone(330, 440, 0.15, 'square', 0.14);
                    setTimeout(() => this.playTone(440, 660, 0.25, 'square', 0.14), 140);
                }
            }

            const sfx = new SoundFX();

            // ----------------------------------------------------------------------
            // 2. CANVAS SETUP & LANDSCAPE-ADAPTIVE RESIZING
            // ----------------------------------------------------------------------
            const canvas = document.getElementById('gameCanvas');
            const ctx = canvas.getContext('2d');

            let width = window.innerWidth || 800;
            let height = window.innerHeight || 400;
            let groundY = height - 64;
            let platforms = [];

            function resizeCanvas() {
                const dpr = Math.min(window.devicePixelRatio || 1, 2);
                width = window.innerWidth || document.documentElement.clientWidth || 800;
                height = window.innerHeight || document.documentElement.clientHeight || 400;
                canvas.width = width * dpr;
                canvas.height = height * dpr;
                ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

                const isLandscape = width >= height;
                // Keep floor low enough in landscape so the entire arena is super visible,
                // while leaving room for bottom-corner touch buttons
                const bottomMargin = isLandscape ? Math.max(54, Math.min(82, height * 0.16)) : 115;
                groundY = height - bottomMargin;

                // Adaptive catwalk platform heights based on vertical space
                const platWidth = Math.min(230, Math.max(120, width * 0.22));
                const lowTierOffset = Math.min(115, Math.max(76, (groundY - 56) * 0.36));
                const highTierOffset = Math.min(205, Math.max(145, (groundY - 56) * 0.68));

                platforms = [
                    { x: width * 0.14, y: groundY - lowTierOffset, w: platWidth, h: 14 },
                    { x: width * 0.86 - platWidth, y: groundY - lowTierOffset, w: platWidth, h: 14 },
                    { x: width * 0.5 - platWidth * 0.5, y: groundY - highTierOffset, w: platWidth, h: 14 }
                ];

                // Keep player inside arena after rotation
                if (player) {
                    if (player.y + player.h > groundY) player.y = groundY - player.h;
                    if (player.x + player.w > width - 8) player.x = Math.max(8, width - 8 - player.w);
                }
            }

            window.addEventListener('resize', resizeCanvas);
            window.addEventListener('orientationchange', () => setTimeout(resizeCanvas, 120));

            // ----------------------------------------------------------------------
            // 3. GAME STATE & PERSISTENT HIGH SCORE
            // ----------------------------------------------------------------------
            const STORAGE_KEY = 'pickle_rick_high_score_v1';
            let highScore = 0;
            try {
                highScore = parseInt(localStorage.getItem(STORAGE_KEY) || '0', 10) || 0;
            } catch (e) {
                highScore = 0;
            }

            const STATE = {
                MENU: 0,
                PLAYING: 1,
                SHOP: 2,
                GAMEOVER: 3,
                PAUSED: 4
            };

            let gameState = STATE.MENU;
            let score = 0;
            let scrap = 0;
            let wave = 1;
            let combo = 0;
            let comboTimer = 0;
            let screenShake = 0;
            let hitStopTimer = 0;
            let frameCount = 0;

            // Wave spawning management
            let enemiesToSpawn = 0;
            let spawnTimer = 0;
            let enemies = [];
            let projectiles = [];
            let enemyProjectiles = [];
            let pickups = [];
            let particles = [];
            let floatingTexts = [];
            let sewerBubbles = [];

            for (let i = 0; i < 18; i++) {
                sewerBubbles.push({
                    x: Math.random() * 1400,
                    y: Math.random() * 800,
                    r: 3 + Math.random() * 7,
                    speed: 0.3 + Math.random() * 0.7,
                    alpha: 0.15 + Math.random() * 0.35
                });
            }

            // ----------------------------------------------------------------------
            // 4. PLAYER ENTITY (PICKLE RICK IN RAT-LIMB EXOSUIT)
            // ----------------------------------------------------------------------
            const player = {
                x: 200,
                y: 200,
                w: 36,
                h: 64,
                vx: 0,
                vy: 0,
                baseSpeed: 5.4,
                baseJump: -13.0,
                jumpsLeft: 2,
                facing: 1,
                hp: 100,
                maxHp: 100,
                energy: 100,
                maxEnergy: 100,
                invulnTimer: 0,
                slashTimer: 0,
                slashCooldown: 0,
                laserCooldown: 0,
                walkCycle: 0,
                clawLevel: 1,
                laserLevel: 1,
                thrusterLevel: 1,

                get speed() {
                    return this.baseSpeed * (1 + (this.thrusterLevel - 1) * 0.12);
                },

                get jumpForce() {
                    return this.baseJump * (1 + (this.thrusterLevel - 1) * 0.08);
                },

                reset() {
                    this.x = width * 0.5 - this.w / 2;
                    this.y = groundY - this.h;
                    this.vx = 0;
                    this.vy = 0;
                    this.facing = 1;
                    this.maxHp = 100;
                    this.hp = 100;
                    this.maxEnergy = 100;
                    this.energy = 100;
                    this.invulnTimer = 0;
                    this.slashTimer = 0;
                    this.slashCooldown = 0;
                    this.laserCooldown = 0;
                    this.clawLevel = 1;
                    this.laserLevel = 1;
                    this.thrusterLevel = 1;
                }
            };

            resizeCanvas();

            // ----------------------------------------------------------------------
            // 5. UNIFIED INPUT (TOUCH + KEYBOARD + STANDARD GAMEPAD API)
            // ----------------------------------------------------------------------
            const input = {
                touchLeft: false,
                touchRight: false,
                keyLeft: false,
                keyRight: false,
                padLeft: false,
                padRight: false,
                get left() { return this.touchLeft || this.keyLeft || this.padLeft; },
                get right() { return this.touchRight || this.keyRight || this.padRight; }
            };

            const touchControlsEl = document.getElementById('touch-controls');
            const gamepadBadgeEl = document.getElementById('gamepad-badge');

            function showTouchControls() {
                touchControlsEl.classList.remove('gamepad-hidden');
            }

            function hideTouchControlsForGamepad() {
                touchControlsEl.classList.add('gamepad-hidden');
            }

            // Re-show on-screen touch buttons if the user touches the screen
            window.addEventListener('touchstart', () => {
                showTouchControls();
            }, { passive: true });

            function triggerJump() {
                if (gameState !== STATE.PLAYING) return;
                if (player.jumpsLeft > 0) {
                    player.vy = player.jumpForce;
                    player.jumpsLeft--;
                    sfx.jump();
                    spawnParticles(player.x + player.w / 2, player.y + player.h, '#4ade80', 8);
                }
            }

            function triggerSlash() {
                if (gameState !== STATE.PLAYING) return;
                if (player.slashCooldown <= 0) {
                    player.slashTimer = 14;
                    player.slashCooldown = Math.max(14, 22 - (player.clawLevel - 1) * 2);
                    sfx.slash();

                    const reach = 72 + (player.clawLevel - 1) * 16;
                    const dmg = 30 + (player.clawLevel - 1) * 12;
                    const hitX = player.facing === 1 ? player.x + player.w * 0.45 : player.x + player.w * 0.55 - reach;
                    const hitBox = { x: hitX, y: player.y - 10, w: reach, h: player.h + 22 };

                    let hitAny = false;
                    let killedRat = false;
                    enemies.forEach(en => {
                        if (rectsOverlap(hitBox, en)) {
                            // 1-hit instant kill for sewer mice/rats regardless of wave scaling
                            const finalDmg = en.type === 'rat' ? en.hp : dmg;
                            if (en.type === 'rat') killedRat = true;
                            damageEnemy(en, finalDmg, player.facing * 7.5, -4.5);
                            hitAny = true;
                        }
                    });

                    if (hitAny) {
                        screenShake = killedRat ? 6.5 : 5;
                        hitStopTimer = killedRat ? 2 : 1;
                    }
                }
            }

            function triggerLaser() {
                if (gameState !== STATE.PLAYING) return;
                const cost = 22;
                if (player.laserCooldown <= 0 && player.energy >= cost) {
                    player.energy -= cost;
                    player.laserCooldown = 17;
                    sfx.laser();
                    screenShake = 4;

                    const dmg = 44 + (player.laserLevel - 1) * 16;
                    // Aim laser diagonally downward (~14 degrees / 0.24 rad) toward sewer mice/rats on the floor
                    const speed = 16;
                    const angle = 0.24;
                    projectiles.push({
                        x: player.facing === 1 ? player.x + player.w + 4 : player.x - 32,
                        y: player.y + 18,
                        w: 36,
                        h: 12,
                        vx: player.facing * Math.cos(angle) * speed,
                        vy: Math.sin(angle) * speed,
                        angle: angle,
                        facing: player.facing,
                        dmg: dmg,
                        life: 58,
                        pierce: player.laserLevel >= 2
                    });

                    // Recoil pushback
                    player.vx -= player.facing * 2.0;
                }
            }

            // Bind multi-touch and mouse events cleanly to on-screen Android buttons
            function bindHoldButton(elementId, onDown, onUp) {
                const el = document.getElementById(elementId);
                if (!el) return;

                const press = (e) => {
                    if (e.cancelable) e.preventDefault();
                    showTouchControls();
                    el.classList.add('pressed');
                    onDown();
                };
                const release = (e) => {
                    if (e && e.cancelable) e.preventDefault();
                    el.classList.remove('pressed');
                    if (onUp) onUp();
                };

                el.addEventListener('touchstart', press, { passive: false });
                el.addEventListener('touchend', release, { passive: false });
                el.addEventListener('touchcancel', release, { passive: false });
                el.addEventListener('mousedown', press);
                el.addEventListener('mouseup', release);
                el.addEventListener('mouseleave', release);
            }

            bindHoldButton('btn-left', () => { input.touchLeft = true; }, () => { input.touchLeft = false; });
            bindHoldButton('btn-right', () => { input.touchRight = true; }, () => { input.touchRight = false; });
            bindHoldButton('btn-jump', () => { triggerJump(); });
            bindHoldButton('btn-slash', () => { triggerSlash(); });
            bindHoldButton('btn-laser', () => { triggerLaser(); });

            // Keyboard support for desktop testing
            window.addEventListener('keydown', (e) => {
                if (e.code === 'ArrowLeft' || e.code === 'KeyA') input.keyLeft = true;
                if (e.code === 'ArrowRight' || e.code === 'KeyD') input.keyRight = true;
                if (e.code === 'Enter') {
                    if (gameState === STATE.MENU || gameState === STATE.GAMEOVER) startGame();
                    else if (gameState === STATE.PAUSED) togglePause();
                }
                if (e.code === 'Escape' || e.code === 'KeyP') {
                    if (gameState === STATE.PLAYING || gameState === STATE.PAUSED) togglePause();
                }
                if (e.code === 'ArrowUp' || e.code === 'KeyW' || e.code === 'Space') {
                    if (gameState === STATE.MENU) {
                        startGame();
                    } else if (!e.repeat) {
                        triggerJump();
                    }
                }
                if (e.code === 'KeyJ' || e.code === 'KeyZ') {
                    if (!e.repeat) triggerSlash();
                }
                if (e.code === 'KeyK' || e.code === 'KeyX') {
                    if (!e.repeat) triggerLaser();
                }
            });

            window.addEventListener('keyup', (e) => {
                if (e.code === 'ArrowLeft' || e.code === 'KeyA') input.keyLeft = false;
                if (e.code === 'ArrowRight' || e.code === 'KeyD') input.keyRight = false;
            });

            // ----------------------------------------------------------------------
            // 5B. STANDARD GAMEPAD / CONTROLLER POLLING & MENU NAVIGATION
            // ----------------------------------------------------------------------
            const padState = {
                connected: false,
                prevButtons: {},
                navCooldown: 0,
                shopSelectedIndex: 0
            };

            window.addEventListener('gamepadconnected', () => {
                padState.connected = true;
                gamepadBadgeEl.classList.add('connected');
                hideTouchControlsForGamepad();
            });

            window.addEventListener('gamepaddisconnected', () => {
                const pads = navigator.getGamepads ? navigator.getGamepads() : [];
                const anyLeft = Array.from(pads || []).some(p => p && p.connected);
                if (!anyLeft) {
                    padState.connected = false;
                    gamepadBadgeEl.classList.remove('connected');
                    showTouchControls();
                }
            });

            function updateShopSelectionHighlight() {
                const items = [
                    document.getElementById('upg-claw'),
                    document.getElementById('upg-laser'),
                    document.getElementById('upg-thruster'),
                    document.getElementById('upg-serum'),
                    document.getElementById('next-wave-btn')
                ];
                items.forEach((el, idx) => {
                    if (!el) return;
                    el.classList.toggle('controller-selected', idx === padState.shopSelectedIndex);
                });
            }

            function pollGamepads() {
                if (!navigator.getGamepads) return;
                const pads = navigator.getGamepads();
                let activePad = null;
                for (let i = 0; i < pads.length; i++) {
                    if (pads[i] && pads[i].connected) {
                        activePad = pads[i];
                        break;
                    }
                }

                if (!activePad) {
                    input.padLeft = false;
                    input.padRight = false;
                    return;
                }

                if (!padState.connected) {
                    padState.connected = true;
                    gamepadBadgeEl.classList.add('connected');
                }

                const DEADZONE = 0.25;
                const axisX = activePad.axes[0] || 0;
                const axisY = activePad.axes[1] || 0;

                const isBtnDown = (idx) => {
                    const b = activePad.buttons[idx];
                    return b ? (b.pressed || b.value > 0.5) : false;
                };
                const isBtnJustPressed = (idx) => {
                    const down = isBtnDown(idx);
                    const wasDown = !!padState.prevButtons[idx];
                    return down && !wasDown;
                };

                // Detect if user actively presses any button or moves stick -> auto-hide touch UI
                const anyInputActive =
                    Math.abs(axisX) > DEADZONE ||
                    Math.abs(axisY) > DEADZONE ||
                    activePad.buttons.some(b => b && (b.pressed || b.value > 0.5));

                if (anyInputActive) {
                    hideTouchControlsForGamepad();
                }

                if (padState.navCooldown > 0) padState.navCooldown--;

                // Standard Mapping:
                // 0: A / Cross (Jump / Confirm)
                // 1: B / Circle (Laser / Back / Next Wave)
                // 2: X / Square (Slash)
                // 5: RB / R1 (Slash)
                // 7: RT / R2 (Laser)
                // 9: Start (Start / Pause)
                // 12: D-Pad Up, 13: D-Pad Down, 14: D-Pad Left, 15: D-Pad Right

                if (gameState === STATE.PLAYING) {
                    input.padLeft = axisX < -DEADZONE || isBtnDown(14);
                    input.padRight = axisX > DEADZONE || isBtnDown(15);

                    if (isBtnJustPressed(0)) triggerJump();
                    if (isBtnJustPressed(2) || isBtnJustPressed(5)) triggerSlash();
                    if (isBtnJustPressed(1) || isBtnJustPressed(7)) triggerLaser();
                    if (isBtnJustPressed(9)) togglePause();
                } else {
                    input.padLeft = false;
                    input.padRight = false;

                    if (gameState === STATE.MENU) {
                        if (isBtnJustPressed(0) || isBtnJustPressed(9)) {
                            startGame();
                        }
                    } else if (gameState === STATE.PAUSED) {
                        if (isBtnJustPressed(0) || isBtnJustPressed(9) || isBtnJustPressed(1)) {
                            togglePause();
                        }
                    } else if (gameState === STATE.GAMEOVER) {
                        if (isBtnJustPressed(0) || isBtnJustPressed(9)) {
                            startGame();
                        }
                    } else if (gameState === STATE.SHOP) {
                        const upPressed = axisY < -0.5 || isBtnDown(12);
                        const downPressed = axisY > 0.5 || isBtnDown(13);
                        const leftPressed = axisX < -0.5 || isBtnDown(14);
                        const rightPressed = axisX > 0.5 || isBtnDown(15);

                        if (padState.navCooldown <= 0) {
                            if (downPressed || rightPressed) {
                                padState.shopSelectedIndex = (padState.shopSelectedIndex + 1) % 5;
                                updateShopSelectionHighlight();
                                sfx.nav();
                                padState.navCooldown = 12;
                            } else if (upPressed || leftPressed) {
                                padState.shopSelectedIndex = (padState.shopSelectedIndex + 4) % 5;
                                updateShopSelectionHighlight();
                                sfx.nav();
                                padState.navCooldown = 12;
                            }
                        }

                        if (isBtnJustPressed(0)) {
                            const shopEls = [
                                document.getElementById('upg-claw'),
                                document.getElementById('upg-laser'),
                                document.getElementById('upg-thruster'),
                                document.getElementById('upg-serum'),
                                document.getElementById('next-wave-btn')
                            ];
                            const target = shopEls[padState.shopSelectedIndex];
                            if (target) target.click();
                        }

                        if (isBtnJustPressed(1) || isBtnJustPressed(9)) {
                            document.getElementById('next-wave-btn').click();
                        }
                    }
                }

                // Store current button snapshot for next frame edge detection
                for (let bIdx = 0; bIdx < activePad.buttons.length; bIdx++) {
                    padState.prevButtons[bIdx] = isBtnDown(bIdx);
                }
            }

            // ----------------------------------------------------------------------
            // 6. ENEMY FACTORY & WAVE SYSTEM
            // ----------------------------------------------------------------------
            const ENEMY_TYPES = {
                rat: {
                    name: 'Sewer Mouse',
                    w: 44,
                    h: 28,
                    hp: 30,
                    speed: 2.8,
                    damage: 10,
                    score: 100,
                    scrap: 3,
                    color: '#78716c'
                },
                roach: {
                    name: 'Mutant Roach',
                    w: 40,
                    h: 32,
                    hp: 58,
                    speed: 3.4,
                    damage: 15,
                    score: 180,
                    scrap: 5,
                    color: '#7c2d12'
                },
                agent: {
                    name: 'Agency Operative',
                    w: 38,
                    h: 64,
                    hp: 100,
                    speed: 2.1,
                    damage: 20,
                    score: 300,
                    scrap: 8,
                    color: '#1e293b'
                }
            };

            function startWave(waveNum) {
                wave = waveNum;
                enemiesToSpawn = 5 + wave * 3;
                spawnTimer = 28;
                updateHUD();

                const banner = document.getElementById('wave-banner');
                const titles = [
                    'WAVE 1: SEWER MICE!',
                    'WAVE 2: ROACH SWARM!',
                    'WAVE 3: AGENCY HIT SQUAD!',
                    `WAVE ${wave}: SOLENYA RAMPAGE!`
                ];
                banner.textContent = titles[Math.min(wave - 1, titles.length - 1)];
                banner.classList.add('show');
                sfx.waveStart();

                setTimeout(() => {
                    banner.classList.remove('show');
                }, 2000);
            }

            function spawnEnemy() {
                let pool = ['rat'];
                if (wave >= 2) pool.push('roach');
                if (wave >= 3) pool.push('agent');

                const typeKey = pool[Math.floor(Math.random() * pool.length)];
                const base = ENEMY_TYPES[typeKey];
                const scale = 1 + (wave - 1) * 0.12;

                const fromLeft = Math.random() < 0.5;
                const spawnX = fromLeft ? -base.w - 10 : width + 10;

                enemies.push({
                    type: typeKey,
                    x: spawnX,
                    y: groundY - base.h,
                    w: base.w,
                    h: base.h,
                    vx: 0,
                    vy: 0,
                    hp: Math.round(base.hp * scale),
                    maxHp: Math.round(base.hp * scale),
                    speed: base.speed * (0.9 + Math.random() * 0.25),
                    damage: Math.round(base.damage * (1 + (wave - 1) * 0.08)),
                    score: base.score,
                    scrap: base.scrap,
                    facing: fromLeft ? 1 : -1,
                    hitFlash: 0,
                    shootCooldown: 90 + Math.floor(Math.random() * 80)
                });
            }

            // ----------------------------------------------------------------------
            // 7. COMBAT, COLLISION & PARTICLES
            // ----------------------------------------------------------------------
            function rectsOverlap(a, b) {
                return (
                    a.x < b.x + b.w &&
                    a.x + a.w > b.x &&
                    a.y < b.y + b.h &&
                    a.y + a.h > b.y
                );
            }

            function damageEnemy(en, amount, knockX, knockY) {
                en.hp -= amount;
                en.hitFlash = 6;
                en.vx = knockX;
                en.vy = knockY;
                sfx.hit();

                spawnParticles(en.x + en.w / 2, en.y + en.h / 2, '#ef4444', 7);
                addFloatingText(en.x + en.w / 2, en.y - 8, `-${amount}`, '#fef08a');

                if (en.hp <= 0) {
                    killEnemy(en);
                }
            }

            function killEnemy(en) {
                const idx = enemies.indexOf(en);
                if (idx === -1) return;
                enemies.splice(idx, 1);
                sfx.enemyDie();

                combo++;
                comboTimer = 150;
                const mult = Math.min(5, 1 + Math.floor(combo / 3));
                score += en.score * mult;

                spawnParticles(en.x + en.w / 2, en.y + en.h / 2, '#84cc16', 14);
                addFloatingText(en.x + en.w / 2, en.y - 16, `+${en.score * mult}`, '#4ade80');

                // Drop Scrap Gears
                const dropCount = 1 + Math.floor(Math.random() * 2);
                for (let i = 0; i < dropCount; i++) {
                    pickups.push({
                        type: 'scrap',
                        value: Math.ceil(en.scrap / dropCount),
                        x: en.x + en.w / 2,
                        y: en.y + en.h / 2,
                        vx: (Math.random() - 0.5) * 6,
                        vy: -4 - Math.random() * 4,
                        r: 9,
                        life: 600
                    });
                }

                // Occasional Health Serum Drop
                if (Math.random() < 0.16) {
                    pickups.push({
                        type: 'health',
                        value: 20,
                        x: en.x + en.w / 2,
                        y: en.y + en.h / 2,
                        vx: (Math.random() - 0.5) * 4,
                        vy: -5,
                        r: 10,
                        life: 600
                    });
                }

                updateHUD();
            }

            function hurtPlayer(dmg) {
                if (player.invulnTimer > 0) return;
                player.hp = Math.max(0, player.hp - dmg);
                player.invulnTimer = 55;
                combo = 0;
                screenShake = 9;
                sfx.playerHurt();

                spawnParticles(player.x + player.w / 2, player.y + player.h / 2, '#ef4444', 12);
                addFloatingText(player.x + player.w / 2, player.y - 12, `-${dmg} HP`, '#ef4444');
                updateHUD();

                if (player.hp <= 0) {
                    triggerGameOver();
                }
            }

            function spawnParticles(x, y, color, count) {
                for (let i = 0; i < count; i++) {
                    particles.push({
                        x: x,
                        y: y,
                        vx: (Math.random() - 0.5) * 7,
                        vy: (Math.random() - 0.7) * 7,
                        r: 2.5 + Math.random() * 4,
                        color: color,
                        life: 22 + Math.random() * 14
                    });
                }
            }

            function addFloatingText(x, y, text, color) {
                floatingTexts.push({
                    x: x,
                    y: y,
                    text: text,
                    color: color,
                    life: 45
                });
            }

            // ----------------------------------------------------------------------
            // 8. MAIN UPDATE LOOP
            // ----------------------------------------------------------------------
            const GRAVITY = 0.62;

            function update() {
                frameCount++;

                // Poll Gamepad every frame regardless of game state (for menus & gameplay)
                pollGamepads();

                // Ambient sewer bubbles
                sewerBubbles.forEach(b => {
                    b.y -= b.speed;
                    if (b.y < -10) {
                        b.y = height + 10;
                        b.x = Math.random() * width;
                    }
                });

                if (gameState !== STATE.PLAYING) return;

                if (hitStopTimer > 0) {
                    hitStopTimer--;
                    return;
                }

                if (screenShake > 0) screenShake *= 0.82;
                if (screenShake < 0.4) screenShake = 0;

                if (comboTimer > 0) {
                    comboTimer--;
                    if (comboTimer === 0) combo = 0;
                }

                // Player horizontal movement
                if (input.left) {
                    player.vx = -player.speed;
                    player.facing = -1;
                    player.walkCycle += 0.25;
                } else if (input.right) {
                    player.vx = player.speed;
                    player.facing = 1;
                    player.walkCycle += 0.25;
                } else {
                    player.vx *= 0.75;
                    if (Math.abs(player.vx) < 0.1) player.vx = 0;
                }

                // Gravity & vertical velocity
                player.vy += GRAVITY;
                const prevBottom = player.y + player.h;
                player.x += player.vx;
                player.y += player.vy;

                // Arena boundaries
                if (player.x < 8) player.x = 8;
                if (player.x + player.w > width - 8) player.x = width - 8 - player.w;

                // One-way catwalk platforms
                if (player.vy >= 0) {
                    for (const plat of platforms) {
                        if (
                            player.x + player.w * 0.7 > plat.x &&
                            player.x + player.w * 0.3 < plat.x + plat.w &&
                            prevBottom <= plat.y + 8 &&
                            player.y + player.h >= plat.y
                        ) {
                            player.y = plat.y - player.h;
                            player.vy = 0;
                            player.jumpsLeft = 2;
                        }
                    }
                }

                // Ground collision
                if (player.y + player.h >= groundY) {
                    player.y = groundY - player.h;
                    player.vy = 0;
                    player.jumpsLeft = 2;
                }

                // Cooldowns & laser battery recharge
                if (player.invulnTimer > 0) player.invulnTimer--;
                if (player.slashTimer > 0) player.slashTimer--;
                if (player.slashCooldown > 0) player.slashCooldown--;
                if (player.laserCooldown > 0) player.laserCooldown--;

                const rechargeRate = 0.25 + (player.laserLevel - 1) * 0.08;
                if (player.energy < player.maxEnergy) {
                    player.energy = Math.min(player.maxEnergy, player.energy + rechargeRate);
                }

                // Spawn Wave Enemies
                if (enemiesToSpawn > 0) {
                    spawnTimer--;
                    if (spawnTimer <= 0) {
                        spawnEnemy();
                        enemiesToSpawn--;
                        spawnTimer = Math.max(26, 75 - wave * 4);
                    }
                } else if (enemies.length === 0) {
                    openUpgradeShop();
                    return;
                }

                // Update Downward-Angled Laser Projectiles
                for (let i = projectiles.length - 1; i >= 0; i--) {
                    const proj = projectiles[i];
                    proj.x += proj.vx;
                    proj.y += proj.vy || 0;
                    proj.life--;

                    if (frameCount % 2 === 0) {
                        particles.push({
                            x: proj.x + proj.w / 2,
                            y: proj.y + proj.h / 2,
                            vx: (Math.random() - 0.5) * 1.5,
                            vy: (Math.random() - 0.5) * 1.5,
                            r: 3,
                            color: '#22d3ee',
                            life: 12
                        });
                    }

                    let hit = false;
                    for (let j = enemies.length - 1; j >= 0; j--) {
                        const en = enemies[j];
                        if (rectsOverlap(proj, en)) {
                            damageEnemy(en, proj.dmg, Math.sign(proj.vx) * 6, -3);
                            hit = true;
                            if (!proj.pierce) break;
                        }
                    }

                    // Spark when hitting the sewer floor
                    if (proj.y + proj.h >= groundY) {
                        spawnParticles(proj.x + proj.w / 2, groundY, '#22d3ee', 6);
                        hit = true;
                    }

                    if ((hit && !proj.pierce) || proj.life <= 0 || proj.x < -60 || proj.x > width + 60) {
                        projectiles.splice(i, 1);
                    }
                }

                // Update Agency Agent Ranged Shots
                for (let i = enemyProjectiles.length - 1; i >= 0; i--) {
                    const ep = enemyProjectiles[i];
                    ep.x += ep.vx;
                    ep.life--;
                    if (rectsOverlap(ep, player)) {
                        hurtPlayer(ep.dmg);
                        enemyProjectiles.splice(i, 1);
                        continue;
                    }
                    if (ep.life <= 0 || ep.x < -40 || ep.x > width + 40) {
                        enemyProjectiles.splice(i, 1);
                    }
                }

                // Update Enemies
                for (let i = enemies.length - 1; i >= 0; i--) {
                    const en = enemies[i];
                    if (en.hitFlash > 0) en.hitFlash--;

                    const dx = (player.x + player.w / 2) - (en.x + en.w / 2);
                    const absDx = Math.abs(dx);
                    if (absDx > 6) {
                        en.facing = Math.sign(dx);
                    }

                    if (en.type === 'agent') {
                        // Agency operatives keep mid-range distance & fire pistol shots
                        if (absDx > 210) {
                            en.vx += en.facing * 0.3;
                            en.vx = Math.max(-en.speed, Math.min(en.speed, en.vx));
                        } else {
                            en.vx *= 0.85;
                        }
                        en.shootCooldown--;
                        if (en.shootCooldown <= 0 && absDx < 420 && en.x > 0 && en.x < width) {
                            en.shootCooldown = 135;
                            sfx.enemyShot();
                            enemyProjectiles.push({
                                x: en.facing === 1 ? en.x + en.w : en.x - 14,
                                y: en.y + 24,
                                w: 14,
                                h: 6,
                                vx: en.facing * 7.2,
                                dmg: Math.round(en.damage * 0.7),
                                life: 95
                            });
                        }
                    } else {
                        if (absDx > 6) {
                            en.vx += en.facing * 0.35;
                            en.vx = Math.max(-en.speed, Math.min(en.speed, en.vx));
                        }
                    }

                    // Roaches hop toward Pickle Rick & onto platforms
                    if (en.type === 'roach' && en.y + en.h >= groundY - 1 && Math.random() < 0.018) {
                        en.vy = -10.5;
                    }

                    en.vy += GRAVITY;
                    en.x += en.vx;
                    en.y += en.vy;

                    if (en.y + en.h >= groundY) {
                        en.y = groundY - en.h;
                        en.vy = 0;
                    }

                    if (rectsOverlap(player, en)) {
                        hurtPlayer(en.damage);
                    }
                }

                // Update Pickups
                for (let i = pickups.length - 1; i >= 0; i--) {
                    const p = pickups[i];
                    p.life--;
                    p.vy += GRAVITY * 0.7;
                    p.x += p.vx;
                    p.y += p.vy;

                    if (p.y + p.r >= groundY) {
                        p.y = groundY - p.r;
                        p.vy = -p.vy * 0.45;
                        p.vx *= 0.8;
                    }

                    // Magnet pull toward Pickle Rick
                    const dx = (player.x + player.w / 2) - p.x;
                    const dy = (player.y + player.h / 2) - p.y;
                    const dist = Math.hypot(dx, dy);
                    if (dist < 115) {
                        p.x += (dx / dist) * 5.8;
                        p.y += (dy / dist) * 5.8;
                    }

                    if (dist < 36) {
                        sfx.pickup();
                        if (p.type === 'scrap') {
                            scrap += p.value;
                            addFloatingText(p.x, p.y - 10, `+${p.value} SCRAP`, '#fbbf24');
                        } else if (p.type === 'health') {
                            player.hp = Math.min(player.maxHp, player.hp + p.value);
                            addFloatingText(p.x, p.y - 10, `+${p.value} HP`, '#4ade80');
                        }
                        pickups.splice(i, 1);
                        updateHUD();
                        continue;
                    }

                    if (p.life <= 0) {
                        pickups.splice(i, 1);
                    }
                }

                // Update Particles
                for (let i = particles.length - 1; i >= 0; i--) {
                    const pt = particles[i];
                    pt.x += pt.vx;
                    pt.y += pt.vy;
                    pt.vy += 0.2;
                    pt.life--;
                    if (pt.life <= 0) particles.splice(i, 1);
                }

                // Update Floating Texts
                for (let i = floatingTexts.length - 1; i >= 0; i--) {
                    const ft = floatingTexts[i];
                    ft.y -= 0.9;
                    ft.life--;
                    if (ft.life <= 0) floatingTexts.splice(i, 1);
                }

                if (frameCount % 4 === 0) updateHUD();
            }

            // ----------------------------------------------------------------------
            // 9. RENDERING PIPELINE (CUSTOM VECTOR CARTOON GRAPHICS)
            // ----------------------------------------------------------------------
            function drawSewerBackground() {
                ctx.fillStyle = '#111c16';
                ctx.fillRect(0, 0, width, height);

                // Sewer brick pattern
                ctx.strokeStyle = 'rgba(46, 74, 56, 0.22)';
                ctx.lineWidth = 2;
                const brickW = 70;
                const brickH = 34;
                for (let y = 0; y < groundY; y += brickH) {
                    const offset = (Math.floor(y / brickH) % 2) * (brickW / 2);
                    for (let x = -brickW; x < width + brickW; x += brickW) {
                        ctx.strokeRect(x + offset, y, brickW, brickH);
                    }
                }

                // Background drainage pipes
                ctx.fillStyle = '#192a20';
                ctx.fillRect(width * 0.18, 0, 28, groundY);
                ctx.fillRect(width * 0.78, 0, 36, groundY);

                // Toxic green slime glow near floor
                const grad = ctx.createLinearGradient(0, groundY - 80, 0, groundY);
                grad.addColorStop(0, 'rgba(57, 255, 20, 0)');
                grad.addColorStop(1, 'rgba(57, 255, 20, 0.14)');
                ctx.fillStyle = grad;
                ctx.fillRect(0, groundY - 80, width, 80);

                // Ambient rising bubbles
                sewerBubbles.forEach(b => {
                    ctx.beginPath();
                    ctx.arc(b.x % width, b.y, b.r, 0, Math.PI * 2);
                    ctx.fillStyle = `rgba(132, 204, 22, ${b.alpha})`;
                    ctx.fill();
                });

                // Elevated metal sewer catwalks
                platforms.forEach(plat => {
                    ctx.fillStyle = '#26382d';
                    ctx.fillRect(plat.x, plat.y, plat.w, plat.h);
                    ctx.fillStyle = '#4ade80';
                    ctx.fillRect(plat.x, plat.y, plat.w, 3);
                    ctx.strokeStyle = '#090e0b';
                    ctx.lineWidth = 2;
                    ctx.strokeRect(plat.x, plat.y, plat.w, plat.h);
                });

                // Sewer Floor & Toxic Sludge Trench
                ctx.fillStyle = '#1f2e24';
                ctx.fillRect(0, groundY, width, height - groundY);
                ctx.fillStyle = '#39ff14';
                ctx.fillRect(0, groundY, width, 4);
            }

            function drawPickleRick() {
                if (player.invulnTimer > 0 && Math.floor(frameCount / 3) % 2 === 0) {
                    return; // Invulnerability blink
                }

                ctx.save();
                ctx.translate(player.x + player.w / 2, player.y + player.h / 2);
                ctx.scale(player.facing, 1);

                const legSwing = Math.sin(player.walkCycle) * 7;

                // 0. Glowing Rat-Brain Backpack
                ctx.fillStyle = '#f472b6';
                ctx.strokeStyle = '#831843';
                ctx.lineWidth = 2;
                ctx.beginPath();
                ctx.arc(-14, -4, 7, 0, Math.PI * 2);
                ctx.fill();
                ctx.stroke();

                // 1. Rat-Limb Exosuit Legs
                ctx.strokeStyle = '#9ca3af';
                ctx.lineWidth = 4;
                ctx.lineCap = 'round';
                ctx.beginPath();
                ctx.moveTo(-6, 16);
                ctx.lineTo(-8 - legSwing, 30);
                ctx.moveTo(6, 16);
                ctx.lineTo(8 + legSwing, 30);
                ctx.stroke();

                // 2. Pickle Body
                ctx.fillStyle = '#65a30d';
                ctx.strokeStyle = '#1a2e05';
                ctx.lineWidth = 3;
                ctx.beginPath();
                ctx.ellipse(0, -2, 14, 26, 0, 0, Math.PI * 2);
                ctx.fill();
                ctx.stroke();

                // Pickle warts/bumps
                ctx.fillStyle = '#4d7c0f';
                ctx.beginPath();
                ctx.arc(-6, -14, 2.5, 0, Math.PI * 2);
                ctx.arc(6, 10, 2.8, 0, Math.PI * 2);
                ctx.arc(-5, 14, 2, 0, Math.PI * 2);
                ctx.fill();

                // Exosuit chest harness straps
                ctx.strokeStyle = '#374151';
                ctx.lineWidth = 3;
                ctx.beginPath();
                ctx.moveTo(-13, -4);
                ctx.lineTo(13, -4);
                ctx.moveTo(-12, 8);
                ctx.lineTo(12, 8);
                ctx.stroke();

                // 3. Shoulder AA-Battery Laser Cannon (aimed ~14 degrees downward toward ground mice)
                ctx.save();
                ctx.translate(0, -16);
                ctx.rotate(0.24);
                ctx.fillStyle = '#0284c7';
                ctx.fillRect(-10, -4, 19, 8);
                ctx.fillStyle = '#f59e0b'; // Copper AA battery tip
                ctx.fillRect(9, -3, 5, 6);
                ctx.restore();

                // 4. Rick's Iconic Unibrow, Eyes & Grimacing Mouth
                ctx.strokeStyle = '#7dd3fc';
                ctx.lineWidth = 3.5;
                ctx.beginPath();
                ctx.moveTo(-4, -15);
                ctx.quadraticCurveTo(3, -12, 10, -15);
                ctx.stroke();

                // Eyes
                ctx.fillStyle = '#ffffff';
                ctx.beginPath();
                ctx.arc(0, -10, 4, 0, Math.PI * 2);
                ctx.arc(8, -10, 4, 0, Math.PI * 2);
                ctx.fill();
                ctx.fillStyle = '#000000';
                ctx.beginPath();
                ctx.arc(1, -10, 1.3, 0, Math.PI * 2);
                ctx.arc(9, -10, 1.3, 0, Math.PI * 2);
                ctx.fill();

                // Grimace mouth
                ctx.fillStyle = '#fef08a';
                ctx.fillRect(-2, -2, 11, 4);

                // 5. Rat-Claw Arm & Slash Arc
                ctx.strokeStyle = '#d1d5db';
                ctx.lineWidth = 3.5;
                ctx.beginPath();
                ctx.moveTo(4, 2);
                ctx.lineTo(18, player.slashTimer > 0 ? -8 : 6);
                ctx.stroke();

                if (player.slashTimer > 0) {
                    const reach = 54 + (player.clawLevel - 1) * 16;
                    ctx.strokeStyle = '#fb923c';
                    ctx.lineWidth = 5;
                    ctx.beginPath();
                    ctx.arc(10, 0, reach * 0.75, -Math.PI * 0.42, Math.PI * 0.42);
                    ctx.stroke();

                    ctx.strokeStyle = '#fef08a';
                    ctx.lineWidth = 2.5;
                    ctx.beginPath();
                    ctx.arc(10, 0, reach * 0.62, -Math.PI * 0.36, Math.PI * 0.36);
                    ctx.stroke();
                }

                ctx.restore();
            }

            function drawEnemies() {
                enemies.forEach(en => {
                    ctx.save();
                    ctx.translate(en.x + en.w / 2, en.y + en.h / 2);
                    ctx.scale(en.facing, 1);

                    if (en.hitFlash > 0) {
                        ctx.fillStyle = '#ffffff';
                        ctx.fillRect(-en.w / 2, -en.h / 2, en.w, en.h);
                        ctx.restore();
                        return;
                    }

                    if (en.type === 'rat') {
                        // Sewer Mouse / Rat
                        ctx.fillStyle = '#78716c';
                        ctx.strokeStyle = '#1c1917';
                        ctx.lineWidth = 2.5;
                        ctx.beginPath();
                        ctx.ellipse(0, 2, 20, 12, 0, 0, Math.PI * 2);
                        ctx.fill();
                        ctx.stroke();

                        // Pink tail
                        ctx.strokeStyle = '#f472b6';
                        ctx.lineWidth = 3;
                        ctx.beginPath();
                        ctx.moveTo(-18, 4);
                        ctx.quadraticCurveTo(-30, -4 + Math.sin(frameCount * 0.25) * 5, -34, 6);
                        ctx.stroke();

                        // Ear & Glowing Red Eye
                        ctx.fillStyle = '#fda4af';
                        ctx.beginPath();
                        ctx.arc(8, -9, 5, 0, Math.PI * 2);
                        ctx.fill();
                        ctx.fillStyle = '#ef4444';
                        ctx.beginPath();
                        ctx.arc(13, -1, 2.5, 0, Math.PI * 2);
                        ctx.fill();
                    } else if (en.type === 'roach') {
                        // Mutant Cockroach
                        ctx.fillStyle = '#7c2d12';
                        ctx.strokeStyle = '#431407';
                        ctx.lineWidth = 2.5;
                        ctx.beginPath();
                        ctx.ellipse(0, 2, 19, 13, 0, 0, Math.PI * 2);
                        ctx.fill();
                        ctx.stroke();

                        // Antennae
                        ctx.strokeStyle = '#fdba74';
                        ctx.lineWidth = 2;
                        ctx.beginPath();
                        ctx.moveTo(15, -4);
                        ctx.lineTo(27, -14);
                        ctx.moveTo(15, 0);
                        ctx.lineTo(27, -6);
                        ctx.stroke();

                        // Toxic green eyes
                        ctx.fillStyle = '#a3e635';
                        ctx.beginPath();
                        ctx.arc(13, -2, 3, 0, Math.PI * 2);
                        ctx.fill();
                    } else {
                        // Agency Operative
                        ctx.fillStyle = '#1e293b';
                        ctx.strokeStyle = '#0f172a';
                        ctx.lineWidth = 2.5;
                        ctx.fillRect(-13, -12, 26, 36);
                        ctx.strokeRect(-13, -12, 26, 36);

                        // Head & Tactical Visor
                        ctx.fillStyle = '#fed7aa';
                        ctx.beginPath();
                        ctx.arc(0, -20, 10, 0, Math.PI * 2);
                        ctx.fill();
                        ctx.fillStyle = '#ef4444';
                        ctx.fillRect(2, -23, 9, 4);

                        // Pistol/Rifle
                        ctx.fillStyle = '#475569';
                        ctx.fillRect(4, -2, 20, 5);
                    }

                    ctx.restore();

                    // Health bar above damaged enemy
                    if (en.hp < en.maxHp) {
                        const barW = en.w;
                        const pct = Math.max(0, en.hp / en.maxHp);
                        ctx.fillStyle = '#000';
                        ctx.fillRect(en.x, en.y - 10, barW, 5);
                        ctx.fillStyle = '#ef4444';
                        ctx.fillRect(en.x, en.y - 10, barW * pct, 5);
                    }
                });
            }

            function drawProjectilesAndPickups() {
                // Downward-Angled Shoulder Laser Beams
                projectiles.forEach(p => {
                    ctx.save();
                    ctx.translate(p.x + p.w / 2, p.y + p.h / 2);
                    ctx.rotate((p.facing || 1) * (p.angle || 0));
                    ctx.shadowColor = '#22d3ee';
                    ctx.shadowBlur = 14;
                    ctx.fillStyle = '#ecfeff';
                    ctx.fillRect(-p.w / 2, -4, p.w, 8);
                    ctx.strokeStyle = '#06b6d4';
                    ctx.lineWidth = 2;
                    ctx.strokeRect(-p.w / 2, -4, p.w, 8);
                    ctx.restore();
                });

                // Agency Agent Bullets
                enemyProjectiles.forEach(ep => {
                    ctx.save();
                    ctx.fillStyle = '#fb7185';
                    ctx.shadowColor = '#e11d48';
                    ctx.shadowBlur = 8;
                    ctx.fillRect(ep.x, ep.y, ep.w, ep.h);
                    ctx.restore();
                });

                // Scrap Gears & Serum Vials
                pickups.forEach(p => {
                    ctx.save();
                    ctx.translate(p.x, p.y);
                    if (p.type === 'scrap') {
                        ctx.fillStyle = '#f59e0b';
                        ctx.strokeStyle = '#78350f';
                        ctx.lineWidth = 2;
                        ctx.beginPath();
                        ctx.arc(0, 0, p.r, 0, Math.PI * 2);
                        ctx.fill();
                        ctx.stroke();
                        ctx.fillStyle = '#fef08a';
                        ctx.beginPath();
                        ctx.arc(0, 0, 3, 0, Math.PI * 2);
                        ctx.fill();
                    } else {
                        ctx.fillStyle = '#22c55e';
                        ctx.strokeStyle = '#052e16';
                        ctx.lineWidth = 2;
                        ctx.fillRect(-6, -9, 12, 18);
                        ctx.strokeRect(-6, -9, 12, 18);
                    }
                    ctx.restore();
                });

                // Particles
                particles.forEach(pt => {
                    ctx.fillStyle = pt.color;
                    ctx.beginPath();
                    ctx.arc(pt.x, pt.y, pt.r, 0, Math.PI * 2);
                    ctx.fill();
                });

                // Floating Combat Text
                ctx.font = '900 16px "Rubik", sans-serif';
                ctx.textAlign = 'center';
                floatingTexts.forEach(ft => {
                    ctx.fillStyle = '#000';
                    ctx.fillText(ft.text, ft.x + 1, ft.y + 1);
                    ctx.fillStyle = ft.color;
                    ctx.fillText(ft.text, ft.x, ft.y);
                });
            }

            function render() {
                ctx.save();
                if (screenShake > 0) {
                    const sx = (Math.random() - 0.5) * screenShake * 2;
                    const sy = (Math.random() - 0.5) * screenShake * 2;
                    ctx.translate(sx, sy);
                }

                drawSewerBackground();
                drawEnemies();
                drawPickleRick();
                drawProjectilesAndPickups();

                ctx.restore();
            }

            function gameLoop() {
                update();
                render();
                requestAnimationFrame(gameLoop);
            }

            // ----------------------------------------------------------------------
            // 10. HUD, PAUSE & SCREEN STATE TRANSITIONS
            // ----------------------------------------------------------------------
            function updateHUD() {
                document.getElementById('hp-fill').style.width = `${Math.max(0, (player.hp / player.maxHp) * 100)}%`;
                document.getElementById('energy-fill').style.width = `${Math.max(0, (player.energy / player.maxEnergy) * 100)}%`;
                document.getElementById('scrap-val').textContent = scrap;
                document.getElementById('wave-val').textContent = wave;
                document.getElementById('score-val').textContent = score;

                const comboBadge = document.getElementById('combo-badge');
                if (combo >= 2) {
                    comboBadge.textContent = `${combo}X COMBO!`;
                    comboBadge.classList.add('active');
                } else {
                    comboBadge.classList.remove('active');
                }
            }

            function hideAllOverlays() {
                document.getElementById('start-screen').classList.add('hidden');
                document.getElementById('upgrade-screen').classList.add('hidden');
                document.getElementById('gameover-screen').classList.add('hidden');
                document.getElementById('pause-screen').classList.add('hidden');
            }

            function togglePause() {
                if (gameState === STATE.PLAYING) {
                    gameState = STATE.PAUSED;
                    input.touchLeft = false;
                    input.touchRight = false;
                    document.getElementById('pause-screen').classList.remove('hidden');
                } else if (gameState === STATE.PAUSED) {
                    gameState = STATE.PLAYING;
                    document.getElementById('pause-screen').classList.add('hidden');
                }
            }

            function startGame(e) {
                if (e && e.cancelable) {
                    e.preventDefault();
                }
                if (gameState === STATE.PLAYING) return;

                // Safely unlock Web Audio without ever blocking startGame
                sfx.init();

                resizeCanvas();
                score = 0;
                scrap = 0;
                combo = 0;
                enemies = [];
                projectiles = [];
                enemyProjectiles = [];
                pickups = [];
                particles = [];
                floatingTexts = [];
                input.touchLeft = false;
                input.touchRight = false;

                player.reset();
                hideAllOverlays();

                gameState = STATE.PLAYING;
                startWave(1);
            }

            function openUpgradeShop() {
                gameState = STATE.SHOP;
                input.touchLeft = false;
                input.touchRight = false;
                padState.shopSelectedIndex = 0;
                refreshShopUI();
                updateShopSelectionHighlight();
                document.getElementById('upgrade-screen').classList.remove('hidden');
            }

            function refreshShopUI() {
                document.getElementById('shop-scrap').textContent = scrap;

                const clawCost = 15 + (player.clawLevel - 1) * 10;
                const laserCost = 20 + (player.laserLevel - 1) * 12;
                const thrusterCost = 16 + (player.thrusterLevel - 1) * 10;
                const serumCost = 12;

                document.getElementById('lvl-claw').textContent = player.clawLevel;
                document.getElementById('cost-claw').textContent = `${clawCost} ⚙️`;
                document.getElementById('upg-claw').classList.toggle('disabled', scrap < clawCost);

                document.getElementById('lvl-laser').textContent = player.laserLevel;
                document.getElementById('cost-laser').textContent = `${laserCost} ⚙️`;
                document.getElementById('upg-laser').classList.toggle('disabled', scrap < laserCost);

                document.getElementById('lvl-thruster').textContent = player.thrusterLevel;
                document.getElementById('cost-thruster').textContent = `${thrusterCost} ⚙️`;
                document.getElementById('upg-thruster').classList.toggle('disabled', scrap < thrusterCost);

                document.getElementById('cost-serum').textContent = `${serumCost} ⚙️`;
                document.getElementById('upg-serum').classList.toggle('disabled', scrap < serumCost);
            }

            function triggerGameOver() {
                gameState = STATE.GAMEOVER;
                input.touchLeft = false;
                input.touchRight = false;

                if (score > highScore) {
                    highScore = score;
                    try {
                        localStorage.setItem(STORAGE_KEY, String(highScore));
                    } catch (e) {}
                }

                document.getElementById('final-score').textContent = score;
                document.getElementById('final-wave').textContent = wave;
                document.getElementById('high-score').textContent = highScore;

                const quotes = [
                    '"I\'m drying out in here, Morty!"',
                    '"Solenya needs more brine!"',
                    '"They had anti-pickle lasers!"'
                ];
                document.getElementById('gameover-quote').textContent = quotes[Math.floor(Math.random() * quotes.length)];
                document.getElementById('gameover-screen').classList.remove('hidden');
            }

            // ----------------------------------------------------------------------
            // 11. RELIABLE ANDROID TOUCH & CLICK LISTENERS FOR ALL MENUS
            // ----------------------------------------------------------------------
            function bindTapAction(element, handler) {
                if (!element) return;
                element.addEventListener('touchstart', (e) => {
                    if (e.cancelable) e.preventDefault();
                    e.stopPropagation();
                    handler(e);
                }, { passive: false });

                element.addEventListener('pointerdown', (e) => {
                    if (e.pointerType === 'touch') return;
                    handler(e);
                });

                element.addEventListener('click', (e) => {
                    handler(e);
                });
            }

            // Start Screen: tap button or anywhere on overlay to launch immediately
            const startScreenEl = document.getElementById('start-screen');
            const startBtnEl = document.getElementById('start-btn');
            bindTapAction(startBtnEl, startGame);
            bindTapAction(startScreenEl, startGame);

            // Pause & Game Over Buttons
            bindTapAction(document.getElementById('pause-btn'), togglePause);
            bindTapAction(document.getElementById('resume-btn'), togglePause);
            bindTapAction(document.getElementById('pause-restart-btn'), startGame);
            bindTapAction(document.getElementById('restart-btn'), startGame);

            // Next Wave Button in Upgrade Shop
            bindTapAction(document.getElementById('next-wave-btn'), () => {
                if (gameState !== STATE.SHOP) return;
                sfx.init();
                document.getElementById('upgrade-screen').classList.add('hidden');
                gameState = STATE.PLAYING;
                startWave(wave + 1);
            });

            // Upgrade Shop Cards
            bindTapAction(document.getElementById('upg-claw'), () => {
                padState.shopSelectedIndex = 0;
                updateShopSelectionHighlight();
                const cost = 15 + (player.clawLevel - 1) * 10;
                if (scrap >= cost) {
                    scrap -= cost;
                    player.clawLevel++;
                    sfx.pickup();
                    refreshShopUI();
                    updateHUD();
                }
            });

            bindTapAction(document.getElementById('upg-laser'), () => {
                padState.shopSelectedIndex = 1;
                updateShopSelectionHighlight();
                const cost = 20 + (player.laserLevel - 1) * 12;
                if (scrap >= cost) {
                    scrap -= cost;
                    player.laserLevel++;
                    sfx.pickup();
                    refreshShopUI();
                    updateHUD();
                }
            });

            bindTapAction(document.getElementById('upg-thruster'), () => {
                padState.shopSelectedIndex = 2;
                updateShopSelectionHighlight();
                const cost = 16 + (player.thrusterLevel - 1) * 10;
                if (scrap >= cost) {
                    scrap -= cost;
                    player.thrusterLevel++;
                    sfx.pickup();
                    refreshShopUI();
                    updateHUD();
                }
            });

            bindTapAction(document.getElementById('upg-serum'), () => {
                padState.shopSelectedIndex = 3;
                updateShopSelectionHighlight();
                const cost = 12;
                if (scrap >= cost) {
                    scrap -= cost;
                    player.maxHp += 15;
                    player.hp = Math.min(player.maxHp, player.hp + 50);
                    sfx.pickup();
                    refreshShopUI();
                    updateHUD();
                }
            });

            // Mute Toggle Button
            bindTapAction(document.getElementById('mute-btn'), () => {
                sfx.init();
                const muted = sfx.toggleMute();
                document.getElementById('mute-btn').textContent = muted ? '🔇' : '🔊';
            });

            // Start render loop once DOM is ready
            window.addEventListener('load', () => {
                resizeCanvas();
                updateHUD();
                requestAnimationFrame(gameLoop);
            });
        })();
    </script>
</body>
</html>
```
