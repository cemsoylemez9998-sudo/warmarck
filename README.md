<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>Warmarck</title>
    <script src="https://cdn.tailwindcss.com/3.4.17"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Playfair+Display:wght@700;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #070d18;
            color: #e2e8f0;
            overflow: hidden;
            user-select: none;
        }
        .font-serif-news { font-family: 'Playfair Display', serif; }

        @keyframes newspaperEnter {
            0% { opacity: 0; transform: translateY(75px) scale(0.86) rotate(-1.8deg); }
            65% { opacity: 1; transform: translateY(-6px) scale(1.015) rotate(0.4deg); }
            100% { opacity: 1; transform: translateY(0) scale(1) rotate(0deg); }
        }
        .animate-newspaper {
            animation: newspaperEnter 0.6s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }
        @keyframes modalPop {
            0% { opacity: 0; transform: scale(0.95); }
            100% { opacity: 1; transform: scale(1); }
        }
        .animate-modal { animation: modalPop 0.22s ease-out forwards; }

        @keyframes dashMove {
            to { stroke-dashoffset: -24; }
        }
        .war-line {
            stroke: #f43f5e;
            stroke-width: 2.6;
            stroke-dasharray: 6 6;
            fill: none;
            animation: dashMove 1.1s linear infinite;
            filter: drop-shadow(0 0 4px rgba(244, 63, 94, 0.8));
            pointer-events: none;
        }
        .ally-line {
            stroke: #38bdf8;
            stroke-width: 1.5;
            stroke-dasharray: 4 5;
            fill: none;
            opacity: 0.7;
            pointer-events: none;
        }

        #map-container { cursor: grab; touch-action: none; }
        #map-container:active { cursor: grabbing; }
        #map-svg {
            shape-rendering: geometricPrecision;
            text-rendering: geometricPrecision;
            image-rendering: high-quality;
        }
        #map-container.is-interacting .country-path {
            transition: none !important;
            filter: none !important;
            pointer-events: none !important;
        }
        .country-path {
            stroke: #09111f;
            stroke-width: 0.28;
            stroke-opacity: 0.85;
            stroke-linejoin: round;
            transition: fill 0.25s ease;
            cursor: pointer;
        }
        .country-path:hover {
            filter: brightness(1.18);
            stroke: #f8fafc;
            stroke-width: 0.42;
            stroke-opacity: 0.95;
        }
        .country-selected {
            stroke: #fbbf24 !important;
            stroke-width: 0.7 !important;
            stroke-opacity: 1 !important;
            filter: brightness(1.12);
        }
        .country-player {
            stroke: #34d399;
            stroke-width: 0.58;
            stroke-opacity: 0.95;
        }
        .country-label {
            pointer-events: none;
            font-weight: 700;
            fill: #f8fafc;
            text-anchor: middle;
            paint-order: stroke;
            stroke: rgba(15, 23, 42, 0.9);
            stroke-width: 2.8px;
            stroke-linejoin: round;
        }
        .map-grid { stroke: rgba(148, 163, 184, 0.06); stroke-width: 1; }
        .bg-land { fill: #161f2e; stroke: #233044; stroke-width: 0.9; }
        .bg-eu { fill: #1b283b; stroke: #0f172a; stroke-width: 1.0; stroke-linejoin: round; pointer-events: none; }
        .sea-label { fill: #3b6ea5; opacity: 0.55; font-weight: 700; letter-spacing: 3px; pointer-events: none; }

        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #0f172a; }
        ::-webkit-scrollbar-thumb { background: #334155; border-radius: 3px; }

        /* === LANDSCAPE BRONZE/CHARCOAL HUD === */
        .bronze-panel {
            background: rgba(21, 19, 17, 0.92);
            border: 1px solid rgba(180, 139, 88, 0.36);
            box-shadow: 0 8px 28px rgba(0, 0, 0, 0.55), inset 0 1px 0 rgba(255, 224, 178, 0.08);
            backdrop-filter: blur(8px);
        }
        .bronze-btn {
            background: rgba(34, 31, 28, 0.92);
            border: 1px solid rgba(180, 139, 88, 0.32);
            color: #e7e2da;
            transition: all 0.15s ease;
        }
        .bronze-btn:hover {
            background: rgba(54, 48, 41, 0.96);
            border-color: rgba(217, 170, 108, 0.68);
            color: #fff;
        }
        .bronze-btn-active {
            background: linear-gradient(180deg, rgba(180, 130, 62, 0.35), rgba(120, 84, 36, 0.45));
            border-color: rgba(245, 190, 102, 0.85);
            color: #fde68a;
        }
        .div-card {
            background: rgba(28, 26, 23, 0.95);
            border: 1px solid rgba(160, 135, 105, 0.28);
            transition: all 0.14s ease;
        }
        .div-card:hover {
            border-color: rgba(245, 190, 102, 0.65);
            background: rgba(38, 35, 30, 0.98);
        }
        .div-card-selected {
            border-color: #f59e0b !important;
            background: rgba(66, 48, 20, 0.62) !important;
            box-shadow: 0 0 0 1px rgba(245, 158, 11, 0.45), inset 0 0 14px rgba(245, 158, 11, 0.12);
        }
        .cephe-frame {
            box-shadow: inset 0 0 0 2px rgba(234, 88, 12, 0.55);
        }
        @keyframes cepheDash {
            to { stroke-dashoffset: -36; }
        }
        .cephe-arrow-anim {
            animation: cepheDash 1.1s linear infinite;
            will-change: stroke-dashoffset;
        }
        @keyframes radarPulse {
            0% { transform: scale(0.82); opacity: 0.75; }
            100% { transform: scale(1.75); opacity: 0; }
        }
        .cephe-pulse-ring {
            transform-box: fill-box;
            transform-origin: center;
            animation: radarPulse 1.6s ease-out infinite;
        }
        @keyframes floatDmg {
            0% { opacity: 1; transform: translateY(0px); }
            100% { opacity: 0; transform: translateY(-22px); }
        }
        .cephe-dmg-text {
            animation: floatDmg 1.15s ease-out forwards;
            pointer-events: none;
        }

        /* GPU hızlandırma: harita kaydırma & tümen hareketi için pürüzsüz çizim */
        #map-viewport { }
        .div-unit-g { will-change: transform; }

        /* === TELEFON YATAY (90° OTOMATİK DÖNDÜRME) & KOMPAKT OPTİMİZASYON === */
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            background: #0a0908;
            touch-action: none;
            -webkit-user-select: none;
            user-select: none;
        }
        #game-root {
            position: fixed;
            top: 0;
            left: 0;
            transform-origin: top left;
        }
        .ship-unit-g, .uav-unit-g {
            will-change: transform;
            pointer-events: none;
        }
        @keyframes wakePulse {
            0% { opacity: 0.55; transform: scaleX(0.9); }
            100% { opacity: 0.1; transform: scaleX(1.35); }
        }
        .ship-wake {
            transform-box: fill-box;
            transform-origin: center;
            animation: wakePulse 1.8s ease-out infinite;
        }
        @keyframes techPulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.65; }
        }
        .tech-active-badge {
            animation: techPulse 1.6s ease-in-out infinite;
        }
        /* === iPhone Safe-Area, Zero Overflow & Auto-Zoom Koruması === */
        html, body {
            position: fixed !important;
            inset: 0 !important;
            width: 100dvw !important;
            height: 100dvh !important;
            overflow: hidden !important;
            overscroll-behavior: none !important;
        }
        #game-root {
            position: fixed !important;
            overflow: hidden !important;
            box-sizing: border-box !important;
        }
        #country-search-input {
            font-size: 16px !important; /* iOS Safari otomatik yakınlaştırmayı engeller */
        }

        /* iPhone Yatay (Landscape: height <= 500px) — Hiç kaydırma yok, tüm butonlar görünür! */
        #game-root.is-compact-h header {
            top: max(10px, calc(env(safe-area-inset-top) + 4px)) !important;
            left: max(16px, calc(env(safe-area-inset-left) + 10px)) !important;
            gap: 3px !important;
            max-width: calc(100% - 76px - env(safe-area-inset-left) - env(safe-area-inset-right)) !important;
        }
        #game-root.is-compact-h #hud-top-bar {
            width: 184px !important;
            min-width: 184px !important;
            max-width: 184px !important;
            padding: 3px 6px !important;
            gap: 5px !important;
            border-radius: 10px !important;
            overflow-x: auto !important;
        }
        #game-root.is-compact-h #hud-flag {
            width: 26px !important;
            height: 20px !important;
            font-size: 13px !important;
        }
        #game-root.is-compact-h #hud-top-bar .text-xs,
        #game-root.is-compact-h #hud-top-bar .md\:text-sm {
            font-size: 10.5px !important;
            gap: 5px !important;
        }
        #game-root.is-compact-h #hud-time-bar {
            width: 184px !important;
            padding: 2px 4px !important;
            gap: 2px !important;
            border-radius: 10px !important;
        }
        #game-root.is-compact-h #hud-time-bar button {
            height: 22px !important;
            font-size: 10px !important;
        }
        #game-root.is-compact-h #hud-time-bar #btn-rt-toggle { width: 22px !important; }
        #game-root.is-compact-h #hud-time-bar #hud-date {
            font-size: 9.5px !important;
        }
        #game-root.is-compact-h #ordular-panel {
            top: max(92px, calc(env(safe-area-inset-top) + 84px)) !important;
            bottom: max(12px, calc(env(safe-area-inset-bottom) + 6px)) !important;
            left: max(16px, calc(env(safe-area-inset-left) + 10px)) !important;
            width: 184px !important;
            border-radius: 10px !important;
        }
        #game-root.is-compact-h #ordular-list {
            padding: 4px !important;
            gap: 3px !important;
        }
        #game-root.is-compact-h .div-card {
            padding: 4px 5px !important;
        }
        #game-root.is-compact-h #side-panel-drawer {
            top: max(12px, calc(env(safe-area-inset-top) + 6px)) !important;
            bottom: max(12px, calc(env(safe-area-inset-bottom) + 6px)) !important;
            right: max(56px, calc(env(safe-area-inset-right) + 46px)) !important;
            width: min(226px, 44%) !important;
            border-radius: 10px !important;
        }
        #game-root.is-compact-h #right-icon-rail {
            top: max(12px, calc(env(safe-area-inset-top) + 6px)) !important;
            bottom: max(12px, calc(env(safe-area-inset-bottom) + 6px)) !important;
            right: max(18px, calc(env(safe-area-inset-right) + 12px)) !important;
            gap: 2px !important;
            padding: 2px 0 !important;
        }
        #game-root.is-compact-h #right-icon-rail button {
            width: 26px !important;
            height: 26px !important;
            font-size: 11.5px !important;
            border-radius: 7px !important;
            flex-shrink: 0 !important;
        }
        #game-root.is-compact-h #country-select-screen {
            padding: 6px max(10px, env(safe-area-inset-left)) max(6px, env(safe-area-inset-bottom)) max(10px, env(safe-area-inset-right)) !important;
        }
        #game-root.is-compact-h #country-select-screen > div {
            padding: 10px 12px !important;
            max-height: 98% !important;
            height: 98% !important;
        }
        #game-root.is-compact-h #country-select-screen h1 {
            font-size: 20px !important;
            line-height: 1.15 !important;
        }
        #game-root.is-compact-h #country-select-screen p {
            display: none !important;
        }
        #game-root.is-compact-h #country-select-grid {
            flex: 1 1 0% !important;
            min-height: 0 !important;
            grid-template-columns: repeat(4, minmax(0, 1fr)) !important;
            gap: 6px !important;
        }

        /* iPhone Dikey (Portrait: width <= 520px) — Klavye dik ekrana tam uyumlu! */
        #game-root.is-portrait-m header {
            top: max(6px, env(safe-area-inset-top)) !important;
            left: max(6px, env(safe-area-inset-left)) !important;
            max-width: calc(100% - 48px - env(safe-area-inset-right)) !important;
        }
        #game-root.is-portrait-m #hud-top-bar {
            min-width: 0 !important;
            max-width: 100% !important;
            padding: 4px 7px !important;
            gap: 6px !important;
            overflow-x: auto !important;
        }
        #game-root.is-portrait-m #hud-time-bar {
            width: min(230px, 100%) !important;
        }
        #game-root.is-portrait-m #ordular-panel {
            top: auto !important;
            bottom: max(6px, env(safe-area-inset-bottom)) !important;
            left: max(6px, env(safe-area-inset-left)) !important;
            right: calc(46px + env(safe-area-inset-right)) !important;
            width: auto !important;
            max-height: 36% !important;
        }
        #game-root.is-portrait-m #side-panel-drawer {
            top: auto !important;
            bottom: max(6px, env(safe-area-inset-bottom)) !important;
            left: max(6px, env(safe-area-inset-left)) !important;
            right: calc(46px + env(safe-area-inset-right)) !important;
            width: auto !important;
            max-height: 55% !important;
        }
        #game-root.is-portrait-m #right-icon-rail {
            top: max(14px, calc(env(safe-area-inset-top) + 8px)) !important;
            bottom: max(14px, calc(env(safe-area-inset-bottom) + 8px)) !important;
            right: max(14px, calc(env(safe-area-inset-right) + 8px)) !important;
            gap: 3px !important;
        }
        #game-root.is-portrait-m #right-icon-rail button {
            width: 31px !important;
            height: 31px !important;
            font-size: 13px !important;
        }
        #game-root.is-portrait-m #country-select-screen {
            padding: max(8px, env(safe-area-inset-top)) 8px max(8px, env(safe-area-inset-bottom)) 8px !important;
        }
        #game-root.is-portrait-m #country-select-screen > div {
            padding: 12px !important;
            height: 96% !important;
            max-height: 96% !important;
        }
            .kb-key {
            min-width: 24px;
            height: 26px;
            padding: 0 5px;
            border-radius: 6px;
            background: #1e293b;
            border: 1px solid #475569;
            color: #f8fafc;
            font-size: 11px;
            font-weight: 700;
            line-height: 1;
            cursor: pointer;
        }
        .kb-key:active { background: #f59e0b; color: #0f172a; }
    
        button, [role="button"] { touch-action: manipulation; -webkit-tap-highlight-color: transparent; }
        #newspaper-modal button, #gs-modal button, #un-summit-modal button, #event-modal button { position: relative; z-index: 2; }
</style>
</head>
<body class="h-screen w-screen overflow-hidden bg-[#0a0908] text-stone-100 cephe-frame">
<div id="game-root" class="relative w-full h-full overflow-hidden bg-[#0a0908] cephe-frame">

    <!-- 1. ÜLKE SEÇİM EKRANI -->
    <div id="country-select-screen" class="absolute inset-0 z-50 bg-slate-950/95 backdrop-blur-md flex items-center justify-center p-3 sm:p-5 overflow-hidden">
        <div class="max-w-5xl w-full max-h-[92%] h-[92%] bg-slate-900 border border-slate-700/80 rounded-2xl shadow-2xl p-4 sm:p-6 flex flex-col overflow-hidden">
            <div class="text-center mb-3 shrink-0">
                <span class="inline-block px-3 py-0.5 rounded-full bg-amber-500/20 text-amber-400 text-[10px] font-bold tracking-widest uppercase mb-1.5">Büyük Strateji</span>
                <h1 class="text-2xl sm:text-4xl font-extrabold tracking-tight tracking-wide text-white">War<span class="text-amber-400">marck</span></h1>
                <p class="text-slate-400 mt-1 text-xs sm:text-sm max-w-2xl mx-auto">Dünya haritasındaki 220 ülke ve bölgeden birini seçin. Diplomasi, ekonomi ve stratejiyle dünyaya hükmedin.</p>
                <div class="mt-2.5 flex flex-wrap items-center justify-center gap-2">
                <div class="inline-flex flex-wrap items-center justify-center gap-1 bg-slate-950/70 border border-slate-700/80 rounded-full p-1">
                    <span id="lang-label" class="text-[10px] font-bold text-slate-400 uppercase tracking-wider pl-2 pr-1">Dil:</span>
                    <button type="button" id="lang-btn-tr" onclick="setGameLanguage('tr')" class="px-2.5 py-1 rounded-full text-[11px] font-extrabold cursor-pointer transition-all bg-sky-500 text-slate-950 shadow">TR</button>
                    <button type="button" id="lang-btn-en" onclick="setGameLanguage('en')" class="px-2.5 py-1 rounded-full text-[11px] font-extrabold cursor-pointer transition-all text-slate-300 hover:text-white">EN</button>
                    <button type="button" id="lang-btn-de" onclick="setGameLanguage('de')" class="px-2.5 py-1 rounded-full text-[11px] font-extrabold cursor-pointer transition-all text-slate-300 hover:text-white">DE</button>
                    <button type="button" id="lang-btn-it" onclick="setGameLanguage('it')" class="px-2.5 py-1 rounded-full text-[11px] font-extrabold cursor-pointer transition-all text-slate-300 hover:text-white">IT</button>
                    <button type="button" id="lang-btn-ru" onclick="setGameLanguage('ru')" class="px-2.5 py-1 rounded-full text-[11px] font-extrabold cursor-pointer transition-all text-slate-300 hover:text-white">RU</button>
                </div>
                <div class="inline-flex items-center gap-1.5 bg-slate-950/70 border border-slate-700/80 rounded-full p-1">
                    <span id="diff-label" class="text-[10px] font-bold text-slate-400 uppercase tracking-wider pl-2 pr-1">Zorluk:</span>
                    <button type="button" id="diff-btn-easy" onclick="setGameDifficulty('easy')" class="px-3 py-1 rounded-full text-[11px] font-extrabold cursor-pointer transition-all text-slate-300 hover:text-white">Kolay</button>
                    <button type="button" id="diff-btn-normal" onclick="setGameDifficulty('normal')" class="px-3 py-1 rounded-full text-[11px] font-extrabold cursor-pointer transition-all bg-amber-500 text-slate-950 shadow">Orta</button>
                    <button type="button" id="diff-btn-hard" onclick="setGameDifficulty('hard')" class="px-3 py-1 rounded-full text-[11px] font-extrabold cursor-pointer transition-all text-slate-300 hover:text-white">Zor</button>
                </div>
                <button type="button" id="start-tut-btn" onclick="openTutorial()" class="px-3.5 py-1.5 rounded-full text-[11px] font-extrabold cursor-pointer transition-all bg-amber-500/20 hover:bg-amber-500/35 border border-amber-400/70 text-amber-300 shadow">🎖️ Öğretici</button>
                </div>
                <div id="continue-save-container" class="hidden mt-2.5 flex flex-wrap items-center justify-center gap-2">
                    <button onclick="loadSavedGame()" class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-xs sm:text-sm shadow-lg shadow-emerald-600/20 transition-all cursor-pointer">
                        📂 Kayıtlı Oyunu Yükle (<span id="save-summary"></span>)
                    </button>
                    <button onclick="clearSave()" class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-rose-900/60 border border-slate-700 text-slate-300 hover:text-rose-200 text-xs font-semibold cursor-pointer">
                        Kaydı Sil
                    </button>
                </div>
            </div>
            <div class="mb-2 max-w-xl w-full mx-auto shrink-0">
                <div class="flex items-center gap-1.5">
                    <input id="country-search-input" type="text" oninput="filterCountrySelect(this.value)" placeholder="Ülke ara... (ör. Türkiye, Almanya)" class="flex-1 min-w-0 px-3 py-1.5 rounded-xl bg-slate-800 border border-slate-700 focus:border-amber-400 focus:outline-none text-xs sm:text-sm text-white placeholder-slate-400">
                    <button type="button" onclick="toggleLandscapeKeyboard()" title="Yatay Ekran İçi Klavyeyi Aç/Kapat" class="px-2.5 py-1.5 rounded-xl bg-amber-500/20 border border-amber-400/50 text-amber-200 text-xs font-bold shrink-0 cursor-pointer hover:bg-amber-500/30">⌨️ Yan Klavye</button>
                    <button type="button" onclick="clearSearchInput()" title="Aramayı Temizle" class="px-2 py-1.5 rounded-xl bg-slate-800 border border-slate-700 text-slate-300 text-xs font-bold shrink-0 cursor-pointer hover:bg-slate-700">✕</button>
                </div>
                <div id="landscape-kb" class="hidden mt-1.5 p-1.5 rounded-xl bg-slate-950/95 border border-amber-500/35 flex flex-col gap-1 select-none">
                    <div class="flex justify-center gap-0.5 flex-wrap">
                        <button type="button" onclick="kbType('E')" class="kb-key">E</button><button type="button" onclick="kbType('R')" class="kb-key">R</button><button type="button" onclick="kbType('T')" class="kb-key">T</button><button type="button" onclick="kbType('Y')" class="kb-key">Y</button><button type="button" onclick="kbType('U')" class="kb-key">U</button><button type="button" onclick="kbType('I')" class="kb-key">I</button><button type="button" onclick="kbType('O')" class="kb-key">O</button><button type="button" onclick="kbType('P')" class="kb-key">P</button><button type="button" onclick="kbType('Ğ')" class="kb-key">Ğ</button><button type="button" onclick="kbType('Ü')" class="kb-key">Ü</button>
                    </div>
                    <div class="flex justify-center gap-0.5 flex-wrap">
                        <button type="button" onclick="kbType('A')" class="kb-key">A</button><button type="button" onclick="kbType('S')" class="kb-key">S</button><button type="button" onclick="kbType('D')" class="kb-key">D</button><button type="button" onclick="kbType('F')" class="kb-key">F</button><button type="button" onclick="kbType('G')" class="kb-key">G</button><button type="button" onclick="kbType('H')" class="kb-key">H</button><button type="button" onclick="kbType('J')" class="kb-key">J</button><button type="button" onclick="kbType('K')" class="kb-key">K</button><button type="button" onclick="kbType('L')" class="kb-key">L</button><button type="button" onclick="kbType('Ş')" class="kb-key">Ş</button><button type="button" onclick="kbType('İ')" class="kb-key">İ</button>
                    </div>
                    <div class="flex justify-center gap-0.5 flex-wrap">
                        <button type="button" onclick="kbType('Z')" class="kb-key">Z</button><button type="button" onclick="kbType('C')" class="kb-key">C</button><button type="button" onclick="kbType('V')" class="kb-key">V</button><button type="button" onclick="kbType('B')" class="kb-key">B</button><button type="button" onclick="kbType('N')" class="kb-key">N</button><button type="button" onclick="kbType('M')" class="kb-key">M</button><button type="button" onclick="kbType('Ö')" class="kb-key">Ö</button><button type="button" onclick="kbType('Ç')" class="kb-key">Ç</button><button type="button" onclick="kbType(' ')" class="kb-key px-2.5">⎵</button><button type="button" onclick="kbBackspace()" class="kb-key px-2 bg-rose-900/70 border-rose-500/40">⌫</button>
                    </div>
                </div>
            </div>
            <div id="country-select-grid" class="flex-1 min-h-0 overflow-y-auto grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-2.5 p-1 pr-2 content-start"></div>
        </div>
    </div>

    <!-- 2. ÜST MENÜ (HUD) -->
    <header class="absolute top-2.5 left-2.5 z-30 flex flex-col gap-1.5 pointer-events-none select-none max-w-[calc(100%-56px)] items-start">
        <div id="hud-top-bar" class="bronze-panel rounded-xl px-2 py-1.5 flex flex-col gap-1 pointer-events-auto w-60 sm:w-64 overflow-hidden">
            <div class="flex items-center gap-1.5 min-w-0">
                <div id="hud-flag" class="w-7 h-5 rounded bg-stone-900 border border-amber-700/40 flex items-center justify-center text-sm shrink-0">🇹🇷</div>
                <h2 id="hud-country-name" class="font-extrabold text-stone-100 text-xs sm:text-sm truncate flex-1 min-w-0">Türkiye</h2>
                <span id="hud-power-pct" class="font-extrabold text-amber-300 text-[10px] shrink-0" title="Dünya Toprak Payı">%1.0</span>
                <span id="hud-rank" class="font-bold text-sky-300 text-[10px] bg-stone-900/80 border border-stone-700/60 px-1 py-0.2 rounded shrink-0" title="Dünya Sıralaması">#1</span>
            </div>
            <div class="grid grid-cols-4 gap-1 items-center text-[10px] sm:text-[11px] border-t border-amber-700/20 pt-1">
                <div class="flex items-center justify-center gap-0.5 rounded bg-stone-950/50 py-0.5" title="İstikrar / Halk Memnuniyeti">
                    <span>🙂</span>
                    <span id="hud-stability" class="font-bold text-stone-100">%82</span>
                </div>
                <button id="btn-budget" onclick="openBudgetModal()" title="Hazine & Net Gelir (Bütçe Panelini Aç)" class="flex flex-col items-center justify-center leading-none rounded bg-stone-950/50 hover:bg-stone-800/80 py-0.5 transition-all cursor-pointer col-span-2">
                    <span class="flex items-center gap-0.5 whitespace-nowrap"><span>💰</span><span id="hud-treasury" class="font-bold text-emerald-400">1200</span><span id="hud-net-delta" class="text-[9px] font-bold text-emerald-300">(+0)</span></span>
                </button>
                <button onclick="toggleOrdularPanel()" title="Toplam Ordu (Ordular Panelini Aç/Kapat)" class="flex items-center justify-center gap-0.5 rounded bg-stone-950/50 hover:bg-stone-800/80 py-0.5 transition-all cursor-pointer">
                    <span>👥</span>
                    <span id="hud-army" class="font-bold text-sky-300">185K</span>
                </button>
            </div>
            <span id="hud-oil" class="hidden">25</span>
            <span id="hud-regime" class="hidden"></span>
            <span id="hud-turn" class="hidden"></span>
            <span id="hud-oil-sub" class="hidden"></span>
        </div>

        <div class="flex items-center gap-1.5 pointer-events-auto flex-wrap">
            <button onclick="openGrandStrategyModal()" class="bronze-panel rounded-lg px-2 py-1 flex items-center gap-1 bg-amber-500/25 hover:bg-amber-500/40 border border-amber-400/70 text-amber-200 text-[10px] sm:text-[11px] font-extrabold shadow cursor-pointer"><span>🎖️</span><span>Strateji</span></button>
            <div id="hud-time-bar" class="bronze-panel rounded-xl px-1.5 py-1 flex items-center justify-between gap-1 w-60 sm:w-64">
                <div class="flex items-center gap-1 shrink-0">
                    <button id="btn-rt-toggle" onclick="toggleRealTime()" title="Gerçek Zamanlı Akışı Başlat / Duraklat" class="w-7 h-7 rounded-lg bronze-btn flex items-center justify-center text-xs font-bold cursor-pointer">▶</button>
                    <button id="btn-rt-speed" onclick="cycleRealTimeSpeed()" title="Oyun Hızını Değiştir" class="px-1.5 h-7 rounded-lg bronze-btn text-[11px] font-extrabold cursor-pointer">×1</button>
                    <button onclick="openCepheHelp()" title="Cephe Savaş Rehberi" class="w-6 h-7 rounded-lg bg-amber-400 hover:bg-amber-300 text-stone-950 font-black text-xs flex items-center justify-center cursor-pointer shadow">?</button>
                </div>
                <div class="px-1 flex items-center justify-center text-[11px] font-bold text-stone-100 whitespace-nowrap truncate">
                    <span id="hud-date">1 Ocak 2026</span>
                </div>
                <button onclick="endTurn()" title="Sonraki Aya Geç (Hızlı Tur)" class="px-1.5 h-7 rounded-lg bg-amber-600/80 hover:bg-amber-500 text-white text-[10px] font-bold flex items-center gap-0.5 cursor-pointer transition-all shrink-0">
                    <span>⏭</span><span class="hidden sm:inline">Ay</span>
                </button>
            </div>
            <button id="hud-research-pill" onclick="openTechModal()" title="Devam Eden Araştırma" class="hidden bronze-panel rounded-xl px-2.5 py-1.5 text-[11px] font-bold text-indigo-200 flex items-center gap-1.5 cursor-pointer hover:border-indigo-400/70 tech-active-badge"></button>
            <div id="cephe-active-banner" class="hidden bronze-panel rounded-xl px-2.5 py-1.5 text-[11px] font-bold text-amber-200 flex items-center gap-1.5">
                <span class="w-2 h-2 rounded-full bg-amber-400 animate-ping"></span>
                <span id="cephe-banner-text">Tümen seçildi — hedef düşman ülkeye tıkla</span>
            </div>
        </div>
    </header>

    <!-- 3. ANA ALAN: HARİTA + SAĞ PANEL -->
    <main class="absolute inset-0 w-full h-full overflow-hidden relative">
        <div id="map-container" class="flex-1 w-full h-full relative bg-[#081728] overflow-hidden">
            <!-- FLOATING SOL PANEL: ⚔ ORDULAR -->
            <div id="ordular-panel" class="hidden bronze-panel absolute left-2.5 top-[94px] bottom-2.5 w-60 sm:w-64 z-20 rounded-xl flex flex-col overflow-hidden transition-transform duration-200">
                <div class="px-3 py-2.5 border-b border-amber-700/25 flex items-center justify-between">
                    <div>
                        <div class="text-sm font-extrabold text-stone-100 flex items-center gap-1.5"><span>⚔</span><span>Ordular</span></div>
                        <div id="ordular-subtitle" class="text-[11px] text-stone-400 mt-0.5">0 tümen · 👥 0</div>
                    </div>
                    <button onclick="toggleOrdularPanel()" class="w-6 h-6 rounded-md bronze-btn text-xs flex items-center justify-center cursor-pointer" title="Gizle">✕</button>
                </div>
                <div class="px-2.5 py-1.5 border-b border-stone-800/80 flex items-center justify-center gap-1.5 text-[10px] font-bold text-amber-300/90 bg-stone-950/40">
                    <span>🤖</span><span>Otomatik Cephe & Saldırı Modu</span>
                </div>
                <div id="ordular-list" class="flex-1 overflow-y-auto p-2 flex flex-col gap-1.5"></div>
                <div class="p-2 border-t border-stone-800/80 bg-stone-950/60 flex flex-col gap-1.5">
                    <div id="ordular-queue-mini" class="hidden text-[10px] text-amber-300 font-bold text-center bg-amber-950/50 border border-amber-700/40 rounded-md py-0.5 px-1"></div>
                    <div class="grid grid-cols-2 gap-1.5">
                        <button onclick="openRecruitModal()" class="py-1.5 rounded-lg bg-emerald-800/85 hover:bg-emerald-700 border border-emerald-500/60 text-emerald-100 text-[11px] font-bold cursor-pointer transition-all flex items-center justify-center gap-1">⚔ <span>Ordu Bas</span></button>
                        <button onclick="buildFactory()" title="Ülkene yeni bir fabrika kur (+10 Vergi, +4 Ticaret) — 90 M$" class="py-1.5 rounded-lg bg-amber-800/80 hover:bg-amber-700 border border-amber-500/60 text-amber-100 text-[11px] font-bold cursor-pointer transition-all flex items-center justify-center gap-1">🏭 <span>Fabrika</span></button>
                    </div>
                </div>
            </div>

            <!-- SAĞ DİKEY İKON ARAÇ ÇUBUĞU -->
            <div id="right-icon-rail" class="absolute right-2.5 top-2.5 bottom-2.5 z-30 flex flex-col items-center gap-1.5 overflow-y-auto pointer-events-none">
                <button id="btn-grand-strategy" onclick="openGrandStrategyModal()" title="Strateji Merkezi" class="pointer-events-auto w-9 h-9 rounded-lg bg-amber-500/90 hover:bg-amber-400 border border-amber-200 text-slate-950 font-extrabold flex items-center justify-center text-base shadow-lg cursor-pointer shrink-0">🎖️</button>
                <button id="settings-btn" onclick="toggleSettingsDropdown(event)" title="Ayarlar" class="pointer-events-auto w-9 h-9 rounded-lg bronze-btn flex items-center justify-center text-base cursor-pointer shrink-0">⚙</button>

                <button onclick="zoomMap(1.25)" title="Yakınlaştır" class="pointer-events-auto w-9 h-9 rounded-lg bronze-btn flex items-center justify-center text-lg font-bold cursor-pointer">+</button>
                <button onclick="zoomMap(0.8)" title="Uzaklaştır" class="pointer-events-auto w-9 h-9 rounded-lg bronze-btn flex items-center justify-center text-lg font-bold cursor-pointer">−</button>
                <button onclick="resetMapView()" title="Haritayı Sıfırla" class="pointer-events-auto w-9 h-9 rounded-lg bronze-btn flex items-center justify-center text-sm cursor-pointer">⟲</button>

                <div class="w-6 h-px bg-amber-700/35 my-0.5"></div>

                <button id="rail-btn-ordular" onclick="toggleOrdularPanel()" title="Ordular & Cephe" class="pointer-events-auto w-9 h-9 rounded-lg bronze-btn-active border flex items-center justify-center text-base cursor-pointer">⚔</button>
                <button id="rail-btn-layers" onclick="toggleMapModePopover()" title="Harita Modları & Katmanlar" class="pointer-events-auto w-9 h-9 rounded-lg bronze-btn flex items-center justify-center text-base cursor-pointer">🗺</button>
                <button id="rail-btn-provinces" onclick="openProvincesModal(state.playerId)" title="Eyalet Yönetimi" class="pointer-events-auto w-9 h-9 rounded-lg bronze-btn flex items-center justify-center text-base cursor-pointer">🏙</button>
                <button id="rail-btn-inbox" onclick="openInboxModal()" title="Gelen Kutusu" class="pointer-events-auto relative w-9 h-9 rounded-lg bronze-btn flex items-center justify-center text-base cursor-pointer">
                    📬
                    <span id="rail-inbox-badge" class="hidden absolute -top-1 -right-1 min-w-[16px] h-4 px-1 rounded-full bg-rose-600 text-white text-[9px] font-bold flex items-center justify-center">0</span>
                </button>
                <button id="rail-btn-news" onclick="openNewspaper()" title="Warmarck Postası" class="pointer-events-auto relative w-9 h-9 rounded-lg bronze-btn flex items-center justify-center text-base cursor-pointer">
                    📰
                    <span id="rail-news-badge" class="hidden absolute -top-1 -right-1 w-4 h-4 rounded-full bg-rose-600 text-white text-[9px] font-bold flex items-center justify-center">!</span>
                </button>
                <button id="rail-btn-tech" onclick="openTechModal()" title="Teknoloji Ağacı" class="pointer-events-auto relative w-9 h-9 rounded-lg bronze-btn flex items-center justify-center text-base cursor-pointer">
                    🔬
                    <span id="hud-tech-count" class="absolute -bottom-1 -right-1 px-1 rounded-full bg-indigo-600 text-white text-[8px] font-bold">0/20</span>
                </button>
                <button onclick="openTimelineModal()" title="Bölgesel Zaman Çizelgesi" class="pointer-events-auto w-9 h-9 rounded-lg bronze-btn flex items-center justify-center text-base cursor-pointer">📜</button>
                <button id="rail-btn-leaderboard" onclick="openLeaderboardModal()" title="Liderlik Tablosu" class="pointer-events-auto w-9 h-9 rounded-lg bronze-btn flex items-center justify-center text-base cursor-pointer">🏆</button>
                <button onclick="openBudgetModal()" title="Bütçe & Ekonomi" class="pointer-events-auto w-9 h-9 rounded-lg bronze-btn flex items-center justify-center text-base cursor-pointer">📊</button>
                <button onclick="openSaveModal()" title="Kayıt & Yükleme Yöneticisi" class="pointer-events-auto w-9 h-9 rounded-lg bg-emerald-950/85 hover:bg-emerald-800 border border-emerald-500/50 text-emerald-200 flex items-center justify-center text-base cursor-pointer">💾</button>
                <button id="rail-btn-recruit" onclick="openRecruitModal()" title="Ordu Basma & Eğitim Merkezi" class="pointer-events-auto w-9 h-9 rounded-lg bg-emerald-900/80 hover:bg-emerald-800 border border-emerald-500/60 text-emerald-100 flex items-center justify-center text-base cursor-pointer">🏭</button>
                <button id="btn-rotate-toggle" onclick="toggleForceLandscape()" title="Yatay Ekran Modu (Oto / Kilit / Düz)" class="pointer-events-auto w-9 h-9 rounded-lg bronze-btn flex items-center justify-center text-sm cursor-pointer">🔄</button>
            </div>

            <!-- HARİTA MODU POPOVER -->
            <div id="map-mode-popover" class="hidden absolute right-14 top-20 z-40 bronze-panel rounded-xl p-2 flex flex-col gap-1 w-44 max-h-[85%] overflow-y-auto">
                <div class="flex items-center justify-between px-1.5 pt-0.5 pb-1 border-b border-stone-700/70 mb-0.5">
                    <span class="text-[10px] uppercase tracking-wider text-amber-300/90 font-bold">Harita Modu</span>
                    <button onclick="document.getElementById('map-mode-popover').classList.add('hidden')" class="w-5 h-5 rounded bronze-btn text-[10px] font-bold flex items-center justify-center cursor-pointer" title="Kapat">✕</button>
                </div>
                <button onclick="setMapMode('political')" id="mode-political" class="px-2.5 py-1.5 rounded-lg text-[11px] font-bold text-left bg-amber-500 text-slate-950 cursor-pointer transition-all">Siyasi</button>
                <button onclick="setMapMode('relations')" id="mode-relations" class="px-2.5 py-1.5 rounded-lg text-[11px] font-bold text-left text-slate-300 hover:bg-slate-800 cursor-pointer transition-all">İlişki</button>
                <button onclick="setMapMode('economy')" id="mode-economy" class="px-2.5 py-1.5 rounded-lg text-[11px] font-bold text-left text-slate-300 hover:bg-slate-800 cursor-pointer transition-all">Ekonomi</button>
                <button onclick="setMapMode('religion')" id="mode-religion" class="px-2.5 py-1.5 rounded-lg text-[11px] font-bold text-left text-slate-300 hover:bg-slate-800 cursor-pointer transition-all">Din</button>
                <button onclick="setMapMode('bloc')" id="mode-bloc" class="px-2.5 py-1.5 rounded-lg text-[11px] font-bold text-left text-slate-300 hover:bg-slate-800 cursor-pointer transition-all">Blok</button>
                <div class="h-px bg-stone-700/80 my-1"></div>
                <button onclick="toggleArmyBadges()" id="btn-army-badges" class="px-2.5 py-1.5 rounded-lg text-[11px] font-bold text-left text-rose-300 hover:bg-slate-800 cursor-pointer transition-all">⚔ Ordu Rozetleri</button>
                <button type="button" onclick="toggleProvinceBorders()" class="px-2.5 py-1.5 rounded-lg text-[11px] font-bold text-left text-amber-300 hover:bg-slate-800 cursor-pointer transition-all">🗺 Bölge Çizgileri (TR:15)</button>
            </div>

            <!-- ALT-ORTA DURUM ROZETLERİ & HARİTA LEJANTI -->
            <div class="absolute bottom-2.5 left-1/2 -translate-x-1/2 z-20 flex flex-wrap items-center justify-center gap-1.5 pointer-events-none">
                <div id="hud-war-badge" style="display:none!important;" class="hidden"></div>
                <div id="hud-debt-badge" class="hidden bronze-panel border-rose-600 text-rose-200 text-[11px] font-bold px-2.5 py-1 rounded-full flex items-center gap-1 pointer-events-auto">📉 Borç Krizi</div>
                <div id="hud-ci-badge" class="hidden bronze-panel border-cyan-500/60 text-cyan-300 text-[11px] font-bold px-2.5 py-1 rounded-full flex items-center gap-1 pointer-events-auto">🛡️ Karşı İstihbarat</div>
                <div id="map-legend" class="hidden bronze-panel rounded-full px-3 py-1 text-[10px] text-stone-200 flex items-center gap-2 pointer-events-auto"></div>
            </div>

            <!-- GELEN KUTUSU MODALI -->
            <div id="inbox-modal" class="hidden absolute inset-0 z-50 bg-slate-950/85 backdrop-blur-sm flex items-center justify-center p-3" onclick="backdropClose(event, 'inbox-modal')">
                <div class="bronze-panel rounded-2xl w-full max-w-xl max-h-[90%] flex flex-col overflow-hidden shadow-2xl">
                    <div class="px-4 py-3 bg-stone-950/80 border-b border-amber-700/35 flex items-center justify-between gap-2 shrink-0">
                        <div>
                            <h3 class="text-sm sm:text-base font-extrabold text-amber-300 flex items-center gap-1.5">📬 <span>Gelen Kutusu</span></h3>
                            <p class="text-[10px] sm:text-xs text-stone-400">Diplomatik yazışmalar, savaş raporları ve önemli uyarılar</p>
                        </div>
                        <div class="flex items-center gap-1.5 shrink-0">
                            <button onclick="clearInboxMessages()" class="px-2 py-1 rounded-lg bronze-btn text-[10px] font-bold cursor-pointer">Temizle</button>
                            <button onclick="closeModal('inbox-modal')" class="w-7 h-7 rounded-lg bg-rose-900/70 hover:bg-rose-800 border border-rose-500/50 text-white text-xs font-bold cursor-pointer" title="Kapat">✕</button>
                        </div>
                    </div>
                    <div id="inbox-list" class="p-3 overflow-y-auto flex-1 space-y-2 text-xs"></div>
                </div>
            </div>

            <!-- SAVAŞ ZAFERİ / ANTLAŞMA SEÇİM MODALI -->
            <div id="victory-choice-modal" class="hidden absolute inset-0 z-50 bg-slate-950/90 backdrop-blur-sm flex items-center justify-center p-3">
                <div class="bronze-panel rounded-2xl w-full max-w-lg max-h-[92%] flex flex-col overflow-hidden shadow-2xl border-amber-500/60">
                    <div class="px-4 py-3 bg-amber-950/40 border-b border-amber-500/40 flex items-center justify-between gap-2 shrink-0">
                        <div class="flex items-center gap-2">
                            <span id="vc-flag" class="text-3xl">🏆</span>
                            <div>
                                <h3 id="vc-title" class="text-sm sm:text-base font-extrabold text-amber-300">Zafer! Barış Şartlarını Seç</h3>
                                <p id="vc-sub" class="text-[11px] text-stone-300">Düşman direnişi kırıldı — ne yapmak istiyorsun?</p>
                            </div>
                        </div>
                    </div>
                    <div id="vc-choices" class="p-3.5 overflow-y-auto flex-1 space-y-2"></div>
                </div>
            </div>

            <!-- ORDU BASMA & EĞİTİM MERKEZİ MODALI -->
            <div id="recruit-modal" class="hidden absolute inset-0 z-50 bg-slate-950/85 backdrop-blur-sm flex items-center justify-center p-3" onclick="backdropClose(event, 'recruit-modal')">
                <div class="bronze-panel rounded-2xl w-full max-w-3xl max-h-[92%] flex flex-col overflow-hidden shadow-2xl">
                    <div class="px-4 py-3 bg-stone-950/80 border-b border-amber-700/35 flex items-center justify-between gap-2 shrink-0">
                        <div>
                            <h3 class="text-sm sm:text-base font-extrabold text-amber-300 flex items-center gap-1.5">🏭 <span>Ordu Basma & Eğitim Merkezi</span></h3>
                            <p id="recruit-sub" class="text-[10px] sm:text-xs text-stone-400">Birim türü ve çıkış eyaleti seç • Eğitim gerçek zamanlı günlere göre ilerler</p>
                        </div>
                        <button onclick="closeModal('recruit-modal')" class="w-7 h-7 rounded-lg bronze-btn text-xs font-bold cursor-pointer shrink-0">✕</button>
                    </div>
                    <div class="p-3 sm:p-4 overflow-y-auto flex-1 space-y-3">
                        <div class="flex flex-wrap items-center justify-between gap-2 bg-stone-900/90 border border-stone-700/70 rounded-xl px-3 py-2 text-xs">
                            <div class="flex items-center gap-2">
                                <span class="text-stone-400">Çıkış Eyaleti:</span>
                                <select id="recruit-prov-select" onchange="renderRecruitModal()" class="bg-stone-950 border border-amber-700/40 rounded-lg px-2 py-1 text-stone-100 text-xs font-semibold focus:outline-none"></select>
                            </div>
                            <div class="flex items-center gap-3">
                                <span class="text-emerald-300 font-bold">💰 Hazine: <span id="recruit-treasury">0</span> M$</span>
                                <span class="text-sky-300 font-bold">⚔️ Ordu: <span id="recruit-army">0</span>K</span>
                            </div>
                        </div>

                        <div id="recruit-units-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5"></div>

                        <div class="bg-stone-950/70 border border-stone-800 rounded-xl p-3">
                            <div class="text-xs font-extrabold text-amber-300 mb-2 flex items-center justify-between">
                                <span>⏳ Aktif Eğitim Kuyruğu</span>
                                <span id="recruit-queue-count" class="text-[10px] text-stone-400">0 birim</span>
                            </div>
                            <div id="recruit-queue-list" class="space-y-1.5 text-xs"></div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- CEPHE YARDIM MODALI -->
            <div id="cephe-help-modal" class="hidden absolute inset-0 z-50 bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-4" onclick="backdropClose(event, 'cephe-help-modal')">
                <div class="bronze-panel rounded-2xl max-w-md w-full p-5 space-y-3">
                    <div class="flex items-center justify-between border-b border-stone-700/80 pb-2">
                        <h3 class="text-base font-extrabold text-amber-300">⚔ Cephe & Yatay Komuta Rehberi</h3>
                        <button onclick="closeModal('cephe-help-modal')" class="w-7 h-7 rounded-lg bronze-btn text-xs font-bold cursor-pointer">✕</button>
                    </div>
                    <ul class="text-xs text-stone-200 space-y-2 leading-relaxed">
                        <li><b class="text-amber-300">1. Cepheye Sür:</b> Sol paneldeki <b>Ordular</b> listesinden tümen seç (veya <b>Tümü</b>'ne bas), ardından haritada bir <b>düşman ülkeye</b> tıkla. Tümenlerin tek bir hat hâlinde sınırdan ilerler!</li>
                        <li><b class="text-emerald-300">2. Sınırdan Bitişik İlerleyiş:</b> Ordular ayrı ayrı bölgelere dağılmaz; en yakın sınır eyaletinden başlayıp her fetih sonrası bir sonraki bitişik eyalete geçer.</li>
                        <li><b class="text-rose-300">3. Akıcı Gerçek Zamanlı Savaş:</b> Üstteki <b>▶</b> tuşuyla akışı başlat (<b>×1 / ×2 / ×4</b>). Karar kartı veya gazete açıldığında oyun otomatik duraklatılır.</li>
                        <li><b class="text-sky-300">4. Sağ İkon Çubuğu:</b> Harita modları, eyaletler, gazete, teknoloji, zaman çizelgesi ve liderlik tablosu sağdaki ikonlardadır.</li>
                    </ul>
                    <button onclick="closeModal('cephe-help-modal')" class="w-full py-2 rounded-xl bg-amber-500 hover:bg-amber-400 text-stone-950 font-bold text-xs cursor-pointer">Anladım, Cepheye!</button>
                </div>
            </div>

            <!-- Detaylı SVG Harita -->
            <svg id="map-svg" viewBox="0 0 2000 857" class="w-full h-full" preserveAspectRatio="xMidYMid meet">
                <defs>
                    <radialGradient id="seaGrad" cx="52%" cy="46%" r="72%">
                        <stop offset="0%" stop-color="#0d2847"/>
                        <stop offset="100%" stop-color="#05101d"/>
                    </radialGradient>
                </defs>

                <g id="map-viewport">
                    <rect x="-1200" y="-800" width="4400" height="2500" fill="url(#seaGrad)"/>

                    <g id="grid-layer">
                        <line x1="0" y1="200" x2="2000" y2="200" class="map-grid"/>
                        <line x1="0" y1="428" x2="2000" y2="428" class="map-grid"/>
                        <line x1="0" y1="650" x2="2000" y2="650" class="map-grid"/>
                        <line x1="400" y1="0" x2="400" y2="857" class="map-grid"/>
                        <line x1="800" y1="0" x2="800" y2="857" class="map-grid"/>
                        <line x1="1000" y1="0" x2="1000" y2="857" class="map-grid"/>
                        <line x1="1200" y1="0" x2="1200" y2="857" class="map-grid"/>
                        <line x1="1600" y1="0" x2="1600" y2="857" class="map-grid"/>
                    </g>

                    <text x="155" y="455" class="sea-label" font-size="28">PASİFİK OKYANUSU</text>
                    <text x="1800" y="455" class="sea-label" font-size="22">PASİFİK</text>
                    <text x="725" y="340" class="sea-label" font-size="24">ATLANTİK</text>
                    <text x="805" y="655" class="sea-label" font-size="20">GÜNEY ATLANTİK</text>
                    <text x="1370" y="595" class="sea-label" font-size="24">HİNT OKYANUSU</text>
                    <text x="1080" y="274" class="sea-label" font-size="11">AKDENİZ</text>
                    <text x="1182" y="218" class="sea-label" font-size="8.5">KARADENİZ</text>
                    <text x="1175" y="385" class="sea-label" font-size="7" transform="rotate(62 1175 385)">KIZILDENİZ</text>

                    <g id="bg-eu-layer"></g>
                    <g id="countries-layer"></g>
                    <defs id="prov-clip-defs"></defs>
                    <g id="province-borders-layer" pointer-events="none"></g>
                    <defs id="cephe-clip-defs"></defs>
                    <g id="occupation-layer"></g>
                    <g id="cephe-territory-layer" pointer-events="none"></g>

                    <g id="war-lines-layer"></g>

                    <g id="markers-layer"></g>
                    <g id="ports-layer"></g>
                    <g id="factories-layer"></g>
                    <g id="labels-layer"></g>
                    <g id="army-badges-layer"></g>
                    <g id="cephe-layer">
                        <g id="cephe-prov-targets"></g>
                        <g id="cephe-arrows"></g>
                        <g id="cephe-battles"></g>
                        <!-- trade ships removed -->
                        <g id="cephe-ships"></g>
                        <g id="cephe-naval-fx"></g>
                        <g id="cephe-units"></g>
                        <g id="cephe-air-raids" pointer-events="none"></g>
                        <g id="cephe-uavs"></g>
                        <g id="cephe-missiles"></g>
                    </g>
                    <g id="cephe-fx-layer"></g>
                </g>
            </svg>
            <canvas id="cephe-fx-canvas" class="absolute inset-0 w-full h-full pointer-events-none z-[12]"></canvas>
        </div>

        <!-- SAĞ PANEL -->
        <aside id="side-panel-drawer" class="hidden bronze-panel absolute right-14 top-2.5 bottom-2.5 w-72 sm:w-80 rounded-xl flex flex-col overflow-hidden z-[42] transition-all">
            <div class="px-3 py-1.5 bg-stone-950/70 border-b border-stone-800 flex items-center justify-between">
                <span class="text-[11px] font-bold text-amber-300/90 uppercase tracking-wider">Ülke & Diplomasi</span>
                <button type="button" onclick="event.stopPropagation(); closeSidePanel();" class="w-8 h-8 rounded-lg bg-rose-700 hover:bg-rose-600 active:scale-95 text-white font-black text-sm flex items-center justify-center cursor-pointer shadow" title="Kapat">✕</button>
            </div>
            <div class="flex-1 overflow-y-auto">
                <div id="side-panel-content" class="p-4 flex flex-col gap-3.5"></div>
            </div>
        </aside>
    </main>

    <!-- TOAST BİLDİRİMLERİ -->
    <div id="toast-container" class="fixed bottom-4 left-1/2 -translate-x-1/2 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- DETAYLI BÜTÇE MODALI -->
    <div id="budget-modal" class="hidden absolute inset-0 z-50 bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-3 sm:p-4" onclick="backdropClose(event, 'budget-modal')">
        <div class="animate-modal w-full max-w-2xl bg-slate-900 border border-slate-700 rounded-2xl shadow-2xl overflow-hidden max-h-[92%] flex flex-col">
            <div class="bg-slate-800/80 px-5 py-3.5 border-b border-slate-700 flex items-center justify-between shrink-0">
                <div class="flex items-center gap-2">
                    <span class="text-xl">💰</span>
                    <div>
                        <h3 class="font-bold text-lg text-white">Ekonomi, Vergi & Boğaz Yönetimi</h3>
                        <p id="budget-subtitle" class="text-xs text-slate-400">Aylık gelir ve gider dökümü</p>
                    </div>
                </div>
                <button onclick="closeModal('budget-modal')" class="w-8 h-8 rounded-lg bg-slate-700 hover:bg-slate-600 text-white font-bold cursor-pointer">✕</button>
            </div>
            <div class="p-4 sm:p-5 space-y-4 overflow-y-auto">
                <!-- Vergi & Halk Memnuniyeti Paneli -->
                <div class="bg-slate-950/70 border border-amber-500/30 rounded-xl p-3.5 space-y-2.5">
                    <div class="flex items-center justify-between gap-2">
                        <h4 class="text-xs font-extrabold uppercase tracking-wider text-amber-300 flex items-center gap-1.5">📊 Vergi & Halk Memnuniyeti</h4>
                        <span id="budget-approval-badge" class="px-2 py-0.5 rounded-full text-[11px] font-extrabold bg-emerald-500/20 text-emerald-300 border border-emerald-500/40">😊 %78</span>
                    </div>
                    <div class="flex items-center gap-3">
                        <span class="text-xs text-slate-400 w-20 shrink-0">Vergi Oranı:</span>
                        <input id="tax-rate-slider" type="range" min="5" max="35" step="1" value="15" oninput="setTaxRate(this.value)" class="flex-1 accent-amber-400 cursor-pointer">
                        <span id="tax-rate-val" class="text-sm font-black text-amber-300 w-10 text-right">%15</span>
                    </div>
                    <div class="grid grid-cols-3 gap-2 text-[11px]">
                        <div class="bg-slate-900/80 border border-slate-800 rounded-lg px-2 py-1.5 text-center">
                            <div class="text-slate-400 text-[10px]">Vergi Etkisi</div>
                            <div id="tax-income-effect" class="font-bold text-emerald-400">×1.00</div>
                        </div>
                        <div class="bg-slate-900/80 border border-slate-800 rounded-lg px-2 py-1.5 text-center">
                            <div class="text-slate-400 text-[10px]">Halk Memnuniyeti</div>
                            <div id="approval-val-box" class="font-bold text-sky-300">%78</div>
                        </div>
                        <div class="bg-slate-900/80 border border-slate-800 rounded-lg px-2 py-1.5 text-center">
                            <div class="text-slate-400 text-[10px]">Aylık Etki</div>
                            <div id="approval-delta-box" class="font-bold text-emerald-400">+1</div>
                        </div>
                    </div>
                </div>

                <!-- Boğaz / Kanal Geçiş Kontrolü -->
                <div id="straits-control-section" class="bg-slate-950/70 border border-cyan-500/30 rounded-xl p-3.5 space-y-2.5">
                    <h4 class="text-xs font-extrabold uppercase tracking-wider text-cyan-300 flex items-center gap-1.5">🌉 Boğaz & Geçiş Kontrolü</h4>
                    <div id="straits-control-list" class="space-y-2"></div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <h4 class="text-xs font-bold uppercase tracking-wider text-emerald-400 mb-2">Gelir Kalemleri (+)</h4>
                        <div id="budget-incomes" class="space-y-1.5 bg-slate-950/60 p-3 rounded-xl border border-emerald-500/20 text-xs sm:text-sm"></div>
                    </div>
                    <div>
                        <h4 class="text-xs font-bold uppercase tracking-wider text-rose-400 mb-2">Gider Kalemleri (-)</h4>
                        <div id="budget-expenses" class="space-y-1.5 bg-slate-950/60 p-3 rounded-xl border border-rose-500/20 text-xs sm:text-sm"></div>
                    </div>
                </div>

                <div class="flex items-center justify-between bg-slate-800 p-4 rounded-xl border border-slate-700">
                    <div>
                        <div class="text-xs text-slate-400 uppercase font-bold">Net Aylık Bütçe Dengesi</div>
                        <div class="text-xs text-slate-500">Mevcut Hazine: <span id="budget-current-treasury" class="text-slate-300 font-semibold">0 M$</span></div>
                    </div>
                    <div id="budget-net-total" class="text-2xl font-extrabold text-emerald-400">+0 M$</div>
                </div>
            </div>
        </div>
    </div>


    <!-- ÇOKLU KAYIT & YÜKLEME YÖNETİCİSİ -->
    <div id="save-modal" class="hidden absolute inset-0 z-50 bg-slate-950/85 backdrop-blur-sm flex items-center justify-center p-3 sm:p-4" onclick="backdropClose(event, 'save-modal')">
        <div class="animate-modal w-full max-w-lg bg-slate-900 border border-emerald-500/40 rounded-2xl shadow-2xl overflow-hidden flex flex-col max-h-[90%]">
            <div class="bg-slate-800/90 px-5 py-3.5 border-b border-slate-700 flex items-center justify-between">
                <div class="flex items-center gap-2">
                    <span class="text-xl">💾</span>
                    <div>
                        <h3 class="font-bold text-base sm:text-lg text-white">Kayıt & Yükleme Yöneticisi</h3>
                        <p class="text-[11px] text-slate-400">3 kayıt yuvası • JSON dışa/içe aktar</p>
                    </div>
                </div>
                <button onclick="closeModal('save-modal')" class="w-8 h-8 rounded-lg bg-slate-700 hover:bg-slate-600 text-white font-bold cursor-pointer">✕</button>
            </div>
            <div class="p-4 space-y-2.5 overflow-y-auto">
                <div id="save-slots-list" class="space-y-2"></div>
                <div class="pt-3 border-t border-slate-800 grid grid-cols-2 gap-2">
                    <button onclick="exportSaveJson()" class="py-2 rounded-xl bg-amber-600/25 hover:bg-amber-600/40 border border-amber-500/40 text-amber-200 text-xs font-bold cursor-pointer">📤 Dosyaya İndir (.json)</button>
                    <label class="py-2 rounded-xl bg-sky-600/25 hover:bg-sky-600/40 border border-sky-500/40 text-sky-200 text-xs font-bold cursor-pointer text-center">
                        📥 Dosyadan Yükle
                        <input type="file" accept=".json,application/json" class="hidden" onchange="importSaveJson(event)">
                    </label>
                </div>
            </div>
        </div>
    </div>

    <!-- TEKNOLOJİ ARAŞTIRMA AĞACI -->
    <div id="tech-modal" class="hidden absolute inset-0 z-50 bg-slate-950/85 backdrop-blur-sm flex items-center justify-center p-3 sm:p-4" onclick="backdropClose(event, 'tech-modal')">
        <div class="animate-modal w-full max-w-6xl bg-slate-900 border border-indigo-500/40 rounded-2xl shadow-2xl overflow-hidden max-h-[94%] flex flex-col">
            <div class="bg-slate-800/90 px-4 sm:px-5 py-3.5 border-b border-slate-700 flex items-center justify-between shrink-0 gap-3">
                <div class="flex items-center gap-2.5 min-w-0">
                    <span class="text-2xl">🔬</span>
                    <div class="min-w-0">
                        <h3 class="font-bold text-base sm:text-lg text-white truncate">Teknoloji & Yatırım Ağacı</h3>
                        <p class="text-[11px] text-slate-400 truncate">5 Dal • 20 Düğüm • Süreli Araştırma (aynı anda en fazla 2 proje)</p>
                    </div>
                </div>
                <div class="flex items-center gap-2 shrink-0">
                    <span id="tech-modal-budget" class="hidden sm:inline-flex items-center gap-1 px-2.5 py-1 rounded-lg bg-amber-500/15 border border-amber-500/40 text-amber-300 text-xs font-bold"></span>
                    <button onclick="closeModal('tech-modal')" class="w-8 h-8 rounded-lg bg-slate-700 hover:bg-slate-600 text-white font-bold cursor-pointer">✕</button>
                </div>
            </div>
            <div id="tech-active-bar" class="hidden px-4 sm:px-5 py-2.5 bg-indigo-950/50 border-b border-indigo-500/30 shrink-0"></div>
            <div id="tech-branch-tabs" class="px-4 sm:px-5 py-2 bg-slate-950/50 border-b border-slate-800 flex items-center gap-1.5 overflow-x-auto shrink-0"></div>
            <div class="p-4 overflow-y-auto grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-5 gap-3" id="tech-tree-grid"></div>
        </div>
    </div>

    <!-- LİDERLİK TABLOSU & ZAFER HEDEFLERİ -->
    <div id="leaderboard-modal" class="hidden absolute inset-0 z-50 bg-slate-950/85 backdrop-blur-sm flex items-center justify-center p-4" onclick="backdropClose(event, 'leaderboard-modal')">
        <div class="animate-modal w-full max-w-3xl bg-slate-900 border border-amber-500/40 rounded-2xl shadow-2xl overflow-hidden max-h-[92%] flex flex-col">
            <div class="bg-slate-800/90 px-5 py-4 border-b border-slate-700 flex items-center justify-between shrink-0">
                <div class="flex items-center gap-2.5">
                    <span class="text-2xl">🏆</span>
                    <div>
                        <h3 class="font-bold text-lg text-white">Avrasya Liderlik Tablosu & Zafer Hedefleri</h3>
                        <p class="text-xs text-slate-400">Hegemonya Puanı = Ekonomi + Ordu + İstikrar + Teknoloji + İttifak + Vasallar</p>
                    </div>
                </div>
                <button onclick="closeModal('leaderboard-modal')" class="w-8 h-8 rounded-lg bg-slate-700 hover:bg-slate-600 text-white font-bold cursor-pointer">✕</button>
            </div>
            <div class="p-5 overflow-y-auto space-y-4">
                <div id="victory-goals-box" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
                <div class="overflow-x-auto rounded-xl border border-slate-800">
                    <table class="w-full text-xs text-left">
                        <thead class="bg-slate-800 text-slate-300 uppercase text-[10px]">
                            <tr>
                                <th class="px-3 py-2.5">#</th>
                                <th class="px-3 py-2.5">Ülke</th>
                                <th class="px-3 py-2.5 text-right">Hazine</th>
                                <th class="px-3 py-2.5 text-right">Ordu</th>
                                <th class="px-3 py-2.5 text-right">İstikrar</th>
                                <th class="px-3 py-2.5 text-right">Vasal</th>
                                <th class="px-3 py-2.5 text-right text-amber-400">Puan</th>
                            </tr>
                        </thead>
                        <tbody id="leaderboard-tbody" class="divide-y divide-slate-800"></tbody>
                    </table>
                </div>
            </div>
        </div>
    </div>

    <!-- KARAR KARTI MODALI -->
    <div id="event-modal" class="hidden absolute inset-0 z-[124] bg-slate-950/85 backdrop-blur-sm flex items-center justify-center p-3 sm:p-5">
        <div class="animate-modal w-full max-w-lg max-h-[88%] flex flex-col overflow-y-auto bg-slate-900 border border-amber-500/60 rounded-2xl shadow-2xl">
            <div class="bg-gradient-to-r from-amber-900/60 to-slate-800 px-5 py-4 border-b border-amber-500/30 flex items-center gap-3">
                <span id="event-icon" class="text-3xl">📰</span>
                <div>
                    <div class="text-[10px] font-bold uppercase tracking-widest text-amber-400">Acil Karar Kartı</div>
                    <h3 id="event-title" class="font-extrabold text-lg text-white">Bölgesel Kriz</h3>
                </div>
            </div>
            <div class="p-5 space-y-4">
                <p id="event-desc" class="text-sm text-slate-300 leading-relaxed"></p>
                <div id="event-choices" class="space-y-2.5"></div>
            </div>
        </div>
    </div>

    <!-- ANİMASYONLU 3 SAYFALIK GAZETE -->
    <!-- OYUN AYARLARI PANELİ (Sağ üst dişli butonu - kırpılmasız sabit katman) -->
    <div id="settings-dropdown" onclick="event.stopPropagation()" class="hidden absolute right-14 top-12 w-60 bronze-panel rounded-xl p-3 shadow-2xl z-[122] text-xs space-y-2.5 border border-amber-500/40">
        <div class="flex items-center justify-between border-b border-stone-700/80 pb-1.5">
            <div class="font-bold text-amber-300">⚙️ Oyun Ayarları</div>
            <button type="button" onclick="toggleSettingsDropdown(event)" class="w-6 h-6 rounded-md bg-rose-600/80 hover:bg-rose-500 text-white text-[11px] font-bold flex items-center justify-center cursor-pointer">✕</button>
        </div>
        <label class="flex items-center justify-between cursor-pointer">
            <span>Ses Efektleri</span>
            <input id="set-sound" type="checkbox" checked class="accent-amber-500">
        </label>
        <label class="flex items-center justify-between cursor-pointer">
            <span>Harita Animasyonları</span>
            <input id="set-anim" type="checkbox" checked class="accent-amber-500">
        </label>
        <label class="flex items-center justify-between cursor-pointer">
            <span>Karar Kartları</span>
            <input id="set-events" type="checkbox" checked class="accent-amber-500">
        </label>
        <div class="pt-1.5 border-t border-stone-700/80 flex flex-col gap-1.5">
            <button type="button" onclick="document.getElementById('settings-dropdown').classList.add('hidden'); openTutorial();" class="w-full py-1.5 rounded-lg bg-amber-500/20 hover:bg-amber-500/35 border border-amber-400/60 text-amber-200 font-bold cursor-pointer">🎖️ Öğreticiyi Başlat</button>
            <button type="button" onclick="document.getElementById('settings-dropdown').classList.add('hidden'); openSaveModal();" class="w-full py-1.5 rounded-lg bg-emerald-700/80 hover:bg-emerald-600 border border-emerald-500/50 text-emerald-100 font-bold cursor-pointer">💾 Kayıt & Yükleme Yöneticisi</button>
            <button type="button" onclick="returnToCountrySelect()" class="w-full py-1.5 rounded-lg bronze-btn font-semibold cursor-pointer">🌍 Ülke Değiştir</button>
            <button type="button" onclick="document.getElementById('settings-dropdown').classList.add('hidden'); clearSave();" class="w-full py-1.5 rounded-lg bg-rose-900/60 hover:bg-rose-800 border border-rose-700/60 text-rose-200 font-semibold cursor-pointer">🔄 Yeni Oyun</button>
        </div>
    </div>

    <!-- ALBAY CEM SÖYLEMEZ İNTERAKTİF SPOTLIGHT ÖĞRETİCİ -->
    <style>
        @keyframes tutPulse {
            0%, 100% { box-shadow: 0 0 0 9999px rgba(2, 6, 23, 0.72), 0 0 0 0 rgba(251, 191, 36, 0.85), 0 0 22px rgba(251, 191, 36, 0.75); }
            50%      { box-shadow: 0 0 0 9999px rgba(2, 6, 23, 0.72), 0 0 0 10px rgba(251, 191, 36, 0.0), 0 0 34px rgba(251, 191, 36, 0.95); }
        }
        @keyframes tutFloat {
            0%, 100% { transform: translateY(0px); }
            50%      { transform: translateY(-4px); }
        }
        @keyframes tutBounce {
            0%, 100% { transform: translateY(0px) scale(1); }
            50%      { transform: translateY(-6px) scale(1.08); }
        }
        #tut-spotlight {
            position: absolute;
            pointer-events: none;
            border: 3px solid #fbbf24;
            transition: left 0.36s cubic-bezier(0.22, 1, 0.36, 1), top 0.36s cubic-bezier(0.22, 1, 0.36, 1), width 0.36s cubic-bezier(0.22, 1, 0.36, 1), height 0.36s cubic-bezier(0.22, 1, 0.36, 1), border-radius 0.3s ease;
            animation: tutPulse 1.8s ease-in-out infinite;
            z-index: 131;
        }
        #tut-card {
            position: absolute;
            z-index: 133;
            transition: left 0.36s cubic-bezier(0.22, 1, 0.36, 1), top 0.36s cubic-bezier(0.22, 1, 0.36, 1), transform 0.36s cubic-bezier(0.22, 1, 0.36, 1);
            max-width: min(92%, 410px);
            width: min(92%, 410px);
            max-height: 86%;
        }
        #tut-pointer {
            position: absolute;
            z-index: 132;
            pointer-events: none;
            font-size: 26px;
            line-height: 1;
            filter: drop-shadow(0 4px 10px rgba(0,0,0,0.9));
            animation: tutBounce 1s ease-in-out infinite;
            transition: left 0.36s ease, top 0.36s ease;
        }
        .tut-colonel-anim {
            animation: tutFloat 2.8s ease-in-out infinite;
        }
    </style>
    <div id="tutorial-modal" class="hidden absolute inset-0 z-[130]" onclick="event.stopPropagation()">
        <div id="tut-full-dim" class="hidden absolute inset-0 bg-slate-950/72 backdrop-blur-[2px]" style="z-index:131;"></div>
        <div id="tut-spotlight" class="hidden"></div>
        <div id="tut-pointer" class="hidden">👆</div>
        <div id="tut-card" class="flex flex-col bg-gradient-to-b from-stone-900/95 to-slate-950/98 border-2 border-amber-400/80 rounded-2xl shadow-2xl overflow-hidden backdrop-blur-md">
            <div class="shrink-0 bg-stone-950/90 border-b border-amber-500/35 px-3.5 py-2 flex items-center justify-between gap-2">
                <div class="flex items-center gap-2.5 min-w-0">
                    <!-- Özel Çizim Albay Cem Söylemez Karakter Portresi -->
                    <div id="tut-avatar-box" class="tut-colonel-anim w-14 h-14 rounded-full bg-gradient-to-br from-emerald-900 via-stone-800 to-slate-900 border-2 border-amber-400 shadow-lg shrink-0 overflow-hidden flex items-end justify-center">
                        <svg viewBox="0 0 88 88" width="56" height="56" xmlns="http://www.w3.org/2000/svg" aria-label="Albay Cem Söylemez">
                            <!-- Arka plan ışık -->
                            <circle cx="44" cy="40" r="30" fill="#1e3a2f" opacity="0.55"/>
                            <!-- Üniforma Omuzlar -->
                            <path d="M10 88 C12 67, 25 60, 44 60 C63 60, 76 67, 78 88 Z" fill="#3b4d32"/>
                            <!-- Yaka & Gömlek & Kravat -->
                            <path d="M35 60 L44 76 L53 60 Z" fill="#d6d3c4"/>
                            <path d="M41 62 L47 62 L45.5 76 L42.5 76 Z" fill="#1c241b"/>
                            <path d="M30 60 L41 75 L35 62 Z" fill="#2b3924"/>
                            <path d="M58 60 L47 75 L53 62 Z" fill="#2b3924"/>
                            <!-- Altın Albay Apoletleri (3 Yıldız) -->
                            <rect x="13" y="64" width="16" height="7" rx="3" fill="#b45309" stroke="#fbbf24" stroke-width="1.2" transform="rotate(-14 21 67)"/>
                            <circle cx="17" cy="68" r="1.4" fill="#fef3c7"/>
                            <circle cx="21" cy="67" r="1.4" fill="#fef3c7"/>
                            <circle cx="25" cy="66" r="1.4" fill="#fef3c7"/>
                            <rect x="59" y="64" width="16" height="7" rx="3" fill="#b45309" stroke="#fbbf24" stroke-width="1.2" transform="rotate(14 67 67)"/>
                            <circle cx="63" cy="66" r="1.4" fill="#fef3c7"/>
                            <circle cx="67" cy="67" r="1.4" fill="#fef3c7"/>
                            <circle cx="71" cy="68" r="1.4" fill="#fef3c7"/>
                            <!-- Boyun -->
                            <rect x="38" y="51" width="12" height="11" rx="4" fill="#e0b08a"/>
                            <!-- Kulaklar -->
                            <ellipse cx="27" cy="40" rx="3.4" ry="5" fill="#d8a27a"/>
                            <ellipse cx="61" cy="40" rx="3.4" ry="5" fill="#d8a27a"/>
                            <!-- Yüz -->
                            <path d="M28 31 C28 22, 60 22, 60 31 L59 43 C59 52, 51 57, 44 57 C37 57, 29 52, 29 43 Z" fill="#ebc09b"/>
                            <!-- Yan Saç (Kısa Subay Kesimi) -->
                            <path d="M28 31 L31 31 L30 39 L28 38 Z" fill="#2c2520"/>
                            <path d="M60 31 L57 31 L58 39 L60 38 Z" fill="#2c2520"/>
                            <!-- Kaşlar -->
                            <path d="M33 35 Q37 33 41 35" stroke="#2c2520" stroke-width="2.1" stroke-linecap="round" fill="none"/>
                            <path d="M47 35 Q51 33 55 35" stroke="#2c2520" stroke-width="2.1" stroke-linecap="round" fill="none"/>
                            <!-- Gözler -->
                            <ellipse cx="37" cy="39" rx="2.1" ry="2.2" fill="#1e293b"/>
                            <ellipse cx="51" cy="39" rx="2.1" ry="2.2" fill="#1e293b"/>
                            <circle cx="37.7" cy="38.2" r="0.7" fill="#ffffff"/>
                            <circle cx="51.7" cy="38.2" r="0.7" fill="#ffffff"/>
                            <!-- Burun -->
                            <path d="M44 39 L43 45 Q44 46.5 46 45" stroke="#c88f68" stroke-width="1.4" stroke-linecap="round" fill="none"/>
                            <!-- Karakteristik Subay Bıyığı -->
                            <path d="M36 48 Q40 46 44 47.2 Q48 46 52 48 Q48 50.5 44 49.4 Q40 50.5 36 48 Z" fill="#2c2520"/>
                            <!-- Gülümseme -->
                            <path d="M40.5 51.6 Q44 53.5 47.5 51.6" stroke="#8a5236" stroke-width="1.2" stroke-linecap="round" fill="none"/>
                            <!-- Subay Şapkası (Kasket) -->
                            <path d="M22 25 C25 11, 63 11, 66 25 Z" fill="#35462d" stroke="#1f291a" stroke-width="1.2"/>
                            <rect x="24" y="24" width="40" height="5.5" rx="2" fill="#232e1e"/>
                            <!-- Şapka Siperi -->
                            <path d="M24 29 Q44 34 64 29 Q56 32.5 44 32.5 Q32 32.5 24 29 Z" fill="#111827"/>
                            <!-- Altın Şerit -->
                            <path d="M25 27.5 Q44 29.8 63 27.5" stroke="#fbbf24" stroke-width="1.6" fill="none"/>
                            <!-- Altın Kokart / Arma -->
                            <circle cx="44" cy="19.5" r="4.2" fill="#fbbf24" stroke="#78350f" stroke-width="0.9"/>
                            <circle cx="44" cy="19.5" r="2.1" fill="#b91c1c"/>
                            <!-- Göğüs Madalyası -->
                            <rect x="52" y="70" width="9" height="4" rx="0.8" fill="#dc2626"/>
                            <rect x="55" y="70" width="3" height="4" fill="#fbbf24"/>
                        </svg>
                    </div>
                    <div class="leading-tight min-w-0">
                        <div id="tut-speaker" class="text-sm font-black text-amber-300 truncate">Albay Cem Söylemez</div>
                        <div id="tut-rank" class="text-[10px] font-bold uppercase tracking-wider text-emerald-400 truncate">Genelkurmay Brifing Subayı</div>
                        <span id="tut-step-badge" class="inline-block mt-1 px-2 py-0.5 rounded-full bg-amber-500/20 text-amber-300 text-[9px] font-extrabold uppercase tracking-wider">Adım 1 / 8</span>
                    </div>
                </div>
                <button type="button" id="tut-skip-top" onclick="event.stopPropagation(); closeTutorial();" class="shrink-0 px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600 text-slate-200 text-[11px] font-bold cursor-pointer">Atla</button>
            </div>
            <div class="px-4 py-3 space-y-1.5 max-h-[42vh] overflow-y-auto">
                <h3 id="tut-title" class="text-base font-extrabold text-white"></h3>
                <p id="tut-body" class="text-[13px] text-stone-200 leading-relaxed"></p>
            </div>
            <div class="shrink-0 bg-stone-950/90 border-t border-stone-800 px-3.5 py-2 flex items-center justify-between gap-2">
                <button type="button" id="tut-prev-btn" onclick="event.stopPropagation(); tutPrev();" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs font-bold cursor-pointer disabled:opacity-40">◂ Geri</button>
                <div id="tut-dots" class="flex items-center gap-1"></div>
                <button type="button" id="tut-next-btn" onclick="event.stopPropagation(); tutNext();" class="px-3.5 py-1.5 rounded-lg bg-amber-500 hover:bg-amber-400 text-slate-950 text-xs font-extrabold cursor-pointer shadow">İleri ▸</button>
            </div>
        </div>
    </div>

    <div id="newspaper-modal" class="hidden absolute inset-0 z-[125] bg-slate-950/85 backdrop-blur-sm flex items-center justify-center p-3 sm:p-5" onclick="backdropClose(event, 'newspaper-modal')">
        <div id="newspaper-card" class="relative w-full max-w-3xl h-[92%] max-h-[94%] flex flex-col bg-[#f4efe1] text-slate-900 rounded-xl shadow-2xl border-4 border-double border-slate-800 overflow-hidden" onclick="event.stopPropagation()">
            <div class="shrink-0 bg-[#e8e0cc] border-b-2 border-slate-900 px-3 py-1.5 flex items-center justify-between gap-2 relative">
                <div class="flex items-center gap-2 text-[9px] sm:text-[10px] font-bold uppercase tracking-wider text-slate-700 shrink-0">
                    <span id="news-edition">Sayı #1</span>
                    <span class="hidden sm:inline">•</span>
                    <span id="news-date">Şubat 2026</span>
                </div>
                <h2 class="font-serif-news text-base sm:text-xl font-black tracking-tight text-slate-900 leading-none truncate">WARMARCK POSTASI</h2>
                <button type="button" onclick="event.stopPropagation(); closeModal('newspaper-modal');" aria-label="Gazeteyi kapat" class="w-7 h-7 rounded-full bg-rose-700 hover:bg-rose-600 text-white font-black text-xs flex items-center justify-center cursor-pointer shadow shrink-0">✕</button>
            </div>
            <div id="news-page-content" class="flex-1 min-h-0 overflow-y-auto px-4 py-3 sm:px-6 sm:py-4 text-slate-800 space-y-2.5 text-sm sm:text-[15px]"></div>
            <div class="shrink-0 bg-[#e8e0cc] border-t-2 border-slate-900 px-2.5 sm:px-4 py-1.5 flex items-center justify-between gap-1.5">
                <div class="flex items-center gap-1 flex-wrap">
                    <button type="button" onclick="event.stopPropagation(); prevNewsPage();" class="px-2.5 py-1.5 rounded text-xs font-bold bg-slate-300 text-slate-900 hover:bg-slate-400 cursor-pointer">◂</button>
                    <button type="button" onclick="event.stopPropagation(); setNewsPage(1);" id="news-tab-1" class="px-2.5 py-1.5 rounded text-[11px] font-bold bg-slate-900 text-white cursor-pointer">1. Manşet</button>
                    <button type="button" onclick="event.stopPropagation(); setNewsPage(2);" id="news-tab-2" class="px-2.5 py-1.5 rounded text-[11px] font-bold bg-slate-300 text-slate-900 cursor-pointer">2. Ekonomi</button>
                    <button type="button" onclick="event.stopPropagation(); setNewsPage(3);" id="news-tab-3" class="px-2.5 py-1.5 rounded text-[11px] font-bold bg-slate-300 text-slate-900 cursor-pointer">3. Askeri</button>
                    <button type="button" onclick="event.stopPropagation(); setNewsPage(4);" id="news-tab-4" class="px-2.5 py-1.5 rounded text-[11px] font-bold bg-slate-300 text-slate-900 cursor-pointer">4. Ülke İçi</button>
                    <button type="button" onclick="event.stopPropagation(); nextNewsPage();" class="px-2.5 py-1.5 rounded text-xs font-bold bg-slate-300 text-slate-900 hover:bg-slate-400 cursor-pointer">▸</button>
                </div>
                <button type="button" onclick="event.stopPropagation(); closeModal('newspaper-modal');" class="px-5 py-2 rounded-lg bg-amber-600 hover:bg-amber-700 active:scale-95 text-white font-extrabold text-xs uppercase tracking-wider cursor-pointer shadow-md">Devam Et</button>
            </div>
        </div>
    </div>

    <!-- BARIŞ MASASI MODALI -->
    <div id="peace-modal" class="hidden absolute inset-0 z-[122] bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-3 sm:p-5" onclick="backdropClose(event, 'peace-modal')">
        <div class="animate-modal w-full max-w-md max-h-[88%] overflow-y-auto bg-slate-900 border border-slate-700 rounded-2xl shadow-2xl p-4 sm:p-6 text-center space-y-3" onclick="event.stopPropagation()">
            <div class="text-4xl">🕊️</div>
            <h3 class="text-xl font-bold text-white">Barış Müzakereleri</h3>
            <p id="peace-desc" class="text-sm text-slate-300">Savaşı sonlandırmak için bir teklif seçin:</p>
            <div id="peace-options" class="space-y-2"></div>
            <button onclick="closeModal('peace-modal')" class="text-xs text-slate-400 hover:text-white mt-2 cursor-pointer">Masadan Kalk</button>
        </div>
    </div>

    <!-- ZAFER MODALI -->
    <div id="victory-modal" class="hidden absolute inset-0 z-[126] bg-slate-950/90 backdrop-blur-md flex items-center justify-center p-3 sm:p-5">
        <div class="animate-modal w-full max-w-md max-h-[88%] overflow-y-auto bg-slate-900 border border-amber-400/80 rounded-2xl shadow-2xl p-4 sm:p-6 text-center space-y-3">
            <div class="text-5xl">👑</div>
            <h3 id="victory-title" class="text-2xl font-extrabold text-amber-400">Avrasya Hegemonyası!</h3>
            <p id="victory-desc" class="text-sm text-slate-200"></p>
            <div class="flex flex-col gap-2">
                <button onclick="continueAfterVictory()" class="w-full py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-sm cursor-pointer">🌍 Serbest Oyunda Devam Et</button>
                <button onclick="clearSave(); location.reload();" class="w-full py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600 text-slate-200 font-semibold text-xs cursor-pointer">🔄 Yeni Oyun Başlat</button>
            </div>
        </div>
    </div>

    <!-- EYALET YÖNETİM MODALI -->
    <div id="provinces-modal" class="hidden absolute inset-0 z-50 bg-slate-950/85 backdrop-blur-sm flex items-center justify-center p-4" onclick="backdropClose(event, 'provinces-modal')">
        <div class="animate-modal w-full max-w-4xl bg-slate-900 border border-slate-700 rounded-2xl shadow-2xl overflow-hidden max-h-[92%] flex flex-col">
            <div class="bg-slate-800 px-5 py-4 border-b border-slate-700 flex items-center justify-between gap-3">
                <div class="flex items-center gap-3 min-w-0">
                    <span id="prov-modal-flag" class="text-3xl">🏙️</span>
                    <div class="min-w-0">
                        <h3 id="prov-modal-title" class="text-lg font-extrabold text-white truncate">Eyalet Yönetimi</h3>
                        <p id="prov-modal-sub" class="text-xs text-slate-400">Altyapı geliştir, sadakati koru, bölgesel gelirini büyüt</p>
                    </div>
                </div>
                <button onclick="closeModal('provinces-modal')" class="w-8 h-8 rounded-lg bg-slate-700 hover:bg-slate-600 text-white font-bold cursor-pointer shrink-0">✕</button>
            </div>
            <div id="prov-modal-stats" class="px-5 py-3 bg-slate-950/60 border-b border-slate-800 grid grid-cols-2 sm:grid-cols-4 gap-2 text-center text-xs"></div>
            <div id="prov-modal-filters" class="px-5 py-2.5 bg-slate-900/90 border-b border-slate-800 flex flex-wrap items-center gap-2"></div>
            <div id="prov-modal-grid" class="p-4 overflow-y-auto grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3 flex-1"></div>
        </div>
    </div>

    <!-- BÖLGESEL ZAMAN ÇİZELGESİ MODALI -->
    <div id="timeline-modal" class="hidden absolute inset-0 z-50 bg-slate-950/85 backdrop-blur-sm flex items-center justify-center p-4" onclick="backdropClose(event, 'timeline-modal')">
        <div class="animate-modal w-full max-w-xl bg-slate-900 border border-slate-700 rounded-2xl shadow-2xl overflow-hidden max-h-[90%] flex flex-col">
            <div class="bg-slate-800/90 px-5 py-4 border-b border-slate-700 flex items-center justify-between shrink-0">
                <div class="flex items-center gap-2">
                    <span class="text-xl">📜</span>
                    <div>
                        <h3 class="font-bold text-lg text-white">Bölgesel Zaman Çizelgesi</h3>
                        <p class="text-xs text-slate-400">Son turlardaki savaş, ittifak, ilhak ve enerji gelişmeleri</p>
                    </div>
                </div>
                <button onclick="closeModal('timeline-modal')" class="w-8 h-8 rounded-lg bg-slate-700 hover:bg-slate-600 text-white font-bold cursor-pointer">✕</button>
            </div>
            <div id="timeline-list" class="p-4 overflow-y-auto space-y-2 text-xs"></div>
        </div>
    </div>

    <!-- OYUN SONU MODALI -->
    <div id="gameover-modal" class="hidden absolute inset-0 z-[126] bg-slate-950/90 backdrop-blur-md flex items-center justify-center p-3 sm:p-5">
        <div class="animate-modal w-full max-w-md max-h-[88%] overflow-y-auto bg-slate-900 border border-rose-500/60 rounded-2xl shadow-2xl p-4 sm:p-6 text-center space-y-3">
            <div class="text-5xl">🏛️</div>
            <h3 id="gameover-title" class="text-2xl font-extrabold text-rose-400">Hükümet Çöktü!</h3>
            <p id="gameover-desc" class="text-sm text-slate-300">Ağır borç krizi ve istikrarsızlık nedeniyle yönetiminiz sona erdi.</p>
            <button onclick="clearSave(); location.reload();" class="w-full py-3 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 font-extrabold text-sm cursor-pointer">🔄 Yeni Oyun Başlat</button>
        </div>
    </div>

    <!-- STRATEJİ & KÜRESEL YÖNETİM MERKEZİ MODALI -->
    <div id="top-war-progress" class="hidden absolute top-2 left-1/2 -translate-x-1/2 z-[35] pointer-events-none flex flex-col gap-1 items-center"></div>
    <div id="un-summit-modal" onclick="if(event.target===this) closeUNSummitCard();" class="hidden absolute inset-0 z-[115] bg-slate-950/85 backdrop-blur-sm flex items-center justify-center p-4 sm:p-6">
        <div class="bronze-panel w-full max-w-[92%] sm:max-w-lg rounded-2xl overflow-hidden shadow-2xl border border-sky-400/60 flex flex-col max-h-[84%]">
            <div class="px-4 py-2.5 bg-sky-950/80 border-b border-sky-500/40 flex items-center justify-between gap-2 shrink-0">
                <div class="flex items-center gap-2 min-w-0">
                    <span class="text-lg">🌐</span>
                    <div class="min-w-0">
                        <div class="text-xs sm:text-sm font-extrabold text-sky-200 truncate">Birleşmiş Milletler Genel Kurulu</div>
                        <div class="text-[10px] text-sky-300/80 truncate">Dönemsel Küresel Oylama</div>
                    </div>
                </div>
                <button type="button" onclick="event.stopPropagation(); closeUNSummitCard();" class="px-2.5 py-1 rounded-lg bg-rose-600 hover:bg-rose-500 text-white text-xs font-extrabold cursor-pointer shrink-0">✕ Kapat</button>
            </div>
            <div id="un-summit-body" class="p-4 overflow-y-auto space-y-3 text-xs"></div>
        </div>
    </div>
    <div id="gs-modal" onclick="if(event.target===this) closeGrandStrategyModal();" class="hidden absolute inset-0 z-[110] bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-4 sm:p-6">
        <div class="bronze-panel w-full max-w-[92%] sm:max-w-3xl max-h-[82%] rounded-2xl flex flex-col overflow-hidden shadow-2xl border border-amber-500/50">
            <div class="px-3.5 py-2 bg-stone-950/90 border-b border-amber-700/40 flex items-center justify-between gap-2 shrink-0">
                <div class="flex items-center gap-2 min-w-0">
                    <span class="text-lg">🎖️</span>
                    <div class="min-w-0">
                        <div class="text-xs sm:text-sm font-extrabold text-amber-300 truncate">Strateji & Küresel Yönetim Merkezi</div>
                        <div id="gs-subtitle" class="text-[10px] text-stone-400 truncate">Savunma, Komutanlar, İstihbarat, Barış, BM, Ticaret & Hedefler</div>
                    </div>
                </div>
                <button type="button" onclick="event.stopPropagation(); closeGrandStrategyModal();" class="px-3 py-1.5 rounded-lg bg-rose-600 hover:bg-rose-500 text-white text-xs font-extrabold flex items-center gap-1 shadow cursor-pointer shrink-0"><span>✕</span><span>Kapat</span></button>
            </div>
            <div id="gs-tabs" class="px-2.5 py-1.5 bg-stone-900/80 border-b border-stone-800 flex items-center gap-1 overflow-x-auto shrink-0 text-[11px]">
                <button data-gst="defense" onclick="setGSTab('defense')" class="gs-tab px-2.5 py-1 rounded-lg font-bold whitespace-nowrap cursor-pointer">🛡️ Savunma & Nükleer</button>
                <button data-gst="command" onclick="setGSTab('command')" class="gs-tab px-2.5 py-1 rounded-lg font-bold whitespace-nowrap cursor-pointer">🎖️ Komutan & İsyan</button>
                <button data-gst="intel" onclick="setGSTab('intel')" class="gs-tab px-2.5 py-1 rounded-lg font-bold whitespace-nowrap cursor-pointer">🕵️ İstihbarat & Ambargo</button>
                <button data-gst="peace" onclick="setGSTab('peace')" class="gs-tab px-2.5 py-1 rounded-lg font-bold whitespace-nowrap cursor-pointer">🕊️ Barış & BM</button>
                <button data-gst="trade" onclick="setGSTab('trade')" class="gs-tab px-2.5 py-1 rounded-lg font-bold whitespace-nowrap cursor-pointer">🚢 Ticaret & Hedefler</button>
            </div>
            <div id="gs-body" class="flex-1 overflow-y-auto p-3 space-y-2.5 text-xs min-h-0"></div>
            <div class="px-3 py-2 bg-stone-950/90 border-t border-amber-700/35 flex items-center justify-between gap-2 shrink-0">
                <span class="text-[10px] text-stone-400 truncate">Dışarı dokunarak da kapatabilirsiniz</span>
                <button type="button" onclick="event.stopPropagation(); closeGrandStrategyModal();" class="px-3.5 py-1.5 rounded-lg bg-amber-500 hover:bg-amber-400 text-slate-950 text-xs font-extrabold cursor-pointer shrink-0">← Haritaya Dön (Kapat)</button>
            </div>
        </div>
    </div>


</div>
<script>
        const SAVE_KEY = 'pax_dunya_2026_save_auto';
        const SAVE_SLOTS = [
            { id: 'auto', key: 'pax_dunya_2026_save_auto', label: 'Otomatik Kayıt' },
            { id: 'slot1', key: 'pax_dunya_2026_save_slot1', label: 'Kayıt Yuvası 1' },
            { id: 'slot2', key: 'pax_dunya_2026_save_slot2', label: 'Kayıt Yuvası 2' }
        ];

        const REGIMES = {
            dem_rep: 'Demokratik Cumhuriyet',
            pres: 'Başkanlık Sistemi',
            monarchy: 'Mutlak Monarşi',
            theocracy: 'İslam Cumhuriyeti / Otoriter'
        };
        const MONTHS = ['Ocak', 'Şubat', 'Mart', 'Nisan', 'Mayıs', 'Haziran', 'Temmuz', 'Ağustos', 'Eylül', 'Ekim', 'Kasım', 'Aralık'];
        const RELIGION_LABELS = {
            sunni: 'Sünni İslam',
            shia: 'Şii İslam',
            jewish: 'Yahudilik',
            christian: 'Hristiyan',
            hindu: 'Hinduizm',
            buddhist: 'Budizm',
            ibadi: 'İbadi İslam',
            mixed: 'Karma / Çoğulcu'
        };
        const BLOC_LABELS = {
            eu_nato: 'AB + NATO',
            nato: 'NATO',
            eu: 'Avrupa Birliği',
            gcc: 'Körfez Konseyi (KİK)',
            csto: 'Avrasya Paktı',
            none: 'Bağımsız'
        };
        const BLOC_COLORS = {
            eu_nato: '#2563eb',
            nato: '#0284c7',
            eu: '#6366f1',
            gcc: '#10b981',
            csto: '#dc2626',
            none: '#475569'
        };

        const PROVINCE_TYPES = {
            cap:   { label: 'Başkent / İdari', icon: '🏛️', badge: 'bg-indigo-500/20 text-indigo-300 border-indigo-500/30', boost: 'tax' },
            ind:   { label: 'Sanayi',          icon: '🏭', badge: 'bg-amber-500/20 text-amber-300 border-amber-500/30', boost: 'tax' },
            trade: { label: 'Ticaret / Liman', icon: '⚓', badge: 'bg-sky-500/20 text-sky-300 border-sky-500/30', boost: 'trade' },
            oil:   { label: 'Enerji / Petrol', icon: '🛢️', badge: 'bg-emerald-500/20 text-emerald-300 border-emerald-500/30', boost: 'oil' },
            agri:  { label: 'Tarım / Üretim',  icon: '🌾', badge: 'bg-lime-500/20 text-lime-300 border-lime-500/30', boost: 'tax' },
            mil:   { label: 'Stratejik / Üs',  icon: '🛡️', badge: 'bg-rose-500/20 text-rose-300 border-rose-500/30', boost: 'army' }
        };

        const PROVINCE_COORDS = {"tur": [[27.8, 26.1], [94.1, 65.0], [41.0, 91.0], [67.6, 32.5], [34.4, 58.5], [60.9, 71.5], [87.5, 91.0], [21.1, 78.0], [47.7, 39.0], [67.6, 52.0]], "syr": [[216.0, 168.9], [309.4, 94.0], [162.6, 243.9], [175.9, 106.5], [282.7, 156.4], [242.7, 106.5]], "lbn": [[148.7, 197.5], [127.2, 221.8], [161.0, 173.1], [142.6, 213.7]], "isr": [[119.4, 278.9], [144.1, 217.0], [115.9, 340.8], [133.5, 248.0], [108.8, 309.9]], "pse": [[127.5, 268.1], [135.3, 248.6], [121.0, 255.9]], "jor": [[163.2, 297.5], [215.5, 219.5], [119.6, 353.2], [145.8, 241.8], [198.1, 264.1]], "egy": [[-1.2, 470.6], [-131.9, 274.0], [181.9, 611.0], [77.3, 274.0], [-131.9, 611.0], [25.0, 611.0], [-131.9, 414.4], [129.6, 498.7]], "irq": [[346.3, 242.3], [326.9, 89.9], [462.4, 329.4], [230.2, 220.5], [404.3, 155.2], [365.6, 351.2], [423.7, 242.3]], "kwt": [[444.2, 360.3], [467.3, 379.9], [455.8, 333.0]], "irn": [[609.8, 251.8], [378.9, 19.4], [802.3, 484.1], [763.8, 96.8], [417.4, 213.0], [609.8, 445.4], [802.3, 290.5], [532.9, 96.8]], "sau": [[384.0, 538.8], [212.0, 278.4], [641.9, 669.0], [298.0, 755.8], [169.0, 495.4], [427.0, 365.2], [470.0, 712.4]], "bhr": [[524.7, 473.5], [522.8, 465.1]], "qat": [[542.3, 500.4], [537.1, 474.0], [544.0, 519.3]], "uae": [[627.0, 549.9], [676.5, 483.5], [557.8, 540.4], [587.5, 578.4], [666.6, 530.9]], "omn": [[670.4, 682.6], [686.6, 542.8], [605.7, 799.0], [767.4, 612.7]], "yem": [[454.0, 842.2], [344.5, 950.9], [563.4, 733.5], [322.6, 824.1], [563.4, 842.2], [475.8, 751.7], [432.1, 914.7]], "grc": [[-233.0, 19.0], [-122.9, -61.3], [-246.8, 99.3], [-205.5, -47.9], [-191.7, 59.2], [-288.1, 5.6], [-260.6, -34.5]], "bgr": [[-159.5, -97.5], [-68.5, -139.8], [-224.5, -156.8], [-211.5, -55.2], [-94.5, -80.6], [-133.5, -148.3]], "rou": [[-160.0, -215.7], [-41.8, -188.2], [-278.2, -229.5], [-120.6, -312.1], [-219.1, -298.3], [-219.1, -160.7], [-140.3, -146.9], [-81.2, -257.0]], "ukr": [[5.5, -354.5], [229.3, -304.5], [-218.3, -329.5], [80.1, -179.5], [-106.4, -454.5], [80.1, -479.5], [-31.8, -229.5], [117.4, -329.5], [-106.4, -329.5]], "rus": [[287.2, -443.1], [883.3, -1453.8], [31.7, -1341.5], [713.0, -892.3], [-53.4, -780.0], [798.1, -443.1], [457.5, -1229.2], [287.2, -892.3], [372.3, -106.2], [457.5, -667.7], [713.0, -1229.2], [31.7, -1004.6]], "ita": [[-520.6, -126.5], [-397.5, 52.2], [-643.7, -203.2], [-496.0, -254.2], [-422.2, -75.5], [-348.3, -24.4], [-569.8, -228.7], [-496.0, -75.5], [-619.1, -152.1]], "deu": [[-552.5, -419.8], [-590.5, -596.4], [-628.5, -293.6], [-457.5, -545.9], [-666.5, -445.0], [-495.5, -318.8], [-438.5, -445.0], [-590.5, -495.5]], "fra": [[-762.8, -237.8], [-949.7, -317.9], [-789.5, -424.7], [-629.3, -344.6], [-656.0, -131.0], [-869.6, -131.0], [-762.8, -104.3], [-842.9, -317.9], [-656.0, -237.8]], "esp": [[-943.0, -7.0], [-761.0, -91.3], [-1073.0, -112.4], [-995.0, 119.5], [-891.0, -112.4], [-865.0, 77.3], [-839.0, -28.1], [-1021.0, 35.2], [-995.0, -70.2]], "gbr": [[-908.0, -566.8], [-972.0, -777.9], [-956.0, -416.1], [-812.0, -446.2], [-972.0, -657.3], [-892.0, -717.6], [-828.0, -536.7], [-892.0, -476.4]], "srb": [[-277.5, -161.5], [-235.2, -93.7], [-311.3, -229.3], [-226.7, -161.5], [-294.4, -116.3]], "hrv": [[-405.4, -201.9], [-325.7, -222.8], [-371.2, -128.7], [-462.3, -191.5], [-394.0, -243.8]], "bih": [[-351.7, -156.7], [-406.1, -195.2], [-344.0, -110.5], [-312.9, -141.3]], "alb": [[-294.1, -41.4], [-305.0, -98.0], [-290.5, -1.0], [-279.7, -73.7]], "mkd": [[-248.0, -59.4], [-215.7, -71.7], [-280.3, -67.6], [-269.5, -39.0]], "mne": [[-315.0, -104.5], [-323.0, -132.7], [-287.0, -109.2]], "xkx": [[-270.0, -93.0], [-273.5, -117.3], [-248.8, -103.4]], "svn": [[-437.5, -230.7], [-392.2, -252.2], [-469.8, -243.6], [-463.3, -209.2]], "hun": [[-308.5, -267.0], [-224.0, -309.7], [-393.0, -258.4], [-280.3, -326.7], [-350.7, -224.3], [-364.8, -301.1]], "mda": [[-64.7, -277.2], [-71.5, -212.6], [-98.9, -323.4], [-30.4, -249.5]], "geo": [[335.5, -83.5], [252.9, -132.5], [418.1, -48.5], [390.6, -97.5], [294.2, -104.5]], "aze": [[453.5, -13.0], [387.5, -51.2], [519.5, -22.5], [475.5, 44.2], [475.5, -60.7], [409.5, -3.5]], "arm": [[381.0, -10.5], [419.8, 28.7], [342.2, -43.2], [381.0, -49.7]], "aut": [[-459.2, -289.0], [-570.1, -273.0], [-379.9, -329.0], [-395.8, -273.0], [-522.5, -289.0], [-427.5, -345.0]], "che": [[-612.5, -254.6], [-667.4, -248.7], [-557.6, -260.5], [-603.3, -296.0], [-640.0, -284.2], [-594.2, -225.0]], "cze": [[-428.7, -373.6], [-332.8, -381.0], [-497.2, -403.2], [-373.9, -344.1], [-442.4, -425.3], [-469.8, -351.5]], "svk": [[-303.0, -330.7], [-231.9, -353.8], [-374.1, -313.4], [-338.5, -359.6]], "pol": [[-319.0, -479.0], [-443.6, -557.2], [-235.9, -361.8], [-215.2, -576.7], [-422.8, -439.9], [-339.8, -596.2], [-215.2, -459.5], [-319.0, -381.3]], "blr": [[-79.5, -542.2], [-198.1, -491.9], [39.1, -542.2], [-79.5, -659.6], [-20.2, -458.4], [-0.4, -626.1]], "est": [[-139.0, -791.5], [-82.7, -833.4], [-195.3, -825.0], [-92.1, -749.6]], "lva": [[-155.2, -695.3], [-258.6, -677.0], [-81.4, -667.9], [-229.1, -741.1]], "ltu": [[-191.0, -622.5], [-260.2, -667.5], [-121.8, -640.5], [-167.9, -568.5]], "prt": [[-1054.8, 7.0], [-1068.3, -76.1], [-1068.3, 90.1], [-1007.4, -62.2], [-1034.5, 48.5], [-1088.6, 34.7]], "irl": [[-1057.5, -529.0], [-1039.5, -623.3], [-1093.5, -461.7], [-1102.5, -569.4]], "nld": [[-682.5, -482.0], [-644.8, -536.5], [-735.2, -454.8], [-674.9, -427.5], [-705.1, -518.3], [-644.8, -500.2]], "bel": [[-707.6, -412.0], [-763.0, -437.8], [-683.8, -373.2], [-715.5, -450.8], [-668.0, -405.5], [-683.8, -437.8]], "lux": [[-670.0, -377.7], [-670.0, -394.9]], "dnk": [[-584.7, -672.0], [-556.2, -733.8], [-573.3, -610.2], [-601.8, -713.2], [-613.2, -641.1]], "nor": [[-566.8, -859.0], [-80.1, -1570.7], [-404.6, -1311.9], [-512.7, -1117.8], [-242.3, -1441.3], [-675.0, -988.4]], "swe": [[-439.2, -848.1], [-249.7, -1408.8], [-439.2, -1159.6], [-195.5, -1221.9], [-466.3, -661.2], [-303.8, -1097.3], [-358.0, -1284.2]], "fin": [[-221.3, -889.2], [-62.4, -1493.8], [-39.7, -1141.1], [-266.7, -1443.4], [-153.2, -1292.3], [-198.6, -1090.7]], "isl": [[-1347.5, -1159.5], [-1480.0, -1220.7], [-1215.0, -1190.1]], "cyp": [[63.0, 166.2], [94.7, 145.3], [40.3, 163.6], [81.1, 161.0]], "mlt": [[-444.7, 135.8], [-444.9, 132.2]]};
        const PROVINCE_DEFS = {"tur": [["İstanbul", "trade", 0.19], ["Ankara", "cap", 0.08], ["İzmir", "trade", 0.07], ["Bursa", "ind", 0.05], ["Antalya", "trade", 0.04], ["Adana", "agri", 0.04], ["Konya", "agri", 0.04], ["Gaziantep", "ind", 0.04], ["Trabzon", "mil", 0.03], ["Erzurum", "mil", 0.03]], "syr": [["Şam", "cap", 0.24], ["Halep", "ind", 0.22], ["Humus", "mil", 0.14], ["Lazkiye", "trade", 0.12], ["Deyrizor", "oil", 0.14], ["Dera", "agri", 0.14]], "lbn": [["Beyrut", "cap", 0.38], ["Trablusşam", "trade", 0.24], ["Sayda", "trade", 0.2], ["Bekaa", "agri", 0.18]], "isr": [["Kudüs", "cap", 0.16], ["Tel Aviv", "trade", 0.34], ["Hayfa", "ind", 0.18], ["Beersheba", "mil", 0.16], ["Aşdod", "trade", 0.16]], "pse": [["Ramallah", "cap", 0.36], ["Gazze", "trade", 0.4], ["El Halil", "ind", 0.24]], "jor": [["Amman", "cap", 0.42], ["İrbid", "agri", 0.2], ["Zarka", "ind", 0.16], ["Akabe", "trade", 0.12], ["Maan", "mil", 0.1]], "egy": [["Kahire", "cap", 0.24], ["İskenderiye", "trade", 0.14], ["Gize", "ind", 0.12], ["Süveyş", "trade", 0.1], ["Port Said", "trade", 0.08], ["Asyut", "agri", 0.11], ["Luksor", "agri", 0.1], ["Sina", "mil", 0.11]], "irq": [["Bağdat", "cap", 0.22], ["Basra", "oil", 0.18], ["Musul", "ind", 0.16], ["Erbil", "oil", 0.13], ["Kerkük", "oil", 0.11], ["Necef", "trade", 0.1], ["Anbar", "mil", 0.1]], "kwt": [["Kuveyt Şehri", "cap", 0.48], ["Ahmedi", "oil", 0.32], ["Cehra", "mil", 0.2]], "irn": [["Tahran", "cap", 0.2], ["İsfahan", "ind", 0.13], ["Meşhed", "agri", 0.13], ["Tebriz", "ind", 0.12], ["Şiraz", "agri", 0.11], ["Ahvaz", "oil", 0.12], ["Bender Abbas", "trade", 0.1], ["Kirman", "mil", 0.09]], "sau": [["Riyad", "cap", 0.24], ["Cidde", "trade", 0.18], ["Dammam", "oil", 0.18], ["Mekke", "trade", 0.14], ["Medine", "agri", 0.1], ["Tebük", "mil", 0.08], ["Abha", "agri", 0.08]], "bhr": [["Manama", "cap", 0.6], ["Muharrak", "oil", 0.4]], "qat": [["Doha", "cap", 0.56], ["El-Havr", "oil", 0.26], ["El-Vakra", "trade", 0.18]], "uae": [["Abu Dabi", "cap", 0.3], ["Dubai", "trade", 0.36], ["Şarika", "ind", 0.14], ["Acman", "trade", 0.1], ["Füceyre", "oil", 0.1]], "omn": [["Maskat", "cap", 0.36], ["Salale", "trade", 0.24], ["Sohar", "ind", 0.22], ["Nizva", "agri", 0.18]], "yem": [["Sana", "cap", 0.22], ["Aden", "trade", 0.18], ["Taiz", "agri", 0.16], ["Hudeyde", "trade", 0.14], ["Marib", "oil", 0.12], ["Hadramevt", "oil", 0.1], ["Saada", "mil", 0.08]], "grc": [["Atina", "cap", 0.32], ["Selanik", "trade", 0.18], ["Pire", "trade", 0.12], ["Girit", "agri", 0.1], ["Mora", "agri", 0.1], ["Teselya", "ind", 0.1], ["Trakya", "mil", 0.08]], "bgr": [["Sofya", "cap", 0.28], ["Filibe", "ind", 0.18], ["Varna", "trade", 0.16], ["Burgaz", "trade", 0.14], ["Ruscuk", "agri", 0.12], ["Eski Zağra", "oil", 0.12]], "rou": [["Bükreş", "cap", 0.22], ["Kaloşvar", "ind", 0.13], ["Yaş", "agri", 0.12], ["Temeşvar", "ind", 0.12], ["Köstence", "trade", 0.12], ["Braşov", "ind", 0.1], ["Craiova", "agri", 0.1], ["Galati", "trade", 0.09]], "ukr": [["Kiev", "cap", 0.18], ["Harkiv", "ind", 0.12], ["Odesa", "trade", 0.12], ["Dnipro", "ind", 0.11], ["Lviv", "trade", 0.1], ["Zaporijya", "oil", 0.1], ["Donetsk", "mil", 0.1], ["Herson", "agri", 0.09], ["Mikolayiv", "mil", 0.08]], "rus": [["Moskova", "cap", 0.16], ["St. Petersburg", "trade", 0.11], ["Novosibirsk", "ind", 0.08], ["Yekaterinburg", "ind", 0.08], ["Kazan", "oil", 0.08], ["Nijniy Novgorod", "ind", 0.07], ["Rostov", "agri", 0.07], ["Samara", "oil", 0.07], ["Krasnodar", "agri", 0.07], ["Murmansk", "mil", 0.06], ["Tümen", "oil", 0.08], ["Vladivostok", "trade", 0.07]], "ita": [["Roma", "cap", 0.16], ["Milano", "ind", 0.17], ["Napoli", "trade", 0.12], ["Torino", "ind", 0.1], ["Venedik", "trade", 0.1], ["Bolonya", "agri", 0.09], ["Floransa", "trade", 0.09], ["Cenova", "trade", 0.08], ["Palermo", "agri", 0.09]], "deu": [["Berlin", "cap", 0.15], ["Münih", "ind", 0.15], ["Hamburg", "trade", 0.12], ["Frankfurt", "trade", 0.12], ["Köln", "ind", 0.14], ["Stuttgart", "ind", 0.12], ["Leipzig", "agri", 0.1], ["Bremen", "trade", 0.1]], "fra": [["Paris", "cap", 0.2], ["Marsilya", "trade", 0.11], ["Lyon", "ind", 0.11], ["Toulouse", "ind", 0.1], ["Nice", "trade", 0.09], ["Nantes", "trade", 0.1], ["Strazburg", "mil", 0.1], ["Bordo", "agri", 0.1], ["Lille", "ind", 0.09]], "esp": [["Madrid", "cap", 0.18], ["Barselona", "trade", 0.16], ["Valensiya", "trade", 0.11], ["Sevilla", "agri", 0.11], ["Bilbao", "ind", 0.1], ["Malaga", "trade", 0.09], ["Zaragoza", "ind", 0.09], ["Murcia", "agri", 0.08], ["Galiçya", "mil", 0.08]], "gbr": [["Londra", "cap", 0.24], ["Manchester", "ind", 0.14], ["Birmingham", "ind", 0.12], ["Edinburgh", "trade", 0.11], ["Glasgow", "mil", 0.1], ["Liverpool", "trade", 0.1], ["Cardiff", "agri", 0.09], ["Belfast", "trade", 0.1]], "srb": [["Belgrad", "cap", 0.34], ["Novi Sad", "agri", 0.22], ["Niş", "ind", 0.18], ["Kragujevac", "ind", 0.14], ["Subotica", "agri", 0.12]], "hrv": [["Zagreb", "cap", 0.32], ["Split", "trade", 0.2], ["Rijeka", "trade", 0.18], ["Osijek", "agri", 0.16], ["Zadar", "mil", 0.14]], "bih": [["Saraybosna", "cap", 0.34], ["Banja Luka", "ind", 0.24], ["Mostar", "trade", 0.22], ["Tuzla", "oil", 0.2]], "alb": [["Tiran", "cap", 0.38], ["Dıraç", "trade", 0.24], ["Avlonya", "trade", 0.2], ["İşkodra", "agri", 0.18]], "mkd": [["Üsküp", "cap", 0.4], ["Manastır", "agri", 0.22], ["Ohri", "trade", 0.2], ["Tetova", "ind", 0.18]], "mne": [["Podgorica", "cap", 0.44], ["Kotor", "trade", 0.3], ["Nikşiç", "ind", 0.26]], "xkx": [["Priştine", "cap", 0.44], ["Prizren", "trade", 0.3], ["Mitroviça", "ind", 0.26]], "svn": [["Ljubljana", "cap", 0.38], ["Maribor", "ind", 0.24], ["Koper", "trade", 0.22], ["Celje", "agri", 0.16]], "hun": [["Budapeşte", "cap", 0.3], ["Debrecen", "agri", 0.16], ["Szeged", "agri", 0.14], ["Miskolc", "ind", 0.14], ["Győr", "ind", 0.14], ["Pécs", "trade", 0.12]], "mda": [["Kişinev", "cap", 0.42], ["Balti", "agri", 0.22], ["Tiraspol", "ind", 0.2], ["Cahul", "agri", 0.16]], "geo": [["Tiflis", "cap", 0.36], ["Batum", "trade", 0.22], ["Kutaisi", "ind", 0.18], ["Rustavi", "ind", 0.12], ["Zugdidi", "agri", 0.12]], "aze": [["Bakü", "oil", 0.34], ["Gence", "ind", 0.16], ["Sumgayıt", "ind", 0.14], ["Nahçıvan", "mil", 0.12], ["Lenkeran", "agri", 0.12], ["Şeki", "agri", 0.12]], "arm": [["Erivan", "cap", 0.46], ["Gümrü", "ind", 0.2], ["Vanadzor", "agri", 0.18], ["Syunik", "mil", 0.16]], "aut": [["Viyana", "cap", 0.28], ["Graz", "ind", 0.16], ["Linz", "ind", 0.16], ["Salzburg", "trade", 0.14], ["Innsbruck", "trade", 0.14], ["Klagenfurt", "agri", 0.12]], "che": [["Bern", "cap", 0.18], ["Zürih", "trade", 0.24], ["Cenevre", "trade", 0.18], ["Basel", "ind", 0.16], ["Lozan", "agri", 0.12], ["Lugano", "trade", 0.12]], "cze": [["Prag", "cap", 0.28], ["Brno", "ind", 0.18], ["Ostrava", "ind", 0.16], ["Plzen", "agri", 0.14], ["Liberec", "ind", 0.12], ["Olomouc", "agri", 0.12]], "svk": [["Bratislava", "cap", 0.34], ["Košice", "ind", 0.26], ["Žilina", "ind", 0.2], ["Nitra", "agri", 0.2]], "pol": [["Varşova", "cap", 0.18], ["Krakow", "trade", 0.13], ["Gdansk", "trade", 0.12], ["Wroclaw", "ind", 0.12], ["Poznan", "agri", 0.12], ["Lodz", "ind", 0.12], ["Katowice", "oil", 0.11], ["Szczecin", "mil", 0.1]], "blr": [["Minsk", "cap", 0.28], ["Gomel", "ind", 0.16], ["Brest", "mil", 0.15], ["Grodno", "agri", 0.14], ["Vitebsk", "ind", 0.14], ["Mogilev", "agri", 0.13]], "est": [["Tallinn", "cap", 0.44], ["Tartu", "ind", 0.22], ["Narva", "mil", 0.18], ["Pärnu", "trade", 0.16]], "lva": [["Riga", "cap", 0.46], ["Daugavpils", "ind", 0.2], ["Liepaja", "trade", 0.18], ["Jelgava", "agri", 0.16]], "ltu": [["Vilnius", "cap", 0.34], ["Kaunas", "ind", 0.26], ["Klaipeda", "trade", 0.22], ["Siauliai", "agri", 0.18]], "prt": [["Lizbon", "cap", 0.3], ["Porto", "trade", 0.22], ["Coimbra", "agri", 0.14], ["Faro", "trade", 0.12], ["Braga", "ind", 0.12], ["Setubal", "trade", 0.1]], "irl": [["Dublin", "cap", 0.44], ["Cork", "trade", 0.22], ["Galway", "agri", 0.18], ["Limerick", "ind", 0.16]], "nld": [["Amsterdam", "cap", 0.22], ["Rotterdam", "trade", 0.22], ["Lahey", "cap", 0.16], ["Utrecht", "ind", 0.14], ["Eindhoven", "ind", 0.14], ["Groningen", "oil", 0.12]], "bel": [["Brüksel", "cap", 0.24], ["Anvers", "trade", 0.22], ["Gent", "ind", 0.16], ["Liege", "ind", 0.14], ["Charleroi", "ind", 0.12], ["Bruges", "trade", 0.12]], "lux": [["Lüksemburg", "cap", 0.62], ["Esch-sur-Alzette", "ind", 0.38]], "dnk": [["Kopenhag", "cap", 0.34], ["Aarhus", "trade", 0.2], ["Odense", "ind", 0.16], ["Aalborg", "oil", 0.16], ["Esbjerg", "trade", 0.14]], "nor": [["Oslo", "cap", 0.28], ["Bergen", "trade", 0.18], ["Stavanger", "oil", 0.18], ["Trondheim", "ind", 0.14], ["Tromsø", "mil", 0.12], ["Kristiansand", "oil", 0.1]], "swe": [["Stockholm", "cap", 0.26], ["Göteborg", "trade", 0.18], ["Malmö", "trade", 0.14], ["Uppsala", "agri", 0.12], ["Linköping", "ind", 0.1], ["Umea", "ind", 0.1], ["Kiruna", "mil", 0.1]], "fin": [["Helsinki", "cap", 0.3], ["Tampere", "ind", 0.18], ["Turku", "trade", 0.16], ["Oulu", "ind", 0.14], ["Jyväskylä", "agri", 0.11], ["Laponya", "mil", 0.11]], "isl": [["Reykjavik", "cap", 0.6], ["Akureyri", "trade", 0.22], ["Keflavik", "mil", 0.18]], "cyp": [["Lefkoşa", "cap", 0.34], ["Limasol", "trade", 0.26], ["Larnaka", "trade", 0.2], ["Gazimağusa", "mil", 0.2]], "mlt": [["Valletta", "cap", 0.65], ["Gozo", "trade", 0.35]]};

        let activeProvOwnerId = null;
        let activeProvFilter = 'all';
        let occupationDirty = true;
        let cepheStaticDirty = true;
        let lastOrdularRender = 0;
        let lastHudRender = 0;
        let lastCapturedByFront = {}; // `${attId}_${defId}` -> { x, y, provId }

        function buildInitialProvinces() {
            const map = {};
            INITIAL_COUNTRIES.forEach(c => {
                const defs = PROVINCE_DEFS[c.id] || [
                    [c.capital, 'cap', 0.55],
                    [`${c.name} Kuzey`, 'ind', 0.25],
                    [`${c.name} Güney`, 'trade', 0.20]
                ];
                const baseEco = Math.max(20, (c.tax || 0) + (c.trade || 0) + (c.oil || 0) * 0.5 + (c.portFee || 0));
                const spreadR = Math.max(2.5, Math.min(26, Math.sqrt(c.area || 20) * 0.22));
                map[c.id] = defs.map((d, idx) => {
                    const ang = (idx * 2.399) % (Math.PI * 2);
                    const r = idx === 0 ? 0 : spreadR * (0.45 + (idx % 3) * 0.28);
                    return {
                        id: `${c.id}_${idx}`,
                        name: d[0],
                        type: d[1],
                        popShare: d[2],
                        originId: c.id,
                        ownerId: c.id,
                        level: d[1] === 'cap' ? 2 : 1,
                        loyalty: Math.max(55, Math.min(96, (c.stability || 75) + (d[1] === 'cap' ? 6 : 0))),
                        baseIncome: Math.max(4, Math.round(baseEco * d[2] * 0.14)),
                        x: +(c.cx + Math.cos(ang) * r).toFixed(1),
                        y: +(c.cy + Math.sin(ang) * r).toFixed(1)
                    };
                });
            });
            return map;
        }

        function ensureProvinces() {
            if (!state.provinces || Object.keys(state.provinces).length === 0) {
                state.provinces = buildInitialProvinces();
            } else {
                Object.keys(state.provinces).forEach(cid => {
                    const c = getCountry(cid);
                    state.provinces[cid].forEach((pr, idx) => {
                        if (pr.x === undefined || pr.y === undefined) {
                            const pt = (PROVINCE_COORDS[cid] && PROVINCE_COORDS[cid][idx]);
                            pr.x = pt ? pt[0] : (c ? c.cx : 0);
                            pr.y = pt ? pt[1] : (c ? c.cy : 0);
                        }
                    });
                });
            }
        }

        function getOwnedProvinces(ownerId) {
            if (!state.provinces || Object.keys(state.provinces).length === 0) ensureProvinces();
            const list = [];
            const keys = Object.keys(state.provinces);
            for (let i = 0; i < keys.length; i++) {
                const arr = state.provinces[keys[i]];
                for (let j = 0; j < arr.length; j++) {
                    if (arr[j].ownerId === ownerId) list.push(arr[j]);
                }
            }
            return list;
        }

        function getProvinceBonusIncome(ownerId) {
            const list = getOwnedProvinces(ownerId);
            return list.reduce((sum, p) => {
                const lvlMult = (p.level - 1) * 0.45;
                const loyaltyMult = p.loyalty < 45 ? 0.5 : (p.loyalty >= 80 ? 1.15 : 1.0);
                return sum + Math.round(p.baseIncome * (0.25 + lvlMult) * loyaltyMult);
            }, 0);
        }

        function getProvinceStats(ownerId) {
            const list = getOwnedProvinces(ownerId);
            if (list.length === 0) return { count: 0, avgLvl: 0, avgLoyalty: 0, bonusInc: 0, conquered: 0 };
            const avgLvl = (list.reduce((s, p) => s + p.level, 0) / list.length).toFixed(1);
            const avgLoyalty = Math.round(list.reduce((s, p) => s + p.loyalty, 0) / list.length);
            const conquered = list.filter(p => p.originId !== ownerId).length;
            return { count: list.length, avgLvl, avgLoyalty, bonusInc: getProvinceBonusIncome(ownerId), conquered };
        }

        function findProvinceById(provId) {
            if (!state.provinces) ensureProvinces();
            const keys = Object.keys(state.provinces);
            for (let i = 0; i < keys.length; i++) {
                const found = state.provinces[keys[i]].find(x => x.id === provId);
                if (found) return found;
            }
            return null;
        }

        function getProvinceUpgradeCost(prov) {
            return Math.round(45 + prov.level * 40 + prov.baseIncome * 1.4);
        }

        function upgradeProvince(provId) {
            const prov = findProvinceById(provId);
            const p = getPlayer();
            if (!prov || prov.ownerId !== p.id) return;
            if (prov.level >= 5) { showToast('Bu eyalet zaten maksimum seviyede (Lv.5)!', 'info'); return; }
            const cost = getProvinceUpgradeCost(prov);
            if (p.treasury < cost) { showToast(`Yetersiz hazine! (${cost} M$ gerekli)`, 'error'); return; }
            p.treasury -= cost;
            prov.level++;
            prov.loyalty = Math.min(100, prov.loyalty + 6);
            const tInfo = PROVINCE_TYPES[prov.type] || PROVINCE_TYPES.ind;
            if (tInfo.boost === 'trade') p.trade += 6;
            else if (tInfo.boost === 'oil') p.oil += 5;
            else if (tInfo.boost === 'army') p.army += 5;
            else p.tax += 8;
            addFactoryOnMap(p.id, prov.id, prov.x, prov.y, prov.level);
            addTimeline(`🏗️ ${p.flag} ${p.name}, ${prov.name} eyaletini Lv.${prov.level} seviyesine yükseltti.`, 'econ');
            playSound('build');
            showToast(`🏭 ${prov.name} → Lv.${prov.level} geliştirildi! Haritada fabrika açıldı.`, 'success');
            renderProvincesModal();
            updateAllUI();
            saveGame(false);
        }

        function addFactoryOnMap(countryId, provId, baseX, baseY, level = 1) {
            if (!state.factories) state.factories = [];
            const c = getCountry(countryId);
            const cx = (baseX !== undefined && baseX !== null) ? baseX : (c ? c.cx : 0);
            const cy = (baseY !== undefined && baseY !== null) ? baseY : (c ? c.cy : 0);
            const existing = state.factories.find(f => f.provId === provId && f.countryId === countryId);
            if (existing) {
                existing.level = Math.max(existing.level + 1, level);
                factoriesDirty = true;
                renderFactoriesLayer();
                return existing;
            }
            const angle = (state.factories.length * 1.9 + 0.5) % (Math.PI * 2);
            const dist = 6 + (state.factories.length % 3) * 5;
            const fac = {
                id: 'fac_' + Date.now() + '_' + Math.floor(Math.random() * 999),
                countryId,
                provId: provId || null,
                x: Number((cx + Math.cos(angle) * dist).toFixed(1)),
                y: Number((cy + Math.sin(angle) * dist).toFixed(1)),
                level
            };
            state.factories.push(fac);
            factoriesDirty = true;
            renderFactoriesLayer();
            return fac;
        }

        function buildFactory() {
            const p = getPlayer();
            if (!p) return;
            const ecoDiscount = state.researchedTechs.includes('eco2') ? 0.8 : 1.0;
            const cost = Math.round(90 * ecoDiscount);
            if (p.treasury < cost) {
                playSound('error');
                return showToast(`Yetersiz bütçe! Fabrika için ${cost} M$ gerekli.`, 'error');
            }
            ensureProvinces();
            const myProvs = getOwnedProvinces(p.id);
            const usedIds = new Set((state.factories || []).filter(f => f.countryId === p.id).map(f => f.provId));
            const targetProv = myProvs.find(pr => !usedIds.has(pr.id)) || myProvs[Math.floor(Math.random() * myProvs.length)];
            p.treasury -= cost;
            p.tax += 10;
            p.trade += 4;
            const fac = addFactoryOnMap(p.id, targetProv ? targetProv.id : null, targetProv ? targetProv.x : p.cx, targetProv ? targetProv.y : p.cy, 1);
            addTimeline(`🏭 ${p.flag} ${p.name}, ${targetProv ? targetProv.name : p.capital} bölgesinde yeni fabrika açtı.`, 'econ');
            playSound('build');
            showToast(`🏭 ${targetProv ? targetProv.name : p.capital} yakınında fabrika açıldı! (+10 vergi, +4 ticaret)`, 'success');
            if (typeof spawnDmgText === 'function') spawnDmgText(fac.x, fac.y - 10, '🏭 +10 Vergi', '#fde047');
            updateAllUI();
            saveGame(false);
        }

        let _landPathsCache = null;
        function getLandPathsCache() {
            if (_landPathsCache && _landPathsCache.length > 0) return _landPathsCache;
            const layer = document.getElementById('countries-layer');
            if (!layer) return [];
            const paths = Array.from(layer.querySelectorAll('path'));
            _landPathsCache = paths.map(el => {
                try { const bb = el.getBBox(); return { el, bb }; } catch(e) { return null; }
            }).filter(Boolean);
            return _landPathsCache;
        }
        function isPointOnLand(x, y) {
            const svg = document.getElementById('map-svg');
            if (!svg || !svg.createSVGPoint) return false;
            const pt = svg.createSVGPoint();
            pt.x = x; pt.y = y;
            const cache = getLandPathsCache();
            for (let i = 0; i < cache.length; i++) {
                const { el, bb } = cache[i];
                if (x < bb.x || x > bb.x + bb.width || y < bb.y || y > bb.y + bb.height) continue;
                try {
                    if (el.isPointInFill && el.isPointInFill(pt)) return true;
                } catch(e) {}
            }
            return false;
        }
        function findOpenSeaPoint(startX, startY, preferredAng = 0, maxDist = 56) {
            if (!isPointOnLand(startX, startY)) return { x: +startX.toFixed(1), y: +startY.toFixed(1) };
            for (let r = 2.5; r <= maxDist; r += 2.5) {
                for (let step = 0; step < 12; step++) {
                    const ang = preferredAng + (step === 0 ? 0 : (step % 2 === 1 ? 1 : -1) * Math.ceil(step / 2) * (Math.PI / 6));
                    const tx = startX + Math.cos(ang) * r;
                    const ty = startY + Math.sin(ang) * r;
                    if (tx < 8 || tx > 1992 || ty < 8 || ty > 849) continue;
                    if (!isPointOnLand(tx, ty)) return { x: +tx.toFixed(1), y: +ty.toFixed(1) };
                }
            }
            return null;
        }

        function doesSegmentCrossLand(x1, y1, x2, y2) {
            const steps = 4;
            for (let s = 1; s < steps; s++) {
                const t = s / steps;
                if (isPointOnLand(x1 + (x2 - x1) * t, y1 + (y2 - y1) * t)) return true;
            }
            return false;
        }

        function renderPortsLayer() {
            const layer = document.getElementById('ports-layer');
            if (!layer) return;
            const pId = state.playerId;
            let svg = '';
            Object.entries(COASTAL_PORTS).forEach(([cid, ports]) => {
                if (state.annexed && state.annexed[cid] && state.annexed[cid] !== pId) return;
                const isMine = cid === pId || (state.annexed && state.annexed[cid] === pId);
                // Sadece oyuncunun kendi savaştığı düşmanların limanlarını göster!
                const atWarWithPlayer = !isMine && !!state.wars[pairKey(pId, cid)];
                if (!isMine && !atWarWithPlayer) return;
                ports.forEach(pt => {
                    svg += `<g transform="translate(${pt.x}, ${pt.y})" pointer-events="none" opacity="${isMine ? 0.95 : 0.72}">
                        <circle r="2.8" fill="${isMine ? 'rgba(14,165,233,0.24)' : 'rgba(248,113,113,0.20)'}" stroke="${isMine ? '#38bdf8' : '#f87171'}" stroke-width="0.5"/>
                        <text text-anchor="middle" y="1.4" font-size="3.8">⚓</text>
                    </g>`;
                });
            });
            layer.innerHTML = svg;
        }

        function launchMissileStrike(enemyId, isAuto = false) {
            const p = getPlayer();
            const enemy = getCountry(enemyId);
            if (!enemy) return;
            if (!isAuto) {
                const nowMs = Date.now();
                if (nowMs - lastManualMissileTs < 4500) {
                    const left = Math.ceil((4500 - (nowMs - lastManualMissileTs)) / 1000);
                    return showToast(`🚀 Füzeler yeniden dolduruluyor (${left} sn)...`, 'info');
                }
                lastManualMissileTs = nowMs;
            }
            const attId = isAuto ? enemyId : p.id;
            const targetId = isAuto ? p.id : enemyId;
            const attProvs = getOwnedProvinces(attId);
            const targetProvs = getOwnedProvinces(targetId);
            if (targetProvs.length === 0) return;

            // Füze ordunun arkasındaki en uzak/merkez üsten çıkar
            const srcProv = attProvs.length > 0 ? attProvs[attProvs.length - 1] : getCountry(attId);
            const tgtProv = pickFrontierProvince(targetId, attId) || targetProvs[0];
            const sx = (srcProv.x !== undefined ? srcProv.x : getCountry(attId).cx);
            const sy = (srcProv.y !== undefined ? srcProv.y : getCountry(attId).cy);
            const tx = (tgtProv.x !== undefined ? tgtProv.x : getCountry(targetId).cx);
            const ty = (tgtProv.y !== undefined ? tgtProv.y : getCountry(targetId).cy);

            const mId = 'msl_' + Date.now() + '_' + Math.floor(Math.random() * 999);
            const mx = (sx + tx) / 2;
            const my = (sy + ty) / 2 - Math.max(45, Math.hypot(tx - sx, ty - sy) * 0.35);
            missileUnits.push({
                id: mId,
                sx, sy, mx, my, tx, ty,
                t: 0,
                duration: 1.5,
                isPlayer: !isAuto,
                targetId,
                provName: tgtProv.name || enemy.capital,
                impacted: false
            });
            playSound('missile');
            if (!isAuto) {
                showToast(`🚀 ${tgtProv.name} mevzisine füze fırlatıldı!`, 'success');
                updateHUD();
                saveGame(false);
            }
            ensureAmbientLoop();
        }

        function updateNavalBattleFx(dt) {
            // Eski SVG deniz savaşı devre dışı: Yeni açık deniz Canvas2D filo savaşı #cephe-fx-canvas içinde çalışır.
            const fxLayer = document.getElementById('cephe-naval-fx');
            if (fxLayer && fxLayer.innerHTML) fxLayer.innerHTML = '';
            return;
            /* legacy disabled */

            const activeBattles = Object.values(navalBattles).filter(b => !b.winner);
            const wonBattles = Object.values(navalBattles).filter(b => !!b.winner && state.wars[b.wk] && pairHas(b.wk, state.playerId));
            if (activeBattles.length === 0 && wonBattles.length === 0 && navalShots.length === 0) {
                if (fxLayer.innerHTML) fxLayer.innerHTML = '';
                return;
            }

            // Gemi çatışması & deniz savaşı sonrası KARAYA TOP ATIŞI (shore bombardment)
            navalShotCooldown -= dt;
            if (navalShotCooldown <= 0 && (activeBattles.length > 0 || wonBattles.length > 0)) {
                navalShotCooldown = 0.85;
                // A) Aktif deniz savaşları: SADECE aynı denizde, menzil içinde (<=44px) ve kara engeli olmadan ateş!
                activeBattles.forEach(nb => {
                    const shipsA = shipUnits.filter(s => s.ownerId === nb.a && s.inBattle);
                    const shipsB = shipUnits.filter(s => s.ownerId === nb.b && s.inBattle);
                    if (shipsA.length === 0 || shipsB.length === 0) return;
                    let firedAny = false;
                    shipsA.forEach((sA, idx) => {
                        const tgtB = shipsB[idx % shipsB.length];
                        const d = Math.hypot(sA.x - tgtB.x, sA.y - tgtB.y);
                        if (d > 28 || doesSegmentCrossLand(sA.x, sA.y, tgtB.x, tgtB.y)) return;
                        firedAny = true;
                        const spreadX = (Math.random() - 0.5) * 2.2;
                        const spreadY = (Math.random() - 0.5) * 2.2;
                        navalShots.push({ sx: sA.x, sy: sA.y, tx: tgtB.x + spreadX, ty: tgtB.y + spreadY, t: -Math.random() * 0.25, dur: 0.68 + Math.random() * 0.18, col: sA.isPlayer ? '#38bdf8' : '#fb923c' });
                    });
                    shipsB.forEach((sB, idx) => {
                        const tgtA = shipsA[idx % shipsA.length];
                        const d = Math.hypot(sB.x - tgtA.x, sB.y - tgtA.y);
                        if (d > 28 || doesSegmentCrossLand(sB.x, sB.y, tgtA.x, tgtA.y)) return;
                        firedAny = true;
                        const spreadX = (Math.random() - 0.5) * 2.2;
                        const spreadY = (Math.random() - 0.5) * 2.2;
                        navalShots.push({ sx: sB.x, sy: sB.y, tx: tgtA.x + spreadX, ty: tgtA.y + spreadY, t: -Math.random() * 0.25, dur: 0.68 + Math.random() * 0.18, col: sB.isPlayer ? '#38bdf8' : '#f87171' });
                    });
                    if (!firedAny) return; // Gemiler henüz birbirine yaklaşmadıysa uzaktan/karadan ateş etme!

                    const cA = getCountry(nb.a), cB = getCountry(nb.b);
                    const navStrA = (nb.a === state.playerId ? (1 + getTechBonus('navalPower') * 2.2) : 1) + Math.min(0.35, ((cA ? cA.portFee : 20) / 140));
                    const navStrB = (nb.b === state.playerId ? (1 + getTechBonus('navalPower') * 2.2) : 1) + Math.min(0.35, ((cB ? cB.portFee : 20) / 140));
                    const ratio = navStrA / Math.max(0.1, navStrA + navStrB);
                    const delta = (ratio - 0.5) * 16 + (Math.random() * 3.6 - 1.4) + (nb.a === state.playerId ? 1.8 : -1.2);
                    nb.progress = Math.max(0, Math.min(100, nb.progress + delta));
                    if (nb.progress >= 100 || nb.progress <= 0) {
                        const winnerId = nb.progress >= 100 ? nb.a : nb.b;
                        nb.winner = winnerId;
                        navalWinners[nb.wk] = winnerId;
                        const wc = getCountry(winnerId);
                        playSound('complete');
                        showToast(`⚓ ${wc ? wc.flag + ' ' + wc.name : ''} deniz savaşını kazandı! Amfibi geçiş açıldı.`, winnerId === state.playerId ? 'success' : 'warn');
                        addTimeline(`⚓ ${wc ? wc.flag + ' ' + wc.name : ''} deniz üstünlüğünü ele geçirdi. Gemiler kıyıya ateş açıyor!`, 'war');
                    }
                });
                // B) Deniz savaşını KAZANAN tarafın gemileri düşman KIYISINA (karaya) top atışı yapar!
                wonBattles.forEach(nb => {
                    const winnerId = nb.winner;
                    const loserId = winnerId === nb.a ? nb.b : nb.a;
                    const winShips = shipUnits.filter(s => s.ownerId === winnerId);
                    const loserProvs = getOwnedProvinces(loserId);
                    const loserC = getCountry(loserId);
                    if (winShips.length === 0 || (!loserProvs.length && !loserC)) return;
                    const targetLand = loserProvs.length > 0
                        ? loserProvs[Math.floor(Math.random() * loserProvs.length)]
                        : { x: loserC.cx, y: loserC.cy };
                    winShips.forEach(ws => {
                        const d = Math.hypot(ws.x - (targetLand.x || 0), ws.y - (targetLand.y || 0));
                        if (d > 75) return; // Sadece aynı deniz kıyısındaki hedefi bombala!
                        navalShots.push({
                            sx: ws.x, sy: ws.y,
                            tx: (targetLand.x || 0) + (Math.random() - 0.5) * 4,
                            ty: (targetLand.y || 0) + (Math.random() - 0.5) * 4,
                            t: -Math.random() * 0.2,
                            dur: 0.72,
                            col: ws.isPlayer ? '#facc15' : '#f87171',
                            isShore: true
                        });
                    });
                    const wObj = state.wars[nb.wk];
                    if (wObj && Math.random() < 0.35) {
                        wObj.progress = Math.max(0, Math.min(100, wObj.progress + (wObj.attacker === winnerId ? 0.55 : -0.55)));
                    }
                });
            }

            // Mermi & su sıçraması güncelle
            const alive = [];
            let svg = '';
            activeBattles.forEach(nb => {
                const shipsIn = shipUnits.some(s => s.wk === nb.wk && s.inBattle);
                if (!shipsIn) return;
                svg += `<g transform="translate(${nb.x}, ${nb.y - 12})" pointer-events="none">
                    <rect x="-13" y="0" width="26" height="2.6" rx="1.3" fill="#0f172a" stroke="#38bdf8" stroke-width="0.35"/>
                    <rect x="-13" y="0" width="${Math.max(1.5, Math.round(26 * (nb.progress / 100)))}" height="2.6" rx="1.3" fill="#38bdf8"/>
                    <text text-anchor="middle" y="-1.8" fill="#bae6fd" font-size="3.6" font-weight="800" stroke="#09090b" stroke-width="0.7" paint-order="stroke">⚓ Deniz Savaşı</text>
                </g>`;
            });

            for (let i = 0; i < navalShots.length; i++) {
                const sh = navalShots[i];
                sh.t += dt / sh.dur;
                if (sh.t < 0) {
                    alive.push(sh);
                } else if (sh.t < 1) {
                    const x = sh.sx + (sh.tx - sh.sx) * sh.t;
                    const y = sh.sy + (sh.ty - sh.sy) * sh.t - Math.sin(sh.t * Math.PI) * 14;
                    const tx0 = sh.sx + (sh.tx - sh.sx) * Math.max(0, sh.t - 0.18);
                    const ty0 = sh.sy + (sh.ty - sh.sy) * Math.max(0, sh.t - 0.18) - Math.sin(Math.max(0, sh.t - 0.18) * Math.PI) * 14;
                    svg += `<line x1="${tx0.toFixed(1)}" y1="${ty0.toFixed(1)}" x2="${x.toFixed(1)}" y2="${y.toFixed(1)}" stroke="${sh.col}" stroke-width="0.85" opacity="0.7" pointer-events="none"/>`;
                    svg += `<circle cx="${x.toFixed(1)}" cy="${y.toFixed(1)}" r="1.45" fill="#fef08a" stroke="${sh.col}" stroke-width="0.5" pointer-events="none"/>`;
                    alive.push(sh);
                } else if (sh.t < 1.55) {
                    const op = Math.max(0, 1 - (sh.t - 1) / 0.55);
                    const r = 3 + (sh.t - 1) * 18;
                    svg += `<circle cx="${sh.tx.toFixed(1)}" cy="${sh.ty.toFixed(1)}" r="${r.toFixed(1)}" fill="none" stroke="#e0f2fe" stroke-width="1.4" opacity="${op.toFixed(2)}" pointer-events="none"/>`;
                    alive.push(sh);
                }
            }
            navalShots = alive;
            fxLayer.innerHTML = svg;
        }

        function updateMissilesFast(dt) {
            const layer = document.getElementById('cephe-missiles');
            if (!layer || missileUnits.length === 0) return;

            let rebuild = false;
            const alive = [];
            for (let i = 0; i < missileUnits.length; i++) {
                const m = missileUnits[i];
                m.t += dt / m.duration;
                if (m.t >= 1 && !m.impacted) {
                    m.impacted = true;
                    // Hava Savunma Kubbesi: düşman füzelerini havada imha etme şansı!
                    if (!m.isPlayer && state.gs && state.gs.airDefenseLevel > 0) {
                        const interceptChance = Math.min(0.88, (state.gs.airDefenseLevel * 0.22) + (state.gs.radarBonus || 0));
                        if (Math.random() < interceptChance) {
                            state.gs.interceptedCount = (state.gs.interceptedCount || 0) + 1;
                            if (typeof pushCepheDmgFx === 'function') pushCepheDmgFx(m.tx, m.ty - 6, '🛡️ Önleme!', '#34d399');
                            showToast('🛡️ Hava Savunma Kubbesi düşman füzesini havada imha etti!', 'success');
                            playSound('complete');
                            m.boomTime = 0;
                            alive.push(m);
                            continue;
                        }
                    }
                    // Vuruş hasarı
                    const targetDivs = state.divisions.filter(d => d.ownerId === m.targetId && d.strength > 0);
                    if (targetDivs.length > 0) {
                        const victim = targetDivs[Math.floor(Math.random() * targetDivs.length)];
                        const dmg = Math.min(victim.strength, m.isPlayer ? 8 : 5);
                        victim.strength = Math.max(0, victim.strength - dmg);
                        spawnDmgText(m.tx, m.ty - 12, `💥 -${dmg}`, '#fb7185');
                        const cache = unitDomCache[victim.id];
                        if (cache && cache.strEl) cache.strEl.textContent = victim.strength;
                    } else {
                        spawnDmgText(m.tx, m.ty - 12, '💥 VURULDU', '#fde047');
                    }
                    // Aktif savaş ilerlemesine küçük bonus
                    const wk = pairKey(state.playerId, m.targetId);
                    if (m.isPlayer && state.wars[wk]) {
                        const w = state.wars[wk];
                        w.progress = Math.max(0, Math.min(100, w.progress + (w.attacker === state.playerId ? 3.5 : -3.5)));
                    }
                    m.boomTime = 0;
                }
                if (m.impacted) {
                    m.boomTime += dt;
                    if (m.boomTime < 0.75) alive.push(m);
                    else rebuild = true;
                } else {
                    alive.push(m);
                }
            }
            missileUnits = alive;

            // Sadece aktif füze varsa çiz (hızlı ve hafif)
            layer.innerHTML = missileUnits.map(m => {
                if (!m.impacted) {
                    const u = 1 - m.t;
                    const x = u * u * m.sx + 2 * u * m.t * m.mx + m.t * m.t * m.tx;
                    const y = u * u * m.sy + 2 * u * m.t * m.my + m.t * m.t * m.ty;
                    const dx = 2 * u * (m.mx - m.sx) + 2 * m.t * (m.tx - m.mx);
                    const dy = 2 * u * (m.my - m.sy) + 2 * m.t * (m.ty - m.my);
                    const deg = Math.atan2(dy, dx) * 180 / Math.PI;
                    const col = m.isPlayer ? '#38bdf8' : '#fb7185';
                    return `<g pointer-events="none">
                        <path d="M ${m.sx} ${m.sy} Q ${m.mx} ${m.my} ${m.tx} ${m.ty}" fill="none" stroke="${col}" stroke-width="0.7" stroke-dasharray="2.5 2.5" opacity="0.45"/>
                        <g transform="translate(${x.toFixed(1)}, ${y.toFixed(1)}) rotate(${deg.toFixed(1)})">
                            <polygon points="-2.5,0 -5.6,-0.9 -4.5,0 -5.6,0.9" fill="#f97316" opacity="0.9"/>
                            <polygon points="-2.2,0 -4.0,-0.45 -3.4,0 -4.0,0.45" fill="#fef08a"/>
                            <path d="M-2.4,-0.65 L1.8,-0.65 L3.7,0 L1.8,0.65 L-2.4,0.65 Z" fill="#e2e8f0" stroke="#0f172a" stroke-width="0.22"/>
                            <polygon points="1.8,-0.65 3.7,0 1.8,0.65" fill="#ef4444"/>
                            <polygon points="-1.4,-0.65 -2.6,-1.65 -2.5,-0.65" fill="${col}"/>
                            <polygon points="-1.4,0.65 -2.6,1.65 -2.5,0.65" fill="${col}"/>
                        </g>
                    </g>`;
                } else {
                    const r = 2.8 + (m.boomTime / 0.75) * 11;
                    const op = Math.max(0, 1 - m.boomTime / 0.75);
                    return `<g transform="translate(${m.tx}, ${m.ty})" pointer-events="none" opacity="${op.toFixed(2)}">
                        <circle r="${r.toFixed(1)}" fill="rgba(251,146,60,0.28)" stroke="#facc15" stroke-width="1"/>
                        <circle r="${(r * 0.45).toFixed(1)}" fill="#fef08a"/>
                    </g>`;
                }
            }).join('');
        }

        function ensureAmbientLoop() {
            if (ambientRafId) return;
            let lastTs = 0;
            const step = (ts) => {
                if (!lastTs) lastTs = ts;
                const dt = Math.min(0.08, (ts - lastTs) / 1000);
                lastTs = ts;
                if (shipUnits.length > 0 || uavUnits.length > 0) animateNavalAndUavs(ts / 1000);
                if (missileUnits.length > 0) updateMissilesFast(dt);
                updateNavalBattleFx(dt);
                // Savaş sırasında otomatik ara sıra füze atışı
                if (state.rtRunning && !state.gameOver && Object.keys(cepheBattles).length > 0) {
                    missileAutoCooldown -= dt;
                    if (missileAutoCooldown <= 0) {
                        missileAutoCooldown = 9 + Math.random() * 7;
                        const firstB = Object.values(cepheBattles)[0];
                        if (firstB && firstB.attackerId === state.playerId) {
                            launchMissileStrike(firstB.defenderId, true);
                        }
                    }
                }
                ambientRafId = requestAnimationFrame(step);
            };
            ambientRafId = requestAnimationFrame(step);
        }

        function renderFactoriesLayer() {
            const layer = document.getElementById('factories-layer');
            if (!layer) return;
            const list = state.factories || [];
            if (list.length === 0) { layer.innerHTML = ''; factoriesDirty = false; return; }
            layer.innerHTML = list.map(f => {
                const isMine = f.countryId === state.playerId;
                const icon = f.icon || '🏭';
                const strokeCol = f.kind === 'mine' ? '#94a3b8' : (f.kind === 'oil' ? '#38bdf8' : (isMine ? '#fbbf24' : '#94a3b8'));
                const fillCol = f.kind === 'mine' ? 'rgba(100,116,139,0.28)' : (f.kind === 'oil' ? 'rgba(14,165,233,0.25)' : (isMine ? 'rgba(245,158,11,0.28)' : 'rgba(148,163,184,0.22)'));
                return `<g transform="translate(${f.x}, ${f.y})" pointer-events="none">
                    <circle r="3.2" fill="${fillCol}" stroke="${strokeCol}" stroke-width="0.45"/>
                    <text text-anchor="middle" y="1.35" font-size="3.8">${icon}</text>
                    ${f.level > 1 ? `<text text-anchor="middle" x="2.8" y="-2.4" fill="#fef08a" font-size="2.6" font-weight="900" stroke="#09090b" stroke-width="0.6" paint-order="stroke">${f.level}</text>` : ''}
                </g>`;
            }).join('');
            factoriesDirty = false;
        }

        function stabilizeProvince(provId) {
            const prov = findProvinceById(provId);
            const p = getPlayer();
            if (!prov || prov.ownerId !== p.id) return;
            if (prov.loyalty >= 100) { showToast('Sadakat zaten %100!', 'info'); return; }
            const cost = 35;
            if (p.treasury < cost) { showToast(`Yetersiz hazine! (${cost} M$ gerekli)`, 'error'); return; }
            p.treasury -= cost;
            prov.loyalty = Math.min(100, prov.loyalty + 18);
            p.stability = Math.min(100, p.stability + 1);
            playSound('build');
            showToast(`🛡️ ${prov.name} eyaletinde sadakat +%18 arttı!`, 'success');
            renderProvincesModal();
            updateAllUI();
            saveGame(false);
        }

        function recruitProvinceGarrison(provId) {
            const prov = findProvinceById(provId);
            const p = getPlayer();
            if (!prov || prov.ownerId !== p.id) return;
            const cost = 55;
            if (p.treasury < cost) { showToast(`Yetersiz hazine! (${cost} M$ gerekli)`, 'error'); return; }
            const gain = Math.max(5, Math.round(5 + prov.level * 1.5 + prov.popShare * 10));
            p.treasury -= cost;
            p.army += gain;
            p.upkeep += 2;
            playSound('build');
            showToast(`⚔️ ${prov.name} garnizonundan +${gain} ordu gücü toplandı!`, 'success');
            renderProvincesModal();
            updateAllUI();
            saveGame(false);
        }

        function setProvFilter(f) {
            activeProvFilter = f;
            renderProvincesModal();
        }

        function openProvincesModal(ownerId) {
            ensureProvinces();
            activeProvOwnerId = ownerId || state.playerId;
            activeProvFilter = 'all';
            renderProvincesModal();
            document.getElementById('provinces-modal').classList.remove('hidden');
        }

        function renderProvincesModal() {
            const owner = getCountry(activeProvOwnerId || state.playerId);
            if (!owner) return;
            const isOwn = owner.id === state.playerId;
            const allList = getOwnedProvinces(owner.id);
            const st = getProvinceStats(owner.id);

            document.getElementById('prov-modal-flag').textContent = owner.flag;
            document.getElementById('prov-modal-title').textContent = `${owner.name} — Eyaletler (${st.count})`;
            document.getElementById('prov-modal-sub').textContent = isOwn
                ? 'Altyapı geliştir, sadakati koru, garnizon topla • Fethedilen eyaletler de burada görünür'
                : 'Bu ülkenin bölgesel yapısı ve eyalet durumlarını inceliyorsun';

            document.getElementById('prov-modal-stats').innerHTML = `
                <div class="bg-slate-900 rounded-lg p-2 border border-slate-800">
                    <div class="text-slate-400 text-[10px]">Toplam Eyalet</div>
                    <div class="text-white font-bold text-sm">${st.count} ${st.conquered > 0 ? `<span class="text-rose-400 text-[10px]">(+${st.conquered} fetih)</span>` : ''}</div>
                </div>
                <div class="bg-slate-900 rounded-lg p-2 border border-slate-800">
                    <div class="text-slate-400 text-[10px]">Ort. Altyapı</div>
                    <div class="text-amber-400 font-bold text-sm">Lv.${st.avgLvl}</div>
                </div>
                <div class="bg-slate-900 rounded-lg p-2 border border-slate-800">
                    <div class="text-slate-400 text-[10px]">Ort. Sadakat</div>
                    <div class="${st.avgLoyalty >= 75 ? 'text-emerald-400' : st.avgLoyalty >= 50 ? 'text-amber-400' : 'text-rose-400'} font-bold text-sm">%${st.avgLoyalty}</div>
                </div>
                <div class="bg-slate-900 rounded-lg p-2 border border-slate-800">
                    <div class="text-slate-400 text-[10px]">Eyalet Gelir Katkısı</div>
                    <div class="text-emerald-400 font-bold text-sm">+${st.bonusInc} M$/tur</div>
                </div>
            `;

            const filterEl = document.getElementById('prov-modal-filters');
            const filters = [
                ['all', `Tümü (${allList.length})`],
                ['core', `Ana Toprak (${allList.filter(x => x.originId === owner.id).length})`],
                ['conquered', `Fethedilen (${st.conquered})`],
                ['unrest', `Düşük Sadakat (${allList.filter(x => x.loyalty < 65).length})`]
            ];
            filterEl.innerHTML = filters.map(([k, lbl]) => `
                <button onclick="setProvFilter('${k}')" class="px-2.5 py-1 rounded-lg text-[11px] font-semibold border cursor-pointer transition-all ${activeProvFilter === k ? 'bg-indigo-600 border-indigo-500 text-white' : 'bg-slate-800 border-slate-700 text-slate-300 hover:bg-slate-700'}">${lbl}</button>
            `).join('');

            let list = allList.slice();
            if (activeProvFilter === 'core') list = list.filter(x => x.originId === owner.id);
            else if (activeProvFilter === 'conquered') list = list.filter(x => x.originId !== owner.id);
            else if (activeProvFilter === 'unrest') list = list.filter(x => x.loyalty < 65);

            const grid = document.getElementById('prov-modal-grid');
            if (list.length === 0) {
                grid.innerHTML = '<div class="col-span-full text-center text-slate-400 text-sm py-10">Bu filtreye uyan eyalet bulunmuyor.</div>';
                return;
            }

            grid.innerHTML = list.map(prov => {
                const tInfo = PROVINCE_TYPES[prov.type] || PROVINCE_TYPES.ind;
                const origin = getCountry(prov.originId);
                const estPop = Math.max(0.2, ((origin ? origin.population : owner.population) * prov.popShare)).toFixed(1);
                const lvlMult = (prov.level - 1) * 0.45;
                const loyMult = prov.loyalty < 45 ? 0.5 : (prov.loyalty >= 80 ? 1.15 : 1.0);
                const inc = Math.round(prov.baseIncome * (0.25 + lvlMult) * loyMult);
                const upCost = getProvinceUpgradeCost(prov);
                const isConq = prov.originId !== owner.id;
                const loyColor = prov.loyalty >= 75 ? 'bg-emerald-500' : prov.loyalty >= 50 ? 'bg-amber-500' : 'bg-rose-500';
                const loyText = prov.loyalty >= 75 ? 'text-emerald-400' : prov.loyalty >= 50 ? 'text-amber-400' : 'text-rose-400';

                return `
                <div class="bg-slate-800/80 border ${isConq ? 'border-rose-500/40' : 'border-slate-700'} rounded-xl p-3 flex flex-col gap-2">
                    <div class="flex items-start justify-between gap-2">
                        <div class="min-w-0">
                            <div class="flex items-center gap-1.5">
                                <span class="text-base">${tInfo.icon}</span>
                                <span class="font-bold text-white text-sm truncate">${prov.name}</span>
                                ${isConq && origin ? `<span class="text-[10px] px-1 rounded bg-rose-500/20 text-rose-300" title="Fethedilen: ${origin.name}">${origin.flag}</span>` : ''}
                            </div>
                            <div class="mt-1 flex flex-wrap gap-1">
                                <span class="text-[10px] px-1.5 py-0.5 rounded border ${tInfo.badge}">${tInfo.label}</span>
                                <span class="text-[10px] px-1.5 py-0.5 rounded bg-slate-900 text-slate-300">~${estPop}M</span>
                            </div>
                        </div>
                        <div class="text-right shrink-0">
                            <div class="text-[10px] text-slate-400">Gelir</div>
                            <div class="text-xs font-extrabold text-emerald-400">+${inc} M$</div>
                        </div>
                    </div>

                    <div class="space-y-1.5 text-[10px]">
                        <div>
                            <div class="flex justify-between text-slate-400 mb-0.5"><span>Altyapı</span><span class="text-amber-400 font-bold">Lv.${prov.level}/5</span></div>
                            <div class="w-full h-1.5 bg-slate-950 rounded-full overflow-hidden">
                                <div class="h-full bg-amber-500 transition-all" style="width:${prov.level * 20}%"></div>
                            </div>
                        </div>
                        <div>
                            <div class="flex justify-between text-slate-400 mb-0.5"><span>Sadakat</span><span class="${loyText} font-bold">%${prov.loyalty}</span></div>
                            <div class="w-full h-1.5 bg-slate-950 rounded-full overflow-hidden">
                                <div class="h-full ${loyColor} transition-all" style="width:${prov.loyalty}%"></div>
                            </div>
                        </div>
                    </div>

                    ${isOwn ? `
                    <div class="grid grid-cols-3 gap-1 pt-1 mt-auto">
                        <button onclick="upgradeProvince('${prov.id}')" ${prov.level >= 5 ? 'disabled' : ''} class="px-1.5 py-1.5 rounded-lg text-[10px] font-bold cursor-pointer transition-all ${prov.level >= 5 ? 'bg-slate-700 text-slate-500 cursor-not-allowed' : 'bg-amber-600 hover:bg-amber-500 text-white'}">${prov.level >= 5 ? 'Max' : `⬆ ${upCost}`}</button>
                        <button onclick="stabilizeProvince('${prov.id}')" ${prov.loyalty >= 100 ? 'disabled' : ''} class="px-1.5 py-1.5 rounded-lg text-[10px] font-bold cursor-pointer transition-all ${prov.loyalty >= 100 ? 'bg-slate-700 text-slate-500 cursor-not-allowed' : 'bg-emerald-700 hover:bg-emerald-600 text-white'}">🛡 35</button>
                        <button onclick="recruitProvinceGarrison('${prov.id}')" class="px-1.5 py-1.5 rounded-lg text-[10px] font-bold bg-rose-700 hover:bg-rose-600 text-white cursor-pointer transition-all">⚔ 55</button>
                    </div>` : ''}
                </div>`;
            }).join('');
        }

        const COUNTRY_BLOCS = {
            tur:'nato', grc:'eu_nato', bgr:'eu_nato', rou:'eu_nato', ita:'eu_nato', deu:'eu_nato',
            fra:'eu_nato', esp:'eu_nato', prt:'eu_nato', pol:'eu_nato', hun:'eu_nato', cze:'eu_nato',
            svk:'eu_nato', svn:'eu_nato', hrv:'eu_nato', est:'eu_nato', lva:'eu_nato', ltu:'eu_nato',
            nld:'eu_nato', bel:'eu_nato', lux:'eu_nato', dnk:'eu_nato', fin:'eu_nato', swe:'eu_nato',
            gbr:'nato', nor:'nato', isl:'nato', alb:'nato', mkd:'nato', mne:'nato',
            aut:'eu', irl:'eu', cyp:'eu', mlt:'eu',
            sau:'gcc', kwt:'gcc', bhr:'gcc', qat:'gcc', uae:'gcc', omn:'gcc',
            rus:'csto', blr:'csto', arm:'csto'
        };
        function getCountryBloc(id) {
            return (state.blocs && state.blocs[id]) || COUNTRY_BLOCS[id] || 'none';
        }
        function addTimeline(text, cat = 'info') {
            if (!state.timeline) state.timeline = [];
            state.timeline.unshift({ date: `${MONTHS[state.monthIdx]} ${state.year}`, turn: state.turn, text, cat });
            if (state.timeline.length > 30) state.timeline.pop();
        }

        const RELIGION_COLORS = {
            sunni: '#16a34a',
            shia: '#0891b2',
            ibadi: '#ca8a04',
            jewish: '#2563eb',
            mixed: '#9333ea',
            christian: '#db2777',
            hindu: '#f97316',
            buddhist: '#eab308'
        };

        const TECH_BRANCHES = [
            { id: 'Askeri & Kara', icon: '🪖', color: 'rose' },
            { id: 'İHA & Hava', icon: '🛸', color: 'sky' },
            { id: 'Donanma', icon: '🚢', color: 'cyan' },
            { id: 'Ekonomi & Sanayi', icon: '🏭', color: 'amber' },
            { id: 'Strateji & Siber', icon: '🧠', color: 'violet' }
        ];

        const TECH_NODES = [
            // Askeri & Kara
            { id: 'mil1', branch: 'Askeri & Kara', tier: 1, icon: '🪖', name: 'Modern Piyade', desc: 'Ordu saldırı gücü +%15 artar.', cost: 200, days: 8, bonus: 'armyPower', val: 0.15, req: null },
            { id: 'mil2', branch: 'Askeri & Kara', tier: 2, icon: '🛡️', name: 'Zırhlı Tugay Doktrini', desc: 'Saldırı gücü +%18 artar.', cost: 360, days: 14, bonus: 'armyPower', val: 0.18, req: 'mil1' },
            { id: 'mil3', branch: 'Askeri & Kara', tier: 2, icon: '📦', name: 'Lojistik Optimizasyon', desc: 'Ordu bakım giderleri -%15 azalır.', cost: 380, days: 12, bonus: 'upkeepReduce', val: 0.15, req: 'mil1' },
            { id: 'mil4', branch: 'Askeri & Kara', tier: 3, icon: '🎯', name: 'Hava Savunma Kalkanı', desc: 'Savunma gücü +%25 artar.', cost: 560, days: 20, bonus: 'defense', val: 0.25, req: 'mil2' },

            // İHA & Hava
            { id: 'uav1', branch: 'İHA & Hava', tier: 1, icon: '📡', name: 'Taktik Gözcü İHA', desc: 'Cephede İHA desteği + saldırı +%10.', cost: 190, days: 7, bonus: 'uavPower', val: 0.10, req: null },
            { id: 'uav2', branch: 'İHA & Hava', tier: 2, icon: '🛸', name: 'Yerli SİHA Programı', desc: 'Saldırı gücü +%18, ekstra SİHA uçar.', cost: 350, days: 14, bonus: 'armyPower', val: 0.18, req: 'uav1' },
            { id: 'uav3', branch: 'İHA & Hava', tier: 2, icon: '⚡', name: 'Elektronik Harp Podu', desc: 'Düşman savunmasını zayıflatır (+%10).', cost: 400, days: 15, bonus: 'uavPower', val: 0.10, req: 'uav1' },
            { id: 'uav4', branch: 'İHA & Hava', tier: 3, icon: '🛰️', name: 'Sürü İHA & Uydu Ağı', desc: 'Hava üstünlüğü ve saldırı +%22.', cost: 620, days: 22, bonus: 'armyPower', val: 0.22, req: 'uav2' },

            // Donanma
            { id: 'nav1', branch: 'Donanma', tier: 1, icon: '🚤', name: 'Sahil Koruma Filosu', desc: 'Kıyı savaşlarında +%8 üstünlük.', cost: 180, days: 7, bonus: 'navalPower', val: 0.08, req: null },
            { id: 'nav2', branch: 'Donanma', tier: 2, icon: '🚢', name: 'Modern Fırkateynler', desc: 'Kıyı savaşlarında +%12 üstünlük.', cost: 340, days: 13, bonus: 'navalPower', val: 0.12, req: 'nav1' },
            { id: 'nav3', branch: 'Donanma', tier: 2, icon: '⚓', name: 'Liman Otomasyonu', desc: 'Liman & Boğaz ücretleri +%30 artar.', cost: 360, days: 12, bonus: 'portBonus', val: 0.30, req: 'nav1' },
            { id: 'nav4', branch: 'Donanma', tier: 3, icon: '⛴️', name: 'Amfibi Çıkarma Gücü', desc: 'Deniz desteği & savunma +%15.', cost: 540, days: 18, bonus: 'defense', val: 0.15, req: 'nav2' },

            // Ekonomi & Sanayi
            { id: 'eco1', branch: 'Ekonomi & Sanayi', tier: 1, icon: '💳', name: 'Vergi Dijitalleşmesi', desc: 'Vergi gelirleri +%15 artar.', cost: 170, days: 6, bonus: 'taxBonus', val: 0.15, req: null },
            { id: 'eco2', branch: 'Ekonomi & Sanayi', tier: 2, icon: '🏭', name: 'Organize Sanayi Ağı', desc: 'Fabrika maliyeti düşer, vergi +%18.', cost: 320, days: 11, bonus: 'taxBonus', val: 0.18, req: 'eco1' },
            { id: 'eco3', branch: 'Ekonomi & Sanayi', tier: 2, icon: '📊', name: 'Serbest Ticaret Bölgesi', desc: 'Ticaret gelirleri +%25 artar.', cost: 350, days: 12, bonus: 'tradeBonus', val: 0.25, req: 'eco1' },
            { id: 'eco4', branch: 'Ekonomi & Sanayi', tier: 3, icon: '⚡', name: 'Bölgesel Enerji Merkezi', desc: 'Tüm gelirler +%15 artar.', cost: 600, days: 24, bonus: 'allIncome', val: 0.15, req: 'eco3' },

            // Strateji & Siber
            { id: 'str1', branch: 'Strateji & Siber', tier: 1, icon: '🏛️', name: 'Kriz Yönetim Merkezi', desc: 'İstikrar +6 artar.', cost: 180, days: 6, bonus: 'stability', val: 6, req: null },
            { id: 'str2', branch: 'Strateji & Siber', tier: 2, icon: '💻', name: 'Siber Savunma Birimi', desc: 'Savunma gücü +%10, istikrar +4.', cost: 310, days: 12, bonus: 'defense', val: 0.10, req: 'str1' },
            { id: 'str3', branch: 'Strateji & Siber', tier: 2, icon: '🤝', name: 'Diplomatik Akademi', desc: 'İlişki geliştirme etkisi +%30 artar.', cost: 300, days: 10, bonus: 'diplo', val: 0.30, req: 'str1' },
            { id: 'str4', branch: 'Strateji & Siber', tier: 3, icon: '👑', name: 'Bölgesel Hegemonya', desc: 'Vasallık kabul şansı +%35 artar.', cost: 580, days: 20, bonus: 'vassal', val: 0.35, req: 'str3' }
        ];

        // Denize kıyısı olan ülkeler ve kuş bakışı gemi devriye koordinatları
        const COASTAL_PORTS = {"angola": [{"x": 1046.6, "y": 610.6, "a": 180}, {"x": 1052.4, "y": 591.7, "a": 270}], "alb": [{"x": 1079.9, "y": 236.1, "a": 135}], "uae": [{"x": 1304.3, "y": 344.8, "a": 45}], "argentina": [{"x": 696.7, "y": 738.7, "a": 0}, {"x": 666.8, "y": 759.1, "a": 45}], "australia": [{"x": 1805.0, "y": 590.2, "a": 0}, {"x": 1814.9, "y": 615.9, "a": 0}], "aut": [{"x": 1052.0, "y": 212.5, "a": 135}], "aze": [{"x": 1246.8, "y": 236.2, "a": 0}], "bi": [{"x": 1154.3, "y": 542.0, "a": 90}], "bel": [{"x": 995.9, "y": 171.6, "a": 225}], "bj": [{"x": 1009.7, "y": 469.7, "a": 45}], "bd": [{"x": 1492.5, "y": 368.4, "a": 135}], "bgr": [{"x": 1144.1, "y": 221.6, "a": 0}], "bih": [{"x": 1075.9, "y": 231.4, "a": 135}], "bz": [{"x": 499.3, "y": 399.8, "a": 0}], "bo": [{"x": 590.1, "y": 623.7, "a": 180}], "br": [{"x": 707.2, "y": 474.8, "a": 0}, {"x": 710.9, "y": 498.3, "a": 270}], "bn": [{"x": 1625.0, "y": 480.9, "a": 135}], "canada": [{"x": 657.0, "y": 212.5, "a": 0}, {"x": 568.9, "y": 232.2, "a": 135}], "china": [{"x": 1633.9, "y": 252.2, "a": 0}, {"x": 1615.8, "y": 253.2, "a": 0}], "ci": [{"x": 978.5, "y": 475.3, "a": 45}], "cm": [{"x": 1032.9, "y": 495.3, "a": 135}, {"x": 1028.1, "y": 477.8, "a": 180}], "cd": [{"x": 1058.4, "y": 551.6, "a": 90}, {"x": 1046.4, "y": 533.9, "a": 180}], "cg": [{"x": 1051.8, "y": 540.6, "a": 135}], "co": [{"x": 572.9, "y": 426.2, "a": 180}, {"x": 583.1, "y": 442.8, "a": 45}], "cr": [{"x": 526.1, "y": 431.6, "a": 0}], "cu": [{"x": 556.3, "y": 355.7, "a": 0}], "deu": [{"x": 1045.8, "y": 150.8, "a": 225}, {"x": 1008.0, "y": 160.6, "a": 180}], "dj": [{"x": 1241.0, "y": 428.2, "a": 0}], "dnk": [{"x": 1044.8, "y": 151.5, "a": 0}], "do": [{"x": 597.2, "y": 386.0, "a": 0}], "dz": [{"x": 1022.9, "y": 256.5, "a": 225}, {"x": 966.7, "y": 267.9, "a": 225}], "ec": [{"x": 521.6, "y": 529.7, "a": 180}], "egy": [{"x": 1160.6, "y": 301.4, "a": 180}, {"x": 1176.0, "y": 322.3, "a": 90}], "er": [{"x": 1237.0, "y": 428.4, "a": 45}], "est": [{"x": 1103.9, "y": 120.9, "a": 225}], "et": [{"x": 1215.4, "y": 400.4, "a": 315}, {"x": 1236.3, "y": 421.3, "a": 0}], "fin": [{"x": 1108.7, "y": 121.1, "a": 0}, {"x": 1090.1, "y": 133.9, "a": 90}], "ga": [{"x": 1043.3, "y": 527.7, "a": 135}], "gbr": [{"x": 984.1, "y": 129.5, "a": 0}], "geo": [{"x": 1195.7, "y": 235.0, "a": 180}], "gh": [{"x": 999.2, "y": 469.6, "a": 45}], "gn": [{"x": 907.1, "y": 448.2, "a": 135}], "gm": [{"x": 891.6, "y": 428.9, "a": 90}], "gw": [{"x": 899.9, "y": 434.9, "a": 135}], "gq": [{"x": 1038.8, "y": 495.0, "a": 180}], "grc": [{"x": 1133.4, "y": 239.9, "a": 0}], "gl": [{"x": 941.0, "y": 12.9, "a": 0}, {"x": 923.6, "y": 29.1, "a": 45}], "gt": [{"x": 499.6, "y": 387.5, "a": 0}], "gy": [{"x": 662.9, "y": 452.0, "a": 270}], "hn": [{"x": 531.1, "y": 405.5, "a": 0}], "hrv": [{"x": 1061.2, "y": 221.5, "a": 135}], "ht": [{"x": 598.3, "y": 375.3, "a": 0}], "indonesia": [{"x": 1599.9, "y": 497.0, "a": 135}, {"x": 1617.1, "y": 485.1, "a": 315}], "in": [{"x": 1488.5, "y": 368.3, "a": 45}, {"x": 1468.0, "y": 383.9, "a": 90}], "irl": [{"x": 968.2, "y": 158.2, "a": 0}], "irn": [{"x": 1249.5, "y": 247.8, "a": 0}, {"x": 1263.2, "y": 261.9, "a": 0}], "irq": [{"x": 1254.9, "y": 311.0, "a": 45}], "isl": [{"x": 936.3, "y": 84.5, "a": 0}], "isr": [{"x": 1171.0, "y": 296.3, "a": 135}], "ita": [{"x": 1056.9, "y": 221.2, "a": 90}], "jm": [{"x": 568.0, "y": 387.1, "a": 0}], "jor": [{"x": 1170.4, "y": 294.1, "a": 225}], "japan": [{"x": 1744.6, "y": 263.4, "a": 0}, {"x": 1736.2, "y": 283.2, "a": 90}], "kz": [{"x": 1261.3, "y": 240.2, "a": 135}, {"x": 1238.3, "y": 227.6, "a": 135}], "ke": [{"x": 1230.3, "y": 507.3, "a": 0}, {"x": 1222.1, "y": 524.1, "a": 90}], "kh": [{"x": 1593.6, "y": 439.5, "a": 45}], "kr": [{"x": 1652.9, "y": 271.0, "a": 90}], "kwt": [{"x": 1259.0, "y": 309.4, "a": 0}], "la": [{"x": 1581.7, "y": 374.1, "a": 0}], "lbn": [{"x": 1171.0, "y": 296.3, "a": 135}], "lr": [{"x": 951.8, "y": 475.8, "a": 45}], "ly": [{"x": 1114.5, "y": 291.0, "a": 225}, {"x": 1048.1, "y": 282.5, "a": 270}], "lk": [{"x": 1457.4, "y": 462.0, "a": 0}], "ltu": [{"x": 1075.4, "y": 150.2, "a": 180}], "lva": [{"x": 1095.5, "y": 136.2, "a": 225}], "ma": [{"x": 966.7, "y": 267.9, "a": 225}, {"x": 891.9, "y": 375.8, "a": 90}], "mda": [{"x": 1137.5, "y": 218.4, "a": 45}], "mg": [{"x": 1279.4, "y": 588.9, "a": 0}, {"x": 1277.7, "y": 607.7, "a": 45}], "mx": [{"x": 460.8, "y": 335.9, "a": 0}, {"x": 456.8, "y": 364.4, "a": 0}], "mkd": [{"x": 1109.0, "y": 245.9, "a": 45}], "mm": [{"x": 1529.3, "y": 412.8, "a": 135}, {"x": 1552.8, "y": 427.7, "a": 45}], "mne": [{"x": 1082.5, "y": 235.3, "a": 135}], "mz": [{"x": 1178.2, "y": 673.5, "a": 0}, {"x": 1220.7, "y": 571.8, "a": 0}], "mr": [{"x": 887.3, "y": 396.7, "a": 180}, {"x": 895.3, "y": 380.1, "a": 270}], "mw": [{"x": 1179.9, "y": 584.1, "a": 270}], "malaysia": [{"x": 1665.6, "y": 475.3, "a": 0}], "na": [{"x": 1075.7, "y": 695.2, "a": 135}, {"x": 1067.6, "y": 677.2, "a": 225}], "ng": [{"x": 1035.9, "y": 478.1, "a": 90}, {"x": 1016.2, "y": 482.7, "a": 135}], "ni": [{"x": 531.1, "y": 405.5, "a": 0}], "nor": [{"x": 1113.7, "y": 56.0, "a": 270}, {"x": 1091.0, "y": 56.1, "a": 225}], "omn": [{"x": 1295.3, "y": 394.9, "a": 0}], "pk": [{"x": 1371.6, "y": 357.8, "a": 45}, {"x": 1349.0, "y": 351.6, "a": 135}], "pa": [{"x": 537.8, "y": 446.2, "a": 180}], "pe": [{"x": 588.0, "y": 626.1, "a": 135}, {"x": 575.1, "y": 613.3, "a": 180}], "philippine": [{"x": 1675.2, "y": 383.0, "a": 0}], "papua_new_": [{"x": 1791.0, "y": 568.5, "a": 45}, {"x": 1797.0, "y": 518.5, "a": 0}], "pol": [{"x": 1071.8, "y": 146.7, "a": 225}, {"x": 1054.1, "y": 152.2, "a": 270}], "kp": [{"x": 1671.8, "y": 229.9, "a": 0}], "pse": [{"x": 1170.2, "y": 301.9, "a": 135}], "qat": [{"x": 1281.6, "y": 343.7, "a": 0}], "rou": [{"x": 1137.5, "y": 218.4, "a": 45}], "rw": [{"x": 1172.5, "y": 512.7, "a": 0}], "eh": [{"x": 903.0, "y": 364.9, "a": 180}], "sau": [{"x": 1262.6, "y": 318.5, "a": 0}, {"x": 1273.7, "y": 335.3, "a": 0}], "sd": [{"x": 1202.5, "y": 360.6, "a": 0}, {"x": 1201.2, "y": 382.8, "a": 45}], "sn": [{"x": 890.7, "y": 428.8, "a": 135}], "sl": [{"x": 923.3, "y": 465.8, "a": 90}], "sv": [{"x": 492.5, "y": 427.4, "a": 90}], "srb": [{"x": 1082.5, "y": 235.3, "a": 135}], "sr": [{"x": 692.5, "y": 464.9, "a": 0}], "svn": [{"x": 1057.5, "y": 216.2, "a": 135}], "swe": [{"x": 1080.1, "y": 95.1, "a": 135}, {"x": 1072.8, "y": 112.0, "a": 90}], "sz": [{"x": 1173.2, "y": 667.7, "a": 0}], "syr": [{"x": 1170.9, "y": 299.9, "a": 135}], "tg": [{"x": 1003.6, "y": 466.1, "a": 45}], "th": [{"x": 1564.1, "y": 435.1, "a": 90}, {"x": 1539.3, "y": 440.3, "a": 135}], "tm": [{"x": 1260.4, "y": 263.0, "a": 180}, {"x": 1261.3, "y": 243.7, "a": 225}], "tl": [{"x": 1704.2, "y": 562.1, "a": 0}], "tn": [{"x": 1059.7, "y": 289.1, "a": 0}], "tur": [{"x": 1190.2, "y": 235.3, "a": 180}, {"x": 1175.0, "y": 274.8, "a": 135}], "tw": [{"x": 1669.4, "y": 355.5, "a": 0}], "tz": [{"x": 1178.5, "y": 508.4, "a": 0}, {"x": 1217.1, "y": 539.8, "a": 0}], "ug": [{"x": 1172.0, "y": 506.6, "a": 135}], "ukr": [{"x": 1171.8, "y": 203.7, "a": 135}, {"x": 1166.4, "y": 222.3, "a": 90}], "uy": [{"x": 711.2, "y": 718.6, "a": 0}], "ve": [{"x": 660.2, "y": 448.1, "a": 0}, {"x": 583.9, "y": 438.3, "a": 315}], "vn": [{"x": 1594.6, "y": 371.6, "a": 45}], "yem": [{"x": 1295.3, "y": 394.9, "a": 0}, {"x": 1279.8, "y": 408.1, "a": 90}], "so": [{"x": 1233.6, "y": 512.6, "a": 0}, {"x": 1236.7, "y": 429.4, "a": 315}], "xkx": [{"x": 1082.1, "y": 233.4, "a": 180}], "za": [{"x": 1172.8, "y": 665.4, "a": 0}, {"x": 1175.5, "y": 683.5, "a": 0}], "new_zealan": [{"x": 1894.3, "y": 772.5, "a": 45}], "chile": [{"x": 605.7, "y": 781.0, "a": 135}, {"x": 661.2, "y": 834.8, "a": 0}], "nld": [{"x": 999.1, "y": 172.9, "a": 180}], "prt": [{"x": 955.0, "y": 271.8, "a": 45}], "rus": [{"x": 1673.2, "y": 231.0, "a": 0}, {"x": 1139.6, "y": 91.1, "a": 225}], "esp": [{"x": 968.5, "y": 215.3, "a": 225}, {"x": 1007.3, "y": 230.2, "a": 0}], "fra": [{"x": 1033.0, "y": 227.0, "a": 45}, {"x": 1011.8, "y": 233.3, "a": 135}], "united_sta": [{"x": 551.0, "y": 194.5, "a": 0}, {"x": 545.7, "y": 213.3, "a": 90}], "gf": [{"x": 677.9, "y": 458.9, "a": 270}], "aw": [{"x": 604.4, "y": 422.0, "a": 0}], "ai": [{"x": 645.7, "y": 384.9, "a": 0}], "american_s": [{"x": 39.2, "y": 593.3, "a": 0}], "antigua_an": [{"x": 652.2, "y": 391.9, "a": 0}], "bhr": [{"x": 1275.6, "y": 333.3, "a": 0}], "bahamas": [{"x": 567.1, "y": 340.3, "a": 0}], "bl": [{"x": 646.7, "y": 387.0, "a": 0}], "bm": [{"x": 648.8, "y": 294.0, "a": 0}], "bb": [{"x": 663.0, "y": 418.0, "a": 0}], "comoros": [{"x": 1242.7, "y": 578.4, "a": 0}], "cape_verde": [{"x": 864.7, "y": 403.5, "a": 0}], "cw": [{"x": 610.5, "y": 424.5, "a": 0}], "cayman_isl": [{"x": 544.2, "y": 377.8, "a": 0}], "cyp": [{"x": 1178.0, "y": 277.2, "a": 0}], "dm": [{"x": 653.5, "y": 401.7, "a": 0}], "falkland_i": [{"x": 711.6, "y": 829.8, "a": 0}], "faeroe_isl": [{"x": 966.1, "y": 109.0, "a": 0}], "federated_": [{"x": 1892.7, "y": 457.1, "a": 0}], "gd": [{"x": 650.7, "y": 424.5, "a": 0}], "gu": [{"x": 1812.3, "y": 415.5, "a": 0}], "saint_kitt": [{"x": 647.1, "y": 390.5, "a": 0}], "lc": [{"x": 655.2, "y": 413.8, "a": 0}], "mf": [{"x": 645.7, "y": 386.0, "a": 0}], "mv": [{"x": 1414.4, "y": 474.8, "a": 0}], "mh": [{"x": 1965.3, "y": 456.0, "a": 0}], "mlt": [{"x": 1075.4, "y": 271.7, "a": 0}], "northern_m": [{"x": 1816.0, "y": 404.4, "a": 0}], "ms": [{"x": 649.7, "y": 393.9, "a": 0}], "mauritius": [{"x": 1319.2, "y": 630.8, "a": 0}], "new_caledo": [{"x": 1911.1, "y": 630.8, "a": 0}], "nr": [{"x": 1944.5, "y": 505.3, "a": 0}], "pw": [{"x": 1759.2, "y": 453.1, "a": 0}], "puerto_ric": [{"x": 623.7, "y": 383.0, "a": 0}], "french_pol": [{"x": 163.2, "y": 615.5, "a": 0}], "solomon_is": [{"x": 1897.6, "y": 570.5, "a": 45}], "s_o_tom_an": [{"x": 1035.4, "y": 501.3, "a": 0}], "sx": [{"x": 645.7, "y": 386.0, "a": 0}], "seychelles": [{"x": 1260.5, "y": 562.1, "a": 0}], "turks_and_": [{"x": 599.2, "y": 361.6, "a": 0}], "tonga": [{"x": 23.4, "y": 637.4, "a": 0}], "trinidad_a": [{"x": 654.3, "y": 432.2, "a": 0}], "tv": [{"x": 1990.8, "y": 564.7, "a": 135}], "vc": [{"x": 653.7, "y": 417.4, "a": 0}], "vg": [{"x": 637.6, "y": 383.4, "a": 0}], "united_sta2": [{"x": 636.0, "y": 387.8, "a": 0}], "vanuatu": [{"x": 1935.1, "y": 601.9, "a": 0}], "samoa": [{"x": 28.9, "y": 588.5, "a": 0}], "bqse": [{"x": 645.8, "y": 389.6, "a": 0}], "bqsa": [{"x": 644.3, "y": 388.7, "a": 0}], "mq": [{"x": 655.5, "y": 406.9, "a": 0}], "canary_isl": [{"x": 906.3, "y": 326.5, "a": 45}], "yt": [{"x": 1251.7, "y": 583.1, "a": 0}], "re": [{"x": 1306.5, "y": 635.8, "a": 0}], "guadeloupe": [{"x": 652.7, "y": 397.3, "a": 0}], "fiji": [{"x": 1995.1, "y": 613.2, "a": 0}]};

        let activeTechBranchFilter = 'all';
        let factoriesDirty = true;
        let navalDomCache = {};
        let uavDomCache = {};
        const STRAITS_CONFIG = [
            { id: 'tur_straits', owner: 'tur', name: 'İstanbul & Çanakkale Boğazları', icon: '🌉', defaultFee: 40 },
            { id: 'suez', owner: 'egy', name: 'Süveyş Kanalı', icon: '🚢', defaultFee: 55 },
            { id: 'hormuz', owner: 'irn', name: 'Hürmüz Boğazı', icon: '🛢️', defaultFee: 45 },
            { id: 'bab_el_mandeb', owner: 'yem', name: 'Babülmendep Boğazı', icon: '⚓', defaultFee: 30 },
            { id: 'gibraltar', owner: 'esp', name: 'Cebelitarık Boğazı', icon: '🌊', defaultFee: 35 },
            { id: 'kiel_danish', owner: 'dnk', name: 'Danimarka & Kiel Boğazları', icon: '⛵', defaultFee: 28 },
            { id: 'kerch', owner: 'rus', name: 'Kerç Boğazı', icon: '⚓', defaultFee: 25 },
            { id: 'panama', owner: 'pa', name: 'Panama Kanalı', icon: '🚢', defaultFee: 60 }
        ];

        let shipUnits = [];
        let uavUnits = [];
        let missileUnits = [];
        let missileDomCache = {};
        let ambientRafId = null;
        const LAND_NEIGHBORS = {"af": ["china", "irn", "pk", "tj", "tm", "uz"], "angola": ["bw", "cd", "cg", "na", "zm"], "alb": ["grc", "mkd", "mne", "srb", "xkx"], "uae": ["omn", "qat", "sau"], "argentina": ["bo", "chile", "py", "uy"], "arm": ["aze", "geo", "irn", "tur"], "australia": [], "aut": ["che", "cze", "deu", "hrv", "hun", "ita", "svk", "svn"], "aze": ["arm", "geo", "irn", "tur"], "bi": ["cd", "rw", "tz"], "bel": ["deu", "fra", "lux", "nld"], "bj": ["bf", "gh", "ne", "ng", "tg"], "bf": ["bj", "ci", "gh", "ml", "ne", "tg"], "bd": ["in", "mm", "np"], "bgr": ["grc", "mkd", "rou", "srb", "tur"], "bih": ["hrv", "mne", "srb"], "blr": ["ltu", "lva", "pol", "rus", "ukr"], "bz": ["gt", "mx"], "bo": ["argentina", "br", "chile", "pe", "py"], "br": ["bo", "co", "gf", "gy", "pe", "py", "sr", "uy", "ve"], "bn": ["indonesia", "malaysia"], "bt": ["china", "in"], "bw": ["angola", "na", "za", "zm", "zw"], "cf": ["cd", "cg", "cm", "sd", "ss", "td"], "canada": ["gl", "united_sta"], "che": ["aut", "deu", "fra", "ita"], "china": ["af", "bt", "in", "kg", "kp", "kz", "la", "mm", "mn", "np", "pk", "rus", "tj", "vn"], "ci": ["bf", "gh", "gn", "lr", "ml"], "cm": ["cf", "cg", "ga", "gq", "ne", "ng", "td"], "cd": ["angola", "bi", "cf", "cg", "rw", "ss", "tz", "ug", "zm"], "cg": ["angola", "cd", "cf", "cm", "ga"], "co": ["br", "ec", "pa", "pe", "ve"], "cr": ["ni", "pa"], "cu": [], "cze": ["aut", "deu", "hun", "pol", "svk"], "deu": ["aut", "bel", "che", "cze", "dnk", "fra", "ita", "lux", "nld", "pol"], "dj": ["er", "et", "so", "yem"], "dnk": ["deu", "swe"], "do": ["ht"], "dz": ["eh", "ly", "ma", "ml", "mr", "ne", "tn"], "ec": ["co", "pe"], "egy": ["isr", "jor", "ly", "sau", "sd"], "er": ["dj", "et", "sd", "yem"], "est": ["lva"], "et": ["dj", "er", "ke", "sd", "so", "ss"], "fin": ["nor", "rus", "swe"], "ga": ["cg", "cm", "gq"], "gbr": ["fra", "irl"], "geo": ["arm", "aze", "rus", "tur"], "gh": ["bf", "bj", "ci", "tg"], "gn": ["ci", "gw", "lr", "ml", "sl", "sn"], "gm": ["sn"], "gw": ["gn", "sn"], "gq": ["cm", "ga"], "grc": ["alb", "bgr", "mkd", "tur"], "gl": ["canada"], "gt": ["bz", "hn", "mx", "sv"], "gy": ["br", "sr", "ve"], "hn": ["gt", "ni", "sv"], "hrv": ["aut", "bih", "hun", "ita", "mne", "srb", "svn"], "ht": ["do"], "hun": ["aut", "cze", "hrv", "rou", "srb", "svk", "svn", "ukr"], "indonesia": ["bn", "malaysia", "papua_new_", "tl"], "in": ["bd", "bt", "china", "mm", "np", "pk"], "irl": ["gbr"], "irn": ["af", "arm", "aze", "irq", "kwt", "pk", "tm", "tur"], "irq": ["irn", "jor", "kwt", "sau", "syr", "tur"], "isl": [], "isr": ["egy", "jor", "lbn", "pse", "sau", "syr"], "ita": ["aut", "che", "deu", "fra", "hrv", "svn"], "jm": [], "jor": ["egy", "irq", "isr", "lbn", "pse", "sau", "syr"], "japan": ["rus"], "kz": ["china", "kg", "mn", "rus", "tm", "uz"], "ke": ["et", "so", "ss", "tz", "ug"], "kg": ["china", "kz", "tj", "uz"], "kh": ["la", "th", "vn"], "kr": ["kp"], "kwt": ["irn", "irq", "sau"], "la": ["china", "kh", "mm", "th", "vn"], "lbn": ["isr", "jor", "syr"], "lr": ["ci", "gn", "sl"], "ly": ["dz", "egy", "ne", "sd", "td", "tn"], "lk": [], "ls": ["za"], "ltu": ["blr", "lva", "pol", "rus"], "lux": ["bel", "deu", "fra"], "lva": ["blr", "est", "ltu", "rus"], "ma": ["dz", "eh", "esp", "mr"], "mda": ["rou", "ukr"], "mg": [], "mx": ["bz", "gt", "united_sta"], "mkd": ["alb", "bgr", "grc", "srb", "xkx"], "ml": ["bf", "ci", "dz", "gn", "mr", "ne", "sn"], "mm": ["bd", "china", "in", "la", "th"], "mne": ["alb", "bih", "hrv", "srb", "xkx"], "mn": ["china", "kz", "rus"], "mz": ["mw", "sz", "tz", "za", "zm", "zw"], "mr": ["dz", "eh", "ma", "ml", "sn"], "mw": ["mz", "tz", "zm"], "malaysia": ["bn", "indonesia", "th"], "na": ["angola", "bw", "za", "zm", "zw"], "ne": ["bf", "bj", "cm", "dz", "ly", "ml", "ng", "td"], "ng": ["bj", "cm", "ne", "td"], "ni": ["cr", "hn", "sv"], "nor": ["fin", "swe"], "np": ["bd", "china", "in"], "omn": ["sau", "uae", "yem"], "pk": ["af", "china", "in", "irn", "tj"], "pa": ["co", "cr"], "pe": ["bo", "br", "chile", "co", "ec"], "philippine": [], "papua_new_": ["indonesia", "solomon_is"], "pol": ["blr", "cze", "deu", "ltu", "rus", "svk", "ukr"], "kp": ["china", "kr", "rus"], "py": ["argentina", "bo", "br"], "pse": ["isr", "jor", "syr"], "qat": ["bhr", "sau", "uae"], "rou": ["bgr", "hun", "mda", "srb", "ukr"], "rw": ["bi", "cd", "tz", "ug"], "eh": ["dz", "ma", "mr"], "sau": ["bhr", "egy", "irq", "isr", "jor", "kwt", "omn", "qat", "uae", "yem"], "sd": ["cf", "egy", "er", "et", "ly", "ss", "td"], "ss": ["cd", "cf", "et", "ke", "sd", "ug"], "sn": ["gm", "gn", "gw", "ml", "mr"], "sl": ["gn", "lr"], "sv": ["gt", "hn", "ni"], "srb": ["alb", "bgr", "bih", "hrv", "hun", "mkd", "mne", "rou", "xkx"], "sr": ["br", "gf", "gy"], "svk": ["aut", "cze", "hun", "pol", "ukr"], "svn": ["aut", "hrv", "hun", "ita"], "swe": ["dnk", "fin", "nor"], "sz": ["mz", "za"], "syr": ["irq", "isr", "jor", "lbn", "pse", "tur"], "td": ["cf", "cm", "ly", "ne", "ng", "sd"], "tg": ["bf", "bj", "gh"], "th": ["kh", "la", "malaysia", "mm"], "tj": ["af", "china", "kg", "pk", "uz"], "tm": ["af", "irn", "kz", "uz"], "tl": ["indonesia"], "tn": ["dz", "ly"], "tur": ["arm", "aze", "bgr", "geo", "grc", "irn", "irq", "syr"], "tw": [], "tz": ["bi", "cd", "ke", "mw", "mz", "rw", "ug", "zm"], "ug": ["cd", "ke", "rw", "ss", "tz"], "ukr": ["blr", "hun", "mda", "pol", "rou", "rus", "svk"], "uy": ["argentina", "br"], "uz": ["af", "kg", "kz", "tj", "tm"], "ve": ["aw", "br", "co", "gy", "trinidad_a"], "vn": ["china", "kh", "la"], "yem": ["dj", "er", "omn", "sau"], "zm": ["angola", "bw", "cd", "mw", "mz", "na", "tz", "zw"], "zw": ["bw", "mz", "na", "za", "zm"], "so": ["dj", "et", "ke"], "xkx": ["alb", "mkd", "mne", "srb"], "za": ["bw", "ls", "mz", "na", "sz", "zw"], "new_zealan": [], "chile": ["argentina", "bo", "pe"], "nld": ["bel", "cw", "deu"], "prt": ["esp"], "rus": ["blr", "china", "fin", "geo", "japan", "kp", "kz", "ltu", "lva", "mn", "pol", "ukr"], "esp": ["fra", "ma", "prt"], "fra": ["bel", "che", "deu", "esp", "gbr", "ita", "lux"], "united_sta": ["canada", "mx"], "gf": ["br", "sr"], "aw": ["ve"], "ai": ["bl", "mf", "sx"], "american_s": [], "antigua_an": ["ms"], "bhr": ["qat", "sau"], "bahamas": [], "bl": ["ai", "bqsa", "bqse", "mf", "saint_kitt", "sx"], "bm": [], "bb": [], "comoros": [], "cape_verde": [], "cw": ["nld"], "cayman_isl": [], "cyp": [], "dm": ["guadeloupe", "mq"], "falkland_i": [], "faeroe_isl": [], "federated_": [], "gd": [], "gu": [], "saint_kitt": ["bl", "bqsa", "bqse", "ms"], "lc": ["mq", "vc"], "mf": ["ai", "bl", "bqsa", "sx"], "mv": [], "mh": [], "mlt": [], "northern_m": [], "ms": ["antigua_an", "guadeloupe", "saint_kitt"], "mauritius": [], "new_caledo": [], "nr": [], "pw": [], "puerto_ric": ["united_sta2"], "french_pol": [], "solomon_is": ["papua_new_"], "s_o_tom_an": [], "sx": ["ai", "bl", "bqsa", "mf"], "seychelles": [], "turks_and_": [], "tonga": [], "trinidad_a": ["ve"], "tv": [], "vc": ["lc"], "vg": ["united_sta2"], "united_sta2": ["puerto_ric", "vg"], "vanuatu": [], "samoa": [], "bqse": ["bl", "bqsa", "saint_kitt"], "bqsa": ["bl", "bqse", "mf", "saint_kitt", "sx"], "mq": ["dm", "lc"], "canary_isl": [], "yt": [], "re": [], "guadeloupe": ["dm", "ms"], "fiji": []};

        const BORDER_CROSSINGS = {"af_china": {"x": 1383.0, "y": 261.6}, "af_irn": {"x": 1317.9, "y": 310.3}, "af_pk": {"x": 1384.5, "y": 263.4}, "af_tj": {"x": 1383.0, "y": 261.6}, "af_tm": {"x": 1338.3, "y": 262.0}, "af_uz": {"x": 1338.3, "y": 262.0}, "angola_bw": {"x": 1116.1, "y": 615.4}, "angola_cd": {"x": 1058.4, "y": 540.1}, "angola_cg": {"x": 1059.9, "y": 532.5}, "angola_na": {"x": 1116.2, "y": 614.3}, "angola_zm": {"x": 1116.2, "y": 614.3}, "alb_grc": {"x": 1095.7, "y": 239.7}, "alb_mkd": {"x": 1092.9, "y": 233.3}, "alb_mne": {"x": 1086.6, "y": 233.2}, "alb_srb": {"x": 1090.2, "y": 227.9}, "alb_xkx": {"x": 1089.8, "y": 228.6}, "omn_uae": {"x": 1296.2, "y": 336.7}, "qat_uae": {"x": 1270.8, "y": 345.0}, "sau_uae": {"x": 1292.3, "y": 356.0}, "argentina_bo": {"x": 638.6, "y": 644.7}, "argentina_py": {"x": 667.7, "y": 663.4}, "argentina_uy": {"x": 672.9, "y": 695.8}, "argentina_chile": {"x": 669.1, "y": 851.7}, "arm_aze": {"x": 1230.8, "y": 253.0}, "arm_geo": {"x": 1212.8, "y": 238.2}, "arm_irn": {"x": 1230.8, "y": 253.0}, "arm_tur": {"x": 1220.8, "y": 246.9}, "aut_che": {"x": 1034.4, "y": 197.5}, "aut_cze": {"x": 1053.8, "y": 189.0}, "aut_deu": {"x": 1034.4, "y": 197.5}, "aut_hrv": {"x": 1068.8, "y": 202.8}, "aut_hun": {"x": 1071.0, "y": 193.7}, "aut_ita": {"x": 1038.8, "y": 201.5}, "aut_svk": {"x": 1070.6, "y": 190.8}, "aut_svn": {"x": 1067.8, "y": 201.7}, "aze_geo": {"x": 1219.8, "y": 237.2}, "aze_irn": {"x": 1229.0, "y": 253.2}, "aze_tur": {"x": 1220.8, "y": 246.9}, "bi_cd": {"x": 1150.8, "y": 520.1}, "bi_rw": {"x": 1150.8, "y": 520.1}, "bi_tz": {"x": 1154.9, "y": 530.4}, "bel_deu": {"x": 1016.5, "y": 177.1}, "bel_lux": {"x": 1016.1, "y": 181.3}, "bel_nld": {"x": 1016.5, "y": 177.1}, "bel_fra": {"x": 1014.4, "y": 185.0}, "bf_bj": {"x": 991.4, "y": 431.2}, "bj_gh": {"x": 989.5, "y": 435.5}, "bj_ne": {"x": 998.5, "y": 425.2}, "bj_ng": {"x": 1006.7, "y": 427.0}, "bj_tg": {"x": 996.9, "y": 462.4}, "bf_ci": {"x": 970.4, "y": 439.9}, "bf_gh": {"x": 986.5, "y": 431.1}, "bf_ml": {"x": 988.5, "y": 406.0}, "bf_ne": {"x": 988.5, "y": 406.0}, "bf_tg": {"x": 991.4, "y": 431.2}, "bd_in": {"x": 1476.2, "y": 350.1}, "bd_mm": {"x": 1500.6, "y": 360.3}, "bd_np": {"x": 1472.0, "y": 332.1}, "bgr_grc": {"x": 1121.5, "y": 233.5}, "bgr_mkd": {"x": 1105.5, "y": 236.6}, "bgr_rou": {"x": 1102.0, "y": 218.2}, "bgr_srb": {"x": 1101.9, "y": 230.3}, "bgr_tur": {"x": 1131.1, "y": 232.3}, "bih_hrv": {"x": 1083.0, "y": 214.3}, "bih_mne": {"x": 1084.9, "y": 222.7}, "bih_srb": {"x": 1083.0, "y": 214.3}, "blr_ltu": {"x": 1098.5, "y": 158.0}, "blr_lva": {"x": 1111.1, "y": 147.6}, "blr_pol": {"x": 1100.8, "y": 172.3}, "blr_ukr": {"x": 1136.3, "y": 169.4}, "blr_rus": {"x": 1138.1, "y": 157.6}, "bz_gt": {"x": 487.8, "y": 399.8}, "bz_mx": {"x": 488.1, "y": 387.5}, "bo_br": {"x": 662.5, "y": 631.4}, "bo_pe": {"x": 597.2, "y": 614.7}, "bo_py": {"x": 662.5, "y": 631.4}, "bo_chile": {"x": 604.8, "y": 626.4}, "br_co": {"x": 592.8, "y": 509.0}, "br_gy": {"x": 665.8, "y": 489.6}, "br_pe": {"x": 588.5, "y": 572.5}, "br_py": {"x": 686.5, "y": 659.6}, "br_sr": {"x": 665.8, "y": 489.6}, "br_uy": {"x": 697.6, "y": 715.0}, "br_ve": {"x": 606.7, "y": 494.2}, "br_gf": {"x": 679.8, "y": 488.3}, "bn_indonesia": {"x": 1641.2, "y": 474.1}, "bn_malaysia": {"x": 1633.1, "y": 472.8}, "bt_china": {"x": 1478.8, "y": 320.2}, "bt_in": {"x": 1491.4, "y": 325.6}, "bw_na": {"x": 1096.2, "y": 660.8}, "bw_zm": {"x": 1126.6, "y": 615.2}, "bw_zw": {"x": 1127.6, "y": 615.7}, "bw_za": {"x": 1149.7, "y": 643.7}, "cf_cm": {"x": 1077.1, "y": 487.3}, "cd_cf": {"x": 1141.3, "y": 468.2}, "cf_cg": {"x": 1090.9, "y": 479.3}, "cf_sd": {"x": 1121.3, "y": 446.5}, "cf_ss": {"x": 1121.3, "y": 446.5}, "cf_td": {"x": 1072.8, "y": 454.2}, "canada_gl": {"x": 766.7, "y": 8.9}, "canada_united_sta": {"x": 372.4, "y": 135.1}, "che_deu": {"x": 1023.7, "y": 196.9}, "che_ita": {"x": 1038.8, "y": 201.5}, "che_fra": {"x": 1020.3, "y": 199.0}, "china_in": {"x": 1496.9, "y": 317.9}, "china_kz": {"x": 1404.0, "y": 210.0}, "china_kg": {"x": 1372.4, "y": 248.7}, "china_la": {"x": 1552.9, "y": 357.6}, "china_mm": {"x": 1547.9, "y": 361.5}, "china_mn": {"x": 1574.5, "y": 204.6}, "china_np": {"x": 1440.7, "y": 312.7}, "china_pk": {"x": 1383.8, "y": 262.5}, "china_kp": {"x": 1660.3, "y": 229.9}, "china_tj": {"x": 1383.0, "y": 261.6}, "china_vn": {"x": 1572.5, "y": 354.3}, "china_rus": {"x": 1661.0, "y": 230.4}, "ci_gh": {"x": 970.4, "y": 439.9}, "ci_gn": {"x": 938.6, "y": 452.5}, "ci_lr": {"x": 942.7, "y": 473.8}, "ci_ml": {"x": 955.9, "y": 435.2}, "cg_cm": {"x": 1077.1, "y": 487.3}, "cm_ga": {"x": 1060.5, "y": 487.3}, "cm_gq": {"x": 1050.3, "y": 487.3}, "cm_ne": {"x": 1066.2, "y": 421.7}, "cm_ng": {"x": 1066.2, "y": 421.7}, "cm_td": {"x": 1072.8, "y": 454.2}, "cd_cg": {"x": 1085.7, "y": 506.6}, "cd_rw": {"x": 1154.0, "y": 510.4}, "cd_ss": {"x": 1141.3, "y": 468.2}, "cd_tz": {"x": 1153.7, "y": 537.4}, "cd_ug": {"x": 1160.8, "y": 486.8}, "cd_zm": {"x": 1158.8, "y": 555.0}, "cg_ga": {"x": 1060.5, "y": 487.3}, "co_ec": {"x": 556.6, "y": 501.3}, "co_pa": {"x": 546.8, "y": 452.3}, "co_pe": {"x": 590.5, "y": 529.4}, "co_ve": {"x": 606.6, "y": 494.2}, "cr_ni": {"x": 514.6, "y": 431.6}, "cr_pa": {"x": 520.3, "y": 440.4}, "cze_deu": {"x": 1053.8, "y": 189.0}, "cze_hun": {"x": 1070.8, "y": 192.2}, "cze_pol": {"x": 1059.7, "y": 175.2}, "cze_svk": {"x": 1079.5, "y": 185.2}, "deu_dnk": {"x": 1033.3, "y": 151.5}, "deu_ita": {"x": 1038.7, "y": 200.2}, "deu_lux": {"x": 1016.9, "y": 185.4}, "deu_pol": {"x": 1053.9, "y": 158.9}, "deu_nld": {"x": 1016.5, "y": 177.1}, "deu_fra": {"x": 1026.5, "y": 188.2}, "dj_er": {"x": 1228.9, "y": 420.3}, "dj_et": {"x": 1227.6, "y": 431.7}, "dj_yem": {"x": 1230.7, "y": 421.5}, "dj_so": {"x": 1229.5, "y": 428.2}, "dnk_swe": {"x": 1045.0, "y": 144.1}, "do_ht": {"x": 586.8, "y": 375.3}, "dz_ly": {"x": 1037.9, "y": 307.2}, "dz_ma": {"x": 974.8, "y": 276.0}, "dz_ml": {"x": 1010.2, "y": 378.8}, "dz_mr": {"x": 959.2, "y": 341.5}, "dz_ne": {"x": 1052.8, "y": 351.1}, "dz_eh": {"x": 938.7, "y": 325.9}, "dz_tn": {"x": 1031.0, "y": 264.6}, "ec_pe": {"x": 559.0, "y": 502.8}, "egy_isr": {"x": 1172.1, "y": 301.4}, "egy_jor": {"x": 1176.7, "y": 312.4}, "egy_ly": {"x": 1125.1, "y": 360.6}, "egy_sau": {"x": 1176.9, "y": 312.9}, "egy_sd": {"x": 1191.0, "y": 360.6}, "er_et": {"x": 1224.8, "y": 421.3}, "er_sd": {"x": 1191.0, "y": 409.2}, "er_yem": {"x": 1230.0, "y": 420.5}, "est_lva": {"x": 1112.8, "y": 136.5}, "et_ke": {"x": 1223.5, "y": 476.7}, "et_sd": {"x": 1178.1, "y": 441.1}, "et_ss": {"x": 1178.1, "y": 441.1}, "et_so": {"x": 1227.6, "y": 431.7}, "fin_nor": {"x": 1104.1, "y": 70.1}, "fin_swe": {"x": 1088.2, "y": 87.0}, "fin_rus": {"x": 1104.5, "y": 73.9}, "ga_gq": {"x": 1050.3, "y": 487.3}, "gbr_irl": {"x": 956.7, "y": 158.2}, "fra_gbr": {"x": 993.9, "y": 175.1}, "geo_tur": {"x": 1212.8, "y": 238.2}, "geo_rus": {"x": 1215.7, "y": 227.9}, "gh_tg": {"x": 986.5, "y": 431.1}, "gn_gw": {"x": 901.0, "y": 430.9}, "gn_lr": {"x": 938.6, "y": 452.5}, "gn_ml": {"x": 921.5, "y": 421.9}, "gn_sn": {"x": 909.2, "y": 421.0}, "gn_sl": {"x": 928.5, "y": 447.9}, "gm_sn": {"x": 891.6, "y": 417.4}, "gw_sn": {"x": 909.2, "y": 421.0}, "grc_mkd": {"x": 1095.7, "y": 239.7}, "grc_tur": {"x": 1121.9, "y": 239.9}, "gt_hn": {"x": 491.6, "y": 400.8}, "gt_mx": {"x": 488.1, "y": 387.5}, "gt_sv": {"x": 484.4, "y": 409.2}, "gy_sr": {"x": 662.9, "y": 463.5}, "gy_ve": {"x": 642.5, "y": 468.4}, "hn_ni": {"x": 519.6, "y": 405.5}, "hn_sv": {"x": 492.5, "y": 415.9}, "hrv_hun": {"x": 1081.5, "y": 207.6}, "hrv_ita": {"x": 1056.3, "y": 209.9}, "hrv_mne": {"x": 1082.0, "y": 228.3}, "hrv_srb": {"x": 1081.5, "y": 207.6}, "hrv_svn": {"x": 1055.8, "y": 210.2}, "hun_rou": {"x": 1099.7, "y": 195.3}, "hun_srb": {"x": 1088.4, "y": 206.3}, "hun_svk": {"x": 1071.0, "y": 193.7}, "hun_svn": {"x": 1069.8, "y": 203.9}, "hun_ukr": {"x": 1099.2, "y": 193.6}, "indonesia_malaysia": {"x": 1608.0, "y": 488.9}, "indonesia_papua_new_": {"x": 1785.5, "y": 518.5}, "indonesia_tl": {"x": 1692.8, "y": 560.2}, "in_mm": {"x": 1518.9, "y": 320.4}, "in_np": {"x": 1427.6, "y": 308.0}, "in_pk": {"x": 1366.7, "y": 345.4}, "irn_irq": {"x": 1250.8, "y": 309.7}, "irn_kwt": {"x": 1249.9, "y": 311.0}, "irn_pk": {"x": 1317.9, "y": 310.3}, "irn_tm": {"x": 1271.9, "y": 263.0}, "irn_tur": {"x": 1219.7, "y": 258.1}, "irq_jor": {"x": 1198.1, "y": 295.3}, "irq_kwt": {"x": 1247.5, "y": 309.4}, "irq_sau": {"x": 1240.5, "y": 315.0}, "irq_syr": {"x": 1195.0, "y": 287.5}, "irq_tur": {"x": 1223.5, "y": 263.2}, "isr_jor": {"x": 1179.0, "y": 291.8}, "isr_lbn": {"x": 1179.1, "y": 288.2}, "isr_pse": {"x": 1178.3, "y": 293.8}, "isr_sau": {"x": 1176.9, "y": 312.9}, "isr_syr": {"x": 1179.1, "y": 288.2}, "ita_svn": {"x": 1055.9, "y": 203.9}, "fra_ita": {"x": 1024.4, "y": 221.6}, "jor_lbn": {"x": 1178.1, "y": 290.6}, "jor_pse": {"x": 1178.1, "y": 299.7}, "jor_sau": {"x": 1198.1, "y": 295.3}, "jor_syr": {"x": 1179.0, "y": 291.8}, "japan_rus": {"x": 1704.8, "y": 208.6}, "kg_kz": {"x": 1397.0, "y": 229.2}, "kz_mn": {"x": 1419.4, "y": 186.6}, "kz_tm": {"x": 1276.8, "y": 236.8}, "kz_uz": {"x": 1352.7, "y": 230.7}, "kz_rus": {"x": 1418.6, "y": 186.9}, "ke_ss": {"x": 1179.0, "y": 474.5}, "ke_tz": {"x": 1208.4, "y": 531.8}, "ke_ug": {"x": 1179.0, "y": 474.5}, "ke_so": {"x": 1223.5, "y": 476.7}, "kg_tj": {"x": 1372.4, "y": 248.7}, "kg_uz": {"x": 1352.7, "y": 230.7}, "kh_la": {"x": 1589.8, "y": 410.6}, "kh_th": {"x": 1564.1, "y": 423.6}, "kh_vn": {"x": 1589.8, "y": 410.6}, "kp_kr": {"x": 1652.9, "y": 259.5}, "kwt_sau": {"x": 1251.1, "y": 318.5}, "la_mm": {"x": 1543.5, "y": 370.7}, "la_th": {"x": 1577.5, "y": 410.2}, "la_vn": {"x": 1589.8, "y": 410.6}, "lbn_syr": {"x": 1179.1, "y": 288.2}, "lr_sl": {"x": 928.5, "y": 447.9}, "ly_ne": {"x": 1068.6, "y": 355.0}, "ly_sd": {"x": 1125.1, "y": 360.6}, "ly_td": {"x": 1119.2, "y": 376.1}, "ly_tn": {"x": 1037.9, "y": 307.2}, "ls_za": {"x": 1139.1, "y": 697.9}, "ltu_lva": {"x": 1111.1, "y": 147.6}, "ltu_pol": {"x": 1098.5, "y": 158.0}, "ltu_rus": {"x": 1094.6, "y": 155.4}, "fra_lux": {"x": 1016.9, "y": 185.4}, "lva_rus": {"x": 1116.3, "y": 140.7}, "ma_mr": {"x": 920.3, "y": 335.0}, "eh_ma": {"x": 938.9, "y": 324.3}, "esp_ma": {"x": 958.2, "y": 271.7}, "mda_rou": {"x": 1118.9, "y": 193.1}, "mda_ukr": {"x": 1129.4, "y": 210.3}, "mx_united_sta": {"x": 449.3, "y": 335.9}, "mkd_srb": {"x": 1097.8, "y": 230.8}, "mkd_xkx": {"x": 1092.9, "y": 233.3}, "ml_mr": {"x": 918.0, "y": 408.0}, "ml_ne": {"x": 1010.2, "y": 378.8}, "ml_sn": {"x": 918.0, "y": 408.0}, "mm_th": {"x": 1543.5, "y": 370.7}, "mne_srb": {"x": 1090.6, "y": 227.2}, "mne_xkx": {"x": 1090.6, "y": 227.2}, "mn_rus": {"x": 1500.2, "y": 180.3}, "mw_mz": {"x": 1182.3, "y": 588.9}, "mz_sz": {"x": 1162.6, "y": 673.5}, "mz_tz": {"x": 1183.2, "y": 575.5}, "mz_zm": {"x": 1156.2, "y": 601.4}, "mz_zw": {"x": 1159.4, "y": 644.7}, "mz_za": {"x": 1166.7, "y": 673.5}, "eh_mr": {"x": 891.5, "y": 367.0}, "mr_sn": {"x": 918.0, "y": 408.0}, "mw_tz": {"x": 1171.4, "y": 561.1}, "mw_zm": {"x": 1173.0, "y": 591.5}, "malaysia_th": {"x": 1558.9, "y": 465.3}, "na_zm": {"x": 1116.2, "y": 614.3}, "na_zw": {"x": 1127.1, "y": 615.4}, "na_za": {"x": 1096.2, "y": 660.8}, "ne_ng": {"x": 1066.2, "y": 421.7}, "ne_td": {"x": 1068.6, "y": 355.0}, "ng_td": {"x": 1069.3, "y": 423.8}, "ni_sv": {"x": 492.4, "y": 418.1}, "nor_swe": {"x": 1036.8, "y": 128.2}, "omn_sau": {"x": 1276.4, "y": 379.8}, "omn_yem": {"x": 1283.8, "y": 394.9}, "pk_tj": {"x": 1367.8, "y": 266.7}, "chile_pe": {"x": 596.1, "y": 618.0}, "papua_new__solomon_is": {"x": 1866.8, "y": 546.5}, "pol_svk": {"x": 1098.1, "y": 187.7}, "pol_ukr": {"x": 1104.0, "y": 177.7}, "pol_rus": {"x": 1079.9, "y": 154.8}, "kp_rus": {"x": 1661.7, "y": 231.0}, "pse_syr": {"x": 1178.6, "y": 292.8}, "qat_sau": {"x": 1270.1, "y": 343.7}, "bhr_qat": {"x": 1266.0, "y": 335.0}, "rou_srb": {"x": 1102.0, "y": 218.2}, "rou_ukr": {"x": 1129.4, "y": 210.3}, "rw_tz": {"x": 1158.8, "y": 509.1}, "rw_ug": {"x": 1154.0, "y": 510.4}, "sau_yem": {"x": 1276.4, "y": 379.8}, "bhr_sau": {"x": 1263.3, "y": 333.3}, "sd_ss": {"x": 1178.1, "y": 441.1}, "sd_td": {"x": 1115.3, "y": 430.3}, "ss_ug": {"x": 1179.0, "y": 474.5}, "srb_xkx": {"x": 1097.8, "y": 230.8}, "gf_sr": {"x": 677.3, "y": 487.0}, "svk_ukr": {"x": 1096.9, "y": 189.4}, "sz_za": {"x": 1161.7, "y": 667.7}, "syr_tur": {"x": 1180.2, "y": 270.4}, "tj_uz": {"x": 1357.0, "y": 243.6}, "tm_uz": {"x": 1338.3, "y": 262.0}, "tz_ug": {"x": 1167.0, "y": 508.4}, "tz_zm": {"x": 1171.4, "y": 561.1}, "rus_ukr": {"x": 1159.6, "y": 178.5}, "aw_ve": {"x": 592.6, "y": 422.9}, "trinidad_a_ve": {"x": 637.9, "y": 433.1}, "zm_zw": {"x": 1156.2, "y": 601.4}, "za_zw": {"x": 1159.4, "y": 644.7}, "cw_nld": {"x": 600.1, "y": 423.7}, "esp_prt": {"x": 946.9, "y": 263.7}, "esp_fra": {"x": 976.6, "y": 223.4}, "ai_bl": {"x": 634.7, "y": 385.8}, "ai_mf": {"x": 634.2, "y": 385.2}, "ai_sx": {"x": 633.9, "y": 385.4}, "antigua_an_ms": {"x": 639.1, "y": 393.2}, "bl_saint_kitt": {"x": 635.1, "y": 388.5}, "bl_mf": {"x": 634.7, "y": 386.4}, "bl_sx": {"x": 634.7, "y": 386.4}, "bl_bqse": {"x": 634.7, "y": 388.2}, "bl_bqsa": {"x": 634.0, "y": 387.8}, "dm_mq": {"x": 642.4, "y": 405.2}, "dm_guadeloupe": {"x": 642.2, "y": 400.7}, "ms_saint_kitt": {"x": 637.2, "y": 392.9}, "bqse_saint_kitt": {"x": 634.6, "y": 389.8}, "bqsa_saint_kitt": {"x": 634.0, "y": 389.3}, "lc_vc": {"x": 643.0, "y": 414.9}, "lc_mq": {"x": 644.2, "y": 410.3}, "mf_sx": {"x": 634.2, "y": 386.0}, "bqsa_mf": {"x": 633.3, "y": 387.2}, "guadeloupe_ms": {"x": 639.2, "y": 395.8}, "puerto_ric_united_sta2": {"x": 622.5, "y": 384.8}, "bqsa_sx": {"x": 633.3, "y": 387.2}, "united_sta2_vg": {"x": 625.2, "y": 383.9}, "bqsa_bqse": {"x": 633.5, "y": 389.1}};

        let navalBattles = {};
        let navalShots = [];
        let navalWinners = {};
        let navalShotCooldown = 0;
        let lastManualMissileTs = 0;
        let lastFxRenderCount = -1;
        let missileAutoCooldown = 4;

        const DECISION_EVENTS = [
            // Genişletilmiş dinamik olay havuzu (18 benzersiz kart)
            {
                icon: '🤖',
                title: 'Yapay Zeka ve Çip Üssü',
                desc: 'Yerli teknoloji şirketleri ulusal çip fabrikası ve yapay zeka veri merkezi için devlet desteği bekliyor.',
                choices: [
                    { label: 'Büyük fon ayır', effect: '-110 M$, +20 vergi, +4 istikrar', apply: p => { p.treasury -= 110; p.tax += 20; p.stability = Math.min(100, p.stability + 4); return 'Teknoloji hamlesi başlatıldı (+20 vergi).'; } },
                    { label: 'Özel ortaklık kur', effect: '-45 M$, +9 vergi', apply: p => { p.treasury -= 45; p.tax += 9; return 'Karma teknoloji ortaklığı kuruldu (+9 vergi).'; } },
                    { label: 'Ertele', effect: 'Bütçe korunur', apply: p => 'Yatırım sonraki döneme ertelendi.' }
                ]
            },
            {
                icon: '🛰️',
                title: 'Uzay ve Uydu Programı',
                desc: 'Mühendisler yerli keşif ve haberleşme uydusunu yörüngeye fırlatmaya hazır.',
                choices: [
                    { label: 'Fırlatmayı onayla', effect: '-95 M$, +5 istikrar, +12 ordu gücü', apply: p => { p.treasury -= 95; p.stability = Math.min(100, p.stability + 5); p.army += 12; return 'Uydu yörüngeye oturdu! İstihbarat güçlendi.'; } },
                    { label: 'Sivil uyduya çevir', effect: '-50 M$, +10 vergi', apply: p => { p.treasury -= 50; p.tax += 10; return 'Ticari uydu hizmete girdi (+10 vergi).'; } }
                ]
            },
            {
                icon: '🛡️',
                title: 'Uluslararası Siber Saldırı',
                desc: 'Bankacılık ve enerji şebekelerine yönelik koordineli siber saldırı tespit edildi!',
                choices: [
                    { label: 'Siber kalkan kur', effect: '-70 M$, +3 istikrar', apply: p => { p.treasury -= 70; p.stability = Math.min(100, p.stability + 3); return 'Saldırı püskürtüldü, sistemler güçlendirildi.'; } },
                    { label: 'Acil kesinti uygula', effect: '-4 istikrar, kayıp az', apply: p => { p.stability = Math.max(0, p.stability - 4); p.treasury -= 25; return 'Geçici kesintilerle zarar sınırlandı.'; } }
                ]
            },
            {
                icon: '🏖️',
                title: 'Turizm ve Kültür Patlaması',
                desc: 'Tarihi ve doğal destinasyonlara rekor düzeyde uluslararası turist akını başladı.',
                choices: [
                    { label: 'Tanıtım kampanyası yap', effect: '-40 M$, +110 M$ gelir, +3 istikrar', apply: p => { p.treasury += 70; p.stability = Math.min(100, p.stability + 3); return 'Turizm rekor kırdı (+70 M$ net gelir).'; } },
                    { label: 'Mevcut kapasiteyle devam', effect: '+45 M$ gelir', apply: p => { p.treasury += 45; return 'Turizm gelirleri hazineye eklendi (+45 M$).'; } }
                ]
            },
            {
                icon: '🏦',
                title: 'Merkez Bankası Faiz Kararı',
                desc: 'Enflasyon baskısı ile büyüme hızı arasında kritik para politikası seçimi kapıda.',
                choices: [
                    { label: 'Faizleri artır', effect: '+5 istikrar, -6 vergi', apply: p => { p.stability = Math.min(100, p.stability + 5); p.tax = Math.max(5, p.tax - 6); return 'Enflasyon frenlendi, halk rahatladı.'; } },
                    { label: 'Faizleri düşür', effect: '+90 M$ nakit, -4 istikrar', apply: p => { p.treasury += 90; p.stability = Math.max(0, p.stability - 4); return 'Piyasalar canlandı (+90 M$).'; } }
                ]
            },
            {
                icon: '🌋',
                title: 'Doğal Afet ve Hazırlık Fonu',
                desc: 'Bilim insanları kritik fay hatlarında erken uyarı ve güçlendirme çağrısı yapıyor.',
                choices: [
                    { label: 'Kentsel dönüşümü başlat', effect: '-100 M$, +6 istikrar', apply: p => { p.treasury -= 100; p.stability = Math.min(100, p.stability + 6); return 'Altyapı güçlendirildi, güven arttı.'; } },
                    { label: 'Kısmi fon ayır', effect: '-35 M$, +2 istikrar', apply: p => { p.treasury -= 35; p.stability = Math.min(100, p.stability + 2); return 'Temel afet stoku oluşturuldu.'; } }
                ]
            },
            {
                icon: '💎',
                title: 'Nadir Toprak Elementleri Keşfi',
                desc: 'Ülkenin doğusunda batarya ve savunma sanayisi için kritik maden rezervi bulundu!',
                choices: [
                    { label: 'Devlet maden şirketi kur', effect: '-80 M$, +18 vergi, +8 petrol', apply: p => { p.treasury -= 80; p.tax += 18; p.oil += 8; return 'Stratejik maden çıkarımı başladı!'; } },
                    { label: 'Uluslararası konsorsiyuma aç', effect: '+160 M$ nakit, -3 istikrar', apply: p => { p.treasury += 160; p.stability = Math.max(0, p.stability - 3); return 'Konsorsiyum anlaşmasından +160 M$ alındı.'; } }
                ]
            },
            {
                icon: '🕵️',
                title: 'İstihbarat ve Sızıntı Krizi',
                desc: 'Rakip servislerin sınır hatlarındaki konuşlanmamızı izlediği ortaya çıktı.',
                choices: [
                    { label: 'Karşı istihbarat başlat', effect: '-55 M$, +10 ordu, +2 istikrar', apply: p => { p.treasury -= 55; p.army += 10; p.stability = Math.min(100, p.stability + 2); return 'Casus ağı çökertildi, ordu teyakkuza geçti.'; } },
                    { label: 'Diplomatik nota ver', effect: '-20 M$, +1 istikrar', apply: p => { p.treasury -= 20; p.stability = Math.min(100, p.stability + 1); return 'Diplomatik protesto iletildi.'; } }
                ]
            },
            {
                icon: '⚓',
                title: 'Küresel Liman Özelleştirme',
                desc: 'Yabancı ticaret devleri yeni konteyner terminali işletmek için yüksek teklif sundu.',
                choices: [
                    { label: 'Teklifi kabul et', effect: '+135 M$, +8 vergi, -2 istikrar', apply: p => { p.treasury += 135; p.tax += 8; p.stability = Math.max(0, p.stability - 2); return 'Yeni liman anlaşması hazineyi doldurdu.'; } },
                    { label: 'Milli liman işletmesi kur', effect: '-60 M$, +14 vergi', apply: p => { p.treasury -= 60; p.tax += 14; return 'Liman geliri doğrudan devlete akıyor.'; } }
                ]
            },
            {
                icon: '🪖',
                title: 'Büyük Askeri Tatbikat',
                desc: 'Genelkurmay, caydırıcılığı artırmak için kara ve deniz ortak tatbikatı öneriyor.',
                choices: [
                    { label: 'Tam kapsamlı tatbikat', effect: '-65 M$, +18 ordu, +3 istikrar', apply: p => { p.treasury -= 65; p.army += 18; p.stability = Math.min(100, p.stability + 3); return 'Tatbikat başarıyla tamamlandı (+18K ordu).'; } },
                    { label: 'Sadece karargah planlaması', effect: '-15 M$, +5 ordu', apply: p => { p.treasury -= 15; p.army += 5; return 'Doktrin güncellendi (+5K ordu).'; } }
                ]
            },
            {
                icon: '🌬️',
                title: 'Yeşil Enerji ve Rüzgar Hamlesi',
                desc: 'Deniz üstü rüzgar türbinleri ve güneş santralleri ile enerji bağımsızlığı hedefleniyor.',
                choices: [
                    { label: 'Büyük yeşil dönüşüm', effect: '-90 M$, +15 vergi, +4 istikrar', apply: p => { p.treasury -= 90; p.tax += 15; p.stability = Math.min(100, p.stability + 4); return 'Temiz enerji kapasitesi ikiye katlandı.'; } },
                    { label: 'Özel teşvik paketi', effect: '-35 M$, +7 vergi', apply: p => { p.treasury -= 35; p.tax += 7; return 'Özel enerji yatırımları arttı.'; } }
                ]
            },
            {
                icon: '🧭',
                title: 'Uluslararası Göç Anlaşması',
                desc: 'Komşu bölgelerden gelen göç dalgası için sınır yönetimi ve destek fonu gündemde.',
                choices: [
                    { label: 'Sınır güvenliğini artır', effect: '-50 M$, +4 istikrar', apply: p => { p.treasury -= 50; p.stability = Math.min(100, p.stability + 4); return 'Sınır kontrolleri sıkılaştırıldı.'; } },
                    { label: 'İnsani koridor & destek fonu', effect: '+65 M$ dış fon, -2 istikrar', apply: p => { p.treasury += 65; p.stability = Math.max(0, p.stability - 2); return 'Uluslararası fondan +65 M$ sağlandı.'; } }
                ]
            },
            {
                icon: '⛽',
                title: 'Bölgesel Enerji Zirvesi',
                desc: 'Büyük enerji şirketleri yeni boru hattı ve rafineri ortaklığı için masaya oturdu. Nasıl ilerleyelim?',
                choices: [
                    { label: 'Devlet liderliğinde yatırım yap', effect: '-120 M$, +18 Petrol/gelir etkisi', apply: p => { p.treasury -= 120; p.tax += 14; p.oil += 12; return 'Enerji yatırımı başladı (+12 petrol, +14 vergi).'; } },
                    { label: 'Özel sektöre lisans sat', effect: '+140 M$ nakit, -2 istikrar', apply: p => { p.treasury += 140; p.stability = Math.max(0, p.stability - 2); return 'Lisans satışından +140 M$ gelir elde edildi.'; } },
                    { label: 'Teklifi reddet', effect: '+2 istikrar, bütçe değişmez', apply: p => { p.stability = Math.min(100, p.stability + 2); return 'Kamuoyu kararı olumlu karşıladı (+2 istikrar).'; } }
                ]
            },
            {
                icon: '🚢',
                title: 'Deniz Ticaretinde Güvenlik Gerilimi',
                desc: 'Ticaret gemilerine yönelik güvenlik riski arttı. Liman ve boğaz gelirleri risk altında.',
                choices: [
                    { label: 'Donanma devriyesi artır', effect: '-90 M$, +10 ordu, +8 liman geliri', apply: p => { p.treasury -= 90; p.army += 10; p.upkeep += 3; p.portFee += 8; return 'Devriyeler artırıldı (+10K ordu, +8 liman).'; } },
                    { label: 'Sigorta primi ekle', effect: '+80 M$, -4 istikrar', apply: p => { p.treasury += 80; p.stability = Math.max(0, p.stability - 4); return 'Ek primlerle +80 M$ toplandı.'; } }
                ]
            },
            {
                icon: '🏗️',
                title: 'Yabancı Altyapı Fonu Teklifi',
                desc: 'Uluslararası bir konsorsiyum liman ve demiryolu hattı için finansman sunuyor.',
                choices: [
                    { label: 'Uzun vadeli ortaklık imzala', effect: '+100 M$, +12 ticaret', apply: p => { p.treasury += 100; p.trade += 12; return 'Altyapı fonu onaylandı (+100 M$, +12 ticaret).'; } },
                    { label: 'Yerli müteahhitlerle yap', effect: '-100 M$, +6 istikrar, +10 vergi', apply: p => { p.treasury -= 100; p.stability = Math.min(100, p.stability + 6); p.tax += 10; return 'Yerli projeyle istikrar +6 arttı.'; } }
                ]
            },
            {
                icon: '🛡️',
                title: 'Savunma Sanayinde Atılım Fırsatı',
                desc: 'Mühendisler yeni nesil mühimmat ve drone üretimi için ek bütçe talep ediyor.',
                choices: [
                    { label: 'Projeyi tam fonla', effect: '-130 M$, +20K ordu gücü', apply: p => { p.treasury -= 130; p.army += 20; p.upkeep += 6; return 'Yeni savunma projesi devreye alındı (+20K ordu).'; } },
                    { label: 'Kısmi destek ver', effect: '-50 M$, +8K ordu', apply: p => { p.treasury -= 50; p.army += 8; p.upkeep += 2; return 'Kısmi destekle +8K kapasite eklendi.'; } },
                    { label: 'Bütçeyi ekonomiye ayır', effect: '+60 M$ tasarruf', apply: p => { p.treasury += 60; return 'Kaynaklar hazineye aktarıldı (+60 M$).'; } }
                ]
            },
            {
                icon: '🌾',
                title: 'Kuraklık ve Tarım Desteği',
                desc: 'Kurak geçen mevsim gıda fiyatlarını yukarı çekti. Halktan destek beklentisi yüksek.',
                choices: [
                    { label: 'Çiftçiye sübvansiyon dağıt', effect: '-85 M$, +7 istikrar', apply: p => { p.treasury -= 85; p.stability = Math.min(100, p.stability + 7); return 'Tarımsal destek halkı rahatlattı (+7 istikrar).'; } },
                    { label: 'İthalat kotasını aç', effect: '-40 M$, +2 istikrar', apply: p => { p.treasury -= 40; p.stability = Math.min(100, p.stability + 2); return 'Kısa vadeli fiyat artışı dizginlendi.'; } },
                    { label: 'Piyasaya bırak', effect: '+0 M$, -6 istikrar', apply: p => { p.stability = Math.max(0, p.stability - 6); return 'Gıda enflasyonu istikrarı düşürdü (-6).'; } }
                ]
            },
            {
                icon: '🤝',
                title: 'Sınır Ötesi Ticaret Çağrısı',
                desc: 'Komşu ülkelerle gümrük kolaylığı ve vize serbestisi gündemde.',
                choices: [
                    { label: 'Anlaşmayı onayla', effect: '+10 tüm komşu ilişkiler, +10 ticaret', apply: p => {
                        COUNTRIES.forEach(c => {
                            if (c.id !== p.id) {
                                const k = pairKey(p.id, c.id);
                                if (!state.wars[k]) state.relations[k] = Math.min(100, (state.relations[k] || 0) + 10);
                            }
                        });
                        p.trade += 10;
                        return 'Bölgesel ilişkiler +10 güçlendi, ticaret +10 arttı.';
                    }},
                    { label: 'Gümrükleri koru', effect: '+75 M$ gümrük geliri, -3 istikrar', apply: p => { p.treasury += 75; p.stability = Math.max(0, p.stability - 3); return 'Ek gümrük geliri: +75 M$.'; } }
                ]
            }
        ];

        const INITIAL_COUNTRIES = [{"id": "af", "name": "Afganistan", "capital": "Kabil", "flag": "🇦🇫", "color": "#a855f7", "population": 21, "treasury": 475, "tax": 42, "trade": 37, "oil": 6, "portFee": 26, "army": 39, "upkeep": 9, "infraCost": 10, "foreignCost": 5, "stability": 62, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M1383 261.6l1.5 1.8-2.9 0.8-2.4 1.1-5.9 0.8-5.3 1.3-2.4 2.8 1.9 2.7 1.4 3.2-2 2.7 0.8 2.5-0.9 2.3-5.2-0.2 3.1 4.2-3.1 1.7-1.4 3.8 1.1 3.9-1.8 1.8-2.1-0.6-4 0.9-0.2 1.7-4.1 0-2.3 3.7 0.8 5.4-6.6 2.7-3.9-0.6-0.9 1.4-3.4-0.8-5.3 1-9.6-3.3 3.9-5.8-1.1-4.1-4.3-1.1-1.2-4.1-2.7-5.1 1.6-3.5-2.5-1 0.5-4.7 0.6-8 5.9 2.5 3.9-0.9 0.4-2.9 4-0.9 2.6-2-0.2-5.1 4.2-1.3 0.3-2.2 2.9 1.7 1.6 0.2 3 0 4.3 1.4 1.8 0.7 3.4-2 2.1 1.2 0.9-2.9 3.2 0.1 0.6-0.9-0.2-2.6 1.7-2.2 3.3 1.4-0.1 2 1.7 0.3 0.9 5.4 2.7 2.1 1.5-1.4 2.2-0.6 2.5-2.9 3.8 0.5 5.4 0z", "cx": 1340.9, "cy": 284.6, "lx": 1340.9, "ly": 284.6, "lSize": 4.0, "area": 2190.1}, {"id": "angola", "name": "Angola", "capital": "Luanda", "flag": "🇦🇴", "color": "#64748b", "population": 18, "treasury": 497, "tax": 47, "trade": 38, "oil": 17, "portFee": 26, "army": 53, "upkeep": 12, "infraCost": 12, "foreignCost": 5, "stability": 58, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 1121.2 572 1121.8 574 1121.1 577.1 1122 580.1 1121.1 582.5 1121.5 584.7 1109.8 584.6 1109 605.1 1112.6 610.3 1116.2 614.3 1105.8 616.9 1092.3 616 1088.5 613 1065.8 613.2 1065 613.7 1061.7 610.8 1058.1 610.6 1054.7 611.7 1052 612.9 1051.5 608.9 1052.4 603.2 1054.4 597.3 1054.7 594.6 1056.6 588.8 1058 586.2 1061.3 582 1063.2 579.1 1063.8 574.4 1063.5 570.7 1061.9 568.4 1060.4 564.5 1059.1 560.7 1059.4 559.3 1061.1 556.8 1059.5 550.6 1058.3 546.3 1055.5 542.2 1056.1 541 1058.4 540.1 1060.1 540.2 1062.1 539.5 1078.8 539.6 1080.1 544.3 1081.7 548.2 1083 550.3 1085.1 553.6 1088.9 553.1 1090.7 552.2 1093.8 553.1 1094.7 551.5 1096.2 547.8 1099.7 547.5 1100 546.4 1102.9 546.4 1102.4 548.7 1109.2 548.6 1109.3 552.7 1110.4 555.1 1109.5 559 1109.9 563 1111.7 565.4 1111.3 573 1112.7 572.4 1115.1 572.6 1118.6 571.6 1121.2 572 Z M 1055.3 539 1053.8 534.2 1056.1 531.4 1057.8 530.3 1059.9 532.5 1057.9 533.9 1056.9 535.5 1056.7 538.3 1055.3 539 Z", "cx": 1084.9, "cy": 580.7, "lx": 1084.9, "ly": 580.7, "lSize": 5.2, "area": 3743.2}, {"id": "alb", "name": "Arnavutluk", "flag": "🇦🇱", "regime": "dem_rep", "color": "#991b1b", "treasury": 380, "oil": 8, "tax": 30, "trade": 26, "portFee": 14, "army": 32, "upkeep": 14, "infraCost": 12, "foreignCost": 4, "stability": 75, "ports": true, "strait": false, "population": 2.7, "religion": "sunni", "capital": "Tiran", "path": "M1088 228l0.4 1.2 1.4-0.6 1.2 1.7 1.3 0.7 0.6 2.3-0.5 2.2 1 2.7 2.3 1.5 0.1 1.7-1.7 0.9-0.1 2.1-2.2 3.1-0.9-0.4-0.2-1.4-3.1-2.2-0.7-3 0.1-4.4 0.5-1.9-0.9-1-0.5-2.1 1.9-3.1z", "lx": 1090.4, "ly": 237.9, "lSize": 3.6, "cx": 1090.4, "cy": 237.9, "area": 105.3}, {"id": "uae", "name": "BAE", "flag": "🇦🇪", "regime": "monarchy", "color": "#0284c7", "treasury": 1880, "oil": 105, "tax": 95, "trade": 138, "portFee": 60, "army": 72, "upkeep": 38, "infraCost": 50, "foreignCost": 15, "stability": 93, "ports": true, "strait": false, "population": 10.2, "religion": "sunni", "capital": "Abu Dabi", "path": "M1296.2 336.7l1.3 5.1-2.8 0 0 4.2 1.1 0.9-2.4 1.3 0.2 2.6-1.3 2.6 0 2.6-1 1.4-16.9-3.2-2.7-6.6-0.3-1.4 0.9-0.4 0.4 1.8 4.2-1 4.6 0.2 3.4 0.2 3.3-4.4 3.7-4.1 3-4 1.3 2.2z", "lx": 1286.1, "ly": 348.6, "lSize": 3.6, "cx": 1286.1, "cy": 348.6, "area": 252.3}, {"id": "argentina", "name": "Arjantin", "capital": "Buenos Aires", "flag": "🇦🇷", "color": "#3b82f6", "population": 46, "treasury": 780, "tax": 62, "trade": 58, "oil": 35, "portFee": 30, "army": 75, "upkeep": 18, "infraCost": 16, "foreignCost": 8, "stability": 59, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 669.1 851.7 666.1 851.5 661.1 851.5 655.1 837.9 658.2 840.7 662.5 845.3 670.3 849 677.6 850.5 676.8 853.5 672.4 853.8 669.1 851.7 Z M 638.6 644.7 649.9 655.1 654.5 656.1 661.8 660.9 667.7 663.4 668.8 666.2 664.6 676 670.4 677.7 676.7 678.7 680.9 677.7 685.2 672.7 685.5 667.1 688.1 665.8 691.3 669.6 691.7 674.7 687.5 678.2 684.2 680.8 678.9 687.1 672.9 695.8 672.4 701 672 707.6 673.2 714 672.3 715.4 672.7 719.5 673 722.9 680.8 728.4 681 732.8 684.9 735.6 685.2 738.7 681.9 746.9 674.9 750.4 664.7 751.7 658.7 751 660.8 754.9 660.9 759.6 662.7 762.8 660.2 765.1 655.1 766 649.5 763.6 648 765.3 650.5 771.6 654.5 773.5 656.8 771.5 659.3 774.8 655.1 776.8 652.2 780.8 653.4 787.1 653.3 790.5 648.5 790.5 645.5 793.7 645.6 798.5 652.1 803.1 657.3 804.3 657.5 810 652.9 813.5 652.3 820.8 648.8 823.2 647.9 826.1 652.1 832.6 656.7 836.1 654.6 835.8 649.7 834.8 637.6 834 634.1 830.4 632.2 825.8 629.1 826.2 626.5 823.9 623.4 817.4 626.1 814.6 626.2 810.7 624.4 807.5 625.1 802.1 624 793.8 622.2 790.1 624 788.9 622.6 786.5 619.8 785.3 620.6 782.6 617.5 780.2 613.8 772.9 615.5 771.6 612.2 763.8 611.4 757.3 611.2 751.6 613.7 749.3 610.4 743 608.8 737.2 611.8 733 610.4 727.6 612 721.4 610.6 715.5 609 714.3 604.1 703.2 606.2 696.6 604.5 690.4 605.4 684.5 608 678.5 611.3 674.5 609.3 672 610.1 669.9 608.5 659.2 614.1 656.1 615.3 649.4 614.4 647.8 618.4 642 625.9 643.6 629.6 648.2 631.2 643 637.6 643.3 638.6 644.7 Z", "cx": 640.5, "cy": 725.9, "lx": 640.5, "ly": 725.9, "lSize": 8.3, "area": 9449.0}, {"id": "arm", "name": "Ermenistan", "flag": "🇦🇲", "regime": "dem_rep", "color": "#d97706", "treasury": 340, "oil": 2, "tax": 28, "trade": 22, "portFee": 0, "army": 38, "upkeep": 17, "infraCost": 12, "foreignCost": 4, "stability": 68, "ports": false, "strait": false, "population": 2.9, "religion": "christian", "capital": "Erivan", "path": "M1230.8 253l-1.8 0.2-2.8-3.7-0.2-1-2.3 0-1.9-1.7-1 0.1-2.4-1.8-4.2-1.6-0.1-3.1-1.3-2.2 7-1 1.4 1.6 2.2 1.1-0.7 1.6 3.2 2.2-1.1 2.1 2.6 1.7 2.5 1 0.9 4.5z", "lx": 1221.3, "ly": 243.8, "lSize": 3.6, "cx": 1221.3, "cy": 243.8, "area": 100.6}, {"id": "australia", "name": "Avustralya", "capital": "Kanberra", "flag": "🇦🇺", "color": "#14b8a6", "population": 27, "treasury": 1950, "tax": 140, "trade": 125, "oil": 30, "portFee": 62, "army": 95, "upkeep": 24, "infraCost": 35, "foreignCost": 18, "stability": 87, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 1743 763.6 1746.7 765.8 1750 764.9 1754.9 763.7 1757.7 764.1 1753.2 771.7 1749.9 773.8 1745.9 779 1745.3 777.2 1738.7 781.6 1737.9 781.3 1734.9 781.1 1735.4 775.7 1737.4 771.5 1738 765.9 1740 763 1743 763.6 Z M 1793.5 590.2 1794.7 595.2 1798.7 592.8 1800.1 595.5 1802.4 598 1801.3 600.9 1801.5 606.4 1801.7 609.6 1803 610.4 1803.4 615.9 1802.2 619.2 1803 623.5 1808.4 626.9 1811.6 629.9 1814.8 632.7 1813.7 634.3 1816 638.3 1816.5 645.3 1819.1 643.9 1820.6 646.6 1822.2 645.7 1821.5 652.5 1824.4 656.4 1826.3 658.8 1829.1 664 1829.1 669.2 1828.1 672.9 1826.3 676.8 1827 682.3 1824.5 688 1822.4 691 1818.6 696.7 1817.1 700.4 1814 705 1809 710.8 1803.5 714 1799.1 718.9 1795.8 722.1 1791.4 727.6 1787.7 730.8 1783.8 735.6 1780.7 740 1779.9 742.1 1775.6 744.3 1769.5 744.5 1763.2 747.2 1759.4 749.6 1754.6 752.4 1751.9 749.5 1749.3 748.4 1751.9 745.1 1748.4 746.3 1741.2 750.9 1737.6 749.2 1735.2 748.2 1732.4 747.7 1728.3 745.9 1727 741.9 1728.5 737.1 1728.9 733.8 1727.5 731.2 1722.8 730.5 1726 727.3 1726.9 722.6 1722.2 727 1716.9 728.2 1721.4 724.7 1723.9 721 1727.4 717.8 1729 713.1 1722.2 718.5 1717.9 720.7 1713.6 725.8 1710.6 723.2 1712.3 719.8 1710.9 715.1 1709.1 712.7 1710.7 711.2 1705.4 707.3 1701.6 707.2 1697.6 704 1687.7 704.6 1679.8 706.9 1672.9 709.1 1667.9 708.7 1660.9 712 1655.6 713.4 1653.3 716.8 1650.3 719.4 1645.6 719.6 1642 720.1 1637.8 719 1633.6 719.7 1629.8 720 1625.3 723.4 1623.8 723.1 1620.4 724.9 1617 726.9 1613.2 726.7 1609.7 726.7 1605.6 722.6 1603.2 721.4 1604.7 717.7 1607.6 716.8 1609.1 715.4 1609.7 713.1 1612 708.6 1612.7 704.8 1612 698.3 1612.2 694.6 1613.6 691 1612.7 686.8 1613 684.9 1611.3 682.3 1612 677.3 1610.1 672.2 1610 669.5 1611.8 672.3 1611.3 666.3 1613.6 668.2 1614.7 670.7 1615.3 667.4 1613.7 662.3 1613.6 660.3 1612.8 658.4 1614.1 654.7 1615.6 653.1 1616.9 649.9 1617 646.1 1620.1 641.5 1619.7 646.4 1622.8 642 1627.7 639.8 1630.9 637.1 1635.6 634.7 1638.2 634.2 1639.6 635 1644.4 632.6 1647.9 631.9 1649 630.5 1650.5 629.9 1653.6 630.1 1659.8 628.2 1663.3 625.3 1665.3 621.9 1669.2 618.7 1669.9 616.1 1670.6 612.6 1675.5 607.1 1676.9 612.7 1679.5 611.4 1678 608.4 1680.3 605.3 1682.5 606.7 1684 601.8 1687.5 598.6 1689.3 596.1 1692.2 595 1692.6 593.2 1694.9 593.9 1695.3 592.3 1697.9 591.4 1700.7 590.5 1704.4 593.5 1707 597.3 1710.5 597.3 1714 597.9 1713.3 594.4 1716.8 589.3 1719.5 587.6 1718.9 586 1721.8 582.3 1725.5 580 1728.2 580.8 1733.1 579.6 1733.4 576.3 1729.5 574.2 1732.6 573.3 1736.2 574.9 1738.9 577.5 1743.4 579.1 1745.1 578.5 1748.4 580.5 1751.9 578.6 1753.9 579.2 1755.4 577.9 1757.6 581.1 1755.6 584.6 1753.1 587.2 1751.2 587.4 1751.5 589.9 1749.3 593.1 1746.8 596.3 1747 598.1 1750.8 601.7 1754.8 603.7 1757.3 605.9 1760.6 609.7 1762.2 609.7 1764.8 611.4 1765.3 613.4 1770.2 615.5 1774.3 613.3 1776.1 609.9 1777.8 607 1779.1 603.5 1781.7 598.4 1781.5 595.3 1782.2 593.4 1782.1 589.8 1783.5 584.9 1784.8 583.6 1784.2 581.5 1786 578.1 1787.5 574.6 1787.9 572.7 1790.2 570.3 1791.5 573.5 1791.4 577.5 1792.7 578.3 1792.6 581 1794.2 584.2 1794.1 587.9 1793.5 590.2 Z", "cx": 1724.7, "cy": 665.4, "lx": 1724.7, "ly": 665.4, "lSize": 13.3, "area": 24519.2}, {"id": "aut", "name": "Avusturya", "flag": "🇦🇹", "regime": "dem_rep", "color": "#b91c1c", "treasury": 1680, "oil": 12, "tax": 118, "trade": 104, "portFee": 0, "army": 56, "upkeep": 26, "infraCost": 38, "foreignCost": 12, "stability": 89, "ports": false, "strait": false, "population": 9.1, "religion": "christian", "capital": "Viyana", "path": "M1070.6 190.8l-0.3 0.8 0.7 2.1-0.2 2.6-2.8 0 1.1 1.4-1.3 4-0.9 1.1-4.4 0.1-2.4 1.5-4.2-0.5-7.3-1.7-1.3-2.1-4.9 1.1-0.5 1.2-3.1-0.9-2.6-0.2-2.3-1.2 0.7-1.5-0.2-1.1 1.4-0.3 2.7 1.7 0.6-1.7 4.4 0.3 3.5-1.1 2.4 0.2 1.7 1.3 0.4-1.1-1-4.1 1.7-0.8 1.6-2.9 3.8 2.1 2.6-2.6 1.7-0.5 4 1.9 2.3-0.3 2.4 1.2z", "lx": 1056.7, "ly": 197.0, "lSize": 3.6, "cx": 1056.7, "cy": 197.0, "area": 319.4}, {"id": "aze", "name": "Azerbaycan", "flag": "🇦🇿", "regime": "pres", "color": "#0284c7", "treasury": 920, "oil": 85, "tax": 62, "trade": 54, "portFee": 24, "army": 78, "upkeep": 34, "infraCost": 26, "foreignCost": 8, "stability": 82, "ports": true, "strait": false, "population": 10.2, "religion": "shia", "capital": "Bakü", "path": "M 1229 253.2 1225.2 252.3 1222 249.4 1220.8 246.9 1221.8 246.8 1223.7 248.5 1226 248.5 1226.2 249.5 1229 253.2 Z M 1235.3 236.2 1237.8 233.6 1241.3 236.9 1244.9 241.5 1247.4 241.8 1249.3 243.5 1245.1 244 1245.2 249 1244.8 251.2 1243.1 252.7 1243.9 255.8 1242.6 256.2 1238.7 252.8 1239.9 249.7 1238 247.8 1236.1 248.3 1230.8 253 1229.9 248.5 1227.4 247.5 1224.8 245.8 1225.9 243.7 1222.7 241.5 1223.4 239.9 1221.2 238.8 1219.8 237.2 1220.9 236.1 1225.1 238 1228 238.3 1228.6 237.6 1225.3 234.1 1226.5 233.3 1228 233.5 1232.3 237.3 1234.7 237.8 1235.3 236.2 Z", "lx": 1235.2, "ly": 243.4, "lSize": 3.6, "cx": 1235.2, "cy": 243.4, "area": 321.0}, {"id": "bi", "name": "Burundi", "capital": "Gitega", "flag": "🇧🇮", "color": "#22c55e", "population": 19, "treasury": 430, "tax": 25, "trade": 28, "oil": 2, "portFee": 18, "army": 27, "upkeep": 6, "infraCost": 6, "foreignCost": 4, "stability": 70, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1154.9 530.4l-0.6 0.1 0-0.3-2-6.1-0.01-0.06-0.09-1.04-1.4-2.9 3.5 0.5 1.7-3.7 3.1 0.4 0.3 2.5 1.2 1.5 0 2.1-1.4 1.3-2.3 3.4-2 2.3z", "cx": 1156.1, "cy": 523.1, "lx": 1156.1, "ly": 523.1, "lSize": 3.6, "area": 71.7}, {"id": "bel", "name": "Belçika", "flag": "🇧🇪", "regime": "monarchy", "color": "#d97706", "treasury": 1620, "oil": 6, "tax": 112, "trade": 118, "portFee": 38, "army": 52, "upkeep": 24, "infraCost": 36, "foreignCost": 11, "stability": 86, "ports": true, "strait": false, "population": 11.7, "religion": "christian", "capital": "Brüksel", "path": "M1016.5 177.1l-0.4 4.2-1.3 0.2-0.4 3.5-4.4-2.9-2.5 0.5-3.5-2.9-2.4-2.5-2.2-0.1-0.8-2.2 3.9-1.2 3.6 0.5 4.5-1.3 3.1 2.7 2.8 1.5z", "lx": 1008.8, "ly": 178.0, "lSize": 3.6, "cx": 1008.8, "cy": 178.0, "area": 116.2}, {"id": "bj", "name": "Benin", "capital": "Porto-Novo", "flag": "🇧🇯", "color": "#84cc16", "population": 12, "treasury": 363, "tax": 30, "trade": 25, "oil": 4, "portFee": 23, "army": 28, "upkeep": 6, "infraCost": 8, "foreignCost": 4, "stability": 59, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1006.7 427l-0.2 2.1 1.3 3.8-1.1 2.6 0.6 1.7-2.8 4-1.7 2-1.1 4 0.2 4.1-0.3 10.3-4.7 0.8-1.4-4.4 0.3-14.8-1.2-1.3-0.2-3.2-2-2.2-1.7-1.9 0.7-3.4 2-0.7 1.1-2.8 2.8-0.6 1.2-1.9 1.9-1.9 2 0 4.3 3.7z", "cx": 999.5, "cy": 439.9, "lx": 999.5, "ly": 439.9, "lSize": 3.6, "area": 349.0}, {"id": "bf", "name": "Burkina Faso", "capital": "Ouagadougou", "flag": "🇧🇫", "color": "#a855f7", "population": 14, "treasury": 474, "tax": 36, "trade": 29, "oil": 6, "portFee": 26, "army": 31, "upkeep": 7, "infraCost": 9, "foreignCost": 4, "stability": 62, "regime": "Cumhuriyet", "religion": "mixed", "strait": false, "path": "M988.5 406l-0.5 3.1 0.8 2.9 3.1 4.2 0.2 3.1 6.5 1.5-0.1 4.4-1.2 1.9-2.8 0.6-1.1 2.8-2 0.7-4.9-0.1-2.6-0.5-1.8 1-2.5-0.5-9.8 0.3-0.2 3.7 0.8 4.8-3.9-1.6-2.6 0.2-2 1.6-2.5-1.3-1-2.2-2.5-1.4-0.4-3.7 1.6-2.7-0.2-2.2 4.5-5.3 0.9-4.4 1.5-1.6 2.7 0.9 2.4-1.3 0.8-1.7 4.3-2.8 1.1-2 5.3-2.7 3.1-0.9 1.4 1.2 3.6 0z", "cx": 976.3, "cy": 422.8, "lx": 976.3, "ly": 422.8, "lSize": 3.6, "area": 815.5}, {"id": "bd", "name": "Bangladeş", "capital": "Dakka", "flag": "🇧🇩", "color": "#14b8a6", "population": 7, "treasury": 392, "tax": 31, "trade": 29, "oil": 0, "portFee": 12, "army": 30, "upkeep": 7, "infraCost": 8, "foreignCost": 4, "stability": 64, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M1500.6 360.3l0.6 4.6-2.1-1 1.1 5.2-2.1-3.3-0.8-3.3-1.5-3.1-2.8-3.7-5.2-0.3 0.9 2.7-1.2 3.5-2.6-1.3-0.6 1.2-1.7-0.7-2.2-0.6-1.6-5.3-2.6-4.8 0.3-3.9-3.7-1.7 0.9-2.3 3-2.4-4.6-3.4 1.2-4.4 4.9 2.8 2.7 0.3 1.2 4.5 5.4 0.9 5.1-0.1 3.4 1.1-1.6 5.4-2.4 0.4-1.2 3.6 3.6 3.4 0.3-4.2 1.5 0 4.4 10.2z", "cx": 1485.5, "cy": 348.8, "lx": 1485.5, "ly": 348.8, "lSize": 3.6, "area": 420.9}, {"id": "bgr", "name": "Bulgaristan", "flag": "🇧🇬", "regime": "dem_rep", "color": "#15803d", "treasury": 520, "oil": 8, "tax": 45, "trade": 38, "portFee": 18, "army": 52, "upkeep": 24, "infraCost": 18, "foreignCost": 6, "stability": 78, "ports": true, "strait": false, "population": 6.4, "religion": "christian", "capital": "Sofya", "path": "M1132.6 221.6l-2.3 2.6-1.3 4.5 2.1 3.6-4.6-0.8-5 2 0.3 3.2-4.6 0.6-3.9-2.3-4 1.8-3.8-0.2-0.8-4.2-2.8-2.1 0.7-0.8-0.6-0.8 0.6-2 1.8-2-2.8-2.7-0.7-2.4 1.1-1.4 1.8 2.6 1.9-0.4 4 0.9 7.6 0.4 2.3-1.6 5.9-1.5 4 2.3 3.1 0.7z", "lx": 1116.1, "ly": 227.6, "lSize": 3.6, "cx": 1116.1, "cy": 227.6, "area": 396.0}, {"id": "bih", "name": "Bosna-Hersek", "flag": "🇧🇦", "regime": "dem_rep", "color": "#1d4ed8", "treasury": 410, "oil": 4, "tax": 34, "trade": 28, "portFee": 4, "army": 36, "upkeep": 16, "infraCost": 14, "foreignCost": 5, "stability": 68, "ports": true, "strait": false, "population": 3.2, "religion": "mixed", "capital": "Saraybosna", "path": "M1083 214.3l1.9-0.1-1.1 2.8 2.7 2.5-0.5 2.9-1.1 0.3-0.9 0.6-1.6 1.5-0.4 3.5-4.8-2.4-2.1-2.7-2.1-1.4-2.5-2.4-1.3-1.9-2.7-3 0.8-2.6 2 1.5 1-1.4 2.3-0.1 4.5 1.1 3.5-0.1 2.4 1.4z", "lx": 1077.3, "ly": 218.6, "lSize": 3.6, "cx": 1077.3, "cy": 218.6, "area": 183.4}, {"id": "blr", "name": "Belarus", "flag": "🇧🇾", "regime": "pres", "color": "#15803d", "treasury": 580, "oil": 12, "tax": 48, "trade": 36, "portFee": 0, "army": 74, "upkeep": 32, "infraCost": 20, "foreignCost": 7, "stability": 71, "ports": false, "strait": false, "population": 9.2, "religion": "christian", "capital": "Minsk", "path": "M1141.6 162.7l-3.9-0.2-0.8 0.6 1.5 2 2 4-4.1 0.3-1.3 1.4 0.3 3.1-2.1-0.6-4.3 0.3-1.5-1.5-1.7 1.1-1.9-0.9-3.9-0.1-5.7-1.5-4.9-0.5-3.8 0.2-2.4 1.6-2.3 0.3-0.5-2.8-1.9-2.8 2.8-1.3-0.4-2.4-1.7-2.3-0.6-2.7 4.7 0 4.8-2.3 0.5-3.4 3.6-2-1-2.7 2.7-1 4.6-2.3 5.3 1.5 0.9 1.5 2.4-0.7 4.8 1.4 1.1 2.9-0.7 1.6 3.8 4 2.1 1.1 0 1.1 3.4 1.1 1.7 1.6-1.6 1.3z", "lx": 1120.4, "ly": 160.6, "lSize": 3.6, "cx": 1120.4, "cy": 160.6, "area": 828.2}, {"id": "bz", "name": "Belize", "capital": "Belmopan", "flag": "🇧🇿", "color": "#f59e0b", "population": 18, "treasury": 414, "tax": 33, "trade": 23, "oil": 3, "portFee": 20, "army": 31, "upkeep": 7, "infraCost": 8, "foreignCost": 3, "stability": 74, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M487.8 399.8l-1.7 0 1.3-7.2 0.7-5.1 0.1-1 0.7-0.3 0.9 0.8 2.5-3.9 1.1-0.1-0.1 1 1 0-0.3 1.8-1.3 2.7 0.4 1-0.9 2.3 0.3 0.6-1 3.3-1.3 1.7-1.1 0.2-1.3 2.2z", "cx": 490.1, "cy": 391.4, "lx": 490.1, "ly": 391.4, "lSize": 3.6, "area": 67.1}, {"id": "bo", "name": "Bolivya", "capital": "Sucre", "flag": "🇧🇴", "color": "#10b981", "population": 25, "treasury": 505, "tax": 44, "trade": 34, "oil": 0, "portFee": 13, "army": 43, "upkeep": 9, "infraCost": 11, "foreignCost": 5, "stability": 73, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M662.5 631.4l-0.3-2-5.4-3.3-5.2-0.1-9.6 1.9-2.1 5.6 0.2 3.5-1.5 7.7-1-1.4-6.4-0.3-1.6 5.2-3.7-4.6-7.5-1.6-4 5.8-3.9 0.9-3.1-8.9-3.7-7.2 1.1-6.2-3.2-2.7-1.2-4.6-3.2-4.4 2.9-6.9-2.9-5.4 1.1-2.2-1.2-2.4 1.9-3.2-0.3-5.4 0-4.6 1.1-2.1-5.5-10.4 4.2 0.6 2.9-0.2 1.1-1.9 4.8-2.6 2.9-2.4 7.3-1.1-0.4 4.8 0.9 2.5-0.3 4.3 6.5 5.7 6.4 1.1 2.3 2.4 3.9 1.3 2.5 1.8 3.5 0 3.4 1.9 0.5 3.7 1.2 1.9 0.3 2.7-1.7 0.1 2.8 7.5 10.7 0.3-0.5 3.7 0.8 2.5 3.2 1.8 1.7 4-0.6 5.1-1.3 2.8 0.8 3.6-1.6 1.4z", "cx": 624.5, "cy": 609.2, "lx": 624.5, "ly": 609.2, "lSize": 4.9, "area": 3308.7}, {"id": "br", "name": "Brezilya", "capital": "Brasilia", "flag": "🇧🇷", "color": "#14b8a6", "population": 216, "treasury": 1600, "tax": 120, "trade": 110, "oil": 75, "portFee": 55, "army": 185, "upkeep": 42, "infraCost": 30, "foreignCost": 15, "stability": 68, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M665.8 489.6l3.1 0.6 0.6-1.4-1-1.2 0.6-1.9 2.3 0.6 2.7-0.7 3.2 1.4 2.5 1.3 1.7-1.7 1.3 0.2 0.8 1.8 2.7-0.4 2.2-2.5 1.8-4.7 3.4-5.9 2-0.3 1.3 3.6 3 11.2 3.1 1.1 0.1 4.4-4.3 5.3 1.7 1.9 10.1 1 0.2 6.5 4.3-4.2 7.1 2.3 9.5 3.9 2.8 3.7-0.9 3.6 6.6-2 11 3.4 8.5-0.2 8.4 5.3 7.4 7.2 4.4 1.8 4.8 0.3 2.1 2 2 8.2 1.1 3.9-2.1 10.6-2.7 4.2-7.7 8.9-3.4 7.3-4 5.5-1.4 0.2-1.3 4.7 0.9 12-1.1 9.9-0.3 4.2-1.6 2.6-0.5 8.6-5.2 8.3-0.5 6.7-4.3 2.7-1.1 3.9-6 0-8.5 2.4-3.7 2.9-6 1.9-6.1 5.1-4.1 6.4-0.3 4.8 1.3 3.5-0.3 6.5-0.8 3.1-3.4 3.6-4.5 11.3-4 5-3.2 3.1-1.5 6.1-2.9 3.6-2.1-3.6 1.8-3.1-3.8-4.3-4.8-3.6-6.3-4.1-1.9 0.2-6.3-5-3.4 0.7 6-8.7 5.3-6.3 3.3-2.6 4.2-3.5-0.4-5.1-3.2-3.8-2.6 1.3 0.7-3.7 0.3-3.8-0.3-3.6-2.1-1.1-2 1-2.1-0.3-0.8-2.4-1.1-5.9-1.2-1.9-3.9-1.8-2.2 1.3-5.9-1.3-0.4-8.7-2-3.5 1.6-1.4-0.8-3.6 1.3-2.8 0.6-5.1-1.7-4-3.2-1.8-0.8-2.5 0.5-3.7-10.7-0.3-2.8-7.5 1.7-0.1-0.3-2.7-1.2-1.9-0.5-3.7-3.4-1.9-3.5 0-2.5-1.8-3.9-1.3-2.3-2.4-6.4-1.1-6.5-5.7 0.3-4.3-0.9-2.5 0.4-4.8-7.3 1.1-2.9 2.4-4.8 2.6-1.1 1.9-2.9 0.2-4.2-0.6-3.2 1.1-2.6-0.7-0.1-9.7-4.4 3.7-5-0.1-2.3-3.5-3.8-0.3 1-2.8-3.3-3.9-2.6-5.8 1.5-1.1-0.2-2.8 3.4-1.8-0.7-3.5 1.4-2.2 0.3-3 6.3-4.4 4.6-1.2 0.8-1 5.1 0.3 2.2-17.6 0.1-2.8-0.9-3.6-2.6-2.4 0.1-4.7 3.2-1 1.1 0.7 0.2-2.5-3.3-0.7 0-4 11 0.2 1.9-2.3 1.6 2.1 1 3.8 1.1-0.8 3.1 3.4 4.4-0.4 1.1-2 4.2-1.5 2.4-1.1 0.7-2.7 4.1-1.8-0.3-1.4-4.8-0.5-0.7-4.1 0.3-4.3-2.5-1.6 1.1-0.6 4.1 0.8 4.5 1.6 1.7-1.5 4.1-1 6.4-2.4 2.1-2.5-0.7-1.8 3-0.2 1.2 1.4-0.8 2.9 2 0.9 1.2 3-1.6 2.3-1 5.4 1.4 3.3 0.3 3 3.5 3 2.8 0.3 0.6-1.3 1.8-0.3 2.6-1.1 1.8-1.7 3.2 0.6 1.3-0.3z", "cx": 687.8, "cy": 570.7, "lx": 687.8, "ly": 570.7, "lSize": 13.6, "area": 25641.4}, {"id": "bn", "name": "Brunei", "capital": "Bandar Seri", "flag": "🇧🇳", "color": "#64748b", "population": 9, "treasury": 360, "tax": 27, "trade": 25, "oil": 3, "portFee": 20, "army": 25, "upkeep": 6, "infraCost": 7, "foreignCost": 4, "stability": 72, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M1633.1 472.8l2.2-2.4 4.6-3.6-0.1 3.2-0.1 4.1-2.7-0.2-1.1 2.2-2.8-3.3z", "cx": 1637.1, "cy": 471.7, "lx": 1637.1, "ly": 471.7, "lSize": 3.6, "area": 31.7}, {"id": "bt", "name": "Butan", "capital": "Thimphu", "flag": "🇧🇹", "color": "#f59e0b", "population": 9, "treasury": 450, "tax": 33, "trade": 27, "oil": 3, "portFee": 20, "army": 23, "upkeep": 5, "infraCost": 8, "foreignCost": 4, "stability": 74, "regime": "Cumhuriyet", "religion": "buddhist", "strait": false, "path": "M1488.8 323.5l2.6 2.1 0.5 3.9-4.5 0.2-4.7-0.4-3.2 1-5.5-2.5-0.4-1.2 2.6-4.8 2.6-1.6 4.3 1.4 2.9 0.2 2.8 1.7z", "cx": 1482.5, "cy": 325.7, "lx": 1482.5, "ly": 325.7, "lSize": 3.6, "area": 126.5}, {"id": "bw", "name": "Botsvana", "capital": "Gaborone", "flag": "🇧🇼", "color": "#059669", "population": 17, "treasury": 547, "tax": 44, "trade": 34, "oil": 4, "portFee": 23, "army": 37, "upkeep": 8, "infraCost": 11, "foreignCost": 5, "stability": 61, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1127.6 615.7l1.9 5.1 1.1 1.2 1.6 3.7 6.1 7 2.3 0.7-0.1 2.3 1.5 4.1 4.3 1 3.4 2.9-8.1 4.7-5.2 4.8-2 4.3-1.8 2.4-3 0.5-1.2 3.1-0.6 2-3.6 1.4-4.5-0.3-2.5-1.8-2.3-0.7-2.8 1.4-1.5 3.1-2.7 1.9-2.8 2.9-4 0.7-1.1-2.3 0.6-3.9-3-6.1-1.4-1 0.6-18.7 5.5-0.2 0.8-22.9 4.2-0.2 8.7-2.3 2 2.7 3.7-2.5 1.7 0 3.2-1.5 1 0.5z", "cx": 1118.3, "cy": 643.6, "lx": 1118.3, "ly": 643.6, "lSize": 3.7, "area": 1846.4}, {"id": "cf", "name": "Orta Afrika Cum.", "capital": "Bangui", "flag": "🇨🇫", "color": "#d97706", "population": 24, "treasury": 404, "tax": 33, "trade": 31, "oil": 5, "portFee": 24, "army": 42, "upkeep": 9, "infraCost": 8, "foreignCost": 4, "stability": 62, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1121.3 446.5l3.9 2.5 3.1 2.6 0.1 2.1 3.9 3.3 2.4 2.8 1.4 3.8 4.3 2.6 0.9 2-1.8 0.7-3.7-0.1-4.2-0.7-2.1 0.5-0.9 1.6-1.8 0.2-2.2-1.4-6.3 3.2-2.6-0.6-0.8 0.5-1.6 3.9-4.3-1.3-4.1-0.6-3.6-2.4-4.7-2.2-3 2.1-2.2 3.2-0.5 4.5-3.6-0.3-3.9-1.1-3.3 3.4-3 6-0.6-1.9-0.3-2.9-2.6-2.1-2.1-3.3-0.5-2.3-2.7-3.4 0.5-1.9-0.6-2.7 0.4-5 1.4-1.1 2.8-6.5 4.6-0.5 1-1.7 1 0.2 1.4 1.4 7.1-2.4 2.4-2.5 2.9-2.3-0.6-2.2 1.6-0.6 5.5 0.4 5.2-3 4-7 2.8-2.6 3.6-1.1 0.7 2.7 3.3 4 0 2.7-0.8 2.6 0.4 2 1.9 1.9 0.5 0.3z", "cx": 1101.6, "cy": 459.8, "lx": 1101.6, "ly": 459.8, "lSize": 3.7, "area": 1847.7}, {"id": "canada", "name": "Kanada", "capital": "Ottawa", "flag": "🇨🇦", "color": "#64748b", "population": 40, "treasury": 2100, "tax": 150, "trade": 140, "oil": 95, "portFee": 60, "army": 105, "upkeep": 26, "infraCost": 38, "foreignCost": 20, "stability": 86, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 665.9 203.6 669.3 204.5 674 204.3 670.7 206.9 668.7 207.3 663.2 204.6 662.6 202.5 665.1 200.6 665.9 203.6 Z M 680.3 187.6 677.9 187.7 672.1 185.8 668.6 182.8 670.5 182.3 676.4 183.9 680.6 186.5 680.3 187.6 Z M 372.4 191.3 369.3 192.2 363 189.4 363 187.2 360.1 185 360.4 183.2 356.1 182.1 356.7 178.7 358.2 177.3 362.3 178.6 364.7 179.6 368.8 180.2 369 182.4 369.4 185.3 372.6 187.9 372.4 191.3 Z M 711.5 177.8 706.5 183.2 710.4 181.1 713.3 182.5 710.9 184.6 714.7 186.3 717.5 184.8 721.8 186.7 719 191.3 722.8 190.2 722.5 193.5 723 197.4 719.4 203 717 203.2 714.1 202 716.6 196.9 715.4 196.1 708.1 201.5 705.1 201.3 709.5 198.3 705.1 196.8 699.6 197.2 690 197 689.8 195.2 693.6 192.9 691.9 191.3 697.3 187.5 705.5 177.6 709.7 174.1 714.7 172 716.8 172.2 715.3 173.9 711.5 177.8 Z M 351.5 156.4 353 157.2 358 156.7 350.8 163.6 351.1 168.6 349.2 168.6 348.5 165.8 349 162.9 348.2 161 349.5 158.3 351.5 156.4 Z M 634.9 108.9 631.3 111.9 629.6 111.4 629.5 109.7 629.9 109.3 632.7 107.6 634.4 107.7 634.9 108.9 Z M 625.2 105.7 618 108.9 615 108.7 615 107.2 620 104.5 626 104.6 625.2 105.7 Z M 622.1 88.9 621.2 91.4 623.9 90.5 625.4 92 628.9 94 632.7 95.7 631.3 98.4 634.8 98 636.7 99.9 631.7 101.7 625.8 100.3 625 97.7 618.7 100.8 610.5 103.7 611.2 100.4 604.9 100.9 610.6 98.1 614.2 93.6 619.3 88.5 622.1 88.9 Z M 667 80.6 662.1 80.9 662.8 78.2 666.6 75.1 670.9 74.4 673.2 75.9 671.7 78.2 670.8 79 667 80.6 Z M 592.5 69.9 588.4 71.8 584.2 70.2 580.3 70.7 576.9 68.3 581.9 66.6 586.8 64.3 589.8 65.8 591.4 66.8 591.8 67.8 592.5 69.9 Z M 645.5 212.5 643.3 208.9 646.2 200.4 644.6 198.6 640.9 199.6 639.8 198 634.3 202.7 631.1 207.6 628.3 210.5 625.8 211.5 624.1 211.8 623 213.3 613.7 213.3 605.9 213.4 603.2 214.5 596.4 218.9 596.4 218.8 595.5 218.4 593.5 219.3 591.6 220.6 589.8 219.5 585.1 220.3 581.2 221.2 579.3 222 577 224.1 578.8 224.8 580.5 224.4 580.8 224.4 580.5 226.3 575.7 227 572.9 227.8 571.2 228.8 568.6 228.2 567 228.5 564.1 230.3 559.5 232.3 556.8 231.9 558.8 229.7 562.5 226.2 566.6 224.1 567.7 222.3 568.6 219.3 572.4 215.8 573.3 211.8 574.4 215.7 578.2 216.6 580.6 214.5 579.2 209.7 578.3 207.7 574.3 206.5 570.5 205.8 566.6 205.8 563.2 205 562.8 203.6 561.4 204.5 560.2 204.3 562.1 202.2 560.3 201.4 562.2 199 561 197.2 562.7 195.4 557.5 194.5 557.4 190.9 556.6 190.1 553.3 189.9 549.2 188.7 547.7 189.5 545.9 191 542.6 192 539.5 194.5 534.1 192.8 529.7 193.6 525.8 191.7 521.2 190.7 517.9 190.3 516.9 189.3 517.8 185.9 516.1 185.9 514.8 188.3 504.6 188.3 487.6 188.3 470.8 188.3 455.9 188.3 441.1 188.3 426.4 188.3 411.3 188.3 406.5 188.3 391.8 188.3 377.7 188.3 377 188.3 371.6 182.2 370 179.5 363 176.9 364.3 171.4 367.9 167.7 363.8 165 366.9 160.1 364.8 155.7 367.3 152.5 372.4 149.6 375.6 145.8 371 142 372.4 135.1 373.5 130.9 371.9 128.2 371.1 125.8 371.7 122.7 365.2 124.6 357.6 127.9 357.3 124.1 356.8 121.5 354 119.9 349.8 119.7 385.4 87 410 66.6 416 67.9 419.3 70.5 423 71 429.3 68.8 436.3 67.1 441.6 67.7 450.5 65.4 458.7 64.1 458.9 66.3 463.4 65 467.3 62.5 469.4 63.1 470.8 67.9 480.3 64.2 476.4 68.3 482.4 67.4 485.6 65.9 490.2 66.2 494.1 68.4 501.6 70.4 506.3 71.3 510.7 71 513.6 73.8 505.1 76.5 511.5 77.6 523.4 77 527.8 76 529.2 79.3 536.3 76.6 534.2 74.2 538.7 72.4 543.9 72.1 547.8 71.6 549.9 72.9 551.4 75.8 556.4 75.4 561.7 77.9 568.9 77 574.9 77.1 577.3 73.7 581.8 72.8 586.7 74.6 582.4 79.8 588.6 75.4 591.8 75.6 598.2 70.1 596.6 66.8 593.7 64.6 599.2 58.7 607.4 54.9 611.9 55.8 613.9 58.1 614.3 64.1 608.5 66.7 615.2 67.8 610.8 73.3 619.7 69.1 621.9 72.6 617.6 76.6 618.9 80.3 626.2 76.4 632.7 71.6 637.4 65.7 642.9 66.1 648.3 66.9 651.9 69.6 650.2 72.3 645.1 75.2 646 78.1 643.6 80.8 632.7 84.7 626.2 85.6 623 83.9 619.7 86.7 612.3 91.4 609.3 93.9 601.6 97.7 595.1 98.1 590 100.5 587.1 104.3 581.4 105 572.7 109.7 563.3 116.2 558.3 120.8 553.4 127.7 559.4 128.7 557.9 134.2 557.1 138.8 564.4 137.6 571.4 140.2 574.7 142.5 576.4 145.3 581.3 147 584.9 149.5 592.5 149.9 597.3 150.5 593.7 155.7 592 161.8 592.1 168.7 596.5 174.6 601.2 172.6 606.8 166.2 609.1 156.6 607.4 153.4 616.4 150.5 623.9 146.3 628.7 142.1 630.4 138.1 630 133 626.8 128.5 635.7 122.3 636.7 117 640.6 108 644.4 106.6 651.1 108.2 655.3 108.8 659.8 107.2 662.9 109.2 666.5 112.6 666.7 114.8 674.4 115.3 671.8 120.2 669.5 127.6 673.3 128.6 674.9 132.1 683.1 128.8 690.6 122.2 694.8 119.5 695.9 124.8 698.5 132.3 700.5 139.5 697.1 143.3 701.9 146.7 704.8 150.1 711.7 151.7 714.1 153.6 714.1 158.8 717.5 159.6 718.6 161.9 716.6 168.8 712.3 171.1 708.1 173.3 699.3 175.5 691.4 180.5 682.8 181.6 672.7 180.2 665.4 180.2 660.1 180.6 654.4 185.1 647 187.9 636.9 196.1 629 201.9 633.7 200.9 644.6 192.6 656.9 187.4 664.5 186.8 667.8 189.9 661.7 194.1 661.1 200.8 661.2 205.6 666.8 208.7 675.4 207.8 682.6 200.7 681.6 205.3 684.1 207.6 676.7 211.7 664.3 215.5 658.5 218 651.3 222.6 647.6 222.1 649.1 216.8 659.5 211.5 651.4 211.7 645.5 212.5 Z M 539 48.7 534.3 51.1 544.8 49.6 547.4 52.2 554.7 49.5 556.5 51.2 554.3 56.3 558.6 54.2 561.4 48.9 565.7 48.1 568.7 48.9 570.9 51 568.2 56.1 565.8 59.8 570 62.4 575 65 572.4 67.3 565.3 67.8 566.1 69.8 562.9 71.8 556.2 71 550.5 69.5 545.4 69.8 535.9 71.7 524.6 72.5 516.7 73 517 70.4 512.9 69 508.6 69.6 508 65.3 511.3 64.7 518.6 63.8 524.1 64.1 530.3 63.1 523.8 61.9 514.7 62.3 509 62.2 509 60.3 520.7 58.1 514.4 58.2 509 56.8 516.8 52.9 522 50.8 536.2 47.7 539 48.7 Z M 578.5 47.2 571.5 50.6 569.2 47 571.3 46.2 576.8 46 578.5 47.2 Z M 687.1 48.8 686.4 50.2 682.3 50.1 678.2 50 673.3 50.7 672.4 50.3 670.3 47.6 672 45.8 674.2 45.4 682.6 46 687.1 48.8 Z M 647.3 48.5 647.6 51.7 654.8 47.6 666.5 45.5 668.8 50.8 665.6 54.2 674.6 52.7 679.9 50.6 686.7 53.2 690.4 55.7 689.3 58 697.5 56.8 699.4 60.2 707.8 62.3 710 64.4 710.9 69.5 701.8 72 709.5 75.6 715.4 76.8 718.7 81.8 725.2 82.2 721.9 86.1 711 92.6 707 90.2 703.2 84.8 697.3 85.5 695 88.8 697.7 92 702.2 94.6 703.2 96.1 703.1 101.8 699.5 105.9 694.8 104.3 686.2 99.8 689.8 104.7 692.6 108.2 692.3 110.2 681.4 107.9 673.8 104.5 670 101.8 672.4 100.1 667.6 97.2 662.9 94.5 662 96.1 648.9 97 646.5 95.1 651.9 90.9 660 90.8 669.3 90.1 669.1 88.1 672.2 85.3 681 79.9 681.4 77.4 680.9 75.6 676.2 72.9 669.1 71.1 672.6 69.7 670.6 66.3 667.2 66 665.3 64.2 662 65.8 654.1 66.5 640.1 65.3 632.7 63.7 626.8 62.9 624.9 61 631.2 58.6 625.5 58.6 628.8 53.3 635.9 48.7 641.9 46.6 653.1 45.2 647.3 48.5 Z M 596.9 45 600.5 46.1 608.1 45.4 607.6 46.9 601.5 49.4 605.3 51.6 600.1 56.3 591.7 58.3 588.3 57.9 587.4 55.9 581.5 51.9 583.2 50.2 590.6 50.8 589.7 47.5 596.9 45 Z M 619.5 50.5 611.7 54.4 607.3 54.2 609.1 49.6 611.7 47.1 615.9 44.9 621.1 43.5 629 43.7 635.2 44.9 625.1 49.5 619.5 50.5 Z M 503.7 57.7 490.2 60.3 490.8 58 484.8 55.2 489.2 53 496.7 49.2 504.3 45.8 504.7 42.7 518.7 41.9 522.9 43 532.4 43.3 534.3 44.7 535.9 46.9 529.4 48.2 515.5 51.8 506.3 55.5 503.7 57.7 Z M 628.9 39.3 624.8 41.2 619.6 40.8 616.4 39.5 620.9 37.3 627.8 35.9 629.2 37.7 628.9 39.3 Z M 620.1 30.6 620.3 32.9 617.5 35.4 611.7 39.2 604.8 39.7 601.6 38.9 605 36 598.4 36.3 602.7 32.5 606.5 32.7 614.2 31 619.1 31.3 620.1 30.6 Z M 580.7 33.2 580 34.9 584.4 34.1 588 34.3 585.7 36.8 580.6 39.1 566.7 39.9 554.4 42.1 548.4 42.2 549.9 40.6 560.6 38.3 542.7 38.9 538.5 38 550.2 33.2 555.6 31.8 563.9 33.5 566.8 36.4 572.9 36.8 573.6 32.1 579.4 30.3 582.5 30.8 580.7 33.2 Z M 636.4 28.8 638.7 30.4 646.1 30.4 647.5 32 644.7 33.8 647.8 34.9 649 36.1 653.9 36.3 659 36.7 666.1 35.7 674.2 35.2 680 35.6 682.3 37.5 681.3 39.5 677.7 40.9 671 42 666.7 41.3 654.9 42.1 646.9 42.2 641.3 41.6 632.7 40 634.3 37.2 636.4 34.8 635 32.6 628 32 625.4 30.5 629.2 28.5 636.4 28.8 Z M 560.7 26.2 554.9 29.9 549.6 31.6 545.8 31.8 535.9 33.9 528.8 34.7 525.2 33.6 536.9 29.9 549.1 26.8 554.6 26.9 560.7 26.2 Z M 641.9 26.8 640.1 26.9 633.5 26.6 634.2 25.3 641.4 25.4 643 26.2 641.9 26.8 Z M 583.1 25.9 574.3 27.3 571 25.8 576.1 24.3 582.1 23.8 586.2 24.5 583.1 25.9 Z M 590.9 21.7 585.2 22.6 579.2 22.6 580.2 21.9 585.9 20.6 587.6 20.8 590.9 21.7 Z M 637.7 24.2 631.1 25.2 629.5 24.1 630.1 22.4 632.3 20.5 636.7 20.7 638.4 21 640.7 22.6 637.7 24.2 Z M 623.9 23 622.8 24.9 617.5 24.4 613.5 22.9 605.7 22.7 611 21.4 608.2 20.3 610.4 18.5 616.5 19.1 624 20.8 623.9 23 Z M 678 16.9 680.7 18.4 674.2 19.7 663.6 23.2 656.8 23.5 650 22.9 648.4 21 650.5 19.4 654.8 18.2 648.2 18.2 646.2 16.7 646.6 14.8 651.5 12.9 655.6 11.6 659.6 11.3 659.3 10.3 667.6 10.1 669.2 12.3 673.9 13.2 678.7 14.1 678 16.9 Z M 757.2 2.9 765.9 3.2 772.6 3.7 777.8 4.7 776.7 5.7 766.9 7.4 757.9 8.2 753.9 9.1 761.4 9.1 750.9 11.6 744.1 12.8 734.8 16.3 726.7 17 723.6 18 712.3 18.4 716.7 19 713.4 19.8 714.1 22.1 709.1 23.7 702.2 25 698.7 26.8 692.1 28.3 691.6 29.4 698.1 29.2 697 30.4 684.3 33.3 675.8 31.9 664.1 32.7 659.1 32.1 652.3 31.8 654.4 29.5 662.4 28.4 664.4 25 667 24.7 674.5 26.7 672.8 23.7 667.9 22.8 672.9 21 680.5 19.9 683.3 18.3 680.3 16.6 681.4 14.4 690.8 14.5 693 15 700.3 13.4 693 12.9 680.4 13.2 676 11.8 675.2 10.1 672.7 8.9 673.8 7.6 679.8 6.8 684 6.7 691.4 6.1 698.2 4.6 702.1 4.8 704.5 5.9 709.5 3.9 714.7 3.3 721.2 2.9 731.6 2.7 732.9 3.1 743.2 2.5 750.2 2.7 757.2 2.9 Z", "cx": 522.7, "cy": 138.8, "lx": 522.7, "ly": 138.8, "lSize": 14.0, "area": 43360.8}, {"id": "che", "name": "İsviçre", "flag": "🇨🇭", "regime": "dem_rep", "color": "#dc2626", "treasury": 2420, "oil": 4, "tax": 148, "trade": 142, "portFee": 0, "army": 62, "upkeep": 30, "infraCost": 44, "foreignCost": 14, "stability": 95, "ports": false, "strait": false, "population": 8.9, "religion": "christian", "capital": "Bern", "path": "M1034.4 197.5l0.2 1.1-0.7 1.5 2.3 1.2 2.6 0.2-0.3 2.5-2.1 1.1-3.8-0.8-1 2.5-2.4 0.2-0.9-1-2.7 2.2-2.5 0.3-2.2-1.4-1.8-2.7-2.4 1 0-2.9 3.6-3.5-0.2-1.6 2.3 0.6 1.3-1.1 4.2 0 1-1.3 5.5 1.9z", "lx": 1027.1, "ly": 202.1, "lSize": 3.6, "cx": 1027.1, "cy": 202.1, "area": 171.5}, {"id": "china", "name": "Çin", "capital": "Pekin", "flag": "🇨🇳", "color": "#d97706", "population": 1410, "treasury": 4200, "tax": 320, "trade": 310, "oil": 55, "portFee": 105, "army": 480, "upkeep": 115, "infraCost": 80, "foreignCost": 43, "stability": 79, "regime": "Cumhuriyet", "religion": "mixed", "strait": false, "path": "M 1602.2 381.9 1597.9 385 1593 383 1592 377.5 1594.2 374.6 1600 372.8 1603.3 372.9 1604.9 375.4 1602.9 378.2 1602.2 381.9 Z M 1625.6 185.5 1634.6 190 1640.6 195.8 1648.2 195.8 1650.8 193.4 1657.7 191.5 1659 197.2 1658.7 199.5 1661.5 206.3 1662.1 212.5 1655.2 211.4 1652.3 213.6 1657 219 1660.9 226.5 1658.4 226.6 1660.3 229.9 1654.8 226.1 1654.8 229.7 1648.4 232.4 1651.2 235.8 1646.6 235.5 1643 233.5 1641.9 238.1 1638 241.5 1635.9 245.6 1629.6 247.4 1627.2 250.4 1622.4 252.2 1623.7 249.2 1621.4 246.7 1623.4 242.4 1618.9 239.1 1615.5 241.3 1611.9 245.8 1610.6 249.9 1605.6 250.2 1604.3 253.2 1609.1 257.5 1613.9 258.6 1615.3 261.4 1620.4 263.3 1624.2 258.7 1630.1 261.2 1633.6 261.4 1635.9 264.7 1629.2 266.5 1628.2 270 1624.4 273.2 1623.5 277.7 1630.6 281.2 1635.2 287.5 1640.7 293.4 1646.2 298.3 1647.8 303.1 1645 304.9 1647.4 308.3 1651.3 310.3 1652.1 315.5 1652.2 320.6 1649.4 321.2 1647.3 328.1 1645 336.6 1641.6 344.2 1635.2 350.1 1628.6 355.6 1622.5 356.3 1619.6 359.1 1617.3 357.1 1614.8 360.2 1607.6 363.5 1601.8 364.4 1601.1 371.2 1598 371.6 1595.8 366.9 1596.7 364.5 1588.9 362.4 1586.5 363.5 1580.6 361.8 1577.5 359.2 1577.8 355.5 1572.5 354.3 1569.4 351.9 1565.3 355.3 1560 356.1 1555.6 356 1552.9 357.6 1550.2 358.5 1552.2 365.9 1549.2 365.7 1548.4 364.2 1547.9 361.5 1544.1 363.4 1541.5 362.2 1537 359.8 1537.8 354.5 1534.1 353.2 1531.7 347.3 1526.1 348.4 1525.4 340.8 1529.6 335.4 1528.7 330.1 1527.4 325.2 1524.7 323.7 1522 319.9 1518.9 320.4 1512.8 319.4 1514 316.7 1510.4 312.7 1507.2 315.4 1502.3 313.9 1496.9 317.9 1493 322.7 1488.8 323.5 1486 321.8 1483.1 321.6 1478.8 320.2 1476.2 321.8 1473.6 326.6 1472.1 321.5 1469 322.9 1462.5 322.2 1456 320.8 1451 317.9 1446.5 316.7 1444 313.6 1440.7 312.7 1434.3 308.5 1429.5 306.5 1427.6 308 1419 303.5 1412.8 299.5 1409.6 292.4 1413.7 293.3 1413.1 290 1410.1 286.7 1409.3 281.5 1401.6 273.9 1392.1 271.4 1389.2 266.4 1384.5 263.4 1383 261.6 1381.2 258 1380.7 255.5 1377 254 1375.5 254.7 1372.4 248.7 1373.5 247.3 1372.3 245.8 1376.4 242.8 1379.6 241.5 1385.4 242.4 1386 238.3 1392.4 237.6 1393.4 235 1400.3 231.6 1400.5 230.2 1398.8 226.5 1401.7 224.9 1392.9 213.9 1402 211.4 1404 210 1403 198.7 1413.8 200.8 1415.4 197.9 1412.9 191.7 1416.7 191.1 1418.6 186.9 1420.3 186.4 1423.6 190.8 1429.3 194.1 1437.5 196.4 1443.3 201.5 1444.7 208.8 1447.7 211.6 1454.2 212.7 1461.4 213.5 1469.4 217.5 1472.8 218.2 1477.8 224 1482.5 227.8 1488.1 227.6 1499.4 229.1 1505.8 228.2 1511.4 229.1 1520.8 233 1527 233 1530.3 234.9 1534.7 231.5 1541.9 229.3 1549.5 229.1 1554.4 226.9 1556.4 223.5 1558.8 221.3 1556.9 219.2 1554 216.8 1554.5 212.7 1557.7 213.3 1563.6 214.6 1566.8 211.2 1573.2 208.8 1574.5 204.6 1577 202.8 1583.8 202 1588.2 202.7 1587.4 200.5 1580.2 196.1 1575 194.1 1572.5 196.4 1567 195.4 1564.7 196.2 1561.9 193.7 1561.6 187.4 1561 182.7 1568.4 185.1 1572.8 181.2 1570.9 178.4 1570.7 171.9 1572 169.9 1569.5 166.5 1565.8 165.1 1567.5 162 1572.6 160.9 1578.8 160.7 1587.4 162.6 1593.4 164.8 1601.1 171 1604.9 173.7 1609.4 177.5 1615.6 183.5 1625.6 185.5 Z", "cx": 1534.9, "cy": 268.7, "lx": 1534.9, "ly": 268.7, "lSize": 14.0, "area": 32203.8}, {"id": "ci", "name": "Fildişi Sahili", "capital": "Yamoussoukro", "flag": "🇨🇮", "color": "#8b5cf6", "population": 19, "treasury": 369, "tax": 29, "trade": 28, "oil": 2, "portFee": 18, "army": 28, "upkeep": 6, "infraCost": 7, "foreignCost": 4, "stability": 82, "regime": "Cumhuriyet", "religion": "mixed", "strait": false, "path": "M955.9 435.2l2.5 1.4 1 2.2 2.5 1.3 2-1.6 2.6-0.2 3.9 1.6 1.5 9.2-2.4 5.3-1.5 7.3 2.4 5.5-0.2 2.6-2.6 0-3.9-1.2-3.7 0-6.7 1.2-3.9 1.8-5.6 2.4-1.1-0.2 0.4-5.3 0.6-0.8-0.2-2.5-2.4-2.7-1.8-0.4-1.6-1.8 1.2-2.9-0.5-3.1 0.2-1.8 0.9 0 0.4-2.8-0.4-1.3 0.5-0.9 2.1-0.7-1.4-5.2-1.3-2.6 0.5-2.2 1.1-0.5 0.8-0.6 1.5 1 4.4 0 1-1.8 1 0.1 1.6-0.7 0.9 2.7 1.3-0.8 2.4-1z", "cx": 954.6, "cy": 453.3, "lx": 954.6, "ly": 453.3, "lSize": 3.6, "area": 981.9}, {"id": "cm", "name": "Kamerun", "capital": "Yaounde", "flag": "🇨🇲", "color": "#6366f1", "population": 24, "treasury": 501, "tax": 32, "trade": 30, "oil": 3, "portFee": 19, "army": 44, "upkeep": 10, "infraCost": 8, "foreignCost": 4, "stability": 79, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1072.8 454.2l-2.8 6.5-1.4 1.1-0.4 5 0.6 2.7-0.5 1.9 2.7 3.4 0.5 2.3 2.1 3.3 2.6 2.1 0.3 2.9 0.6 1.9-0.4 3.4-4.5-1.5-4.6-1.7-7.1-0.2-0.7-0.4-3.4 0.8-3.4-0.8-2.7 0.4-9.3-0.1 0.9-5.1-2.3-4.3-2.6-1-1.1-2.9-1.5-0.9 0.1-1.8 1.4-4.6 2.7-6.2 1.6 0 3.4-3.8 2.1-0.1 3.2 2.7 3.9-2.2 0.5-2.7 1.3-2.6 0.8-3.2 3-2.6 1.1-4.5 1.2-1.5 0.8-3.3 1.4-4.1 4.7-5 0.3-2.1 0.6-1.2-2.3-2.5 0.2-2.1 1.5-0.3 2.3 4.1 0.5 4.2-0.2 4.3 3.2 5.8-3.2 0-1.6 0.4-2.6-0.6-1.2 3 3.4 3.8 2.5 1.1 0.8 2.6 1.8 4.4-0.8 1.8z", "cx": 1057.7, "cy": 465.5, "lx": 1057.7, "ly": 465.5, "lSize": 3.6, "area": 1365.5}, {"id": "cd", "name": "Kongo DC", "capital": "Kinşasa", "flag": "🇨🇩", "color": "#e11d48", "population": 27, "treasury": 557, "tax": 52, "trade": 39, "oil": 7, "portFee": 18, "army": 57, "upkeep": 13, "infraCost": 13, "foreignCost": 5, "stability": 80, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1141.3 468.2l3.5 5.3 2.6 0.8 1.5-1.1 2.6 0.4 3.1-1.3 1.4 2.7 5.1 4.3-0.3 7.5 2.3 0.9-1.9 2.2-2.1 1.8-2.2 3.3-1.2 3-0.3 5.1-1.3 2.5-0.1 4.8-1.6 1.8-0.2 3.8-0.8 0.5-0.6 3.6 1.4 2.9 0.1 1-1.2 10.3 1.5 3.6-1 2.7 1.8 4.6 3.4 3.5 0.7 3.5 1.6 1.7-0.3 1.1-0.9-0.3-7.7 1.1-1.5 0.8-1.7 4.1 1.2 2.8-1.1 7.6-0.9 6.4 1.5 1.2 3.9 2.5 1.6-1.2 0.2 6.9-4.3 0-2.2-3.5-2-2.8-4.3-0.9-1.2-3.3-3.5 2-4.4-0.9-1.9-2.9-3.5-0.6-2.7 0.1-0.3-2-1.9-0.1-2.6-0.4-3.5 1-2.4-0.2-1.4 0.6 0.4-7.6-1.8-2.4-0.4-4 0.9-3.9-1.1-2.4-0.1-4.1-6.8 0.1 0.5-2.3-2.9 0-0.3 1.1-3.5 0.3-1.5 3.7-0.9 1.6-3.1-0.9-1.8 0.9-3.8 0.5-2.1-3.3-1.3-2.1-1.6-3.9-1.3-4.7-16.7-0.1-2 0.7-1.7-0.1-2.3 0.9-0.8-2 1.4-0.7 0.2-2.8 1-1.6 2-1.4 1.5 0.7 2-2.5 3.1 0.1 0.3 1.8 2.1 1.1 3.4-4 3.3-3.1 1.4-2.1-0.1-5.3 2.5-6.2 2.6-3.3 3.7-3.1 0.7-2 0.1-2.4 0.9-2.2-0.3-3.7 0.7-5.7 1.1-4 1.7-3.4 0.3-3.9 0.5-4.5 2.2-3.2 3-2.1 4.7 2.2 3.6 2.4 4.1 0.6 4.3 1.3 1.6-3.9 0.8-0.5 2.6 0.6 6.3-3.2 2.2 1.4 1.8-0.2 0.9-1.6 2.1-0.5 4.2 0.7 3.7 0.1 1.8-0.7z", "cx": 1119.7, "cy": 520.0, "lx": 1119.7, "ly": 520.0, "lSize": 7.0, "area": 6854.6}, {"id": "cg", "name": "Kongo", "capital": "Brazzavil", "flag": "🇨🇬", "color": "#d97706", "population": 16, "treasury": 443, "tax": 29, "trade": 25, "oil": 2, "portFee": 18, "army": 29, "upkeep": 6, "infraCost": 7, "foreignCost": 4, "stability": 62, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1090.9 479.3l-0.3 3.9-1.7 3.4-1.1 4-0.7 5.7 0.3 3.7-0.9 2.2-0.1 2.4-0.7 2-3.7 3.1-2.6 3.3-2.5 6.2 0.1 5.3-1.4 2.1-3.3 3.1-3.4 4-2.1-1.1-0.3-1.8-3.1-0.1-2 2.5-1.5-0.7-2.1-2.2-1.7 1.1-2.3 2.8-4.6-6.8 4.3-3.6-2.1-4.2 2-1.6 3.8-0.8 0.4-2.9 3.1 3.1 5 0.3 1.7-3 0.7-4.3-0.6-5-2.7-3.8 2.5-7.5-1.4-1.2-4.2 0.5-1.6-3.3 0.4-2.8 7.1 0.2 4.6 1.7 4.5 1.5 0.4-3.4 3-6 3.3-3.4 3.9 1.1 3.6 0.3z", "cx": 1072.1, "cy": 507.2, "lx": 1072.1, "ly": 507.2, "lSize": 3.6, "area": 1005.4}, {"id": "co", "name": "Kolombiya", "capital": "Bogota", "flag": "🇨🇴", "color": "#d97706", "population": 52, "treasury": 760, "tax": 58, "trade": 54, "oil": 45, "portFee": 30, "army": 95, "upkeep": 21, "infraCost": 14, "foreignCost": 8, "stability": 63, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M584.4 426.2l-3.7 1.1-1.6 3.2-2.3 1.8-1.8 2.4-0.9 4.6-1.8 3.8 2.9 0.4 0.6 2.9 1.2 1.5 0.3 2.5-0.7 2.4 0.1 1.4 1.4 0.5 1.2 2.2 7.3-0.6 3.3 0.8 3.8 5.6 2.3-0.7 4.1 0.3 3.2-0.7 2 1.1-1.2 3.4-1.3 2.2-0.6 4.6 1.1 4.3 1.5 1.9 0.2 1.4-2.9 3.2 2 1.4 1.5 2.3 1.6 6.4-1.1 0.8-1-3.8-1.6-2.1-1.9 2.3-11-0.2 0 4 3.3 0.7-0.2 2.5-1.1-0.7-3.2 1-0.1 4.7 2.6 2.4 0.9 3.6-0.1 2.8-2.2 17.6-2.9-3.4-1.7-0.1 3.5-6.6-4.4-3-3.4 0.6-2.1-1.1-3.1 1.7-4.2-0.9-3.5-6.7-2.6-1.6-1.8-3.1-3.8-3-1.5 0.6-2.4-1.5-2.8-2.1-1.6 1-4.8-0.9-1.4-2.8-1.1 0.1-5.6-3.6-0.7-2 2.1-0.5-0.2-3.2 1.4-2.4 2.8-0.4 2.5-4 2.2-3.4-2-1.5 1.2-3.7-1.1-5.9 1.3-1.7-0.7-5.4-2.2-3.5 0.9-3.1 1.8 0.5 1.1-1.9-1.1-3.8 0.7-0.9 2.9 0.2 4.5-4.5 2.4-0.7 0.1-2.1 1.4-5.5 3.4-2.9 3.5-0.2 0.6-1.3 4.4 0.5 4.6-3.2 2.3-1.4 2.9-3.1 2 0.4 1.3 1.7-1.2 2.1z", "cx": 572.6, "cy": 476.7, "lx": 572.6, "ly": 476.7, "lSize": 5.0, "area": 3414.3}, {"id": "cr", "name": "Kosta Rika", "capital": "San Jose", "flag": "🇨🇷", "color": "#64748b", "population": 15, "treasury": 306, "tax": 33, "trade": 20, "oil": 3, "portFee": 20, "army": 31, "upkeep": 7, "infraCost": 8, "foreignCost": 3, "stability": 58, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M514.6 431.6l1.2 3.5 2 2.6 2.5 2.7-2.2 0.6-0.1 2.6 1.1 0.9-0.9 0.8 0.2 1.1-0.6 1.3-0.3 1.3-3-1.4-1.1-1.4 0.7-1.1-0.1-1.4-1.5-1.5-2.2-1.3-1.8-0.8-0.3-1.9-1.4-1.1 0.2 1.8-1.2 1.6-1.2-1.8-1.7-0.7-0.7-1.2 0.1-2 0.9-2-1.5-0.9 1.4-1.3 0.9-0.8 3.6 1.7 1.3-0.8 1.8 0.5 0.8 1.3 1.7 0.5 1.4-1.4z", "cx": 511.3, "cy": 437.8, "lx": 511.3, "ly": 437.8, "lSize": 3.6, "area": 160.7}, {"id": "cu", "name": "Küba", "capital": "Havana", "flag": "🇨🇺", "color": "#0891b2", "population": 18, "treasury": 309, "tax": 36, "trade": 28, "oil": 4, "portFee": 23, "army": 26, "upkeep": 6, "infraCost": 9, "foreignCost": 4, "stability": 85, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M544.8 355.7l1.9 2.3 5.2-0.7 1.8 1.5 4.2 4 3.2 2.9 1.8-0.1 3.2 1.3-0.6 1.8 4 0.3 3.9 2.6-0.8 1.5-3.8 0.8-3.8 0.3-3.7-0.5-8.1 0.6 4.2-3.5-2.1-1.7-3.6-0.4-1.7-1.9-0.8-3.6-3.2 0.2-5-1.7-1.5-1.4-7.1-1-1.8-1.2 2.3-1.6-5.4-0.3-4.4 3.3-2.3 0.1-1 1.6-2.8 0.7-2.3-0.7 3.2-1.9 1.5-2.4 2.7-1.4 3-1.2 4.3-0.6 1.4-0.8 4.7 0.5 4.4 0.1 4.9 2.2z", "cx": 547.9, "cy": 362.9, "lx": 547.9, "ly": 362.9, "lSize": 3.6, "area": 356.3}, {"id": "cze", "name": "Çekya", "flag": "🇨🇿", "regime": "dem_rep", "color": "#1d4ed8", "treasury": 1180, "oil": 6, "tax": 88, "trade": 82, "portFee": 0, "army": 54, "upkeep": 25, "infraCost": 30, "foreignCost": 9, "stability": 86, "ports": false, "strait": false, "population": 10.8, "religion": "christian", "capital": "Prag", "path": "M1059.7 175.2l2.5 2 3.7 0.5-0.2 1.7 2.8 1.3 0.6-1.6 3.4 0.7 0.7 2 3.7 0.3 2.6 3.1-1.5 0-0.7 1.1-1.1 0.3-0.2 1.4-0.9 0.3-0.1 0.6-1.6 0.6-2.2-0.1-0.6 1.4-2.4-1.2-2.3 0.3-4-1.9-1.7 0.5-2.6 2.6-3.8-2.1-3-2.6-2.6-1.5-0.7-2.7-1-1.8 3.4-1.3 1.7-1.6 3.5-1.2 1.1-1.2 1.3 0.7 2.2-0.6z", "lx": 1062.0, "ly": 183.5, "lSize": 3.6, "cx": 1062.0, "cy": 183.5, "area": 310.4}, {"id": "deu", "name": "Almanya", "flag": "🇩🇪", "regime": "dem_rep", "color": "#475569", "treasury": 2950, "oil": 18, "tax": 210, "trade": 165, "portFee": 48, "army": 145, "upkeep": 68, "infraCost": 65, "foreignCost": 22, "stability": 86, "ports": true, "strait": false, "population": 83.2, "religion": "christian", "capital": "Berlin", "path": "M1053.9 158.9l1.4 3.1-1.2 1.7 1.9 2.1 1.5 3.3-0.2 2.2 2.4 3.9-2.2 0.6-1.3-0.7-1.1 1.2-3.5 1.2-1.7 1.6-3.4 1.3 1 1.8 0.7 2.7 2.6 1.5 3 2.6-1.6 2.9-1.7 0.8 1 4.1-0.4 1.1-1.7-1.3-2.4-0.2-3.5 1.1-4.4-0.3-0.6 1.7-2.7-1.7-1.4 0.3-5.5-1.9-1 1.3-4.2 0 0.4-4.5 2.4-4.2-7.2-1.2-2.4-1.6 0.2-2.7-1-1.4 0.4-4.2-1.1-6.5 2.9 0 1.2-2.3 0.9-5.6-0.9-2.1 0.8-1.3 4-0.3 1 1.3 3.1-3-1.3-2.3-0.4-3.4 3.7 0.8 2.9-0.9 0.3 2.3 4.9 1.4 0.1 2.2 4.7-1.2 2.6-1.6 5.6 2.4 2.4 1.9z", "lx": 1036.5, "ly": 175.3, "lSize": 3.6, "cx": 1036.5, "cy": 175.3, "area": 1384.6}, {"id": "dj", "name": "Cibuti", "capital": "Cibuti", "flag": "🇩🇯", "color": "#eab308", "population": 11, "treasury": 422, "tax": 29, "trade": 24, "oil": 6, "portFee": 28, "army": 23, "upkeep": 5, "infraCost": 7, "foreignCost": 3, "stability": 78, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M1229.5 428.2l-1.9 3.5-1.3-1.2-1.3 0.5-3.2-0.1-0.2-2-0.5-1.8 1.8-3 1.9-2.8 2.4 0.6 1.7-1.6 1.4 2-0.1 2.6-3.1 1.6 2.4 1.7z", "cx": 1225.8, "cy": 426.2, "lx": 1225.8, "ly": 426.2, "lSize": 3.6, "area": 66.0}, {"id": "dnk", "name": "Danimarka", "flag": "🇩🇰", "regime": "monarchy", "color": "#dc2626", "treasury": 1740, "oil": 26, "tax": 114, "trade": 108, "portFee": 36, "army": 48, "upkeep": 22, "infraCost": 36, "foreignCost": 11, "stability": 92, "ports": true, "strait": false, "population": 5.9, "religion": "christian", "capital": "Kopenhag", "path": "M 1046.1 147.7 1043.7 152.6 1038.5 149.1 1037.6 146.6 1044.4 144.6 1046.1 147.7 Z M 1033.3 151.5 1030.4 152.4 1026.7 151.6 1024.6 148.2 1024.2 142.1 1024.8 140.4 1026.1 138.6 1030.1 138.3 1031.7 136.6 1035.3 134.9 1035.3 138 1034.1 140 1034.8 141.6 1037.4 142.5 1036.4 144.8 1035 144.2 1031.9 148.5 1033.3 151.5 Z", "lx": 1030.0, "ly": 144.0, "lSize": 3.6, "cx": 1030.0, "cy": 144.0, "area": 175.2}, {"id": "do", "name": "Dominik Cum.", "capital": "Santo Domingo", "flag": "🇩🇴", "color": "#10b981", "population": 17, "treasury": 368, "tax": 35, "trade": 28, "oil": 6, "portFee": 28, "army": 25, "upkeep": 6, "infraCost": 9, "foreignCost": 4, "stability": 80, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M585.7 386l0.3-1.8-1.3-1.9 1.5-1.1 0.7-2.5-0.1-3.4 0.8-1.1 4.3 0 3.2 1.6 1.5-0.1 0.7 2.3 3.1-0.2-0.4 1.9 2.5 0.3 2.5 2.3-2.3 2.6-2.6-1.4-2.6 0.3-1.8-0.3-1.1 1.2-2.2 0.4-0.7-1.6-1.9 0.9-2.7 4.4-1.3-1-0.1-1.8z", "cx": 593.2, "cy": 380.6, "lx": 593.2, "ly": 380.6, "lSize": 3.6, "area": 147.4}, {"id": "dz", "name": "Cezayir", "capital": "Cezayir", "flag": "🇩🇿", "color": "#10b981", "population": 46, "treasury": 940, "tax": 52, "trade": 48, "oil": 90, "portFee": 28, "army": 125, "upkeep": 26, "infraCost": 13, "foreignCost": 7, "stability": 68, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M1031 264.6l-1 3.3 1 6.1-1.1 5.3-3.2 3.6 0.6 4.8 4.5 3.9 0.1 1.5 3.4 2.6 2.6 11.5 1.9 5.7 0.4 3-0.8 5.2 0.4 3-0.6 3.5 0.6 4-2.2 2.7 3.4 4.7 0.2 2.7 2.1 3.6 2.5-1.2 4.5 3 2.5 4-18.8 12.3-16 12.6-7.8 2.8-6.2 0.7-0.1-4.1-2.6-1.1-3.5-1.8-1.3-3-18.7-14-18.6-14-20.5-15.6 0.1-1.2 0.1-0.4 0.1-7.6 8.9-4.8 5.4-1 4.5-1.7 2.1-3.2 6.4-2.5 0.3-4.8 3.1-0.6 2.5-2.3 7.1-1.1 1-2.5-1.4-1.4-1.9-6.8-0.3-3.9-1.9-4.1 5.1-3.5 5.8-1.1 3.3-2.6 5.1-2 9-1.1 8.8-0.5 2.7 0.9 4.9-2.5 5.7-0.1 2.2 1.5 3.6-0.4z", "cx": 1000.6, "cy": 321.2, "lx": 1000.6, "ly": 321.2, "lSize": 7.4, "area": 7492.1}, {"id": "ec", "name": "Ekvador", "capital": "Kito", "flag": "🇪🇨", "color": "#06b6d4", "population": 22, "treasury": 432, "tax": 34, "trade": 30, "oil": 5, "portFee": 25, "army": 42, "upkeep": 9, "infraCost": 8, "foreignCost": 4, "stability": 69, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M559 502.8l0.8 4.9-1.7 4.1-6.1 6.8-6.7 2.5-3.4 5.6-0.9 4.3-3.1 2.7-2.5-3.3-2.3-0.7-2.3 0.5-0.3-2.3 1.6-1.5-0.7-2.7 2.9-4.8-1.3-2.8-2.1 3-3.5-2.9 1.1-1.8-1-5.8 2-1 1-4 2.1-4.1-0.3-2.6 3.1-1.4 3.9-2.5 5.6 3.6 1.1-0.1 1.4 2.8 4.8 0.9 1.6-1 2.8 2.1 2.4 1.5z", "cx": 542.0, "cy": 511.2, "lx": 542.0, "ly": 511.2, "lSize": 3.6, "area": 741.4}, {"id": "egy", "name": "Mısır", "flag": "🇪🇬", "regime": "pres", "color": "#d97706", "treasury": 980, "oil": 45, "tax": 88, "trade": 60, "portFee": 85, "army": 165, "upkeep": 75, "infraCost": 35, "foreignCost": 10, "stability": 70, "ports": true, "strait": true, "population": 112.0, "religion": "sunni", "capital": "Kahire", "path": "M1172.1 301.4l3.9 9.4 0.7 1.6-1.3 2.6-0.7 4.8-1.2 3.4-1.2 1.1-2-2.1-2.7-2.8-4.7-9.2-0.5 0.6 2.8 6.7 3.9 6.5 4.9 10 2.3 3.5 2 3.6 5.4 7.1-1 1.1 0.4 4.2 6.8 5.8 1.1 1.3-22.1 0-21.5 0-22.3 0-1-23.7-1.3-22.8-2-5.2 1.1-3.9-1-2.8 1.7-3.1 7.2-0.1 5.4 1.7 5.5 1.9 2.6 1 4-2 2.1-1.8 4.7-0.6 3.9 0.8 1.8 3.2 1.1-2.1 4.4 1.5 4.3 0.4 2.5-1.6z", "lx": 1150.3, "ly": 331.8, "lSize": 4.8, "stName": "Süveyş Kanalı", "cx": 1150.3, "cy": 331.8, "area": 3188.9}, {"id": "er", "name": "Eritre", "capital": "Asmara", "flag": "🇪🇷", "color": "#64748b", "population": 12, "treasury": 408, "tax": 27, "trade": 29, "oil": 1, "portFee": 14, "army": 29, "upkeep": 6, "infraCost": 7, "foreignCost": 4, "stability": 72, "regime": "Cumhuriyet", "religion": "mixed", "strait": false, "path": "M1228.9 420.3l-1.7 1.6-2.4-0.6-2-2.1-2.5-3.7-2.6-2.1-1.5-2.2-5-2.6-3.9-0.1-1.4-1.3-3.2 1.5-3.6-2.9-1.5 4.8-6.6-1.4-0.7-2.5 2-9.5 0.3-4.2 1.7-2 4-1.1 2.7-3.6 3.6 7.4 1.9 5.9 3.2 3.1 8 6.1 3.3 3.6 3.2 3.8 1.8 2.2 2.9 1.9z", "cx": 1203.4, "cy": 402.8, "lx": 1203.4, "ly": 402.8, "lSize": 3.6, "area": 362.4}, {"id": "est", "name": "Estonya", "flag": "🇪🇪", "regime": "dem_rep", "color": "#0284c7", "treasury": 620, "oil": 4, "tax": 46, "trade": 48, "portFee": 18, "army": 28, "upkeep": 13, "infraCost": 18, "foreignCost": 5, "stability": 86, "ports": true, "strait": false, "population": 1.3, "religion": "christian", "capital": "Tallinn", "path": "M1113.7 124.6l0.9 1-2.6 3.4 2.4 5.6-1.6 1.9-3.8-0.1-4.4-2.2-2.1-0.7-3.8 1-0.1-3.5-1.5 0.8-3.3-2.1-1-3.4 5.5-1.7 5.6-0.8 5.1 0.9 4.7-0.1z", "lx": 1104.8, "ly": 129.5, "lSize": 3.6, "cx": 1104.8, "cy": 129.5, "area": 187.9}, {"id": "et", "name": "Etiyopya", "capital": "Addis Ababa", "flag": "🇪🇹", "color": "#0891b2", "population": 126, "treasury": 480, "tax": 38, "trade": 30, "oil": 2, "portFee": 6, "army": 95, "upkeep": 20, "infraCost": 10, "foreignCost": 4, "stability": 54, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1207.3 408.5l3.9 0.1 5 2.6 1.5 2.2 2.6 2.1 2.5 3.7 2 2.1-1.9 2.8-1.8 3 0.5 1.8 0.2 2 3.2 0.1 1.3-0.5 1.3 1.2-1.2 2.2 2.2 3.6 2.2 3.1 2.2 2.3 18.7 7.6 4.8-0.1-15.6 19.3-7.3 0.3-5 4.5-3.6 0.1-1.5 2.1-3.9 0-2.3-2.2-5.2 2.7-1.6 2.7-3.8-0.6-1.3-0.7-1.3 0.2-1.8-0.1-7.2-5.4-4 0-1.9-2.1-0.1-3.6-2.9-1.1-3.5-7-2.6-1.5-1-2.6-3-3.1-3.5-0.5 1.9-3.6 3-0.2 0.8-1.9-0.2-5 0-0.8 1.5-6.7 2.6-1.8 0.5-2.6 2.3-5 3.3-3.1 2-6.4 0.7-5.5 6.6 1.4 1.5-4.8 3.6 2.9 3.2-1.5 1.4 1.3z", "cx": 1209.7, "cy": 446.3, "lx": 1209.7, "ly": 446.3, "lSize": 4.9, "area": 3375.1}, {"id": "fin", "name": "Finlandiya", "flag": "🇫🇮", "regime": "dem_rep", "color": "#0369a1", "treasury": 1480, "oil": 4, "tax": 102, "trade": 92, "portFee": 26, "army": 68, "upkeep": 30, "infraCost": 34, "foreignCost": 10, "stability": 93, "ports": true, "strait": false, "population": 5.6, "religion": "christian", "capital": "Helsinki", "path": "M1104.1 70.1l0.4 3.8 7.3 3.7-2.9 4.2 6.5 6.3-1.7 4.8 4.9 4.2-0.9 3.8 7.4 3.9-0.9 2.9-3.4 3.4-8 7.4-8 0.5-7.6 2.1-7.1 1.3-3.2-3.2-4.7-1.9 0.1-5.8-3-5.2 1.6-3.4 3.3-3.5 8.8-6.2 2.6-1.2-0.9-2.4-6.5-2.6-1.8-2.2-1.8-8.5-7.2-3.7-6-2.7 2.2-1.4 5.1 2.8 5.3-0.2 4.7 1.3 3.4-2.4 1.1-4 5.9-1.8 5.8 2.1-0.8 3.8z", "lx": 1099.8, "ly": 96.4, "lSize": 3.6, "cx": 1099.8, "cy": 96.4, "area": 1565.2}, {"id": "ga", "name": "Gabon", "capital": "Libreville", "flag": "🇬🇦", "color": "#059669", "population": 20, "treasury": 449, "tax": 36, "trade": 30, "oil": 3, "portFee": 20, "army": 31, "upkeep": 7, "infraCost": 9, "foreignCost": 4, "stability": 82, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1060.5 487.3l-0.4 2.8 1.6 3.3 4.2-0.5 1.4 1.2-2.5 7.5 2.7 3.8 0.6 5-0.7 4.3-1.7 3-5-0.3-3.1-3.1-0.4 2.9-3.8 0.8-2 1.6 2.1 4.2-4.3 3.6-5.8-6.5-3.7-5.3-3.5-6.6 0.2-2.2 1.3-2 1.3-4.7 1.2-4.8 1.9-0.3 8.2 0 0-7.7 2.7-0.4 3.4 0.8 3.4-0.8 0.7 0.4z", "cx": 1052.6, "cy": 506.0, "lx": 1052.6, "ly": 506.0, "lSize": 3.6, "area": 797.0}, {"id": "gbr", "name": "Birleşik Krallık", "flag": "🇬🇧", "regime": "dem_rep", "color": "#6d28d9", "treasury": 2520, "oil": 55, "tax": 178, "trade": 142, "portFee": 62, "army": 150, "upkeep": 72, "infraCost": 58, "foreignCost": 18, "stability": 81, "ports": true, "strait": false, "population": 67.7, "religion": "christian", "capital": "Londra", "path": "M 956.7 158.2 953.2 157 950.2 157.1 951.4 153.8 950.5 150.6 954.5 150.3 959.4 154.1 956.7 158.2 Z M 972.6 129.5 967.5 136 972.2 135.2 977.3 135.2 976 140.1 971.7 145.5 976.6 145.8 976.9 146.5 981.1 153.6 984.3 154.6 987.2 161.6 988.6 164 994.5 165.1 993.9 169.1 991.5 170.9 993.4 174.1 989 177.3 982.5 177.2 974.1 179 971.9 177.7 968.6 180.6 964.1 179.9 960.5 182.3 958 181.1 965.3 174.6 969.7 173.2 962.1 172.2 960.8 169.7 965.9 167.8 963.4 164.5 964.4 160.5 971.5 161.1 972.3 157.5 969.2 153.8 969.1 153.7 963.4 152.6 962.3 151 964.1 148.3 962.6 146.6 960 149.5 959.9 143.6 957.7 140.6 959.6 134.4 963.4 129.6 967 130 972.6 129.5 Z", "lx": 973.9, "ly": 158.6, "lSize": 3.6, "cx": 973.9, "cy": 158.6, "area": 994.4}, {"id": "geo", "name": "Gürcistan", "flag": "🇬🇪", "regime": "dem_rep", "color": "#be123c", "treasury": 460, "oil": 8, "tax": 38, "trade": 34, "portFee": 16, "army": 42, "upkeep": 19, "infraCost": 16, "foreignCost": 5, "stability": 74, "ports": true, "strait": false, "population": 3.7, "religion": "christian", "capital": "Tiflis", "path": "M1215.7 227.9l5.1 1.3 2.1 2.6 3.6 1.5-1.2 0.8 3.3 3.5-0.6 0.7-2.9-0.3-4.2-1.9-1.1 1.1-7 1-5.6-3.2-5.5 0.3 0.3-2.7-2.1-4.3-3.4-2.4-3-0.7-2.2-1.9 0.4-0.8 4.6 1.1 7.7 1 7.6 3.1 1.2 1.2 2.9-1z", "lx": 1211.0, "ly": 231.4, "lSize": 3.6, "cx": 1211.0, "cy": 231.4, "area": 246.9}, {"id": "gh", "name": "Gana", "capital": "Akra", "flag": "🇬🇭", "color": "#64748b", "population": 23, "treasury": 462, "tax": 29, "trade": 25, "oil": 3, "portFee": 20, "army": 33, "upkeep": 7, "infraCost": 7, "foreignCost": 4, "stability": 72, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M986.5 431.1l-0.4 2 2.3 3.3 0 4.7 0.6 5 1.4 2.4-1.3 5.7 0.5 3.2 1.5 4.1 1.3 2.3-8.9 3.7-3.2 2.2-5.1 1.9-5-1.8 0.2-2.6-2.4-5.5 1.5-7.3 2.4-5.3-1.5-9.2-0.8-4.8 0.2-3.7 9.8-0.3 2.5 0.5 1.8-1 2.6 0.5z", "cx": 979.4, "cy": 450.9, "lx": 979.4, "ly": 450.9, "lSize": 3.6, "area": 725.4}, {"id": "gn", "name": "Gine", "capital": "Konakri", "flag": "🇬🇳", "color": "#d97706", "population": 9, "treasury": 357, "tax": 33, "trade": 28, "oil": 5, "portFee": 24, "army": 41, "upkeep": 9, "infraCost": 8, "foreignCost": 4, "stability": 76, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M921.5 421.9l0.3 2.4 0.9 0 1.5-0.9 0.9 0.2 1.6 1.7 2.4 0.5 1.5-1.4 1.9-0.9 1.3-0.9 1.1 0.2 1.3 1.4 0.6 1.8 2.3 2.7-1.1 1.6-0.3 2.1 1.2-0.6 0.7 0.7-0.3 1.9 1.7 1.9-1.1 0.5-0.5 2.2 1.3 2.6 1.4 5.2-2.1 0.7-0.5 0.9 0.4 1.3-0.4 2.8-0.9 0-1.6-0.2-1.1 2.6-1.6 0-1.1-1.4 0.4-2.6-2.4-3.9-1.4 0.7-1.3 0.2-1.5 0.3 0.1-2.3-0.9-1.7 0.2-1.9-1.2-2.7-1.6-2.3-4.5 0-1.3 1.2-1.6 0.2-1 1.4-0.6 1.7-3.1 2.9-2.4-3.8-2.2-2.5-1.4-0.9-1.4-1.3-0.6-2.8-0.8-1.4-1.7-1.1 2.6-3.1 1.7 0.1 1.5-1 1.2-0.1 0.9-0.8-0.4-2.1 0.6-0.7 0.1-2.2 2.7 0.1 4.1 1.5 1.2-0.1 0.4-0.7 3.1 0.5 0.8-0.4z", "cx": 923.9, "cy": 434.7, "lx": 923.9, "ly": 434.7, "lSize": 3.6, "area": 715.8}, {"id": "gm", "name": "The Gambia", "capital": "The Gambia", "flag": "🇬🇲", "color": "#22c55e", "population": 16, "treasury": 457, "tax": 28, "trade": 28, "oil": 6, "portFee": 27, "army": 34, "upkeep": 7, "infraCost": 7, "foreignCost": 4, "stability": 77, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M891.6 417.4l0.8-2.9 6.1-0.1 1.3-1.6 1.8-0.1 2.2 1.6 1.7 0 1.9-1 1.1 1.8-2.5 1.5-2.4-0.2-2.4-1.3-2.1 1.5-1 0-1.4 0.9-5.1-0.1z", "cx": 899.6, "cy": 415.3, "lx": 899.6, "ly": 415.3, "lSize": 3.6, "area": 42.4}, {"id": "gw", "name": "Gine-Bissau", "capital": "Bissau", "flag": "🇬🇼", "color": "#f97316", "population": 13, "treasury": 409, "tax": 28, "trade": 28, "oil": 1, "portFee": 15, "army": 26, "upkeep": 6, "infraCost": 7, "foreignCost": 4, "stability": 81, "regime": "Cumhuriyet", "religion": "mixed", "strait": false, "path": "M909.2 421l-0.1 2.2-0.6 0.7 0.4 2.1-0.9 0.8-1.2 0.1-1.5 1-1.7-0.1-2.6 3.1-2.9-2.6-2.4-0.5-1.3-1.8 0.1-1-1.7-1.3-0.4-1.4 3-1 1.9 0.2 1.5-0.8 10.4 0.3z", "cx": 901.2, "cy": 424.6, "lx": 901.2, "ly": 424.6, "lSize": 3.6, "area": 108.7}, {"id": "gq", "name": "Ekvator Ginesi", "capital": "Malabo", "flag": "🇬🇶", "color": "#0ea5e9", "population": 11, "treasury": 407, "tax": 26, "trade": 28, "oil": 0, "portFee": 13, "army": 24, "upkeep": 5, "infraCost": 6, "foreignCost": 4, "stability": 75, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1050.3 487.3l0 7.7-8.2 0-1.9 0.3-1.1-0.9 1.9-7.2 9.3 0.1z", "cx": 1045.1, "cy": 491.3, "lx": 1045.1, "ly": 491.3, "lSize": 3.6, "area": 80.2}, {"id": "grc", "name": "Yunanistan", "flag": "🇬🇷", "regime": "dem_rep", "color": "#0284c7", "treasury": 680, "oil": 12, "tax": 58, "trade": 52, "portFee": 48, "army": 95, "upkeep": 42, "infraCost": 26, "foreignCost": 10, "stability": 76, "ports": true, "strait": false, "population": 10.4, "religion": "christian", "capital": "Atina", "path": "M 1112.7 272.6 1115.8 274.8 1119.9 274.4 1123.9 274.8 1123.9 276 1126.7 275.2 1126.2 277.1 1118.6 277.6 1118.5 276.6 1111.9 275.3 1112.7 272.6 Z M 1121.9 239.9 1118.7 239.7 1116 239.1 1109.8 240.7 1113.8 244.3 1111.3 245.4 1108.4 245.4 1105.3 242.1 1104.4 243.5 1106 247.3 1108.9 250.3 1107 251.7 1110.2 254.6 1113 256.5 1113.4 260.1 1108.4 258.4 1110.2 261.7 1106.9 262.3 1109.4 268 1105.9 268.1 1101.3 265.3 1098.9 260.2 1097.6 255.9 1095.3 253 1092.3 249.3 1091.8 247.5 1094 244.4 1094.1 242.3 1095.8 241.4 1095.7 239.7 1099.1 239.2 1100.9 237.8 1103.7 237.9 1104.5 236.8 1105.5 236.6 1109.3 236.8 1113.3 235 1117.2 237.3 1121.8 236.7 1121.5 233.5 1124.2 235.2 1123.1 239.2 1121.9 239.9 Z", "lx": 1104.6, "ly": 249.4, "lSize": 3.6, "cx": 1104.6, "cy": 249.4, "area": 461.4}, {"id": "gl", "name": "Grönland", "capital": "Nuuk", "flag": "🇬🇱", "color": "#e11d48", "population": 36, "treasury": 800, "tax": 65, "trade": 54, "oil": 4, "portFee": 15, "army": 73, "upkeep": 16, "infraCost": 16, "foreignCost": 8, "stability": 59, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M896.3 1.4l19.9 3-6.7 1.4-13 0.2-18.5 0.4 1.4 0.7 12.3-0.5 9.7 1.4 7-1.2 2.4 1.4-4.5 2.4 9.2-1.6 17.1-1.5 10 0.8 1.7 1.7-14.8 2.9-2.2 1-11.4 0.8 8.1 0.2-4.9 3.2-3.6 2.9-1.2 5.2 3.7 3.2-5.9 0.1-6.5 1.6 6.3 2.6-0.1 4.2-4.2 0.5 4.1 4.3-8.7 0.4 4 2-1.6 1.8-5.7 0.8-5.5 0.1 4.2 3.4-0.5 2.4-7.3-2.2-2.4 1.4 5 1.3 4.6 3.2 0.6 4.3-7.4 1-2.7-2.1-4.2-3 0.5 3.6-5.4 2.8 10.7 0.2 5.5 0.3-11.9 4.7-12.2 4.3-12.7 1.8-4.6 0.1-4.9 2.1-7.5 5.8-10.2 3.9-3 0.3-6.1 1.3-6.6 1.4-4.8 3.4-1.4 4-3.4 3.8-8.6 4.6 0.3 4.5-3.6 4.8-4.1 5.7-6.5 0.4-5-4.8-9-0.1-3.2-3.2-0.8-5.6-4.8-7.2-0.7-3.7 1.5-5.1-3.7-5.1 3.3-4.1-1.9-2 7-6.4 7.2-2.1 2.6-2.2 2.8-4.2-5.5 1.9-2.6 0.8-4.1 0.7-4.2-1.7 1.5-3.7 3-2.8 3.8-0.1 7.6 1.5-5.3-3.4-2.7-1.8-4.4 0.7-2.6-1.3 7-4.8-1.3-2-1.1-3.5-1.4-5.4-3.6-1.9 1.4-2.1-8.1-2.9-7.7-0.4-10.1 0.2-9.5 0.4-3.1-1.6-3.8-3.1 11-1.5 7.6-0.2-14.6-1.3-6.5-1.9 2.2-1.8 15.7-2.2 15-2.2 2.8-1.6-8.1-1.6 4.6-1.7 14.7-2.9 5.4-0.4 0.2-1.8 9-1.1 11-0.6 10.4 0 2.8 1.2 10.6-2.2 7.1 1.5 4.6 0.3 6.2 1.3-6.7-2.1 1.6-1.7 12.7-2.2 11.6 0.2 5.1-1.4 11.9-0.3 26.3 0.4z", "cx": 825.4, "cy": 46.5, "lx": 825.4, "ly": 46.5, "lSize": 9.6, "area": 12719.2}, {"id": "gt", "name": "Guatemala", "capital": "Guatemala", "flag": "🇬🇹", "color": "#e11d48", "population": 16, "treasury": 367, "tax": 34, "trade": 29, "oil": 6, "portFee": 27, "army": 28, "upkeep": 6, "infraCost": 8, "foreignCost": 4, "stability": 59, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M488.1 387.5l-0.7 5.1-1.3 7.2 1.7 0 1.7 1.2 0.6-1 1.5 0.8-2.8 2.5-2.9 1.8-0.5 1.2 0.3 1.3-1.3 1.6-1.4 0.4 0.3 0.8-1.2 0.7-2 1.6-0.3 0.9-2.8-1.1-3.5-0.1-2.4-1.3-2.8-2.6 0.4-1.9 0.8-1.5-0.7-1.2 3.3-5.2 7.2 0 0.4-2.2-0.8-0.4-0.5-1.4-1.9-1.5-1.8-2.1 2.5-0.1 0.5-3.6 5.2 0 5.2 0.1z", "cx": 479.6, "cy": 401.0, "lx": 479.6, "ly": 401.0, "lSize": 3.6, "area": 332.2}, {"id": "gy", "name": "Guyana", "capital": "Georgetown", "flag": "🇬🇾", "color": "#22c55e", "population": 14, "treasury": 401, "tax": 35, "trade": 27, "oil": 4, "portFee": 21, "army": 27, "upkeep": 6, "infraCost": 9, "foreignCost": 4, "stability": 63, "regime": "Cumhuriyet", "religion": "mixed", "strait": false, "path": "M662.9 463.5l-1 5.8-3.5 1.6 0.3 1.5-1.1 3.4 2.4 4.6 1.8 0 0.7 3.6 3.3 5.6-1.3 0.3-3.2-0.6-1.8 1.7-2.6 1.1-1.8 0.3-0.6 1.3-2.8-0.3-3.5-3-0.3-3-1.4-3.3 1-5.4 1.6-2.3-1.2-3-2-0.9 0.8-2.9-1.2-1.4-3 0.2-3.7-4.8 1.6-1.8 0-3 3.5-1 1.4-1.2-1.8-2.4 0.5-2.3 4.7-3.8 3.6 2.4 3.3 4.1 0.1 3.4 2.1 0.1 3 3.1 2.1 2.3z", "cx": 652.5, "cy": 471.1, "lx": 652.5, "ly": 471.1, "lSize": 3.6, "area": 622.2}, {"id": "hn", "name": "Honduras", "capital": "Tegucigalpa", "flag": "🇭🇳", "color": "#f97316", "population": 19, "treasury": 325, "tax": 28, "trade": 24, "oil": 4, "portFee": 21, "army": 26, "upkeep": 6, "infraCost": 7, "foreignCost": 3, "stability": 81, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M519.6 405.5l-1.9-0.1-0.9 0.9-2 0.8-1.4 0-1.3 0.8-1.1-0.2-0.9-1-0.6 0.2-0.9 1.5-0.5-0.1-0.2 1.4-2.1 1.7-1.2 0.8-0.6 0.8-1.5-1.3-1.4 1.7-1.2 0-1.3 0.1-0.2 3.2-0.8 0-0.8 1.5-1.8 0.3-0.8-2-1.7-0.6 0.7-2.6-0.7-0.7-1.2-0.4-2.5 0.7-0.1-0.8-1.6-1.1-1.1-1.2-1.6-0.6 1.3-1.6-0.3-1.3 0.5-1.2 2.9-1.8 2.8-2.5 0.6 0.3 1.3-1.1 1.6-0.1 0.5 0.5 0.9-0.3 2.6 0.6 2.6-0.2 1.8-0.7 0.8-0.7 1.7 0.3 1.3 0.4 1.5-0.1 1.2-0.6 2.5 0.9 0.8 0.2 1.6 1.2 1.5 1.4 1.9 1 1.3 1.7z", "cx": 500.2, "cy": 406.7, "lx": 500.2, "ly": 406.7, "lSize": 3.6, "area": 344.3}, {"id": "hrv", "name": "Hırvatistan", "flag": "🇭🇷", "regime": "dem_rep", "color": "#0369a1", "treasury": 680, "oil": 10, "tax": 56, "trade": 48, "portFee": 22, "army": 48, "upkeep": 22, "infraCost": 22, "foreignCost": 7, "stability": 81, "ports": true, "strait": false, "population": 3.8, "religion": "christian", "capital": "Zagreb", "path": "M1081.5 207.6l1.5 2.5 1.7 1.8-1.7 2.4-2.4-1.4-3.5 0.1-4.5-1.1-2.3 0.1-1 1.4-2-1.5-0.8 2.6 2.7 3 1.3 1.9 2.5 2.4 2.1 1.4 2.1 2.7 4.8 2.4-0.5 1-5-2.3-3.2-2.3-4.8-1.9-4.7-4.6 1-0.5-2.5-2.7-0.3-2.1-3.3-1-1.4 2.7-1.6-2.1 0-2.2 0.1-0.1 3.6 0.2 0.8-1 1.8 1 2 0.1-0.1-1.7 1.7-0.7 0.3-2.5 3.9-1.7 1.6 0.8 4 2.7 4.3 1.2 1.8-1z", "lx": 1070.5, "ly": 213.3, "lSize": 3.6, "cx": 1070.5, "cy": 213.3, "area": 210.5}, {"id": "ht", "name": "Haiti", "capital": "Port-au-Prince", "flag": "🇭🇹", "color": "#2563eb", "population": 20, "treasury": 461, "tax": 32, "trade": 22, "oil": 0, "portFee": 13, "army": 34, "upkeep": 7, "infraCost": 8, "foreignCost": 3, "stability": 81, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M586.8 375.3l0.1 3.4-0.7 2.5-1.5 1.1 1.3 1.9-0.3 1.8-3.6-1.1-2.7 0.4-3.4-0.4-2.7 1.2-2.8-2 0.7-2.1 5.1 0.9 4.1 0.5 2.2-1.4-2.3-2.8 0.4-2.5-3.5-1 1.5-1.7 3.4 0.2 4.7 1.1z", "cx": 580.9, "cy": 380.5, "lx": 580.9, "ly": 380.5, "lSize": 3.6, "area": 87.9}, {"id": "hun", "name": "Macaristan", "flag": "🇭🇺", "regime": "dem_rep", "color": "#15803d", "treasury": 890, "oil": 10, "tax": 74, "trade": 66, "portFee": 0, "army": 62, "upkeep": 28, "infraCost": 26, "foreignCost": 9, "stability": 77, "ports": false, "strait": false, "population": 9.6, "religion": "christian", "capital": "Budapeşte", "path": "M1096.2 191.9l3 1.7 0.5 1.7-2.9 1.3-1.9 4.2-2.6 4.3-3.9 1.2-3.2-0.3-3.7 1.6-1.8 1-4.3-1.2-4-2.7-1.6-0.8-1.2-2.1-0.8-0.1 1.3-4-1.1-1.4 2.8 0 0.2-2.6 2.7 1.7 1.9 0.6 4.1-0.7 0.3-1.3 1.9-0.2 2.3-0.9 0.6 0.4 2.3-0.8 1-1.5 1.6-0.4 5.5 1.9 1-0.6z", "lx": 1083.4, "ly": 199.6, "lSize": 3.6, "cx": 1083.4, "cy": 199.6, "area": 345.3}, {"id": "indonesia", "name": "Endonezya", "capital": "Cakarta", "flag": "🇮🇩", "color": "#eab308", "population": 278, "treasury": 1250, "tax": 90, "trade": 95, "oil": 38, "portFee": 55, "army": 170, "upkeep": 36, "infraCost": 22, "foreignCost": 13, "stability": 73, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M 1667.5 567.6 1665.1 567.7 1658 563.2 1663.4 561.9 1666.2 563.9 1668 565.8 1667.5 567.6 Z M 1692.3 558.9 1692.8 560.2 1692.7 562.1 1688.6 566.9 1683.6 568.3 1683 567.6 1683.7 565.4 1686.5 561.5 1692.3 558.9 Z M 1652.7 553.8 1654.6 555.5 1658.2 555 1659.4 557.7 1652.7 559 1648.8 559.9 1645.7 559.8 1647.9 556.1 1651.1 556.1 1652.7 553.8 Z M 1681 553.8 1679.9 557.4 1671.3 559.2 1663.8 558.4 1664 556 1668.6 554.7 1672 556.6 1675.8 556.1 1681 553.8 Z M 1600.8 545.3 1611.6 546 1613 543.3 1623.3 546.4 1625.1 550.6 1633.5 551.8 1640.2 555.6 1633.6 558 1627.5 555.4 1622.4 555.6 1616.6 555.1 1611.4 554 1605 551.5 1600.9 550.9 1598.5 551.7 1588.3 549 1587.5 546.3 1582.4 545.8 1586.6 539.7 1593.4 540.1 1597.8 542.6 1600.2 543.1 1600.8 545.3 Z M 1748.7 541.7 1745.5 546.1 1745.3 541.3 1746.4 539 1747.7 536.8 1748.9 538.7 1748.7 541.7 Z M 1707.3 524 1705.1 526.2 1701.3 525 1700.3 522.2 1706 521.9 1707.3 524 Z M 1725.7 521.7 1727.5 526.6 1722.9 523.9 1718.2 523.4 1714.9 523.8 1711 523.6 1712.5 520.1 1719.5 519.8 1725.7 521.7 Z M 1785.5 518.5 1784.5 539.4 1782.9 560.4 1778.3 555.1 1772.7 553.8 1771.2 555.6 1764 555.8 1766.8 550.6 1770.5 548.8 1769.5 541.8 1767.2 536.5 1756.5 531 1751.9 530.5 1743.6 524.5 1741.8 527.7 1739.6 528.2 1738.5 525.9 1738.6 523.1 1734.4 519.9 1740.6 517.6 1744.6 517.7 1744.2 516 1735.9 516 1733.7 512.2 1728.7 511 1726.4 507.8 1734 506.3 1736.9 504.2 1746 506.8 1746.9 509.2 1748.2 519.6 1753.9 523.4 1758.9 516.6 1765.5 512.8 1770.5 512.8 1775.3 515 1779.4 517.3 1785.5 518.5 Z M 1696.4 492.7 1691.9 499.1 1687.6 500.3 1682.2 499.1 1672.7 499.4 1667.8 500.3 1667 505.2 1672 510.9 1675.1 508 1685.7 505.8 1685.2 508.7 1682.7 507.8 1680.2 511.6 1675.1 514.1 1680.2 522.3 1679.1 524.5 1683.9 531.9 1683.6 536.1 1680.5 538 1678.4 535.7 1681.4 530.5 1675.7 533 1674.4 531.2 1675.2 528.7 1671.3 524.9 1672 518.7 1668.1 520.6 1668.3 528.1 1668.1 537.3 1664.4 538.2 1662.1 536.4 1664 530.5 1663.4 524.3 1661 524.2 1659.4 519.8 1661.9 515.6 1662.8 510.5 1665.8 500.8 1666.9 498.2 1671.7 493.4 1676.2 495.3 1683.3 496.2 1689.8 495.9 1695.4 491.3 1696.4 492.7 Z M 1716 494.6 1715.7 500.2 1712.8 499.5 1711.9 503.4 1714.2 506.8 1712.6 507.6 1710.4 503.5 1708.7 495.3 1709.7 490.2 1711.5 487.9 1712 491.4 1715.4 491.9 1716 494.6 Z M 1608 488.9 1609 493.2 1612.9 496.9 1616.6 495.6 1620.2 496 1623.5 492.8 1626.2 492.2 1631.6 494 1636.2 492.6 1638.8 483.7 1640.9 481.5 1642.6 474.2 1649.1 474.2 1654.1 475.3 1651.1 481.1 1655.5 487.1 1654.6 490.1 1661 496 1654.3 496.8 1652.5 501.2 1652.7 507 1647.2 511.4 1646.8 517.8 1644.3 527.6 1643.6 525.3 1637 528.2 1634.9 524.3 1630.9 523.9 1628.1 521.8 1621.3 524.2 1619.4 521 1615.6 521.4 1611 520.7 1610.4 512.1 1607.6 510.3 1604.9 504.8 1604.1 499.2 1604.7 493.2 1608 488.9 Z M 1585.2 539.4 1579 539.5 1574.5 534.2 1567.4 528.9 1565.1 525 1561 519.8 1558.3 515 1554.1 506 1549.2 500.6 1547.5 495.1 1545.3 490.1 1540.1 486.1 1537 480.6 1532.6 477 1526.4 469.9 1525.8 466.6 1529.4 466.9 1538.3 468.1 1543.5 474.4 1548.1 478.8 1551.3 481.4 1556.8 488.3 1562.6 488.4 1567.4 492.8 1570.8 498.2 1575.1 501.2 1572.8 506.4 1576.1 508.6 1578.1 508.8 1579 513.3 1580.9 516.8 1585 517.4 1587.6 521.5 1585.9 529.5 1585.2 539.4 Z", "cx": 1632.7, "cy": 503.4, "lx": 1632.7, "ly": 503.4, "lSize": 6.2, "area": 5387.7}, {"id": "in", "name": "Hindistan", "capital": "Yeni Delhi", "flag": "🇮🇳", "color": "#6366f1", "population": 1428, "treasury": 2400, "tax": 190, "trade": 165, "oil": 25, "portFee": 70, "army": 360, "upkeep": 75, "infraCost": 48, "foreignCost": 23, "stability": 72, "regime": "Cumhuriyet", "religion": "hindu", "strait": false, "path": "M1427.6 308l-2.8 3-0.9 6 5.8 2.4 5.8 3.1 7.8 3.6 7.7 0.9 3.8 3.2 4.3 0.6 6.9 1.5 4.6-0.1 0.1-2.5-1.5-4.1-0.2-2.7 3.1-1.4 1.5 5.1 0.4 1.2 5.5 2.5 3.2-1 4.7 0.4 4.5-0.2-0.5-3.9-2.6-2.1 4.2-0.8 3.9-4.8 5.4-4 4.9 1.5 3.2-2.7 3.6 4-1.2 2.7 6.1 1 1 2.4-1.7 1.2 1.4 3.9-4.2-1.1-6.2 4.4 0.9 3.7-2 5.4 0.3 3.1-1.6 5.3-4.6-1.5 0.9 6.7-1 2.2 1 2.7-2.5 1.5-4.4-10.2-1.5 0-0.3 4.2-3.6-3.4 1.2-3.6 2.4-0.4 1.6-5.4-3.4-1.1-5.1 0.1-5.4-0.9-1.2-4.5-2.7-0.3-4.9-2.8-1.2 4.4 4.6 3.4-3 2.4-0.9 2.3 3.7 1.7-0.3 3.9 2.6 4.8 1.6 5.3-0.5 2.4-3.8-0.1-6.6 1.3 0.9 4.8-2.4 3.8-7.5 4.4-5.3 7.5-3.8 4.1-5 4.2 0.3 2.9-2.6 1.6-4.8 2.3-2.6 0.3-1.2 4.9 1.9 8.4 0.7 5.3-1.9 6.1 0.7 10.9-2.9 0.3-2.3 4.9 1.9 2.2-5.1 1.8-1.7 4.3-2.2 1.9-5.6-6-3.1-9-2.5-6.5-2.2-3-3.4-6.2-2-8-1.4-4-5.9-8.8-3.5-12.5-2.6-8.2-0.8-7.8-1.7-6-7.7 3.9-4-0.8-8.1-7.8 2.4-2.3-1.9-2.5-7.1-5.5 3.2-4.3 12.1 0-1.8-5.5-3.5-3.2-1.4-5-4-2.8 4.9-6.8 6.5 0.5 4.5-6.7 2.2-6.5 3.9-6.5-1-4.6 3.8-3.7-5.1-3.1-2.9-4.4-3.3-5.6 2-2.8 8.5 1.6 5.7-1 3.8-5.4 7.7 7.6 0.8 5.2 3 3.3 0.6 3.3-4.1-0.9 3.2 7.1 6.2 4 8.6 4.5z", "cx": 1426.6, "cy": 355.0, "lx": 1426.6, "ly": 355.0, "lSize": 8.4, "area": 9875.2}, {"id": "irl", "name": "İrlanda", "flag": "🇮🇪", "regime": "dem_rep", "color": "#059669", "treasury": 1840, "oil": 6, "tax": 118, "trade": 132, "portFee": 32, "army": 28, "upkeep": 14, "infraCost": 34, "foreignCost": 11, "stability": 90, "ports": true, "strait": false, "population": 5.2, "religion": "christian", "capital": "Dublin", "path": "M956.7 158.2l0.7 4.4-3.9 5.5-8.8 3.6-6.8-0.9 4.3-6.4-2.1-6.2 6.7-4.8 3.7-2.8 0.9 3.2-1.2 3.3 3-0.1 3.5 1.2z", "lx": 947.9, "ly": 162.5, "lSize": 3.6, "cx": 947.9, "cy": 162.5, "area": 230.8}, {"id": "irn", "name": "İran", "flag": "🇮🇷", "regime": "theocracy", "color": "#059669", "treasury": 1120, "oil": 135, "tax": 95, "trade": 52, "portFee": 60, "army": 195, "upkeep": 90, "infraCost": 40, "foreignCost": 20, "stability": 66, "ports": true, "strait": true, "population": 89.0, "religion": "shia", "capital": "Tahran", "path": "M1229 253.2l1.8-0.2 5.3-4.7 1.9-0.5 1.9 1.9-1.2 3.1 3.9 3.4 1.3-0.4 2.5 4.8 5.3 1.3 4.3 3.2 7.7 1.1 8-1.7 0.2-1.5 4.4-1.2 3-3.7 3.6 0.2 2-1.2 3.9 0.6 6.6 3.3 4.3 0.7 7.3 5.6 4 0.3 1.7 5.3-0.6 8-0.5 4.7 2.5 1-1.6 3.5 2.7 5.1 1.2 4.1 4.3 1.1 1.1 4.1-3.9 5.8 3.2 3.4 2.8 3.9 5.7 2.8 1 5.6 2.7 1.1 0.9 2.9-7.5 3.4-1.1 7.4-10.6-1.9-6.2-1.5-6.3-0.8-3.3-7.9-2.8-1.1-4.1 1.1-5.1 3.1-7-2.1-6.1-5-5.5-1.8-4.4-6.1-5.2-8.5-2.8 1-3.7-2.1-1.7 2.5-3.5-3.4-0.5-3.4-1.7 0 0.2-4.7-3.5-4.8-7.1-3.6-4.6-6.1 0.5-5 2.3-2.2-0.9-3.7-3.8-2-4.7-7.6-3.8-5.1 0.7-2-2.9-7.3 3.3-1.9 1.2 2.5 3.2 2.9 3.8 0.9z", "lx": 1279.4, "ly": 293.3, "lSize": 6.2, "stName": "Hürmüz Boğazı", "cx": 1279.4, "cy": 293.3, "area": 5378.4}, {"id": "irq", "name": "Irak", "flag": "🇮🇶", "regime": "dem_rep", "color": "#475569", "treasury": 690, "oil": 110, "tax": 75, "trade": 42, "portFee": 22, "army": 125, "upkeep": 58, "infraCost": 30, "foreignCost": 10, "stability": 58, "ports": true, "strait": false, "population": 45.5, "religion": "shia", "capital": "Bağdat", "path": "M1223.5 263.2l4.7 7.6 3.8 2 0.9 3.7-2.3 2.2-0.5 5 4.6 6.1 7.1 3.6 3.5 4.8-0.2 4.7 1.7 0 0.5 3.4 3.5 3.4-3.3-0.3-3.7-0.6-3.3 6.2-10.2-0.5-16.8-12.9-8.6-4.5-6.8-1.8-3.1-7.8 11-6.7 1-7.7-1.2-4.7 2.7-1.6 2.1-4 2.1-1 6.3 0.9 2.1 1.6 2.4-1.1z", "lx": 1222.0, "ly": 289.8, "lSize": 3.6, "cx": 1222.0, "cy": 289.8, "area": 1460.7}, {"id": "isl", "name": "İzlanda", "flag": "🇮🇸", "regime": "dem_rep", "color": "#0891b2", "treasury": 860, "oil": 2, "tax": 54, "trade": 48, "portFee": 22, "army": 10, "upkeep": 5, "infraCost": 18, "foreignCost": 5, "stability": 95, "ports": true, "strait": false, "population": 0.4, "religion": "christian", "capital": "Reykjavik", "path": "M924.8 84.5l-1.4 3.6 4.4 3.8-6.1 4.3-13.1 3.9-3.9 1.1-5.6-0.9-11.9-1.8 4.8-2.5-9-2.7 7.9-1.1 0.1-1.7-8.8-1.3 3.6-3.7 6.6-0.8 6 3.8 7-3 5.1 1.5 7.3-2.9 7 0.4z", "lx": 905.6, "ly": 92.3, "lSize": 3.6, "cx": 905.6, "cy": 92.3, "area": 498.5}, {"id": "isr", "name": "İsrail", "flag": "🇮🇱", "regime": "dem_rep", "color": "#2563eb", "treasury": 1450, "oil": 10, "tax": 105, "trade": 88, "portFee": 32, "army": 142, "upkeep": 70, "infraCost": 45, "foreignCost": 15, "stability": 78, "ports": true, "strait": false, "population": 9.8, "religion": "jewish", "capital": "Kudüs", "path": "M1179.1 288.2l0.4 2.6-0.6 1 0.1 0-0.7 2-2.1-0.8-0.7 4.2 1.5 0.7-1.3 0.9-0.1 1.7 2.5-0.8 0.4 2.5-1.8 10.2-0.7-1.6-3.9-9.4 1.4-2.1-0.4-0.4 1.1-3 0.6-4.8 0.6-1.7 0.1 0 1.8 0 0.4-1.1 1.4-0.1z", "lx": 1175.9, "ly": 299.8, "lSize": 3.6, "cx": 1175.9, "cy": 299.8, "area": 76.2}, {"id": "ita", "name": "İtalya", "flag": "🇮🇹", "regime": "dem_rep", "color": "#059669", "treasury": 1850, "oil": 15, "tax": 130, "trade": 110, "portFee": 52, "army": 135, "upkeep": 62, "infraCost": 48, "foreignCost": 15, "stability": 81, "ports": true, "strait": false, "population": 58.9, "religion": "christian", "capital": "Roma", "path": "M 1068.2 256.4 1066.5 261.5 1067.4 263.4 1066.5 266.7 1062.3 264.3 1059.6 263.6 1052.1 260.4 1052.6 257.1 1058.8 257.7 1064.2 257 1068.2 256.4 Z M 1034.2 237.4 1037.5 241.9 1037.1 250.4 1034.7 250 1032.6 252.1 1030.6 250.4 1030.1 242.7 1028.8 239.1 1031.7 239.4 1034.2 237.4 Z M 1055.9 203.9 1055.5 207 1056.9 209.7 1052.8 208.7 1048.9 211 1049.3 214.1 1048.8 215.9 1050.7 219.1 1055.7 222.3 1058.6 227.6 1064.7 232.7 1068.7 232.6 1070.1 234 1068.7 235.3 1073.5 237.6 1077.5 239.5 1082.2 242.9 1082.8 244 1082 246.3 1078.9 243.3 1074.3 242.3 1072.4 246.4 1076.3 248.8 1075.9 252.1 1073.8 252.5 1071.3 258 1069.1 258.5 1069 256.5 1069.9 253.1 1071 251.7 1068.7 248 1066.9 244.8 1064.7 244 1062.9 241.3 1059.5 240.1 1057.1 237.5 1053.3 237.1 1049 234.3 1044.1 230.1 1040.4 226.5 1038.5 220.2 1035.9 219.5 1031.7 217.4 1029.4 218.2 1026.5 221.2 1024.4 221.6 1024.9 218.9 1022.1 218.1 1020.6 213.2 1022.3 211.3 1020.8 208.9 1020.9 207.1 1023.1 208.5 1025.6 208.2 1028.3 206 1029.2 207 1031.6 206.8 1032.6 204.3 1036.4 205.1 1038.5 204 1038.8 201.5 1041.9 202.4 1042.4 201.2 1047.3 200.1 1048.6 202.2 1055.9 203.9 Z", "lx": 1049.3, "ly": 223.3, "lSize": 3.6, "cx": 1049.3, "cy": 223.3, "area": 1131.8}, {"id": "jm", "name": "Jamaika", "capital": "Kingston", "flag": "🇯🇲", "color": "#0891b2", "population": 15, "treasury": 426, "tax": 33, "trade": 29, "oil": 1, "portFee": 14, "army": 27, "upkeep": 6, "infraCost": 8, "foreignCost": 4, "stability": 78, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M556.5 387.1l-1.8 1.1-3-1.1-2.9-2.3 0.8-1.5 2.4-0.4 1.3 0.2 3.7 0.6 2.7 1.5 0.8 1.8-4 0.1z", "cx": 554.4, "cy": 385.4, "lx": 554.4, "ly": 385.4, "lSize": 3.6, "area": 38.1}, {"id": "jor", "name": "Ürdün", "flag": "🇯🇴", "regime": "monarchy", "color": "#9a3412", "treasury": 410, "oil": 8, "tax": 42, "trade": 25, "portFee": 10, "army": 55, "upkeep": 25, "infraCost": 18, "foreignCost": 5, "stability": 74, "ports": false, "strait": false, "population": 11.3, "religion": "sunni", "capital": "Amman", "path": "M1198.1 295.3l-0.9 1-10.4 3.2 6 6.5-1.6 1-0.7 2.2-4.1 0.9-1.1 2.3-2.1 2-6.2-1.1-0.3-0.9 1.8-10.2-0.4-2.5 0.6-1.9-0.4-4 0.7-2 6.3 2.6 9.7-6.9 3.1 7.8z", "lx": 1185.7, "ly": 301.3, "lSize": 3.6, "cx": 1185.7, "cy": 301.3, "area": 293.0}, {"id": "japan", "name": "Japonya", "capital": "Tokyo", "flag": "🇯🇵", "color": "#ec4899", "population": 123, "treasury": 2800, "tax": 210, "trade": 195, "oil": 4, "portFee": 80, "army": 160, "upkeep": 40, "infraCost": 52, "foreignCost": 27, "stability": 84, "regime": "Cumhuriyet", "religion": "buddhist", "strait": false, "path": "M 1708.5 282.6 1710.1 284.8 1708.8 288.7 1705.7 286.6 1703.6 288.1 1703.7 291.8 1699.4 290 1698.2 287 1699.5 283.1 1702.9 283.9 1703.9 281.2 1708.5 282.6 Z M 1733.1 263.4 1733.7 268.5 1736.2 271.7 1735.6 276.2 1730.2 279.2 1721 279.6 1716.6 287 1711.9 284.5 1709.5 279.7 1700.9 281.1 1695.8 284.1 1689.6 284.3 1697 289 1697.8 299.9 1695.3 302.6 1691.7 300.1 1690.8 294.3 1686.7 292.5 1682.7 288.1 1687 286.1 1688.1 282 1692 278.7 1694 274.3 1703.7 272.4 1710 273.7 1710 262.3 1715.1 265.4 1719.6 259 1721.3 256.5 1720.3 248.7 1715.2 241.5 1715 237.5 1719.8 236.3 1728 245.2 1730.8 250.3 1729.5 256.8 1733.1 263.4 Z M 1721.2 218.6 1725.7 219.9 1727.5 217.3 1733.5 224.4 1727.1 226.1 1726.7 232.4 1715.8 228.1 1717.4 235 1711.7 235.1 1707 228.8 1706.4 223.9 1711.6 223.6 1707.2 214.8 1705.4 209.9 1715.9 216.5 1721.2 218.6 Z", "cx": 1714.4, "cy": 270.7, "lx": 1714.4, "ly": 270.7, "lSize": 3.6, "area": 1396.8}, {"id": "kz", "name": "Kazakistan", "capital": "Astana", "flag": "🇰🇿", "color": "#e11d48", "population": 20, "treasury": 920, "tax": 50, "trade": 46, "oil": 95, "portFee": 10, "army": 85, "upkeep": 18, "infraCost": 12, "foreignCost": 6, "stability": 74, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M1338.3 160.5l4.4-0.3 9.2-5.8-0.8 2 8.4 4.7 18.3 15.6 1.1-3.2 8.4 3.5 6.2-1.6 3.3 1.1 4.1 3.6 4 1.2 3.3 2.7 6-0.9 4.4 3.8-1.9 4.2-3.8 0.6 2.5 6.2-1.6 2.9-10.8-2.1 1 11.3-2 1.4-9.1 2.5 8.8 11-2.9 1.6 1.7 3.7-3.5-1-3.4-2.3-7.9-0.6-8.6-0.2-1.6 0.7-8.2-2.7-2.5 1.4 0.5 3.7-9.2-2.2-3.1 0.9-0.3 2.8-2.6 1.2-5.4 4.4-0.9 4.6-2 0-2.3-3-6.7-0.2-2.5-5.2-2.6-0.1-1.5-6.4-7.6-4.6-8.6 0.5-5.7 0.9-6.6-5.7-4.8-2.4-9.2-4.5-1.1-0.5-12 3.7 6.2 23.4-2.6 0.3-4.8-5-3.9-1.8-5.6 1.3-1.8 2.2-0.6-1.6 0.6-2.6-1.5-2.2-6.5-2.2-3.7-5.7-3.2-1.6-0.6-2.1 5.1 0.6-1-4.6 4.1-1 4.7 0.9-0.7-6.1-1.9-3.9-5 0.3-4.7-1.5-5.1 2.7-4.4 1.4-2.8-1.1-0.2-3.2-4.3-4.2-3.6 0.2-5.3-4.2 1.7-4.8-1.8-1.2 2.2-6.9 6 3.6-0.6-4.5 8.1-6.7 7.6-0.2 12 4.3 6.6 2.5 4.4-2.6 7.7-0.1 7.3 3.2 0.8-1.9 7 0.3 0.2-2.9-9.4-4.3 3.5-3-1.5-1.6 4-1.6-5.1-4.2 1.4-2.1 17-2.1 1.7-1.5 10.9-2.3 3.1-2.5 9.1 1.3 4.4 6.3 4.3-1.5 7.1 2.1 1.1 3.3z", "cx": 1321.3, "cy": 194.0, "lx": 1321.3, "ly": 194.0, "lSize": 8.6, "area": 10274.9}, {"id": "ke", "name": "Kenya", "capital": "Nairobi", "flag": "🇰🇪", "color": "#eab308", "population": 16, "treasury": 451, "tax": 36, "trade": 29, "oil": 4, "portFee": 22, "army": 45, "upkeep": 10, "infraCost": 9, "foreignCost": 4, "stability": 78, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1223.5 476.7l-4.9 7.2 0.2 23.4 3.3 5.3-4 2.6-1.4 2.7-2.2 0.4-0.8 4.6-1.9 2.6-1.1 4.2-2.3 2.1-8.1-6.4-0.3-3.7-20.5-13.1 0.4-4.7-1.4-2.5 0-0.3 1.6-2.6 2.8-4.2 2.1-4.7-2.6-7.4-0.7-3.2-2.7-4.5 3.4-3.8 3.8-4.2 2.9 1.1 0.1 3.6 1.9 2.1 4 0 7.2 5.4 1.8 0.1 1.3-0.2 1.3 0.7 3.8 0.6 1.6-2.7 5.2-2.7 2.3 2.2 3.9 0z", "cx": 1200.6, "cy": 498.0, "lx": 1200.6, "ly": 498.0, "lSize": 3.6, "area": 1739.6}, {"id": "kg", "name": "Kırgızistan", "capital": "Bişkek", "flag": "🇰🇬", "color": "#0ea5e9", "population": 10, "treasury": 357, "tax": 34, "trade": 31, "oil": 5, "portFee": 25, "army": 33, "upkeep": 7, "infraCost": 8, "foreignCost": 4, "stability": 61, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M1400.5 230.2l-0.2 1.4-6.9 3.4-1 2.6-6.4 0.7-0.6 4.1-5.8-0.9-3.2 1.3-4.1 3 1.2 1.5-1.1 1.4-9.6 1-7.1-2.1-5.5 0.5-0.6-3.6 6 1 1.4-1.9 4.1 0.6 5.3-4.6-7.2-3.4-3.2 1.6-4.6-2.4 3-4.1-1.7-0.6 0.3-2.8 3.1-0.9 9.2 2.2-0.5-3.7 2.5-1.4 8.2 2.7 1.6-0.7 8.6 0.2 7.9 0.6 3.4 2.3 3.5 1z", "cx": 1373.1, "cy": 235.5, "lx": 1373.1, "ly": 235.5, "lSize": 3.6, "area": 696.1}, {"id": "kh", "name": "Kamboçya", "capital": "Phnom Penh", "flag": "🇰🇭", "color": "#ec4899", "population": 16, "treasury": 337, "tax": 37, "trade": 21, "oil": 2, "portFee": 17, "army": 28, "upkeep": 6, "infraCost": 9, "foreignCost": 3, "stability": 77, "regime": "Cumhuriyet", "religion": "buddhist", "strait": false, "path": "M1589.8 410.6l1.8 4.3 0.1 7.7-9 5 2.8 3.8-5.9 0.5-4.6 2.6-4.8-0.9-2.6-3.4-3.5-6.6-2.1-7.8 3.1-5.3 7.1-1.2 5.3 0.9 5 2.5 2-4.4 5.3 2.3z", "cx": 1576.7, "cy": 420.4, "lx": 1576.7, "ly": 420.4, "lSize": 3.6, "area": 548.8}, {"id": "kr", "name": "Güney Kore", "capital": "Seul", "flag": "🇰🇷", "color": "#059669", "population": 52, "treasury": 1900, "tax": 145, "trade": 160, "oil": 2, "portFee": 65, "army": 190, "upkeep": 44, "infraCost": 36, "foreignCost": 22, "stability": 81, "regime": "Cumhuriyet", "religion": "mixed", "strait": false, "path": "M1652.9 259.5l0-0.6 2.5 0.2 0.6-2.8 3.6-0.4 2-0.4 0-1.5 8.3 7.5 3.3 4.2 3.4 7.4-0.5 3.5-4.3 1.2-3.1 2.7-4.6 0.5-2.1-3.5-1.1-4.8-5.3-6.6 3.4-1.1-6.1-5.5z", "cx": 1665.5, "cy": 268.0, "lx": 1665.5, "ly": 268.0, "lSize": 3.6, "area": 339.3}, {"id": "kwt", "name": "Kuveyt", "flag": "🇰🇼", "regime": "monarchy", "color": "#0d9488", "treasury": 1180, "oil": 95, "tax": 65, "trade": 72, "portFee": 25, "army": 45, "upkeep": 22, "infraCost": 28, "foreignCost": 8, "stability": 86, "ports": true, "strait": false, "population": 4.4, "religion": "sunni", "capital": "Kuveyt", "path": "M1247.5 309.4l1.5 2.8-0.3 1.5 2.4 4.8-3.9 0.2-1.7-3.1-5-0.6 3.3-6.2 3.7 0.6z", "lx": 1246.0, "ly": 313.7, "lSize": 3.6, "cx": 1246.0, "cy": 313.7, "area": 54.3}, {"id": "la", "name": "Lao PDR", "capital": "Lao PDR", "flag": "🇱🇦", "color": "#22c55e", "population": 21, "treasury": 443, "tax": 36, "trade": 29, "oil": 4, "portFee": 21, "army": 31, "upkeep": 7, "infraCost": 9, "foreignCost": 4, "stability": 63, "regime": "Cumhuriyet", "religion": "buddhist", "strait": false, "path": "M1589.8 410.6l-5.3-2.3-2 4.4-5-2.5 1.5-2.9-0.4-5.4-5.3-5.6-1.3-6.4-5-5.2-4.3-0.4-0.8 2.2-3.2 0.2-1.9-1.1-5.3 3.8-1-5.8 0.4-6.7-3.8-0.3-0.9-3.9-2.7-2 0.8-2.3 4.1-4.2 0.8 1.5 3 0.2-2-7.4 2.7-0.9 4 5.1 3.5 5.8 6.8 0 3 5.6-3.3 1.7-1.2 2.3 7.3 3.9 5.7 7.6 4.4 5.6 4.9 4.5 2 4.5-0.2 6.4z", "cx": 1565.7, "cy": 383.5, "lx": 1565.7, "ly": 383.5, "lSize": 3.6, "area": 703.6}, {"id": "lbn", "name": "Lübnan", "flag": "🇱🇧", "regime": "dem_rep", "color": "#be123c", "treasury": 280, "oil": 5, "tax": 28, "trade": 22, "portFee": 12, "army": 25, "upkeep": 12, "infraCost": 12, "foreignCost": 4, "stability": 50, "ports": true, "strait": false, "population": 5.5, "religion": "mixed", "capital": "Beyrut", "path": "M1179.1 288.2l-1.4 0.1-0.4 1.1-1.8 0 1.3-5.3 2.2-4.5 0-0.2 2.5 0.3 1.2 2.5-2.7 2.5-0.9 3.5z", "lx": 1178.9, "ly": 284.1, "lSize": 3.6, "cx": 1178.9, "cy": 284.1, "area": 34.3}, {"id": "lr", "name": "Liberya", "capital": "Monrovia", "flag": "🇱🇷", "color": "#2563eb", "population": 20, "treasury": 341, "tax": 32, "trade": 26, "oil": 3, "portFee": 19, "army": 30, "upkeep": 7, "infraCost": 8, "foreignCost": 4, "stability": 81, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M938.6 452.5l-0.2 1.8 0.5 3.1-1.2 2.9 1.6 1.8 1.8 0.4 2.4 2.7 0.2 2.5-0.6 0.8-0.4 5.3-1.5 0.1-5.8-3.1-5.2-4.9-4.8-3.5-3.8-4.1 1.4-2.1 0.3-1.9 2.6-3.4 2.6-3 1.3-0.2 1.4-0.7 2.4 3.9-0.4 2.6 1.1 1.4 1.6 0 1.1-2.6 1.6 0.2z", "cx": 933.1, "cy": 460.5, "lx": 933.1, "ly": 460.5, "lSize": 3.6, "area": 292.0}, {"id": "ly", "name": "Libya", "capital": "Trablus", "flag": "🇱🇾", "color": "#eab308", "population": 26, "treasury": 652, "tax": 53, "trade": 39, "oil": 19, "portFee": 28, "army": 60, "upkeep": 13, "infraCost": 13, "foreignCost": 5, "stability": 64, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M1122.6 299.1l-1.7 3.1 1 2.8-1.1 3.9 2 5.2 1.3 22.8 1 23.7 0.5 12.8-6.4 0 0 2.7-22.6-12.3-22.5-12.3-5.5 3.5-3.8 2.4-3.2-3.5-8.8-2.8-2.5-4-4.5-3-2.5 1.2-2.1-3.6-0.2-2.7-3.4-4.7 2.2-2.7-0.6-4 0.6-3.5-0.4-3 0.8-5.2-0.4-3-1.9-5.7 2.6-1.4 0.4-2.8-0.6-2.6 3.6-2.5 1.6-2.1 2.6-1.8 0.1-4.9 6.4 2.2 2.3-0.6 4.5 1.1 7.3 2.9 2.8 5.7 4.9 1.2 7.8 2.7 6 3.2 2.5-1.7 2.5-2.9-1.6-4.9 1.5-3.2 3.7-3 3.7-0.8 7.4 1.3 2 2.8 2 0.1 1.8 1.1 5.4 0.7 1.5 2.1z", "cx": 1085.1, "cy": 328.6, "lx": 1085.1, "ly": 328.6, "lSize": 6.2, "area": 5241.8}, {"id": "lk", "name": "Sri Lanka", "capital": "Kolombo", "flag": "🇱🇰", "color": "#a855f7", "population": 21, "treasury": 387, "tax": 30, "trade": 26, "oil": 7, "portFee": 29, "army": 36, "upkeep": 8, "infraCost": 8, "foreignCost": 4, "stability": 83, "regime": "Cumhuriyet", "religion": "buddhist", "strait": false, "path": "M1445.9 462l-4.8 1.5-2.9-5.1-1.4-9.2 2-10.4 4.1 3.5 2.8 4.5 3.1 6.7-0.6 6.7-2.3 1.8z", "cx": 1442.4, "cy": 452.4, "lx": 1442.4, "ly": 452.4, "lSize": 3.6, "area": 193.5}, {"id": "ls", "name": "Lesotho", "capital": "Maseru", "flag": "🇱🇸", "color": "#64748b", "population": 12, "treasury": 423, "tax": 30, "trade": 21, "oil": 7, "portFee": 29, "army": 32, "upkeep": 7, "infraCost": 8, "foreignCost": 3, "stability": 79, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1139.1 697.9l-2 0.7-3.7-5 3.2-4 3.1-2.5 2.7-1.4 2.2 2 1.7 2-1.9 3.1-1.1 2.1-3.1 1-1.1 2z", "cx": 1139.9, "cy": 692.0, "lx": 1139.9, "ly": 692.0, "lSize": 3.6, "area": 89.2}, {"id": "ltu", "name": "Litvanya", "flag": "🇱🇹", "regime": "dem_rep", "color": "#ca8a04", "treasury": 660, "oil": 4, "tax": 50, "trade": 46, "portFee": 18, "army": 32, "upkeep": 15, "infraCost": 18, "foreignCost": 5, "stability": 85, "ports": true, "strait": false, "population": 2.8, "religion": "christian", "capital": "Vilnius", "path": "M1111.1 147.6l1 2.7-3.6 2-0.5 3.4-4.8 2.3-4.7 0-1.4-1.9-2.5-0.7-0.6-1.5 0.2-1.7-2.2-0.9-5.1-1.1-1.7-5.1 5.1-1.8 7.9 0.4 4.5-0.6 0.9 1.2 2.5 0.4 5 2.9z", "lx": 1099.2, "ly": 149.7, "lSize": 3.6, "cx": 1099.2, "cy": 149.7, "area": 257.6}, {"id": "lux", "name": "Lüksemburg", "flag": "🇱🇺", "regime": "monarchy", "color": "#0ea5e9", "treasury": 1320, "oil": 2, "tax": 72, "trade": 86, "portFee": 0, "army": 12, "upkeep": 6, "infraCost": 20, "foreignCost": 7, "stability": 94, "ports": false, "strait": false, "population": 0.7, "religion": "christian", "capital": "Lüksemburg", "path": "M1016.9 185.4l-1.4 0.1-1.1-0.5 0.4-3.5 1.3-0.2 1 1.4-0.2 2.7z", "lx": 1015.8, "ly": 183.5, "lSize": 3.6, "cx": 1015.8, "cy": 183.5, "area": 9.1}, {"id": "lva", "name": "Letonya", "flag": "🇱🇻", "regime": "dem_rep", "color": "#991b1b", "treasury": 540, "oil": 4, "tax": 42, "trade": 40, "portFee": 16, "army": 26, "upkeep": 12, "infraCost": 16, "foreignCost": 5, "stability": 84, "ports": true, "strait": false, "population": 1.9, "religion": "christian", "capital": "Riga", "path": "M1112.8 136.5l2.5 1.3 1 2.9 2.1 3.6-4.6 2.3-2.7 1-5-2.9-2.5-0.4-0.9-1.2-4.5 0.6-7.9-0.4-5.1 1.8-0.5-4.5 1.7-3.8 4.1-2 4.4 4.5 3.7-0.2 0.1-4.6 3.8-1 2.1 0.7 4.4 2.2 3.8 0.1z", "lx": 1102.1, "ly": 140.5, "lSize": 3.6, "cx": 1102.1, "cy": 140.5, "area": 263.6}, {"id": "ma", "name": "Fas", "capital": "Rabat", "flag": "🇲🇦", "color": "#10b981", "population": 38, "treasury": 740, "tax": 54, "trade": 52, "oil": 4, "portFee": 36, "army": 85, "upkeep": 19, "infraCost": 14, "foreignCost": 7, "stability": 73, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M974.8 276l1.9 4.1 0.3 3.9 1.9 6.8 1.4 1.4-1 2.5-7.1 1.1-2.5 2.3-3.1 0.6-0.3 4.8-6.4 2.5-2.1 3.2-4.5 1.7-5.4 1-8.9 4.8-0.1 7.6-0.9 0 0.1 3.4-3.4 0.2-1.8 1.5-2.5 0-2-0.9-4.6 0.7-1.9 5-1.8 0.5-2.7 8.1-7.9 6.9-2 8.9-2.4 2.9-0.7 2.3-12.5 0.5-0.1 0 0.3-3 2.2-1.7 1.9-3.4-0.3-2.2 2-4.5 3.2-4.1 1.9-1 1.6-3.7 0.2-3.5 2.1-3.9 3.8-2.4 3.6-6.5 0.1-0.1 2.9-2.5 5.1-0.7 4.4-4.4 2.8-1.7 4.7-5.4-1.2-7.9 2.2-5.6 0.9-3.4 3.6-4.3 5.4-2.9 4.1-2.7 3.7-6.6 1.8-4 3.9 0.1 3.1 2.7 5.1-0.4 5.5 1.4 2.4 0z", "cx": 940.1, "cy": 310.3, "lx": 940.1, "ly": 310.3, "lSize": 3.7, "area": 1934.4}, {"id": "mda", "name": "Moldova", "flag": "🇲🇩", "regime": "dem_rep", "color": "#a16207", "treasury": 290, "oil": 2, "tax": 24, "trade": 20, "portFee": 0, "army": 24, "upkeep": 10, "infraCost": 10, "foreignCost": 3, "stability": 70, "ports": false, "strait": false, "population": 2.5, "religion": "christian", "capital": "Kişinev", "path": "M1129.4 210.3l-1.3-2.9 0.2-2.7-0.6-2.7-3.4-3.8-2-2.6-1.8-1.8-1.6-0.7 1.1-0.9 3.2-0.6 4 1.9 2 0.3 2.6 1.7-0.1 2.1 2 1 1.1 2.6 2 1.6-0.2 1 1 0.6-1.3 0.5-3-0.2-0.6-0.9-1 0.5 0.6 1.1-1.1 2.1-0.6 2.1-1.2 0.7z", "lx": 1128.8, "ly": 199.5, "lSize": 3.6, "cx": 1128.8, "cy": 199.5, "area": 121.3}, {"id": "mg", "name": "Madagaskar", "capital": "Antananarivo", "flag": "🇲🇬", "color": "#7c3aed", "population": 25, "treasury": 509, "tax": 42, "trade": 29, "oil": 4, "portFee": 22, "army": 39, "upkeep": 9, "infraCost": 10, "foreignCost": 4, "stability": 84, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1267.9 588.9l0.4 7.7 1.3 3-0.7 3.1-1.2 1.8-1.6-3.7-1.2 1.9 0.8 4.7-0.7 2.8-1.7 1.4-0.7 5.5-2.7 7.5-3.4 8.8-4.3 12.2-2.9 8.9-3.1 7.5-4.6 1.5-5.1 2.7-3-1.6-4.2-2.3-1.2-3.4 0-5.7-1.5-5.1-0.2-4.7 1.3-4.6 2.6-1.1 0.2-2.1 2.9-4.9 0.8-4.1-1.1-3-0.8-4.1-0.1-5.9 2.2-3.6 1-4.1 2.8-0.2 3.2-1.3 2.2-1.2 2.4-0.1 3.4-3.6 4.9-4 1.8-3.2-0.6-2.8 2.4 0.8 3.3-4.4 0.3-3.9 2-2.9 1.8 2.8 1.4 2.7 1.2 4.3z", "cx": 1246.7, "cy": 626.0, "lx": 1246.7, "ly": 626.0, "lSize": 3.6, "area": 1817.9}, {"id": "mx", "name": "Meksika", "capital": "Mexico City", "flag": "🇲🇽", "color": "#06b6d4", "population": 129, "treasury": 1150, "tax": 85, "trade": 90, "oil": 60, "portFee": 40, "army": 115, "upkeep": 26, "infraCost": 21, "foreignCost": 13, "stability": 64, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M449.3 335.9l2.2-0.2-3.2 5.7-1.8 4.6-1.8 8.6-1.1 3.1 0.4 3.5 1.3 3.2 0.4 4.9 3 4.8 0.8 3.7 1.7 3.1 5.7 1.7 1.9 2.7 5.2-1.8 4.3-0.6 4.4-1.2 3.6-1.1 3.9-2.6 1.8-3.7 1.2-5.4 1.2-1.9 4-1.7 6.1-1.5 4.9 0.3 3.4-0.6 1.2 1.4-0.6 3.1-3.5 3.8-1.8 3.9 0.9 1.1-1.2 2.8-2.1 5-1.2-1.7-1.1 0.1-1.1 0.1-2.5 3.9-0.9-0.8-0.7 0.3-0.1 1-5.2-0.1-5.2 0-0.5 3.6-2.5 0.1 1.8 2.1 1.9 1.5 0.5 1.4 0.8 0.4-0.4 2.2-7.2 0-3.3 5.2 0.7 1.2-0.8 1.5-0.4 1.9-5.6-6.9-2.6-2.1-4.4-1.7-3.2 0.5-4.8 2.4-2.9 0.6-3.7-1.7-4.1-1.2-4.8-2.9-4.1-0.9-5.9-3-4.3-3.1-1.1-1.7-3.1-0.4-5.4-2-1.9-2.9-5.4-3.7-2.2-4-0.8-3.2 1.9-0.6-0.3-1.8 1.6-1.7 0.4-2.2-1.5-2.9 0-2.5-1.3-3.3-3.8-6.4-4.6-5-1.9-4-4.1-2.6-0.7-1.6 1.7-3.9-2.4-1.5-2.5-3.2-0.2-4.4-2.8-0.6-2.3-3.3-1.7-3.2 0.3-2-1.5-4.8-0.3-4.9 0.8-2.5-3.1-2.6-1.9 0.3-2.4-1.7-1.8 2.6-0.1 3-1 4.9 1 2.6 2.8 4.4 0.4 1.6 0.7 0.4 0.1 2.2 1-0.1 0 4.2 1.3 1.6 0.5 2.3 2.7 3.2 0.4 6 1 2.8 0.9 3-0.3 3.4 2.6 0.2 1.6 2.9 1.5 2.9-0.3 1.2-2.8 2.3-1 0-0.7-3.9-2.9-3.7-3.4-3.1-2.5-1.6 1.2-4.7-0.1-3.5-2.1-2-3.1-2.8-0.9 0.8-1-1.7-3-1.5-2.2-3.8 0.5-0.4 2.1 0.3 2.7-2.4 1-2.9-2.9-4.6-2.6-1.7-0.8-4-0.6-4.3-0.8-5.1-0.2-5.8 6.3-0.5 7.1-0.7-0.9 1.3 7 3.1 10.9 4.5 10.8 0 4.3 0 0.8-2.7 9.4 0 1.3 2.3 2.1 2.1 2.4 2.8 0.8 3.3 0.4 3.6 2.3 1.9 4 1.9 4.8-5 4.5-0.2 3.2 2.6 1.6 4.4 0.9 3.8 2.4 3.6 0.2 4.5 0.9 3 3.9 2 3.6 1.4z", "cx": 420.5, "cy": 348.4, "lx": 420.5, "ly": 348.4, "lSize": 6.7, "area": 6214.9}, {"id": "mkd", "name": "K. Makedonya", "flag": "🇲🇰", "regime": "dem_rep", "color": "#ca8a04", "treasury": 350, "oil": 2, "tax": 28, "trade": 24, "portFee": 0, "army": 28, "upkeep": 12, "infraCost": 12, "foreignCost": 4, "stability": 74, "ports": false, "strait": false, "population": 1.8, "religion": "christian", "capital": "Üsküp", "path": "M1105.5 236.6l-1 0.2-0.8 1.1-2.8-0.1-1.8 1.4-3.4 0.5-2.3-1.5-1-2.7 0.5-2.2 0.7 0.1 0.1-1.3 2.9-1 1.2-0.3 1.7-0.3 2.4-0.2 2.8 2.1 0.8 4.2z", "lx": 1098.8, "ly": 234.9, "lSize": 3.6, "cx": 1098.8, "cy": 234.9, "area": 89.4}, {"id": "ml", "name": "Mali", "capital": "Bamako", "flag": "🇲🇱", "color": "#10b981", "population": 29, "treasury": 524, "tax": 49, "trade": 37, "oil": 5, "portFee": 16, "army": 55, "upkeep": 12, "infraCost": 12, "foreignCost": 5, "stability": 80, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M1010.2 378.8l0.1 14.8-3.1 4.3-0.4 4-5 1-7.7 0.5-2 2.3-3.6 0.3-3.6 0-1.4-1.2-3.1 0.9-5.3 2.7-1.1 2-4.3 2.8-0.8 1.7-2.4 1.3-2.7-0.9-1.5 1.6-0.9 4.4-4.5 5.3 0.2 2.2-1.6 2.7 0.4 3.7-2.4 1-1.3 0.8-0.9-2.7-1.6 0.7-1-0.1-1 1.8-4.4 0-1.5-1-0.8 0.6-1.7-1.9 0.3-1.9-0.7-0.7-1.2 0.6 0.3-2.1 1.1-1.6-2.3-2.7-0.6-1.8-1.3-1.4-1.1-0.2-1.3 0.9-1.9 0.9-1.5 1.4-2.4-0.5-1.6-1.7-0.9-0.2-1.5 0.9-0.9 0-0.3-2.4 0.3-2-0.5-2.4-2-1.8-1.1-3.7-0.2-4 1.9-1.2 1-3.8 1.8-0.1 3.9 1.8 3.2-1.3 2.1 0.4 0.9-1.4 22.5-0.1 1.3-4.5-1-0.8-2.5-27.7-2.4-27.7 8.5-0.1 18.6 14 18.7 14 1.3 3 3.5 1.8 2.6 1.1 0.1 4.1 6.2-0.7z", "cx": 966.5, "cy": 391.1, "lx": 966.5, "ly": 391.1, "lSize": 5.2, "area": 3776.4}, {"id": "mm", "name": "Myanmar", "capital": "Nepido", "flag": "🇲🇲", "color": "#84cc16", "population": 24, "treasury": 460, "tax": 42, "trade": 32, "oil": 1, "portFee": 14, "army": 47, "upkeep": 10, "infraCost": 10, "foreignCost": 4, "stability": 66, "regime": "Cumhuriyet", "religion": "buddhist", "strait": false, "path": "M1548.4 364.2l-4.1 4.2-0.8 2.3-3 1.5-2.8 2.8-3.9 0.3-1.5 6.9-2.2 1.2 3.5 5.6 4.1 4.7 2.9 4.3-1.4 5.5-1.8 1.2 1.8 3.2 4.3 5.1 1 3.6 0.2 3 2.7 5.9-2.6 6-2.2 6.6-0.9-4.8 1.3-4.9-2.2-3.8-0.2-7-2.6-3.4-2.7-7.6-2-8.1-3.1-5.4-3.2 3.3-5.8 4.5-3.3-0.5-3.6-1.5 0.9-8-2-6-5.3-7.4 0.3-2.3-3.4-0.9-4.6-5.2-1.1-5.2 2.1 1-0.6-4.6 2.5-1.5-1-2.7 1-2.2-0.9-6.7 4.6 1.5 1.6-5.3-0.3-3.1 2-5.4-0.9-3.7 6.2-4.4 4.2 1.1-1.4-3.9 1.7-1.2-1-2.4 3.1-0.5 2.7 3.8 2.7 1.5 1.3 4.9 0.9 5.3-4.2 5.4 0.7 7.6 5.6-1.1 2.4 5.9 3.7 1.3-0.8 5.3 4.5 2.4 2.6 1.2 3.8-1.9 0.5 2.7z", "cx": 1522.7, "cy": 367.1, "lx": 1522.7, "ly": 367.1, "lSize": 3.9, "area": 2113.0}, {"id": "mne", "name": "Karadağ", "flag": "🇲🇪", "regime": "dem_rep", "color": "#c2410c", "treasury": 290, "oil": 2, "tax": 22, "trade": 20, "portFee": 10, "army": 18, "upkeep": 8, "infraCost": 10, "foreignCost": 3, "stability": 77, "ports": true, "strait": false, "population": 0.6, "religion": "christian", "capital": "Podgorica", "path": "M1090.6 227.2l-0.8 1.4-1.4 0.6-0.4-1.2-1.9 3.1 0.5 2.1-1.1-0.5-1.7-2.1-2.3-1.3 0.5-1 0.4-3.5 1.6-1.5 0.9-0.6 1.4 1.1 0.9 0.9 1.7 0.7 2.1 1.3-0.4 0.5z", "lx": 1085.6, "ly": 227.4, "lSize": 3.6, "cx": 1085.6, "cy": 227.4, "area": 48.1}, {"id": "mn", "name": "Moğolistan", "capital": "Ulanbator", "flag": "🇲🇳", "color": "#10b981", "population": 23, "treasury": 677, "tax": 54, "trade": 40, "oil": 12, "portFee": 22, "army": 54, "upkeep": 12, "infraCost": 14, "foreignCost": 6, "stability": 80, "regime": "Cumhuriyet", "religion": "buddhist", "strait": false, "path": "M1496.2 181.5l4-1.2 5.7-0.8 5.4 0.9 6.6 2.9 4.9 3.2 4.6 0 6.8 1 3.6-1.6 5.9-1 4.4-4.4 3.4 0.7 3.9 2.1 5.6-0.6 0.6 4.7 0.3 6.3 2.8 2.5 2.3-0.8 5.5 1 2.5-2.3 5.2 2 7.2 4.4 0.8 2.2-4.4-0.7-6.8 0.8-2.5 1.8-1.3 4.2-6.4 2.4-3.2 3.4-5.9-1.3-3.2-0.6-0.5 4.1 2.9 2.4 1.9 2.1-2.4 2.2-2 3.4-4.9 2.2-7.6 0.2-7.2 2.2-4.4 3.4-3.3-1.9-6.2 0-9.4-3.9-5.6-0.9-6.4 0.9-11.3-1.5-5.6 0.2-4.7-3.8-5-5.8-3.4-0.7-8-4-7.2-0.8-6.5-1.1-3-2.8-1.4-7.3-5.8-5.1-8.2-2.3-5.7-3.3-3.3-4.4 4.7-1.1 6.7-5.3 5.9-2.9 5.3 1.9 5.2 0.1 4.8 2.9 5 0.2 8 1.6 2.4-4.4-4-3.6 1.3-6.4 7 2.5 4.8 0.8 6.7 1.6 3.6 4.6 8.5 2.6z", "cx": 1503.8, "cy": 202.2, "lx": 1503.8, "ly": 202.2, "lSize": 6.4, "area": 5745.6}, {"id": "mz", "name": "Mozambik", "capital": "Maputo", "flag": "🇲🇿", "color": "#eab308", "population": 24, "treasury": 473, "tax": 42, "trade": 31, "oil": 0, "portFee": 13, "army": 39, "upkeep": 9, "infraCost": 10, "foreignCost": 4, "stability": 85, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1166.7 673.5l-4.1 0-0.3-2.9-0.6-2.9-0.4-2.3 1.4-7.1-1.1-4.6-2.2-9 6.2-7.3 1.7-4.6 0.8-0.6 0.9-3.8-0.8-1.9 0.4-4.8 1.3-4.4 0.4-8.2-2.8-2-2.7-0.5-1.1-1.6-2.6-1.3-4.7 0.1-0.2-2.4-0.4-4.6 17.2-5.3 3.2 3.1 1.5-0.6 2.2 1.6 0.2 2.6-1.3 3 0.2 4.5 3.5 4 1.9-4.5 2.5-1.3-0.1-8.3-2.2-4.6-1.9-2.1-0.4 0-0.6-7.3 1.5-6.1 2.2-0.2 6.7 1.8 1.5-0.8 3.9-0.2 2.1-1.9 3.4 0.1 6.2-2.5 4.6-3.7 0.9 2.8-0.5 6.4 0.5 5.7-0.2 10 0.8 3.1-1.9 4.6-2.4 4.5-3.7 4-5.3 2.4-6.5 3.1-6.6 6.9-2.2 1.2-4.2 4.6-2.3 1.4-0.8 4.6 2.4 4.9 0.9 3.7 0 2 1-0.4-0.5 6.3-1.1 3 1.2 1.1-1 2.7-2.4 2.3-4.7 2.1-6.9 3.5-2.5 2.4 0.3 2.7 1.3 0.4-0.7 3.4z", "cx": 1184.9, "cy": 612.6, "lx": 1184.9, "ly": 612.6, "lSize": 4.2, "area": 2451.0}, {"id": "mr", "name": "Moritanya", "capital": "Nuakşot", "flag": "🇲🇷", "color": "#6366f1", "population": 16, "treasury": 554, "tax": 47, "trade": 37, "oil": 6, "portFee": 28, "army": 46, "upkeep": 10, "infraCost": 12, "foreignCost": 5, "stability": 72, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M959.2 341.5l-8.5 0.1 2.4 27.7 2.5 27.7 1 0.8-1.3 4.5-22.5 0.1-0.9 1.4-2.1-0.4-3.2 1.3-3.9-1.8-1.8 0.1-1 3.8-1.9 1.2-3.6-4.4-3.4-4.8-3.6-1.7-2.7-1.8-3.1 0-2.8 1.4-2.7-0.5-2 2-0.4-3.4 1.6-3.2 0.8-6-0.4-6.4-0.6-3.2 0.6-3.2-1.4-3-2.8-2.8 1.3-2.1 21.7 0-0.9-9.3 1.5-3.3 5.2-0.5 0.2-16.5 18 0.4 0.2-9.8 20.5 15.6z", "cx": 928.8, "cy": 372.2, "lx": 928.8, "ly": 372.2, "lSize": 4.8, "area": 3255.2}, {"id": "mw", "name": "Malavi", "capital": "Lilongwe", "flag": "🇲🇼", "color": "#7c3aed", "population": 14, "treasury": 365, "tax": 32, "trade": 26, "oil": 5, "portFee": 25, "army": 34, "upkeep": 7, "infraCost": 8, "foreignCost": 4, "stability": 77, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1182.3 588.9l0.4 0 1.9 2.1 2.2 4.6 0.1 8.3-2.5 1.3-1.9 4.5-3.5-4-0.2-4.5 1.3-3-0.2-2.6-2.2-1.6-1.5 0.6-3.2-3.1-2.9-1.6 2-6 1.8-2.2-0.9-5.4 1.3-5.2 1-1.7-1.3-5.4-2.6-2.9 5.5 1.2 1 1.7-0.1 0.8 1.8 4.1 0.2 7.7-1.8 3.6 1.6 4.7-0.2 2.8 1.2 1.9-0.1 2.4 0.9 1.4 1-1.6 1.9 2.5 0.2-0.8-1-3.4-1.1-0.3-0.1-0.9z", "cx": 1178.5, "cy": 586.9, "lx": 1178.5, "ly": 586.9, "lSize": 3.6, "area": 299.7}, {"id": "malaysia", "name": "Malezya", "capital": "Kuala Lumpur", "flag": "🇲🇾", "color": "#7c3aed", "population": 11, "treasury": 483, "tax": 33, "trade": 26, "oil": 4, "portFee": 22, "army": 33, "upkeep": 7, "infraCost": 8, "foreignCost": 4, "stability": 70, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M 1564.3 461.9 1565.7 462.5 1569.2 466.4 1571.7 470.7 1572.3 475 1571.8 477.9 1572.4 480.1 1572.9 483.9 1575 485.7 1577.3 491.4 1577.3 493.5 1573.3 494 1567.8 489.2 1561 484.1 1560.2 480.8 1556.8 476.5 1555.8 471.2 1553.6 467.7 1554 463 1552.6 460.3 1553.5 459.2 1558.3 462 1558.9 465.3 1562.6 464.5 1564.3 461.9 Z M 1654.1 475.3 1649.1 474.2 1642.6 474.2 1640.9 481.5 1638.8 483.7 1636.2 492.6 1631.6 494 1626.2 492.2 1623.5 492.8 1620.2 496 1616.6 495.6 1612.9 496.9 1609 493.2 1608 488.9 1612.2 491.1 1616.5 489.9 1617.5 484.5 1619.9 483.3 1626.7 481.9 1630.5 476.8 1633.1 472.8 1635.9 476.1 1637 473.9 1639.7 474.1 1639.8 470 1639.9 466.8 1644 462.4 1646.6 457.4 1648.9 457.3 1652 460.6 1652.4 463.4 1656.2 465.2 1661 467.1 1660.8 469.6 1657 469.9 1658.1 473.1 1654.1 475.3 Z", "cx": 1636.0, "cy": 479.1, "lx": 1636.0, "ly": 479.1, "lSize": 3.6, "area": 1001.9}, {"id": "na", "name": "Namibya", "capital": "Windhoek", "flag": "🇳🇦", "color": "#8b5cf6", "population": 26, "treasury": 525, "tax": 41, "trade": 31, "oil": 5, "portFee": 24, "army": 43, "upkeep": 9, "infraCost": 10, "foreignCost": 4, "stability": 68, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1116.2 614.3l4.6-1.4 3.6 0.3 2.2 1.5 0 0.5-3.2 1.5-1.7 0-3.7 2.5-2-2.7-8.7 2.3-4.2 0.2-0.8 22.9-5.5 0.2-0.6 18.7-1.1 23.7-5 3.3-2.9 0.5-3.4-1.2-2.5-0.5-0.8-2.7-2-1.8-2.8 3.2-3.9-4.9-2-4.6-1-6.3-1.2-4.6-1.6-9.9 0.1-7.7-0.6-3.5-2.1-2.7-2.8-5.3-2.8-7.7-1.1-4-4.4-6.3-0.3-4.9 2.7-1.2 3.4-1.1 3.6 0.2 3.3 2.9 0.8-0.5 22.7-0.2 3.8 3 13.5 0.9 10.4-2.6z", "cx": 1081.5, "cy": 643.6, "lx": 1081.5, "ly": 643.6, "lSize": 4.3, "area": 2575.2}, {"id": "ne", "name": "Nijer", "capital": "Niamey", "flag": "🇳🇪", "color": "#10b981", "population": 29, "treasury": 563, "tax": 45, "trade": 34, "oil": 16, "portFee": 25, "army": 52, "upkeep": 11, "infraCost": 11, "foreignCost": 5, "stability": 73, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M1068.6 355l1.6 10 2.2 1.7 0.1 2 2.4 2.2-1.2 2.8-1.8 13-0.2 8.4-7 6-2.3 8.5 2.4 2.4 0 4.1 3.7 0.1-0.6 3.1-1.5 0.3-0.2 2.1-1 0.1-3.9-7-1.4-0.3-4.3 3.6-4.4-1.9-3-0.3-1.6 0.9-3.3-0.2-3.3 2.7-2.9 0.2-6.8-3.3-2.7 1.5-2.9-0.1-2.1-2.4-5.6-2.4-6.1 0.8-1.4 1.3-0.8 3.7-1.6 2.6-0.4 5.8-4.3-3.7-2 0-1.9 1.9 0.1-4.4-6.5-1.5-0.2-3.1-3.1-4.2-0.8-2.9 0.5-3.1 3.6-0.3 2-2.3 7.7-0.5 5-1 0.4-4 3.1-4.3-0.1-14.8 7.8-2.8 16-12.6 18.8-12.3 8.8 2.8 3.2 3.5 3.8-2.4z", "cx": 1038.4, "cy": 390.5, "lx": 1038.4, "ly": 390.5, "lSize": 5.1, "area": 3609.4}, {"id": "ng", "name": "Nijerya", "capital": "Abuja", "flag": "🇳🇬", "color": "#ec4899", "population": 223, "treasury": 820, "tax": 60, "trade": 52, "oil": 85, "portFee": 32, "army": 110, "upkeep": 24, "infraCost": 15, "foreignCost": 7, "stability": 57, "regime": "Cumhuriyet", "religion": "mixed", "strait": false, "path": "M1066.2 421.7l2.3 2.5-0.6 1.2-0.3 2.1-4.7 5-1.4 4.1-0.8 3.3-1.2 1.5-1.1 4.5-3 2.6-0.8 3.2-1.3 2.6-0.5 2.7-3.9 2.2-3.2-2.7-2.1 0.1-3.4 3.8-1.6 0-2.7 6.2-1.4 4.6-5.9 2.3-2.1-0.3-2.2 1.4-4.5-0.1-3.1-4.1-1.9-4.6-4-4.2-4.2 0-5 0 0.3-10.3-0.2-4.1 1.1-4 1.7-2 2.8-4-0.6-1.7 1.1-2.6-1.3-3.8 0.2-2.1 0.4-5.8 1.6-2.6 0.8-3.7 1.4-1.3 6.1-0.8 5.6 2.4 2.1 2.4 2.9 0.1 2.7-1.5 6.8 3.3 2.9-0.2 3.3-2.7 3.3 0.2 1.6-0.9 3 0.3 4.4 1.9 4.3-3.6 1.4 0.3 3.9 7 1-0.1z", "cx": 1031.5, "cy": 440.5, "lx": 1031.5, "ly": 440.5, "lSize": 4.4, "area": 2703.5}, {"id": "ni", "name": "Nikaragua", "capital": "Managua", "flag": "🇳🇮", "color": "#f97316", "population": 19, "treasury": 341, "tax": 31, "trade": 21, "oil": 2, "portFee": 18, "army": 30, "upkeep": 7, "infraCost": 8, "foreignCost": 3, "stability": 60, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M519.6 405.5l-0.5 0.7-0.5 1.4 0.4 2.3-1.5 2.2-0.8 2.6-0.5 2.8 0.2 1.7-0.1 2.9-0.9 0.6-0.7 2.8 0.2 1.7-1.2 1.6 0.1 1.7 0.8 1.1-1.4 1.4-1.7-0.5-0.8-1.3-1.8-0.5-1.3 0.8-3.6-1.7-0.9 0.8-1.8-2-2.5-2.6-1.1-2.1-2.2-2.1-2.5-2.9 0.7-1 0.8 1 0.5-0.4 1.8-0.3 0.8-1.5 0.8 0 0.2-3.2 1.3-0.1 1.2 0 1.4-1.7 1.5 1.3 0.6-0.8 1.2-0.8 2.1-1.7 0.2-1.4 0.5 0.1 0.9-1.5 0.6-0.2 0.9 1 1.1 0.2 1.3-0.8 1.4 0 2-0.8 0.9-0.9 1.9 0.1z", "cx": 507.9, "cy": 419.3, "lx": 507.9, "ly": 419.3, "lSize": 3.6, "area": 389.7}, {"id": "nor", "name": "Norveç", "flag": "🇳🇴", "regime": "monarchy", "color": "#1d4ed8", "treasury": 2480, "oil": 145, "tax": 138, "trade": 118, "portFee": 42, "army": 64, "upkeep": 30, "infraCost": 42, "foreignCost": 14, "stability": 94, "ports": true, "strait": false, "population": 5.5, "religion": "christian", "capital": "Oslo", "path": "M 1113.7 67.5 1107.3 69.6 1104.1 70.1 1104.9 66.3 1099.1 64.2 1093.2 66 1092.1 70 1088.7 72.4 1084 71.1 1078.7 71.3 1073.6 68.5 1071.4 69.9 1068.8 70.1 1068.9 73.7 1060.9 72.8 1060.3 75.9 1056.3 75.9 1054 79.8 1050.6 85.9 1044.9 93.8 1046.7 95.8 1045.4 98 1041.1 97.9 1038.7 103.3 1039.7 111 1042.8 113.9 1042 120.8 1038.6 124.8 1036.8 128.2 1033.5 124.6 1024.9 131.4 1018.8 132.8 1012.3 129.8 1010.5 123.5 1008.5 110 1012.5 106.3 1023.8 101.4 1031.9 95.5 1039.1 87.7 1048 77 1054.4 72.9 1064.7 66.1 1073.2 63.7 1079.9 64 1085.1 59.6 1092.5 59.8 1099.5 58.8 1113.2 62.7 1108.3 64.1 1113.7 67.5 Z M 1076.6 25.2 1069 27.1 1062.2 26 1064.4 24.8 1061.8 23.3 1069.1 22.4 1071 24.1 1076.6 25.2 Z M 1051 16.7 1063.6 20.1 1055 21.9 1053.8 25.3 1050.8 26.2 1049.9 30.2 1045.5 30.4 1037 27.5 1040 25.8 1034.3 24.4 1026.6 20.5 1023.4 17 1032.7 15.4 1035 16.9 1040 16.9 1041 15.4 1046.2 15.2 1051 16.7 Z M 1075.4 13.7 1082.8 15.2 1078.4 17.6 1068.3 18.1 1057.6 17.3 1056.6 16.1 1051.5 16.1 1047.2 14.1 1057.7 12.9 1063.1 13.9 1066.2 12.6 1075.4 13.7 Z", "lx": 1044.7, "ly": 97.5, "lSize": 3.8, "cx": 1044.7, "cy": 97.5, "area": 1976.1}, {"id": "np", "name": "Nepal", "capital": "Katmandu", "flag": "🇳🇵", "color": "#a855f7", "population": 16, "treasury": 376, "tax": 33, "trade": 29, "oil": 6, "portFee": 26, "army": 24, "upkeep": 5, "infraCost": 8, "foreignCost": 4, "stability": 62, "regime": "Cumhuriyet", "religion": "hindu", "strait": false, "path": "M1469 322.9l0.2 2.7 1.5 4.1-0.1 2.5-4.6 0.1-6.9-1.5-4.3-0.6-3.8-3.2-7.7-0.9-7.8-3.6-5.8-3.1-5.8-2.4 0.9-6 2.8-3 1.9-1.5 4.8 2 6.4 4.2 3.3 0.9 2.5 3.1 4.5 1.2 5 2.9 6.5 1.4 6.5 0.7z", "cx": 1446.1, "cy": 320.5, "lx": 1446.1, "ly": 320.5, "lSize": 3.6, "area": 484.7}, {"id": "omn", "name": "Umman", "flag": "🇴🇲", "regime": "monarchy", "color": "#ca8a04", "treasury": 840, "oil": 58, "tax": 55, "trade": 48, "portFee": 40, "army": 52, "upkeep": 26, "infraCost": 22, "foreignCost": 6, "stability": 85, "ports": true, "strait": false, "population": 5.2, "religion": "ibadi", "capital": "Maskat", "path": "M 1283.8 394.9 1281.6 390.4 1276.4 379.8 1292.7 373.4 1295.3 360.6 1292.3 356 1292.3 353.4 1293.6 350.8 1293.4 348.2 1295.8 346.9 1294.7 346 1294.7 341.8 1297.5 341.8 1300.5 346.2 1303.8 348.5 1307.9 349.4 1311.3 350.5 1314.2 354.2 1315.9 356.3 1317.9 357.2 1318.1 358.6 1316.4 362.4 1315.7 364.2 1313.5 366.3 1311.8 370.7 1309.3 370.3 1308.3 371.9 1307.6 375.1 1308.7 379.4 1308.2 380.2 1305.7 380.2 1302.4 382.6 1302.1 385.7 1300.9 387.1 1297.4 387 1295.4 388.6 1295.6 391.2 1293 393 1289.9 392.4 1286.3 394.6 1283.8 394.9 Z M 1296.2 336.7 1294.9 334.5 1296.3 332.4 1297 332.9 1296.8 335.6 1296.2 336.7 Z", "lx": 1298.4, "ly": 369.7, "lSize": 3.6, "cx": 1298.4, "cy": 369.7, "area": 957.6}, {"id": "pk", "name": "Pakistan", "capital": "İslamabad", "flag": "🇵🇰", "color": "#eab308", "population": 240, "treasury": 720, "tax": 55, "trade": 45, "oil": 10, "portFee": 28, "army": 220, "upkeep": 42, "infraCost": 14, "foreignCost": 6, "stability": 58, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M1401.6 273.9l-3.8 5.4-5.7 1-8.5-1.6-2 2.8 3.3 5.6 2.9 4.4 5.1 3.1-3.8 3.7 1 4.6-3.9 6.5-2.2 6.5-4.5 6.7-6.5-0.5-4.9 6.8 4 2.8 1.4 5 3.5 3.2 1.8 5.5-12.1 0-3.2 4.3-4.2-1.6-2.2-4.6-4.9-4.9-10 1.2-9 0.1-7.6 0.9 1.1-7.4 7.5-3.4-0.9-2.9-2.7-1.1-1-5.6-5.7-2.8-2.8-3.9-3.2-3.4 9.6 3.3 5.3-1 3.4 0.8 0.9-1.4 3.9 0.6 6.6-2.7-0.8-5.4 2.3-3.7 4.1 0 0.2-1.7 4-0.9 2.1 0.6 1.8-1.8-1.1-3.9 1.4-3.8 3.1-1.7-3.1-4.2 5.2 0.2 0.9-2.3-0.8-2.5 2-2.7-1.4-3.2-1.9-2.7 2.4-2.8 5.3-1.3 5.9-0.8 2.4-1.1 2.9-0.8 4.7 3 2.9 5 9.5 2.5z", "cx": 1363.6, "cy": 309.6, "lx": 1363.6, "ly": 309.6, "lSize": 4.5, "area": 2857.0}, {"id": "pa", "name": "Panama", "capital": "Panama", "flag": "🇵🇦", "color": "#d97706", "population": 4, "treasury": 680, "tax": 42, "trade": 62, "oil": 2, "portFee": 78, "army": 18, "upkeep": 6, "infraCost": 10, "foreignCost": 9, "stability": 78, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M549.3 446.2l-0.7 0.9 1.1 3.8-1.1 1.9-1.8-0.5-0.9 3.1-1.8-1.8-1-3.5 1.4-1.7-1.4-0.4-0.9-2.1-2.8-1.8-2.4 0.4-1.3 2.2-2.4 1.6-1.2 0.2-0.6 1.4 2.5 3.5-1.6 0.8-0.8 0.9-2.7 0.4-0.8-3.9-0.8 1.1-1.8-0.4-1-2.5-2.3-0.5-1.5-0.7-2.4 0-0.2 1.4-0.6-1 0.3-1.3 0.6-1.3-0.2-1.1 0.9-0.8-1.1-0.9 0.1-2.6 2.2-0.6 1.9 2.3-0.2 1.4 2.2 0.3 0.6-0.6 1.5 1.6 2.8-0.5 2.5-1.6 3.5-1.3 2-1.9 3.1 0.4-0.2 0.6 3.1 0.2 2.4 1.2 1.8 1.9 2 1.8z", "cx": 533.7, "cy": 447.0, "lx": 533.7, "ly": 447.0, "lSize": 3.6, "area": 224.3}, {"id": "pe", "name": "Peru", "capital": "Lima", "flag": "🇵🇪", "color": "#0891b2", "population": 18, "treasury": 517, "tax": 50, "trade": 37, "oil": 13, "portFee": 23, "army": 45, "upkeep": 10, "infraCost": 12, "foreignCost": 5, "stability": 85, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M590.5 529.4l-5.1-0.3-0.8 1-4.6 1.2-6.3 4.4-0.3 3-1.4 2.2 0.7 3.5-3.4 1.8 0.2 2.8-1.5 1.1 2.6 5.8 3.3 3.9-1 2.8 3.8 0.3 2.3 3.5 5 0.1 4.4-3.7 0.1 9.7 2.6 0.7 3.2-1.1 5.5 10.4-1.1 2.1 0 4.6 0.3 5.4-1.9 3.2 1.2 2.4-1.1 2.2 2.9 5.4-2.9 6.9-1.1 3.3-2.8 1.6-5.9-3.7-0.8-2.6-11.7-6.4-10.7-7.1-4.7-3.9-2.8-5.3 0.8-1.9-5.4-8.4-6.4-11.8-6-12.8-2.4-3-2-4.7-4.6-4.2-4.1-2.6 1.7-2.8-3-6.2 1.7-4.5 4.4-4 0.7 2.7-1.6 1.5 0.3 2.3 2.3-0.5 2.3 0.7 2.5 3.3 3.1-2.7 0.9-4.3 3.4-5.6 6.7-2.5 6.1-6.8 1.7-4.1-0.8-4.9 1.5-0.6 3.8 3 1.8 3.1 2.6 1.6 3.5 6.7 4.2 0.9 3.1-1.7 2.1 1.1 3.4-0.6 4.4 3-3.5 6.6 1.7 0.1 2.9 3.4z", "cx": 566.5, "cy": 560.7, "lx": 566.5, "ly": 560.7, "lSize": 5.3, "area": 3915.0}, {"id": "philippine", "name": "Filipinler", "capital": "Manila", "flag": "🇵🇭", "color": "#0ea5e9", "population": 22, "treasury": 487, "tax": 32, "trade": 28, "oil": 2, "portFee": 16, "army": 36, "upkeep": 8, "infraCost": 8, "foreignCost": 4, "stability": 82, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 1700.5 447.8 1701.4 452.1 1702 455.7 1700.4 461.5 1697.9 455 1695.5 458.3 1697.6 463 1696.2 466 1689.3 462.3 1687.4 457.6 1688.9 454.6 1685.1 451.5 1683.5 454.2 1680.9 453.9 1676.9 457.5 1675.9 455.6 1677.7 450.2 1681.1 448.4 1684 446 1686.2 448.9 1690.4 447.2 1691.1 444.3 1695.1 444.1 1694.3 439.2 1699.2 442.2 1699.9 445.4 1700.5 447.8 Z M 1685.9 435.8 1684.1 437.9 1682.7 442 1681.1 443.9 1677.2 439.5 1678.2 437.7 1679.5 435.9 1679.7 432 1682.8 431.6 1682.3 435.9 1685.9 429.7 1685.9 435.8 Z M 1655.6 442 1648.5 448.1 1650.9 443.6 1654.7 439.6 1657.7 435.2 1660 428.8 1661.6 434.1 1658.1 437.6 1655.6 442 Z M 1673.1 425.5 1676.7 427.5 1680.2 427.5 1680.4 430.1 1678.1 432.9 1674.7 434.8 1674.2 431.8 1674.3 428.5 1673.1 425.5 Z M 1693.2 423.7 1695.6 430.9 1691.1 429.2 1691.4 431.4 1693.2 435.3 1690.6 436.8 1690 432.2 1688.2 431.9 1687 428 1690.3 428.5 1690 426.1 1686 421.2 1691.4 421.3 1693.2 423.7 Z M 1670.2 417.9 1669.3 423.5 1666.6 420.3 1663.1 415.4 1667.9 415.6 1670.2 417.9 Z M 1663.7 383 1667.5 384.9 1668.9 383.2 1669.7 384.8 1669.3 387.5 1671.9 392.1 1671.3 397.4 1668.4 399.5 1668.3 404.7 1670.3 409.8 1673.3 410.5 1675.7 409.8 1683.2 413.3 1683.1 416.8 1685.2 418.4 1684.9 421.3 1680.2 418.2 1677.7 414.8 1676.5 417.2 1672.5 413.3 1667.5 414.3 1664.5 412.9 1664.4 410.2 1666 408.6 1664.1 407.1 1663.7 409.4 1660.4 405.7 1659.1 402.9 1658 396.8 1660.6 398.9 1659.5 388.8 1660.3 383 1663.7 383 Z", "cx": 1667.8, "cy": 400.7, "lx": 1667.8, "ly": 400.7, "lSize": 3.6, "area": 878.4}, {"id": "papua_new_", "name": "Papua Yeni Gine", "capital": "Port Moresby", "flag": "🇵🇬", "color": "#6366f1", "population": 18, "treasury": 481, "tax": 35, "trade": 27, "oil": 2, "portFee": 16, "army": 31, "upkeep": 7, "infraCost": 9, "foreignCost": 4, "stability": 58, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 1868.1 545.6 1866.5 546.3 1864.2 543.8 1862 539.7 1861.2 534.8 1862 534.2 1862.5 536.1 1864.1 537.6 1866.5 541.6 1869 543.8 1868.1 545.6 Z M 1846.7 537 1843.7 537.5 1842.7 539.3 1839.5 540.9 1836.5 542.4 1833.4 542.4 1828.9 540.5 1825.8 538.7 1826.4 536.7 1831.4 537.7 1834.6 537.2 1835.6 534.1 1836.5 533.9 1836.8 537.3 1840 536.9 1841.8 534.7 1845.1 532.4 1844.7 528.6 1848.1 528.5 1849.2 529.5 1848.8 533.1 1846.7 537 Z M 1782.9 560.4 1784.5 539.4 1785.5 518.5 1795.1 522.9 1805.4 526.6 1809.1 529.9 1812.1 533.1 1812.7 536.9 1821.9 540.9 1823 544.3 1817.8 545 1818.7 549.3 1823.4 553.5 1826.4 560.3 1829.7 560.1 1829.1 562.9 1833.4 564 1831.6 565.2 1837.3 567.9 1836.4 569.8 1832.6 570.2 1831.4 568.6 1826.7 567.8 1821.1 566.9 1817.1 562.8 1814.3 559.2 1811.8 553.6 1804.7 550.8 1799.8 552.6 1796.1 554.8 1796.4 559.5 1791.8 561.7 1788.7 560.6 1782.9 560.4 Z M 1853.6 530.7 1851.8 532.4 1850.9 528.6 1849.8 526.2 1847.3 524.1 1844.2 521.3 1840.2 519.4 1841.8 517.9 1844.8 519.7 1846.7 521.1 1849 522.6 1851.1 525.3 1853.2 527.4 1853.6 530.7 Z", "cx": 1802.8, "cy": 544.5, "lx": 1802.8, "ly": 544.5, "lSize": 3.6, "area": 1381.3}, {"id": "pol", "name": "Polonya", "flag": "🇵🇱", "regime": "dem_rep", "color": "#e11d48", "treasury": 1580, "oil": 14, "tax": 124, "trade": 106, "portFee": 28, "army": 138, "upkeep": 62, "infraCost": 46, "foreignCost": 14, "stability": 83, "ports": true, "strait": false, "population": 37.6, "religion": "christian", "capital": "Varşova", "path": "M1079.9 154.8l5.9 0.7 8.8-0.1 2.5 0.7 1.4 1.9 0.6 2.7 1.7 2.3 0.4 2.4-2.8 1.3 1.9 2.8 0.5 2.8 3.2 5.4-0.3 1.7-2.3 0.7-3.8 5.2 1.6 2.8-1.1-0.4-5-2.4-3.5 0.9-2.4-0.6-2.8 1.3-2.7-2.2-1.9 0.9-0.3-0.4-2.6-3.1-3.7-0.3-0.7-2-3.4-0.7-0.6 1.6-2.8-1.3 0.2-1.7-3.7-0.5-2.5-2-2.4-3.9 0.2-2.2-1.5-3.3-1.9-2.1 1.2-1.7-1.4-3.1 3.1-1.8 7.1-2.8 5.8-2 4.8 1 0.6 1.5 4.6 0z", "lx": 1079.9, "ly": 168.9, "lSize": 3.6, "cx": 1079.9, "cy": 168.9, "area": 1213.3}, {"id": "kp", "name": "Kuzey Kore", "capital": "Pyongyang", "flag": "🇰🇵", "color": "#eab308", "population": 12, "treasury": 398, "tax": 35, "trade": 29, "oil": 2, "portFee": 16, "army": 34, "upkeep": 7, "infraCost": 9, "foreignCost": 4, "stability": 64, "regime": "Cumhuriyet", "religion": "mixed", "strait": false, "path": "M1660.3 229.9l1.4 1.1-2.2-0.4-1 2.2-0.3 2.1 2.8 4.6-1.9 1.4-0.3 1.1-0.9 1.9-2.9 1.1-1.4 1.7 1.3 2.7-0.3 0.7 2.6 1.1 4.4 2.8 0 1.5-2 0.4-3.6 0.4-0.6 2.8-2.5-0.2 0 0.6-3.2-1.2-0.1 1.2-1.3 0.5-0.7-1.2-1.7-0.6-1.9-1 0.1-2.8 0.9-0.8-1-1.1-0.4-3.5-0.9-1-3.4-0.7-3.4-1.7 2.1-4.1 3.9-3.4 1.1-4.6 3.6 2 4.6 0.3-2.8-3.4 6.4-2.7 0-3.6 5.5 3.8z", "cx": 1650.2, "cy": 244.3, "lx": 1650.2, "ly": 244.3, "lSize": 3.6, "area": 442.2}, {"id": "py", "name": "Paraguay", "capital": "Asuncion", "flag": "🇵🇾", "color": "#e11d48", "population": 11, "treasury": 422, "tax": 30, "trade": 32, "oil": 2, "portFee": 18, "army": 38, "upkeep": 8, "infraCost": 8, "foreignCost": 4, "stability": 66, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M662.5 631.4l2 3.5 0.4 8.7 5.9 1.3 2.2-1.3 3.9 1.8 1.2 1.9 1.1 5.9 0.8 2.4 2.1 0.3 2-1 2.1 1.1 0.3 3.6-0.3 3.8-0.7 3.7-0.3 5.6-4.3 5-4.2 1-6.3-1-5.8-1.7 4.2-9.8-1.1-2.8-5.9-2.5-7.3-4.8-4.6-1-11.3-10.4 1.5-7.7-0.2-3.5 2.1-5.6 9.6-1.9 5.2 0.1 5.4 3.3 0.3 2z", "cx": 663.1, "cy": 651.0, "lx": 663.1, "ly": 651.0, "lSize": 3.6, "area": 1259.4}, {"id": "pse", "name": "Filistin", "flag": "🇵🇸", "regime": "dem_rep", "color": "#15803d", "treasury": 160, "oil": 2, "tax": 16, "trade": 10, "portFee": 4, "army": 18, "upkeep": 8, "infraCost": 8, "foreignCost": 2, "stability": 40, "ports": true, "strait": false, "population": 5.4, "religion": "sunni", "capital": "Ramallah", "path": "M1178.3 293.8l0.4 4-0.6 1.9-2.5 0.8 0.1-1.7 1.3-0.9-1.5-0.7 0.7-4.2 2.1 0.8z", "lx": 1177.1, "ly": 296.8, "lSize": 3.6, "cx": 1177.1, "cy": 296.8, "area": 17.0}, {"id": "qat", "name": "Katar", "flag": "🇶🇦", "regime": "monarchy", "color": "#86198f", "treasury": 1580, "oil": 120, "tax": 78, "trade": 112, "portFee": 35, "army": 40, "upkeep": 24, "infraCost": 35, "foreignCost": 12, "stability": 92, "ports": true, "strait": false, "population": 2.9, "religion": "sunni", "capital": "Doha", "path": "M1270.1 343.7l-1.5 0.5-1.8-1.3-0.8-4.7 1.1-3.3 1.5-0.7 1.8 2 0.5 3.7-0.8 3.8z", "lx": 1268.5, "ly": 339.3, "lSize": 3.6, "cx": 1268.5, "cy": 339.3, "area": 35.8}, {"id": "rou", "name": "Romanya", "flag": "🇷🇴", "regime": "dem_rep", "color": "#d97706", "treasury": 740, "oil": 20, "tax": 68, "trade": 52, "portFee": 20, "army": 78, "upkeep": 35, "infraCost": 24, "foreignCost": 8, "stability": 79, "ports": true, "strait": false, "population": 19.0, "religion": "christian", "capital": "Bükreş", "path": "M1118.9 193.1l1.6 0.7 1.8 1.8 2 2.6 3.4 3.8 0.6 2.7-0.2 2.7 1.3 2.9 2.4 1.2 2.3-1.1 2.4 1.1 0.4 1.7-2.3 1.3-1.6-0.6-0.4 7.7-3.1-0.7-4-2.3-5.9 1.5-2.3 1.6-7.6-0.4-4-0.9-1.9 0.4-1.8-2.6-1-1.1 1-1.1-1.3-0.7-1.5 1.4-3.1-1.9-0.7-2.6-3.2-1.4-0.8-2.1-3-2.4 3.9-1.2 2.6-4.3 1.9-4.2 2.9-1.3 2-1.4 3.2 0.7 3.2 0 2.5 1.6 1.6-1 3.6-0.6 1-1.5 2.1 0z", "lx": 1112.5, "ly": 208.1, "lSize": 3.6, "cx": 1112.5, "cy": 208.1, "area": 879.8}, {"id": "rw", "name": "Ruanda", "capital": "Kigali", "flag": "🇷🇼", "color": "#14b8a6", "population": 13, "treasury": 469, "tax": 28, "trade": 29, "oil": 4, "portFee": 21, "army": 30, "upkeep": 7, "infraCost": 7, "foreignCost": 4, "stability": 85, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1158.8 509.1l2.2 3.6-0.3 3.8-1.6 0.8-3.1-0.4-1.7 3.7-3.5-0.5 0.6-3.6 0.8-0.5 0.2-3.8 1.6-1.8 1.4 0.7 3.4-2z", "cx": 1155.9, "cy": 514.8, "lx": 1155.9, "ly": 514.8, "lSize": 3.6, "area": 69.3}, {"id": "eh", "name": "Batı Sahra", "capital": "Layun", "flag": "🇪🇭", "color": "#eab308", "population": 14, "treasury": 455, "tax": 26, "trade": 29, "oil": 5, "portFee": 25, "army": 36, "upkeep": 8, "infraCost": 6, "foreignCost": 4, "stability": 71, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M938.9 324.3l-0.1 0.4-0.1 1.2-0.2 9.8-18-0.4-0.2 16.5-5.2 0.5-1.5 3.3 0.9 9.3-21.7 0-1.3 2.1 0.3-2.7 0.1 0 12.5-0.5 0.7-2.3 2.4-2.9 2-8.9 7.9-6.9 2.7-8.1 1.8-0.5 1.9-5 4.6-0.7 2 0.9 2.5 0 1.8-1.5 3.4-0.2-0.1-3.4 0.9 0z", "cx": 919.2, "cy": 345.9, "lx": 919.2, "ly": 345.9, "lSize": 3.6, "area": 305.5}, {"id": "sau", "name": "Suudi Arabistan", "flag": "🇸🇦", "regime": "monarchy", "color": "#16a34a", "treasury": 2150, "oil": 195, "tax": 140, "trade": 120, "portFee": 45, "army": 152, "upkeep": 80, "infraCost": 60, "foreignCost": 25, "stability": 88, "ports": true, "strait": false, "population": 36.8, "religion": "sunni", "capital": "Riyad", "path": "M1240.5 315l5 0.6 1.7 3.1 3.9-0.2 2.7 5.6 2.9 1.4 1.2 2.3 4 2.7 0.7 2.6-0.4 2.2 0.9 2.1 1.8 1.8 0.9 2.1 1 1.6 1.8 1.3 1.5-0.5 1.3 2.5 0.3 1.4 2.7 6.6 16.9 3.2 1-1.4 3 4.6-2.6 12.8-16.3 6.4-15.9 2.5-5 2.9-3.5 6.7-2.6 1.1-1.5-2.1-2.1 0.3-5.5-0.7-1.1-0.6-6.4 0.1-1.5 0.6-2.4-1.6-1.3 3.1 0.8 2.7-2.4 2.1-0.9-2.8-1.8-1.9-0.5-2.6-3.1-2.3-3.3-5.4-1.9-5.2-4.1-4.4-2.5-1.1-4.1-6.1-0.9-4.4 0-3.8-3.6-7.2-2.8-2.5-3-1.3-2.1-3.7 0.2-1.4-1.8-3.4-1.7-1.4-2.5-4.8-3.8-5.1-3.1-4.4-2.7 0 0.5-3.5 0.1-2.3 0.4-2.6 6.2 1.1 2.1-2 1.1-2.3 4.1-0.9 0.7-2.2 1.6-1-6-6.5 10.4-3.2 0.9-1 6.8 1.8 8.6 4.5 16.8 12.9 10.2 0.5z", "lx": 1232.4, "ly": 347.1, "lSize": 6.6, "cx": 1232.4, "cy": 347.1, "area": 6056.6}, {"id": "sd", "name": "Sudan", "capital": "Hartum", "flag": "🇸🇩", "color": "#14b8a6", "population": 28, "treasury": 589, "tax": 52, "trade": 38, "oil": 18, "portFee": 27, "army": 60, "upkeep": 13, "infraCost": 13, "foreignCost": 5, "stability": 71, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M1191 409.2l-0.7 5.5-2 6.4-3.3 3.1-2.3 5-0.5 2.6-2.6 1.8-1.5 6.7 0 0.8-0.8-0.2 0.1-3.2-0.8-2.2-2.9-2.5-0.9-4.6 0.6-4.8-2.6-0.4-0.4 1.4-3.4 0.4 1.5 1.8 0.5 3.9-3 3.5-2.7 4.6-2.9 0.7-4.8-3.7-2.1 1.3-0.5 1.8-2.9 1.3-0.2 1.3-5.6 0-0.8-1.3-4.1-0.3-2 1.1-1.6-0.5-2.9-3.8-1-1.7-4.1 0.9-1.5 2.9-1.3 5.8-2 1.2-1.7 0.7-0.5-0.3-1.9-1.9-0.4-2 0.8-2.6 0-2.7-3.3-4-0.7-2.7 0-1.6-2.1-1.9-0.1-3.7-1.3-2.5-1.9 0.4 0.5-2.4 1.4-2.6-0.7-2.7 1.8-2-1.2-1.5 1.3-3.9 2.5-4.8 4.8 0.5-1.1-25.5 0-2.7 6.4 0-0.5-12.8 22.3 0 21.5 0 22.1 0 2.1 6.3-1.2 1.1 1.2 6.7 2.5 7.6 2.2 1.6 3.2 2.4-2.7 3.6-4 1.1-1.7 2-0.3 4.2-2 9.5 0.7 2.5z", "cx": 1153.6, "cy": 399.3, "lx": 1153.6, "ly": 399.3, "lSize": 6.4, "area": 5625.4}, {"id": "ss", "name": "Güney Sudan", "capital": "Juba", "flag": "🇸🇸", "color": "#7c3aed", "population": 19, "treasury": 504, "tax": 37, "trade": 36, "oil": 2, "portFee": 16, "army": 42, "upkeep": 9, "infraCost": 9, "foreignCost": 5, "stability": 70, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1178.1 441.1l0.2 5-0.8 1.9-3 0.2-1.9 3.6 3.5 0.5 3 3.1 1 2.6 2.6 1.5 3.5 7-3.8 4.2-3.4 3.8-3.5 3-4 0-4.5 1.5-3.6-1.5-2.3 1.8-5.1-4.3-1.4-2.7-3.1 1.3-2.6-0.4-1.5 1.1-2.6-0.8-3.5-5.3-0.9-2-4.3-2.6-1.4-3.8-2.4-2.8-3.9-3.3-0.1-2.1-3.1-2.6-3.9-2.5 1.7-0.7 2-1.2 1.3-5.8 1.5-2.9 4.1-0.9 1 1.7 2.9 3.8 1.6 0.5 2-1.1 4.1 0.3 0.8 1.3 5.6 0 0.2-1.3 2.9-1.3 0.5-1.8 2.1-1.3 4.8 3.7 2.9-0.7 2.7-4.6 3-3.5-0.5-3.9-1.5-1.8 3.4-0.4 0.4-1.4 2.6 0.4-0.6 4.8 0.9 4.6 2.9 2.5 0.8 2.2-0.1 3.2 0.8 0.2z", "cx": 1157.1, "cy": 455.0, "lx": 1157.1, "ly": 455.0, "lSize": 3.7, "area": 1858.7}, {"id": "sn", "name": "Senegal", "capital": "Dakar", "flag": "🇸🇳", "color": "#f59e0b", "population": 22, "treasury": 436, "tax": 37, "trade": 22, "oil": 4, "portFee": 23, "army": 28, "upkeep": 6, "infraCost": 9, "foreignCost": 3, "stability": 81, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M918 408l0.2 4 1.1 3.7 2 1.8 0.5 2.4-0.3 2-0.8 0.4-3.1-0.5-0.4 0.7-1.2 0.1-4.1-1.5-2.7-0.1-10.4-0.3-1.5 0.8-1.9-0.2-3 1-0.8-4.9 5.1 0.1 1.4-0.9 1 0 2.1-1.5 2.4 1.3 2.4 0.2 2.5-1.5-1.1-1.8-1.9 1-1.7 0-2.2-1.6-1.8 0.1-1.3 1.6-6.1 0.1-2.3-5-2.7-2.2 2.5-1.3 2.8-4.5 1.4-3.3 2-2 2.7 0.5 2.8-1.4 3.1 0 2.7 1.8 3.6 1.7 3.4 4.8 3.6 4.4z", "cx": 904.8, "cy": 409.7, "lx": 904.8, "ly": 409.7, "lSize": 3.6, "area": 587.1}, {"id": "sl", "name": "Sierra Leone", "capital": "Freetown", "flag": "🇸🇱", "color": "#e11d48", "population": 16, "treasury": 382, "tax": 25, "trade": 22, "oil": 5, "portFee": 24, "army": 35, "upkeep": 8, "infraCost": 6, "foreignCost": 3, "stability": 66, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M928.5 447.9l-2.6 3-2.6 3.4-0.3 1.9-1.4 2.1-1.5-0.5-4-2.6-3-3.4-0.9-2.4-0.7-4.7 3.1-2.9 0.6-1.7 1-1.4 1.6-0.2 1.3-1.2 4.5 0 1.6 2.3 1.2 2.7-0.2 1.9 0.9 1.7-0.1 2.3 1.5-0.3z", "cx": 919.7, "cy": 447.1, "lx": 919.7, "ly": 447.1, "lSize": 3.6, "area": 227.1}, {"id": "sv", "name": "El Salvador", "capital": "San Salvador", "flag": "🇸🇻", "color": "#3b82f6", "population": 19, "treasury": 475, "tax": 34, "trade": 29, "oil": 6, "portFee": 27, "army": 36, "upkeep": 8, "infraCost": 8, "foreignCost": 4, "stability": 79, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M492.5 415.9l-0.7 1.5-3.3-0.1-2-0.6-2.2-1.3-3-0.4-1.5-1.4 0.3-0.9 2-1.6 1.2-0.7-0.3-0.8 1.4-0.4 1.6 0.6 1.1 1.2 1.6 1.1 0.1 0.8 2.5-0.7 1.2 0.4 0.7 0.7-0.7 2.6z", "cx": 486.7, "cy": 413.7, "lx": 486.7, "ly": 413.7, "lSize": 3.6, "area": 63.0}, {"id": "srb", "name": "Sırbistan", "flag": "🇷🇸", "regime": "dem_rep", "color": "#b91c1c", "treasury": 620, "oil": 12, "tax": 52, "trade": 42, "portFee": 0, "army": 82, "upkeep": 36, "infraCost": 22, "foreignCost": 8, "stability": 72, "ports": false, "strait": false, "population": 6.6, "religion": "christian", "capital": "Belgrad", "path": "M1102 218.2l-1.1 1.4 0.7 2.4 2.8 2.7-1.8 2-0.6 2 0.6 0.8-0.7 0.8-2.4 0.2-1.7 0.3-0.3-0.5 0.6-0.7 0.4-1.6-0.7 0.1-1.1-1.2-0.9-0.3-0.8-1-1-0.4-0.8-0.9-0.9 0.4-0.5 2.1-1.2 0.4 0.4-0.5-2.1-1.3-1.7-0.7-0.9-0.9-1.4-1.1 1.1-0.3 0.5-2.9-2.7-2.5 1.1-2.8-1.9 0.1 1.7-2.4-1.7-1.8-1.5-2.5 3.7-1.6 3.2 0.3 3 2.4 0.8 2.1 3.2 1.4 0.7 2.6 3.1 1.9 1.5-1.4 1.3 0.7-1 1.1 1 1.1z", "lx": 1092.7, "ly": 218.3, "lSize": 3.6, "cx": 1092.7, "cy": 218.3, "area": 278.1}, {"id": "sr", "name": "Surinam", "capital": "Paramaribo", "flag": "🇸🇷", "color": "#7c3aed", "population": 8, "treasury": 379, "tax": 29, "trade": 26, "oil": 2, "portFee": 16, "army": 24, "upkeep": 5, "infraCost": 7, "foreignCost": 4, "stability": 70, "regime": "Cumhuriyet", "religion": "mixed", "strait": false, "path": "M681 464.9l-3.1 5.5 0.3 4.4 2.2 3.8-1.1 2.7-0.5 3-1.5 2.7-3.2-1.4-2.7 0.7-2.3-0.6-0.6 1.9 1 1.2-0.6 1.4-3.1-0.6-3.3-5.6-0.7-3.6-1.8 0-2.4-4.6 1.1-3.4-0.3-1.5 3.5-1.6 1-5.8 6.8 1.3 0.6-1.2 4.6-0.5 6.1 1.8z", "cx": 669.7, "cy": 475.4, "lx": 669.7, "ly": 475.4, "lSize": 3.6, "area": 427.0}, {"id": "svk", "name": "Slovakya", "flag": "🇸🇰", "regime": "dem_rep", "color": "#2563eb", "treasury": 740, "oil": 4, "tax": 58, "trade": 52, "portFee": 0, "army": 38, "upkeep": 17, "infraCost": 22, "foreignCost": 6, "stability": 82, "ports": false, "strait": false, "population": 5.4, "religion": "christian", "capital": "Bratislava", "path": "M1098.1 187.7l-1.2 1.7-0.7 2.5-1 0.6-5.5-1.9-1.6 0.4-1 1.5-2.3 0.8-0.6-0.4-2.3 0.9-1.9 0.2-0.3 1.3-4.1 0.7-1.9-0.6-2.7-1.7-0.7-2.1 0.3-0.8 0.6-1.4 2.2 0.1 1.6-0.6 0.1-0.6 0.9-0.3 0.2-1.4 1.1-0.3 0.7-1.1 1.5 0 0.3 0.4 1.9-0.9 2.7 2.2 2.8-1.3 2.4 0.6 3.5-0.9 5 2.4z", "lx": 1083.2, "ly": 190.0, "lSize": 3.6, "cx": 1083.2, "cy": 190.0, "area": 178.8}, {"id": "svn", "name": "Slovenya", "flag": "🇸🇮", "regime": "dem_rep", "color": "#0f766e", "treasury": 760, "oil": 4, "tax": 62, "trade": 58, "portFee": 18, "army": 30, "upkeep": 14, "infraCost": 20, "foreignCost": 6, "stability": 86, "ports": true, "strait": false, "population": 2.1, "religion": "christian", "capital": "Ljubljana", "path": "M1069.8 203.9l-3.9 1.7-0.3 2.5-1.7 0.7 0.1 1.7-2-0.1-1.8-1-0.8 1-3.6-0.2 1.1-0.5-1.4-2.7 0.4-3.1 4.2 0.5 2.4-1.5 4.4-0.1 0.9-1.1 0.8 0.1 1.2 2.1z", "lx": 1061.7, "ly": 206.3, "lSize": 3.6, "cx": 1061.7, "cy": 206.3, "area": 70.7}, {"id": "swe", "name": "İsveç", "flag": "🇸🇪", "regime": "monarchy", "color": "#2563eb", "treasury": 1960, "oil": 8, "tax": 132, "trade": 124, "portFee": 34, "army": 72, "upkeep": 34, "infraCost": 42, "foreignCost": 13, "stability": 91, "ports": true, "strait": false, "population": 10.5, "religion": "christian", "capital": "Stockholm", "path": "M1088.2 87l-7 1.6-3.5 3.9 1.3 3.5-6.2 4.5-7.8 5-2.1 8.1 3.7 4.1 4.8 3.3-3.3 6.6-4.6 1.4-0.6 10-2.1 5.7-5.7-0.6-2.2 4.8-5.5 0.3-1.9-5.7-4.5-6.9-4.2-8.4 1.8-3.4 3.4-4 0.8-6.9-3.1-2.9-1-7.7 2.4-5.4 4.3 0.1 1.3-2.2-1.8-2 5.7-7.9 3.4-6.1 2.3-3.9 4 0 0.6-3.1 8 0.9-0.1-3.6 2.6-0.2 6 2.7 7.2 3.7 1.8 8.5 1.8 2.2z", "lx": 1058.7, "ly": 106.7, "lSize": 3.8, "cx": 1058.7, "cy": 106.7, "area": 2012.6}, {"id": "sz", "name": "Esvatini", "capital": "Mbabane", "flag": "🇸🇿", "color": "#0ea5e9", "population": 17, "treasury": 383, "tax": 26, "trade": 25, "oil": 5, "portFee": 25, "army": 28, "upkeep": 6, "infraCost": 6, "foreignCost": 4, "stability": 75, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1161.7 667.7l0.6 2.9 0.3 2.9-1.4 2.8-3.2 0.7-3.1-3.5 0.1-2.2 1.7-2.4 0.6-1.9 1.7-0.4 2.7 1.1z", "cx": 1158.9, "cy": 671.9, "lx": 1158.9, "ly": 671.9, "lSize": 3.6, "area": 58.3}, {"id": "syr", "name": "Suriye", "flag": "🇸🇾", "regime": "theocracy", "color": "#7f1d1d", "treasury": 320, "oil": 22, "tax": 38, "trade": 18, "portFee": 10, "army": 95, "upkeep": 42, "infraCost": 20, "foreignCost": 5, "stability": 45, "ports": true, "strait": false, "population": 23.2, "religion": "sunni", "capital": "Şam", "path": "M1195 287.5l-9.7 6.9-6.3-2.6-0.1 0 0.6-1-0.4-2.6 0.9-3.5 2.7-2.5-1.2-2.5-2.5-0.3-1.1-4.9 1-2.7 1.3-1.4 1.2-1.4-0.2-3.5 1.9 1.2 5.6-1.8 3 1.2 4.4 0 5.7-2.4 2.9 0.1 5.9-1-2.1 4-2.7 1.6 1.2 4.7-1 7.7-11 6.7z", "lx": 1192.3, "ly": 277.1, "lSize": 3.6, "cx": 1192.3, "cy": 277.1, "area": 627.3}, {"id": "td", "name": "Çad", "capital": "Encemine", "flag": "🇹🇩", "color": "#06b6d4", "population": 29, "treasury": 527, "tax": 49, "trade": 42, "oil": 5, "portFee": 16, "army": 56, "upkeep": 12, "infraCost": 12, "foreignCost": 6, "stability": 76, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M1119.2 376.1l1.1 25.5-4.8-0.5-2.5 4.8-1.3 3.9 1.2 1.5-1.8 2 0.7 2.7-1.4 2.6-0.5 2.4 1.9-0.4 1.3 2.5 0.1 3.7 2.1 1.9 0 1.6-3.6 1.1-2.8 2.6-4 7-5.2 3-5.5-0.4-1.6 0.6 0.6 2.2-2.9 2.3-2.4 2.5-7.1 2.4-1.4-1.4-1-0.2-1 1.7-4.6 0.5 0.8-1.8-1.8-4.4-0.8-2.6-2.5-1.1-3.4-3.8 1.2-3 2.6 0.6 1.6-0.4 3.2 0-3.2-5.8 0.2-4.3-0.5-4.2-2.3-4.1 0.6-3.1-3.7-0.1 0-4.1-2.4-2.4 2.3-8.5 7-6 0.2-8.4 1.8-13 1.2-2.8-2.4-2.2-0.1-2-2.2-1.7-1.6-10 5.5-3.5 22.5 12.3 22.6 12.3z", "cx": 1090.5, "cy": 403.5, "lx": 1090.5, "ly": 403.5, "lSize": 5.3, "area": 3860.2}, {"id": "tg", "name": "Togo", "capital": "Lome", "flag": "🇹🇬", "color": "#2563eb", "population": 8, "treasury": 314, "tax": 29, "trade": 29, "oil": 6, "portFee": 28, "army": 35, "upkeep": 8, "infraCost": 7, "foreignCost": 4, "stability": 74, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M991.4 431.2l-0.7 3.4 1.7 1.9 2 2.2 0.2 3.2 1.2 1.3-0.3 14.8 1.4 4.4-4.5 1.4-1.3-2.3-1.5-4.1-0.5-3.2 1.3-5.7-1.4-2.4-0.6-5 0-4.7-2.3-3.3 0.4-2 4.9 0.1z", "cx": 992.0, "cy": 447.7, "lx": 992.0, "ly": 447.7, "lSize": 3.6, "area": 181.7}, {"id": "th", "name": "Tayland", "capital": "Bangkok", "flag": "🇹🇭", "color": "#3b82f6", "population": 72, "treasury": 980, "tax": 70, "trade": 76, "oil": 12, "portFee": 42, "army": 115, "upkeep": 25, "infraCost": 18, "foreignCost": 11, "stability": 71, "regime": "Cumhuriyet", "religion": "buddhist", "strait": false, "path": "M1577.5 410.2l-5.3-0.9-7.1 1.2-3.1 5.3 2.1 7.8-5.3-3-4.8 0.2 0.3-5.1-4.9 0 0.2 7.1-2.2 9.4-1.4 5.7 0.7 4.6 3.7 0.2 2.7 5.9 1.3 5.5 3.4 3.7 3.4 0.7 3.1 3.4-1.7 2.6-3.7 0.8-0.6-3.3-4.8-2.8-0.9 1.1-2.3-2.4-1.2-3.2-3.2-3.6-2.9-3.1-0.7 3.8-1.3-3.6 0.4-4 1.2-6.1 2.2-6.6 2.6-6-2.7-5.9-0.2-3-1-3.6-4.3-5.1-1.8-3.2 1.8-1.2 1.4-5.5-2.9-4.3-4.1-4.7-3.5-5.6 2.2-1.2 1.5-6.9 3.9-0.3 2.8-2.8 3-1.5 2.7 2 0.9 3.9 3.8 0.3-0.4 6.7 1 5.8 5.3-3.8 1.9 1.1 3.2-0.2 0.8-2.2 4.3 0.4 5 5.2 1.3 6.4 5.3 5.6 0.4 5.4-1.5 2.9z", "cx": 1553.0, "cy": 405.5, "lx": 1553.0, "ly": 405.5, "lSize": 3.6, "area": 1546.0}, {"id": "tj", "name": "Tacikistan", "capital": "Duşanbe", "flag": "🇹🇯", "color": "#e11d48", "population": 11, "treasury": 326, "tax": 31, "trade": 27, "oil": 0, "portFee": 12, "army": 26, "upkeep": 6, "infraCost": 8, "foreignCost": 4, "stability": 80, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M1357 243.6l-1.4 1.9-6-1 0.6 3.6 5.5-0.5 7.1 2.1 9.6-1 3.1 6 1.5-0.7 3.7 1.5 0.5 2.5 1.8 3.6-5.4 0-3.8-0.5-2.5 2.9-2.2 0.6-1.5 1.4-2.7-2.1-0.9-5.4-1.7-0.3 0.1-2-3.3-1.4-1.7 2.2 0.2 2.6-0.6 0.9-3.2-0.1-0.9 2.9-2.1-1.2-3.4 2-1.8-0.7 1.3-6.5-2.4-4.8-4.2-1.5 0.6-2.8 4.4 0.3 1.5-3.5 0.5-4.1 6.5-1.5-0.2 3 1.3 1.7 2.1-0.1z", "cx": 1360.1, "cy": 254.2, "lx": 1360.1, "ly": 254.2, "lSize": 3.6, "area": 480.7}, {"id": "tm", "name": "Türkmenistan", "capital": "Aşkabat", "flag": "🇹🇲", "color": "#14b8a6", "population": 12, "treasury": 504, "tax": 32, "trade": 34, "oil": 5, "portFee": 24, "army": 41, "upkeep": 9, "infraCost": 8, "foreignCost": 5, "stability": 78, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M1338.3 262l-1.6-0.2-2.9-1.7-0.3 2.2-4.2 1.3 0.2 5.1-2.6 2-4 0.9-0.4 2.9-3.9 0.9-5.9-2.5-1.7-5.3-4-0.3-7.3-5.6-4.3-0.7-6.6-3.3-3.9-0.6-2 1.2-3.6-0.2-3 3.7-4.4 1.2-1.9-4.5-0.6-6.7-4.6-2.2 0.4-4.3-3.5-0.4-0.1-5.4 5.3 1.6 4.1-2-4.7-3.9-2.4-3.6-3.8 1.6 0.6 4.7-2.6-4.1 1.8-2.2 5.6-1.3 3.9 1.8 4.8 5 2.6-0.3 5.9-0.1-1.7-3.2 3.8-2.2 3.4-3.7 7.9 3.4 1.9 5 2.3 1.3 5.5-0.3 2.1 1.2 4.3 6.6 7.1 4.4 4.2 3 6.3 3.1 7.7 2.8 0.8 3.9z", "cx": 1297.6, "cy": 251.0, "lx": 1297.6, "ly": 251.0, "lSize": 3.6, "area": 1678.1}, {"id": "tl", "name": "Doğu Timor", "capital": "Dili", "flag": "🇹🇱", "color": "#059669", "population": 18, "treasury": 324, "tax": 27, "trade": 29, "oil": 3, "portFee": 20, "army": 25, "upkeep": 6, "infraCost": 7, "foreignCost": 4, "stability": 68, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1692.7 562.1l0.1-1.9-0.5-1.3 0.8-1.5 4.9-1.4 4-0.3 1.8-0.8 2.1 0.8-2.2 1.8-6.1 2.8-4.9 1.8z", "cx": 1698.0, "cy": 558.1, "lx": 1698.0, "ly": 558.1, "lSize": 3.6, "area": 43.9}, {"id": "tn", "name": "Tunus", "capital": "Tunus", "flag": "🇹🇳", "color": "#64748b", "population": 10, "treasury": 434, "tax": 28, "trade": 21, "oil": 6, "portFee": 26, "army": 27, "upkeep": 6, "infraCost": 7, "foreignCost": 3, "stability": 72, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M1048.2 289.1l-0.1 4.9-2.6 1.8-1.6 2.1-3.6 2.5 0.6 2.6-0.4 2.8-2.6 1.4-2.6-11.5-3.4-2.6-0.1-1.5-4.5-3.9-0.6-4.8 3.2-3.6 1.1-5.3-1-6.1 1-3.3 5.7-2.5 3.7 0.7 0 3.3 4.4-2.4 0.4 1.2-2.5 3.2 0.1 2.9 1.9 1.6-0.5 5.6-3.5 3.2 1.2 3.5 2.8 0.1 1.4 3.1 2.1 1z", "cx": 1037.5, "cy": 282.5, "lx": 1037.5, "ly": 282.5, "lSize": 3.6, "area": 526.4}, {"id": "tur", "name": "Türkiye", "flag": "🇹🇷", "regime": "pres", "color": "#dc2626", "treasury": 1200, "oil": 25, "tax": 115, "trade": 75, "portFee": 70, "army": 185, "upkeep": 85, "infraCost": 45, "foreignCost": 15, "stability": 82, "ports": true, "strait": true, "population": 87.5, "religion": "sunni", "capital": "Ankara", "path": "M 1201.7 235.3 1207.2 235 1212.8 238.2 1214.1 240.4 1214.2 243.5 1218.4 245.1 1220.8 246.9 1217.5 248.8 1220.4 256.1 1219.7 258.1 1223.5 263.2 1221.1 264.3 1219 262.7 1212.7 261.8 1210.6 262.8 1204.7 263.8 1201.8 263.7 1196.1 266.1 1191.7 266.1 1188.7 264.9 1183.1 266.7 1181.2 265.5 1181.4 269 1180.2 270.4 1178.9 271.8 1176.6 268.9 1178.3 266.5 1175.1 267.1 1170.5 265.6 1167.3 269.3 1159.3 270 1154.6 266.6 1148.9 266.4 1147.9 269 1144.3 269.8 1138.9 266.4 1133.1 266.5 1129.3 260.1 1125.1 256.6 1127.1 251.6 1123.5 248.5 1128.6 242.4 1136.6 242.2 1138.2 237.3 1148.2 238.2 1153.8 234.1 1159.6 232.3 1168.1 232.1 1177.9 236.6 1185.8 239.1 1191.6 238.1 1196.2 238.7 1201.7 235.3 Z M 1121.9 239.9 1123.1 239.2 1124.2 235.2 1121.5 233.5 1126.5 231.5 1131.1 232.3 1132 234.8 1136.8 236.8 1136.1 238.4 1129.9 238.7 1127.9 240.7 1124 244.1 1122 241.2 1121.9 239.9 Z", "lx": 1172.1, "ly": 251.6, "lSize": 4.5, "stName": "İstanbul / Çanakkale Boğazı", "cx": 1172.1, "cy": 251.6, "area": 2786.9}, {"id": "tw", "name": "Tayvan", "capital": "Taipei", "flag": "🇹🇼", "color": "#14b8a6", "population": 10, "treasury": 436, "tax": 31, "trade": 24, "oil": 5, "portFee": 24, "army": 37, "upkeep": 8, "infraCost": 8, "foreignCost": 3, "stability": 64, "regime": "Cumhuriyet", "religion": "buddhist", "strait": false, "path": "M1657.9 355.5l-1.4 5.3-4-5.5-1.5-4.7 1.9-6.3 3.3-4.9 3 1.9-0.1 3.9-1.2 10.3z", "cx": 1655.5, "cy": 349.4, "lx": 1655.5, "ly": 349.4, "lSize": 3.6, "area": 108.5}, {"id": "tz", "name": "Tanzanya", "capital": "Dodoma", "flag": "🇹🇿", "color": "#3b82f6", "population": 17, "treasury": 547, "tax": 38, "trade": 30, "oil": 6, "portFee": 27, "army": 40, "upkeep": 9, "infraCost": 10, "foreignCost": 4, "stability": 65, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1167 508.4l-0.2 3.9-1.1 4.5 1.6 2.5 2.5-1.5 3.3-0.4 0.7 0.8 3.3-1.6-2.3-2.2 1.9-2.9 2.8-2.9 20.5 13.1 0.3 3.7 8.1 6.4-2.8 8 0.3 3.6 3.5 2.3 0.2 1.7-1.7 3.9 0.3 1.9-0.4 3.1 1.8 4 2.2 6.4 2 1.4-4.6 3.7-6.2 2.5-3.4-0.1-2.1 1.9-3.9 0.2-1.5 0.8-6.7-1.8-2.2 0.2 0.1-0.1-1.8-2.4-0.3-6.8-2.9-3.4-0.4 1.2-1-1.7-5.5-1.2-3.2-1.9-3.6-1.1-2.2-1.1-0.3-0.2-2.7-6.6-0.4-3.9-4.5-4.4 1.4-2.4-1.1-2.6 0.2-2.7-1-0.9 0.3-2.8 0.6-0.1 2-2.3 2.3-3.4 1.4-1.3 0-2.1-1.2-1.5-0.3-2.5 1.6-0.8 0.3-3.8-2.2-3.6 2-0.8 6.2 0.1z", "cx": 1183.8, "cy": 542.9, "lx": 1183.8, "ly": 542.9, "lSize": 4.3, "area": 2611.1}, {"id": "ug", "name": "Uganda", "capital": "Kampala", "flag": "🇺🇬", "color": "#06b6d4", "population": 12, "treasury": 476, "tax": 37, "trade": 22, "oil": 4, "portFee": 22, "army": 40, "upkeep": 9, "infraCost": 9, "foreignCost": 3, "stability": 76, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1179 474.5l2.7 4.5 0.7 3.2 2.6 7.4-2.1 4.7-2.8 4.2-1.6 2.6 0 0.3-0.2-0.4-3-1.3-2.4 1.6-3.6 0.9-2.6 3.7 0.3 2.5-6.2-0.1-2 0.8-3.4 2-1.4-0.7 0.1-4.8 1.3-2.5 0.3-5.1 1.2-3 2.2-3.3 2.1-1.8 1.9-2.2-2.3-0.9 0.3-7.5 2.3-1.8 3.6 1.5 4.5-1.5 4 0 3.5-3z", "cx": 1169.4, "cy": 492.2, "lx": 1169.4, "ly": 492.2, "lSize": 3.6, "area": 649.9}, {"id": "ukr", "name": "Ukrayna", "flag": "🇺🇦", "regime": "dem_rep", "color": "#eab308", "treasury": 640, "oil": 25, "tax": 62, "trade": 45, "portFee": 28, "army": 165, "upkeep": 72, "infraCost": 28, "foreignCost": 12, "stability": 58, "ports": true, "strait": false, "population": 37.0, "religion": "christian", "capital": "Kiev", "path": "M1157.2 174.6l2.3 2.7 0.1 1.2 6.7 2.2 3.6-1 3.6 2.9 2.9-0.1 7.7 2 0.4 1.9-1.3 3.2 1.8 3.5-0.3 2.1-4.8 0.4-2.2 1.8 0.4 2.7-3.9 0.5-3 2.1-4.6 0.3-4 2.4 1 3.9 2.8 1.5 5.1-0.4-0.6 2.3-5.4 1.1-6.3 3.6-3.1-1.3 0.7-2.9-5.9-1.9 0.7-1.2 4.6-2.1-1.7-1.4-8.1-1.6-0.8-2.4-4.5 0.8-1.3 3.5-3.3 4.6-2.4-1.1-2.3 1.1-2.4-1.2 1.2-0.7 0.6-2.1 1.1-2.1-0.6-1.1 1-0.5 0.6 0.9 3 0.2 1.3-0.5-1-0.6 0.2-1-2-1.6-1.1-2.6-2-1 0.1-2.1-2.6-1.7-2-0.3-4-1.9-3.2 0.6-1.1 0.9-2.1 0-1 1.5-3.6 0.6-1.6 1-2.5-1.6-3.2 0-3.2-0.7-2 1.4-0.5-1.7-3-1.7 0.7-2.5 1.2-1.7 1.1 0.4-1.6-2.8 3.8-5.2 2.3-0.7 0.3-1.7-3.2-5.4 2.3-0.3 2.4-1.6 3.8-0.2 4.9 0.5 5.7 1.5 3.9 0.1 1.9 0.9 1.7-1.1 1.5 1.5 4.3-0.3 2.1 0.6-0.3-3.1 1.3-1.4 4.1-0.3 1.8 0.2 1-1.4 1.5 0.3 4.9-0.6 3.8 3.5-0.9 1.3 0.8 1.9 3.9 0.3z", "lx": 1142.0, "ly": 188.7, "lSize": 4.1, "cx": 1142.0, "cy": 188.7, "area": 2283.6}, {"id": "uy", "name": "Uruguay", "capital": "Montevideo", "flag": "🇺🇾", "color": "#10b981", "population": 9, "treasury": 423, "tax": 36, "trade": 25, "oil": 6, "portFee": 28, "army": 27, "upkeep": 6, "infraCost": 9, "foreignCost": 4, "stability": 80, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M699.7 718.6l-1.6 4.1-5.4 3.5-4.2-1.3-2.8 0.7-5.5-2.7-3.6 0.2-3.9-3.6-0.4-4.1 0.9-1.4-1.2-6.4 0.4-6.6 0.5-5.2 3.4-0.7 6.3 5 1.9-0.2 6.3 4.1 4.8 3.6 3.8 4.3-1.8 3.1 2.1 3.6z", "cx": 684.4, "cy": 712.3, "lx": 684.4, "ly": 712.3, "lSize": 3.6, "area": 590.5}, {"id": "uz", "name": "Özbekistan", "capital": "Taşkent", "flag": "🇺🇿", "color": "#8b5cf6", "population": 36, "treasury": 620, "tax": 42, "trade": 38, "oil": 22, "portFee": 4, "army": 70, "upkeep": 15, "infraCost": 10, "foreignCost": 5, "stability": 74, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M1352.7 230.7l1.7 0.6-3 4.1 4.6 2.4 3.2-1.6 7.2 3.4-5.3 4.6-4.1-0.6-2.1 0.1-1.3-1.7 0.2-3-6.5 1.5-0.5 4.1-1.5 3.5-4.4-0.3-0.6 2.8 4.2 1.5 2.4 4.8-1.3 6.5-4.3-1.4-3 0-0.8-3.9-7.7-2.8-6.3-3.1-4.2-3-7.1-4.4-4.3-6.6-2.1-1.2-5.5 0.3-2.3-1.3-1.9-5-7.9-3.4-3.4 3.7-3.8 2.2 1.7 3.2-5.9 0.1-6.2-23.4 12-3.7 1.1 0.5 9.2 4.5 4.8 2.4 6.6 5.7 5.7-0.9 8.6-0.5 7.6 4.6 1.5 6.4 2.6 0.1 2.5 5.2 6.7 0.2 2.3 3 2 0 0.9-4.6 5.4-4.4 2.6-1.2z", "cx": 1313.9, "cy": 234.1, "lx": 1313.9, "ly": 234.1, "lSize": 3.6, "area": 1645.5}, {"id": "ve", "name": "Venezuela", "capital": "Karakas", "flag": "🇻🇪", "color": "#0ea5e9", "population": 28, "treasury": 420, "tax": 30, "trade": 26, "oil": 98, "portFee": 20, "army": 75, "upkeep": 17, "infraCost": 8, "foreignCost": 4, "stability": 48, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M648.7 448.1l-4.7 3.8-0.5 2.3 1.8 2.4-1.4 1.2-3.5 1 0 3-1.6 1.8 3.7 4.8 0.7 1.8-2.1 2.5-6.4 2.4-4.1 1-1.7 1.5-4.5-1.6-4.1-0.8-1.1 0.6 2.5 1.6-0.3 4.3 0.7 4.1 4.8 0.5 0.3 1.4-4.1 1.8-0.7 2.7-2.4 1.1-4.2 1.5-1.1 2-4.4 0.4-3.1-3.4-1.6-6.4-1.5-2.3-2-1.4 2.9-3.2-0.2-1.4-1.5-1.9-1.1-4.3 0.6-4.6 1.3-2.2 1.2-3.4-2-1.1-3.2 0.7-4.1-0.3-2.3 0.7-3.8-5.6-3.3-0.8-7.3 0.6-1.2-2.2-1.4-0.5-0.1-1.4 0.7-2.4-0.3-2.5-1.2-1.5-0.6-2.9-2.9-0.4 1.8-3.8 0.9-4.6 1.8-2.4 2.3-1.8 1.6-3.2 3.7-1.1-0.2 1.5-3.4 0.8 1.7 2.9-0.3 3.4-2.7 3.7 1.9 5.1 2.5-0.4 1.5-4.7-1.7-2.2 0-4.9 7.2-2.6-0.6-3 2.1-2.1 1.7 4.6 4 0.1 3.4 3.5 0.2 2.2 5 0 6.1-0.6 3.1 2.8 4.2 0.8 3.3-2 0.1-1.6 7.1-0.4 6.7-0.1-4.9 1.9 1.8 3.1 4.5 0.4 4.2 3.2 0.7 5.1 2.9-0.1 2.2 1.5z", "cx": 612.3, "cy": 455.9, "lx": 612.3, "ly": 455.9, "lSize": 4.4, "area": 2703.3}, {"id": "vn", "name": "Vietnam", "capital": "Hanoi", "flag": "🇻🇳", "color": "#3b82f6", "population": 100, "treasury": 900, "tax": 64, "trade": 72, "oil": 18, "portFee": 40, "army": 140, "upkeep": 30, "infraCost": 16, "foreignCost": 10, "stability": 76, "regime": "Cumhuriyet", "religion": "buddhist", "strait": false, "path": "M1586.5 363.5l-6.5 5.4-3.7 6.1-0.6 4.5 5.3 6.7 6.5 8.4 5.7 4 4.1 5.1 4 11.9 0.4 11.3-4.3 4.2-6.1 4.2-4.2 5.3-6.6 6-2.3-4.1 1.2-4.4-4.4-3.6 4.6-2.6 5.9-0.5-2.8-3.8 9-5-0.1-7.7-1.8-4.3 0.2-6.4-2-4.5-4.9-4.5-4.4-5.6-5.7-7.6-7.3-3.9 1.2-2.3 3.3-1.7-3-5.6-6.8 0-3.5-5.8-4-5.1 2.7-1.6 4.4 0.1 5.3-0.8 4.1-3.4 3.1 2.4 5.3 1.2-0.3 3.7 3.1 2.6 5.9 1.7z", "cx": 1581.1, "cy": 395.0, "lx": 1581.1, "ly": 395.0, "lSize": 3.6, "area": 1023.6}, {"id": "yem", "name": "Yemen", "flag": "🇾🇪", "regime": "theocracy", "color": "#991b1b", "treasury": 220, "oil": 18, "tax": 25, "trade": 14, "portFee": 18, "army": 65, "upkeep": 28, "infraCost": 12, "foreignCost": 4, "stability": 38, "ports": true, "strait": true, "population": 34.0, "religion": "sunni", "capital": "Sana", "path": "M1283.8 394.9l-4 1.7-0.9 2.9 0 2.2-5.4 2.7-8.8 3-4.7 4.5-2.5 0.4-1.7-0.4-3.2 2.7-3.5 1.2-4.7 0.3-1.4 0.4-1.1 1.7-1.5 0.5-0.8 1.6-2.8-0.2-1.7 0.9-4-0.3-1.6-3.8 0-3.5-1-1.9-1.3-4.7-1.8-2.6 1.1-0.4-0.7-2.9 0.6-1.2-0.4-2.8 2.4-2.1-0.8-2.7 1.3-3.1 2.4 1.6 1.5-0.6 6.4-0.1 1.1 0.6 5.5 0.7 2.1-0.3 1.5 2.1 2.6-1.1 3.5-6.7 5-2.9 15.9-2.5 5.2 10.6 2.2 4.5z", "lx": 1252.8, "ly": 399.7, "lSize": 3.6, "stName": "Babülmendep Boğazı", "cx": 1252.8, "cy": 399.7, "area": 1385.4}, {"id": "zm", "name": "Zambiya", "capital": "Lusaka", "flag": "🇿🇲", "color": "#eab308", "population": 26, "treasury": 498, "tax": 38, "trade": 33, "oil": 6, "portFee": 28, "army": 39, "upkeep": 9, "infraCost": 10, "foreignCost": 5, "stability": 78, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1162.1 556.8l0.3 0.2 2.2 1.1 3.6 1.1 3.2 1.9 2.6 2.9 1.3 5.4-1 1.7-1.3 5.2 0.9 5.4-1.8 2.2-2 6 2.9 1.6-17.2 5.3 0.4 4.6-4.3 0.9-3.3 2.5-0.8 2.2-2 0.6-5.1 5.2-3.2 4.2-1.9 0.1-1.8-0.7-6.2-0.7-1-0.5 0-0.5-2.2-1.5-3.6-0.3-4.6 1.4-3.6-4-3.6-5.2 0.8-20.5 11.7 0.1-0.4-2.2 0.9-2.4-0.9-3 0.7-3.1-0.6-2 1.9 0.1 0.3 2 2.7-0.1 3.5 0.6 1.9 2.9 4.4 0.9 3.5-2 1.2 3.3 4.3 0.9 2 2.8 2.2 3.5 4.3 0-0.2-6.9-1.6 1.2-3.9-2.5-1.5-1.2 0.9-6.4 1.1-7.6-1.2-2.8 1.7-4.1 1.5-0.8 7.7-1.1 0.9 0.3-0.3 1.4 1.9 0.5 1.2 1.3 1-0.3-0.5-1.1z", "cx": 1142.3, "cy": 587.9, "lx": 1142.3, "ly": 587.9, "lSize": 4.0, "area": 2261.5}, {"id": "zw", "name": "Zimbabve", "capital": "Harare", "flag": "🇿🇼", "color": "#f59e0b", "population": 12, "treasury": 358, "tax": 32, "trade": 24, "oil": 1, "portFee": 14, "army": 32, "upkeep": 7, "infraCost": 8, "foreignCost": 3, "stability": 60, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1159.4 644.7l-2.9-0.7-1.9 0.8-2.7-1.1-2.2 0-3.4-2.9-4.3-1-1.5-4.1 0.1-2.3-2.3-0.7-6.1-7-1.6-3.7-1.1-1.2-1.9-5.1 6.2 0.7 1.8 0.7 1.9-0.1 3.2-4.2 5.1-5.2 2-0.6 0.8-2.2 3.3-2.5 4.3-0.9 0.2 2.4 4.7-0.1 2.6 1.3 1.1 1.6 2.7 0.5 2.8 2-0.4 8.2-1.3 4.4-0.4 4.8 0.8 1.9-0.9 3.8-0.8 0.6-1.7 4.6-6.2 7.3z", "cx": 1152.5, "cy": 623.2, "lx": 1152.5, "ly": 623.2, "lSize": 3.6, "area": 1157.2}, {"id": "so", "name": "Somali", "capital": "Mogadişu", "flag": "🇸🇴", "color": "#06b6d4", "population": 19, "treasury": 523, "tax": 40, "trade": 33, "oil": 0, "portFee": 13, "army": 41, "upkeep": 9, "infraCost": 10, "foreignCost": 5, "stability": 69, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M1222.1 512.6l-3.3-5.3-0.2-23.4 4.9-7.2 1.5-2.1 3.6-0.1 5-4.5 7.3-0.3 15.6-19.3-4.8 0.1-18.7-7.6-2.2-2.3-2.2-3.1-2.2-3.6 1.2-2.2 1.9-3.5 1.9 1.2 1.2 2.7 2.7 2.7 2.8 0 5.2-1.7 6.1-0.7 4.9-2 2.8-0.4 2-1.2 3.2-0.2 1.8-0.2 2.5-0.9 3-0.7 2.5-2.2 2.2 0 0.2 1.8-0.4 3.7 0.2 3.4-1.1 2.3-1.4 7-2.4 7.1-3.3 8.2-4.6 9.4-4.7 7.2-6.6 8.8-5.6 5.2-8.4 6.4-5.3 4.8-6.2 7.8-1.3 3.4-1.3 1.5z", "cx": 1245.7, "cy": 463.0, "lx": 1245.7, "ly": 463.0, "lSize": 3.7, "area": 1938.0}, {"id": "xkx", "name": "Kosova", "flag": "🇽🇰", "regime": "dem_rep", "color": "#2563eb", "treasury": 260, "oil": 2, "tax": 20, "trade": 16, "portFee": 0, "army": 20, "upkeep": 9, "infraCost": 9, "foreignCost": 3, "stability": 66, "ports": false, "strait": false, "population": 1.6, "religion": "sunni", "capital": "Priştine", "path": "M1097.8 230.8l-1.2 0.3-2.9 1-0.1 1.3-0.7-0.1-0.6-2.3-1.3-0.7-1.2-1.7 0.8-1.4 1.2-0.4 0.5-2.1 0.9-0.4 0.8 0.9 1 0.4 0.8 1 0.9 0.3 1.1 1.2 0.7-0.1-0.4 1.6-0.6 0.7 0.3 0.5z", "lx": 1094.0, "ly": 228.7, "lSize": 3.6, "cx": 1094.0, "cy": 228.7, "area": 40.5}, {"id": "za", "name": "Güney Afrika", "capital": "Pretoria", "flag": "🇿🇦", "color": "#f59e0b", "population": 60, "treasury": 860, "tax": 68, "trade": 62, "oil": 8, "portFee": 38, "army": 80, "upkeep": 19, "infraCost": 17, "foreignCost": 9, "stability": 62, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1159.4 644.7l2.2 9 1.1 4.6-1.4 7.1 0.4 2.3-2.7-1.1-1.7 0.4-0.6 1.9-1.7 2.4-0.1 2.2 3.1 3.5 3.2-0.7 1.4-2.8 4.1 0-1.7 4.7-1 5.3-1.7 2.9-4 3.3-1.1 0.9-2.6 3.3-1.8 3.3-3.5 4.6-6.7 6.6-4.1 3.8-4.3 3-5.9 2.4-2.7 0.4-0.9 1.8-3.2-1-2.7 1.2-5.7-1.2-3.3 0.8-2.2-0.4-5.8 2.6-4.6 1-3.5 2.4-2.4 0.2-2.1-2.3-1.8-0.1-2.2-2.9-0.3 0.9-0.6-1.7 0.3-3.8-1.5-4.3 1.8-1.2 0.1-4.9-3.3-6-2.4-5.4 0-0.1-3.6-8.3 2.8-3.2 2 1.8 0.8 2.7 2.5 0.5 3.4 1.2 2.9-0.5 5-3.3 1.1-23.7 1.4 1 3 6.1-0.6 3.9 1.1 2.3 4-0.7 2.8-2.9 2.7-1.9 1.5-3.1 2.8-1.4 2.3 0.7 2.5 1.8 4.5 0.3 3.6-1.4 0.6-2 1.2-3.1 3-0.5 1.8-2.4 2-4.3 5.2-4.8 8.1-4.7 2.2 0 2.7 1.1 1.9-0.8 2.9 0.7z m-20.3 53.2l1.1-2 3.1-1 1.1-2.1 1.9-3.1-1.7-2-2.2-2-2.7 1.4-3.1 2.5-3.2 4 3.7 5 2-0.7z", "cx": 1123.6, "cy": 687.6, "lx": 1123.6, "ly": 687.6, "lSize": 5.5, "area": 4128.1}, {"id": "new_zealan", "name": "Yeni Zelanda", "capital": "Wellington", "flag": "🇳🇿", "color": "#7c3aed", "population": 23, "treasury": 374, "tax": 33, "trade": 32, "oil": 4, "portFee": 22, "army": 29, "upkeep": 6, "infraCost": 8, "foreignCost": 4, "stability": 70, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 1886.2 764.4 1885.4 767 1891 764.4 1890.5 767.1 1888.4 769.8 1884.2 772.7 1877.1 777.4 1872.4 780 1871.8 783 1867.8 783.1 1861.5 785.5 1856.8 789.6 1848.6 796 1842.3 798.8 1838.3 800.6 1833.7 800.5 1832.2 798.4 1827.1 798 1828.1 795.6 1834.6 791 1846 784.7 1850.3 783.5 1855.9 781.1 1862.9 777.8 1868.6 774.5 1874.6 769.8 1877.7 768.2 1881.2 764.6 1887 761.7 1886.2 764.4 Z M 1915.2 733.9 1914.8 740.7 1917.7 736.3 1919 738.1 1916.6 742.9 1919.5 745 1922.7 745.5 1927.4 743.1 1929.6 743.8 1924.4 749.5 1920.2 753.2 1916.3 753.1 1913.5 755 1912 757.8 1910.4 758.9 1905.8 762.4 1899.9 766.7 1893.9 769.3 1894.4 767.6 1892.9 766.7 1899.8 761.5 1900.7 757.9 1896.9 755.4 1898.7 753.1 1904 750.9 1908.2 745.9 1910.7 741.8 1911.3 737.5 1912.1 736.4 1911.2 733.7 1910.5 728.1 1910.9 723.5 1913.1 723 1914 726.6 1917.2 728.2 1915.2 733.9 Z", "cx": 1858.2, "cy": 783.7, "lx": 1858.2, "ly": 783.7, "lSize": 3.6, "area": 989.1}, {"id": "chile", "name": "Şili", "capital": "Santiago", "flag": "🇨🇱", "color": "#ec4899", "population": 20, "treasury": 900, "tax": 66, "trade": 64, "oil": 6, "portFee": 38, "army": 68, "upkeep": 16, "infraCost": 16, "foreignCost": 9, "stability": 77, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 655.1 837.9 661.1 851.5 666.1 851.5 669.1 851.7 668.6 854.1 665.4 856 663 855.8 659.9 855.3 655.7 853.5 650.3 852.6 642.8 849.2 636.4 846 626.6 839.1 631.2 840.4 639.8 844.5 647.1 846.7 648.3 843.9 648 839.7 651.4 837.1 655.1 837.9 Z M 614.4 647.8 615.3 649.4 614.1 656.1 608.5 659.2 610.1 669.9 609.3 672 611.3 674.5 608 678.5 605.4 684.5 604.5 690.4 606.2 696.6 604.1 703.2 609 714.3 610.6 715.5 612 721.4 610.4 727.6 611.8 733 608.8 737.2 610.4 743 613.7 749.3 611.2 751.6 611.4 757.3 612.2 763.8 615.5 771.6 613.8 772.9 617.5 780.2 620.6 782.6 619.8 785.3 622.6 786.5 624 788.9 622.2 790.1 624 793.8 625.1 802.1 624.4 807.5 626.2 810.7 626.1 814.6 623.4 817.4 626.5 823.9 629.1 826.2 632.2 825.8 634.1 830.4 637.6 834 649.7 834.8 654.6 835.8 650.3 835.8 648.6 837.3 645.2 839.5 646.9 845.2 645 845.3 638.7 843.4 631.2 839.1 623.6 835.6 620.4 831.7 620.1 828.1 615.9 823.9 610.9 813.3 610.7 807.3 614.1 802.5 605.8 800.6 608.5 795.1 606.5 784.6 613 786.8 611.2 773.7 607.2 772 608.2 779.9 604.7 779 603.2 770 601.2 758.2 602.3 753.8 599 747.6 596.6 740.4 598.8 740.1 599.4 729.8 600.6 719.5 600.7 710 597.4 700.3 598 695 595.9 687.1 597.7 679.3 596.8 666.9 596.8 653.5 596.9 639.2 595.4 628.7 593.3 619.6 596.1 618 597.2 614.7 600.4 619.1 601.6 623.7 604.8 626.4 603.7 632.6 607.4 639.8 610.5 648.7 614.4 647.8 Z", "cx": 610.5, "cy": 737.2, "lx": 610.5, "ly": 737.2, "lSize": 4.5, "area": 2842.7}, {"id": "nld", "name": "Hollanda", "flag": "🇳🇱", "regime": "monarchy", "color": "#ea580c", "treasury": 2180, "oil": 22, "tax": 142, "trade": 158, "portFee": 56, "army": 68, "upkeep": 32, "infraCost": 44, "foreignCost": 14, "stability": 91, "ports": true, "strait": false, "population": 17.8, "religion": "christian", "capital": "Amsterdam", "path": "M1016.5 177.1l-2.8-1.5-3.1-2.7-4.5 1.3-3.6-0.5 2.5-1.7 4-9 6.5-2.6 4 0.2 0.9 2.1-0.9 5.6-1.2 2.3-2.9 0 1.1 6.5z M602 424.6l-0.2 0-0.1-0.5 0.1-0.3-0.1-0.3-0.4-0.1-0.3-0.3 0.1-0.3 1.2 0.6-0.1 0.2 0 0.4-0.2 0.2 0 0.4z", "lx": 1013.0, "ly": 167.9, "lSize": 3.6, "cx": 1013.0, "cy": 167.9, "area": 157.1}, {"id": "prt", "name": "Portekiz", "flag": "🇵🇹", "regime": "dem_rep", "color": "#16a34a", "treasury": 1120, "oil": 4, "tax": 82, "trade": 74, "portFee": 36, "army": 58, "upkeep": 26, "infraCost": 28, "foreignCost": 9, "stability": 85, "ports": true, "strait": false, "population": 10.4, "religion": "christian", "capital": "Lizbon", "path": "M946.9 263.7l-2.2 1.6-2.8-0.9-2.7 0.7 0.9-5-0.3-3.9-2.4-0.6-1.1-2.4 0.5-4.2 2.2-2.3 0.5-2.6 1.2-3.8 0-2.7-0.9-2.3-0.2-2.2 1.9-1.6 2.2-0.9 1.2 3.1 3 0 0.9-0.8 3.1 0.2 1.3 3.2-2.4 1.7-0.3 5-0.8 0.9-0.3 3.1-2.3 0.5 2 3.8-1.6 4.2 1.8 1.9-0.8 1.7-2 2.4 0.4 2.2z", "lx": 944.2, "ly": 247.5, "lSize": 3.6, "cx": 944.2, "cy": 247.5, "area": 327.7}, {"id": "rus", "name": "Rusya", "flag": "🇷🇺", "regime": "pres", "color": "#991b1b", "treasury": 2250, "oil": 240, "tax": 155, "trade": 95, "portFee": 55, "army": 260, "upkeep": 115, "infraCost": 65, "foreignCost": 25, "stability": 68, "ports": true, "strait": false, "population": 144.0, "religion": "christian", "capital": "Moskova", "path": "M 1689.5 177.4 1703.2 188.4 1694.3 186.4 1698 195.4 1707.6 201.8 1710.6 206.2 1704.1 202.4 1704.2 207.3 1699.5 202 1695.7 195.9 1690.1 189.2 1687.7 184.4 1681.3 176.2 1673.3 170.1 1666.5 161.7 1668.4 158.9 1664 156.1 1665.3 155.2 1670.2 159.2 1677.1 165.1 1682.3 171.2 1689.5 177.4 Z M 1094.6 155.4 1085.8 155.5 1079.9 154.8 1080.6 152.2 1086.9 150.2 1092 151.3 1094.2 152.2 1094 153.9 1094.6 155.4 Z M 1548.4 48.2 1542.5 48.3 1533.6 47.7 1532.6 47.4 1533.3 45.4 1537.5 44.9 1545.9 46.9 1548.4 48.2 Z M 1561 38.7 1559.9 40.7 1553 40.3 1542.7 38.3 1540.9 36.7 1549.2 37.4 1561 38.7 Z M 1535.5 36.3 1538.6 40.1 1524.3 39.9 1519.7 41.1 1507.2 37.8 1503.8 34.4 1507.3 33.5 1517.5 33.7 1535.5 36.3 Z M 1218.8 61.3 1216.6 61.7 1203.1 61 1200.8 58.7 1192.9 57.3 1190.9 54.4 1194.4 53.3 1192.8 50.5 1198.2 46.1 1194.2 45.5 1200.9 41 1198.4 38.7 1205.2 36.1 1215.5 32.9 1227.2 32 1232.2 30.2 1238.9 29.6 1243.1 31.5 1241.8 33 1230.4 35.5 1220.5 37.8 1211.8 42.6 1209 47.6 1205.7 52.6 1208.8 56.9 1218.8 61.3 Z M 1661.7 231 1660.3 229.9 1658.4 226.6 1660.9 226.5 1657 219 1652.3 213.6 1655.2 211.4 1662.1 212.5 1661.5 206.3 1658.7 199.5 1659 197.2 1657.7 191.5 1650.8 193.4 1648.2 195.8 1640.6 195.8 1634.6 190 1625.6 185.5 1615.6 183.5 1609.4 177.5 1604.9 173.7 1601.1 171 1593.4 164.8 1587.4 162.6 1578.8 160.7 1572.6 160.9 1567.5 162 1565.8 165.1 1569.5 166.5 1572 169.9 1570.7 171.9 1570.9 178.4 1572.8 181.2 1568.4 185.1 1561 182.7 1555.4 183.3 1551.5 181.2 1548.1 180.5 1543.7 184.9 1537.8 185.9 1534.2 187.5 1527.4 186.5 1522.8 186.5 1517.9 183.3 1511.3 180.4 1505.9 179.5 1500.2 180.3 1496.2 181.5 1487.7 178.9 1484.1 174.3 1477.4 172.7 1472.6 171.9 1465.6 169.4 1464.3 175.8 1468.3 179.4 1465.9 183.8 1457.9 182.2 1452.9 182 1448.1 179.1 1442.9 179 1437.6 177.1 1431.7 180 1425 185.3 1420.3 186.4 1418.6 186.9 1414.2 183.1 1408.2 184 1404.9 181.3 1400.9 180.1 1396.8 176.5 1393.5 175.4 1387.3 177 1378.9 173.5 1377.8 176.7 1359.5 161.1 1351.1 156.4 1351.9 154.4 1342.7 160.2 1338.3 160.5 1337.2 157.2 1330.1 155.1 1325.8 156.6 1321.4 150.3 1312.3 149 1309.2 151.5 1298.3 153.8 1296.6 155.3 1279.6 157.4 1278.2 159.5 1283.3 163.7 1279.3 165.3 1280.8 166.9 1277.3 169.9 1286.7 174.2 1286.5 177.1 1279.5 176.8 1278.7 178.7 1271.4 175.5 1263.7 175.6 1259.3 178.2 1252.7 175.7 1240.7 171.4 1233.1 171.6 1225 178.3 1225.6 182.8 1219.6 179.2 1217.4 186.1 1219.2 187.3 1217.5 192.1 1222.8 196.3 1226.4 196.1 1230.7 200.3 1230.9 203.5 1233.7 204.6 1232.3 208.3 1227.7 209.3 1224.1 215.8 1230.1 221.9 1230.5 226.1 1237.8 233.6 1235.3 236.2 1234.7 237.8 1232.3 237.3 1228 233.5 1226.5 233.3 1222.9 231.8 1220.8 229.2 1215.7 227.9 1212.8 228.9 1211.6 227.7 1204 224.6 1196.3 223.6 1191.7 222.5 1191.3 223.3 1183.7 217.9 1177.5 215.5 1172.4 211.8 1176 210.8 1179.2 205.6 1175.9 203.1 1182.8 200.5 1182.4 199.1 1178.1 200.1 1177.7 197.4 1179.9 195.6 1184.7 195.2 1185 193.1 1183.2 189.6 1184.5 186.4 1184.1 184.5 1176.4 182.5 1173.5 182.6 1169.9 179.7 1166.3 180.7 1159.6 178.5 1159.5 177.3 1157.2 174.6 1153.3 174.3 1152.5 172.4 1153.4 171.1 1149.6 167.6 1144.7 168.2 1143.2 167.9 1142.2 169.3 1140.4 169.1 1138.4 165.1 1136.9 163.1 1137.7 162.5 1141.6 162.7 1143.2 161.4 1141.5 159.8 1138.1 158.7 1138.1 157.6 1136 156.5 1132.2 152.5 1132.9 150.9 1131.8 148 1127 146.6 1124.6 147.3 1123.7 145.8 1118.4 144.3 1116.3 140.7 1115.3 137.8 1112.8 136.5 1114.4 134.6 1112 129 1114.6 125.6 1113.7 124.6 1118.2 121.3 1112.8 118.5 1120.8 111.1 1124.2 107.7 1125.1 104.8 1117.7 100.9 1118.6 97.1 1113.7 92.9 1115.4 88.1 1108.9 81.8 1111.8 77.6 1104.5 73.9 1104.1 70.1 1107.3 69.6 1113.7 67.5 1117.4 65.6 1125.1 68.8 1136.8 70.1 1154.5 76.3 1158.6 78.9 1160.1 82.6 1156.4 85.5 1149.9 87 1129.7 82.8 1126.8 83.5 1134.9 87.6 1135.9 90.2 1137.8 96 1143.9 97.7 1147.7 99.2 1147.5 96.4 1144.1 94 1146.2 91.8 1157.8 95.4 1161 94 1156.7 89.8 1164.8 84.4 1168.9 84.7 1173.5 86.6 1174.6 82.8 1169.9 79.5 1170.7 76.2 1166.4 72.8 1178.7 74.6 1182.3 77.6 1177.2 78.3 1178.4 81.4 1182.5 83.3 1188.5 82.1 1188.1 78.6 1195.8 75.9 1208.2 71.3 1211.4 71.5 1208.9 74.8 1214.3 75.4 1216.4 73.5 1224.1 73.4 1229.1 71.1 1235.5 74.4 1238.3 70.8 1232.3 67.7 1233.5 65.9 1246.5 67.5 1253.1 69.2 1271.7 75.4 1272.8 72.6 1266.9 69.7 1266.1 68.6 1260.8 68 1260.6 65.5 1255.9 61.3 1254.8 59.6 1259.1 54.9 1258.5 50.1 1260.7 49.1 1272.1 50.5 1275 53.4 1274.1 57.6 1277.8 59.3 1281.6 63 1285.4 70.4 1292.1 73.7 1292.6 77.4 1289.1 85.2 1294.4 86 1294.9 84 1298.7 82.6 1298.2 79.9 1300.1 77.2 1295.7 74.1 1295.3 70.5 1290.5 70.1 1287.6 67.1 1287.2 61.7 1279 57.4 1283.7 53.9 1280 50.2 1281.9 50.1 1286.1 52.9 1288.2 58 1293.2 59 1288.6 55.2 1293.7 53.1 1301.8 52.8 1311.4 55.8 1304.5 51.5 1299.6 46 1305.5 45 1315 45.2 1322.8 44.5 1317.2 41.9 1318.5 38.6 1322.7 38.4 1327.6 36 1336.9 35.3 1336.7 33.9 1346 33.5 1350.3 34.6 1355.7 32 1362.7 32.1 1361.2 29.9 1362.1 27.9 1368.3 25.9 1376.6 27.5 1373.1 28.7 1382.5 29.4 1386.6 31.8 1388.5 30.6 1399.4 30.7 1411 33.1 1416.5 34.9 1419 37.5 1416.6 39 1410 41.8 1408.9 43.3 1414.5 44 1421.7 45.3 1424.1 44.3 1429.9 47.6 1430.1 46.3 1435.3 45.5 1448.9 46.3 1452.7 48.7 1470.1 49.5 1465.3 45.6 1474.8 46.5 1480.9 46.4 1490.8 49.1 1496.8 52.4 1497.2 54.6 1507.3 58.8 1516.3 60.9 1513.3 55.4 1522.7 57.7 1527.7 56.3 1537.5 57.9 1538.5 56.5 1546.1 57.2 1536.7 52.3 1538.8 50.1 1579.2 53.5 1587.1 56.6 1603.4 60.6 1618.2 59.6 1627.5 60.5 1634.1 62.7 1639.2 66.6 1646.5 68.1 1650.4 67 1657.4 66.9 1666.7 67.9 1673.6 67.3 1687.9 72.1 1690.4 70.4 1681.9 67 1680.1 64.6 1695.4 66.1 1703.4 65.8 1719.2 68.3 1728.7 70.7 1761.9 92.8 1759.9 95.3 1753.7 94.9 1761.9 97.9 1771 102.6 1775.2 104.1 1779 106.5 1780 108 1770 106.8 1763.4 111.1 1760.4 111.8 1758.8 115.9 1756.8 119.5 1758.5 122.2 1747 118.1 1740.9 122.7 1736.2 120.5 1734.8 123.1 1727.8 122.2 1730.9 126.1 1732 131.9 1734.9 134.3 1741.7 135.6 1750.8 144.3 1746.7 144.6 1750.1 149.6 1754.8 152.2 1749.8 155.3 1755.2 162.3 1749.5 163.8 1754 170 1752.3 175.8 1746.6 171.5 1736.1 162.6 1719.9 149 1713.4 140.7 1713.5 137.1 1710.7 134.3 1716.4 133 1716.2 125.5 1716.9 119.5 1719.4 114.8 1712.8 106.6 1708.1 107.1 1711.3 111.9 1707.7 118.3 1695.4 111.1 1686.3 113.1 1686.3 122.9 1694 126.5 1685.5 128.1 1679.1 128.7 1674.8 124.4 1666.8 123.5 1664.3 126.4 1649.2 125.4 1636 127.1 1632.5 138.8 1627.5 153 1635.7 153.8 1641.4 157.6 1647.2 158.9 1647.6 155.9 1653.2 156.3 1666 163 1670.7 168.2 1672.1 174.4 1677.6 181.8 1682.9 191.7 1681.9 200.8 1683.2 205.1 1681.2 212.5 1679.1 219.8 1678.2 223.5 1673.6 227.2 1670.5 227.3 1665.3 224.2 1661.2 228.9 1661.7 231 Z M 1367.1 23.1 1349 24.9 1347.7 18.8 1349.9 18.3 1353 18.6 1365.6 21.2 1367.1 23.1 Z M 1164.8 13.1 1160.5 13.6 1157.6 14 1157.6 14.7 1154 15.4 1149.5 14.4 1150.6 13 1142.8 12.9 1149.1 12.1 1154.3 12.1 1155.8 13.2 1157.1 12.2 1159.9 11.5 1165.7 12.4 1164.8 13.1 Z M 1345.1 20.4 1338 21 1326.3 19.7 1318.2 18 1311.6 14.8 1305.7 14 1311.1 11.1 1317.3 10.2 1326.9 12.2 1340.6 16.4 1345.1 20.4 Z", "lx": 1423.4, "ly": 117.4, "lSize": 14.0, "cx": 1423.4, "cy": 117.4, "area": 74234.1}, {"id": "esp", "name": "İspanya", "flag": "🇪🇸", "regime": "dem_rep", "color": "#dc2626", "treasury": 1720, "oil": 10, "tax": 125, "trade": 102, "portFee": 58, "army": 120, "upkeep": 55, "infraCost": 45, "foreignCost": 14, "stability": 82, "ports": true, "strait": false, "population": 48.0, "religion": "christian", "capital": "Madrid", "path": "M976.6 223.4l2 2.4 9.5 2.9 1.9-1.4 5.8 2.9 5.9-0.8 0.4 3.7-4.9 4.2-6.6 1.4-0.5 2.1-3.2 3.5-2 5.2 2 3.7-3 2.8-1.2 4.2-4 1.3-3.7 4.9-6.8 0.1-5-0.1-3.4 2.2-2.1 2.4-2.6-0.5-1.9-2.2-1.4-3.6-4.9-1-0.4-2.2 2-2.4 0.8-1.7-1.8-1.9 1.6-4.2-2-3.8 2.3-0.5 0.3-3.1 0.8-0.9 0.3-5 2.4-1.7-1.3-3.2-3.1-0.2-0.9 0.8-3 0-1.2-3.1-2.2 0.9-1.9 1.6 0.5-4.5-2-2.7 7.4-4.6 6.2 1.1 6.9 0 5.4 1.1 4.3-0.4 8.3 0.3z", "lx": 967.5, "ly": 243.1, "lSize": 3.6, "cx": 967.5, "cy": 243.1, "area": 1769.8}, {"id": "fra", "name": "Fransa", "flag": "🇫🇷", "regime": "pres", "color": "#1d4ed8", "treasury": 2680, "oil": 16, "tax": 188, "trade": 148, "portFee": 56, "army": 165, "upkeep": 78, "infraCost": 60, "foreignCost": 20, "stability": 80, "ports": true, "strait": false, "population": 68.0, "religion": "christian", "capital": "Paris", "path": "M 1035.7 231.4 1034.2 236.3 1031.8 235 1030.5 230.8 1031.4 228.4 1034.6 226 1035.7 231.4 Z M 1014.4 185 1015.5 185.5 1016.9 185.4 1019.3 187 1026.5 188.2 1024.1 192.4 1023.7 196.9 1022.4 198 1020.1 197.4 1020.3 199 1016.7 202.5 1016.7 205.4 1019.1 204.4 1020.9 207.1 1020.8 208.9 1022.3 211.3 1020.6 213.2 1022.1 218.1 1024.9 218.9 1024.4 221.6 1019.9 225.2 1009.7 223.5 1002.3 225.6 1001.7 229.4 995.8 230.2 990 227.3 988.1 228.7 978.6 225.8 976.6 223.4 979.3 219.6 980.3 207 975.2 200.4 971.5 197.2 963.9 194.8 963.5 190.2 970 188.9 978.3 190.5 976.8 183.4 981.5 186.1 992.9 181.3 994.4 176.2 998.6 174.9 999.4 177.1 1001.6 177.2 1004 179.7 1007.5 182.6 1010 182.1 1014.4 185 Z", "lx": 998.1, "ly": 203.5, "lSize": 3.9, "cx": 998.1, "cy": 203.5, "area": 2076.0}, {"id": "united_sta", "name": "ABD", "capital": "Washington", "flag": "🇺🇸", "color": "#f59e0b", "population": 335, "treasury": 4500, "tax": 340, "trade": 290, "oil": 140, "portFee": 110, "army": 460, "upkeep": 110, "infraCost": 85, "foreignCost": 41, "stability": 76, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 118.8 379.3 117.7 380.4 116.5 379.5 117.1 377.7 116.7 375.3 117.2 374.6 118.4 373.6 118.3 372.3 118.7 371.7 119.1 371.8 121 372.9 121.9 373.5 122.6 374.3 123.5 376.6 123.3 376.9 120.8 378.3 118.8 379.3 Z M 118.1 369.3 116.1 369.7 115.5 368.4 115 367.9 115 367.5 115.7 366.9 117.5 367.5 118.7 368.5 118.1 369.3 Z M 115.1 365.9 114.8 366.6 111.8 366.4 112.4 365.6 115.1 365.9 Z M 110.4 364.9 110 365.3 109.6 365.2 107.7 365 107.4 363.5 107.2 363.3 108.9 362.4 109.3 362.8 110.4 364.9 Z M 102 360.7 101.2 361.3 99.6 360.2 100 359.7 101 359.1 102.3 359.2 102 360.7 Z M 539.5 194.5 533.4 196.5 528.7 199 524.1 201.7 523.6 202.6 529.3 201.3 531.4 203.4 536 201.9 540.9 199.8 546.3 197.7 543.2 201 545.7 201.8 548.2 204.2 553.3 202.8 558.4 202.3 558.7 204.1 560.2 204.3 561.4 204.5 562.9 207 558.2 207.6 558.1 207.6 554.4 206.9 549.9 208.1 546.2 208.7 541.5 212.8 538.5 215.1 538.9 215.8 544.4 211.7 545.1 211.7 540.4 216.6 537.5 221 535 224.6 534.4 227.7 533.6 229.2 533 230.9 533.1 234.2 533.4 234.7 535.2 234.6 536.8 233.9 538.2 233.1 541.5 230 543.3 225.8 543.2 221.9 544.6 219.2 547.2 216.1 549.3 213.9 552 212.4 551.6 214.5 553.8 211.4 555.1 210.8 556.8 208.4 560.6 209.7 563.4 212.1 562.6 215 561 217.9 557.2 220.4 556.8 222 557.8 222 562.1 219.3 563.7 219.9 563.2 223.6 562.5 226.2 558.8 229.7 556.8 231.9 554.1 234.3 556.8 235.6 559.3 236 563.3 235.1 567 233.4 570 232.5 574.6 230.7 580.4 226.9 580.5 226.3 580.8 224.4 583.5 223.6 587.4 223.9 591.4 224.4 596 222.3 596.6 219.8 596.4 218.9 603.2 214.5 605.9 213.4 613.7 213.3 623 213.3 624.1 211.8 625.8 211.5 628.3 210.5 631.1 207.6 634.3 202.7 639.8 198 640.9 199.6 644.6 198.6 646.2 200.4 643.3 208.9 645.5 212.5 645.7 214.6 639.3 217.6 633.3 219.8 627.3 221.7 623.3 225.5 622 226.9 620.8 230.3 621.5 233.6 623.6 233.8 623.8 231.5 624.9 232.9 623.9 234.7 620.1 235.7 617.6 235.6 613.4 236.7 611.1 237 608 237.3 603 239.2 611.1 238 612.2 239.2 604.3 241.1 601 241.1 601.4 240.3 599.3 242.1 600.7 242.4 598.2 247 592.9 251.9 593 250.2 591.9 249.9 590.7 248.3 590.7 251.8 591.7 252.9 591.1 255.3 588.7 257.8 584.2 262.9 583.8 262.7 586.7 258.3 584.7 255.9 585.7 250.5 583.8 253.3 583.8 257.4 580.6 256.4 583.6 258.4 582.1 264.5 583.5 265 583.5 267.2 582.5 273.6 577.9 278.3 571.8 280.2 567.4 284 564.6 284.4 561.2 286.8 559.9 288.9 553 293.1 549.2 296.2 545.7 300 543.8 304.5 543.8 309 544.4 314.5 545.9 319 545.4 321.8 546.7 329.2 545.7 333.6 545.1 336.1 543.1 340 541.3 340.8 538.7 340 538.3 337.2 536.5 335.7 534.5 330.2 532.9 325.3 532.5 322.8 534.5 318.5 533.7 315 530.6 309.6 528.7 308.6 522.6 311.6 521.7 311.2 519.7 308.2 516.7 306.6 510.3 307.5 505.7 306.7 501.4 307.2 498.9 308.2 499.5 309.9 498.8 312.5 499.6 313.8 498.4 314.6 496.6 313.7 494.3 314.9 490.4 314.7 487.1 311.3 482.2 312.1 478.6 310.6 475.1 311.1 470.1 312.6 464 317.3 457.9 320.1 454.2 323.1 452.3 326 451.3 330.5 450.9 333.5 451.5 335.7 449.3 335.9 445.7 334.5 441.8 332.5 440.9 329.5 440.7 325 438.3 321.4 437.4 317.6 435.8 313.2 432.6 310.6 428.1 310.8 423.3 315.8 419.3 313.9 417 312 416.6 308.4 415.8 305.1 413.4 302.3 411.3 300.2 410 297.9 400.6 297.9 399.8 300.6 395.5 300.6 384.7 300.6 373.8 296.1 366.8 293 367.7 291.7 360.6 292.4 354.3 292.9 354.6 289.7 352.5 286 350.3 285.2 350.4 283.4 347.5 283 346.3 281.3 341.5 280.7 340.6 279.6 341.4 276.1 338.9 269.7 338.4 260.8 339.3 259.3 338 257.2 336.5 251.8 338.3 246.6 337.4 243.1 341.3 237.8 344.1 232.4 345.2 227.5 350.7 221.5 354.7 215.8 358.7 210.1 363 201.6 364.8 196.3 365.2 193.4 366.6 192.1 372.4 194.3 371.4 200.2 373.6 198.5 376.1 193.4 377.7 188.3 391.8 188.3 406.5 188.3 411.3 188.3 426.4 188.3 441.1 188.3 455.9 188.3 470.8 188.3 487.6 188.3 504.6 188.3 514.8 188.3 516.1 185.9 517.8 185.9 516.9 189.3 517.9 190.3 521.2 190.7 525.8 191.7 529.7 193.6 534.1 192.8 539.5 194.5 Z M 275 138.6 268 140.9 267.2 139.3 269.5 136.5 275.9 134.4 279.4 133.5 282 133.9 282 135.8 275 138.6 Z M 236 122 232.1 122.9 230.4 121.8 229.6 120.2 235.3 119.2 238.3 119.8 236 122 Z M 237.2 99.6 238.4 100.6 241.9 100.1 243.5 101.6 246.8 102.3 245.6 103 240.7 104.2 239 102.9 238.7 101.9 234.4 102.2 234.1 101.7 237.2 99.6 Z M 410 66.6 385.4 87 349.8 119.7 354 119.9 356.8 121.5 357.3 124.1 357.6 127.9 365.2 124.6 371.7 122.7 371.1 125.8 371.9 128.2 373.5 130.9 372.4 135.1 371 142 375.6 145.8 372.4 149.6 367.3 152.5 366.7 150.3 364.2 148.3 367.5 143.1 365.9 138.2 368.6 132.6 364.5 132.2 357.4 132.1 353.6 130.3 350.3 124.2 347 123.1 341.3 121 334.5 121.5 328.5 118.8 325.8 116.3 319.5 117.5 316 121.6 313.1 122 306.5 123.2 300.3 125.2 293.9 126.5 297.1 123 305.5 117.2 312.3 115.4 312.7 114 303.3 117.2 295.9 121.1 284.7 125.3 284.9 128.2 275.9 132.4 268.2 134.9 261.6 136.8 257.6 139.4 247 142.5 242.5 145.3 234.3 147.9 231.6 147.5 225.4 149.1 218.4 151.2 212.3 153.2 202.3 155 202.7 153.9 210.9 151.1 217.5 149.2 226.1 145.9 232.6 145.3 237.6 142.8 248 139.2 250.3 138 256 135.9 261.8 131.4 268 127.9 260.7 129.7 260.4 128.6 255.5 130.8 255.9 127.8 252.3 129.9 253.9 127 246.6 129.3 243.8 129.3 247.5 125.8 250.8 123.6 250.4 121.5 243.2 122.7 242.6 119.9 241.3 118.5 245.3 115.2 244.9 112.7 250.8 109.4 258.5 106.1 263.8 103.2 267.9 102.8 269.7 103.7 276.8 100.9 279.3 101.4 284.9 99.6 287.4 97 286.3 96 292.3 93.8 289.5 93.9 283.3 95.1 280.4 96.4 278.6 95.1 271.7 95.8 267.1 94.4 268.3 92.1 267.3 88.9 276.5 86.5 289.7 83.8 293.2 83.8 288.9 86.6 298.1 86.4 299.3 82.9 297 80.8 297.8 78 297.1 75.7 293.8 74 300.3 71.1 307.8 70.9 316.6 68.5 321.4 65.9 329.3 63.3 334.1 62.7 345.3 60.3 348.4 60.7 358.8 57.9 363.2 59 362.7 61.4 366 60.4 372.3 60.7 370.4 61.9 375.3 62.8 380.2 62.3 386.4 63.9 393.6 64.5 395.8 65.1 402.4 64.3 406.5 65.9 410 66.6 Z", "cx": 467.3, "cy": 250.3, "lx": 467.3, "ly": 250.3, "lSize": 14.0, "area": 34343.5}, {"id": "gf", "name": "Fransız Guyanası", "capital": "Cayenne", "flag": "🇬🇫", "color": "#d97706", "population": 13, "treasury": 304, "tax": 31, "trade": 27, "oil": 2, "portFee": 18, "army": 37, "upkeep": 8, "infraCost": 8, "foreignCost": 4, "stability": 76, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M677.3 487l1.5-2.8 0.5-2.9 1-2.7-2.1-3.8-0.3-4.4 3.1-5.5 1.9 0.7 4.1 1.5 5.9 5.4 0.8 2.6-3.4 5.9-1.8 4.7-2.2 2.5-2.7 0.4-0.8-1.8-1.3-0.2-1.7 1.7-2.5-1.3z", "cx": 684.8, "cy": 476.8, "lx": 684.8, "ly": 476.8, "lSize": 3.6, "area": 252.6}, {"id": "aw", "name": "Aruba", "capital": "Aruba", "flag": "🇦🇼", "color": "#8b5cf6", "population": 7, "treasury": 418, "tax": 25, "trade": 20, "oil": 5, "portFee": 24, "army": 23, "upkeep": 5, "infraCost": 6, "foreignCost": 3, "stability": 82, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M592.9 422l-0.5-0.2-0.5-0.5 0.1-0.6 0.2 0.3 0.4 0.4 0.3 0.5 0 0.1z", "cx": 592.3, "cy": 421.4, "lx": 592.3, "ly": 421.4, "lSize": 3.6, "area": 0.5}, {"id": "ai", "name": "Anguilla", "capital": "Anguilla", "flag": "🇦🇮", "color": "#22c55e", "population": 13, "treasury": 304, "tax": 31, "trade": 21, "oil": 2, "portFee": 18, "army": 33, "upkeep": 7, "infraCost": 8, "foreignCost": 3, "stability": 84, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M634.2 384.9l-0.2 0 0.3-0.4 0.3 0-0.2 0.3-0.2 0.1z", "cx": 634.3, "cy": 384.7, "lx": 634.3, "ly": 384.7, "lSize": 3.6, "area": 0.1}, {"id": "american_s", "name": "American Samoa", "capital": "American Samoa", "flag": "🏳️", "color": "#10b981", "population": 17, "treasury": 323, "tax": 26, "trade": 25, "oil": 3, "portFee": 19, "army": 28, "upkeep": 6, "infraCost": 6, "foreignCost": 4, "stability": 59, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 27.7 593.3 27.4 593.7 27.2 594 27 594.1 26.6 593.8 26.8 593.6 27.1 593.6 27.2 593.4 27.7 593.3 Z M 34.3 593.3 33.8 593.4 33.7 593.2 34.1 593.1 34.3 593.3 Z", "cx": 27.1, "cy": 593.7, "lx": 27.1, "ly": 593.7, "lSize": 3.6, "area": 0.5}, {"id": "antigua_an", "name": "Antigua and Barbuda", "capital": "Antigua and Barbuda", "flag": "🏳️", "color": "#7c3aed", "population": 8, "treasury": 314, "tax": 29, "trade": 21, "oil": 6, "portFee": 28, "army": 23, "upkeep": 5, "infraCost": 7, "foreignCost": 3, "stability": 70, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 640.7 391.9 641.3 392.2 641.1 392.5 640.9 392.5 640.2 392.6 640 392.5 640 392 640.3 391.9 640.4 391.6 640.6 391.6 640.7 391.9 Z M 640.7 388.2 640.9 388.2 641.1 388.4 641.2 388.8 641.1 389.1 640.9 389.2 640.8 389 640.5 388.8 640.5 388.3 640.7 388.2 Z", "cx": 640.6, "cy": 392.2, "lx": 640.6, "ly": 392.2, "lSize": 3.6, "area": 1.3}, {"id": "bhr", "name": "Bahreyn", "flag": "🇧🇭", "regime": "monarchy", "color": "#e11d48", "treasury": 760, "oil": 35, "tax": 44, "trade": 58, "portFee": 24, "army": 24, "upkeep": 14, "infraCost": 16, "foreignCost": 5, "stability": 84, "ports": true, "strait": false, "population": 1.6, "religion": "shia", "capital": "Manama", "path": "M1264.1 333.3l0.3 0.1 0.2-0.1 0.4 0.7-0.1 0.2 0.1 0.9 0 0.7-0.2 0.4-0.1-0.4-0.6-0.8 0.1-0.4-0.2-0.7 0-0.4 0.1-0.2z", "lx": 1264.5, "ly": 334.5, "lSize": 3.6, "cx": 1264.5, "cy": 334.5, "area": 1.9}, {"id": "bahamas", "name": "Bahamalar", "capital": "Nassau", "flag": "🇧🇸", "color": "#f97316", "population": 19, "treasury": 325, "tax": 28, "trade": 24, "oil": 4, "portFee": 21, "army": 26, "upkeep": 6, "infraCost": 7, "foreignCost": 3, "stability": 81, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 580.4 366 580 366.5 579.8 367 579.2 367.3 578.7 367.3 578.6 367.2 578.2 367.4 577.7 367.5 577.1 367.3 576.7 367.4 576.6 366.9 576.9 366.7 577.1 366.4 577.5 366.2 577.8 365.8 578.2 365.8 578.5 365.6 578.7 365.9 579.2 366.1 579.7 365.9 580.4 364.9 580.7 364.9 580.7 365.1 580.4 366 Z M 580.6 364.3 580.4 363.7 581 363.4 581.3 363.7 581.3 363.9 581 364 580.6 364.3 Z M 581 357.8 581.2 357.7 581.7 358 582.1 358 582.5 358.1 582.8 358.3 582.8 358.6 582.6 358.7 582.1 358.3 581.7 358.3 581.6 358.2 581.1 358.4 580.6 358.2 580.6 358.1 580.8 357.6 581 357.8 Z M 577.1 356 576.9 356.4 576.9 357.1 576.8 357.5 576.4 357.8 576.2 358.2 575.8 358.5 575.1 358.8 575 359 574.8 358.8 574.9 358.6 575.3 358.5 575.5 358.3 575.5 358.1 575.9 358 576.1 357.6 576.5 357.5 576.8 357.1 576.6 356.8 576.2 356.8 576 356.6 576.4 356.1 576.5 356 577.1 356 Z M 575.2 355.7 575.3 355.8 575.7 355.8 576.1 356 575.7 356.4 575.6 356.2 575.4 356.2 575 356.1 574.6 355.9 574.3 355.3 574.6 355.2 575 355.3 575.2 355.7 Z M 566 349.8 566.6 350.5 566.9 350.7 567.2 351.2 566.9 351.1 566.8 350.9 566.5 350.8 566.1 350.4 565.9 350.3 565.7 349.9 566 349.8 Z M 569.7 349.8 570 350.4 570.2 350.9 570.2 351.3 570.4 351.5 570.6 352.2 570.6 353.1 570.8 353.4 571.3 353.6 571.7 354.2 571.7 355 571.3 354.3 571.3 354.1 571 353.7 570.4 353.5 570.6 353.3 570.3 353 570.3 352.7 570.5 352.4 570.4 351.9 570.1 351.5 570.2 351.4 569.9 351 569.8 350.4 569.6 350.5 569.7 349.8 Z M 572.6 349.8 572.3 350 572 349.9 571.9 349.7 572.5 349.5 572.6 349.8 Z M 564.4 347.9 564.3 347.8 564 347.1 564.2 347.1 564.4 347.9 Z M 574.9 347.4 574.5 348 574.1 348 574.3 347.7 574.4 347.1 574.8 346.8 574.9 347.2 574.9 347.4 Z M 556.4 346.2 556.1 346.3 555.9 346.6 555.6 346.5 556.2 346.1 556.4 346.2 Z M 556.6 346.9 557 347.1 557.2 346.9 557.3 346.4 557.5 346.3 557.7 346.9 557.7 347.4 557.6 347.7 557.7 348.3 557.7 348.6 557.3 349.4 557.1 349.5 556.7 349.3 556.9 349 557.3 348.8 557.2 348.7 556.6 349.1 556.4 348.9 556.8 348.6 556.4 348.6 556.2 348.7 556 348.5 556 347.8 556.1 347.6 555.7 347.1 555.7 346.9 556.1 346.7 556.2 346.4 556.5 346.3 556.6 346.1 557.2 345.8 557.3 346.2 556.8 346.6 556.6 346.9 Z M 570.1 346.3 570.2 346.8 570 346.7 569.5 346.8 569.1 346.9 569 346.7 569.3 346.5 569.7 346.2 569.7 346 569.3 345.8 569.1 345.2 569 344.6 568.6 344.2 568.6 344 568.1 343.5 568.4 343.2 568.8 343.6 568.8 344.1 569 344.4 569.1 344.9 569.4 345.4 569.8 345.7 569.9 346 570.1 346.3 Z M 559.8 340.8 560.1 341 559.5 341.3 559.2 341.2 559 341.4 558.5 341.3 558.7 341 559.1 340.8 559.8 340.8 Z M 555.6 340.3 556 340.1 556.3 340.4 556.2 340.6 556.3 340.8 556.1 341.2 556.4 341.5 556.6 342.4 556.8 342.7 557.2 343.2 557 343.9 557.1 344.5 556.9 344.8 556.6 344.9 556.2 345.3 555.9 345.5 555.6 345.5 555.3 345.7 555 345.7 555 345.3 554.7 345.1 554.8 344.5 554.5 344.8 554.3 344.7 553.7 344.3 553.4 344 553.2 343.7 553.9 343.4 554.4 344.1 554.5 343.5 554.2 343.4 554.1 343.1 554.2 342.8 554.8 342.2 555 341.8 554.9 341.7 555.2 341.3 555.2 340.8 555 340.1 555.1 340 555.4 340 555.6 340.3 Z M 563.7 337.7 563.8 337.9 564.1 338.3 564.9 339 565.4 339.1 565.5 339.2 565.7 339.6 566 340 566.5 340.4 566.5 340.6 566.3 341.4 566.2 341.6 566.2 341.9 566.1 342.4 565.9 342.7 565.8 343.4 565.7 343.5 565.5 342.9 565.1 342.6 565.2 342.4 565.7 342.5 565.9 342.3 565.8 342.1 565.9 341.7 566.2 341.3 566.3 340.8 566.3 340.5 565.8 340.1 565.4 339.4 565.1 339.2 564.5 338.9 564.2 338.6 563.6 338.4 563.2 338.6 563.6 337.7 563.7 337.7 Z M 554.9 330.2 555.4 330.4 555.5 330.4 556.2 330.5 556.4 330.3 556.6 330.4 557.1 330.4 557.5 330.2 557.9 330.2 558.2 330 558.3 330.5 558.2 330.7 557.9 330.7 557.5 330.7 556.4 330.9 556.1 330.9 554.6 331.3 553.9 331.7 553.5 331.7 553.3 331.6 553 331.3 552.5 330.7 553.1 331 553.2 331.2 553.7 331.2 554.2 331 554.6 330.4 554.3 330.3 554.5 330 554.6 329.7 554.9 330.2 Z M 559.2 328.9 560 329.1 560.2 329 560.6 329.3 561.5 330.3 561.7 330.9 562.1 331 562.8 331.5 562.8 331.7 562.6 332.2 562.8 332.9 562.4 332.9 561.9 333.3 561.8 333.5 561.5 334.5 561.4 335.4 561.2 335.6 560.9 335.4 560.8 335 560.4 334.9 560.7 334.4 560.9 334.4 561.4 334 561.3 333.6 561.5 333.2 561.5 332.9 561.7 332.6 561.7 332 561.9 331.9 562.1 331.6 562.2 331.3 561.9 331.2 561.4 331.1 561.3 330.8 561.3 330.6 560.9 330.4 560.9 330.1 560.6 329.4 560.4 329.3 560.1 329.4 559.6 329.3 559.3 329.3 558.7 328.9 559.2 328.9 Z", "cx": 555.5, "cy": 343.2, "lx": 555.5, "ly": 343.2, "lSize": 3.6, "area": 38.1}, {"id": "bl", "name": "Saint-Barthélemy", "capital": "Saint-Barthélemy", "flag": "🇧🇱", "color": "#a855f7", "population": 9, "treasury": 465, "tax": 36, "trade": 20, "oil": 2, "portFee": 17, "army": 30, "upkeep": 7, "infraCost": 9, "foreignCost": 3, "stability": 69, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M635.2 387l-0.1-0.3 0.3 0.1-0.2 0.2z", "cx": 635.2, "cy": 386.8, "lx": 635.2, "ly": 386.8, "lSize": 3.6, "area": 0.0}, {"id": "bm", "name": "Bermuda", "capital": "Bermuda", "flag": "🇧🇲", "color": "#0891b2", "population": 18, "treasury": 399, "tax": 30, "trade": 20, "oil": 4, "portFee": 23, "army": 24, "upkeep": 5, "infraCost": 8, "foreignCost": 3, "stability": 71, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M637.3 294l-0.3 0-0.1 0.1 0.1 0.2-0.4 0.2-0.1-0.1 0.2-0.1 0.1 0 0.1-0.3 0.3-0.1 0.1 0.1z", "cx": 636.9, "cy": 294.2, "lx": 636.9, "ly": 294.2, "lSize": 3.6, "area": 0.1}, {"id": "bb", "name": "Barbados", "capital": "Barbados", "flag": "🇧🇧", "color": "#e11d48", "population": 16, "treasury": 472, "tax": 31, "trade": 27, "oil": 5, "portFee": 24, "army": 25, "upkeep": 6, "infraCost": 8, "foreignCost": 4, "stability": 80, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M651.5 418l-0.6-0.2-0.1-0.5 0-0.8 0.2-0.4 0.2 0.2 0.2 0.6 0.5 0.3 0.1 0.4-0.5 0.4z", "cx": 651.3, "cy": 417.2, "lx": 651.3, "ly": 417.2, "lSize": 3.6, "area": 1.3}, {"id": "comoros", "name": "Komorlar", "capital": "Moroni", "flag": "🇰🇲", "color": "#6366f1", "population": 20, "treasury": 371, "tax": 26, "trade": 29, "oil": 0, "portFee": 13, "army": 32, "upkeep": 7, "infraCost": 6, "foreignCost": 4, "stability": 79, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M 1233.2 581.3 1232.3 581.2 1232.1 580.8 1232.1 580.5 1232.6 580.6 1233.3 581.1 1233.2 581.3 Z M 1236.9 579.4 1237.1 580.4 1237.1 581.1 1237 581.3 1236.8 581 1236.4 580.7 1236.3 580.5 1236 580.4 1235.4 580 1235.5 579.9 1236 580.1 1236.3 580 1236.5 579.6 1236.5 579.4 1236.8 579.3 1236.9 579.4 Z M 1231.2 578.4 1230.7 578 1230.4 577.9 1230.1 577.7 1229.9 577.1 1230 576.8 1230 576.6 1230.2 575.4 1230.1 575.3 1230.3 574.9 1230.8 574.8 1231 575.1 1230.8 576.3 1230.9 576.6 1231.1 577 1231.2 577.5 1231.4 578.1 1231.2 578.4 Z", "cx": 1230.6, "cy": 576.6, "lx": 1230.6, "ly": 576.6, "lSize": 3.6, "area": 4.9}, {"id": "cape_verde", "name": "Yeşil Burun", "capital": "Praia", "flag": "🇨🇻", "color": "#8b5cf6", "population": 10, "treasury": 331, "tax": 34, "trade": 28, "oil": 6, "portFee": 27, "army": 28, "upkeep": 6, "infraCost": 8, "foreignCost": 4, "stability": 75, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 847.8 406.5 847.6 406.8 847.4 406.6 847.4 406.3 847.7 406.2 847.8 406.5 Z M 849.7 406.6 849.5 406.7 849.1 406.6 848.8 406.3 848.7 406 848.9 405.6 849.4 405.3 849.8 405.3 850 406 849.9 406.4 849.7 406.6 Z M 853.2 403.5 853.4 403.6 853.4 403.8 853.6 404 854 404.5 854.2 404.5 854.4 404.8 854.6 405.3 854.8 405.5 854.5 406 854.2 406.1 853.7 406 853.4 405.9 853.1 405.6 853.1 405.4 852.9 405.3 852.8 404.9 852.9 404.7 852.9 404.4 853.1 404 852.9 403.5 853.2 403.5 Z M 856.3 403.5 856.6 403.6 856.7 404.2 856.6 404.6 856.2 404.8 855.8 404.4 856 404 855.9 403.8 856.3 403.5 Z M 858.3 397.8 858.6 397.6 859.1 397.8 859.2 398 859.2 398.7 858.8 399 858.5 399.2 858.2 399.2 857.7 399 857.7 398.5 857.9 398.3 857.9 397.7 858 397.6 858.3 397.8 Z M 850.3 395 850.7 394.9 851 395.1 851.4 395.1 851.7 395.3 851.8 395.5 851.3 395.5 850.6 395.2 850.4 395.3 850.1 395.9 849.8 395.3 849.7 395.2 849.6 394.8 849.9 394.7 850.3 395 Z M 858.1 394.5 858.2 394.6 858.1 395.2 857.9 395.3 857.9 394.8 857.7 394.5 857.7 394.2 857.6 393.9 858 393.6 858.2 393.8 858.1 394.4 858.1 394.5 Z M 846.8 393.2 847 393.5 847.1 393.8 846.4 394.1 846.1 393.9 845.9 393.7 846.3 393.3 846.8 393.2 Z M 846 391.4 846.3 391.5 846.3 391.7 846.6 392 846.4 392.4 845.8 392.7 845.4 393.1 844.7 393.2 844.7 393.1 844.7 392.6 844.5 392.4 844.5 392.2 844.7 392 844.9 392 845.1 391.8 845.8 391.4 846 391.4 Z", "cx": 853.7, "cy": 405.0, "lx": 853.7, "ly": 405.0, "lSize": 3.6, "area": 11.5}, {"id": "cw", "name": "Curaçao", "capital": "Curaçao", "flag": "🇨🇼", "color": "#f97316", "population": 7, "treasury": 403, "tax": 34, "trade": 29, "oil": 6, "portFee": 27, "army": 24, "upkeep": 5, "infraCost": 8, "foreignCost": 4, "stability": 67, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M599 424.5l-0.3 0-0.4-0.3-0.3-0.1-0.3-0.3-0.1-0.2-0.3-0.1-0.2-0.4-0.3-0.3 0.1-0.5 0.5 0.3 0.1 0.5 0.4 0.4 0.7 0.2 0.2 0.3 0.3 0.4-0.1 0.1z", "cx": 597.9, "cy": 423.5, "lx": 597.9, "ly": 423.5, "lSize": 3.6, "area": 1.3}, {"id": "cayman_isl", "name": "Cayman Islands", "capital": "Cayman Islands", "flag": "🏳️", "color": "#a855f7", "population": 18, "treasury": 459, "tax": 30, "trade": 23, "oil": 7, "portFee": 29, "army": 36, "upkeep": 8, "infraCost": 8, "foreignCost": 3, "stability": 83, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 532.7 377.8 533 377.9 533.2 377.5 533.6 377.6 534.1 377.6 534.2 377.8 534 378 533.8 377.9 533.4 378 533.2 378.1 532.5 378.1 532.7 377.8 Z M 540.8 375.3 540.1 375.6 540.3 375.3 540.8 375.3 Z M 541.4 375.4 541.3 375.3 542.1 375 541.9 375.3 541.4 375.4 Z", "cx": 533.4, "cy": 377.8, "lx": 533.4, "ly": 377.8, "lSize": 3.6, "area": 0.8}, {"id": "cyp", "name": "Kıbrıs", "flag": "🇨🇾", "regime": "dem_rep", "color": "#f59e0b", "treasury": 520, "oil": 4, "tax": 38, "trade": 42, "portFee": 22, "army": 22, "upkeep": 10, "infraCost": 14, "foreignCost": 4, "stability": 80, "ports": true, "strait": false, "population": 1.2, "religion": "christian", "capital": "Lefkoşa", "path": "M 1168.2 276.7 1168.3 276.9 1168.6 277.3 1168.2 277.2 1167.9 277.2 1167.5 277.4 1167.2 277.1 1167.2 276.8 1167.5 276.7 1167.7 276.8 1168.2 276.7 Z M 1166.5 277.2 1166.5 277.3 1166.3 277.5 1166.2 278.1 1166.1 278.3 1165.8 278.3 1165.6 278.5 1165.1 278.7 1164.9 278.8 1164.3 279.1 1163.9 279 1163.4 279.1 1163.1 279.5 1162.9 279.2 1162.6 279.3 1162.4 279.3 1162.1 279 1161.7 279.3 1161.2 279.3 1160.7 279.1 1160.2 279 1159.8 278.7 1159.5 278.1 1159.2 277.8 1159 277.1 1158.8 276.8 1158.9 276.5 1159.4 276.8 1159.8 276.7 1160 276.4 1160.1 276.1 1160.4 276 1160.6 276.1 1160.8 275.9 1161 275.9 1161.1 276.3 1161.6 276.5 1161.7 276.7 1162.3 276.7 1162.9 276.2 1163.3 276.3 1163.6 276.1 1163.9 276.2 1164.3 276.4 1164.5 276.1 1164.8 276.1 1165.1 276.5 1165.1 277.1 1165.4 276.9 1165.7 277.1 1165.8 277 1166.5 277.2 Z", "lx": 1162.6, "ly": 277.7, "lSize": 3.6, "cx": 1162.6, "cy": 277.7, "area": 18.2}, {"id": "dm", "name": "Dominica", "capital": "Dominica", "flag": "🇩🇲", "color": "#3b82f6", "population": 10, "treasury": 346, "tax": 25, "trade": 28, "oil": 5, "portFee": 24, "army": 23, "upkeep": 5, "infraCost": 6, "foreignCost": 4, "stability": 58, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M642 401.7l0.5 0.1 0.2 0.5 0 0.6-0.1 0.8-0.1 0.2-0.2 0.1-0.4 0.2 0.1-0.4-0.1-0.2-0.1-0.7-0.3-0.5 0-0.3 0.1-0.3 0-0.3 0.2 0 0.2 0.2z", "cx": 642.2, "cy": 402.7, "lx": 642.2, "ly": 402.7, "lSize": 3.6, "area": 2.1}, {"id": "falkland_i", "name": "Falkland Adaları", "capital": "Stanley", "flag": "🇫🇰", "color": "#a855f7", "population": 9, "treasury": 315, "tax": 30, "trade": 24, "oil": 7, "portFee": 29, "army": 36, "upkeep": 8, "infraCost": 8, "foreignCost": 3, "stability": 83, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 697.4 836.2 697.8 836.1 697.8 836.5 697 836.2 697.3 835.9 697.5 835.8 697.4 836.2 Z M 696.7 834.8 696.9 835 697.3 835.1 697.4 835.5 697.1 835.6 697 835.2 696.8 835 696.7 834.8 Z M 702.9 834 703.1 834.1 703 834.5 702.7 834.4 702.5 834.1 702.8 833.9 702.9 834 Z M 690.8 833.1 690.8 833.3 690.9 833.6 690.5 833.7 690.2 833.6 690 833.4 689.7 833.3 689.6 832.9 689.8 832.9 689.9 832.7 690.2 832.6 690.4 832.7 690.1 833 690.4 833.1 690.7 832.8 690.8 833.1 Z M 693.7 831.8 693.3 831.6 692.8 831.3 692 831 692.1 830.6 691.4 830.5 691.1 830.4 690.8 830 691 829.9 691.8 830.2 692.6 830.6 693.1 830.7 693.5 830.8 693.8 830.5 693.9 830.2 694.1 830.3 694.5 830.1 694.6 830.3 695.1 830.3 695.1 830.6 695.4 830.6 696.3 830.4 696.4 830.6 696.7 830.6 697.1 830.5 696.8 830.3 696.7 830 697.1 830 697.7 830.2 697.8 830.6 697.4 831.1 697.5 831.4 697.3 831.6 696.9 831.6 696.6 832.4 696.3 832.7 696 833.3 695.9 833.6 695.4 833.9 695.3 833.7 694.9 833.7 694.9 834 694.1 833.9 694 834 694.3 834.4 694.2 834.5 694 834.9 693.6 834.9 693.3 835.3 693 835.4 692.8 835.4 692.6 835.1 692.2 834.8 692.2 834.6 691.7 834.6 692.3 835 691.9 835 691.4 834.7 691.2 834.6 690.8 834.4 690.5 834.2 690.5 834 691.2 834.2 691.8 834 691.3 833.8 691.2 833.7 692.1 833.7 692.5 833.8 692.8 834 692.8 833.8 693.2 833.7 693.3 833.4 692.9 833.2 692.7 832.7 692.8 832.5 693.4 832.5 693.6 832.6 694 832.5 693.9 832.2 693.1 832.2 693.1 832.3 692.7 832.5 692.1 832.5 691.6 832.2 691.6 831.9 692.3 832.1 692.9 831.9 693.2 831.9 693.7 831.8 694.1 832 694.1 831.9 693.7 831.8 Z M 695.3 829.9 695.6 829.9 695.9 830.2 695.6 830.3 695.3 830.3 695.3 829.9 Z M 694.3 829.9 694 829.9 693.9 829.6 694.3 829.7 694.3 829.9 Z M 692.9 829.7 693.5 829.6 693.7 829.9 693.4 830.3 693.2 830.2 692.9 830.3 692.6 830.1 692.9 829.9 693.2 830.1 693.3 829.9 692.8 829.8 692.9 829.7 Z M 700.1 829.8 700.7 829.8 700.8 829.7 701.3 829.6 701.7 829.8 702.1 830.1 702.2 830.4 702.2 830.5 701.7 830.6 701.5 830.3 701.3 830.2 701.2 830.5 701.4 830.6 701.5 830.9 701.8 830.7 702 830.8 702.1 831.2 702.4 831.3 702.5 831.2 703 831.5 703.1 831.1 702.3 830.9 702.4 830.4 702.7 830.2 704.2 830.1 704.9 830.7 705.1 830.8 705.1 831.2 704.5 831.1 704 830.9 703.4 831.1 703.7 831.3 704.1 831.4 705 831.5 705.3 831.6 705.4 831.8 705.2 832.3 704.7 832.3 704.6 832.4 703.9 832.5 703.4 832.7 703.7 832.9 702.8 833.3 702.4 833.2 701.9 833.3 701.2 833.3 700.6 833.1 700 832.7 700 833 700.3 833.2 700.9 833.4 701.2 833.7 701.4 833.6 701.8 833.7 702.2 834 702 834.1 702.2 834.6 702 834.6 701.7 834.3 701.3 834.2 700.8 834.6 700.6 834.3 700.3 834.1 700 834.1 699.5 833.9 699.3 834 699.5 834.4 699.8 834.4 700 834.6 699.8 834.7 700.5 835.3 700.3 835.4 699.9 835.2 699.6 835.2 699.3 834.9 699 834.8 698.7 834.7 698.6 835.3 699.1 835.4 699.1 835.7 699 835.9 698.6 835.8 698.5 835.6 698 835.4 697.9 835.2 697.7 835.2 697.3 834.7 697.6 834.3 697.6 834.1 697.2 833.6 697.2 833.4 697.7 833.2 697.6 833 698.1 832.9 698 832.6 698.6 832.2 699.2 832 699.6 832.4 699.6 832.8 699.9 832.7 699.4 832.1 699.5 831.8 698.9 831.6 698.5 831.3 698.6 831.1 699 831.3 699.1 830.8 698.4 830.6 698.5 830.3 698.7 830.4 699 830.2 699.3 830.2 699.5 829.9 699.2 829.6 699.6 829.6 700.1 829.8 Z M 695.1 829.4 695.8 829.4 696 829.6 696.2 829.4 696.4 829.5 696.6 829.8 696.4 829.9 696 829.8 695.6 829.6 694.8 829.5 694.9 829.3 695.1 829.4 Z M 688.3 828.3 687.8 828.2 687.9 828 688.3 828.3 Z", "cx": 700.9, "cy": 832.3, "lx": 700.9, "ly": 832.3, "lSize": 3.6, "area": 45.2}, {"id": "faeroe_isl", "name": "Faeroe Islands", "capital": "Faeroe Islands", "flag": "🏳️", "color": "#a855f7", "population": 21, "treasury": 387, "tax": 30, "trade": 28, "oil": 7, "portFee": 29, "army": 24, "upkeep": 5, "infraCost": 8, "foreignCost": 4, "stability": 83, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 955.6 112 956 112.2 956.3 112.2 956.4 112.4 956.4 112.8 956.6 113.1 956.5 113.3 955.9 112.9 955.7 112.5 955.5 112.3 955.3 112 955.6 112 Z M 955.9 110.4 956.7 110.6 956.9 110.8 956.8 111.2 956.7 111.3 956.3 110.8 955.8 110.7 955.6 110.3 955.9 110.4 Z M 954.62 109.03999999999999 954.7 109.2 955 109.2 955 109.5 954.6 109.5 954.4 109.7 953.8 109.5 953.6 109.4 953.4 109.1 953.9 109 954 108.9 954.5571428571428 108.99285714285715 954.3 108.8 954.5 108 955 108.1 955.3 108.6 955.3 108.7 955.9 108.9 956.2 109.4 956.5 109.6 956.4 110.2 955.9 109.8 955.7 109.6 955.5 109.5 955.4 109.3 955.2 109.1 954.7 109.1 954.62 109.03999999999999 Z M 958.3 108.4 958.1 108.2 958.4 108 958.3 108.4 Z M 955.9 108.9 955.5 108.7 955.2 108.4 955.1 108.1 955.2 108 955.6 107.9 955.9 107.9 956.5 108.3 956.4 108.5 956.5 108.7 957.1 108.9 957.1 109.1 956.7 109.4 955.9 108.9 Z M 958.1 108.3 957.8 108.7 957.5 108.5 957.2 108.5 957.4 108.2 957.3 107.8 957.4 107.7 957.6 108.1 958.1 108.3 Z M 957.2 108.3 957 108.3 956.8 107.9 956.9 107.6 957.1 108 957.2 108.3 Z", "cx": 955.0, "cy": 109.1, "lx": 955.0, "ly": 109.1, "lSize": 3.6, "area": 5.6}, {"id": "federated_", "name": "Federated States of Micronesia", "capital": "Federated States of Micronesia", "flag": "🏳️", "color": "#7c3aed", "population": 20, "treasury": 446, "tax": 29, "trade": 29, "oil": 2, "portFee": 16, "army": 27, "upkeep": 6, "infraCost": 7, "foreignCost": 4, "stability": 70, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 1909.4 467.7 1909.2 468 1908.7 467.9 1908.7 467.7 1909.2 467.3 1909.4 467.7 Z M 1881.2 457.1 1881.6 457.1 1881.9 457.3 1882 457.7 1881.8 457.8 1881.9 458 1881.8 458.2 1881.2 458.2 1881 458 1881 457.8 1880.8 457.5 1880.8 457.2 1881.2 457.1 Z M 1766.5 440.5 1766.6 440.8 1766.3 440.8 1766 441.3 1765.9 441.2 1766.2 440.4 1766.6 440.3 1766.5 440.5 Z", "cx": 1881.4, "cy": 457.6, "lx": 1881.4, "ly": 457.6, "lSize": 3.6, "area": 1.6}, {"id": "gd", "name": "Grenada", "capital": "Grenada", "flag": "🇬🇩", "color": "#8b5cf6", "population": 10, "treasury": 376, "tax": 31, "trade": 23, "oil": 2, "portFee": 18, "army": 33, "upkeep": 7, "infraCost": 8, "foreignCost": 3, "stability": 68, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M639.2 424.5l-0.4 0.3-0.2-0.1-0.1-0.5 0.2-0.5 0.3-0.4 0.3 0 0.1 0.3-0.1 0.7-0.1 0.2z", "cx": 639.0, "cy": 424.0, "lx": 639.0, "ly": 424.0, "lSize": 3.6, "area": 0.9}, {"id": "gu", "name": "Guam", "capital": "Guam", "flag": "🇬🇺", "color": "#059669", "population": 9, "treasury": 435, "tax": 30, "trade": 26, "oil": 4, "portFee": 23, "army": 24, "upkeep": 5, "infraCost": 8, "foreignCost": 4, "stability": 75, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1800.8 415.5l-0.1 0.4 0 0.6-0.1 0.3-0.3 0-0.2-0.3-0.1-0.5 0-0.5 0.6-0.5 0.1-0.2 0.1-0.5 0.2-0.1 0.1 0.2 0.4 0.1-0.2 0.5-0.5 0.5z", "cx": 1800.6, "cy": 415.5, "lx": 1800.6, "ly": 415.5, "lSize": 3.6, "area": 1.7}, {"id": "saint_kitt", "name": "Saint Kitts and Nevis", "capital": "Saint Kitts and Nevis", "flag": "🏳️", "color": "#64748b", "population": 15, "treasury": 456, "tax": 27, "trade": 23, "oil": 6, "portFee": 26, "army": 33, "upkeep": 7, "infraCost": 7, "foreignCost": 3, "stability": 72, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 636.3 392 636 392 635.9 391.8 636.1 391.4 636.3 391.4 636.4 391.6 636.3 392 Z M 635.6 390.5 635.5 390.8 635.3 390.8 634.9 390.6 634.7 390.4 635 390 635.5 390.4 635.6 390.5 Z", "cx": 635.2, "cy": 390.4, "lx": 635.2, "ly": 390.4, "lSize": 3.6, "area": 0.6}, {"id": "lc", "name": "Saint Lucia", "capital": "Saint Lucia", "flag": "🇱🇨", "color": "#3b82f6", "population": 13, "treasury": 334, "tax": 25, "trade": 21, "oil": 0, "portFee": 12, "army": 23, "upkeep": 5, "infraCost": 6, "foreignCost": 3, "stability": 58, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M643.7 413.8l-0.2-0.2-0.4-0.2-0.1-0.2 0-0.6 0.1-0.2 0.7-1.1 0.3 0.2 0 0.7-0.1 0.8-0.1 0.4-0.2 0.4z", "cx": 643.6, "cy": 412.6, "lx": 643.6, "ly": 412.6, "lSize": 3.6, "area": 1.8}, {"id": "mf", "name": "Saint-Martin", "capital": "Saint-Martin", "flag": "🇲🇫", "color": "#14b8a6", "population": 10, "treasury": 316, "tax": 31, "trade": 23, "oil": 0, "portFee": 12, "army": 33, "upkeep": 7, "infraCost": 8, "foreignCost": 3, "stability": 64, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M634.2 386l-0.4-0.1 0.2-0.3 0.3-0.1-0.1 0.5z", "cx": 634.1, "cy": 385.8, "lx": 634.1, "ly": 385.8, "lSize": 3.6, "area": 0.1}, {"id": "mv", "name": "Maldives", "capital": "Maldives", "flag": "🇲🇻", "color": "#7c3aed", "population": 17, "treasury": 428, "tax": 35, "trade": 28, "oil": 2, "portFee": 16, "army": 25, "upkeep": 6, "infraCost": 9, "foreignCost": 4, "stability": 84, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M1402.9 474.8l0 0.2-0.2-0.1 0.2-0.2 0 0.1z", "cx": 1402.8, "cy": 474.9, "lx": 1402.8, "ly": 474.9, "lSize": 3.6, "area": 0.0}, {"id": "mh", "name": "Marshall Islands", "capital": "Marshall Islands", "flag": "🇲🇭", "color": "#6366f1", "population": 20, "treasury": 416, "tax": 35, "trade": 26, "oil": 4, "portFee": 22, "army": 25, "upkeep": 6, "infraCost": 9, "foreignCost": 4, "stability": 72, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1953.8 456l1 0.4-0.2 0-0.8-0.4z", "cx": 1954.4, "cy": 456.3, "lx": 1954.4, "ly": 456.3, "lSize": 3.6, "area": 0.0}, {"id": "mlt", "name": "Malta", "flag": "🇲🇹", "regime": "dem_rep", "color": "#e11d48", "treasury": 480, "oil": 2, "tax": 34, "trade": 38, "portFee": 20, "army": 10, "upkeep": 5, "infraCost": 12, "foreignCost": 4, "stability": 88, "ports": true, "strait": false, "population": 0.5, "religion": "christian", "capital": "Valletta", "path": "M 1063.9 271.7 1063.7 272 1063.2 271.8 1062.7 271.5 1062.7 271 1062.6 270.9 1063.2 270.9 1063.6 271.2 1063.8 271.4 1063.9 271.7 Z M 1062.3 270.6 1061.8 270.5 1061.8 270.3 1062.2 270.2 1062.6 270.5 1062.3 270.6 Z", "lx": 1063.3, "ly": 271.4, "lSize": 3.6, "cx": 1063.3, "cy": 271.4, "area": 1.1}, {"id": "northern_m", "name": "Northern Mariana Islands", "capital": "Northern Mariana Islands", "flag": "🏳️", "color": "#f97316", "population": 19, "treasury": 415, "tax": 34, "trade": 27, "oil": 4, "portFee": 21, "army": 28, "upkeep": 6, "infraCost": 8, "foreignCost": 4, "stability": 67, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 1802.5 411.1 1802.4 411.2 1802.2 411.1 1802.1 410.9 1802.6 410.7 1802.8 410.9 1802.5 411.1 Z M 1804 406 1803.8 406 1803.5 405.4 1803.6 405.1 1803.9 405.1 1803.9 405.4 1804.1 405.6 1804 406 Z M 1804.5 404.4 1804.3 404.6 1804.4 404.9 1804 404.9 1804 404.2 1804.1 404 1804.5 403.8 1804.4 404.3 1804.5 404.4 Z M 1802.6 396.9 1802.3 396.9 1802.2 396.7 1802.6 396.7 1802.6 396.9 Z M 1800.7 385.9 1800.6 385.7 1800.6 385.2 1800.9 385.1 1801.1 385.4 1800.7 385.9 Z M 1799.5 381.6 1799.1 381.5 1799.1 381.2 1799.3 381.1 1799.5 381.3 1799.5 381.6 Z", "cx": 1804.2, "cy": 404.4, "lx": 1804.2, "ly": 404.4, "lSize": 3.6, "area": 1.4}, {"id": "ms", "name": "Montserrat", "capital": "Montserrat", "flag": "🇲🇸", "color": "#2563eb", "population": 17, "treasury": 308, "tax": 35, "trade": 29, "oil": 4, "portFee": 22, "army": 29, "upkeep": 6, "infraCost": 9, "foreignCost": 4, "stability": 60, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M638.2 393.9l0.2 0.4 0 0.3-0.2 0.2-0.2-0.1-0.1-0.3 0.3-0.5z", "cx": 638.2, "cy": 394.4, "lx": 638.2, "ly": 394.4, "lSize": 3.6, "area": 0.3}, {"id": "mauritius", "name": "Mauritius", "capital": "Port Louis", "flag": "🇲🇺", "color": "#eab308", "population": 14, "treasury": 365, "tax": 32, "trade": 24, "oil": 5, "portFee": 25, "army": 26, "upkeep": 6, "infraCost": 8, "foreignCost": 3, "stability": 85, "regime": "Cumhuriyet", "religion": "hindu", "strait": false, "path": "M 1307.7 630.8 1308.1 631.7 1307.9 632.3 1307.5 632.7 1307.6 633 1307.3 633.3 1306.8 633.5 1306.3 633.5 1305.7 633.4 1305.6 633.5 1305.3 633.2 1305.5 633 1305.6 632.6 1305.7 631.9 1305.9 631.5 1306.4 631.1 1306.5 630.9 1306.7 630.4 1307.1 630.1 1307.5 630.2 1307.7 630.8 Z M 1339.5 628.7 1339.2 628.4 1339.6 628.2 1339.9 628.1 1340.1 628.2 1340 628.4 1339.5 628.7 Z", "cx": 1306.8, "cy": 632.0, "lx": 1306.8, "ly": 632.0, "lSize": 3.6, "area": 6.1}, {"id": "new_caledo", "name": "Yeni Kaledonya", "capital": "Noumea", "flag": "🇳🇨", "color": "#22c55e", "population": 16, "treasury": 397, "tax": 28, "trade": 27, "oil": 4, "portFee": 21, "army": 30, "upkeep": 7, "infraCost": 7, "foreignCost": 4, "stability": 77, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 1915.2 646.9 1915 647 1914.8 647.4 1914.4 647.2 1914.6 646.7 1914.7 646.5 1915 646.6 1915.2 646.9 Z M 1919.6 639.1 1919.5 639.2 1919.7 639.6 1920 639.6 1920.4 639.4 1920.3 640 1920.1 640.2 1920 640.6 1919.5 640.9 1919.1 640.7 1919.1 640.6 1918.8 640.3 1918.9 640.1 1918.7 639.9 1918.8 639.5 1918.7 639.1 1918.8 639.1 1919.2 639.2 1919.6 639.1 Z M 1916.9 634.8 1916.7 635.3 1916.7 635.7 1916.5 636 1916.8 636.2 1917 636.3 1917.1 636.5 1917 636.7 1917.3 637.1 1917.1 637.1 1916.9 637.6 1916.7 637.8 1916.4 637.7 1916.2 637.4 1916.1 637.2 1915.5 637.1 1915.2 636.6 1915.2 636.4 1915.1 636.1 1915.4 636.1 1915.7 635.9 1916.1 635.6 1916.2 635.3 1915.8 635.1 1915.4 635.2 1915.6 634.8 1915.9 634.7 1916.1 634.8 1916.5 634.5 1916.9 634.8 Z M 1913.5 633.2 1913.2 633.8 1913.1 634.1 1913.4 634.1 1912.9 634.6 1912.7 634.8 1912.6 634.6 1912.9 634.2 1913.1 633.7 1913.5 633.2 Z M 1913.5 633.2 1913.3 632.8 1913.7 632.8 1913.8 633.2 1913.5 633.2 Z M 1899.6 630.8 1899.8 630.9 1900.3 631.8 1900.6 632.1 1900.9 632 1901.1 631.7 1902 632.2 1902.3 632.7 1903 633.3 1903.3 633.7 1903.4 634 1903.8 634.4 1903.9 634.6 1904.1 634.6 1904.4 634.9 1905.3 635.1 1905.4 635.4 1905.4 635.8 1905.7 636.2 1906.1 636.3 1905.8 636.8 1905.9 637 1906.3 637.5 1906.4 637.5 1906.8 638 1906.7 638.4 1907.4 638.6 1907.8 639.1 1908.1 639.1 1908.4 639.3 1908.9 639.7 1908.8 640 1909.1 640 1909.5 640.5 1910.1 640.9 1910.1 641.1 1910.4 641.2 1910.7 641.5 1910.7 641.7 1911 642.3 1911.4 642.7 1911.5 642.6 1911.9 643.2 1912.4 643.3 1912.7 643.6 1912.7 644 1912.8 644.4 1912.9 644.5 1912.7 645.1 1912 645.5 1911.9 645.2 1911.6 645.3 1911.3 645.6 1910.7 644.8 1910.3 644.8 1910.2 644.6 1910 644.6 1909.8 644.9 1908.9 644 1908.7 644 1908.3 643.5 1908.4 642.7 1908.1 642.7 1907.7 642.7 1907.4 642.5 1907.3 642.3 1907.1 642.2 1906.8 642.2 1906.8 641.9 1906.6 641.4 1906.2 641.5 1905.4 641 1905.3 640.8 1905.3 640.5 1905 640.7 1904.4 640.4 1904.3 640 1903.9 639.7 1903.7 639.2 1903.2 639.1 1903.4 638.9 1903.1 638.6 1902.8 638.5 1902.5 637.8 1902.5 637.4 1902.3 637.1 1902 637.1 1901.8 636.5 1901.9 636.3 1901.2 635.9 1900.9 635.7 1900.5 635.1 1900.8 634.9 1900.6 634.7 1900.4 634.4 1900.4 633.9 1899.9 633.6 1899.9 633 1899.7 632.7 1900 632.7 1900.1 632.4 1900 632.2 1899.4 632.2 1899.2 631.9 1899.7 631.2 1899.4 630.9 1899.6 630.8 Z M 1900.7 631.1 1900.4 631 1900.5 630.6 1900.7 631.1 Z M 1898.4 628.7 1898.2 628.9 1898.1 628.5 1898.3 628.3 1898.4 628.7 Z", "cx": 1905.8, "cy": 638.7, "lx": 1905.8, "ly": 638.7, "lSize": 3.6, "area": 58.2}, {"id": "nr", "name": "Nauru", "capital": "Nauru", "flag": "🇳🇷", "color": "#64748b", "population": 15, "treasury": 381, "tax": 36, "trade": 22, "oil": 4, "portFee": 23, "army": 34, "upkeep": 7, "infraCost": 9, "foreignCost": 3, "stability": 65, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1933 505.3l-0.2 0-0.1-0.3 0.3 0 0 0.3z", "cx": 1932.9, "cy": 505.1, "lx": 1932.9, "ly": 505.1, "lSize": 3.6, "area": 0.1}, {"id": "pw", "name": "Palau", "capital": "Palau", "flag": "🇵🇼", "color": "#84cc16", "population": 18, "treasury": 459, "tax": 30, "trade": 27, "oil": 7, "portFee": 29, "army": 32, "upkeep": 7, "infraCost": 8, "foreignCost": 4, "stability": 59, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1747.7 453.1l-0.2 0.4 0.1 0.1-0.2 0.6 0.1 0.2-0.5 0.2-0.2-0.7 0.3-0.2-0.2-0.2 0.3-0.6 0.3-0.1 0.2 0.3z", "cx": 1747.2, "cy": 453.7, "lx": 1747.2, "ly": 453.7, "lSize": 3.6, "area": 0.9}, {"id": "puerto_ric", "name": "Porto Riko", "capital": "San Juan", "flag": "🇵🇷", "color": "#d97706", "population": 13, "treasury": 349, "tax": 28, "trade": 24, "oil": 6, "portFee": 27, "army": 30, "upkeep": 7, "infraCost": 7, "foreignCost": 3, "stability": 69, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 607.1 385.9 606.8 385.7 606.9 385.5 607.2 385.5 607.3 385.6 607.1 385.9 Z M 621.7 385.4 621.5 385.4 620.6 385.7 620 385.7 620.2 385.5 620.6 385.3 621 385.2 621.6 385.3 621.7 385.4 Z M 612.2 383 612.8 383.1 613.4 383.1 613.7 383.2 614.3 383.1 614.6 383.2 615 383.1 615.2 383.2 615.7 383.1 616.1 383.2 616.4 383.2 617.2 383.4 617.2 383.2 617.8 383.4 617.9 383.3 618.7 383.4 618.9 383.6 619.1 383.6 619.7 383.9 619.9 383.8 619.8 384.5 620 384.8 619.1 385.1 618.8 385.5 618.5 386.1 618.2 386.3 617.9 386.4 617.5 386.4 616.9 386.5 616.6 386.7 615.9 386.6 615.7 386.4 615.2 386.6 614.9 386.3 614.2 386.5 613.3 386.4 613 386.5 612.4 386.6 612.2 386.7 612 386.5 611.6 386.4 611.3 386.6 610.7 386.5 611 385.8 611 385.4 611.2 385 611 384.4 610.8 384.3 610.7 383.9 611.1 383.7 611.3 383.6 611.3 383.1 611.7 382.9 612.2 383 Z", "cx": 615.0, "cy": 384.8, "lx": 615.0, "ly": 384.8, "lSize": 3.6, "area": 27.6}, {"id": "french_pol", "name": "French Polynesia", "capital": "French Polynesia", "flag": "🏳️", "color": "#f59e0b", "population": 21, "treasury": 447, "tax": 30, "trade": 20, "oil": 2, "portFee": 17, "army": 32, "upkeep": 7, "infraCost": 8, "foreignCost": 3, "stability": 67, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 195.3 679.3 195.2 679.2 195 678.9 195.1 678.7 195.4 678.9 195.3 679.3 Z M 205.6 641.2 205.5 641.3 205.2 641.1 205.4 640.9 205.6 641.2 Z M 199.4 616.5 199.2 616.4 199.4 615.8 199.9 615.4 200.2 615.4 200.2 615.6 200 616 199.4 616.5 Z M 151.7 615.5 152.4 615.7 152.7 616.1 152.7 616.4 152.5 616.5 152 616.4 151.6 615.8 151.5 615.6 150.9 615.8 150.7 615.8 150.1 615.7 149.9 615.3 149.6 614.8 149.6 614.5 149.7 614.3 150.2 614.2 150.7 614.2 151.2 614.4 151.4 614.8 151.5 615.4 151.7 615.5 Z M 148.7 614 148.5 614.6 148 614.4 148.1 614.1 148.6 613.9 148.7 614 Z M 141.1 609.7 140.9 609.8 140.7 609.5 141 609.4 141.1 609.7 Z M 139 610.1 138.7 610.3 138.4 610.3 138.2 609.5 138.4 609.3 139.1 610.1 139 610.1 Z M 138 608.3 138.2 608.4 138.2 608.9 137.8 608.7 137.7 608.4 138 608.3 Z M 166.3 605.4 166 605.5 166.1 605.2 166.3 605.4 Z M 204.3 569.5 204 569.5 204 569.1 203.8 568.8 204.2 568.9 204.3 569.3 204.3 569.5 Z M 201.2 566 201 566 201 565.6 201.2 565.3 201.5 565.5 201.3 565.7 201.2 566 Z M 202.4 564.4 202.4 564.7 202 564.8 201.4 564.8 201.4 565.1 201 565 200.8 564.8 200.7 564.5 201.4 564.1 201.7 564.1 201.9 564.3 202.4 564.4 Z M 195.5 561.8 195.5 562.2 195.5 562.4 195.2 562.4 194.9 562 195.2 561.7 195.5 561.8 Z M 197.9 558.8 198.2 558.9 198.3 559 197.7 559.2 197.6 558.9 197.9 558.8 Z M 194.2 558.2 195.1 558.3 195.4 558.6 195.4 558.8 195 559.1 194.2 559.1 194.1 558.6 194 558.2 194.2 558.2 Z", "cx": 150.9, "cy": 615.2, "lx": 150.9, "ly": 615.2, "lSize": 3.6, "area": 7.8}, {"id": "solomon_is", "name": "Solomon Adaları", "capital": "Honiara", "flag": "🇸🇧", "color": "#ec4899", "population": 18, "treasury": 339, "tax": 30, "trade": 28, "oil": 2, "portFee": 17, "army": 36, "upkeep": 8, "infraCost": 8, "foreignCost": 4, "stability": 63, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 1926.8 576.2 1927.1 576.4 1927 576.8 1927.3 576.8 1927.3 577 1926.5 577 1926.2 576.5 1926.4 576.2 1926.8 576.2 Z M 1888.5 575.6 1888.7 575.6 1889.7 576.4 1890.2 576.7 1891.1 577.4 1891 577.7 1890.8 577.7 1890.6 577.9 1890.4 577.6 1890.3 577.6 1890.1 577.4 1890 577 1889.6 576.9 1889.6 576.6 1889.3 576.5 1889.2 576.6 1889 576.6 1888.1 576.2 1887.9 575.8 1888.2 575.4 1888.5 575.6 Z M 1925.4 574.1 1925.2 574.4 1924.9 574.2 1924.9 574 1925.2 573.8 1925.4 574.1 Z M 1923.1 570.2 1923.2 570.3 1923.5 570.3 1923.4 570.7 1922.9 570.9 1922.6 570.9 1922.2 571 1921.8 571.6 1921.7 571.3 1921.4 571.4 1921.2 571.2 1921.2 570.9 1921.7 570.8 1921.7 570.6 1922 570.2 1922.7 570.3 1923.1 570.2 Z M 1896.8 567.4 1897.1 567.3 1897.7 567.6 1898.2 568.1 1898.5 568.4 1898.7 568.4 1898.9 568.6 1899.1 568.6 1899.4 568.9 1899.7 568.8 1900.1 568.9 1900.3 569.1 1900.7 569.1 1901 569 1901.2 569.3 1901.4 570.1 1901.7 570.4 1901.7 570.9 1901.5 571.1 1901.6 571.4 1901.2 571.2 1900.9 571.4 1900.6 571.3 1900.1 571 1899.9 571 1899.3 570.8 1898.9 570.7 1898.7 570.4 1898.4 570.2 1898.1 570.1 1897.9 569.8 1897.5 569.6 1897.7 569.2 1897.6 568.8 1897.6 568.4 1897.4 568.3 1896.8 568.1 1896.5 568.2 1896.4 568 1896.5 567.7 1896.6 567.4 1896.8 567.4 Z M 1900.8 564 1900.7 564.2 1900.7 564.9 1900.5 564.7 1900.5 564.2 1900.8 564 Z M 1897.9 562.2 1898.2 563.1 1898.4 563.5 1898.4 563.9 1898.5 564.4 1898.3 564.7 1897.9 564 1897.8 564.3 1897.5 563.8 1897.6 562.8 1897.7 562.6 1897.7 562.3 1897.9 562.2 Z M 1889.5 562.4 1889.8 562.4 1890.1 562.3 1890.5 562.4 1890.6 562.3 1891.1 562.3 1891.9 562.3 1892.1 562.6 1892.4 562.7 1892.6 563 1892.8 563 1893 563.1 1893.4 563.5 1893.4 564.1 1893.6 564.1 1894 564.3 1894.1 564.6 1894.1 565.2 1894 565.3 1893.3 565.5 1893.1 565.6 1892.7 565.5 1892.3 565.3 1891.9 565.3 1891.8 565.1 1891.3 564.8 1890.7 564.8 1890.2 564.9 1889.7 564.9 1889.2 564.8 1888.9 564.6 1888.6 564.7 1888.3 564.3 1888 564.1 1887.7 563.3 1887.5 562.9 1887.7 562.7 1887.6 562.5 1887.6 561.8 1887.7 561.5 1888.3 561.2 1888.7 561.4 1889.1 561.9 1889.2 562.2 1889.5 562.4 Z M 1891.8 560 1892.3 560.5 1892 560.8 1891.7 560.6 1891.7 560.5 1891.8 560 Z M 1891.8 560 1891.6 560.4 1891.5 560.4 1891.1 560.1 1890.8 560.2 1890.6 560.1 1890.5 559.9 1890.8 559.8 1891 559.6 1891.5 559.7 1891.8 560 Z M 1885.2 559.5 1885.3 559.7 1885.5 559.8 1885.3 560.2 1884.9 560.4 1884.6 560 1885.2 559.5 Z M 1876.7 557.7 1876.9 558 1876.8 558.3 1876 557.9 1876.5 557.6 1876.7 557.7 Z M 1880.1 558.5 1879.8 558.3 1879.9 558 1880.2 557.7 1880.2 558.2 1880.3 558.4 1880.1 558.5 Z M 1879.2 556.7 1879.4 556.6 1879.8 556.6 1879.8 556.8 1879.4 557.1 1879.6 557.3 1879.6 557.6 1879.2 558 1879 558.1 1878.7 558 1878.3 557.6 1878.4 557 1878.7 556.9 1878.9 556.5 1879.2 556.4 1879.2 556.7 Z M 1875.6 556.8 1875.4 556.9 1875.2 557.4 1875.6 557.9 1875.1 557.7 1875.1 557.5 1875 557.2 1874.6 556.8 1874.6 556.6 1875 556.4 1875.1 556.1 1875.5 555.8 1875.8 556 1875.8 556.4 1875.6 556.8 Z M 1888.5 556.3 1888.7 556.5 1888.6 556.7 1888.4 556.6 1887.8 556.1 1888 555.7 1888.3 555.6 1888.5 555.8 1888.4 556.1 1888.5 556.3 Z M 1895 555.5 1895.4 556.3 1896 557.1 1896 557.4 1895.6 557.6 1895.6 558.1 1895.6 558.4 1895.7 558.6 1895.9 558.6 1896.1 558.9 1896.6 559.3 1896.7 559.8 1896.8 560.1 1897 560.3 1896.8 560.5 1897.1 560.8 1897 560.9 1897.1 561.4 1896.9 561.6 1897.2 561.9 1897.3 562.4 1897.5 562.9 1897.5 563.5 1897.4 563.6 1897.1 563.3 1896.8 562.8 1896.8 562.5 1896.5 562.1 1896.1 561.8 1895.8 561.5 1895.3 560.9 1894.9 560.6 1894.6 559.7 1894.4 558.7 1894.2 558 1894.2 557.5 1894.1 557.1 1894.5 556.7 1894.4 556.4 1893.9 555.7 1893.8 555.4 1893.9 555.3 1894.3 555.4 1894.5 555.5 1894.8 555.2 1895 555.5 Z M 1874.3 555.2 1874.1 554.8 1873.8 554.5 1874.2 554.5 1874.3 555.2 Z M 1874.2 554.2 1874.6 554.3 1874.7 554.4 1874.8 554.9 1874.6 554.9 1874.4 554.5 1874.2 554.2 Z M 1877.3 554.4 1877.2 554.7 1877.4 554.7 1877.9 554.7 1878.3 555.4 1878.3 555.6 1878.5 555.9 1878.6 556.4 1878.4 556.6 1878.4 556.9 1877.8 556.7 1877.6 556.5 1877.3 556.5 1876.9 556.2 1876.8 556 1876.7 555.7 1877.1 555.8 1876.8 555 1876.7 554.8 1876.2 554.9 1876 555 1875.6 555 1875.3 555.4 1874.9 555.2 1874.9 554.6 1875.1 554.4 1875.5 554.4 1875.5 554 1875.9 553.4 1876.3 553.1 1876.6 552.9 1877 553.2 1877.2 553.6 1877.1 554.3 1877.3 554.4 Z M 1871.4 554.4 1871.3 554.4 1871.1 553.6 1871.2 553.3 1871.2 552.9 1871.4 553 1871.5 553.4 1871.5 554.1 1871.4 554.4 Z M 1874.8 553.9 1874.5 554.1 1874.4 554 1874 554 1873.7 553.7 1873.6 553.4 1873.5 553.1 1873.6 552.8 1873.9 552.4 1874.4 552.2 1874.6 552.4 1874.9 552.9 1874.9 553.5 1874.8 553.9 Z M 1871.8 550.4 1872.2 550.9 1872.2 551 1872.9 551.4 1872.8 551.7 1872.2 552.4 1872.2 552.7 1871.9 552.8 1871.9 552.4 1871.7 552.4 1871.7 552 1871.5 551.6 1871.2 551.4 1871.1 551.1 1871.2 550.8 1871.4 550.6 1871.6 550.4 1871.8 550.4 Z M 1882.1 550.5 1882.4 550.7 1882.2 550.8 1881.7 550.9 1881.6 550.6 1881.8 550.4 1882.1 550.5 Z M 1883 550.5 1883.2 550.4 1883.7 550.7 1884 550.8 1884.2 551 1884.5 551.5 1884.8 551.6 1885.1 551.9 1885.1 552.2 1885.6 552.3 1885.6 552.6 1885.9 552.7 1886.2 552.6 1886.3 552.7 1886.7 552.9 1886.8 553.1 1887.1 553 1887.4 553.1 1887.5 553.4 1887.9 553.7 1888.2 554 1888.6 554.3 1889.6 555.3 1889.3 555.7 1889.6 556.2 1889.7 556.8 1889.4 556.7 1889.1 556.3 1888.4 555.5 1888 555.4 1887.5 555 1886.9 554.9 1886.8 554.6 1886.2 554.4 1885.7 553.9 1885.5 553.9 1884.7 553.3 1884.2 553 1884.2 552.8 1883.8 552.6 1883.6 552.4 1883.4 552 1883 551.7 1882.9 551.5 1882.9 551.1 1882.5 550.6 1882.3 550.5 1882.3 550.2 1883 550.5 Z M 1881.5 549.9 1881.7 550.1 1881.9 550 1882.2 550.2 1882.1 550.4 1881.8 550.3 1881.5 549.9 Z M 1877 549.3 1877.5 549.3 1877.3 549.5 1877 549.4 1877 549.3 Z M 1881.3 549.3 1881.1 549.8 1881 549.6 1881.3 549.3 Z M 1878.6 549.7 1878.1 549.8 1877.9 549.6 1878.2 549.2 1878.5 549.3 1878.6 549.7 Z M 1866.1 548.8 1866.3 549.1 1866.1 549.3 1865.8 549.2 1865.7 549.1 1866.1 548.8 Z M 1867.6 546.9 1867.9 547.1 1867.8 547.4 1867.1 547.6 1866.8 547.3 1867.1 546.7 1867.3 546.6 1867.6 546.9 Z M 1869.3 546 1869.3 546.5 1869.1 546.3 1869.1 546.1 1869.3 546 Z M 1872.2 544.5 1872.5 544.6 1872.9 545.1 1873.2 545.3 1873.5 545.4 1873.8 545.7 1874.6 546.1 1875 546.6 1875 547 1875.1 547.6 1875.3 547.8 1875.6 548.1 1875.8 548.1 1875.9 548.5 1876.6 548.8 1877 548.7 1877.1 548.8 1877.1 549.1 1876.8 549.2 1876.6 549.5 1876.1 549.3 1875.3 548.9 1874.8 548.9 1874.5 548.5 1873.8 548.1 1873.2 547.1 1872.6 546.1 1872.1 545.8 1871.4 545.1 1871.4 544.6 1871.4 544.4 1871.7 544.2 1872 544.3 1872.2 544.5 Z", "cx": 1890.6, "cy": 563.6, "lx": 1890.6, "ly": 563.6, "lSize": 3.6, "area": 78.5}, {"id": "s_o_tom_an", "name": "São Tomé and Principe", "capital": "São Tomé and Principe", "flag": "🏳️", "color": "#6366f1", "population": 11, "treasury": 362, "tax": 29, "trade": 26, "oil": 4, "portFee": 22, "army": 31, "upkeep": 7, "infraCost": 7, "foreignCost": 4, "stability": 58, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 1023.9 501.3 1023.7 501.3 1023.5 501.6 1023.3 501.6 1023.2 501.2 1023 500.4 1023 500.1 1023.4 499.6 1023.7 499.5 1024 499.2 1024.4 499.3 1024.6 499.7 1024.7 500 1024.6 500.4 1024.4 500.7 1024.1 501.1 1023.9 501.3 Z M 1028.5 491.5 1028.4 491.8 1028.2 491.9 1027.9 491.8 1027.9 491.5 1028.1 491.4 1028.1 491.1 1028.3 490.9 1028.6 491 1028.5 491.5 Z", "cx": 1023.8, "cy": 500.3, "lx": 1023.8, "ly": 500.3, "lSize": 3.6, "area": 3.1}, {"id": "sx", "name": "Sint Maarten", "capital": "Sint Maarten", "flag": "🇸🇽", "color": "#f59e0b", "population": 21, "treasury": 417, "tax": 36, "trade": 26, "oil": 4, "portFee": 23, "army": 26, "upkeep": 6, "infraCost": 9, "foreignCost": 4, "stability": 81, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M634.2 386l0 0.1-0.4-0.1 0-0.1 0.4 0.1z", "cx": 634.0, "cy": 386.0, "lx": 634.0, "ly": 386.0, "lSize": 3.6, "area": 0.0}, {"id": "seychelles", "name": "Seyşeller", "capital": "Victoria", "flag": "🇸🇨", "color": "#10b981", "population": 8, "treasury": 389, "tax": 32, "trade": 25, "oil": 0, "portFee": 13, "army": 34, "upkeep": 7, "infraCost": 8, "foreignCost": 4, "stability": 73, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 1249 562.1 1248.7 562.3 1248.2 562.3 1247.8 562.5 1247.4 562.5 1247.4 562.3 1247.9 562.3 1248.3 562.2 1248.7 561.9 1248.9 561.9 1249 562.1 Z M 1248.5 561.8 1248.3 561.9 1247.9 561.9 1247.9 561.7 1248.5 561.8 Z M 1300.4 531.5 1300.8 531.9 1300.6 532.2 1300.4 531.9 1300.1 531.7 1300.3 531.2 1300.4 531.5 Z", "cx": 1248.3, "cy": 562.2, "lx": 1248.3, "ly": 562.2, "lSize": 3.6, "area": 0.7}, {"id": "turks_and_", "name": "Turks and Caicos Islands", "capital": "Turks and Caicos Islands", "flag": "🏳️", "color": "#10b981", "population": 17, "treasury": 428, "tax": 35, "trade": 24, "oil": 2, "portFee": 16, "army": 29, "upkeep": 6, "infraCost": 9, "foreignCost": 3, "stability": 80, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 587.7 361.6 588.4 361.6 588.7 362 588.4 362 588.1 361.9 587.6 362 587.5 361.7 587.7 361.6 Z M 585 361.5 585.3 361.9 585.9 361.8 585.7 362 585.1 362 584.7 361.8 585 361.5 Z M 587.2 360.9 587.2 361.4 586.7 361.2 586.6 360.9 586.7 360.8 587.2 360.9 Z", "cx": 588.1, "cy": 361.8, "lx": 588.1, "ly": 361.8, "lSize": 3.6, "area": 0.8}, {"id": "tonga", "name": "Tonga", "capital": "Tonga", "flag": "🏳️", "color": "#14b8a6", "population": 10, "treasury": 301, "tax": 28, "trade": 27, "oil": 1, "portFee": 15, "army": 34, "upkeep": 7, "infraCost": 7, "foreignCost": 4, "stability": 85, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 14.7 639.5 14.2 639.2 14.2 639 14.5 638.8 14.7 639.5 Z M 11.9 637.4 12.2 637.4 12.6 637.7 12.9 637.8 13.1 637.4 13.4 637.7 13.1 638 13.2 638.2 13.1 638.4 12.9 638.3 12.6 638 11.9 637.8 11.9 637.4 Z M 11.1 628.8 10.9 628.9 10.8 628.4 11 628.5 11.1 628.8 Z M 15.5 621.3 15 621.6 14.8 621.6 14.7 621.5 15 621 15.3 621.1 15.5 621.3 Z M 1.4 602 1.3 602.1 1 602 1.1 601.8 1.4 601.8 1.4 602 Z", "cx": 12.7, "cy": 637.8, "lx": 12.7, "ly": 637.8, "lSize": 3.6, "area": 1.3}, {"id": "trinidad_a", "name": "Trinidad ve Tobago", "capital": "Port of Spain", "flag": "🇹🇹", "color": "#10b981", "population": 8, "treasury": 404, "tax": 35, "trade": 29, "oil": 6, "portFee": 28, "army": 25, "upkeep": 6, "infraCost": 9, "foreignCost": 4, "stability": 80, "regime": "Cumhuriyet", "religion": "mixed", "strait": false, "path": "M 642.8 432.2 642.6 432.7 642.3 433.1 642.1 433.2 642 433.6 642.2 434.2 642 434.3 642 435 642.2 435.3 642.4 435.5 642.2 435.7 642.1 436 642.1 436.7 641.9 436.8 641.5 437 641 437.1 640.7 437.1 640.2 437.2 639.7 437.1 639.3 437.2 639 437.1 638.5 437.3 638.1 437.1 637.5 437.1 637.2 437.3 636.9 437.2 637.4 437 637.7 436.7 638.1 436.6 638.5 436.3 638.7 436 639.3 436.1 639.6 435.7 639.4 434.9 639.6 434.5 639.6 434 639.6 433.8 639.3 433.4 639 433.3 638.6 433.2 638.5 433.1 638.9 432.8 640 432.7 640.2 432.5 641.3 432.5 641.4 432.4 642.6 432.2 642.8 432.2 Z M 645.2 429 645.1 429.5 644.8 429.6 644.4 429.9 644.2 429.9 643.5 430.3 643.3 430.1 643.6 429.8 644.3 429.3 645.2 429 Z", "cx": 640.5, "cy": 434.9, "lx": 640.5, "ly": 434.9, "lSize": 3.6, "area": 15.3}, {"id": "tv", "name": "Tuvalu", "capital": "Tuvalu", "flag": "🇹🇻", "color": "#e11d48", "population": 7, "treasury": 448, "tax": 31, "trade": 24, "oil": 2, "portFee": 18, "army": 29, "upkeep": 6, "infraCost": 8, "foreignCost": 3, "stability": 80, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1998.9 556.6l0-0.2 0.1 0 0 0.1-0.1 0.1z", "cx": 1998.9, "cy": 556.5, "lx": 1998.9, "ly": 556.5, "lSize": 3.6, "area": 0.0}, {"id": "vc", "name": "Saint Vincent and the Grenadines", "capital": "Saint Vincent and the Grenadines", "flag": "🇻🇨", "color": "#0ea5e9", "population": 14, "treasury": 320, "tax": 35, "trade": 26, "oil": 2, "portFee": 16, "army": 29, "upkeep": 6, "infraCost": 9, "foreignCost": 4, "stability": 68, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M642.2 417.4l-0.1 0.1-0.5-0.3 0-0.4 0.2-0.3 0.2-0.5 0.4 0 0.1 0.4-0.1 0.8-0.2 0.2z", "cx": 642.1, "cy": 416.7, "lx": 642.1, "ly": 416.7, "lSize": 3.6, "area": 1.0}, {"id": "vg", "name": "British Virgin Islands", "capital": "British Virgin Islands", "flag": "🇻🇬", "color": "#a855f7", "population": 18, "treasury": 324, "tax": 27, "trade": 25, "oil": 3, "portFee": 20, "army": 29, "upkeep": 6, "infraCost": 7, "foreignCost": 4, "stability": 76, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M626.1 383.4l-0.4 0.2-0.1 0-0.3 0.2-0.1-0.1 0.1-0.3 0.6-0.1 0.2 0.1z", "cx": 625.6, "cy": 383.5, "lx": 625.6, "ly": 383.5, "lSize": 3.6, "area": 0.2}, {"id": "united_sta2", "name": "United States Virgin Islands", "capital": "United States Virgin Islands", "flag": "🏳️", "color": "#10b981", "population": 8, "treasury": 404, "tax": 35, "trade": 29, "oil": 6, "portFee": 28, "army": 25, "upkeep": 6, "infraCost": 9, "foreignCost": 4, "stability": 80, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 624.5 387.8 624.8 388.1 623.7 388.3 623.6 387.8 624.3 387.6 624.5 387.8 Z M 625.2 384 625 384.2 624.5 384.2 624.5 384 624.8 383.9 625.2 384 Z M 623.8 383.8 624.2 384.1 624 384.3 623.7 384.1 623.2 384.1 623.4 383.9 623.8 383.8 Z", "cx": 624.1, "cy": 388.0, "lx": 624.1, "ly": 388.0, "lSize": 3.6, "area": 0.9}, {"id": "vanuatu", "name": "Vanuatu", "capital": "Port Vila", "flag": "🇻🇺", "color": "#6366f1", "population": 17, "treasury": 398, "tax": 29, "trade": 22, "oil": 4, "portFee": 22, "army": 31, "upkeep": 7, "infraCost": 7, "foreignCost": 3, "stability": 58, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 1931.8 631.8 1931.3 631.6 1931.5 631.2 1932 631.1 1932.2 631.5 1932.1 631.7 1931.8 631.8 Z M 1930.6 628 1930.4 628 1930.1 627.9 1929.7 627.4 1929.6 627 1929.6 626.6 1929.8 626.4 1929.9 626 1930.2 625.9 1930.6 625.9 1930.4 626.2 1930.4 626.7 1931.1 627.2 1930.8 627.5 1930.6 628 Z M 1930.6 622.1 1930.9 622.1 1931 622.3 1930.5 622.4 1930.6 622.7 1931 622.9 1931.1 623.2 1931 623.6 1930.6 623.7 1930.2 623.4 1929.8 623.4 1929.6 623.2 1929.3 623 1929.4 622.6 1929.4 622.3 1929.6 621.8 1929.9 621.4 1930.4 621.4 1930.6 621.5 1930.5 621.9 1930.6 622.1 Z M 1927.6 614.5 1928.2 614.4 1928.3 614.5 1928.5 615.1 1928.7 615.4 1928.8 615.5 1928.4 616.1 1927.6 616.3 1927.3 616 1927.2 615.5 1926.9 615.4 1926.5 615.7 1926.4 615.6 1926.6 615.2 1927 614.9 1927.4 614.4 1927.6 614.5 Z M 1929.9 610.6 1929.8 610.3 1930.1 610.3 1929.9 610.6 Z M 1928.3 608.2 1928.4 608.7 1928.4 608.9 1928.8 609 1929 609.5 1929.5 609.5 1929.5 609.9 1929.4 610 1929.1 609.7 1928.8 609.6 1928.2 609.8 1927.9 609.7 1927.8 609.5 1927.7 609.1 1927.9 608.6 1928.1 608.3 1928.3 608.2 Z M 1929.2 608 1929.1 608 1929 607.7 1929.2 607.7 1929.2 608 Z M 1929.4 606.6 1929.2 606.8 1928.6 606.8 1928.3 606.9 1928.1 606.7 1927.7 606.6 1927.2 606.2 1927.3 606 1927.8 605.8 1928.2 605.7 1928.6 605.4 1928.7 605.1 1928.9 605.1 1929 605.4 1929 606 1929.5 606.4 1929.4 606.6 Z M 1924.7 605.3 1924.9 605.6 1925.5 606 1926.2 606.7 1926.3 606.8 1926.3 607.2 1926.5 607.5 1926.2 607.7 1925.8 608.1 1925.8 607.9 1925.5 607.8 1925.1 607.8 1924.9 607.9 1924.9 608.1 1924.5 608.3 1924.2 608.2 1924.2 607.5 1924.1 606.9 1924.2 606.3 1924.3 605.8 1924.1 605.3 1923.5 605.6 1923.3 605.4 1923.2 605.1 1923.2 604.8 1923.5 604.5 1923.5 604.1 1923.6 603.8 1923.9 603.7 1924.5 604 1924.4 604.2 1924.6 604.7 1924.5 604.9 1924.7 605.3 Z M 1924.1 602.9 1923.8 602.9 1923.3 602.6 1923.3 602.5 1923.5 602.2 1923.7 602.1 1924.2 602.2 1924.1 602.6 1924.1 602.9 Z M 1923.6 601.9 1924 601.6 1924.1 601.7 1924.2 602 1923.7 602 1923.6 601.9 Z M 1929.3 604.5 1929.1 604.4 1929.2 603.2 1929.1 602.9 1929.2 602.4 1929.5 601.6 1929.6 601.1 1929.8 601.7 1929.7 602 1929.7 602.6 1929.7 603.6 1929.6 604.2 1929.3 604.5 Z M 1928 601.2 1927.3 601.2 1927 601.1 1927 600.9 1927.9 600.2 1928.4 600 1928.9 599.9 1928.9 600.1 1928.6 600.5 1928.4 600.8 1928 601.2 Z M 1929.9 600.5 1929.9 600.7 1929.6 600.7 1929.7 600.4 1929.9 599.1 1929.9 599 1930 597.8 1930.2 597.9 1930.1 599.2 1930.2 599.5 1930.1 600 1929.9 600.5 Z M 1923.6 601.9 1922.7 601.8 1922.1 602.1 1922 602.3 1921.8 602.3 1921.7 601.7 1921.5 601.6 1921.1 600.6 1921.5 599.8 1921.5 599.4 1921.4 599.2 1921.4 597.8 1921.3 597.5 1921.3 597 1921.5 596.7 1921.5 596.4 1921.7 596.1 1921.7 595.9 1922 595.8 1922.1 596.3 1922.3 596.7 1922.5 597 1922.6 598.3 1922.5 599.1 1922.5 599.2 1923.1 599.1 1923.4 598.8 1923.6 598 1923.6 597.8 1923.9 597.6 1924.2 597.7 1924.1 598.1 1924.1 599 1924.4 599.1 1924.4 599.6 1924.2 599.7 1924.5 600.1 1924.3 600.3 1924.3 600.8 1924.5 601.3 1924.4 601.5 1924.1 601.5 1923.6 601.9 Z M 1927.8 592.6 1928.2 592.9 1928.1 593.3 1927.8 593.6 1927.6 593.8 1927 593.8 1927 593.4 1927.1 593 1927.3 592.7 1927.8 592.6 Z M 1928.4 590.7 1928.1 590.9 1927.9 591 1927.9 591.2 1927.7 591.3 1927.7 591 1927.5 590.8 1927.4 590.5 1927.5 590.1 1927.7 590 1928.1 589.8 1928.2 590 1928.3 590.4 1928.3 590.5 1928.4 590.7 Z M 1923.4 586.5 1923.3 586.4 1923.4 585.9 1923.6 586.1 1923.4 586.5 Z", "cx": 1922.7, "cy": 599.6, "lx": 1922.7, "ly": 599.6, "lSize": 3.6, "area": 35.8}, {"id": "samoa", "name": "Samoa", "capital": "Samoa", "flag": "🏳️", "color": "#f59e0b", "population": 18, "treasury": 309, "tax": 36, "trade": 28, "oil": 4, "portFee": 23, "army": 26, "upkeep": 6, "infraCost": 9, "foreignCost": 4, "stability": 81, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 21.9 591.3 22.2 591.4 22.5 591.5 22.8 591.7 22.7 592 21.7 592 21.4 591.9 21.1 592 20.9 591.9 20.5 591.7 20.2 591.8 19.9 591.6 19.7 591.4 19.1 591.1 19.2 590.7 19.6 590.5 20 590.5 20.5 590.5 21.4 590.9 21.9 591 21.9 591.3 Z M 17.4 588.5 18 589.1 18.2 589.8 18.1 590.1 18.2 590.4 17.9 590.4 17.6 590.2 17.3 590.4 16.4 590.5 16.1 590.2 15.9 589.8 15.7 589.7 15.4 589.4 14.9 589 14.7 588.8 14.7 588.6 15.1 588.7 15.4 588.6 16 588.4 16.4 588.4 16.9 588.3 17.2 588.3 17.4 588.5 Z", "cx": 16.7, "cy": 589.4, "lx": 16.7, "ly": 589.4, "lSize": 3.6, "area": 8.3}, {"id": "bqse", "name": "St. Eustatius (Netherlands)", "capital": "St. Eustatius (Netherlands)", "flag": "🏳️", "color": "#059669", "population": 21, "treasury": 462, "tax": 33, "trade": 22, "oil": 1, "portFee": 14, "army": 35, "upkeep": 8, "infraCost": 8, "foreignCost": 3, "stability": 82, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M634.3 389.6l-0.2 0.1 0-0.2 0.1-0.1 0.1 0.2z", "cx": 634.2, "cy": 389.6, "lx": 634.2, "ly": 389.6, "lSize": 3.6, "area": 0.0}, {"id": "bqsa", "name": "Saba (Netherlands)", "capital": "Saba (Netherlands)", "flag": "🏳️", "color": "#ec4899", "population": 21, "treasury": 477, "tax": 36, "trade": 21, "oil": 7, "portFee": 29, "army": 26, "upkeep": 6, "infraCost": 9, "foreignCost": 3, "stability": 77, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M632.8 388.7l-0.1 0 0.1-0.2 0.1 0.1-0.1 0.1z", "cx": 632.8, "cy": 388.6, "lx": 632.8, "ly": 388.6, "lSize": 3.6, "area": 0.0}, {"id": "mq", "name": "Martinique", "capital": "Martinique", "flag": "🇲🇶", "color": "#64748b", "population": 12, "treasury": 348, "tax": 27, "trade": 20, "oil": 6, "portFee": 26, "army": 33, "upkeep": 7, "infraCost": 7, "foreignCost": 3, "stability": 72, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M644 406.9l0 0.2 0.4-0.1-0.2 0.5 0.2 0.2 0 0.2 0.2 0.2 0.2 0.9-0.3 0.3-0.1-0.4-0.1 0.1-0.6-0.1-0.4 0-0.2-0.3 0.6-0.5-0.4 0-0.4-0.4-0.1-0.5-0.2-0.5 0.3-0.4 0.4 0.1 0.5 0.3 0.2 0.2z", "cx": 643.7, "cy": 407.8, "lx": 643.7, "ly": 407.8, "lSize": 3.6, "area": 3.4}, {"id": "canary_isl", "name": "Canary Islands (Spain)", "capital": "Canary Islands (Spain)", "flag": "🏳️", "color": "#06b6d4", "population": 11, "treasury": 317, "tax": 32, "trade": 23, "oil": 0, "portFee": 13, "army": 34, "upkeep": 7, "infraCost": 8, "foreignCost": 3, "stability": 69, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 888.4 323.4 888.1 323.9 887.7 324.4 887.4 324 887 324 886.8 323.8 887 323.5 887.4 323.6 887.8 323.2 888.1 323 888.3 323.1 888.4 323.4 Z M 902 321.1 902 321.6 902.2 322 902 322.7 902.1 323 901.7 323.4 901.2 323.6 901 323.8 900.4 323.6 899.9 323.1 899.7 322.7 899.7 322.1 900.3 321.7 900.4 321.2 900.4 321 901 321.1 901.4 321.1 901.7 321.2 902 321.1 Z M 892.1 321.9 891.9 321.9 891.6 321.7 891.4 321.4 891.5 321 891.6 320.7 891.9 320.7 892.2 320.7 892.7 321.1 892.8 321.4 892.3 321.9 892.1 321.9 Z M 898.2 318.4 898.2 318.6 897.6 318.9 897.2 319.4 896.9 319.6 896.9 320 896.5 320.7 896.4 321.1 895.9 321.7 895.8 321.9 895.6 321.9 895 322.1 894.9 322 894.8 321.6 894.5 321.2 894.4 321 894.2 320.7 894.2 320.4 893.8 319.8 894.3 319.5 894.6 319.7 895.2 319.5 895.6 319.5 896.1 319.3 896.6 318.9 896.6 318.7 897.2 318.4 897.8 318.4 898.1 318.3 898.2 318.4 Z M 908.4 321.2 908.1 321.6 907.7 321.7 907.4 321.6 907 321.6 907 321.4 907.3 321.4 907.9 321.2 908.3 320.9 908.6 320.6 908.7 320.1 908.8 319.8 909 319.3 909.3 318.9 909.6 318.3 909.8 317.5 910 317.3 910.4 317.2 910.7 317.5 910.8 318 910.7 318.5 910.6 319 910.6 319.5 910.5 319.6 910.2 320.3 909.9 320.6 909.3 320.7 908.6 321 908.4 321.2 Z M 888.8 316.7 889.1 316.6 889.3 316.9 889.5 317.4 889.3 317.7 889.4 318.1 888.8 319.1 888.7 319 888.6 318.6 888.2 317.7 888.1 317.4 888 317.2 888.2 316.8 888.5 316.6 888.8 316.7 Z M 912.9 314.7 912.9 315.1 912.7 315.6 912 316.1 911.5 316.2 911.1 316.7 910.6 316.5 910.6 316.4 910.8 316 910.8 315.6 911 315.3 911.3 315.1 911.6 315.1 911.9 314.8 912.4 314.8 912.5 314.7 912.7 314.2 912.9 314.1 913.1 314.3 912.9 314.7 Z", "cx": 895.8, "cy": 320.2, "lx": 895.8, "ly": 320.2, "lSize": 3.6, "area": 23.9}, {"id": "yt", "name": "Mayotte", "capital": "Mayotte", "flag": "🇾🇹", "color": "#f59e0b", "population": 15, "treasury": 321, "tax": 36, "trade": 22, "oil": 2, "portFee": 17, "army": 34, "upkeep": 7, "infraCost": 9, "foreignCost": 3, "stability": 81, "regime": "Cumhuriyet", "religion": "sunni", "strait": false, "path": "M1240.2 583.1l0.2 0.3 0.5 0.2 0 0.3-0.2 0.2 0.1 0.2-0.3 0.6 0.1 0.2-0.3 0.1-0.2-0.3 0-0.3 0.2-0.2-0.2-0.7-0.1-0.1-0.1-0.2 0.3-0.3z", "cx": 1240.4, "cy": 584.1, "lx": 1240.4, "ly": 584.1, "lSize": 3.6, "area": 1.1}, {"id": "re", "name": "Reunion", "capital": "Reunion", "flag": "🇷🇪", "color": "#06b6d4", "population": 14, "treasury": 365, "tax": 32, "trade": 29, "oil": 5, "portFee": 25, "army": 26, "upkeep": 6, "infraCost": 8, "foreignCost": 4, "stability": 69, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M1295 635.8l0.4 0 0.4 0.2 0.3 0.3 0 0.3 0.1 0.5 0.3 0.2 0.2 0.2 0.1 0.2-0.2 0.6-0.1 0.4-0.2 0.2-0.4 0.1-0.9 0-0.2-0.2-0.8-0.4-0.3-0.5 0-0.3-0.3-0.6 0.1-0.4 0.2-0.2 0.2-0.4 0.1 0 0.5-0.2 0.5 0z", "cx": 1295.1, "cy": 637.4, "lx": 1295.1, "ly": 637.4, "lSize": 3.6, "area": 7.9}, {"id": "guadeloupe", "name": "Guadeloupe", "capital": "Guadeloupe", "flag": "🏳️", "color": "#06b6d4", "population": 20, "treasury": 476, "tax": 35, "trade": 22, "oil": 6, "portFee": 28, "army": 29, "upkeep": 6, "infraCost": 9, "foreignCost": 3, "stability": 76, "regime": "Cumhuriyet", "religion": "christian", "strait": false, "path": "M 643 399.9 642.7 399.9 642.5 399.5 642.6 399.3 642.9 399 643.2 399.2 643.3 399.5 643.3 399.7 643 399.9 Z M 641.2 397.3 641.5 397.3 641.5 397.5 641.5 397.6 641.3 397.7 641.3 398.5 641.3 398.9 641.1 399.1 640.5 399.4 640.5 399.2 640.3 399 640.2 398.5 640.2 398 640.1 397.5 640.1 397.2 640.3 396.9 640.6 396.8 641.1 397.1 641.2 397.3 Z M 642.6 396.9 643 397 643.5 397.4 642.2 397.7 641.9 397.8 641.5 397.5 641.6 396.9 641.8 396.8 641.7 396.2 641.8 396 642.1 395.8 642.4 396.2 642.4 396.6 642.6 396.9 Z", "cx": 640.7, "cy": 398.0, "lx": 640.7, "ly": 398.0, "lSize": 3.6, "area": 4.9}, {"id": "fiji", "name": "Fiji", "capital": "Suva", "flag": "🇫🇯", "color": "#22c55e", "population": 16, "treasury": 442, "tax": 25, "trade": 25, "oil": 0, "portFee": 12, "army": 27, "upkeep": 6, "infraCost": 6, "foreignCost": 4, "stability": 70, "regime": "Cumhuriyet", "religion": "mixed", "strait": false, "path": "M 1989.1 624.9 1988.8 625 1988.9 624.6 1989.1 624.9 Z M 1981.6 623.3 1981.8 623.5 1982.1 623.6 1982.1 623.9 1981.6 624.1 1981.1 623.8 1980.6 624.1 1980.3 624.1 1980.1 624.4 1980.2 624.7 1979.8 624.6 1979.7 624.8 1979.3 624.7 1979.2 624.8 1978.8 624.6 1979.1 624.5 1979.3 624.4 1979.5 624.2 1979.9 624.3 1980.2 624 1980.4 623.7 1980.9 623.6 1981.4 623.3 1981.6 623.3 Z M 1982.5 623.2 1982.3 623.3 1982.1 623.2 1982.3 623 1982.5 623.2 Z M 1988.4 617.1 1988.5 617.6 1988.3 618.2 1988.2 618 1988.1 617.6 1987.9 617.6 1988 617.1 1988.2 617 1988.4 617.1 Z M 1985.8 615.7 1985.7 615.7 1985.6 615.3 1985.8 615.1 1986.2 615 1986.2 615.4 1986 615.6 1985.8 615.7 Z M 1983.6 613.2 1983.5 613.6 1983.8 613.8 1983.9 614.1 1984.2 614.5 1984.5 614.6 1984.6 614.9 1984.8 614.9 1984.9 615.3 1984.6 615.8 1984.7 616 1984.8 616.5 1984.5 616.7 1984.5 617.2 1984.7 617.2 1984.8 617.7 1984.5 618 1983.9 618.2 1983.8 618 1983.5 618.1 1983.4 618.3 1983.1 618 1982.3 618.3 1981.5 619 1981.2 618.9 1980.8 619.1 1980.5 619 1979.9 619.1 1979.6 618.9 1978.7 618.6 1978.4 618.5 1977.8 618.4 1977.6 618.3 1977.1 618.1 1976.9 617.1 1977.2 616.4 1977.5 616.4 1977.8 616.3 1977.9 615.8 1978.2 615.7 1978.3 615.3 1978.1 615.1 1978.7 614.7 1979.1 614.2 1979.2 614.3 1979.8 613.8 1980 613.8 1980.9 613.4 1981.5 613.6 1981.8 613.5 1982.3 613.3 1982.9 613.2 1983.2 612.9 1983.6 613.2 Z M 1989.9 613.4 1989.7 613.5 1989.9 612.6 1990.3 612.6 1990.2 613 1989.9 613.4 Z M 1978.5 611.4 1978.3 611.7 1977.8 612 1977.8 611.7 1978.2 611.3 1978.5 611.4 Z M 1993.4 611 1993.2 610.8 1993.3 610.6 1993.8 610.1 1994.1 609.6 1993.8 610.7 1993.4 611 Z M 1994.4 606 1994 606.4 1993.2 607.5 1992.9 607.6 1992.2 608 1992 608.6 1991.6 608.8 1991.4 609.1 1991.3 609.3 1991.6 609.4 1992.2 609.1 1992.3 609 1992.6 608.7 1992.8 608.4 1993.4 608.1 1993.7 607.8 1994.3 607.5 1994.3 607.8 1993.8 608.5 1993.6 608.6 1993.7 609.2 1993.4 609.5 1993.1 609.2 1992.7 609.2 1992.2 609.3 1991.8 609.6 1991.1 609.7 1990.1 609.7 1990.6 609.2 1990.2 609 1989.6 609.2 1989.2 609.4 1989.2 609.6 1988.9 609.7 1988.7 609.8 1988.6 610.2 1988.4 610.5 1988.1 610.4 1988.1 610.2 1987.7 610.1 1987.3 610.3 1987.1 610.8 1986.8 611 1986.5 611 1986.5 610.7 1986.5 610.3 1986.3 609.9 1986.4 609.7 1986.3 609.6 1985.7 609.8 1985.7 609.4 1986.1 609.1 1986.2 609.1 1986.1 608.6 1986.4 608.5 1986.9 608.8 1987.5 608.4 1987.7 608.4 1988 608.1 1988.2 608.1 1988.5 607.8 1988.5 607.6 1989.3 607.5 1990.2 607.2 1990.5 607.1 1990.9 607.2 1991.4 607 1991.6 606.6 1991.8 606.6 1992 606.2 1992.4 606.3 1992.5 606.1 1992.7 606.2 1993.7 605.7 1993.8 606 1994 605.9 1994.2 606 1994.5 605.7 1995 605.5 1995.1 605.6 1994.6 606 1994.4 606 Z", "cx": 1981.1, "cy": 616.2, "lx": 1981.1, "ly": 616.2, "lSize": 3.6, "area": 53.9}];

        let COUNTRIES = JSON.parse(JSON.stringify(INITIAL_COUNTRIES));

        function createInitialState(playerId = 'tur') {
            return {
                turn: 1, monthIdx: 0, year: 2026, day: 1,
                playerId, selectedId: playerId,
                mapMode: 'political',
                relations: {}, wars: {}, alliances: {}, tradeDeals: {}, embargoes: {}, vassals: {},
                researchedTechs: [],
                activeResearch: [],
                factories: [],
                taxRate: 15,
                approval: 78,
                straits: {},
                blocs: {},
                annexed: {},
                provinces: {},
                divisions: [],
                trainingQueue: [],
                inbox: [],
                rtRunning: false,
                rtSpeed: 1,
                oilPrice: 82,
                oilDelta: 0,
                showArmyBadges: false,
                timeline: [],
                diploCooldowns: {},
                intelCooldowns: {},
                counterIntelTurns: 0,
                currentNewsPage: 1,
                news: { page1: [], page2: [], page3: [] },
                peaceTargetId: null,
                activeEvent: null,
                aiLog: [],
                gameOver: false,
                victoryClaimed: false
            };
        }

        let state = createInitialState('tur');

        // ============================================================
        // HAFİF WEB AUDIO SES EFEKTİ MOTORU ('build' EKLENDİ)
        // ============================================================
        let audioCtx = null;
        function playSound(type) {
            const cb = document.getElementById('set-sound');
            if (!cb || !cb.checked) return;
            try {
                if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
                if (audioCtx.state === 'suspended') audioCtx.resume();
                const now = audioCtx.currentTime;
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.connect(gain);
                gain.connect(audioCtx.destination);

                if (type === 'click') {
                    osc.type = 'sine'; osc.frequency.setValueAtTime(520, now);
                    gain.gain.setValueAtTime(0.04, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.06);
                    osc.start(now); osc.stop(now + 0.06);
                } else if (type === 'coin') {
                    osc.type = 'triangle'; osc.frequency.setValueAtTime(880, now); osc.frequency.setValueAtTime(1174, now + 0.06);
                    gain.gain.setValueAtTime(0.06, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.2);
                    osc.start(now); osc.stop(now + 0.2);
                } else if (type === 'build') {
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(340, now);
                    osc.frequency.setValueAtTime(520, now + 0.06);
                    osc.frequency.setValueAtTime(680, now + 0.12);
                    gain.gain.setValueAtTime(0.06, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.24);
                    osc.start(now); osc.stop(now + 0.24);
                } else if (type === 'war') {
                    osc.type = 'sawtooth'; osc.frequency.setValueAtTime(140, now); osc.frequency.exponentialRampToValueAtTime(65, now + 0.35);
                    gain.gain.setValueAtTime(0.09, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.38);
                    osc.start(now); osc.stop(now + 0.38);
                } else if (type === 'tech') {
                    osc.type = 'sine'; osc.frequency.setValueAtTime(440, now); osc.frequency.setValueAtTime(660, now + 0.08); osc.frequency.setValueAtTime(880, now + 0.16);
                    gain.gain.setValueAtTime(0.06, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.32);
                    osc.start(now); osc.stop(now + 0.32);
                } else if (type === 'complete') {
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(523, now);
                    osc.frequency.setValueAtTime(659, now + 0.07);
                    osc.frequency.setValueAtTime(784, now + 0.14);
                    osc.frequency.setValueAtTime(1046, now + 0.21);
                    gain.gain.setValueAtTime(0.07, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.42);
                    osc.start(now); osc.stop(now + 0.42);
                } else if (type === 'war_siren') {
                    osc.type = 'sawtooth';
                    osc.frequency.setValueAtTime(420, now);
                    osc.frequency.linearRampToValueAtTime(680, now + 0.28);
                    osc.frequency.linearRampToValueAtTime(380, now + 0.56);
                    osc.frequency.linearRampToValueAtTime(640, now + 0.82);
                    gain.gain.setValueAtTime(0.055, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.92);
                    osc.start(now); osc.stop(now + 0.92);
                } else if (type === 'peace_seal') {
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(190, now);
                    osc.frequency.exponentialRampToValueAtTime(68, now + 0.18);
                    gain.gain.setValueAtTime(0.11, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.34);
                    osc.start(now); osc.stop(now + 0.34);
                    // Warm seal chord
                    [392, 493.88, 587.33].forEach((freq, idx) => {
                        const o2 = audioCtx.createOscillator();
                        const g2 = audioCtx.createGain();
                        o2.type = 'triangle';
                        o2.frequency.setValueAtTime(freq, now + 0.14 + idx * 0.04);
                        g2.gain.setValueAtTime(0.04, now + 0.14 + idx * 0.04);
                        g2.gain.exponentialRampToValueAtTime(0.001, now + 0.72);
                        o2.connect(g2); g2.connect(audioCtx.destination);
                        o2.start(now + 0.14 + idx * 0.04); o2.stop(now + 0.75);
                    });
                } else if (type === 'news_type') {
                    osc.type = 'square';
                    osc.frequency.setValueAtTime(1150, now);
                    osc.frequency.exponentialRampToValueAtTime(320, now + 0.03);
                    gain.gain.setValueAtTime(0.03, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.038);
                    osc.start(now); osc.stop(now + 0.04);
                    const o2 = audioCtx.createOscillator(); const g2 = audioCtx.createGain();
                    o2.type = 'square'; o2.frequency.setValueAtTime(980, now + 0.065);
                    o2.frequency.exponentialRampToValueAtTime(280, now + 0.095);
                    g2.gain.setValueAtTime(0.026, now + 0.065); g2.gain.exponentialRampToValueAtTime(0.001, now + 0.1);
                    o2.connect(g2); g2.connect(audioCtx.destination);
                    o2.start(now + 0.065); o2.stop(now + 0.105);
                } else if (type === 'ultimatum') {
                    osc.type = 'sawtooth';
                    osc.frequency.setValueAtTime(220, now);
                    osc.frequency.setValueAtTime(196, now + 0.16);
                    osc.frequency.setValueAtTime(174.6, now + 0.32);
                    gain.gain.setValueAtTime(0.06, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.56);
                    osc.start(now); osc.stop(now + 0.58);
                } else if (type === 'victory') {
                    [523.25, 659.25, 783.99, 1046.5].forEach((freq, idx) => {
                        const o2 = audioCtx.createOscillator();
                        const g2 = audioCtx.createGain();
                        o2.type = 'triangle';
                        o2.frequency.setValueAtTime(freq, now + idx * 0.09);
                        g2.gain.setValueAtTime(0.055, now + idx * 0.09);
                        g2.gain.exponentialRampToValueAtTime(0.001, now + idx * 0.09 + 0.45);
                        o2.connect(g2); g2.connect(audioCtx.destination);
                        o2.start(now + idx * 0.09); o2.stop(now + idx * 0.09 + 0.48);
                    });
                    osc.type = 'sine'; osc.frequency.setValueAtTime(261.63, now);
                    gain.gain.setValueAtTime(0.001, now); gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.05);
                    osc.start(now); osc.stop(now + 0.06);
                } else if (type === 'flag_alert') {
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(660, now);
                    osc.frequency.setValueAtTime(880, now + 0.07);
                    gain.gain.setValueAtTime(0.05, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.2);
                    osc.start(now); osc.stop(now + 0.21);
                } else if (type === 'missile') {
                    osc.type = 'sawtooth';
                    osc.frequency.setValueAtTime(220, now);
                    osc.frequency.exponentialRampToValueAtTime(680, now + 0.18);
                    osc.frequency.exponentialRampToValueAtTime(110, now + 0.36);
                    gain.gain.setValueAtTime(0.06, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.38);
                    osc.start(now); osc.stop(now + 0.38);
                } else if (type === 'intel') {
                    osc.type = 'sine'; osc.frequency.setValueAtTime(300, now); osc.frequency.setValueAtTime(420, now + 0.07);
                    gain.gain.setValueAtTime(0.05, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.18);
                    osc.start(now); osc.stop(now + 0.18);
                } else if (type === 'turn') {
                    osc.type = 'triangle'; osc.frequency.setValueAtTime(320, now); osc.frequency.exponentialRampToValueAtTime(480, now + 0.12);
                    gain.gain.setValueAtTime(0.06, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.22);
                    osc.start(now); osc.stop(now + 0.22);
                }
            } catch (_) {}
        }

        // ============================================================
        // KAYDETME / YÜKLEME
        // ============================================================
        function saveToSlot(slotId = 'auto', showNotice = false) {
            const slot = SAVE_SLOTS.find(s => s.id === slotId) || SAVE_SLOTS[0];
            try {
                // Boyutu küçültmek için SVG path'i kaydetme — sadece ülke istatistiklerini kaydet!
                const compactCountries = COUNTRIES.map(c => {
                    const copy = Object.assign({}, c);
                    delete copy.path;
                    return copy;
                });
                const payload = { version: 'world_v1', state, countries: compactCountries, savedAt: Date.now() };
                localStorage.setItem(slot.key, JSON.stringify(payload));
                if (showNotice) { playSound('coin'); showToast(`💾 ${slot.label} kaydedildi!`, 'success'); }
                const modal = document.getElementById('save-modal');
                if (modal && !modal.classList.contains('hidden')) renderSaveSlots();
            } catch (err) {
                if (showNotice) showToast('Kayıt yapılamadı (depolama dolu olabilir). Dosyaya indir seçeneğini kullanabilirsin.', 'error');
            }
        }

        function loadFromSlot(slotId = 'auto') {
            const slot = SAVE_SLOTS.find(s => s.id === slotId) || SAVE_SLOTS[0];
            try {
                const raw = localStorage.getItem(slot.key) || (slotId === 'auto' ? (localStorage.getItem('pax_avrasya_2026_save_v12') || localStorage.getItem('pax_avrasya_2026_save_v11')) : null);
                if (!raw) return showToast(`${slot.label} boş.`, 'warn');
                const data = JSON.parse(raw);
                applyLoadedSaveData(data, slot.label);
            } catch (_) {
                showToast('Kayıt dosyası okunamadı.', 'error');
            }
        }

        function applyLoadedSaveData(data, label = 'Kayıt') {
            if (!data || !data.state || !Array.isArray(data.countries)) {
                return showToast('Geçersiz kayıt verisi.', 'error');
            }
            const byId = {};
            data.countries.forEach(sc => { byId[sc.id] = sc; });
            COUNTRIES = INITIAL_COUNTRIES.map(base => {
                const saved = byId[base.id];
                return saved ? Object.assign({}, base, saved, { path: base.path, cx: base.cx, cy: base.cy, lx: base.lx, ly: base.ly, lSize: base.lSize, area: base.area }) : Object.assign({}, base);
            });
            state = Object.assign(createInitialState(data.state.playerId || 'tur'), data.state);
            state.rtRunning = false;
            occupationDirty = true;
            cepheStaticDirty = true;
            factoriesDirty = true;
            lastCapturedByFront = {};
            document.getElementById('country-select-screen').classList.add('hidden');
            try { if (!localStorage.getItem('warmarck_tut_seen')) openTutorial(); } catch(e) { openTutorial(); }
            closeModal('save-modal');
            updateMapModeButtons();
            ensureProvinces();
            ensureDivisions();
            updateAllUI();
            renderCepheLayer(true);
            renderOrdularPanel();
            playSound('click');
            showToast(`📂 ${getPlayer().flag} ${getPlayer().name} — ${label} yüklendi (Tur ${state.turn}).`, 'success');
        }

        function deleteSlot(slotId) {
            const slot = SAVE_SLOTS.find(s => s.id === slotId);
            if (!slot) return;
            try { localStorage.removeItem(slot.key); } catch (_) {}
            renderSaveSlots();
            showToast(`🗑️ ${slot.label} silindi.`, 'info');
        }

        function openSaveModal() {
            playSound('click');
            renderSaveSlots();
            document.getElementById('save-modal').classList.remove('hidden');
        }

        function renderSaveSlots() {
            const el = document.getElementById('save-slots-list');
            if (!el) return;
            el.innerHTML = SAVE_SLOTS.map(slot => {
                let infoHtml = '<span class="text-slate-500 text-xs">Boş yuva</span>';
                let hasData = false;
                try {
                    const raw = localStorage.getItem(slot.key);
                    if (raw) {
                        const d = JSON.parse(raw);
                        const p = (d.countries || []).find(c => c.id === d.state?.playerId) || getCountry(d.state?.playerId);
                        const dt = d.savedAt ? new Date(d.savedAt).toLocaleString('tr-TR', { day: '2-digit', month: '2-digit', hour: '2-digit', minute: '2-digit' }) : '';
                        if (p && d.state) {
                            hasData = true;
                            infoHtml = `<div class="text-xs font-bold text-slate-100">${p.flag || '🌍'} ${p.name} • Tur ${d.state.turn}</div>
                                <div class="text-[10px] text-slate-400">💰 ${Math.round(p.treasury || 0)} M$ • ${MONTHS[d.state.monthIdx || 0]} ${d.state.year || 2026} • ${dt}</div>`;
                        }
                    }
                } catch (_) {}
                return `<div class="bg-slate-950/75 border border-slate-800 rounded-xl p-3 flex items-center justify-between gap-2">
                    <div class="min-w-0">
                        <div class="text-[10px] font-bold uppercase tracking-wider text-amber-400 mb-0.5">${slot.label}</div>
                        ${infoHtml}
                    </div>
                    <div class="flex items-center gap-1.5 shrink-0">
                        <button onclick="saveToSlot('${slot.id}', true)" class="px-2.5 py-1.5 rounded-lg bg-emerald-700 hover:bg-emerald-600 text-white text-[11px] font-bold cursor-pointer">💾 Kaydet</button>
                        <button onclick="loadFromSlot('${slot.id}')" ${!hasData ? 'disabled' : ''} class="px-2.5 py-1.5 rounded-lg ${hasData ? 'bg-sky-700 hover:bg-sky-600 text-white cursor-pointer' : 'bg-slate-800 text-slate-500 cursor-not-allowed'} text-[11px] font-bold">📂 Yükle</button>
                        ${hasData ? `<button onclick="deleteSlot('${slot.id}')" class="px-2 py-1.5 rounded-lg bg-rose-900/60 hover:bg-rose-800 text-rose-200 text-[11px] font-bold cursor-pointer">🗑</button>` : ''}
                    </div>
                </div>`;
            }).join('');
        }

        function exportSaveJson() {
            try {
                const compactCountries = COUNTRIES.map(c => { const copy = Object.assign({}, c); delete copy.path; return copy; });
                const payload = { version: 'world_v1', state, countries: compactCountries, savedAt: Date.now() };
                const blob = new Blob([JSON.stringify(payload)], { type: 'application/json' });
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = `pax_dunya_${state.playerId}_tur${state.turn}.json`;
                a.click();
                URL.revokeObjectURL(url);
                showToast('📤 Kayıt dosyası indirildi!', 'success');
            } catch (_) {
                showToast('Dışa aktarma başarısız.', 'error');
            }
        }

        function importSaveJson(event) {
            const file = event.target.files && event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = () => {
                try {
                    const data = JSON.parse(String(reader.result));
                    applyLoadedSaveData(data, file.name);
                } catch (_) {
                    showToast('Geçersiz JSON kayıt dosyası.', 'error');
                }
            };
            reader.readAsText(file);
            event.target.value = '';
        }

        function saveGame(showNotice = false) { return saveToSlot('auto', showNotice); }
        function _old_saveGame(showNotice = false) {
            try {
                const payload = { state, countries: COUNTRIES, savedAt: Date.now() };
                localStorage.setItem(SAVE_KEY, JSON.stringify(payload));
                if (showNotice) { playSound('coin'); showToast('💾 Oyun kaydedildi!', 'success'); }
            } catch (_) {
                if (showNotice) showToast('Kayıt yapılamadı.', 'error');
            }
        }

        function checkSavedGame() {
            try {
                const raw = localStorage.getItem(SAVE_KEY);
                if (!raw) return;
                const data = JSON.parse(raw);
                if (!data || !data.state || !data.countries) return;
                const p = data.countries.find(c => c.id === data.state.playerId);
                if (!p) return;
                document.getElementById('save-summary').textContent = `${p.flag} ${p.name} • Tur ${data.state.turn}`;
                document.getElementById('continue-save-container').classList.remove('hidden');
            } catch (_) {}
        }

        function loadSavedGame() { return loadFromSlot('auto'); }
        function _old_loadSavedGame() {
            try {
                const raw = localStorage.getItem(SAVE_KEY) || localStorage.getItem('pax_avrasya_2026_save_v11') || localStorage.getItem('pax_avrasya_2026_save_v10') || localStorage.getItem('pax_avrasya_2026_save_v9') || localStorage.getItem('pax_avrasya_2026_save_v8');
                if (!raw) return showToast('Yüklenecek kayıtlı oyun bulunamadı.', 'warn');
                const data = JSON.parse(raw);
                if (!data || !data.state || !data.countries) return showToast('Kayıt dosyası geçersiz.', 'error');
                COUNTRIES = data.countries;
                state = Object.assign(createInitialState(data.state.playerId || 'tur'), data.state);
                state.rtRunning = false;
                occupationDirty = true;
                cepheStaticDirty = true;
                lastCapturedByFront = {};
                document.getElementById('country-select-screen').classList.add('hidden');
                updateMapModeButtons();
                ensureProvinces();
                ensureDivisions();
                updateAllUI();
                renderCepheLayer(true);
                renderOrdularPanel();
                playSound('click');
                showToast(`💾 ${getPlayer().name} kaydı yüklendi (Tur ${state.turn}).`, 'success');
            } catch (_) {
                showToast('Kayıt dosyası okunamadı.', 'error');
            }
        }

        function clearSave() {
            try { localStorage.removeItem(SAVE_KEY); } catch (_) {}
            document.getElementById('continue-save-container').classList.add('hidden');
            showToast('Kayıt silindi.', 'info');
        }

        // ============================================================
        // PAN & ZOOM (FARE + DOKUNMATİK + SÜRÜKLEME EŞİĞİ)
        // ============================================================
        let mapTransform = { x: 0, y: 0, scale: 1 };
        let isDragging = false, hasDragged = false;
        let dragStart = { x: 0, y: 0 }, pointerDownPos = { x: 0, y: 0 };
        let lastPinchDist = null;
        let rafTransformPending = false;
        let _interactTimer = null;
        function markMapInteracting() {
            const c = document.getElementById('map-container');
            if (c && !c.classList.contains('is-interacting')) c.classList.add('is-interacting');
            clearTimeout(_interactTimer);
            _interactTimer = setTimeout(() => {
                if (c) c.classList.remove('is-interacting');
            }, 140);
        }

        function applyMapTransform() {
            markMapInteracting();
            if (rafTransformPending) return;
            rafTransformPending = true;
            requestAnimationFrame(() => {
                rafTransformPending = false;
                const svg = document.getElementById('map-svg');
                if (svg && svg.style.transform) svg.style.transform = '';
                const vp = document.getElementById('map-viewport');
                if (vp) vp.setAttribute('transform', `translate(${mapTransform.x.toFixed(2)}, ${mapTransform.y.toFixed(2)}) scale(${mapTransform.scale.toFixed(4)})`);
            });
        }
        function clientToSvgPoint(clientX, clientY) {
            const svg = document.getElementById('map-svg') || document.querySelector('#map-container svg');
            if (!svg || !svg.createSVGPoint) return null;
            const ctm = svg.getScreenCTM();
            if (!ctm) return null;
            const pt = svg.createSVGPoint();
            pt.x = clientX; pt.y = clientY;
            return pt.matrixTransform(ctm.inverse());
        }
        function zoomMap(factor, clientX = null, clientY = null) {
            const oldScale = mapTransform.scale;
            const newScale = Math.max(0.75, Math.min(12.0, oldScale * factor));
            const ratio = newScale / oldScale;
            if (Math.abs(ratio - 1) < 1e-4) return;
            let focal = null;
            if (clientX !== null && clientY !== null) {
                focal = clientToSvgPoint(clientX, clientY);
            }
            if (!focal) focal = { x: 1000, y: 428.5 };
            mapTransform.x = focal.x - (focal.x - mapTransform.x) * ratio;
            mapTransform.y = focal.y - (focal.y - mapTransform.y) * ratio;
            mapTransform.scale = newScale;
            applyMapTransform();
        }
        function resetMapView() {
            mapTransform = { x: 0, y: 0, scale: 1 };
            applyMapTransform();
        }
        function initPanZoom() {
            const container = document.getElementById('map-container');
            container.addEventListener('wheel', e => {
                e.preventDefault();
                zoomMap(e.deltaY < 0 ? 1.15 : 0.87, e.clientX, e.clientY);
            }, { passive: false });
            container.addEventListener('mousedown', e => {
                if (e.target.closest('button') || e.target.closest('select') || e.target.closest('input')) return;
                isDragging = true; hasDragged = false;
                const pt = toGameCoords(e.clientX, e.clientY);
                pointerDownPos = { x: pt.x, y: pt.y };
                dragStart = { x: pt.x - mapTransform.x, y: pt.y - mapTransform.y };
            });
            window.addEventListener('mousemove', e => {
                if (!isDragging) return;
                const pt = toGameCoords(e.clientX, e.clientY);
                if (Math.hypot(pt.x - pointerDownPos.x, pt.y - pointerDownPos.y) > 5) hasDragged = true;
                mapTransform.x = pt.x - dragStart.x;
                mapTransform.y = pt.y - dragStart.y;
                applyMapTransform();
            });
            window.addEventListener('mouseup', () => { isDragging = false; });

            container.addEventListener('touchstart', e => {
                if (e.target.closest('button')) return;
                if (e.touches.length === 1) {
                    isDragging = true; hasDragged = false;
                    const t = e.touches[0];
                    const pt = toGameCoords(t.clientX, t.clientY);
                    pointerDownPos = { x: pt.x, y: pt.y };
                    dragStart = { x: pt.x - mapTransform.x, y: pt.y - mapTransform.y };
                } else if (e.touches.length === 2) {
                    isDragging = false;
                    lastPinchDist = Math.hypot(e.touches[0].clientX - e.touches[1].clientX, e.touches[0].clientY - e.touches[1].clientY);
                }
            }, { passive: true });
            container.addEventListener('touchmove', e => {
                if (e.touches.length === 1 && isDragging) {
                    const t = e.touches[0];
                    const pt = toGameCoords(t.clientX, t.clientY);
                    if (Math.hypot(pt.x - pointerDownPos.x, pt.y - pointerDownPos.y) > 6) hasDragged = true;
                    mapTransform.x = pt.x - dragStart.x;
                    mapTransform.y = pt.y - dragStart.y;
                    applyMapTransform();
                } else if (e.touches.length === 2 && lastPinchDist) {
                    const dist = Math.hypot(e.touches[0].clientX - e.touches[1].clientX, e.touches[0].clientY - e.touches[1].clientY);
                    const midX = (e.touches[0].clientX + e.touches[1].clientX) / 2;
                    const midY = (e.touches[0].clientY + e.touches[1].clientY) / 2;
                    zoomMap(dist / lastPinchDist, midX, midY);
                    lastPinchDist = dist;
                }
            }, { passive: true });
            container.addEventListener('touchend', () => { isDragging = false; lastPinchDist = null; });
        }

        // ============================================================
        // HESAPLAMA YARDIMCILARI
        // ============================================================
        function pairKey(a, b) { return [a, b].sort().join('_'); }
        function pairHas(key, id) { return key.split('_').includes(id); }
        function getCountry(id) { return COUNTRIES.find(c => c.id === id); }
        function getPlayer() { return getCountry(state.playerId); }

        function getPlayerWarProgress(war, playerId) {
            if (!war) return 0;
            return war.attacker === playerId ? war.progress : (100 - war.progress);
        }

        function religionAffinity(r1, r2) {
            if (r1 === r2) return 12;
            if ((r1 === 'sunni' && r2 === 'shia') || (r1 === 'shia' && r2 === 'sunni')) return -8;
            if (r1 === 'jewish' || r2 === 'jewish') return -5;
            if (r1 === 'mixed' || r2 === 'mixed') return 3;
            return 0;
        }

        const REAL_DIPLO_RELATIONS = {
            // Türkiye & Türk dünyası / Balkanlar / Orta Doğu / Batı
            'tur_az': 68, 'tur_aze': 68, 'tur_pk': 52, 'tur_qat': 46, 'tur_qa': 46,
            'tur_bih': 46, 'tur_alb': 42, 'tur_hun': 40, 'tur_uz': 38, 'tur_kz': 38,
            'tur_tm': 36, 'tur_kg': 36, 'tur_so': 36, 'tur_geo': 32, 'tur_ukr': 30,
            'tur_kr': 35, 'tur_japan': 32, 'tur_esp': 28, 'tur_pol': 28, 'tur_ly': 24,
            'tur_rou': 22, 'tur_gbr': 22, 'tur_ita': 20, 'tur_deu': 18, 'tur_bgr': 15,
            'tur_united_sta': 12, 'tur_rus': 8, 'tur_sau': 12, 'tur_egy': 10,
            'tur_grc': -14, 'tur_syr': -28, 'tur_am': -35, 'tur_arm': -35, 'tur_il': -40, 'tur_isr': -40,
            // Büyük güçler & bölgesel eksenler
            'united_sta_gbr': 74, 'united_sta_canada': 78, 'united_sta_australia': 72,
            'united_sta_japan': 66, 'united_sta_kr': 62, 'united_sta_deu': 56,
            'united_sta_fra': 54, 'united_sta_pol': 62, 'united_sta_il': 72,
            'united_sta_rus': -58, 'united_sta_china': -38, 'united_sta_irn': -72,
            'rus_blr': 72, 'rus_china': 46, 'rus_irn': 36, 'rus_kp': 42, 'rus_ukr': -80,
            'in_pk': -62, 'in_china': -28, 'in_rus': 42, 'in_united_sta': 34,
            'deu_fra': 68, 'deu_pol': 54, 'deu_ita': 56, 'gbr_fra': 58,
            'sau_uae': 46, 'sau_egy': 42, 'sau_irn': -22, 'irn_syr': 52, 'irn_iq': 45,
            'br_argentina': 36, 'china_pk': 62
        };
        function initRelations() {
            COUNTRIES.forEach(a => COUNTRIES.forEach(b => {
                if (a.id !== b.id && state.relations[pairKey(a.id, b.id)] === undefined) {
                    const pk = pairKey(a.id, b.id);
                    const k1 = `${a.id}_${b.id}`, k2 = `${b.id}_${a.id}`;
                    if (REAL_DIPLO_RELATIONS[k1] !== undefined) {
                        state.relations[pk] = REAL_DIPLO_RELATIONS[k1];
                    } else if (REAL_DIPLO_RELATIONS[k2] !== undefined) {
                        state.relations[pk] = REAL_DIPLO_RELATIONS[k2];
                    } else {
                        let base = Math.floor(Math.random() * 24) - 4;
                        base += religionAffinity(a.religion, b.religion);
                        state.relations[pk] = Math.max(-80, Math.min(80, base));
                    }
                }
            }));
        }

        function getTechBonus(type) {
            return state.researchedTechs.reduce((sum, tid) => {
                const n = TECH_NODES.find(x => x.id === tid);
                return sum + (n && n.bonus === type ? n.val : 0);
            }, 0);
        }

        function getAlliesForCountry(id) {
            const allies = [];
            Object.keys(state.alliances).forEach(k => {
                if (pairHas(k, id)) {
                    const other = k.split('_').find(x => x !== id);
                    if (other) allies.push(other);
                }
            });
            return allies;
        }

        function getVassalCount(id) {
            return Object.values(state.vassals).filter(lord => lord === id).length;
        }

        const REAL_POWER_INDEX = {
            us: 99, usa: 99, united_sta: 99, cn: 94, chn: 94, ru: 84, rus: 84,
            in: 78, ind: 78, gb: 71, gbr: 71, fr: 70, fra: 70, de: 69, deu: 69,
            jp: 67, jpn: 67, kr: 63, kor: 63, tr: 61, tur: 61, it: 59, ita: 59,
            br: 56, bra: 56, il: 54, isr: 54, ca: 53, can: 53, sa: 51, sau: 51,
            au: 50, aus: 50, es: 48, esp: 48, pl: 47, pol: 47, ir: 46, irn: 46,
            id: 45, idn: 45, ua: 44, ukr: 44, pk: 43, pak: 43, eg: 42, egy: 42,
            nl: 41, nld: 41, se: 40, swe: 40, mx: 40, mex: 40, vn: 39, vnm: 39,
            ch: 39, che: 39, no: 38, nor: 38, ar: 37, arg: 37, ae: 37, are: 37,
            tw: 37, twn: 37, gr: 36, grc: 36, za: 35, zaf: 35, th: 35, tha: 35,
            sg: 35, sgp: 35, dz: 34, dza: 34, kp: 34, prk: 34, my: 33, mys: 33,
            ro: 32, rou: 32, fi: 32, fin: 32, dk: 31, dnk: 31, be: 31, bel: 31,
            cz: 30, cze: 30, at: 30, aut: 30, pt: 29, prt: 29, ng: 29, nga: 29,
            co: 28, col: 28, cl: 28, chl: 28, ph: 28, phl: 28, kz: 27, kaz: 27,
            az: 26, aze: 26, hu: 26, hun: 26, iq: 26, irq: 26, ma: 26, mar: 26,
            nz: 25, nzl: 25, ie: 25, irl: 25, qa: 25, qat: 25, uz: 24, uzb: 24
        };
        function getRealPowerBase(country) {
            if (!country) return 10;
            const id = (country.id || '').toLowerCase();
            if (REAL_POWER_INDEX[id]) return REAL_POWER_INDEX[id] * 42;
            const nm = (country.name || '').toLowerCase();
            if (nm.includes('amerika') || nm.includes('abd')) return 99 * 42;
            if (nm.includes('çin')) return 94 * 42;
            if (nm.includes('rusya')) return 84 * 42;
            if (nm.includes('hindistan')) return 78 * 42;
            if (nm.includes('birleşik krallık') || nm.includes('ingiltere')) return 71 * 42;
            if (nm.includes('fransa')) return 70 * 42;
            if (nm.includes('almanya')) return 69 * 42;
            if (nm.includes('japonya')) return 67 * 42;
            if (nm.includes('güney kore')) return 63 * 42;
            if (nm.includes('türkiye')) return 61 * 42;
            if (nm.includes('italya')) return 59 * 42;
            if (nm.includes('brezilya')) return 56 * 42;
            return Math.min(22, Math.max(4, Math.round((country.army || 10) * 0.12 + (country.population || 5) * 0.15))) * 42;
        }
        function calculateHegemonyScore(country) {
            const isP = country.id === state.playerId;
            const b = calculateBudget(country);
            const realBase = getRealPowerBase(country);
            const ecoScore = Math.max(0, Math.round(country.treasury * 0.18)) + Math.max(0, b.net * 2.5);
            const milScore = Math.round((country.army || 0) * 3.8);
            const stabScore = Math.round((country.stability || 50) * 2.2);
            const techScore = isP ? state.researchedTechs.length * 140 : Math.min(4, Math.floor((state.turn - 1) / 4)) * 75;
            const vassalScore = getVassalCount(country.id) * 260 + getAnnexedCount(country.id) * 380;
            const allyScore = getAlliesForCountry(country.id).length * 55;
            return Math.round(realBase + ecoScore + milScore + stabScore + techScore + vassalScore + allyScore);
        }

        function getLeaderboard() {
            return COUNTRIES.filter(c => !(state.annexed && state.annexed[c.id])).map(c => ({
                country: c,
                score: calculateHegemonyScore(c),
                vassals: getVassalCount(c.id)
            })).sort((a, b) => b.score - a.score);
        }

        function calculateBudget(country) {
            const isP = country.id === state.playerId;
            const taxM = 1 + (isP ? getTechBonus('taxBonus') : 0);
            const tradeM = 1 + (isP ? getTechBonus('tradeBonus') : 0);
            const portM = 1 + (isP ? getTechBonus('portBonus') : 0);
            const allM = 1 + (isP ? getTechBonus('allIncome') : 0);
            const upRed = isP ? getTechBonus('upkeepReduce') : 0;

            const popBonus = 1 + Math.min(0.25, (country.population - 5) / 200);

            let tradeDeals = 0;
            Object.keys(state.tradeDeals).forEach(k => { if (pairHas(k, country.id)) tradeDeals += 12; });
            let vassalInc = getVassalCount(country.id) * 22;
            let embPen = 0;
            Object.keys(state.embargoes).forEach(k => { if (pairHas(k, country.id)) embPen += 12; });

            const taxRateMult = isP ? ((state.taxRate ?? 15) / 15) : 1;
            const moraleMult = isP ? (country.stability >= 80 ? 1.10 : (country.stability < 45 ? 0.85 : (country.stability < 60 ? 0.94 : 1.0))) : 1.0;
            const taxIncome = Math.round(country.tax * 0.78 * taxM * allM * popBonus * taxRateMult * moraleMult);
            const bloc = getCountryBloc(country.id);
            const oilPrice = state.oilPrice || 82;
            const oilIncome = Math.round(country.oil * (oilPrice / 165) * allM);
            const blocTradeBonus = (bloc === 'eu' || bloc === 'eu_nato') ? 18 : (bloc === 'gcc' ? 15 : 0);
            const energyImportCost = (country.oil < 25 && country.tax >= 55 && oilPrice > 85) ? Math.round((oilPrice - 80) * 0.45) : 0;
            const tradeIncome = Math.round((country.trade * tradeM + tradeDeals + blocTradeBonus) * allM);
            const portIncome = Math.round((country.portFee * (country.strait ? 0.45 : 1)) * portM * allM);
            let straitIncome = country.strait ? Math.round((country.portFee * 0.55) * portM * allM) : 0;
            if (isP) {
                const ownedStraits = getOwnedStraits(country.id);
                if (ownedStraits.length > 0) {
                    straitIncome = 0;
                    ownedStraits.forEach(st => {
                        const cfg = getStraitState(st.id, st.defaultFee);
                        if (cfg.status === 'open') straitIncome += Math.round(cfg.fee * 0.95 * portM * allM);
                        else if (cfg.status === 'restricted') straitIncome += Math.round(cfg.fee * 0.55 * portM * allM);
                    });
                }
            }
            const provIncome = getProvinceBonusIncome(country.id);
            const totalIncome = taxIncome + oilIncome + tradeIncome + portIncome + straitIncome + vassalInc + provIncome;

            const armyUpkeep = Math.round(country.upkeep * (1 - upRed));
            const infraExpense = country.infraCost;
            const debtInterest = country.treasury < 0 ? Math.max(15, Math.round(Math.abs(country.treasury) * 0.08)) : 0;
            const foreignExpense = country.foreignCost + embPen + debtInterest + energyImportCost;
            const totalExpense = armyUpkeep + infraExpense + foreignExpense;

            return {
                incomes: [
                    { label: 'Vergi Gelirleri', val: taxIncome },
                    { label: 'Eyalet Gelirleri', val: provIncome },
                    { label: `Petrol & Enerji İhracatı ($${oilPrice}/v)`, val: oilIncome },
                    { label: 'Ticaret Gelirleri', val: tradeIncome },
                    { label: 'Liman Gelirleri', val: portIncome },
                    { label: 'Boğaz / Kanal Geçiş Ücretleri', val: straitIncome },
                    ...(vassalInc > 0 ? [{ label: 'Vasal Haraçları', val: vassalInc }] : [])
                ],
                expenses: [
                    { label: 'Ordu Bakımı', val: armyUpkeep },
                    { label: 'Altyapı / Yatırım Giderleri', val: infraExpense },
                    { label: 'Dış Giderler / Ambargo Etkisi', val: country.foreignCost + embPen },
                    ...(energyImportCost > 0 ? [{ label: `Enerji İthalat Yükü ($${oilPrice}/v)`, val: energyImportCost }] : []),
                    ...(debtInterest > 0 ? [{ label: 'Borç Faizi (Eksi Hazine)', val: debtInterest }] : [])
                ],
                totalIncome, totalExpense, net: totalIncome - totalExpense, debtInterest
            };
        }

        // ============================================================
        // MÜTTEFİK DESTEKLİ & SINIR TABANLI SAVAŞ ÇÖZÜMLEME
        // ============================================================
        function getWarAllyBonus(countryId, opponentId) {
            const allies = getAlliesForCountry(countryId).filter(aId => {
                if (aId === opponentId) return false;
                if (state.wars[pairKey(aId, countryId)]) return false;
                if (state.alliances[pairKey(aId, opponentId)]) return false;
                return true;
            });
            return {
                count: allies.length,
                names: allies.map(id => getCountry(id)?.name).filter(Boolean),
                mult: Math.min(0.30, allies.length * 0.15)
            };
        }

        function resolveAllWars() {
            const warNews = [];
            const player = getPlayer();

            Object.keys(state.wars).forEach(k => {
                const war = state.wars[k];
                const attacker = getCountry(war.attacker);
                const defender = getCountry(war.defender);
                if (!attacker || !defender) { delete state.wars[k]; return; }

                // Canlı cephe savaşı bu cepheyi zaten yürütüyorsa çift sayma!
                const liveAttBattle = cepheBattles[`${attacker.id}_${defender.id}`];
                const liveDefBattle = cepheBattles[`${defender.id}_${attacker.id}`];
                const hasLiveDivs = state.divisions.some(d =>
                    d.strength > 0 &&
                    ((d.ownerId === attacker.id && d.targetCountryId === defender.id) ||
                     (d.ownerId === defender.id && d.targetCountryId === attacker.id))
                );

                const involvesPlayer = attacker.id === player.id || defender.id === player.id;
                if (liveAttBattle || liveDefBattle || (hasLiveDivs && involvesPlayer)) {
                    const other = attacker.id === player.id ? defender : attacker;
                    const pProg = Math.round(getPlayerWarProgress(war, player.id));
                    warNews.push(`${player.name} - ${other.name} sınır cephesinde çarpışmalar sürüyor. İlerleme: %${pProg}.`);
                    return;
                }

                // Hızlı tur atlama veya pasif AI savaşlarında sınır eyaleti ele geçirerek ilerle
                const atkAlly = getWarAllyBonus(attacker.id, defender.id);
                const defAlly = getWarAllyBonus(defender.id, attacker.id);
                const atkPower = attacker.army * (1 + (attacker.id === player.id ? getTechBonus('armyPower') : 0) + atkAlly.mult);
                const defBloc = getCountryBloc(defender.id);
                const blocDefBonus = (defBloc === 'nato' || defBloc === 'eu_nato') ? 0.12 : (defBloc === 'csto' ? 0.10 : 0);
                const defPower = defender.army * (1 + (defender.id === player.id ? getTechBonus('defense') : 0) + defAlly.mult + blocDefBonus);

                const rawDelta = Math.round((atkPower - defPower) * 0.12) + Math.floor(Math.random() * 11) - 5;
                war.progress = Math.max(0, Math.min(100, war.progress + rawDelta));

                const winnerSide = rawDelta >= 0 ? attacker : defender;
                const loserSide = rawDelta >= 0 ? defender : attacker;
                const remProvs = getOwnedProvinces(loserSide.id);

                if (remProvs.length > 0 && Math.abs(rawDelta) >= 8) {
                    const frontProv = pickFrontierProvince(loserSide.id, winnerSide.id);
                    if (frontProv) {
                        frontProv.ownerId = winnerSide.id;
                        frontProv.loyalty = 44;
                        lastCapturedByFront[`${winnerSide.id}_${loserSide.id}`] = { x: frontProv.x, y: frontProv.y, provId: frontProv.id };
                        occupationDirty = true;
                        cepheStaticDirty = true;
                        const capMsg = `🏴 ${winnerSide.flag} ${winnerSide.name}, sınırda ${frontProv.name} eyaletini ele geçirdi!`;
                        if (involvesPlayer) warNews.push(capMsg); else state.aiLog.push(capMsg);
                        addTimeline(capMsg, 'war');
                    }
                }

                const remDef = getOwnedProvinces(defender.id).length;
                const remAtk = getOwnedProvinces(attacker.id).length;
                if (remDef === 0 || war.progress >= 100) {
                    if (attacker.id === player.id) {
                        pauseRealTimeForModal();
                        openVictoryChoiceModal(attacker.id, defender.id, k);
                    } else {
                        annexCountry(attacker.id, defender.id);
                        delete state.wars[k];
                        const msg = `🏆 ${attacker.flag} ${attacker.name}, ${defender.flag} ${defender.name}'yi kesin zaferle ilhak etti!`;
                        if (involvesPlayer) warNews.push(msg); else state.aiLog.push(msg);
                    }
                } else if (remAtk === 0 || war.progress <= 0) {
                    const indemnity = Math.min(200, Math.max(50, Math.round(attacker.treasury * 0.25)));
                    attacker.treasury -= indemnity;
                    defender.treasury += indemnity;
                    delete state.wars[k];
                    const msg = `🛡️ ${defender.flag} ${defender.name}, ${attacker.flag} ${attacker.name} saldırısını püskürttü! (+${indemnity} M$ tazminat)`;
                    if (involvesPlayer) warNews.push(msg); else state.aiLog.push(msg);
                } else if (involvesPlayer) {
                    const other = attacker.id === player.id ? defender : attacker;
                    const pProg = Math.round(getPlayerWarProgress(war, player.id));
                    warNews.push(`${player.name} - ${other.name} sınırında çatışmalar sürüyor. İlerlemeniz: %${pProg}.`);
                }
            });

            return warNews;
        }

        // ============================================================
        // AI SİSTEMİ (SINIR CEPHELİ TÜMEN KONUŞLANDIRMASIYLA)
        // ============================================================
        function runAITurn() {
            state.aiLog = [];
            const player = getPlayer();

                // Oyuncunun tümenleri de savaşta tamamen otomatik sınıra & cepheye ilerlesin!
                if (state.playerId) {
                    Object.keys(state.wars).forEach(wk => {
                        if (!pairHas(wk, state.playerId)) return;
                        const war = state.wars[wk];
                        const eId = war.attacker === state.playerId ? war.defender : war.attacker;
                        if (!getCountry(eId) || (state.annexed && state.annexed[eId])) return;
                        const idleP = state.divisions.filter(d => d.ownerId === state.playerId && d.strength > 0 && d.targetCountryId !== eId);
                        if (idleP.length > 0) autoDeployArmyToFront(state.playerId, eId);
                    });
                }
            COUNTRIES.forEach(c => {
                if (c.id === state.playerId) return;
                if (state.vassals[c.id] || (state.annexed && state.annexed[c.id])) return;

                const b = calculateBudget(c);
                c.treasury += b.net;
                if (c.treasury < 0) c.stability = Math.max(15, c.stability - 2);

                if (c.treasury > 400 && Math.random() < 0.35) {
                    c.treasury -= 80; c.army += 8; c.upkeep += 3;
                    // AI mevcut bir tümenini güçlendirsin (savaşta sınır hattında aktif kalsın)
                    const aiDiv = state.divisions.find(d => d.ownerId === c.id && d.strength > 0);
                    if (aiDiv) { aiDiv.strength += 8; aiDiv.maxStrength = Math.max(aiDiv.maxStrength, aiDiv.strength); }
                    state.aiLog.push(`${c.flag} ${c.name} orduyu güçlendirdi.`);
                } else if (c.treasury > 300 && Math.random() < 0.25) {
                    c.treasury -= 100; c.tax += 8;
                    state.aiLog.push(`${c.flag} ${c.name} altyapı yatırımı yaptı.`);
                }

                // Akıllı AI: Oyuncu zayıfsa, düşmansa ve müttefik değilse savaş açabilsin!
                if (state.turn >= 4 && player && !state.gameOver && !state.vassals[c.id] && !(state.annexed && state.annexed[c.id])) {
                    const pk = pairKey(c.id, player.id);
                    const pRel = state.relations[pk] || 0;
                    const isBorderP = (typeof LAND_NEIGHBORS !== 'undefined' && LAND_NEIGHBORS[c.id] && LAND_NEIGHBORS[c.id].includes(player.id));
                    const pWarCount = Object.keys(state.wars || {}).filter(wk => pairHas(wk, c.id)).length;
                    const diffAgg = state.difficulty === 'easy' ? 0.015 : (state.difficulty === 'hard' ? 0.085 : 0.04);
                    const powerEdge = (c.army || 0) >= Math.max(15, (player.army || 10) * (state.difficulty === 'hard' ? 1.05 : 1.25));
                    if (!state.wars[pk] && !state.alliances[pk] && pWarCount === 0 && pRel <= -35 && powerEdge && (isBorderP || (c.army || 0) >= 85) && Math.random() < diffAgg) {
                        state.wars[pk] = { attacker: c.id, defender: player.id, progress: 48, startTurn: state.turn };
                        cepheStaticDirty = true;
                        playSound('war_siren');
                        showToast(`🚨 ${c.flag} ${c.name} SİZE SAVAŞ İLAN ETTİ!`, 'error');
                        addInboxMessage(c.flag, `${c.name} Savaş İlan Etti!`, `${c.name} yönetimi sınırlarımızda ve bölgede üstünlük kurmak amacıyla ${player.name}'a savaş ilan etti! Ordularınızı hemen hazırlayın.`, 'war');
                        addTimeline(`⚔️ ${c.flag} ${c.name}, ${player.flag} ${player.name}'a savaş ilan etti!`, 'war');
                        state.aiLog.push(`🚨 ${c.flag} ${c.name}, ${player.flag} ${player.name}'a savaş ilan etti!`);
                        autoDeployArmyToFront(c.id, player.id);
                    }
                }
                // AI savaşta ise boşta duran tümenlerini otomatik olarak sınıra sürsün!
                Object.keys(state.wars).forEach(wk => {
                    if (!pairHas(wk, c.id)) return;
                    const war = state.wars[wk];
                    const enemyId = war.attacker === c.id ? war.defender : war.attacker;
                    if (!getCountry(enemyId) || (state.annexed && state.annexed[enemyId])) return;
                    const idleAiDivs = state.divisions.filter(d => d.ownerId === c.id && d.strength > 0 && d.targetCountryId !== enemyId);
                    if (idleAiDivs.length > 0 && (war.attacker === c.id || c.army >= getCountry(enemyId).army * 0.7)) {
                        autoDeployArmyToFront(c.id, enemyId);
                    }
                });

                COUNTRIES.forEach(other => {
                    if (other.id === c.id || other.id === state.playerId) return;
                    if (state.vassals[other.id] || (state.annexed && state.annexed[other.id])) return;
                    const k = pairKey(c.id, other.id);
                    const rel = state.relations[k] || 0;

                    // AI-AI sadece mantıklı/bölgesel ittifaklar (komşu veya yakın coğrafya + iyi ilişki)
                    const distAi = Math.hypot((c.cx || 0) - (other.cx || 0), (c.cy || 0) - (other.cy || 0));
                    const isBorderAi = (typeof LAND_NEIGHBORS !== 'undefined' && LAND_NEIGHBORS[c.id] && LAND_NEIGHBORS[c.id].includes(other.id));
                    if (!state.alliances[k] && !state.wars[k] && (isBorderAi || distAi <= 260) && rel >= 15 && Math.random() < 0.11) {
                        state.alliances[k] = true;
                        state.aiLog.push(`🤝 ${c.flag} ${c.name} ile ${other.flag} ${other.name} bölgesel ittifak kurdu.`);
                        addTimeline(`🤝 ${c.flag} ${c.name} - ${other.flag} ${other.name} ittifakı`, 'info');
                    }

                    // AI-AI daha aktif savaş kararları (sınır komşuluğu ve güç üstünlüğü)
                    const isBorder = (typeof LAND_NEIGHBORS !== 'undefined' && LAND_NEIGHBORS[c.id] && LAND_NEIGHBORS[c.id].includes(other.id));
                    if (!state.wars[k] && !state.alliances[k] && Object.keys(state.wars).length < 18 && ((rel < -15 && c.army > other.army * 1.1) || (isBorder && rel < 0 && c.army > other.army * 1.35)) && Math.random() < 0.11) {
                        clearPairTreaties(c.id, other.id);
                        state.wars[k] = { attacker: c.id, defender: other.id, progress: 15 };
                        state.relations[k] = -100;
                        autoDeployArmyToFront(c.id, other.id);
                        // Diğer ülkelerin savaşları canlı akışta/haritada gizli: sadece tur sonu gazetesinde görünür!
                        state.aiLog.push(`⚔️ ${c.flag} ${c.name}, ${other.flag} ${other.name}'ye savaş ilan etti.`);
                    }
                });

                // Oyuncuya AI ittifak teklifi: SADECE komşu, yakın bölge veya yardım/bağış yapılmış ülkeler!
                const pk = pairKey(c.id, player.id);
                const prel = state.relations[pk] || 0;
                const pIsBorder = (typeof LAND_NEIGHBORS !== 'undefined' && LAND_NEIGHBORS[c.id] && LAND_NEIGHBORS[c.id].includes(player.id));
                const pDist = Math.hypot((c.cx || 0) - (player.cx || 0), (c.cy || 0) - (player.cy || 0));
                const helpedByPlayer = !!(state.aidSent && state.aidSent[c.id]);
                const isRelevantAlly = (pIsBorder && prel >= 12) || (pDist <= 220 && prel >= 25) || (helpedByPlayer && prel >= 5);
                if (!state.wars[pk] && !state.alliances[pk] && !state.vassals[c.id] && isRelevantAlly && !window._pendingAllianceOffer && Math.random() < 0.05) {
                    offerAllianceFromAI(c.id);
                }
                // AI ara sıra yakın müttefik veya dost oyuncuya ekonomik yardım/hibe gönderir!
                if (!state.wars[pk] && (state.alliances[pk] || (pDist <= 260 && prel >= 30)) && c.treasury > 500 && Math.random() < 0.015) {
                    const gift = Math.min(60, Math.round(c.treasury * 0.08));
                    c.treasury -= gift;
                    player.treasury += gift;
                    addInboxMessage(c.flag, `${c.name} Ekonomik Destek Gönderdi`, `${c.name} dostluk göstergesi olarak hazinenize +${gift} M$ hibe yolladı.`, 'info');
                    showToast(`💝 ${c.flag} ${c.name} size +${gift} M$ yardım gönderdi!`, 'success');
                }

                // AI'ın oyuncuya doğrudan savaş açması (daha gerçekçi & akıllı tehdit değerlendirmesi)
                if (!state.wars[pk] && !state.alliances[pk] && (prel < -25 || (pIsBorder && prel < -10 && c.army > player.army * 1.15)) && c.army >= player.army * 0.85 && Math.random() < 0.085) {
                    clearPairTreaties(c.id, player.id);
                    state.wars[pk] = { attacker: c.id, defender: player.id, progress: 15 };
                    state.relations[pk] = -100;
                    autoDeployArmyToFront(c.id, player.id);
                    state.aiLog.push(`⚔️ ${c.flag} ${c.name} sınırınıza savaş ilan etti!`);
                    addInboxMessage(c.flag, `${c.name} Savaş İlan Etti!`, `${c.name} birlikleri sınır hattınıza doğru taarruza geçti.`, 'war');
                    showToast(`⚔️ ${c.flag} ${c.name} size savaş ilan etti!`, 'warn');
                }
            });
        }

        window._pendingAllianceOffer = null;
        function offerAllianceFromAI(aiId) {
            const c = getCountry(aiId);
            if (!c || state.alliances[pairKey(aiId, state.playerId)] || state.wars[pairKey(aiId, state.playerId)]) return;
            window._pendingAllianceOffer = aiId;
            let banner = document.getElementById('ai-alliance-offer-banner');
            if (!banner) {
                banner = document.createElement('div');
                banner.id = 'ai-alliance-offer-banner';
                banner.className = 'bronze-panel fixed bottom-3 left-1/2 -translate-x-1/2 z-[120] rounded-xl px-3 py-2 flex items-center gap-2.5 shadow-2xl border border-sky-400/60 max-w-[92vw]';
                document.getElementById('game-root').appendChild(banner);
            }
            banner.innerHTML = `<span class="text-xl">${c.flag}</span>
                <div class="text-xs leading-tight min-w-0">
                    <div class="font-extrabold text-sky-300 truncate">${c.name} İttifak Teklifi</div>
                    <div class="text-[10px] text-stone-300">Birlikte hareket edelim mi?</div>
                </div>
                <button onclick="respondAllianceOffer(true)" class="px-2.5 py-1 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white text-[11px] font-bold shrink-0 cursor-pointer">Kabul</button>
                <button onclick="respondAllianceOffer(false)" class="px-2 py-1 rounded-lg bg-rose-700 hover:bg-rose-600 text-white text-[11px] font-bold shrink-0 cursor-pointer">Ret</button>`;
            banner.classList.remove('hidden');
            playSound('click');
            addInboxMessage(c.flag, `${c.name} İttifak Teklif Etti`, `${c.name} sizinle stratejik ittifak kurmak istiyor.`, 'info');
        }
        function respondAllianceOffer(accept) {
            const aiId = window._pendingAllianceOffer;
            window._pendingAllianceOffer = null;
            const banner = document.getElementById('ai-alliance-offer-banner');
            if (banner) banner.classList.add('hidden');
            if (!aiId) return;
            const c = getCountry(aiId);
            const k = pairKey(aiId, state.playerId);
            if (accept && c) {
                state.alliances[k] = true;
                state.relations[k] = Math.min(100, (state.relations[k] || 0) + 35);
                playSound('complete');
                showToast(`🤝 ${c.flag} ${c.name} ile ittifak kuruldu!`, 'success');
                addTimeline(`🤝 ${c.flag} ${c.name} ile ittifak anlaşması imzalandı.`, 'info');
            } else if (c) {
                state.relations[k] = Math.max(-100, (state.relations[k] || 0) - 10);
                showToast(`${c.flag} ${c.name} ittifak teklifi reddedildi.`, 'info');
            }
            updateAllUI();
        }

        function annexCountry(winnerId, loserId) {
            const w = getCountry(winnerId), l = getCountry(loserId);
            if (!w || !l || winnerId === loserId) return;
            clearPairTreaties(winnerId, loserId);
            state.annexed[loserId] = winnerId;
            Object.keys(state.annexed).forEach(tid => {
                if (state.annexed[tid] === loserId) state.annexed[tid] = winnerId;
            });
            w.tax += Math.round(l.tax * 0.5);
            w.trade += Math.round(l.trade * 0.5);
            w.oil += Math.round(l.oil * 0.5);
            w.portFee += Math.round(l.portFee * 0.4);
            w.army += Math.round(l.army * 0.25);
            w.treasury += Math.max(0, Math.round(l.treasury * 0.4));
            l.army = 0; l.treasury = 0;
            ensureProvinces();
            getOwnedProvinces(loserId).forEach(prov => {
                prov.ownerId = winnerId;
                prov.loyalty = Math.max(32, Math.min(54, prov.loyalty - 30));
            });
            if (state.divisions) state.divisions = state.divisions.filter(d => d.ownerId !== loserId);
            Object.keys(cepheBattles).forEach(bk => { if (bk.includes(loserId)) delete cepheBattles[bk]; });
            Object.keys(lastCapturedByFront).forEach(bk => { if (bk.includes(loserId)) delete lastCapturedByFront[bk]; });
            occupationDirty = true;
            cepheStaticDirty = true;
            addTimeline(`🏴 ${w.flag} ${w.name}, ${l.flag} ${l.name} topraklarını ilhak etti!`, 'war');
        }
        function getAnnexedCount(id) {
            return Object.values(state.annexed || {}).filter(owner => owner === id).length;
        }
        function toggleArmyBadges() {
            state.showArmyBadges = !state.showArmyBadges;
            const btn = document.getElementById('btn-army-badges');
            if (btn) btn.className = state.showArmyBadges
                ? 'px-2.5 py-1.5 rounded-lg text-[11px] font-bold text-left bg-rose-600 text-white cursor-pointer transition-all'
                : 'px-2.5 py-1.5 rounded-lg text-[11px] font-bold text-left text-rose-300 hover:bg-slate-800 cursor-pointer transition-all';
            playSound('click');
            renderMap();
        }
        function openTimelineModal() {
            playSound('click');
            const list = document.getElementById('timeline-list');
            const items = state.timeline || [];
            list.innerHTML = items.length ? items.map(it => {
                const border = it.cat === 'war' ? 'border-rose-500/40 bg-rose-950/30' : (it.cat === 'diplo' ? 'border-sky-500/40 bg-sky-950/30' : 'border-slate-700 bg-slate-800/60');
                return `<div class="p-2.5 rounded-xl border ${border} flex items-start gap-2.5">
                    <span class="text-[10px] font-bold text-amber-400 shrink-0 w-20">${it.date}</span>
                    <span class="text-slate-200 leading-snug">${it.text}</span>
                </div>`;
            }).join('') : '<div class="text-center text-slate-400 py-8">Henüz önemli bir gelişme kaydedilmedi. Tur atladıkça olaylar burada listelenecek.</div>';
            document.getElementById('timeline-modal').classList.remove('hidden');
        }
        function leaveBloc() {
            const p = getPlayer(), b = getCountryBloc(p.id);
            if (b === 'none') return;
            state.blocs[p.id] = 'none';
            p.stability = Math.max(10, p.stability - 8);
            COUNTRIES.forEach(c => {
                if (c.id !== p.id && getCountryBloc(c.id) === b) {
                    const k = pairKey(p.id, c.id);
                    state.relations[k] = Math.max(-100, (state.relations[k] || 0) - 15);
                }
            });
            addTimeline(`🏛️ ${p.flag} ${p.name}, ${BLOC_LABELS[b]} bloğundan ayrıldı.`, 'diplo');
            showToast(`${BLOC_LABELS[b]} bloğundan ayrıldınız (-8 istikrar).`, 'warn');
            updateAllUI(); saveGame(false);
        }
        function joinBloc(blocCode) {
            const p = getPlayer();
            if (p.treasury < 100) return showToast('Bloğa katılım için 100 M$ gerekli!', 'error');
            p.treasury -= 100;
            state.blocs[p.id] = blocCode;
            addTimeline(`🏛️ ${p.flag} ${p.name}, ${BLOC_LABELS[blocCode]} bloğuna katıldı!`, 'diplo');
            playSound('tech');
            showToast(`🏛️ ${BLOC_LABELS[blocCode]} bloğuna katıldınız!`, 'success');
            updateAllUI(); saveGame(false);
        }

        function clearPairTreaties(aId, bId) {
            const k = pairKey(aId, bId);
            delete state.alliances[k];
            delete state.tradeDeals[k];
            if (state.vassals[aId] === bId) delete state.vassals[aId];
            if (state.vassals[bId] === aId) delete state.vassals[bId];
        }

        // ============================================================
        // HARİTA MODLARI
        // ============================================================
        function setMapMode(mode) {
            state.mapMode = mode;
            playSound('click');
            updateMapModeButtons();
            renderMap();
        }

        function updateMapModeButtons() {
            ['political', 'relations', 'economy', 'religion', 'bloc'].forEach(m => {
                const btn = document.getElementById(`mode-${m}`);
                if (!btn) return;
                btn.className = m === state.mapMode
                    ? 'px-2.5 py-1.5 rounded-lg text-[11px] font-bold text-left bg-amber-500 text-slate-950 cursor-pointer transition-all'
                    : 'px-2.5 py-1.5 rounded-lg text-[11px] font-bold text-left text-slate-300 hover:bg-slate-800 cursor-pointer transition-all';
            });
        }

        function getCountryFill(c) {
            const mode = state.mapMode;
            const refId = state.playerId;

            if (mode === 'political') {
                const ownerId = state.annexed && state.annexed[c.id];
                return ownerId ? (getCountry(ownerId)?.color || c.color) : c.color;
            }
            if (mode === 'bloc') return BLOC_COLORS[getCountryBloc(c.id)] || '#475569';
            if (mode === 'religion') return RELIGION_COLORS[c.religion] || '#64748b';
            if (mode === 'economy') {
                const wealth = c.treasury + c.oil * 6;
                if (wealth >= 2200) return '#059669';
                if (wealth >= 1500) return '#10b981';
                if (wealth >= 950) return '#ca8a04';
                if (wealth >= 500) return '#d97706';
                return '#64748b';
            }
            if (mode === 'relations') {
                if (c.id === refId) return '#f59e0b';
                const k = pairKey(refId, c.id);
                if (state.wars[k]) return '#be123c';
                if (state.alliances[k]) return '#0ea5e9';
                const rel = state.relations[k] || 0;
                if (rel >= 35) return '#16a34a';
                if (rel >= 10) return '#4ade80';
                if (rel > -15) return '#475569';
                if (rel > -40) return '#ea580c';
                return '#dc2626';
            }
            return c.color;
        }

        function renderMapLegend() {
            const el = document.getElementById('map-legend');
            if (!el) return;
            const chip = (color, text) => `<div class="px-2 py-0.5 rounded-lg bg-slate-900/85 border border-slate-700/80 text-[10px] text-slate-200 flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full" style="background:${color}"></span>${text}</div>`;

            if (state.mapMode === 'political') {
                el.innerHTML = chip('#22d3ee', 'Liman') + chip('#fbbf24', 'Boğaz / Başkent');
                el.classList.remove('hidden');
            } else if (state.mapMode === 'relations') {
                el.innerHTML = chip('#f59e0b', 'Siz') + chip('#0ea5e9', 'Müttefik') + chip('#16a34a', 'Dost') + chip('#475569', 'Nötr') + chip('#dc2626', 'Düşman') + chip('#be123c', 'Savaş');
                el.classList.remove('hidden');
            } else if (state.mapMode === 'economy') {
                el.innerHTML = chip('#059669', 'Çok Zengin') + chip('#ca8a04', 'Orta') + chip('#64748b', 'Zayıf');
                el.classList.remove('hidden');
            } else if (state.mapMode === 'bloc') {
                el.innerHTML = chip('#2563eb', 'AB+NATO') + chip('#0284c7', 'NATO') + chip('#6366f1', 'AB') + chip('#10b981', 'KİK') + chip('#dc2626', 'Avrasya Paktı') + chip('#475569', 'Bağımsız');
                el.classList.remove('hidden');
            } else if (state.mapMode === 'religion') {
                el.innerHTML = chip('#16a34a', 'Sünni') + chip('#0891b2', 'Şii') + chip('#ca8a04', 'İbadi') + chip('#db2777', 'Hristiyan') + chip('#f97316', 'Hindu') + chip('#eab308', 'Budist') + chip('#2563eb', 'Yahudi') + chip('#9333ea', 'Karma');
                el.classList.remove('hidden');
            }
        }

        // ============================================================
        // RENDER
        // ============================================================
        function toggleLandscapeKeyboard() {
            const kb = document.getElementById('landscape-kb');
            if (!kb) return;
            kb.classList.toggle('hidden');
            const inp = document.getElementById('country-search-input');
            if (inp && !kb.classList.contains('hidden')) inp.blur(); // iPhone dik sistem klavyesini kapat!
        }
        function kbType(ch) {
            const inp = document.getElementById('country-search-input');
            if (!inp) return;
            inp.value += ch;
            filterCountrySelect(inp.value);
        }
        function kbBackspace() {
            const inp = document.getElementById('country-search-input');
            if (!inp) return;
            inp.value = inp.value.slice(0, -1);
            filterCountrySelect(inp.value);
        }
        function clearSearchInput() {
            const inp = document.getElementById('country-search-input');
            if (inp) { inp.value = ''; filterCountrySelect(''); }
        }
        function filterCountrySelect(q) {
            const term = (q || '').trim().toLocaleLowerCase('tr-TR');
            const filtered = COUNTRIES.filter(c => c.name.toLocaleLowerCase('tr-TR').includes(term) || c.capital.toLocaleLowerCase('tr-TR').includes(term));
            document.getElementById('country-select-grid').innerHTML = filtered.map(c => `
                <button onclick="startGame('${c.id}')" class="group flex flex-col items-center p-2.5 rounded-xl bg-slate-800/80 hover:bg-slate-700 border border-slate-700 hover:border-amber-400 transition-all cursor-pointer">
                    <span class="text-2xl mb-1 group-hover:scale-110 transition-transform">${c.flag}</span>
                    <span class="font-bold text-xs text-white text-center">${c.name}</span>
                    <span class="text-[10px] text-slate-400 mt-0.5 text-center">${REGIMES[c.regime]}</span>
                    <div class="text-[10px] text-emerald-400 mt-1 font-semibold">${c.treasury} M$ • ${c.army}K</div>
                </button>
            `).join('');
        }
        function renderCountrySelect() {
            filterCountrySelect('');
        }

        window._selectedDifficulty = window._selectedDifficulty || 'normal';
        function setGameDifficulty(diff) {
            window._selectedDifficulty = diff;
            ['easy', 'normal', 'hard'].forEach(d => {
                const btn = document.getElementById('diff-btn-' + d);
                if (!btn) return;
                if (d === diff) {
                    const cls = d === 'easy' ? 'bg-emerald-500 text-slate-950' : (d === 'hard' ? 'bg-rose-600 text-white' : 'bg-amber-500 text-slate-950');
                    btn.className = `px-3 py-1 rounded-full text-[11px] font-extrabold cursor-pointer transition-all shadow ${cls}`;
                } else {
                    btn.className = 'px-3 py-1 rounded-full text-[11px] font-extrabold cursor-pointer transition-all text-slate-300 hover:text-white';
                }
            });
        }

        window._gameLang = window._gameLang || 'tr';
        const I18N_UI = {
            tr: {
                lang: 'Dil:', diff: 'Zorluk:', easy: 'Kolay', normal: 'Orta', hard: 'Zor',
                intro: 'Dünya haritasındaki 220 ülke ve bölgeden birini seçin. Diplomasi, ekonomi ve stratejiyle dünyaya hükmedin.',
                news: 'WARMARCK POSTASI', speaker: 'Albay Cem Söylemez', rank: 'Genelkurmay Brifing Subayı',
                skip: 'Atla', back: '◂ Geri', next: 'İleri ▸', finish: 'Oyuna Başla ✓', step: 'Adım',
                land: 'Kara', seaAir: '✈️ Deniz/Hava', airMissile: '✈️+🚀 Hava/Füze', tutBtn: '🎖️ Öğretici'
            },
            en: {
                lang: 'Language:', diff: 'Difficulty:', easy: 'Easy', normal: 'Normal', hard: 'Hard',
                intro: 'Choose from 220 nations and territories on the world map. Rule through diplomacy, economy, and strategy.',
                news: 'WARMARCK POST', speaker: 'Col. Cem Söylemez', rank: 'General Staff Briefing Officer',
                skip: 'Skip', back: '◂ Back', next: 'Next ▸', finish: 'Start Game ✓', step: 'Step',
                land: 'Land', seaAir: '✈️ Sea/Air', airMissile: '✈️+🚀 Air/Missile', tutBtn: '🎖️ Tutorial'
            },
            de: {
                lang: 'Sprache:', diff: 'Schwierigkeit:', easy: 'Einfach', normal: 'Mittel', hard: 'Schwer',
                intro: 'Wähle eine von 220 Nationen auf der Weltkarte. Herrsche durch Diplomatie, Wirtschaft und Strategie.',
                news: 'WARMARCK POST', speaker: 'Oberst Cem Söylemez', rank: 'Generalstabsoffizier',
                skip: 'Überspringen', back: '◂ Zurück', next: 'Weiter ▸', finish: 'Starten ✓', step: 'Schritt',
                land: 'Land', seaAir: '✈️ See/Luft', airMissile: '✈️+🚀 Luft/Rakete', tutBtn: '🎖️ Einführung'
            },
            it: {
                lang: 'Lingua:', diff: 'Difficoltà:', easy: 'Facile', normal: 'Normale', hard: 'Difficile',
                intro: 'Scegli una tra 220 nazioni sulla mappa del mondo. Domina con diplomazia, economia e strategia.',
                news: 'WARMARCK POSTA', speaker: 'Col. Cem Söylemez', rank: 'Ufficiale dello Stato Maggiore',
                skip: 'Salta', back: '◂ Indietro', next: 'Avanti ▸', finish: 'Inizia ✓', step: 'Passo',
                land: 'Terra', seaAir: '✈️ Mare/Aria', airMissile: '✈️+🚀 Aria/Missili', tutBtn: '🎖️ Tutorial'
            },
            ru: {
                lang: 'Язык:', diff: 'Сложность:', easy: 'Легко', normal: 'Норма', hard: 'Сложно',
                intro: 'Выберите одну из 220 стран на карте мира. Правьте с помощью дипломатии, экономики и стратегии.',
                news: 'WARMARCK ВЕСТНИК', speaker: 'Полковник Джем Сёйлемез', rank: 'Офицер Генерального штаба',
                skip: 'Пропустить', back: '◂ Назад', next: 'Далее ▸', finish: 'Начать ✓', step: 'Шаг',
                land: 'Суша', seaAir: '✈️ Море/Воздух', airMissile: '✈️+🚀 Воздух/Ракеты', tutBtn: '🎖️ Обучение'
            }
        };
        const TUT_STEPS = {
            tr: [
                { target: null, title: 'Warmarck Karargahına Hoş Geldin!', body: 'Emret komutan! Ben Albay Cem Söylemez. Şeffaf brifing ekranı üzerinde şimdi sana tüm butonları, savaş sistemlerini ve diplomasiyi tek tek göstereceğim.' },
                { target: '#hud-top-bar', pad: 6, shape: 'round', title: 'Ülke Durum & Güç Paneli', body: 'Sol üstteki panelde ülke bayrağını, dünya sıralamanı, toprak payını, istikrarını ve toplam ordu gücünü anlık takip edersin.' },
                { target: '#btn-budget', pad: 6, shape: 'circle', title: 'Hazine & Bütçe Butonu', body: 'Vergi oranlarını ayarla, net gelirini incele, fabrika kur ve hazinenin tüm ayrıntılarını buradan yönet.' },
                { target: '#hud-time-bar', pad: 6, shape: 'round', title: 'Zaman & Hız Kontrolleri', body: 'Oyunu başlat/duraklat, akış hızını artır ya da ay atla tuşuyla hızlıca ilerle.' },
                { target: '#btn-grand-strategy', pad: 7, shape: 'circle', title: 'Strateji Merkezi (Generaller)', body: 'Buradan ücretsiz general atayabilir, ittifaklar kurabilir ve büyük devlet stratejilerini yönetebilirsin.' },
                { target: '#rail-btn-ordular', pad: 7, shape: 'circle', title: 'Ordular & Cephe Paneli', body: 'Aktif tümenlerini gör, cephe hatlarını kontrol et ve düşmana taarruz planla.' },
                { target: '#rail-btn-recruit', pad: 7, shape: 'circle', title: 'Ordu Basma & Eğitim Merkezi', body: 'Bu fabrika butonuyla piyade, zırhlı, topçu veya yeni birlikler üretip eğitim kuyruğuna ekleyebilirsin.' },
                { target: '#rail-btn-layers', pad: 7, shape: 'circle', title: 'Harita Modları & Katmanlar', body: 'Siyasi, diplomatik ilişki, ekonomi, güncel din haritası ve gerçekçi iç bölge sınırlarını (ör. Türkiye 15 bölge) buradan açarsın.' },
                { target: '#rail-btn-provinces', pad: 7, shape: 'circle', title: 'Eyalet & Bölge Yönetimi', body: 'Ülkenin her bir bölgesinin gelişimini, üretimini ve güvenliğini tek ekranda inceleyip güçlendirebilirsin.' },
                { target: '#rail-btn-inbox', pad: 7, shape: 'circle', title: 'Gelen Kutusu & Diplomasi', body: 'Yabancı ülkelerden gelen ittifak, ticaret, ültimatom ve barış tekliflerini bu kutudan yanıtlayabilirsin.' },
                { target: '#rail-btn-news', pad: 7, shape: 'circle', title: 'Warmarck Postası', body: 'Dünyada çıkan savaşları, devrimleri, ekonomik krizleri ve önemli gelişmeleri gazete manşetlerinden takip et.' },
                { target: '#rail-btn-tech', pad: 7, shape: 'circle', title: 'Teknoloji Ağacı', body: 'Sanayi, askeri ve stratejik araştırmalar açarak orduna ve ekonomine kalıcı üstünlük kazandır.' },
                { target: '#rail-btn-leaderboard', pad: 7, shape: 'circle', title: 'Liderlik Tablosu', body: '220 ülke arasında dünya sıralamanı ve süper güçlerle olan farkını buradan takip et.' },
                { target: null, title: 'Savaş, Füzeler & Barış Masası', body: 'Kara sınırı olanlarla cepheden savaşırsın. Kara sınırı olmayanlarla deniz savaşı, uzun menzilli uçaklar ve başkentten kalkan otomatik füzelerle savaşırsın! Barış masasında %60 ilerlemede kısmi ilhak (%40) + kalanını vasal yapma kozunu kullan.' },
                { target: '#settings-btn', pad: 7, shape: 'circle', title: 'Ayarlar & Yeniden Başlatma', body: 'Ses, animasyon, karar kartları, kayıt/yükleme, ülke değiştirme ve bu öğreticiyi yeniden açma burada. Hazırsan dünyayı yönetmeye başla!' }
            ],
            en: [
                { target: null, title: 'Welcome to Warmarck HQ!', body: 'At ease, Commander! I am Colonel Cem Söylemez. On this transparent overlay I will walk you through every button, warfare system, and diplomacy tool.' },
                { target: '#hud-top-bar', pad: 6, shape: 'round', title: 'Nation Status & Power Bar', body: 'Track your flag, world rank, territory share, stability, and total military strength live.' },
                { target: '#btn-budget', pad: 6, shape: 'circle', title: 'Treasury & Budget', body: 'Adjust taxes, check net income, build factories, and manage your economy.' },
                { target: '#hud-time-bar', pad: 6, shape: 'round', title: 'Time & Speed Controls', body: 'Play/pause real-time flow, adjust speed, or skip ahead one month.' },
                { target: '#btn-grand-strategy', pad: 7, shape: 'circle', title: 'Grand Strategy Center', body: 'Appoint generals for free, form alliances, and run major strategic actions.' },
                { target: '#rail-btn-ordular', pad: 7, shape: 'circle', title: 'Armies & Frontlines', body: 'Inspect active divisions, check front lines, and launch offensives.' },
                { target: '#rail-btn-recruit', pad: 7, shape: 'circle', title: 'Recruitment & Training', body: 'Train infantry, armor, artillery, and queue new divisions from this factory button.' },
                { target: '#rail-btn-layers', pad: 7, shape: 'circle', title: 'Map Modes & Layers', body: 'Switch between political, relations, economy, religion demographics, and realistic internal region borders (15 in Turkey).' },
                { target: '#rail-btn-provinces', pad: 7, shape: 'circle', title: 'Province Management', body: 'Inspect and develop the output and strength of every region inside your nation.' },
                { target: '#rail-btn-inbox', pad: 7, shape: 'circle', title: 'Diplomatic Inbox', body: 'Respond to alliance offers, trade deals, ultimatums, and peace requests.' },
                { target: '#rail-btn-news', pad: 7, shape: 'circle', title: 'Warmarck Post', body: 'Read global headlines covering wars, alliances, and major world events.' },
                { target: '#rail-btn-tech', pad: 7, shape: 'circle', title: 'Technology Tree', body: 'Research military and industrial upgrades for permanent bonuses.' },
                { target: '#rail-btn-leaderboard', pad: 7, shape: 'circle', title: 'World Leaderboard', body: 'Compare your global rank against all 220 playable nations.' },
                { target: null, title: 'Warfare, Missiles & Peace', body: 'Fight neighbors across land fronts. Overseas wars feature naval battles, strike jets, and automatic capital-to-capital missiles. At 60% progress, use Partial Annex (40%) + Vassalize!' },
                { target: '#settings-btn', pad: 7, shape: 'circle', title: 'Settings Menu', body: 'Control sound, animations, saves, switch nation, or replay this tutorial anytime. Good luck, Commander!' }
            ],
            de: [
                { target: null, title: 'Willkommen im Warmarck-HQ!', body: 'Kommandant! Ich bin Oberst Cem Söylemez. Ich erkläre dir jetzt Schritt für Schritt alle Knöpfe, Kriegssysteme und Diplomatie-Tools.' },
                { target: '#hud-top-bar', pad: 6, shape: 'round', title: 'Staatsstatus & Machtleiste', body: 'Flagge, Weltrang, Gebietsanteil, Stabilität und Armeestärke auf einen Blick.' },
                { target: '#btn-budget', pad: 6, shape: 'circle', title: 'Staatskasse & Budget', body: 'Steuern anpassen, Nettoeinkommen prüfen und die Wirtschaft steuern.' },
                { target: '#hud-time-bar', pad: 6, shape: 'round', title: 'Zeit- & Temposteuerung', body: 'Echtzeit starten/pausieren, Tempo wechseln oder einen Monat überspringen.' },
                { target: '#btn-grand-strategy', pad: 7, shape: 'circle', title: 'Strategiezentrum', body: 'Generäle kostenlos ernennen, Bündnisse schmieden und Großstrategien nutzen.' },
                { target: '#rail-btn-ordular', pad: 7, shape: 'circle', title: 'Armeen & Fronten', body: 'Aktive Divisionen prüfen und Offensiven koordinieren.' },
                { target: '#rail-btn-recruit', pad: 7, shape: 'circle', title: 'Rekrutierung & Ausbildung', body: 'Infanterie, Panzer und Artillerie ausbilden und einreihen.' },
                { target: '#rail-btn-layers', pad: 7, shape: 'circle', title: 'Kartenmodi & Ebenen', body: 'Politik, Beziehungen, Wirtschaft, Religionen und Binnengrenzen (15 in der Türkei) umschalten.' },
                { target: '#rail-btn-provinces', pad: 7, shape: 'circle', title: 'Provinzverwaltung', body: 'Jede Region deiner Nation gezielt ausbauen und stärken.' },
                { target: '#rail-btn-inbox', pad: 7, shape: 'circle', title: 'Posteingang & Diplomatie', body: 'Bündnisangebote, Handel, Ultimaten und Friedensvorschläge beantworten.' },
                { target: '#rail-btn-news', pad: 7, shape: 'circle', title: 'Warmarck Post', body: 'Alle Weltkriege und großen Schlagzeilen im Überblick.' },
                { target: '#rail-btn-tech', pad: 7, shape: 'circle', title: 'Technologiebaum', body: 'Militärische und industrielle Forschung für dauerhafte Vorteile.' },
                { target: '#rail-btn-leaderboard', pad: 7, shape: 'circle', title: 'Weltrangliste', body: 'Vergleiche deinen Rang mit allen 220 Nationen.' },
                { target: null, title: 'Krieg, Raketen & Friedenstisch', body: 'Bei Landgrenzen rücken Armeen vor; ohne Landgrenze kämpfen Flotten, Jets und automatische Raketen. Ab 60% kannst du 40% annektieren und den Rest vasallisieren!' },
                { target: '#settings-btn', pad: 7, shape: 'circle', title: 'Einstellungen', body: 'Ton, Animationen, Speichern, Länderwechsel und dieses Tutorial jederzeit wiederholen.' }
            ],
            it: [
                { target: null, title: 'Benvenuto al Quartier Generale!', body: 'Comandante! Sono il Colonnello Cem Söylemez. Ti mostrerò ogni pulsante, sistema di guerra e strumento diplomatico passo dopo passo.' },
                { target: '#hud-top-bar', pad: 6, shape: 'round', title: 'Stato della Nazione', body: 'Bandiera, classifica mondiale, territorio, stabilità e forza militare.' },
                { target: '#btn-budget', pad: 6, shape: 'circle', title: 'Tesoro & Bilancio', body: 'Regola tasse, entrate nette e gestione economica.' },
                { target: '#hud-time-bar', pad: 6, shape: 'round', title: 'Controllo del Tempo', body: 'Avvia o metti in pausa, cambia velocità o avanza di un mese.' },
                { target: '#btn-grand-strategy', pad: 7, shape: 'circle', title: 'Centro Strategia', body: 'Nomina generali gratis e guida le grandi manovre strategiche.' },
                { target: '#rail-btn-ordular', pad: 7, shape: 'circle', title: 'Eserciti & Fronti', body: 'Controlla divisioni attive e linee del fronte.' },
                { target: '#rail-btn-recruit', pad: 7, shape: 'circle', title: 'Reclutamento & Addestramento', body: 'Addestra fanteria, corazzati e artiglieria.' },
                { target: '#rail-btn-layers', pad: 7, shape: 'circle', title: 'Modalità Mappa', body: 'Politica, relazioni, economia, religioni e confini regionali (15 in Turchia).' },
                { target: '#rail-btn-provinces', pad: 7, shape: 'circle', title: 'Gestione Province', body: 'Sviluppa ogni singola regione della tua nazione.' },
                { target: '#rail-btn-inbox', pad: 7, shape: 'circle', title: 'Posta Diplomatica', body: 'Rispondi ad alleanze, scambi e richieste di pace.' },
                { target: '#rail-btn-news', pad: 7, shape: 'circle', title: 'Warmarck Posta', body: 'Leggi le notizie globali su guerre ed eventi.' },
                { target: '#rail-btn-tech', pad: 7, shape: 'circle', title: 'Albero Tecnologico', body: 'Ricerca potenziamenti militari e industriali permanenti.' },
                { target: '#rail-btn-leaderboard', pad: 7, shape: 'circle', title: 'Classifica Mondiale', body: 'Confronta il tuo rango tra 220 nazioni.' },
                { target: null, title: 'Guerra, Missili & Pace', body: 'Con confine terrestre avanzano gli eserciti; oltre mare combattono flotte, jet e missili automatici. Al 60% puoi annettere il 40% e rendere vassallo il resto!' },
                { target: '#settings-btn', pad: 7, shape: 'circle', title: 'Impostazioni', body: 'Audio, animazioni, salvataggi, cambio nazione e riavvio tutorial.' }
            ],
            ru: [
                { target: null, title: 'Добро пожаловать в штаб Warmarck!', body: 'Командир! Я полковник Джем Сёйлемез. Сейчас я покажу каждую кнопку, военные механики и дипломатию шаг за шагом.' },
                { target: '#hud-top-bar', pad: 6, shape: 'round', title: 'Панель государства', body: 'Флаг, мировой рейтинг, доля территории, стабильность и сила армии.' },
                { target: '#btn-budget', pad: 6, shape: 'circle', title: 'Казна и бюджет', body: 'Налоги, чистый доход и управление экономикой.' },
                { target: '#hud-time-bar', pad: 6, shape: 'round', title: 'Управление временем', body: 'Пауза/пуск, скорость времени и быстрый пропуск месяца.' },
                { target: '#btn-grand-strategy', pad: 7, shape: 'circle', title: 'Центр стратегии', body: 'Бесплатное назначение генералов и великие стратегические решения.' },
                { target: '#rail-btn-ordular', pad: 7, shape: 'circle', title: 'Армии и фронты', body: 'Контроль активных дивизий и линии фронта.' },
                { target: '#rail-btn-recruit', pad: 7, shape: 'circle', title: 'Найм и обучение войск', body: 'Пехота, танки, артиллерия и очередь подготовки дивизий.' },
                { target: '#rail-btn-layers', pad: 7, shape: 'circle', title: 'Режимы карты', body: 'Политика, отношения, экономика, религии и регионы (15 в Турции).' },
                { target: '#rail-btn-provinces', pad: 7, shape: 'circle', title: 'Управление регионами', body: 'Развивайте и укрепляйте каждый регион вашей страны.' },
                { target: '#rail-btn-inbox', pad: 7, shape: 'circle', title: 'Дипломатическая почта', body: 'Отвечайте на союзы, торговлю и мирные предложения.' },
                { target: '#rail-btn-news', pad: 7, shape: 'circle', title: 'Warmarck Вестник', body: 'Главные мировые новости и заголовки войн.' },
                { target: '#rail-btn-tech', pad: 7, shape: 'circle', title: 'Древо технологий', body: 'Военные и промышленные исследования с постоянными бонусами.' },
                { target: '#rail-btn-leaderboard', pad: 7, shape: 'circle', title: 'Таблица лидеров', body: 'Сравните своё место среди 220 стран мира.' },
                { target: null, title: 'Война, ракеты и мир', body: 'При общей границе наступают армии; за морем бьются флот, авиация и автоматические ракеты. При 60% можно аннексировать 40% и сделать остаток вассалом!' },
                { target: '#settings-btn', pad: 7, shape: 'circle', title: 'Настройки', body: 'Звук, анимации, сохранения, смена страны и повторное обучение.' }
            ]
        };
        let _tutIdx = 0;

        function setGameLanguage(lang) {
            window._gameLang = I18N_UI[lang] ? lang : 'tr';
            const t = I18N_UI[window._gameLang];
            ['tr', 'en', 'de', 'it', 'ru'].forEach(code => {
                const btn = document.getElementById('lang-btn-' + code);
                if (!btn) return;
                btn.className = code === window._gameLang
                    ? 'px-2.5 py-1 rounded-full text-[11px] font-extrabold cursor-pointer transition-all bg-sky-500 text-slate-950 shadow'
                    : 'px-2.5 py-1 rounded-full text-[11px] font-extrabold cursor-pointer transition-all text-slate-300 hover:text-white';
            });
            const setText = (id, val) => { const el = document.getElementById(id); if (el) el.textContent = val; };
            setText('lang-label', t.lang);
            setText('diff-label', t.diff);
            setText('diff-btn-easy', t.easy);
            setText('diff-btn-normal', t.normal);
            setText('diff-btn-hard', t.hard);
            setText('tut-speaker', t.speaker);
            setText('tut-rank', t.rank);
            setText('tut-skip-top', t.skip);
            setText('tut-skip-btn', t.skip);
            setText('tut-prev-btn', t.back);
            setText('start-tut-btn', t.tutBtn);
            const introP = document.querySelector('#country-select-screen p');
            if (introP) introP.textContent = t.intro;
            const newsTitle = document.querySelector('#newspaper-card h2');
            if (newsTitle) newsTitle.textContent = t.news;
            renderTutorialStep();
        }

        function toGameRootRect(el, root) {
            if (!el || !root) return null;
            const r = el.getBoundingClientRect();
            const rr = root.getBoundingClientRect();
            if (typeof currentlyRotated !== 'undefined' && currentlyRotated) {
                // #game-root transform: rotate(90deg) around top-left (left = vw, top = 0)
                // local (x, y) -> screen (rr.right - y, rr.top + x)
                return {
                    left: r.top - rr.top,
                    top: rr.right - r.right,
                    width: r.height,
                    height: r.width,
                    right: r.bottom - rr.top,
                    bottom: rr.right - r.left
                };
            }
            return {
                left: r.left - rr.left,
                top: r.top - rr.top,
                width: r.width,
                height: r.height,
                right: r.right - rr.left,
                bottom: r.bottom - rr.top
            };
        }

        function positionTutorialSpotlight(st) {
            const root = document.getElementById('game-root');
            const modal = document.getElementById('tutorial-modal');
            const fullDim = document.getElementById('tut-full-dim');
            const spot = document.getElementById('tut-spotlight');
            const ptr = document.getElementById('tut-pointer');
            const card = document.getElementById('tut-card');
            if (!root || !modal || modal.classList.contains('hidden') || !card) return;

            const vw = root.clientWidth || window.innerWidth;
            const vh = root.clientHeight || window.innerHeight;
            const targetEl = st && st.target ? document.querySelector(st.target) : null;
            if (targetEl && typeof targetEl.scrollIntoView === 'function') {
                const rail = document.getElementById('right-icon-rail');
                if (rail && rail.contains(targetEl)) {
                    targetEl.scrollIntoView({ block: 'nearest', inline: 'nearest' });
                }
            }
            const rect = targetEl ? toGameRootRect(targetEl, root) : null;
            const visible = rect && rect.width > 4 && rect.height > 4 && rect.right > 0 && rect.left < vw && rect.bottom > 0 && rect.top < vh;

            if (!visible) {
                if (fullDim) fullDim.classList.remove('hidden');
                if (spot) spot.classList.add('hidden');
                if (ptr) ptr.classList.add('hidden');
                card.style.left = '50%';
                card.style.top = '50%';
                card.style.transform = 'translate(-50%, -50%)';
                return;
            }

            if (fullDim) fullDim.classList.add('hidden');
            const pad = st.pad || 7;
            let x = Math.max(4, rect.left - pad);
            let y = Math.max(4, rect.top - pad);
            let w = Math.min(vw - x - 4, rect.width + pad * 2);
            let h = Math.min(vh - y - 4, rect.height + pad * 2);
            if (st.shape === 'circle') {
                const size = Math.max(w, h);
                const cx = rect.left + rect.width / 2;
                const cy = rect.top + rect.height / 2;
                w = size; h = size;
                x = Math.max(4, Math.min(vw - size - 4, cx - size / 2));
                y = Math.max(4, Math.min(vh - size - 4, cy - size / 2));
            }
            if (spot) {
                spot.classList.remove('hidden');
                spot.style.left = x + 'px';
                spot.style.top = y + 'px';
                spot.style.width = w + 'px';
                spot.style.height = h + 'px';
                spot.style.borderRadius = st.shape === 'circle' ? '9999px' : '16px';
            }

            // Place bouncing pointer arrow next to spotlight (in #game-root coords)
            const onRight = (rect.left + rect.width / 2) > vw * 0.55;
            if (ptr) {
                ptr.classList.remove('hidden');
                if (onRight) {
                    ptr.textContent = '👉';
                    ptr.style.left = Math.max(8, x - 34) + 'px';
                    ptr.style.top = (y + h / 2 - 14) + 'px';
                } else {
                    ptr.textContent = '👆';
                    ptr.style.left = (x + w / 2 - 14) + 'px';
                    ptr.style.top = Math.min(vh - 34, y + h + 6) + 'px';
                }
            }

            // Smartly place Colonel speech card away from spotlight inside #game-root
            const cardW = Math.min(vw * 0.92, 410);
            const cardEstH = Math.min(card.offsetHeight || 200, vh - 20);
            let cx, cy;
            if (onRight) {
                cx = Math.max(10, x - cardW - 42);
                cy = Math.max(10, Math.min(vh - cardEstH - 10, y - 6));
            } else {
                cx = Math.max(10, Math.min(vw - cardW - 10, x));
                cy = y + h + 36;
                if (cy + cardEstH > vh - 10) {
                    cy = Math.max(10, vh - cardEstH - 10);
                    cx = Math.min(vw - cardW - 10, Math.max(10, x + w + 16));
                }
            }
            card.style.transform = 'translate(0, 0)';
            card.style.left = cx + 'px';
            card.style.top = cy + 'px';
        }
        window.addEventListener('resize', () => {
            const m = document.getElementById('tutorial-modal');
            if (m && !m.classList.contains('hidden')) {
                const lang = I18N_UI[window._gameLang] ? window._gameLang : 'tr';
                const steps = TUT_STEPS[lang];
                positionTutorialSpotlight(steps[_tutIdx] || steps[0]);
            }
        });
        document.addEventListener('click', (ev) => {
            const dd = document.getElementById('settings-dropdown');
            const btn = document.getElementById('settings-btn');
            if (!dd || dd.classList.contains('hidden')) return;
            if (!dd.contains(ev.target) && (!btn || !btn.contains(ev.target))) {
                dd.classList.add('hidden');
            }
        });

        
        // 3 Albay sırayla konuşur (15 adım = her biri tam 5 adım!)
        const TUT_COLONELS = [
            {
                id: 'cem',
                border: 'border-amber-400',
                bg: 'from-emerald-900 via-stone-800 to-slate-900',
                nameColor: 'text-amber-300',
                rankColor: 'text-emerald-400',
                names: { tr: 'Albay Cem Söylemez', en: 'Col. Cem Söylemez', de: 'Oberst Cem Söylemez', it: 'Col. Cem Söylemez', ru: 'Полк. Джем Сёйлемез' },
                ranks: { tr: 'Genelkurmay Brifing Subayı', en: 'General Staff Briefing', de: 'Generalstabsoffizier', it: 'Stato Maggiore', ru: 'Офицер Генштаба' },
                svg: `<svg viewBox="0 0 88 88" width="56" height="56" xmlns="http://www.w3.org/2000/svg"><circle cx="44" cy="40" r="30" fill="#1e3a2f" opacity="0.55"/><path d="M10 88 C12 67, 25 60, 44 60 C63 60, 76 67, 78 88 Z" fill="#3b4d32"/><path d="M35 60 L44 76 L53 60 Z" fill="#d6d3c4"/><path d="M41 62 L47 62 L45.5 76 L42.5 76 Z" fill="#1c241b"/><rect x="13" y="64" width="16" height="7" rx="3" fill="#b45309" stroke="#fbbf24" stroke-width="1.2" transform="rotate(-14 21 67)"/><circle cx="17" cy="68" r="1.4" fill="#fef3c7"/><circle cx="21" cy="67" r="1.4" fill="#fef3c7"/><circle cx="25" cy="66" r="1.4" fill="#fef3c7"/><rect x="59" y="64" width="16" height="7" rx="3" fill="#b45309" stroke="#fbbf24" stroke-width="1.2" transform="rotate(14 67 67)"/><circle cx="63" cy="66" r="1.4" fill="#fef3c7"/><circle cx="67" cy="67" r="1.4" fill="#fef3c7"/><circle cx="71" cy="68" r="1.4" fill="#fef3c7"/><rect x="38" y="51" width="12" height="11" rx="4" fill="#e0b08a"/><path d="M28 31 C28 22, 60 22, 60 31 L59 43 C59 52, 51 57, 44 57 C37 57, 29 52, 29 43 Z" fill="#ebc09b"/><path d="M33 35 Q37 33 41 35" stroke="#2c2520" stroke-width="2.1" stroke-linecap="round" fill="none"/><path d="M47 35 Q51 33 55 35" stroke="#2c2520" stroke-width="2.1" stroke-linecap="round" fill="none"/><ellipse cx="37" cy="39" rx="2.1" ry="2.2" fill="#1e293b"/><ellipse cx="51" cy="39" rx="2.1" ry="2.2" fill="#1e293b"/><path d="M36 48 Q40 46 44 47.2 Q48 46 52 48 Q48 50.5 44 49.4 Q40 50.5 36 48 Z" fill="#2c2520"/><path d="M40.5 51.6 Q44 53.5 47.5 51.6" stroke="#8a5236" stroke-width="1.2" stroke-linecap="round" fill="none"/><path d="M22 25 C25 11, 63 11, 66 25 Z" fill="#35462d" stroke="#1f291a" stroke-width="1.2"/><rect x="24" y="24" width="40" height="5.5" rx="2" fill="#232e1e"/><path d="M24 29 Q44 34 64 29 Q56 32.5 44 32.5 Q32 32.5 24 29 Z" fill="#111827"/><path d="M25 27.5 Q44 29.8 63 27.5" stroke="#fbbf24" stroke-width="1.6" fill="none"/><circle cx="44" cy="19.5" r="4.2" fill="#fbbf24" stroke="#78350f" stroke-width="0.9"/><circle cx="44" cy="19.5" r="2.1" fill="#b91c1c"/></svg>`
            },
            {
                id: 'kerem',
                border: 'border-sky-400',
                bg: 'from-slate-800 via-sky-950 to-slate-950',
                nameColor: 'text-sky-300',
                rankColor: 'text-cyan-400',
                names: { tr: 'Albay Kerem Maden', en: 'Col. Kerem Maden', de: 'Oberst Kerem Maden', it: 'Col. Kerem Maden', ru: 'Полк. Керем Маден' },
                ranks: { tr: 'Ekonomi & Strateji Albayı', en: 'Economy & Strategy', de: 'Wirtschaft & Strategie', it: 'Economia & Strategia', ru: 'Экономика и стратегия' },
                svg: `<svg viewBox="0 0 88 88" width="56" height="56" xmlns="http://www.w3.org/2000/svg"><circle cx="44" cy="40" r="30" fill="#0c4a6e" opacity="0.45"/><path d="M10 88 C12 67, 25 60, 44 60 C63 60, 76 67, 78 88 Z" fill="#1e293b"/><path d="M35 60 L44 76 L53 60 Z" fill="#e2e8f0"/><path d="M41 62 L47 62 L45.5 76 L42.5 76 Z" fill="#0369a1"/><rect x="13" y="64" width="16" height="7" rx="3" fill="#0369a1" stroke="#38bdf8" stroke-width="1.2" transform="rotate(-14 21 67)"/><circle cx="17" cy="68" r="1.4" fill="#fef08a"/><circle cx="21" cy="67" r="1.4" fill="#fef08a"/><circle cx="25" cy="66" r="1.4" fill="#fef08a"/><rect x="59" y="64" width="16" height="7" rx="3" fill="#0369a1" stroke="#38bdf8" stroke-width="1.2" transform="rotate(14 67 67)"/><circle cx="63" cy="66" r="1.4" fill="#fef08a"/><circle cx="67" cy="67" r="1.4" fill="#fef08a"/><circle cx="71" cy="68" r="1.4" fill="#fef08a"/><rect x="38" y="51" width="12" height="11" rx="4" fill="#e8ba93"/><path d="M28 31 C28 22, 60 22, 60 31 L59 43 C59 52, 51 57, 44 57 C37 57, 29 52, 29 43 Z" fill="#f1c8a5"/><path d="M28 43 C29 53, 37 58, 44 58 C51 58, 59 53, 60 43 L57 44 C56 50, 50 54, 44 54 C38 54, 32 50, 31 44 Z" fill="#334155" opacity="0.72"/><rect x="31" y="36" width="11" height="7" rx="2" fill="none" stroke="#38bdf8" stroke-width="1.6"/><rect x="46" y="36" width="11" height="7" rx="2" fill="none" stroke="#38bdf8" stroke-width="1.6"/><line x1="42" y1="39.5" x2="46" y2="39.5" stroke="#38bdf8" stroke-width="1.5"/><circle cx="36.5" cy="39.5" r="1.9" fill="#0f172a"/><circle cx="51.5" cy="39.5" r="1.9" fill="#0f172a"/><path d="M40.5 51 Q44 53 47.5 51" stroke="#f8fafc" stroke-width="1.3" stroke-linecap="round" fill="none"/><path d="M22 25 C25 11, 63 11, 66 25 Z" fill="#1e3a5f" stroke="#0f172a" stroke-width="1.2"/><rect x="24" y="24" width="40" height="5.5" rx="2" fill="#0f172a"/><path d="M24 29 Q44 34 64 29 Q56 32.5 44 32.5 Q32 32.5 24 29 Z" fill="#020617"/><path d="M25 27.5 Q44 29.8 63 27.5" stroke="#38bdf8" stroke-width="1.6" fill="none"/><circle cx="44" cy="19.5" r="4" fill="#38bdf8" stroke="#0c4a6e" stroke-width="0.9"/><circle cx="44" cy="19.5" r="1.9" fill="#fef08a"/></svg>`
            },
            {
                id: 'omer',
                border: 'border-rose-400',
                bg: 'from-stone-800 via-amber-950 to-slate-950',
                nameColor: 'text-rose-300',
                rankColor: 'text-amber-400',
                names: { tr: 'Albay Ömer Çobani', en: 'Col. Ömer Çobani', de: 'Oberst Ömer Çobani', it: 'Col. Ömer Çobani', ru: 'Полк. Омер Чобани' },
                ranks: { tr: 'Harekât & İstihbarat Albayı', en: 'Ops & Intelligence', de: 'Operation & Aufklärung', it: 'Operazioni & Intelligence', ru: 'Операции и разведка' },
                svg: `<svg viewBox="0 0 88 88" width="56" height="56" xmlns="http://www.w3.org/2000/svg"><circle cx="44" cy="40" r="30" fill="#7c2d12" opacity="0.4"/><path d="M10 88 C12 67, 25 60, 44 60 C63 60, 76 67, 78 88 Z" fill="#574a35"/><path d="M35 60 L44 76 L53 60 Z" fill="#292524"/><rect x="13" y="64" width="16" height="7" rx="3" fill="#991b1b" stroke="#fb7185" stroke-width="1.2" transform="rotate(-14 21 67)"/><circle cx="17" cy="68" r="1.4" fill="#fde68a"/><circle cx="21" cy="67" r="1.4" fill="#fde68a"/><circle cx="25" cy="66" r="1.4" fill="#fde68a"/><rect x="59" y="64" width="16" height="7" rx="3" fill="#991b1b" stroke="#fb7185" stroke-width="1.2" transform="rotate(14 67 67)"/><circle cx="63" cy="66" r="1.4" fill="#fde68a"/><circle cx="67" cy="67" r="1.4" fill="#fde68a"/><circle cx="71" cy="68" r="1.4" fill="#fde68a"/><rect x="38" y="51" width="12" height="11" rx="4" fill="#d49e72"/><path d="M28 31 C28 22, 60 22, 60 31 L59 43 C59 52, 51 57, 44 57 C37 57, 29 52, 29 43 Z" fill="#dfa97e"/><path d="M32 34 L41 36" stroke="#1c1917" stroke-width="2.4" stroke-linecap="round"/><path d="M56 34 L47 36" stroke="#1c1917" stroke-width="2.4" stroke-linecap="round"/><ellipse cx="37" cy="39.5" rx="2.1" ry="2.2" fill="#0f172a"/><ellipse cx="51" cy="39.5" rx="2.1" ry="2.2" fill="#0f172a"/><path d="M38 49 Q44 47.5 50 49" stroke="#57341e" stroke-width="1.8" stroke-linecap="round" fill="none"/><path d="M22 28 C20 14, 52 10, 68 20 C67 26, 62 29, 57 29 L25 29 Z" fill="#7f1d1d" stroke="#450a0a" stroke-width="1.2"/><rect x="24" y="25" width="38" height="4.5" rx="1.5" fill="#1c1917"/><circle cx="34" cy="21" r="4" fill="#fbbf24" stroke="#78350f" stroke-width="0.9"/><circle cx="34" cy="21" r="1.9" fill="#991b1b"/></svg>`
            }
        ];

        function renderTutorialStep() {
            const lang = I18N_UI[window._gameLang] ? window._gameLang : 'tr';
            const t = I18N_UI[lang];
            const steps = TUT_STEPS[lang];
            const st = steps[_tutIdx] || steps[0];
            const badge = document.getElementById('tut-step-badge');
            const title = document.getElementById('tut-title');
            const body = document.getElementById('tut-body');
            const dots = document.getElementById('tut-dots');
            const prevBtn = document.getElementById('tut-prev-btn');
            const nextBtn = document.getElementById('tut-next-btn');
            // Konuşan Albay'ı sıra sıra değiştir (Cem -> Kerem -> Ömer -> Cem ...)
            const col = TUT_COLONELS[_tutIdx % TUT_COLONELS.length];
            const avatarBox = document.getElementById('tut-avatar-box');
            const spkEl = document.getElementById('tut-speaker');
            const rnkEl = document.getElementById('tut-rank');
            if (avatarBox) {
                avatarBox.innerHTML = col.svg;
                avatarBox.className = `tut-colonel-anim w-14 h-14 rounded-full bg-gradient-to-br ${col.bg} border-2 ${col.border} shadow-lg shrink-0 overflow-hidden flex items-end justify-center`;
            }
            if (spkEl) {
                spkEl.textContent = col.names[lang] || col.names.tr;
                spkEl.className = `text-sm font-black ${col.nameColor} truncate`;
            }
            if (rnkEl) {
                rnkEl.textContent = col.ranks[lang] || col.ranks.tr;
                rnkEl.className = `text-[10px] font-bold uppercase tracking-wider ${col.rankColor} truncate`;
            }
            if (badge) badge.textContent = `${t.step} ${_tutIdx + 1} / ${steps.length}`;
            if (title) title.textContent = st.title;
            if (body) body.textContent = st.body;
            if (dots) dots.innerHTML = steps.map((_, i) => `<span class="w-1.5 h-1.5 rounded-full transition-all ${i === _tutIdx ? 'bg-amber-400 w-3.5' : 'bg-stone-600'}"></span>`).join('');
            if (prevBtn) prevBtn.disabled = _tutIdx === 0;
            if (nextBtn) nextBtn.textContent = _tutIdx === steps.length - 1 ? t.finish : t.next;
            requestAnimationFrame(() => positionTutorialSpotlight(st));
        }
        function openTutorial() {
            _tutIdx = 0;
            const m = document.getElementById('tutorial-modal');
            if (m) m.classList.remove('hidden');
            renderTutorialStep();
            setTimeout(() => {
                const lang = I18N_UI[window._gameLang] ? window._gameLang : 'tr';
                const steps = TUT_STEPS[lang];
                positionTutorialSpotlight(steps[_tutIdx] || steps[0]);
            }, 60);
        }
        function closeTutorial() {
            const m = document.getElementById('tutorial-modal');
            if (m) m.classList.add('hidden');
            try { localStorage.setItem('warmarck_tut_seen', '1'); } catch(e) {}
        }
        function tutPrev() { if (_tutIdx > 0) { _tutIdx--; renderTutorialStep(); } }
        function tutNext() {
            const lang = I18N_UI[window._gameLang] ? window._gameLang : 'tr';
            if (_tutIdx < TUT_STEPS[lang].length - 1) { _tutIdx++; renderTutorialStep(); }
            else { closeTutorial(); }
        }

        function startGame(id) {
            stopRealTimeLoop();
            COUNTRIES = JSON.parse(JSON.stringify(INITIAL_COUNTRIES));
            state = createInitialState(id);
            state.difficulty = window._selectedDifficulty || 'normal';
            const _pl = getCountry(id);
            if (_pl) {
                if (state.difficulty === 'easy') {
                    _pl.treasury = Math.round((_pl.treasury || 200) * 1.45);
                    _pl.army = Math.round((_pl.army || 20) * 1.35);
                    COUNTRIES.forEach(c => { if (c.id !== id) c.army = Math.max(8, Math.round((c.army || 20) * 0.85)); });
                } else if (state.difficulty === 'hard') {
                    _pl.treasury = Math.round((_pl.treasury || 200) * 0.78);
                    COUNTRIES.forEach(c => { if (c.id !== id) c.army = Math.round((c.army || 20) * 1.22); });
                }
            }
            cepheBattles = {};
            cepheDmgFx = [];
            navalBattles = {};
            navalShots = [];
            navalWinners = {};
            missileUnits = [];
            lastCapturedByFront = {};
            selectedDivisionIds = [];
            occupationDirty = true;
            const _op = document.getElementById('ordular-panel'); if (_op) _op.classList.add('hidden');
            cepheStaticDirty = true;
            initRelations();
            ensureProvinces();
            ensureDivisions();
            document.getElementById('country-select-screen').classList.add('hidden');
            openTutorial();
            updateMapModeButtons();
            updateAllUI();
            renderOrdularPanel();
            renderCepheLayer(true);
            saveGame(false);
            playSound('turn');
            showToast(`${getPlayer().flag} ${getPlayer().name} ile oyuna başladınız!`, 'success');
        }

        function updateAllUI() {
            ensureProvinces();
            updateHUD();
            renderMap();
            renderSidePanel();
            renderOrdularPanel();
            renderCepheLayer(true);
            updateOrdularQueueMini();
            updateInboxBadge();
        }

        function updateHUD() {
            const p = getPlayer();
            if (!p) return;
            const lb = getLeaderboard();
            const myRank = lb.findIndex(x => x.country.id === p.id) + 1;

            document.getElementById('hud-flag').textContent = p.flag;
            document.getElementById('hud-country-name').textContent = p.name;
            document.getElementById('hud-regime').textContent = REGIMES[p.regime];
            document.getElementById('hud-date').textContent = `${state.day || 1} ${MONTHS[state.monthIdx]} ${state.year}`;
            document.getElementById('hud-turn').textContent = `Tur ${state.turn}`;
            const tEl = document.getElementById('hud-treasury');
            const tRounded = Math.round(p.treasury || 0);
            tEl.textContent = `${tRounded.toLocaleString('tr-TR')} M$`;
            tEl.className = `font-bold ${tRounded < 0 ? 'text-rose-400' : (tRounded < 60 ? 'text-amber-300' : 'text-emerald-400')}`;
            document.getElementById('hud-army').textContent = `${p.army}K`;
            const budNow = calculateBudget(p);
            const ndEl = document.getElementById('hud-net-delta');
            if (ndEl) {
                ndEl.textContent = `(${budNow.net >= 0 ? '+' : ''}${budNow.net})`;
                ndEl.className = `text-[9px] font-bold ${budNow.net >= 0 ? 'text-emerald-300' : 'text-rose-300'}`;
            }
            const pctEl = document.getElementById('hud-power-pct');
            if (pctEl) {
                const totalProvs = Object.values(state.provinces || {}).reduce((s, a) => s + a.length, 0) || 1;
                const ownProvs = getOwnedProvinces(p.id).length;
                pctEl.textContent = `%${((ownProvs / totalProvs) * 100).toFixed(1)}`;
            }
            const stEl = document.getElementById('hud-stability');
            if (stEl) {
                stEl.textContent = `%${Math.round(p.stability)}`;
                stEl.className = `font-bold ${p.stability >= 75 ? 'text-emerald-400' : (p.stability >= 45 ? 'text-amber-300' : 'text-rose-400')}`;
            }
            const dSign = state.oilDelta > 0 ? '▲' : (state.oilDelta < 0 ? '▼' : '•');
            document.getElementById('hud-oil').textContent = `${p.oil} • $${state.oilPrice || 82}`;
            const oilSub = document.getElementById('hud-oil-sub');
            if (oilSub) { oilSub.textContent = `${dSign} Petrol/Varil`; oilSub.className = `text-[10px] ${state.oilDelta > 0 ? 'text-amber-300' : (state.oilDelta < 0 ? 'text-emerald-400' : 'text-slate-400')}`; }
            document.getElementById('hud-tech-count').textContent = `${state.researchedTechs.length}/${TECH_NODES.length}`;
            updateResearchHudPill();
            if (factoriesDirty) renderFactoriesLayer();
            if (typeof syncNavalAndUavUnits === 'function') syncNavalAndUavUnits();
            document.getElementById('hud-rank').textContent = `#${myRank}`;
            document.getElementById('hud-war-badge').classList.toggle('hidden', !Object.keys(state.wars).some(k => pairHas(k, state.playerId)));
            document.getElementById('hud-debt-badge').classList.toggle('hidden', p.treasury >= 0);
            document.getElementById('hud-ci-badge').classList.toggle('hidden', !(state.counterIntelTurns > 0));
        }

        // İç Bölge / Eyalet Çizgileri (Türkiye = 15 bölge, büyük ülkeler = alana göre 4..16 bölge)
        // Doğrudan SVG <clipPath> ile ülkenin gerçek sınırlarının içinde çizilir, denize ASLA taşmaz!
        let _provLinesBuilt = false;
        window._showProvinceBorders = true;
        function renderProvinceRegionLines() {
            const layer = document.getElementById('province-borders-layer');
            const defs = document.getElementById('prov-clip-defs');
            if (!layer || !defs) return;
            if (!window._showProvinceBorders) { layer.style.display = 'none'; return; }
            layer.style.display = '';
            if (_provLinesBuilt) return;
            _provLinesBuilt = true;

            const cPaths = document.querySelectorAll('#countries-layer path.country-path');
            let defsHtml = '';
            let linesHtml = '';
            COUNTRIES.forEach((c, idx) => {
                if (!c || !c.path) return;
                const area = c.area || 0;
                const isTur = c.id === 'tur';
                if (!isTur && area < 140) return;

                // Hedef bölge sayısı: Türkiye için tam 15 bölge (5x3 organik ızgara!)
                let cols, rows;
                if (isTur) { cols = 5; rows = 3; }
                else if (area >= 2800) { cols = 4; rows = 4; }
                else if (area >= 1200) { cols = 4; rows = 3; }
                else if (area >= 480) { cols = 3; rows = 3; }
                else if (area >= 260) { cols = 3; rows = 2; }
                else { cols = 2; rows = 2; }

                const pEl = cPaths[idx];
                if (!pEl || !pEl.getBBox) return;
                let bb;
                try { bb = pEl.getBBox(); } catch(e) { return; }
                if (!bb || bb.width < 12 || bb.height < 8) return;

                const clipId = 'prclip-' + c.id.replace(/[^a-zA-Z0-9_-]/g, '');
                defsHtml += `<clipPath id="${clipId}"><path d="${c.path}"/></clipPath>`;

                // Gerçekçi girintili-çıkıntılı (mikro kırıklı, sağ-sol-çapraz) il/eyalet sınırları!
                let segs = '';
                const seed = c.id.charCodeAt(0) * 1.9 + (c.id.charCodeAt(1) || 0) * 1.3 + (c.id.charCodeAt(2) || 0) * 0.7;
                const _noise = (a, b) => Math.sin(a * 12.9898 + b * 78.233) * 43758.5453 % 1;
                const cellW = bb.width / cols;
                const cellH = bb.height / rows;
                const _jaggedPath = (x1, y1, x2, y2, nx, ny, amp, steps, idSeed) => {
                    let d = '';
                    let drift = 0;
                    for (let s = 0; s <= steps; s++) {
                        const t = s / steps;
                        const env = Math.sin(t * Math.PI);
                        const micro = ((Math.sin(idSeed * 3.1 + s * 2.4) * 0.65) + (Math.cos(idSeed * 1.7 + s * 4.9) * 0.45));
                        drift = drift * 0.45 + micro * amp * (0.45 + 0.55 * env);
                        const px = x1 + (x2 - x1) * t + nx * drift;
                        const py = y1 + (y2 - y1) * t + ny * drift;
                        d += (s === 0 ? 'M' : 'L') + px.toFixed(1) + ',' + py.toFixed(1);
                    }
                    return d;
                };
                for (let ci = 1; ci < cols; ci++) {
                    const fx = bb.x + cellW * ci;
                    const diag = (Math.sin(seed + ci * 2.7)) * cellW * 0.24;
                    const steps = Math.max(8, Math.round(bb.height / 2.2));
                    segs += `<path d="${_jaggedPath(fx + diag, bb.y - 2, fx - diag * 0.8, bb.y + bb.height + 2, 1, 0, Math.min(cellW * 0.28, 3.6), steps, seed + ci * 7.3)}" />`;
                }
                for (let ri = 1; ri < rows; ri++) {
                    const fy = bb.y + cellH * ri;
                    const diag = (Math.cos(seed + ri * 3.1)) * cellH * 0.24;
                    const steps = Math.max(8, Math.round(bb.width / 2.2));
                    segs += `<path d="${_jaggedPath(bb.x - 2, fy - diag, bb.x + bb.width + 2, fy + diag * 0.85, 0, 1, Math.min(cellH * 0.28, 3.2), steps, seed + ri * 11.7)}" />`;
                }
                const sw = isTur ? '0.28' : '0.20';
                const op = isTur ? '0.78' : '0.50';
                linesHtml += `<g clip-path="url(#${clipId})" fill="none" stroke="#09111f" stroke-width="${sw}" stroke-linejoin="round" stroke-linecap="round" opacity="${op}">${segs}</g>`;
            });
            defs.innerHTML = defsHtml;
            layer.innerHTML = linesHtml;
        }
        window.toggleProvinceBorders = function() {
            window._showProvinceBorders = !window._showProvinceBorders;
            renderProvinceRegionLines();
            if (typeof showToast === 'function') showToast(window._showProvinceBorders ? '🗺 İç bölge/eyalet çizgileri açıldı.' : '🗺 İç bölge/eyalet çizgileri gizlendi.', 'info');
        };

        function renderMap() { _landPathsCache = null;
            if (occupationDirty) renderOccupationLayer();
            const cLayer = document.getElementById('countries-layer');
            const wLayer = document.getElementById('war-lines-layer');
            const mLayer = document.getElementById('markers-layer');
            const lLayer = document.getElementById('labels-layer');

            cLayer.innerHTML = COUNTRIES.map(c => {
                const ownerId = state.annexed && state.annexed[c.id];
                const effId = ownerId || c.id;
                const isSel = effId === state.selectedId;
                const isP = effId === state.playerId;
                const fill = getCountryFill(c);
                const borderStyle = ownerId
                    ? `style="stroke:${fill};stroke-width:0.18;stroke-opacity:0.95;"`
                    : 'style="stroke-width:0.28;stroke:#09111f;stroke-opacity:0.85;"';
                return `<path d="${c.path}" fill="${fill}" fill-opacity="${isP ? '0.95' : '0.86'}" ${borderStyle} class="country-path ${isSel ? 'country-selected' : ''} ${isP ? 'country-player' : ''}" onclick="selectCountry('${c.id}')"><title>${c.flag} ${ownerId ? (getCountry(ownerId)?.name || c.name) : c.name}</title></path>`;
            }).join('');

            let wHTML = '';
            Object.keys(state.alliances).forEach(k => {
                if (!pairHas(k, state.playerId) && state.mapMode !== 'relations') return;
                const [id1, id2] = k.split('_');
                const a = getCountry(id1), b = getCountry(id2);
                if (a && b) wHTML += `<line x1="${a.cx}" y1="${a.cy}" x2="${b.cx}" y2="${b.cy}" class="ally-line" />`;
            });
            Object.keys(state.wars).forEach(k => {
                // Savaşta kırmızı daire içinde iki kılıç simgesi tamamen kaldırıldı.
                // Diğer ülkelerin savaşları haritada gösterilmez (yalnızca tur sonu gazetesinde).
                if (!pairHas(k, state.playerId)) return;
            });
            wLayer.innerHTML = wHTML;

            renderProvinceRegionLines();
            lLayer.innerHTML = COUNTRIES.map(c => {
                const ownerId = state.annexed && state.annexed[c.id];
                const area = c.area || 0;
                const isVisible = area >= 40 || c.id === state.playerId || c.id === state.selectedId;
                if (!isVisible) return '';
                if (ownerId) {
                    const owner = getCountry(ownerId);
                    if (!owner) return '';
                    const fs = Math.max(1.6, Math.min(7.2, Math.sqrt(Math.max(10, area)) * 0.068)).toFixed(2);
                    return `<text x="${c.lx}" y="${c.ly}" class="country-label" font-size="${fs}" style="fill:#f8fafc;opacity:0.72;stroke-width:0.45px;">${owner.name}</text>`;
                }
                const fs = Math.max(1.9, Math.min(9.5, Math.sqrt(Math.max(10, area)) * 0.088)).toFixed(2);
                return `<text x="${c.lx}" y="${c.ly}" class="country-label" font-size="${fs}" style="fill:#f8fafc;stroke:#020617;stroke-width:0.45px;paint-order:stroke fill;font-weight:800;">${c.name}</text>`;
            }).join('');

            let mHTML = '';
            COUNTRIES.forEach(c => {
                const ownerId = state.annexed && state.annexed[c.id];
                const effName = ownerId ? (getCountry(ownerId)?.name || c.name) : c.name;
                if (c.px && c.py) {
                    mHTML += `<g><circle cx="${c.px}" cy="${c.py}" r="4.0" fill="#22d3ee" stroke="#083344" stroke-width="1.3"><title>⚓ ${effName} Stratejik Limanı</title></circle></g>`;
                }
                if (c.sx && c.sy) {
                    mHTML += `<g><circle cx="${c.sx}" cy="${c.sy}" r="5.0" fill="#fbbf24" stroke="#451a03" stroke-width="1.5"><title>⭐ ${c.stName || effName + ' Boğazı'}</title></circle></g>`;
                }
                if (!ownerId && c.cx && c.cy) {
                    mHTML += `
                        <g>
                            <circle cx="${c.cx}" cy="${c.cy}" r="${Math.max(2.6, Math.min(5.2, (c.lSize || 10) * 0.34))}" fill="#fbbf24" stroke="#78350f" stroke-width="1.0"/>
                            <text x="${c.cx}" y="${c.cy + Math.max(1.4, Math.min(2.6, (c.lSize || 10) * 0.16))}" text-anchor="middle" font-size="${Math.max(3.6, Math.min(7.0, (c.lSize || 10) * 0.45))}" fill="#1c1917" font-weight="900">★</text>
                            <title>${c.capital} — Başkent</title>
                        </g>`;
                }
            });
            mLayer.innerHTML = mHTML;

            const abLayer = document.getElementById('army-badges-layer');
            if (abLayer) {
                abLayer.innerHTML = state.showArmyBadges ? COUNTRIES.filter(c => !(state.annexed && state.annexed[c.id])).map(c => {
                    const bx = c.cx, by = c.cy - Math.max(7, (c.lSize || 10) * 0.95);
                    return `<g style="pointer-events:none;">
                        <rect x="${bx - 16}" y="${by - 6.5}" width="32" height="12" rx="4" fill="rgba(15,23,42,0.88)" stroke="#f43f5e" stroke-width="0.9"/>
                        <text x="${bx}" y="${by + 2.4}" text-anchor="middle" font-size="7.2" font-weight="800" fill="#fda4af">${c.army}K</text>
                    </g>`;
                }).join('') : '';
            }
            renderMapLegend();
        }

        function selectCountry(id) {
            if (hasDragged) { hasDragged = false; return; }
            if (state.annexed && state.annexed[id]) {
                const owner = getCountry(state.annexed[id]);
                showToast(`🏴 ${getCountry(id).name}, ${owner ? owner.name : 'başka ülke'} tarafından ilhak edildi.`, 'info');
                id = state.annexed[id];
            }

            // Seçili tümenler varsa ve tıklanan ülke savaşta olunan düşmansa -> SINIRDAN taarruza sür!
            if (selectedDivisionIds.length > 0 && id !== state.playerId && state.wars[pairKey(state.playerId, id)]) {
                commandDivisionsToCountry(id);
            }

            state.selectedId = id;
            openSidePanel();
            playSound('click');
            renderMap();
            renderSidePanel();
            renderOrdularPanel();
            renderCepheLayer(true);
            updateOrdularQueueMini();
            updateInboxBadge();
        }

        function renderSidePanel() {
            const c = getCountry(state.selectedId), p = getPlayer();
            if (!c || !p) return;
            const isSelf = c.id === p.id, k = pairKey(p.id, c.id);
            const rel = state.relations[k] || 0;
            const war = state.wars[k];
            const atWar = !!war;
            const pProg = atWar ? Math.round(getPlayerWarProgress(war, p.id)) : 0;
            const myWarAlly = atWar ? getWarAllyBonus(p.id, c.id) : null;
            const isAlly = !!state.alliances[k], hasTrade = !!state.tradeDeals[k], hasEmb = !!state.embargoes[k];
            const isVassal = state.vassals[c.id] === p.id;
            const otherLord = state.vassals[c.id] && state.vassals[c.id] !== p.id ? getCountry(state.vassals[c.id]) : null;
            const sameReligion = c.religion === p.religion;
            const usedImprove = !!state.diploCooldowns[`improve_${c.id}`];
            const usedInsult = !!state.diploCooldowns[`insult_${c.id}`];
            const usedVassal = !!state.diploCooldowns[`vassal_${c.id}`];
            const usedIntel = !!state.intelCooldowns[`intel_${c.id}`];

            document.getElementById('side-panel-content').innerHTML = `
                <div class="flex items-center gap-3 pb-3 border-b border-slate-800">
                    <div class="w-12 h-12 rounded-xl bg-slate-800 border border-slate-700 flex items-center justify-center text-3xl">${c.flag}</div>
                    <div class="min-w-0 flex-1">
                        <h3 class="text-lg font-extrabold text-white truncate">${c.name}
                            ${isVassal ? '<span class="text-[10px] bg-amber-500/20 text-amber-400 px-1.5 py-0.5 rounded ml-1">Vasalınız</span>' : ''}
                            ${otherLord ? `<span class="text-[10px] bg-purple-500/20 text-purple-300 px-1.5 py-0.5 rounded ml-1">${otherLord.name} Vasalı</span>` : ''}
                            ${isAlly ? '<span class="text-[10px] bg-sky-500/20 text-sky-400 px-1.5 py-0.5 rounded ml-1">Müttefik</span>' : ''}
                        </h3>
                        <p class="text-xs text-slate-400">${REGIMES[c.regime]} ${c.strait ? '• Boğaz Hakimi' : ''}</p>
                        <div class="mt-1 flex flex-wrap gap-1"><span class="text-[10px] px-1.5 py-0.5 rounded font-bold text-white" style="background:${BLOC_COLORS[getCountryBloc(c.id)]}">${BLOC_LABELS[getCountryBloc(c.id)]}</span>${getAnnexedCount(c.id) > 0 ? `<span class="text-[10px] px-1.5 py-0.5 rounded bg-rose-500/20 text-rose-300 font-semibold">${getAnnexedCount(c.id)} ilhak</span>` : ''}</div>
                    </div>
                </div>

                <button onclick="openProvincesModal('${c.id}')" class="w-full py-2 px-3 rounded-xl bg-emerald-950/60 hover:bg-emerald-900/70 border border-emerald-700/50 text-emerald-200 text-xs font-bold flex items-center justify-between cursor-pointer transition-all">
                    <span>🏙️ Eyaletler (${getProvinceStats(c.id).count})</span>
                    <span class="text-[10px] text-emerald-400">Sadakat %${getProvinceStats(c.id).avgLoyalty} • +${getProvinceStats(c.id).bonusInc} M$ →</span>
                </button>
                <div class="grid grid-cols-2 gap-2 text-center text-xs">
                    <div class="bg-slate-800/70 p-2 rounded-xl border border-slate-700/70">
                        <div class="text-[10px] text-slate-400">Başkent</div>
                        <div class="font-bold text-amber-300">★ ${c.capital}</div>
                    </div>
                    <div class="bg-slate-800/70 p-2 rounded-xl border border-slate-700/70">
                        <div class="text-[10px] text-slate-400">Nüfus</div>
                        <div class="font-bold text-slate-100">${c.population} M</div>
                    </div>
                    <div class="bg-slate-800/70 p-2 rounded-xl border border-slate-700/70 col-span-2">
                        <div class="text-[10px] text-slate-400">Baskın Din</div>
                        <div class="font-bold ${sameReligion ? 'text-emerald-400' : 'text-slate-200'}">${RELIGION_LABELS[c.religion]} ${sameReligion && !isSelf ? '• Ortak din (+6)' : ''}</div>
                    </div>
                </div>

                <div class="grid grid-cols-3 gap-2 text-center">
                    <div class="bg-slate-800/70 p-2 rounded-xl border border-slate-700/70"><div class="text-[10px] text-slate-400">Hazine</div><div class="text-xs font-bold ${c.treasury < 0 ? 'text-rose-400' : 'text-emerald-400'}">${c.treasury} M$</div></div>
                    <div class="bg-slate-800/70 p-2 rounded-xl border border-slate-700/70"><div class="text-[10px] text-slate-400">Ordu</div><div class="text-xs font-bold text-rose-400">${c.army}K</div></div>
                    <div class="bg-slate-800/70 p-2 rounded-xl border border-slate-700/70"><div class="text-[10px] text-slate-400">İstikrar</div><div class="text-xs font-bold text-sky-400">%${c.stability}</div></div>
                </div>
                ${isSelf ? `
                    <div class="space-y-2">
                        <h4 class="text-xs font-bold text-slate-400 uppercase tracking-wider">İç Politika ve Ordu</h4>
                        <button onclick="openBudgetModal()" class="w-full py-2.5 px-3 rounded-xl bg-emerald-600/20 hover:bg-emerald-600/35 border border-emerald-500/40 text-emerald-300 text-xs font-bold flex justify-between cursor-pointer"><span>💰 Detaylı Bütçe Raporu</span><span>Aç ▸</span></button>
                        <button onclick="doMilitaryExercise()" class="w-full py-2.5 px-3 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-xs font-semibold flex justify-between cursor-pointer"><span>🪖 Askeri Tatbikat Düzenle</span><span class="text-amber-400">-60 M$</span></button>
                        <button onclick="recruitArmy()" class="w-full py-2.5 px-3 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-xs font-semibold flex justify-between cursor-pointer"><span>➕ Yeni Tugay Kur (+15K)</span><span class="text-amber-400">-120 M$</span></button>
                        <button onclick="investInfra()" class="w-full py-2.5 px-3 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-xs font-semibold flex justify-between cursor-pointer"><span>🏗️ Altyapı & Liman Yatırımı</span><span class="text-amber-400">-150 M$</span></button>
                        <button onclick="intelCounter()" class="w-full py-2.5 px-3 rounded-xl bg-cyan-600/20 hover:bg-cyan-600/35 border border-cyan-500/40 text-cyan-300 text-xs font-semibold flex justify-between cursor-pointer"><span>🕵️ Karşı İstihbarat (3 tur)</span><span>${state.counterIntelTurns > 0 ? `${state.counterIntelTurns} tur aktif` : '-45 M$'}</span></button>
                        <button onclick="openBudgetModal()" class="w-full py-2.5 px-3 rounded-xl bg-amber-600/20 hover:bg-amber-600/35 border border-amber-500/40 text-amber-200 text-xs font-bold flex justify-between cursor-pointer"><span>📊 Vergi, Memnuniyet & Boğaz</span><span>%${state.taxRate ?? 15} • 😊${Math.round(state.approval ?? 78)}</span></button>
                        <button onclick="openTechModal()" class="w-full py-2.5 px-3 rounded-xl bg-indigo-600/20 hover:bg-indigo-600/35 border border-indigo-500/40 text-indigo-300 text-xs font-bold flex justify-between cursor-pointer"><span>🔬 Teknoloji Ağacı</span><span>${state.researchedTechs.length}/${TECH_NODES.length}</span></button>
                        ${getCountryBloc(p.id) !== 'none' ? `<button onclick="leaveBloc()" class="w-full py-2 px-3 rounded-xl bg-slate-800 hover:bg-rose-950/60 border border-slate-700 text-rose-300 text-xs font-semibold flex justify-between cursor-pointer"><span>🏛️ ${BLOC_LABELS[getCountryBloc(p.id)]} Ayrıl</span><span>-8 İst.</span></button>` : `<button onclick="joinBloc('nato')" class="w-full py-2 px-3 rounded-xl bg-sky-900/40 hover:bg-sky-800/50 border border-sky-500/40 text-sky-300 text-xs font-semibold flex justify-between cursor-pointer"><span>🏛️ NATO'ya Katıl</span><span>-100 M$</span></button>`}
                    </div>
                ` : `
                    <div class="space-y-2">
                        <div class="flex justify-between bg-slate-800/60 px-3 py-2 rounded-xl border border-slate-700/70 text-xs">
                            <span class="text-slate-300">İlişki Skoru</span>
                            <span class="font-bold ${rel >= 0 ? 'text-emerald-400' : 'text-rose-400'}">${rel >= 0 ? '+' : ''}${rel}</span>
                        </div>
                        ${atWar ? `
                            <div class="p-3 rounded-xl bg-rose-950/60 border border-rose-500/60 text-xs text-rose-200 space-y-1.5">
                                <div class="font-bold flex justify-between"><span>⚔️ Savaş Devam Ediyor!</span><span>%${pProg}</span></div>
                                <div class="w-full h-2 rounded-full bg-slate-900 overflow-hidden">
                                    <div class="h-full ${pProg >= 50 ? 'bg-emerald-500' : 'bg-rose-500'} transition-all" style="width:${pProg}%"></div>
                                </div>
                                <div class="text-[10px] text-rose-300/80">${war.attacker === p.id ? 'Saldırı tarafındasınız' : 'Savunma tarafındasınız (Hava Savunma aktif)'}</div>
                                ${myWarAlly && myWarAlly.count > 0 ? `<div class="text-[10px] text-sky-300 font-semibold">🛡️ Müttefik desteği: +%${Math.round(myWarAlly.mult * 100)} (${myWarAlly.names.join(', ')})</div>` : ''}
                            </div>
                            <div>
                                <button onclick="commandAllToWar('${c.id}')" class="w-full py-2 px-2 rounded-xl bg-amber-600/90 hover:bg-amber-500 text-stone-950 text-[11px] font-extrabold cursor-pointer">🏹 Sınırdan Sür</button>
                            </div>
                            ${getEligibleAlliesForWar(c.id).length > 0 ? `<button onclick="callAllyToWar('${c.id}')" class="w-full py-2 rounded-xl bg-sky-600/90 hover:bg-sky-500 text-white text-xs font-extrabold cursor-pointer flex items-center justify-center gap-1.5">🤝 Müttefik Çağır (${getEligibleAlliesForWar(c.id).length})</button>` : ''}
                            <button onclick="openPeaceModal('${c.id}')" class="w-full py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold cursor-pointer">🕊️ Barış Masasına Otur</button>
                        ` : `
                            <h4 class="text-xs font-bold text-slate-400 uppercase tracking-wider pt-1">Diplomatik Eylemler</h4>
                            <button onclick="diploAlliance('${c.id}')" class="w-full py-2 px-3 rounded-xl bg-sky-600/20 hover:bg-sky-600/35 border border-sky-500/40 text-sky-300 text-xs font-semibold flex justify-between cursor-pointer"><span>🛡️ ${isAlly ? 'İttifakı Sonlandır' : 'İttifak Teklifi'}</span><span>${isAlly ? 'Aktif' : '+25'}</span></button>
                            <button onclick="diploTrade('${c.id}')" class="w-full py-2 px-3 rounded-xl bg-emerald-600/20 hover:bg-emerald-600/35 border border-emerald-500/40 text-emerald-300 text-xs font-semibold flex justify-between cursor-pointer"><span>📦 ${hasTrade ? 'Ticaret Anlaşmasını Bitir' : 'Ticaret Anlaşması'}</span><span>${hasTrade ? '+20M$' : '0+'}</span></button>
                            <button onclick="diploImprove('${c.id}')" ${usedImprove ? 'disabled' : ''} class="w-full py-2 px-3 rounded-xl border text-xs font-semibold flex justify-between ${usedImprove ? 'bg-slate-900/50 border-slate-800 text-slate-500 cursor-not-allowed' : 'bg-slate-800 hover:bg-slate-700 border-slate-700 cursor-pointer'}"><span>🤝 İlişkileri Geliştir</span><span class="${usedImprove ? 'text-slate-500' : 'text-emerald-400'}">${usedImprove ? 'Yapıldı' : '-30 M$ • +15'}</span></button>
                            <button onclick="diploInsult('${c.id}')" ${usedInsult ? 'disabled' : ''} class="w-full py-2 px-3 rounded-xl border text-xs font-semibold flex justify-between ${usedInsult ? 'bg-slate-900/50 border-slate-800 text-slate-500 cursor-not-allowed' : 'bg-slate-800 hover:bg-slate-700 border-slate-700 cursor-pointer'}"><span>🗯️ Hakaret Et</span><span class="${usedInsult ? 'text-slate-500' : 'text-rose-400'}">${usedInsult ? 'Yapıldı' : '-25'}</span></button>
                            <button onclick="diploEmbargo('${c.id}')" class="w-full py-2 px-3 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-xs font-semibold flex justify-between cursor-pointer"><span>🚫 ${hasEmb ? 'Ambargoyu Kaldır' : 'Ambargo Uygula'}</span><span class="text-amber-400">${hasEmb ? 'Aktif' : 'Ticaret'}</span></button>
                            ${!isVassal && !otherLord ? `<button onclick="diploVassal('${c.id}')" ${usedVassal ? 'disabled' : ''} class="w-full py-2 px-3 rounded-xl border text-xs font-semibold flex justify-between ${usedVassal ? 'bg-slate-900/50 border-slate-800 text-slate-500 cursor-not-allowed' : 'bg-amber-600/20 hover:bg-amber-600/35 border-amber-500/40 text-amber-300 cursor-pointer'}"><span>👑 Vasallık Teklifi</span><span>${usedVassal ? 'Bekle' : '+40 ilişki'}</span></button>` : ''}
                            <div class="pt-2 border-t border-slate-800 space-y-1.5">
                                <h4 class="text-[11px] font-bold text-amber-400/90 uppercase tracking-wider">⚡ Ültimatom Gönder</h4>
                                <div class="grid grid-cols-3 gap-1">
                                    <button onclick="sendUltimatum('${c.id}', 'tribute')" class="py-1.5 px-1 rounded-lg bg-amber-900/50 hover:bg-amber-700/70 border border-amber-500/40 text-amber-200 text-[10px] font-bold cursor-pointer leading-tight">💰 Haraç<br>İste</button>
                                    <button onclick="sendUltimatum('${c.id}', 'land')" class="py-1.5 px-1 rounded-lg bg-orange-900/50 hover:bg-orange-700/70 border border-orange-500/40 text-orange-200 text-[10px] font-bold cursor-pointer leading-tight">🗺 Toprak<br>Talep Et</button>
                                    <button onclick="sendUltimatum('${c.id}', 'vassal')" class="py-1.5 px-1 rounded-lg bg-purple-900/50 hover:bg-purple-700/70 border border-purple-500/40 text-purple-200 text-[10px] font-bold cursor-pointer leading-tight">👑 Vasal<br>Ol</button>
                                </div>
                            </div>
                            <button onclick="declareWar('${c.id}')" class="w-full py-2.5 rounded-xl bg-rose-700 hover:bg-rose-600 text-white text-xs font-bold cursor-pointer mt-1">⚔️ Savaş İlan Et</button>
                        `}

                        <h4 class="text-xs font-bold text-cyan-400/90 uppercase tracking-wider pt-2 border-t border-slate-800">🕵️ İstihbarat & Örtülü Operasyon</h4>
                        <button onclick="runIntelOp('${c.id}', 'destabilize')" ${usedIntel ? 'disabled' : ''} class="w-full py-2 px-3 rounded-xl border text-xs font-semibold flex justify-between ${usedIntel ? 'bg-slate-900/50 border-slate-800 text-slate-500 cursor-not-allowed' : 'bg-slate-800 hover:bg-cyan-950/60 border-cyan-500/30 text-cyan-200 cursor-pointer'}"><span>🔥 İstikrar Bozma (-8)</span><span class="text-amber-400">-50 M$</span></button>
                        <button onclick="runIntelOp('${c.id}', 'sabotage')" ${usedIntel ? 'disabled' : ''} class="w-full py-2 px-3 rounded-xl border text-xs font-semibold flex justify-between ${usedIntel ? 'bg-slate-900/50 border-slate-800 text-slate-500 cursor-not-allowed' : 'bg-slate-800 hover:bg-cyan-950/60 border-cyan-500/30 text-cyan-200 cursor-pointer'}"><span>💣 Altyapı / Ordu Sabotajı</span><span class="text-amber-400">-75 M$</span></button>
                        <button onclick="runIntelOp('${c.id}', 'espionage')" ${usedIntel ? 'disabled' : ''} class="w-full py-2 px-3 rounded-xl border text-xs font-semibold flex justify-between ${usedIntel ? 'bg-slate-900/50 border-slate-800 text-slate-500 cursor-not-allowed' : 'bg-slate-800 hover:bg-cyan-950/60 border-cyan-500/30 text-cyan-200 cursor-pointer'}"><span>📁 Ticaret Casusluğu</span><span class="text-emerald-400">-40 M$</span></button>
                    </div>
                `}
            `;
        }

        // ============================================================
        // İSTİHBARAT EYLEMLERİ
        // ============================================================
        
        // ============================================================
        // ÜLTİMATOM & SINIR GERİLİMİ SİSTEMİ
        // ============================================================
        function sendUltimatum(targetId, kind) {
            const p = getPlayer();
            const t = getCountry(targetId);
            if (!p || !t || t.id === p.id) return;
            const wk = pairKey(p.id, t.id);
            if (state.wars[wk]) return showToast('Zaten bu ülkeyle savaştasınız!', 'warn');
            state.diploCooldowns = state.diploCooldowns || {};
            const cdKey = `ult_${t.id}`;
            if (state.diploCooldowns[cdKey]) return showToast('Bu ülkeye bu tur zaten ültimatom gönderdiniz!', 'warn');
            if (kind === 'land' && !hasLandBorder(p.id, t.id)) {
                return showToast('Toprak talebi için ortak kara sınırı gerekir!', 'warn');
            }
            state.diploCooldowns[cdKey] = true;
            playSound('ultimatum');

            const ratio = Math.max(0.2, (p.army || 10) / Math.max(5, t.army || 10));
            const rel = state.relations[wk] || 0;
            const diffMod = state.difficulty === 'easy' ? 0.18 : (state.difficulty === 'hard' ? -0.15 : 0);
            let chance = 0.25;
            if (kind === 'tribute') chance = Math.min(0.92, Math.max(0.12, (ratio - 0.7) * 0.42 + diffMod + (rel > 0 ? 0.08 : 0)));
            else if (kind === 'land') chance = Math.min(0.85, Math.max(0.08, (ratio - 1.1) * 0.36 + diffMod));
            else if (kind === 'vassal') chance = Math.min(0.78, Math.max(0.05, (ratio - 1.6) * 0.28 + diffMod));

            state.relations[wk] = Math.max(-100, rel - (kind === 'tribute' ? 18 : 28));
            const accepted = Math.random() < chance;
            if (accepted) {
                playSound('peace_seal');
                if (kind === 'tribute') {
                    const amount = Math.max(60, Math.round((t.treasury || 180) * 0.32));
                    p.treasury += amount;
                    t.treasury = Math.max(20, (t.treasury || 180) - amount);
                    showToast(`💰 ${t.flag} ${t.name} ültimatomu kabul etti! +${amount} M$ haraç alındı.`, 'success');
                    addInboxMessage(t.flag, `${t.name} Haraç Ödedi`, `Askeri baskınız karşısında geri adım atan ${t.name}, hazinesinden ${amount} M$ ödemeyi kabul etti.`);
                } else if (kind === 'land') {
                    const bonus = 140;
                    p.treasury += bonus;
                    p.stability = Math.min(100, p.stability + 3);
                    t.army = Math.max(6, Math.round((t.army || 20) * 0.85));
                    p.areaBonus = (p.areaBonus || 0) + 18;
                    showToast(`🗺 ${t.flag} ${t.name} sınır bölgesini savaşmadan devretti! (+${bonus} M$)`, 'success');
                    addInboxMessage(t.flag, `${t.name} Toprak Devretti`, `Ültimatomunuz kabul edildi; sınır hattındaki stratejik bölge ${p.name} yönetimine geçti.`);
                } else if (kind === 'vassal') {
                    state.vassals = state.vassals || {};
                    state.vassals[t.id] = p.id;
                    showToast(`👑 ${t.flag} ${t.name} baskınız altında vasalınız olmayı kabul etti!`, 'success');
                    addInboxMessage(t.flag, `${t.name} Vasal Oldu`, `${t.name} yönetimi savaşmadan ${p.name} himayesine girmeyi kabul etti.`);
                }
            } else {
                playSound('war_siren');
                showToast(`🚨 ${t.flag} ${t.name} ültimatomu reddetti! (İlişki sert düştü)`, 'error');
                addInboxMessage(t.flag, `${t.name} Ültimatomu Reddetti`, `${t.name}, gönderdiğiniz diplomatik ültimatomu kabul etmedi ve ordusunu teyakkuza geçirdi.`);
            }
            updateAllUI();
            saveGame(false);
        }

        function intelCounter() {
            const p = getPlayer();
            if (p.treasury < 45) return showToast('Karşı istihbarat için 45 M$ gerekli!', 'error');
            p.treasury -= 45;
            state.counterIntelTurns = 3;
            p.stability = Math.min(100, p.stability + 2);
            playSound('intel');
            showToast('🕵️ Karşı istihbarat 3 tur boyunca aktif (+2 istikrar).', 'success');
            updateAllUI(); saveGame(false);
        }

        function runIntelOp(targetId, type) {
            const p = getPlayer(), t = getCountry(targetId), k = pairKey(p.id, targetId);
            const cdKey = `intel_${targetId}`;
            if (state.intelCooldowns[cdKey]) return showToast('Bu tur bu ülkede zaten operasyon yapıldı.', 'warn');

            const costs = { destabilize: 50, sabotage: 75, espionage: 40 };
            const cost = costs[type];
            if (p.treasury < cost) return showToast(`Bu operasyon için ${cost} M$ gerekli!`, 'error');

            p.treasury -= cost;
            state.intelCooldowns[cdKey] = true;
            const successChance = 0.62 + (state.counterIntelTurns > 0 ? 0.1 : 0);
            const success = Math.random() < successChance;
            const caught = Math.random() < (success ? 0.25 : 0.65);

            playSound('intel');

            if (success) {
                if (type === 'destabilize') {
                    t.stability = Math.max(10, t.stability - 8);
                    showToast(`🕵️ Başarılı! ${t.name} istikrarı -8 düştü.`, 'success');
                } else if (type === 'sabotage') {
                    t.army = Math.max(10, t.army - 12);
                    t.treasury = Math.max(0, t.treasury - 60);
                    showToast(`💣 Sabotaj başarılı! ${t.name} -12K ordu, -60 M$ kaybetti.`, 'success');
                } else if (type === 'espionage') {
                    p.treasury += 105;
                    showToast(`📁 Ticaret casusluğu başarılı! Net +65 M$ elde edildi.`, 'success');
                }
            } else {
                showToast(`❌ ${t.name} üzerindeki istihbarat operasyonu başarısız oldu.`, 'error');
            }

            if (caught) {
                state.relations[k] = Math.max(-100, (state.relations[k] || 0) - 20);
                showToast(`⚠️ Operasyon ifşa oldu! ${t.name} ile ilişki -20.`, 'warn');
            }

            updateAllUI(); saveGame(false);
        }

        // ============================================================
        // LİDERLİK TABLOSU & ZAFER KONTROLÜ
        // ============================================================
        function openLeaderboardModal() {
            playSound('click');
            const p = getPlayer();
            const lb = getLeaderboard();
            const myRank = lb.findIndex(x => x.country.id === p.id) + 1;
            const myVassals = getVassalCount(p.id) + getAnnexedCount(p.id);
            const myTech = state.researchedTechs.length;

            document.getElementById('victory-goals-box').innerHTML = `
                <div class="p-3 rounded-xl bg-slate-800/70 border border-amber-500/30">
                    <div class="text-[11px] font-bold text-amber-400">👑 Vasal İmparatorluğu Hedefi</div>
                    <div class="text-xs text-slate-300 mt-1">5 vasal/ilhaka ulaş (${myVassals}/5)</div>
                    <div class="w-full h-2 rounded-full bg-slate-950 mt-2 overflow-hidden"><div class="h-full bg-amber-400" style="width:${Math.min(100, myVassals * 20)}%"></div></div>
                </div>
                <div class="p-3 rounded-xl bg-slate-800/70 border border-indigo-500/30">
                    <div class="text-[11px] font-bold text-indigo-300">🔬 Bölgesel Süper Güç Hedefi</div>
                    <div class="text-xs text-slate-300 mt-1">Sıra #1 (Şu an: #${myRank}) ve 14/20 teknoloji (${myTech}/${TECH_NODES.length})</div>
                    <div class="w-full h-2 rounded-full bg-slate-950 mt-2 overflow-hidden"><div class="h-full bg-indigo-400" style="width:${Math.min(100, (myTech / 10) * 100)}%"></div></div>
                </div>
            `;

            document.getElementById('leaderboard-tbody').innerHTML = lb.map((row, i) => {
                const isMe = row.country.id === p.id;
                return `<tr class="${isMe ? 'bg-amber-500/15 font-bold' : 'bg-slate-900/40 hover:bg-slate-800/60'}">
                    <td class="px-3 py-2">${i === 0 ? '🥇' : i === 1 ? '🥈' : i === 2 ? '🥉' : i + 1}</td>
                    <td class="px-3 py-2 whitespace-nowrap">${row.country.flag} ${row.country.name}</td>
                    <td class="px-3 py-2 text-right text-emerald-400">${row.country.treasury} M$</td>
                    <td class="px-3 py-2 text-right text-rose-400">${row.country.army}K</td>
                    <td class="px-3 py-2 text-right text-sky-400">%${row.country.stability}</td>
                    <td class="px-3 py-2 text-right">${row.vassals}</td>
                    <td class="px-3 py-2 text-right text-amber-400 font-extrabold">${row.score}</td>
                </tr>`;
            }).join('');

            document.getElementById('leaderboard-modal').classList.remove('hidden');
        }

        function checkVictory() {
            if (state.victoryClaimed) return false;
            const p = getPlayer();
            const lb = getLeaderboard();
            const myRank = lb.findIndex(x => x.country.id === p.id) + 1;
            const myVassals = getVassalCount(p.id) + getAnnexedCount(p.id);
            const myTech = state.researchedTechs.length;

            let won = false, reason = '';
            if (myVassals >= 5) {
                won = true;
                reason = `${p.name}, 5 ülkeyi vasal/ilhak ederek Avrasya'da tartışmasız bir hegemonya kurdu!`;
            } else if (myRank === 1 && myTech >= 14) {
                won = true;
                reason = `${p.name}, hem liderlik tablosunda 1. sıraya yerleşti hem de teknolojik üstünlüğü (${myTech}/${TECH_NODES.length}) ele geçirdi!`;
            }

            if (won) {
                state.victoryClaimed = true;
                pauseRealTimeForModal();
                document.getElementById('victory-desc').textContent = reason;
                document.getElementById('victory-modal').classList.remove('hidden');
                playSound('tech');
                return true;
            }
            return false;
        }

        function continueAfterVictory() {
            closeModal('victory-modal');
            showToast('Serbest oyun modunda devam ediyorsunuz.', 'info');
        }

        // ============================================================
        // MODALLAR & EYLEMLER
        // ============================================================
        function getOwnedStraits(countryId) {
            return STRAITS_CONFIG.filter(st => st.owner === countryId || (state.annexed && state.annexed[st.owner] === countryId));
        }

        function getStraitState(straitId, defaultFee = 35) {
            if (!state.straits) state.straits = {};
            if (!state.straits[straitId]) {
                state.straits[straitId] = { status: 'open', fee: defaultFee };
            }
            return state.straits[straitId];
        }

        function setStraitStatus(straitId, status) {
            const st = STRAITS_CONFIG.find(x => x.id === straitId);
            if (!st) return;
            const cfg = getStraitState(straitId, st.defaultFee);
            cfg.status = status;
            playSound('click');
            const label = status === 'open' ? 'Açık' : (status === 'restricted' ? 'Kısıtlı' : 'Kapalı');
            showToast(`🌉 ${st.name}: ${label} konuma getirildi.`, status === 'closed' ? 'warn' : 'info');
            renderBudgetModalContent();
            updateHUD();
            saveGame(false);
        }

        function setStraitFee(straitId, fee) {
            const st = STRAITS_CONFIG.find(x => x.id === straitId);
            if (!st) return;
            const cfg = getStraitState(straitId, st.defaultFee);
            cfg.fee = Math.max(0, Math.min(80, Number(fee)));
            renderBudgetModalContent();
            updateHUD();
        }

        function getApprovalMonthlyDelta() {
            const tr = state.taxRate ?? 15;
            if (tr <= 10) return 3;
            if (tr <= 14) return 1;
            if (tr <= 18) return 0;
            if (tr <= 24) return -2;
            return -4;
        }

        function setTaxRate(val) {
            const _oldTax = state.taxRate ?? 15;
            state.taxRate = Math.max(5, Math.min(35, Number(val)));
            const _pTax = getPlayer();
            if (_pTax && Math.abs(state.taxRate - _oldTax) >= 3) {
                if (state.taxRate >= 25) showToast(`⚠️ %${state.taxRate} vergi halkı kızdırabilir (her tur mutluluk düşer)!`, 'warn');
                else if (state.taxRate <= 12) showToast(`😊 %${state.taxRate} düşük vergi halkı memnun ediyor!`, 'success');
            }
            renderBudgetModalContent();
            updateHUD();
        }

        function renderBudgetModalContent() {
            const p = getPlayer(), b = calculateBudget(p);
            const tr = state.taxRate ?? 15;
            const app = Math.round(state.approval ?? p.stability ?? 78);
            const delta = getApprovalMonthlyDelta();

            document.getElementById('budget-subtitle').textContent = `${p.name} • ${MONTHS[state.monthIdx]} ${state.year} Bütçe & Kontrol Paneli`;
            const sld = document.getElementById('tax-rate-slider');
            if (sld) sld.value = tr;
            const trVal = document.getElementById('tax-rate-val');
            if (trVal) trVal.textContent = `%${tr}`;
            const txEff = document.getElementById('tax-income-effect');
            if (txEff) txEff.textContent = `×${(tr / 15).toFixed(2)}`;
            const apBox = document.getElementById('approval-val-box');
            if (apBox) apBox.textContent = `%${app}`;
            const apBadge = document.getElementById('budget-approval-badge');
            if (apBadge) {
                const emoji = app >= 70 ? '😊' : (app >= 45 ? '😐' : '😠');
                apBadge.textContent = `${emoji} %${app}`;
                apBadge.className = `px-2 py-0.5 rounded-full text-[11px] font-extrabold border ${app >= 70 ? 'bg-emerald-500/20 text-emerald-300 border-emerald-500/40' : app >= 45 ? 'bg-amber-500/20 text-amber-300 border-amber-500/40' : 'bg-rose-500/20 text-rose-300 border-rose-500/40'}`;
            }
            const dlBox = document.getElementById('approval-delta-box');
            if (dlBox) {
                dlBox.textContent = `${delta > 0 ? '+' : ''}${delta}`;
                dlBox.className = `font-bold ${delta > 0 ? 'text-emerald-400' : delta === 0 ? 'text-slate-300' : 'text-rose-400'}`;
            }

            const stList = document.getElementById('straits-control-list');
            const ownedStraits = getOwnedStraits(p.id);
            if (stList) {
                if (ownedStraits.length === 0) {
                    stList.innerHTML = `<div class="text-xs text-slate-400 italic py-1">Şu anda kontrolünde stratejik bir boğaz veya kanal bulunmuyor. (İstanbul, Süveyş, Hürmüz, Cebelitarık vb. ülkeleri fethederek açabilirsin.)</div>`;
                } else {
                    stList.innerHTML = ownedStraits.map(st => {
                        const cfg = getStraitState(st.id, st.defaultFee);
                        const est = cfg.status === 'open' ? Math.round(cfg.fee * 1.45) : (cfg.status === 'restricted' ? Math.round(cfg.fee * 0.55) : 0);
                        return `<div class="bg-slate-900/80 border border-slate-800 rounded-xl p-2.5 space-y-2">
                            <div class="flex items-center justify-between gap-2 text-xs">
                                <span class="font-bold text-cyan-200">${st.icon} ${st.name}</span>
                                <span class="text-[11px] font-bold text-emerald-400">+${est} M$/ay</span>
                            </div>
                            <div class="grid grid-cols-3 gap-1">
                                <button onclick="setStraitStatus('${st.id}','open')" class="py-1 rounded-lg text-[10px] font-bold cursor-pointer ${cfg.status === 'open' ? 'bg-emerald-600 text-white' : 'bg-slate-800 text-slate-400 hover:bg-slate-700'}">Açık</button>
                                <button onclick="setStraitStatus('${st.id}','restricted')" class="py-1 rounded-lg text-[10px] font-bold cursor-pointer ${cfg.status === 'restricted' ? 'bg-amber-600 text-white' : 'bg-slate-800 text-slate-400 hover:bg-slate-700'}">Kısıtlı</button>
                                <button onclick="setStraitStatus('${st.id}','closed')" class="py-1 rounded-lg text-[10px] font-bold cursor-pointer ${cfg.status === 'closed' ? 'bg-rose-600 text-white' : 'bg-slate-800 text-slate-400 hover:bg-slate-700'}">Kapalı</button>
                            </div>
                            <div class="flex items-center gap-2 text-[11px]">
                                <span class="text-slate-400 shrink-0">Geçiş Ücreti:</span>
                                <input type="range" min="0" max="80" step="2" value="${cfg.fee}" oninput="setStraitFee('${st.id}', this.value)" class="flex-1 accent-cyan-400 cursor-pointer">
                                <span class="font-bold text-cyan-300 w-10 text-right">$${cfg.fee}</span>
                            </div>
                        </div>`;
                    }).join('');
                }
            }

            document.getElementById('budget-incomes').innerHTML = b.incomes.map(i => `<div class="flex justify-between"><span class="text-slate-300">${i.label}</span><span class="font-bold text-emerald-400">+${i.val} M$</span></div>`).join('') + `<div class="flex justify-between pt-1.5 mt-1.5 border-t border-slate-800 font-bold"><span class="text-emerald-300">Toplam Gelir</span><span class="text-emerald-400">+${b.totalIncome} M$</span></div>`;
            document.getElementById('budget-expenses').innerHTML = b.expenses.map(e => `<div class="flex justify-between"><span class="text-slate-300">${e.label}</span><span class="font-bold text-rose-400">-${e.val} M$</span></div>`).join('') + `<div class="flex justify-between pt-1.5 mt-1.5 border-t border-slate-800 font-bold"><span class="text-rose-300">Toplam Gider</span><span class="text-rose-400">-${b.totalExpense} M$</span></div>`;
            document.getElementById('budget-current-treasury').textContent = `${Math.round(p.treasury)} M$`;
            const nt = document.getElementById('budget-net-total');
            nt.textContent = `${b.net >= 0 ? '+' : ''}${b.net} M$`;
            nt.className = `text-2xl font-extrabold ${b.net >= 0 ? 'text-emerald-400' : 'text-rose-400'}`;
        }

        function openBudgetModal() {
            playSound('click');
            renderBudgetModalContent();
            document.getElementById('budget-modal').classList.remove('hidden');
        }

        function getEligibleAlliesForWar(enemyId) {
            const pId = state.playerId;
            return COUNTRIES.filter(c => {
                if (c.id === pId || c.id === enemyId || state.annexed[c.id]) return false;
                if (!state.alliances[pairKey(pId, c.id)]) return false;
                if (state.wars[pairKey(c.id, enemyId)]) return false;
                return true;
            });
        }

        function callAllyToWar(enemyId) {
            const p = getPlayer();
            const enemy = getCountry(enemyId);
            const allies = getEligibleAlliesForWar(enemyId);
            if (!enemy || allies.length === 0) return showToast('Çağırılabilecek uygun müttefik yok.', 'info');
            const ally = allies[0];
            const rel = state.relations[pairKey(p.id, ally.id)] || 30;
            const diploBonus = getTechBonus('diplo') * 40;
            const acceptChance = Math.min(96, Math.max(35, 48 + rel * 0.6 + diploBonus));
            if (Math.random() * 100 <= acceptChance) {
                state.wars[pairKey(ally.id, enemyId)] = { attacker: ally.id, defender: enemyId, progress: 50 };
                if (typeof autoDeployArmyToFront === 'function') autoDeployArmyToFront(ally.id, enemyId);
                playSound('war');
                showToast(`🤝 ${ally.flag} ${ally.name} çağrını kabul etti ve ${enemy.name} savaşına katıldı!`, 'success');
                addTimeline(`🤝 ${ally.flag} ${ally.name}, ${p.name} yanında ${enemy.name} ile savaşa girdi!`, 'war');
                addInboxMessage(ally.flag, 'Müttefik Savaşa Katıldı', `${ally.name} birlikleri ${enemy.name} cephesine destek vermeye başladı.`, 'war');
                renderMap();
                renderSidePanel();
                saveGame(false);
            } else {
                playSound('error');
                showToast(`${ally.flag} ${ally.name} şimdilik savaşa katılmayı reddetti.`, 'warn');
            }
        }

        function setTechBranchFilter(br) {
            activeTechBranchFilter = br;
            renderTechModal();
        }

        function openTechModal() {
            playSound('click');
            renderTechModal();
            document.getElementById('tech-modal').classList.remove('hidden');
        }

        function renderTechModal() {
            const p = getPlayer();
            if (!state.activeResearch) state.activeResearch = [];
            const budEl = document.getElementById('tech-modal-budget');
            if (budEl) budEl.textContent = `💰 ${Math.round(p.treasury)} M$`;

            const activeBar = document.getElementById('tech-active-bar');
            if (activeBar) {
                if (state.activeResearch.length > 0) {
                    activeBar.classList.remove('hidden');
                    activeBar.innerHTML = `<div class="grid grid-cols-1 sm:grid-cols-2 gap-2">${state.activeResearch.map(r => {
                        const n = TECH_NODES.find(x => x.id === r.id);
                        if (!n) return '';
                        const pct = Math.max(4, Math.min(100, Math.round(((r.totalDays - r.daysLeft) / Math.max(1, r.totalDays)) * 100)));
                        return `<div class="bg-slate-900/80 border border-indigo-500/40 rounded-xl px-3 py-2 flex flex-col gap-1">
                            <div class="flex items-center justify-between text-xs gap-2">
                                <span class="font-bold text-indigo-200 truncate">${n.icon || '🔬'} ${n.name}</span>
                                <span class="text-[11px] font-extrabold text-amber-300 shrink-0">⏳ ${Math.ceil(r.daysLeft)} gün</span>
                            </div>
                            <div class="w-full h-1.5 bg-slate-800 rounded-full overflow-hidden">
                                <div class="h-full bg-gradient-to-r from-indigo-500 to-cyan-400 rounded-full transition-all" style="width:${pct}%"></div>
                            </div>
                        </div>`;
                    }).join('')}</div>`;
                } else {
                    activeBar.classList.add('hidden');
                    activeBar.innerHTML = '';
                }
            }

            const tabsEl = document.getElementById('tech-branch-tabs');
            if (tabsEl) {
                const mkTab = (id, label) => `<button onclick="setTechBranchFilter('${id}')" class="px-2.5 py-1 rounded-lg text-[11px] font-bold whitespace-nowrap cursor-pointer transition-all ${activeTechBranchFilter === id ? 'bg-indigo-600 text-white border border-indigo-400' : 'bg-slate-800/80 text-slate-300 border border-slate-700 hover:bg-slate-700'}">${label}</button>`;
                tabsEl.innerHTML = mkTab('all', 'Tümü (5 Dal)') + TECH_BRANCHES.map(b => mkTab(b.id, `${b.icon} ${b.id}`)).join('');
            }

            const grid = document.getElementById('tech-tree-grid');
            const branchesToShow = activeTechBranchFilter === 'all' ? TECH_BRANCHES : TECH_BRANCHES.filter(b => b.id === activeTechBranchFilter);
            grid.className = activeTechBranchFilter === 'all'
                ? 'p-4 overflow-y-auto grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-5 gap-3'
                : 'p-4 overflow-y-auto grid grid-cols-1 max-w-md mx-auto w-full gap-3';

            const colorMap = {
                rose: 'border-rose-500/35 text-rose-300',
                sky: 'border-sky-500/35 text-sky-300',
                cyan: 'border-cyan-500/35 text-cyan-300',
                amber: 'border-amber-500/35 text-amber-300',
                violet: 'border-violet-500/35 text-violet-300'
            };

            const queueFull = state.activeResearch.length >= 2;
            grid.innerHTML = branchesToShow.map(br => {
                const nodes = TECH_NODES.filter(n => n.branch === br.id);
                return `<div class="bg-slate-950/65 border ${colorMap[br.color] || 'border-slate-800'} rounded-xl p-2.5 flex flex-col gap-2">
                    <div class="text-xs font-extrabold pb-1.5 border-b border-slate-800 flex items-center gap-1.5">${br.icon} <span>${br.id}</span></div>
                    ${nodes.map((n, idx) => {
                        const done = state.researchedTechs.includes(n.id);
                        const inProg = state.activeResearch.find(r => r.id === n.id);
                        const reqNode = n.req ? TECH_NODES.find(x => x.id === n.req) : null;
                        const reqOk = !n.req || state.researchedTechs.includes(n.req);
                        const afford = p.treasury >= n.cost;
                        const pct = inProg ? Math.max(4, Math.min(100, Math.round(((inProg.totalDays - inProg.daysLeft) / Math.max(1, inProg.totalDays)) * 100))) : 0;
                        return `${idx > 0 ? '<div class="text-center text-[10px] text-slate-600 leading-none -my-1">▼</div>' : ''}
                        <div class="p-2.5 rounded-xl border ${done ? 'bg-emerald-950/40 border-emerald-500/50' : inProg ? 'bg-indigo-950/55 border-indigo-400/70' : reqOk ? 'bg-slate-800/85 border-slate-700' : 'bg-slate-900/55 border-slate-800 opacity-60'}">
                            <div class="flex items-start justify-between gap-1.5">
                                <div class="font-bold text-[11px] text-white leading-tight">${n.icon || '🔬'} ${n.name}</div>
                                ${done ? '<span class="text-[9px] font-bold text-emerald-400 shrink-0">✔ Açık</span>' : `<span class="text-[9px] font-bold text-amber-400 shrink-0">${n.cost} M$</span>`}
                            </div>
                            <p class="text-[10px] text-slate-400 mt-1 leading-snug">${n.desc}</p>
                            <div class="mt-1.5 flex items-center justify-between text-[9px] text-slate-400">
                                <span>Süre: <b class="text-slate-200">${n.days} gün</b></span>
                                <span class="px-1.5 py-0.5 rounded bg-slate-900/70 border border-slate-700/80">Kademe ${n.tier || 1}</span>
                            </div>
                            ${inProg ? `
                                <div class="mt-2">
                                    <div class="flex justify-between text-[9px] font-bold text-indigo-300 mb-1"><span>Araştırılıyor...</span><span>${Math.ceil(inProg.daysLeft)}g kaldı</span></div>
                                    <div class="w-full h-1.5 bg-slate-900 rounded-full overflow-hidden"><div class="h-full bg-indigo-400 rounded-full" style="width:${pct}%"></div></div>
                                </div>
                            ` : !done ? `
                                <button onclick="researchTech('${n.id}')" ${(!reqOk || !afford || queueFull) ? 'disabled' : ''} class="mt-2 w-full py-1.5 rounded-lg text-[10px] font-bold transition-all ${reqOk && afford && !queueFull ? 'bg-indigo-600 hover:bg-indigo-500 text-white cursor-pointer' : 'bg-slate-700 text-slate-400 cursor-not-allowed'}">
                                    ${!reqOk ? `Önce: ${reqNode ? reqNode.name : 'Önceki'}` : queueFull ? 'Yuva Dolu (2/2)' : afford ? `Başlat (${n.days}g)` : 'Yetersiz Bütçe'}
                                </button>
                            ` : ''}
                        </div>`;
                    }).join('')}
                </div>`;
            }).join('');
        }

        function researchTech(id) {
            const p = getPlayer(), n = TECH_NODES.find(x => x.id === id);
            if (!state.activeResearch) state.activeResearch = [];
            if (!n || state.researchedTechs.includes(id)) return;
            if (state.activeResearch.some(r => r.id === id)) return showToast('Bu araştırma zaten devam ediyor!', 'info');
            if (state.activeResearch.length >= 2) return showToast('Aynı anda en fazla 2 araştırma yürütülebilir!', 'warn');
            if (n.req && !state.researchedTechs.includes(n.req)) return showToast('Önce gerekli önceki teknolojiyi tamamla!', 'warn');
            if (p.treasury < n.cost) return showToast(`Yetersiz bütçe! (${n.cost} M$ gerekli)`, 'error');

            p.treasury -= n.cost;
            state.activeResearch.push({ id: n.id, daysLeft: n.days, totalDays: n.days });
            playSound('tech');
            showToast(`🔬 ${n.name} yatırımı başladı (${n.days} gün sürecek).`, 'info');
            renderTechModal();
            updateHUD();
            saveGame(false);
        }

        function advanceResearch(days = 1) {
            if (!state.activeResearch || state.activeResearch.length === 0) return;
            const p = getPlayer();
            let completedAny = false;
            const remaining = [];
            state.activeResearch.forEach(r => {
                r.daysLeft -= days;
                if (r.daysLeft <= 0) {
                    const n = TECH_NODES.find(x => x.id === r.id);
                    if (n && !state.researchedTechs.includes(n.id)) {
                        state.researchedTechs.push(n.id);
                        if (n.bonus === 'stability' && p) p.stability = Math.min(100, p.stability + n.val);
                        if (n.id === 'str2' && p) p.stability = Math.min(100, p.stability + 4);
                        completedAny = true;
                        playSound('complete');
                        showToast(`✅ Araştırma tamamlandı: ${n.icon || '🔬'} ${n.name}!`, 'success');
                        addTimeline(`🔬 ${p.flag} ${p.name}, ${n.name} yatırımını tamamladı.`, 'econ');
                        addInboxMessage('🔬', `${n.name} Tamamlandı`, `${n.desc} Etkileri hemen aktif edildi.`, 'tech');
                    }
                } else {
                    remaining.push(r);
                }
            });
            state.activeResearch = remaining;
            updateResearchHudPill();
            if (completedAny) {
                const modal = document.getElementById('tech-modal');
                if (modal && !modal.classList.contains('hidden')) renderTechModal();
                updateHUD();
                checkVictory();
                saveGame(false);
            } else {
                const modal = document.getElementById('tech-modal');
                if (modal && !modal.classList.contains('hidden')) renderTechModal();
            }
        }

        function updateResearchHudPill() {
            const pill = document.getElementById('hud-research-pill');
            if (!pill) return;
            if (!state.activeResearch || state.activeResearch.length === 0) {
                pill.classList.add('hidden');
                return;
            }
            const first = state.activeResearch[0];
            const n = TECH_NODES.find(x => x.id === first.id);
            pill.classList.remove('hidden');
            pill.innerHTML = `<span>${n ? n.icon : '🔬'}</span><span>${Math.ceil(first.daysLeft)}g</span>${state.activeResearch.length > 1 ? `<span class="text-indigo-400">+${state.activeResearch.length - 1}</span>` : ''}`;
        }

        function doMilitaryExercise() {
            const p = getPlayer(); if (p.treasury < 60) return showToast('Yetersiz bütçe!', 'error');
            p.treasury -= 60; p.army += 5; p.stability = Math.min(100, p.stability + 2);
            playSound('coin');
            showToast('🪖 Tatbikat tamamlandı (+5K güç, +2 istikrar).', 'success');
            updateAllUI(); saveGame(false);
        }
        function recruitArmy() {
            const p = getPlayer(); if (p.treasury < 230) return showToast('Yetersiz bütçe! (230 M$ gerekli)', 'error');
            p.treasury -= 230; p.army += 15; p.upkeep += 10;
            const myDiv = getPlayerDivisions()[0];
            if (myDiv) { myDiv.strength += 15; myDiv.maxStrength = Math.max(myDiv.maxStrength, myDiv.strength); }
            playSound('build');
            showToast('⚔️ +15K yeni birlik orduya katıldı.', 'success');
            updateAllUI(); saveGame(false);
        }
        function investInfra() {
            const p = getPlayer(); if (p.treasury < 150) return showToast('Yetersiz bütçe!', 'error');
            p.treasury -= 150; p.tax += 15; p.portFee += 10;
            playSound('build');
            showToast('🏗️ Altyapı yatırımı tamamlandı (+25 M$/tur).', 'success');
            updateAllUI(); saveGame(false);
        }

        function diploAlliance(id) {
            const k = pairKey(state.playerId, id);
            if (state.alliances[k]) {
                delete state.alliances[k];
                showToast('İttifak sonlandırıldı.', 'warn');
            } else if ((state.relations[k] || 0) >= 25) {
                state.alliances[k] = true;
                playSound('coin');
                showToast('🛡️ Resmi ittifak kuruldu! (Savaşta +%15 destek sağlar)', 'success');
            } else showToast('İlişki en az +25 olmalı.', 'error');
            updateAllUI(); saveGame(false);
        }

        function diploTrade(id) {
            const k = pairKey(state.playerId, id);
            if (state.tradeDeals[k]) {
                delete state.tradeDeals[k];
                showToast('Ticaret anlaşması sona erdi.', 'warn');
            } else if ((state.relations[k] || 0) >= 0 && !state.embargoes[k]) {
                state.tradeDeals[k] = true;
                playSound('coin');
                showToast('📦 Ticaret anlaşması imzalandı! (+20 M$/tur)', 'success');
            } else showToast('İlişki en az 0 olmalı ve ambargo olmamalı.', 'error');
            updateAllUI(); saveGame(false);
        }

        function diploImprove(id) {
            const p = getPlayer(), cdKey = `improve_${id}`;
            if (state.diploCooldowns[cdKey]) return showToast('Bu tur bu ülkeye elçi zaten gönderildi.', 'warn');
            if (p.treasury < 30) return showToast('Diplomatik elçi için 30 M$ gerekli!', 'error');

            p.treasury -= 30;
            state.diploCooldowns[cdKey] = true;
            const k = pairKey(state.playerId, id);
            const target = getCountry(id);
            let bonus = Math.round(15 * (1 + getTechBonus('diplo')));
            if (p.religion === target.religion) bonus += 6;
            state.relations[k] = Math.min(100, (state.relations[k] || 0) + bonus);
            playSound('click');
            showToast(`🤝 İlişkiler gelişti (+${bonus}, -30 M$).`, 'success');
            updateAllUI(); saveGame(false);
        }

        function diploInsult(id) {
            const cdKey = `insult_${id}`;
            if (state.diploCooldowns[cdKey]) return showToast('Bu tur bu ülkeye zaten nota verildi.', 'warn');
            state.diploCooldowns[cdKey] = true;
            const k = pairKey(state.playerId, id);
            state.relations[k] = Math.max(-100, (state.relations[k] || 0) - 25);
            playSound('click');
            showToast('🗯️ Sert nota / hakaret gönderildi (-25).', 'warn');
            renderSidePanel(); saveGame(false);
        }

        function diploEmbargo(id) {
            const k = pairKey(state.playerId, id);
            if (state.embargoes[k]) {
                delete state.embargoes[k];
                showToast('Ambargo kaldırıldı.', 'success');
            } else {
                state.embargoes[k] = true;
                delete state.tradeDeals[k];
                state.relations[k] = Math.max(-100, (state.relations[k] || 0) - 20);
                showToast('🚫 Ticari ambargo uygulandı!', 'warn');
            }
            updateAllUI(); saveGame(false);
        }

        function diploVassal(id) {
            const p = getPlayer(), t = getCountry(id), k = pairKey(p.id, id);
            const cdKey = `vassal_${id}`;
            if (state.diploCooldowns[cdKey]) return showToast('Bu tur zaten vasallık teklifi yapıldı.', 'warn');
            if (state.vassals[id]) return showToast('Bu ülke zaten bir vasal.', 'error');
            if ((state.relations[k] || 0) < 40) return showToast('Vasallık için ilişki en az +40 olmalı.', 'error');

            state.diploCooldowns[cdKey] = true;
            const ch = (p.army > t.army * 1.4 ? 0.55 : p.army > t.army ? 0.3 : 0.12) + getTechBonus('vassal');
            if (Math.random() < ch) {
                state.vassals[id] = p.id;
                delete state.embargoes[k];
                playSound('tech');
                showToast(`👑 ${t.name} vasalınız oldu!`, 'success');
                checkVictory();
            } else {
                state.relations[k] = Math.max(-100, (state.relations[k] || 0) - 10);
                showToast(`❌ ${t.name} teklifi reddetti (-10 ilişki).`, 'error');
            }
            updateAllUI(); saveGame(false);
        }

        function declareWar(id) {
            const p = getPlayer(), k = pairKey(p.id, id);
            const enemy = getCountry(id);
            if (!enemy) return;
            // Savaşmadan önce Savaş Nedeni (Casus Belli) hazırlanmalı!
            if (!state.warJustifications) state.warJustifications = {};
            const jTurns = state.warJustifications[id];
            if (jTurns === undefined) {
                state.warJustifications[id] = 2;
                showToast(`📜 ${enemy.flag} ${enemy.name} için Savaş Nedeni hazırlanıyor (2 tur).`, 'info');
                playSound('click');
                return;
            }
            if (jTurns > 0) {
                return showToast(`📜 ${enemy.name} savaş nedeni henüz hazır değil (${jTurns} tur kaldı).`, 'warn');
            }
            delete state.warJustifications[id];
            clearPairTreaties(p.id, id);
            state.wars[k] = { attacker: p.id, defender: id, progress: 15 };
            state.relations[k] = -100;
            delete lastCapturedByFront[`${p.id}_${id}`];
            delete lastCapturedByFront[`${id}_${p.id}`];
            cepheStaticDirty = true;

            addTimeline(`⚔️ ${p.flag} ${p.name}, ${enemy.flag} ${enemy.name}'ye savaş ilan etti!`, 'war');
            addInboxMessage(enemy.flag, `${enemy.name} ile Savaş Başladı`, `Ordularınız tek bir hat hâlinde sınırdan başlayıp eyaletleri sırayla ele geçirerek ilerleyecek.`, 'war');

            try {
                if (hasLandBorder(p.id, id)) {
                    const firstP = autoDeployArmyToFront(p.id, id);
                    if (firstP) showToast(`⚔️ Ordular ${firstP.name} sınır hattına sürüldü!`, 'info');
                } else {
                    const hasSea = COASTAL_PORTS && COASTAL_PORTS[p.id]?.length && COASTAL_PORTS[id]?.length;
                    showToast(hasSea ? '✈️⚓ Deniz ve hava harekatı başlatıldı! (Hava sahası açık)' : '✈️🚀 Başkentten hava & füze harekatı başlatıldı! (Hava sahası açık)', 'info');
                }
            } catch(e) {}
            if (!state.rtRunning) toggleRealTime();
            playSound('war');
            showToast(`⚔️ ${enemy.name} ile SAVAŞ BAŞLADI!`, 'error');
            updateAllUI(); saveGame(false);
        }

        function updatePeaceSliderLabel() {
            const sl = document.getElementById('peace-pct-slider');
            const lbl = document.getElementById('peace-pct-label');
            const b1 = document.getElementById('btn-peace-custom-annex');
            const b2 = document.getElementById('btn-peace-custom-vassal');
            if (!sl) return;
            const pct = Math.max(10, Math.min(100, Number(sl.value) || 40));
            const tid = state.peaceTargetId;
            const totalProvs = Math.max(1, (typeof getOwnedProvinces === 'function' && tid) ? getOwnedProvinces(tid).length : 10);
            const takeCount = Math.max(1, Math.min(totalProvs, Math.round(totalProvs * (pct / 100))));
            if (lbl) lbl.textContent = `%${pct} (${takeCount} / ${totalProvs} eyalet)`;
            if (b1) b1.textContent = `🏴 Sadece Seçilen %${pct}'i İlhak Et`;
            if (b2) b2.textContent = `🧩 %${pct} İlhak + Kalanını Vasal Yap`;
        }

        function openPeaceModal(id) {
            const p = getPlayer(), t = getCountry(id), k = pairKey(p.id, id);
            const war = state.wars[k];
            if (!war) return;
            const pProg = Math.round(getPlayerWarProgress(war, p.id));
            state.peaceTargetId = id;

            document.getElementById('peace-desc').textContent = `${t.name} ile mevcut savaş ilerlemeniz: %${pProg}`;
            const canRep = pProg >= 45;
            const canCustom = pProg >= 35;
            const maxPct = Math.min(100, Math.max(10, pProg >= 90 ? 100 : Math.floor(pProg / 10) * 10));
            const defaultPct = Math.min(maxPct, 40);
            const canVas = pProg >= 75;
            const canAnnex = pProg >= 90;
            const losingBadly = pProg < 25;

            document.getElementById('peace-options').innerHTML = `
                <button onclick="resolvePeace('white')" class="w-full py-2 px-3 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600 text-xs sm:text-sm font-semibold cursor-pointer">
                    ${losingBadly ? 'Ateşkes Satın Al (-100 M$ tazminat)' : 'Beyaz Barış (Sınırlar Korunur)'}
                </button>
                <button onclick="resolvePeace('reparations')" ${!canRep ? 'disabled' : ''} class="w-full py-2 px-3 rounded-xl text-xs sm:text-sm font-semibold ${canRep ? 'bg-emerald-700 hover:bg-emerald-600 cursor-pointer' : 'bg-slate-800/50 border border-slate-700 text-slate-500 cursor-not-allowed'}">
                    Savaş Tazminatı Talep Et (+250 M$) ${canRep ? '' : '— %45 gerekli'}
                </button>
                ${canCustom ? `
                <div class="p-2.5 rounded-xl bg-slate-950/75 border border-violet-500/50 space-y-2 text-left">
                    <div class="flex items-center justify-between text-xs">
                        <span class="font-bold text-violet-300">İstediğin Kadar Eyalet Al</span>
                        <span id="peace-pct-label" class="font-extrabold text-amber-300">%${defaultPct}</span>
                    </div>
                    <input id="peace-pct-slider" type="range" min="10" max="${maxPct}" step="5" value="${defaultPct}" oninput="updatePeaceSliderLabel()" class="w-full accent-violet-500 cursor-pointer">
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-1.5">
                        <button id="btn-peace-custom-annex" onclick="resolvePeace('custom_annex')" class="py-2 px-2 rounded-lg bg-amber-600 hover:bg-amber-500 text-slate-950 text-[11px] font-extrabold cursor-pointer">🏴 Sadece Seçilen %${defaultPct}'i İlhak Et</button>
                        <button id="btn-peace-custom-vassal" onclick="resolvePeace('custom_vassal')" class="py-2 px-2 rounded-lg bg-violet-600 hover:bg-violet-500 text-white text-[11px] font-extrabold cursor-pointer">🧩 %${defaultPct} İlhak + Kalanını Vasal Yap</button>
                    </div>
                </div>
                ` : `
                <div class="py-2 px-3 rounded-xl bg-slate-800/50 border border-slate-700 text-slate-500 text-xs font-semibold">
                    🧩 Seçmeli Eyalet İlhakı — %35 savaş ilerlemesi gerekli
                </div>
                `}
                <button onclick="resolvePeace('vassal')" ${!canVas ? 'disabled' : ''} class="w-full py-2 px-3 rounded-xl text-xs sm:text-sm font-bold ${canVas ? 'bg-amber-600 hover:bg-amber-500 text-slate-950 cursor-pointer' : 'bg-slate-800/50 border border-slate-700 text-slate-500 cursor-not-allowed'}">
                    Tam Vasallık Şartı Dayat ${canVas ? '' : '— %75 gerekli'}
                </button>
                <button onclick="resolvePeace('annex')" ${!canAnnex ? 'disabled' : ''} class="w-full py-2 px-3 rounded-xl text-xs sm:text-sm font-extrabold ${canAnnex ? 'bg-rose-600 hover:bg-rose-500 text-white cursor-pointer' : 'bg-slate-800/50 border border-slate-700 text-slate-500 cursor-not-allowed'}">
                    🏴 Doğrudan Tam İlhak Et ${canAnnex ? '' : '— %90 gerekli'}
                </button>
            `;
            document.getElementById('peace-modal').classList.remove('hidden');
            if (canCustom) updatePeaceSliderLabel();
        }

        function resolvePeace(type) {
            const p = getPlayer(), tid = state.peaceTargetId, t = getCountry(tid);
            const k = pairKey(p.id, tid);
            const war = state.wars[k];
            if (!war) return;
            const pProg = getPlayerWarProgress(war, p.id);

            const applyCustomSlice = (pct, makeVassal) => {
                const frac = Math.max(0.1, Math.min(1, pct / 100));
                const taxGain = Math.max(4, Math.round((t.tax || 20) * frac));
                const trGain = Math.max(30, Math.round((t.treasury || 100) * frac));
                const areaGain = Math.round((t.area || 100) * frac);
                p.tax = (p.tax || 0) + taxGain;
                p.treasury = (p.treasury || 0) + trGain;
                p.area = (p.area || 0) + areaGain;
                t.tax = Math.max(4, Math.round((t.tax || 20) * (1 - frac)));
                t.treasury = Math.max(15, Math.round((t.treasury || 100) * (1 - frac)));
                // Gerçek eyaletlerin seçilen kısmını oyuncuya aktar
                const tProvs = (state.provinces && state.provinces[tid]) ? state.provinces[tid] : [];
                const takeCount = Math.max(0, Math.min(tProvs.length - (makeVassal ? 1 : 0), Math.round(tProvs.length * frac)));
                for (let i = 0; i < takeCount; i++) {
                    const prov = tProvs[i];
                    if (prov) prov.owner = p.id;
                }
                if (makeVassal) {
                    state.vassals[t.id] = p.id;
                    state.relations[k] = 15;
                    addTimeline(`🧩 ${p.flag} ${p.name}, ${t.flag} ${t.name}'nin %${pct}'ini ilhak edip kalanını vasal yaptı.`, 'diplo');
                    showToast(`🧩 ${t.name} topraklarının %${pct}'i (${takeCount} eyalet) ilhak edildi (+${taxGain} vergi, +${trGain} M$), kalanı vasal yapıldı!`, 'success');
                } else {
                    state.relations[k] = Math.max(-100, (state.relations[k] || 0) - 10);
                    addTimeline(`🏴 ${p.flag} ${p.name}, ${t.flag} ${t.name}'nin %${pct}'ini (${takeCount} eyalet) aldı.`, 'war');
                    showToast(`🏴 ${t.name} topraklarının %${pct}'i (${takeCount} eyalet) alındı (+${taxGain} vergi, +${trGain} M$). Kalan bölgeler bağımsız!`, 'success');
                }
                if (pct >= 100 && !makeVassal) { annexCountry(p.id, tid); }
            };

            if (type === 'reparations') {
                if (pProg < 45) return showToast('Tazminat için en az %45 ilerleme gerekli.', 'error');
                const paid = Math.min(250, Math.max(0, t.treasury));
                t.treasury -= paid; p.treasury += paid;
                playSound('coin');
                showToast(`🕊️ ${t.name} ile +${paid} M$ tazminatla barış yapıldı!`, 'success');
            } else if (type === 'annex') {
                if (pProg < 90) return showToast('İlhak için en az %90 ilerleme gerekli.', 'error');
                annexCountry(p.id, tid);
                playSound('victory');
                showToast(`🏴 ${t.name} topraklarınıza katıldı!`, 'success');
                checkVictory();
            } else if (type === 'custom_annex' || type === 'custom_vassal' || type === 'partial_vassal') {
                if (pProg < 35) return showToast('Seçmeli ilhak için en az %35 ilerleme gerekli.', 'error');
                const sl = document.getElementById('peace-pct-slider');
                const pct = type === 'partial_vassal' ? 40 : Math.max(10, Math.min(100, Number(sl ? sl.value : 40) || 40));
                applyCustomSlice(pct, type !== 'custom_annex');
                playSound('peace_seal');
                checkVictory();
            } else if (type === 'vassal') {
                if (pProg < 75) return showToast('Vasallık için en az %75 ilerleme gerekli.', 'error');
                state.vassals[tid] = p.id;
                addTimeline(`👑 ${p.flag} ${p.name}, ${t.flag} ${t.name}'yi vasalı yaptı.`, 'diplo');
                playSound('victory');
                showToast(`👑 ${t.name} vasalınız oldu!`, 'success');
                checkVictory();
            } else {
                if (pProg < 25) {
                    p.treasury -= 100; t.treasury += 100;
                    showToast(`🕊️ ${t.name} ile -100 M$ ateşkes bedeliyle barış yapıldı.`, 'warn');
                } else {
                    showToast(`🕊️ ${t.name} ile Beyaz Barış imzalandı.`, 'success');
                }
            }
            delete state.wars[k];
            delete cepheBattles[`${p.id}_${tid}`];
            delete cepheBattles[`${tid}_${p.id}`];
            delete lastCapturedByFront[`${p.id}_${tid}`];
            delete lastCapturedByFront[`${tid}_${p.id}`];
            cepheStaticDirty = true;
            playSound('peace_seal');
            closeModal('peace-modal');
            updateAllUI(); saveGame(false);
        }

        // ============================================================
        // KARAR KARTLARI
        // ============================================================
        function openRandomDecisionEvent() {
            pauseRealTimeForModal();
            const ev = buildContextualDecisionEvent();
            state.activeEvent = ev;
            document.getElementById('event-icon').textContent = ev.icon;
            document.getElementById('event-title').textContent = ev.title;
            document.getElementById('event-desc').textContent = ev.desc;
            document.getElementById('event-choices').innerHTML = ev.choices.map((ch, idx) => `
                <button onclick="chooseDecision(${idx})" class="w-full text-left p-3.5 rounded-xl bg-slate-800 hover:bg-amber-500/20 border border-slate-700 hover:border-amber-400 transition-all cursor-pointer">
                    <div class="font-bold text-sm text-white">${ch.label}</div>
                    <div class="text-xs text-amber-300 mt-0.5">${ch.effect}</div>
                </button>
            `).join('');
            document.getElementById('event-modal').classList.remove('hidden');
        }

        function chooseDecision(idx) {
            const ev = state.activeEvent;
            if (!ev || !ev.choices[idx]) return;
            const msg = ev.choices[idx].apply(getPlayer());
            playSound('coin');
            if (msg) showToast(msg, 'info');
            state.activeEvent = null;
            closeModal('event-modal');
            updateAllUI();
            saveGame(false);
            openNewspaper();
        }

        // ============================================================
        // TUR ATLAMA & GAZETE (MODAL AÇILIRKEN CANLI AKIŞ DURAKLATILIR)
        // ============================================================
        function endTurn() {
            if (state.gameOver) return;
            state.turn++;
            state.monthIdx++;
            if (state.monthIdx >= 12) { state.monthIdx = 0; state.year++; }
            state.diploCooldowns = {};
            state.intelCooldowns = {};
            if (state.counterIntelTurns > 0) state.counterIntelTurns--;
            ensureProvinces();
            advanceTrainingQueue(10);
            advanceResearch(10);
            // Savaş Nedeni (Casus Belli) geri sayımı
            if (state.warJustifications) {
                Object.keys(state.warJustifications).forEach(tid => {
                    if (state.warJustifications[tid] > 0) {
                        state.warJustifications[tid] -= 1;
                        if (state.warJustifications[tid] === 0) {
                            const tc = getCountry(tid);
                            showToast(`✅ ${tc ? tc.flag + ' ' + tc.name : ''} için Savaş Nedeni hazır! Artık savaş açabilirsin.`, 'success');
                            playSound('complete');
                        }
                    }
                });
            }
            // Dinamik Ekonomik Döngü: Normal / Altın Çağ / Küresel Kriz (her 6 turda bir)
            if (state.turn > 0 && state.turn % 6 === 0) {
                const _pEc = getPlayer();
                const roll = Math.random();
                if (roll < 0.42) {
                    state.econCycle = 'boom';
                    state.oilPrice = Math.min(130, (state.oilPrice || 82) + 12);
                    if (_pEc) { _pEc.treasury += 110; _pEc.stability = Math.min(100, _pEc.stability + 2); }
                    addTimeline('📈 Küresel Altın Çağ! Ticaret patladı (+110 M$).', 'info');
                    if (state.aiLog) state.aiLog.unshift('📈 Küresel Ekonomi Altın Çağ dönemine girdi (+110 M$).');
                    showToast('📈 Altın Çağ başladı! (+110 M$, +2 İstikrar)', 'success');
                } else if (roll < 0.78) {
                    state.econCycle = 'recession';
                    state.oilPrice = Math.max(45, (state.oilPrice || 82) - 14);
                    if (_pEc) { _pEc.treasury -= 45; _pEc.stability = Math.max(0, _pEc.stability - 2); }
                    addTimeline('📉 Küresel Ekonomik Kriz! Gelirler geriledi (-45 M$).', 'war');
                    if (state.aiLog) state.aiLog.unshift('📉 Küresel Ekonomik Kriz dalgası piyasaları vurdu (-45 M$).');
                    showToast('📉 Ekonomik Kriz! (-45 M$, -2 İstikrar)', 'warn');
                } else {
                    state.econCycle = 'normal';
                    if (state.aiLog) state.aiLog.unshift('⚖️ Küresel piyasalar dengeli seyrine döndü.');
                }
            }
            // DİNAMİK HALK MUTLULUĞU / İSTİKRAR SİSTEMİ (Savaş + Vergi + Hazine/Borç)
            const _pNow = getPlayer();
            if (_pNow) {
                const _activeWarCount = Object.keys(state.wars || {}).filter(wk => pairHas(wk, state.playerId)).length;
                const _taxNow = state.taxRate ?? 15;
                state.warExhaustion = state.warExhaustion || 0;
                let _deltaStab = 0;
                const _reasons = [];

                // 1) Savaş yorgunluğu
                if (_activeWarCount > 0) {
                    state.warExhaustion = Math.min(45, state.warExhaustion + _activeWarCount);
                    const _warDrain = Math.min(12, _activeWarCount * 2 + Math.floor(state.warExhaustion / 4));
                    _deltaStab -= _warDrain;
                    _reasons.push(`Savaş -${_warDrain}`);
                } else {
                    if (state.warExhaustion > 0) state.warExhaustion = Math.max(0, state.warExhaustion - 2);
                    if (_pNow.stability < 85 && _pNow.treasury >= 60 && _taxNow <= 18) {
                        _deltaStab += 1;
                    }
                }

                // 2) Vergi oranı etkisi
                if (_taxNow >= 28) {
                    const _taxPen = Math.ceil((_taxNow - 20) / 3);
                    _deltaStab -= _taxPen;
                    _reasons.push(`Ağır Vergi -${_taxPen}`);
                } else if (_taxNow > 20) {
                    const _taxPen = Math.ceil((_taxNow - 20) / 4);
                    _deltaStab -= _taxPen;
                    _reasons.push(`Yüksek Vergi -${_taxPen}`);
                } else if (_taxNow <= 12) {
                    const _taxGain = _taxNow <= 8 ? 2 : 1;
                    _deltaStab += _taxGain;
                    _reasons.push(`Düşük Vergi +${_taxGain}`);
                }

                // 3) Hazine / Para bitmesi etkisi
                if (_pNow.treasury < -300) {
                    _deltaStab -= 7;
                    _reasons.push('Ağır Borç -7');
                } else if (_pNow.treasury < 0) {
                    _deltaStab -= 4;
                    _reasons.push('İflas/Borç -4');
                } else if (_pNow.treasury <= 40) {
                    _deltaStab -= 2;
                    _reasons.push('Boş Hazine -2');
                }

                if (_deltaStab !== 0) {
                    _pNow.stability = Math.max(0, Math.min(100, Math.round(_pNow.stability + _deltaStab)));
                    const _sign = _deltaStab > 0 ? '+' : '';
                    const _summary = _reasons.length ? ` (${_reasons.join(', ')})` : '';
                    if (_deltaStab <= -3 || _pNow.stability < 45) {
                        showToast(`⚠️ Halk Mutluluğu: %${_pNow.stability} (${_sign}${_deltaStab})${_summary}`, _deltaStab < 0 ? 'warn' : 'success');
                        addTimeline(`📉 Halk mutluluğu ${_sign}${_deltaStab} değişti${_summary}.`, _deltaStab < 0 ? 'war' : 'economy');
                    }
                }
            }
            // Periyodik Birleşmiş Milletler (BM) Özel Oylama Kartı (her 5 turda bir!)
            if (state.turn > 0 && state.turn % 5 === 0 && typeof openUNSummitCard === 'function') {
                setTimeout(() => { openUNSummitCard(); }, 350);
            }
            const pOwnProvs = getOwnedProvinces(state.playerId);
            const inDebt = getPlayer().treasury < 0;
            let unrestProv = null;
            pOwnProvs.forEach(prov => {
                if (inDebt) {
                    prov.loyalty = Math.max(20, prov.loyalty - 3);
                } else if (prov.loyalty < 75 && getPlayer().stability >= 60) {
                    prov.loyalty = Math.min(100, prov.loyalty + 2);
                }
                if (prov.loyalty < 40 && !unrestProv) unrestProv = prov.name;
            });
            if (unrestProv) {
                setTimeout(() => showToast(`⚠️ ${unrestProv} eyaletinde huzursuzluk artıyor!`, 'error'), 400);
            }

            const p = getPlayer(), b = calculateBudget(p);
            p.treasury += b.net;
            if (state.approval === undefined) state.approval = p.stability;
            const appDelta = getApprovalMonthlyDelta();
            state.approval = Math.max(0, Math.min(100, state.approval + appDelta));
            if (state.approval < 35) p.stability = Math.max(0, p.stability - 2);
            else if (state.approval > 80 && p.stability < 95) p.stability = Math.min(100, p.stability + 1);

            let debtNote = '';
            if (p.treasury < 0) {
                p.stability = Math.max(0, p.stability - 3);
                debtNote = `⚠️ Borç krizi nedeniyle istikrar -3 düştü ve ${b.debtInterest} M$ faiz ödendi.`;
            }

            const activeWars = Object.keys(state.wars).length;
            const prevOil = state.oilPrice || 82;
            const oilMove = Math.floor(Math.random() * 11) - 5 + Math.min(8, activeWars * 2);
            state.oilPrice = Math.max(55, Math.min(145, prevOil + oilMove));
            state.oilDelta = state.oilPrice - prevOil;

            runAITurn();
            const warNews = resolveAllWars();

            let crisisText = 'Bölgede bu ay büyük bir doğal afet veya ekonomik kriz rapor edilmedi.';
            let showDecisionCard = false;

            if (document.getElementById('set-events').checked) {
                const roll = Math.random();
                if (roll < 0.30) {
                    showDecisionCard = true;
                    crisisText = '📌 Bu ay kabinenin önüne kritik bir karar dosyası geldi.';
                } else if (roll < 0.50) {
                    if (Math.random() < 0.5) {
                        const loss = Math.round(85 * (1 - getTechBonus('disaster')));
                        p.treasury -= loss; p.stability = Math.max(0, p.stability - 4);
                        crisisText = `⚠️ Doğal Afet: Deprem/fırtına nedeniyle ${loss} M$ hasar oluştu.`;
                    } else {
                        p.treasury -= 70;
                        crisisText = `📉 Ekonomik Dalgalanma: Piyasa şoku hazineye -70 M$ etki etti.`;
                    }
                }
            }

            const aiNews = state.aiLog.slice(0, 3);

            state.news = {
                page1: [
                    `<strong>${MONTHS[state.monthIdx]} ${state.year}</strong> itibarıyla Avrupa'dan Körfez'e diplomatik hareketlilik sürüyor.`,
                    `${p.flag} <strong>${p.name}</strong> bu tur bütçesinde <strong>${b.net >= 0 ? '+' : ''}${b.net} M$</strong> net denge açıkladı.`,
                    `İstanbul/Çanakkale, Süveyş, Hürmüz ve Babülmendep hatları kıtalararası ticareti şekillendiriyor.`
                ],
                page2: [
                    `<strong>Hazine:</strong> +${b.totalIncome} M$ gelir / -${b.totalExpense} M$ gider.`,
                    `Küresel Petrol: <strong>$${state.oilPrice}/varil</strong> (${state.oilDelta >= 0 ? '+' : ''}${state.oilDelta}$).`,
                    `Ticaret Anlaşması: ${Object.keys(state.tradeDeals).length} • Ambargo: ${Object.keys(state.embargoes).length}.`,
                    ...(debtNote ? [debtNote] : []),
                    crisisText
                ],
                page3: [
                    ...(warNews.length ? warNews : ['Cephe hatlarında sessizlik hakim.']),
                    ...(aiNews.length ? aiNews : ['Bölge ülkeleri temkinli hareket ediyor.']),
                    `İttifak: ${Object.keys(state.alliances).length} • Vasal: ${Object.keys(state.vassals).length}.`,
                    `Araştırılan Teknoloji: ${state.researchedTechs.length}/${TECH_NODES.length}.`
                ]
            };

            updateAllUI();
            saveGame(false);
            playSound('turn');

            if (p.stability <= 0 || p.treasury <= -1000) {
                state.gameOver = true;
                pauseRealTimeForModal();
                document.getElementById('gameover-title').textContent = p.treasury <= -1000 ? 'Ekonomik İflas!' : 'Hükümet Çöktü!';
                document.getElementById('gameover-desc').textContent = p.treasury <= -1000
                    ? `Hazine -1000 M$ eşiğini aştı (${p.treasury} M$). Devlet borçlarını ödeyemez hale geldi.`
                    : `İstikrar %0'a düştü ve ülkede yönetim krizi patlak verdi.`;
                document.getElementById('gameover-modal').classList.remove('hidden');
                return;
            }

            if (checkVictory()) return;

            if (showDecisionCard) {
                openRandomDecisionEvent();
            } else {
                openNewspaper();
            }
        }

        function buildDomesticNewsPageHTML() {
            const p = getPlayer();
            if (!p) return '';
            const capital = (p.capital || p.name + ' Başkenti');
            const m = state.monthIdx || 0;
            const seed = (state.turn * 7 + m * 3 + (p.name ? p.name.length : 1)) % 4;

            const trHolidays = ['Cumhuriyet Bayramı Coşkusu', '23 Nisan Ulusal Egemenlik Şöleni', '30 Ağustos Zafer Kutlamaları', 'Kültür & Gençlik Haftası'];
            const isTur = p.id === 'tur' || (p.name && p.name.toLowerCase().includes('türk'));

            const scenes = [
                {
                    kicker: isTur ? 'YURTTAN RENKLİ KARELER' : 'ULUSAL KUTLAMA',
                    title: isTur ? `${trHolidays[seed]} ${capital} Meydanlarını Doldurdu` : `${p.name} Ulusal Günü Coşkuyla Kutlandı`,
                    caption: isTur
                        ? `${p.flag} ${capital} ve çevre bölgelerde binlerce vatandaş ellerinde bayraklarla meydanlarda buluştu; havai fişek gösterileri geceyi aydınlattı.`
                        : `${p.flag} ${p.name} genelinde halk ulusal bayram törenlerinde bir araya geldi; başkentte resmi geçit töreni düzenlendi.`,
                    svg: `<svg viewBox="0 0 360 155" class="w-full h-auto block rounded-md border border-slate-400">
                        <defs><linearGradient id="npSky1" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#0f172a"/><stop offset="65%" stop-color="#1e3a5f"/><stop offset="100%" stop-color="#b45309"/></linearGradient></defs>
                        <rect width="360" height="155" fill="url(#npSky1)"/>
                        <circle cx="88" cy="40" r="2.2" fill="#fde047"/><circle cx="72" cy="28" r="1.8" fill="#fb7185"/><circle cx="104" cy="29" r="1.8" fill="#38bdf8"/><circle cx="88" cy="18" r="1.8" fill="#fde047"/><circle cx="64" cy="48" r="1.5" fill="#fef08a"/><circle cx="112" cy="49" r="1.5" fill="#fda4af"/>
                        <circle cx="272" cy="36" r="2.2" fill="#fde047"/><circle cx="254" cy="26" r="1.8" fill="#34d399"/><circle cx="290" cy="26" r="1.8" fill="#fbbf24"/><circle cx="272" cy="15" r="1.6" fill="#f87171"/>
                        <rect x="0" y="96" width="360" height="59" fill="#1e293b"/>
                        <path d="M120 96 L150 64 L180 54 L210 64 L240 96 Z" fill="#334155"/>
                        <rect x="172" y="34" width="16" height="24" fill="#475569"/>
                        <line x1="180" y1="14" x2="180" y2="34" stroke="#f8fafc" stroke-width="2"/>
                        <rect x="180" y="15" width="22" height="13" fill="#dc2626"/>
                        <path d="M10 120 Q90 105 180 112 Q270 104 350 120 L350 155 L10 155 Z" fill="#0f172a"/>
                        <g fill="#f8fafc" opacity="0.88">
                            <circle cx="42" cy="118" r="4"/><circle cx="64" cy="115" r="4"/><circle cx="88" cy="117" r="4"/><circle cx="114" cy="114" r="4"/><circle cx="142" cy="116" r="4"/><circle cx="170" cy="113" r="4"/><circle cx="196" cy="114" r="4"/><circle cx="226" cy="115" r="4"/><circle cx="256" cy="117" r="4"/><circle cx="288" cy="114" r="4"/><circle cx="318" cy="118" r="4"/>
                        </g>
                        <g fill="#dc2626">
                            <rect x="65" y="95" width="14" height="9"/><rect x="168" y="92" width="15" height="9"/><rect x="258" y="96" width="14" height="9"/>
                        </g>
                        <rect x="10" y="132" width="128" height="17" rx="3" fill="#000" opacity="0.58"/>
                        <text x="17" y="144" fill="#fef3c7" font-size="9.5" font-weight="bold">ARŞİV FOTO • ${MONTHS[m].toUpperCase()} ${state.year}</text>
                    </svg>`
                },
                {
                    kicker: 'DİPLOMATİK ZİRVE',
                    title: `${capital}'de Tarihi Liderler Görüşmesi`,
                    caption: `${p.flag} Üst düzey heyetlerin katıldığı toplantıda bölgesel güvenlik, ticaret ve ekonomik işbirliği için ortak bildiri imzalandı. Gazeteciler el sıkışma anını görüntüledi.`,
                    svg: `<svg viewBox="0 0 360 155" class="w-full h-auto block rounded-md border border-slate-400">
                        <rect width="360" height="155" fill="#d6d3d1"/>
                        <rect x="0" y="0" width="360" height="92" fill="#e7e5e4"/>
                        <rect x="18" y="14" width="60" height="58" fill="#1e3a8a" rx="2"/><rect x="282" y="14" width="60" height="58" fill="#991b1b" rx="2"/>
                        <rect x="112" y="18" width="136" height="44" rx="4" fill="#334155"/>
                        <text x="180" y="44" text-anchor="middle" fill="#fde68a" font-size="11" font-weight="bold">ZİRVE • ${state.year}</text>
                        <ellipse cx="144" cy="68" rx="13" ry="15" fill="#e0b08a"/><path d="M122 118 C124 88, 164 88, 166 118 Z" fill="#1e293b"/>
                        <ellipse cx="216" cy="68" rx="13" ry="15" fill="#d8a27a"/><path d="M194 118 C196 88, 236 88, 238 118 Z" fill="#334155"/>
                        <line x1="158" y1="96" x2="202" y2="96" stroke="#e0b08a" stroke-width="6" stroke-linecap="round"/>
                        <rect x="108" y="114" width="144" height="41" fill="#78350f"/>
                        <rect x="148" y="120" width="64" height="14" fill="#fef3c7" rx="2"/>
                        <circle cx="92" cy="40" r="8" fill="#fff" opacity="0.5"/><circle cx="272" cy="46" r="6" fill="#fff" opacity="0.45"/>
                        <rect x="10" y="132" width="145" height="17" rx="3" fill="#000" opacity="0.62"/>
                        <text x="17" y="144" fill="#fef3c7" font-size="9.5" font-weight="bold">BASIN FOTO • ${capital.toUpperCase()}</text>
                    </svg>`
                },
                {
                    kicker: 'EKONOMİ & ALTYAPI',
                    title: `${p.name}'de Dev Köprü ve Sanayi Tesisi Açılışı`,
                    caption: `${p.flag} Yeni ulaşım koridoru ve yüksek teknoloji üretim merkezi hizmete alındı; yetkililer yıllık ticaret hacminde ciddi artış bekliyor.`,
                    svg: `<svg viewBox="0 0 360 155" class="w-full h-auto block rounded-md border border-slate-400">
                        <defs><linearGradient id="npSky3" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#0284c7"/><stop offset="100%" stop-color="#bae6fd"/></linearGradient></defs>
                        <rect width="360" height="155" fill="url(#npSky3)"/>
                        <rect x="0" y="108" width="360" height="47" fill="#0369a1"/>
                        <rect x="92" y="34" width="12" height="84" fill="#f8fafc"/><rect x="256" y="34" width="12" height="84" fill="#f8fafc"/>
                        <path d="M0 98 Q98 44 180 94 Q262 44 360 98" stroke="#e2e8f0" stroke-width="2.6" fill="none"/>
                        <rect x="0" y="96" width="360" height="8" fill="#334155"/>
                        <rect x="12" y="64" width="46" height="32" fill="#475569"/><rect x="28" y="48" width="8" height="16" fill="#64748b"/>
                        <circle cx="32" cy="40" r="6" fill="#fff" opacity="0.65"/><circle cx="38" cy="31" r="7" fill="#fff" opacity="0.45"/>
                        <path d="M135 124 L225 124" stroke="#dc2626" stroke-width="5"/>
                        <rect x="10" y="132" width="150" height="17" rx="3" fill="#000" opacity="0.58"/>
                        <text x="17" y="144" fill="#fef3c7" font-size="9.5" font-weight="bold">SAHA FOTO • AÇILIŞ TÖRENİ</text>
                    </svg>`
                },
                {
                    kicker: 'KÜLTÜR & TOPLUM',
                    title: `${capital} Kültür ve Sanat Festivali Başladı`,
                    caption: `${p.flag} Halk oyunları, konserler ve geleneksel mutfak stantları yerli ve yabancı ziyaretçilerden yoğun ilgi gördü. İstikrar ve moral yükselişte.`,
                    svg: `<svg viewBox="0 0 360 155" class="w-full h-auto block rounded-md border border-slate-400">
                        <defs><linearGradient id="npSky4" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#312e81"/><stop offset="65%" stop-color="#7c2d12"/><stop offset="100%" stop-color="#f59e0b"/></linearGradient></defs>
                        <rect width="360" height="155" fill="url(#npSky4)"/>
                        <path d="M0 30 Q180 65 360 30" stroke="#fef3c7" stroke-width="1.5" fill="none"/>
                        <circle cx="52" cy="42" r="7" fill="#fde047"/><circle cx="116" cy="50" r="7" fill="#fb7185"/><circle cx="180" cy="53" r="7" fill="#34d399"/><circle cx="244" cy="50" r="7" fill="#38bdf8"/><circle cx="308" cy="42" r="7" fill="#fbbf24"/>
                        <rect x="0" y="102" width="360" height="53" fill="#1c1917"/>
                        <rect x="34" y="76" width="54" height="26" fill="#991b1b"/><path d="M28 76 L61 60 L94 76 Z" fill="#fef3c7"/>
                        <rect x="150" y="72" width="60" height="30" fill="#1e3a8a"/><path d="M144 72 L180 56 L216 72 Z" fill="#fde68a"/>
                        <rect x="272" y="76" width="54" height="26" fill="#065f46"/><path d="M266 76 L299 60 L332 76 Z" fill="#fef3c7"/>
                        <rect x="10" y="132" width="152" height="17" rx="3" fill="#000" opacity="0.58"/>
                        <text x="17" y="144" fill="#fef3c7" font-size="9.5" font-weight="bold">KÜLTÜR • ${MONTHS[m].toUpperCase()} ${state.year}</text>
                    </svg>`
                }
            ];
            const main = scenes[seed];
            const side = scenes[(seed + 1) % 4];
            return `
                <div class="space-y-3">
                    <div class="flex items-center justify-between border-b-2 border-slate-800 pb-1">
                        <h3 class="font-serif-news text-lg sm:text-xl font-black text-slate-900">4. SAYFA: ÜLKE İÇİ &amp; FOTOĞRAF</h3>
                        <span class="text-[10px] font-bold uppercase tracking-wider px-2 py-0.5 bg-slate-900 text-amber-300 rounded">${p.flag} ${p.name}</span>
                    </div>
                    <article class="bg-[#fbf8f1] border border-slate-400 rounded-lg p-3 shadow-sm space-y-2">
                        <div class="text-[10px] font-black tracking-widest text-rose-800 uppercase">${main.kicker}</div>
                        <h4 class="font-serif-news text-base sm:text-lg font-bold text-slate-900 leading-snug">${main.title}</h4>
                        ${main.svg}
                        <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${main.caption}</p>
                    </article>
                    <article class="bg-[#fbf8f1] border border-slate-400 rounded-lg p-2.5 flex items-center gap-3">
                        <div class="w-28 shrink-0">${side.svg}</div>
                        <div class="min-w-0">
                            <div class="text-[9px] font-black tracking-widest text-slate-600 uppercase">${side.kicker}</div>
                            <h5 class="font-serif-news text-sm font-bold text-slate-900 leading-snug">${side.title}</h5>
                            <p class="text-[11px] text-slate-700 line-clamp-2 mt-0.5">${side.caption}</p>
                        </div>
                    </article>
                </div>
            `;
        }

        function openNewspaper() {
            pauseRealTimeForModal();
            document.getElementById('news-edition').textContent = `Sayı #${state.turn}`;
            document.getElementById('news-date').textContent = `${MONTHS[state.monthIdx]} ${state.year}`;
            setNewsPage(1);
            const modal = document.getElementById('newspaper-modal'), card = document.getElementById('newspaper-card');
            modal.classList.remove('hidden');
            card.classList.remove('animate-newspaper'); void card.offsetWidth;
            if (document.getElementById('set-anim').checked) card.classList.add('animate-newspaper');
            playSound('news_type');
        }

        function setNewsPage(n) {
            state.currentNewsPage = n;
            [1, 2, 3, 4].forEach(i => { const tb = document.getElementById(`news-tab-${i}`); if (tb) tb.className = i === n ? 'px-2.5 py-1.5 rounded text-[11px] font-bold bg-slate-900 text-white cursor-pointer' : 'px-2.5 py-1.5 rounded text-[11px] font-bold bg-slate-300 text-slate-900 cursor-pointer'; });
            if (n === 4) {
                document.getElementById('news-page-content').innerHTML = buildDomesticNewsPageHTML();
                return;
            }
            const titles = { 1: 'MANŞET VE BÜYÜK OLAYLAR', 2: 'EKONOMİ, KRİZLER VE AFETLER', 3: 'ASKERİ VE DİPLOMASİ' };
            document.getElementById('news-page-content').innerHTML = `<h3 class="font-serif-news text-xl font-bold border-b border-slate-400 pb-1 text-slate-900">${titles[n]}</h3><ul class="space-y-3 text-sm leading-relaxed list-disc pl-5">${(state.news[`page${n}`] || []).map(x => `<li>${x}</li>`).join('')}</ul>`;
        }
        function prevNewsPage() { playSound('news_type'); setNewsPage(state.currentNewsPage > 1 ? state.currentNewsPage - 1 : 4); }
        function nextNewsPage() { playSound('news_type'); setNewsPage(state.currentNewsPage < 4 ? state.currentNewsPage + 1 : 1); }

        function closeModal(id) {
            const el = document.getElementById(id);
            if (el) el.classList.add('hidden');
            if (id === 'newspaper-modal') {
                const badge = document.getElementById('rail-news-badge');
                if (badge) badge.classList.add('hidden');
            }
        }
        function backdropClose(e, id) { if (e.target.id === id) closeModal(id); }

        function showToast(msg, type = 'info') {
            const c = document.getElementById('toast-container'), el = document.createElement('div');
            const map = { success: 'bg-emerald-900/95 border-emerald-500 text-emerald-100', error: 'bg-rose-900/95 border-rose-500 text-rose-100', warn: 'bg-amber-900/95 border-amber-500 text-amber-100', info: 'bg-slate-800/95 border-slate-600 text-slate-100' };
            el.className = `px-4 py-2 rounded-xl border text-xs font-semibold shadow-2xl ${map[type]}`;
            el.textContent = msg; c.appendChild(el);
            setTimeout(() => el.remove(), 3200);
        }

        window.addEventListener('keydown', e => {
            if (e.key === 'Escape') {
                ['save-modal', 'budget-modal', 'tech-modal', 'newspaper-modal', 'peace-modal', 'leaderboard-modal', 'timeline-modal', 'provinces-modal', 'cephe-help-modal', 'recruit-modal', 'inbox-modal'].forEach(closeModal);
                const _mmp = document.getElementById('map-mode-popover'); if (_mmp) _mmp.classList.add('hidden');
                document.getElementById('settings-dropdown').classList.add('hidden');
            }
            if (!document.getElementById('newspaper-modal').classList.contains('hidden')) {
                if (e.key === 'ArrowRight') nextNewsPage();
                if (e.key === 'ArrowLeft') prevNewsPage();
            }
        });

        window.onload = () => {
            renderCountrySelect();
            checkSavedGame();
            initPanZoom();
        };

        // ============================================================
        // === CEPHE: 60 FPS AKICI HAREKET & SINIR BİTİŞİK SAVAŞ MOTORU ===
        // ============================================================
        let selectedDivisionIds = [];
        let cepheRafId = null;
        let lastRafTime = 0;
        let dayAccumSec = 0;
        let combatAccumSec = 0;
        let cepheTickCounter = 0;
        let cepheBattles = {}; // key: `${attackerId}_${defenderId}`
        let cepheDmgFx = [];
        let unitDomCache = {}; // id -> { g, arrow }

        function toggleSettingsDropdown(ev) {
            if (ev) ev.stopPropagation();
            const dd = document.getElementById('settings-dropdown');
            const root = document.getElementById('game-root');
            if (!dd) return;
            dd.classList.toggle('hidden');
            if (!dd.classList.contains('hidden')) {
                const btn = document.getElementById('settings-btn');
                if (btn && root) {
                    const r = toGameRootRect(btn, root);
                    const rw = root.clientWidth || window.innerWidth;
                    const rh = root.clientHeight || window.innerHeight;
                    dd.style.top = Math.max(8, Math.min(rh - 290, r.top)) + 'px';
                    dd.style.right = Math.max(8, (rw - r.left) + 8) + 'px';
                }
            }
        }
        function openCepheHelp() {
            document.getElementById('cephe-help-modal').classList.remove('hidden');
        }
        function toggleOrdularPanel() {
            const p = document.getElementById('ordular-panel');
            const b = document.getElementById('rail-btn-ordular');
            if (!p) return;
            const willHide = !p.classList.contains('hidden');
            p.classList.toggle('hidden');
            if (b) {
                b.className = willHide
                    ? 'pointer-events-auto w-9 h-9 rounded-lg bronze-btn flex items-center justify-center text-base cursor-pointer'
                    : 'pointer-events-auto w-9 h-9 rounded-lg bronze-btn-active border flex items-center justify-center text-base cursor-pointer';
            }
        }
        function toggleMapModePopover() {
            document.getElementById('map-mode-popover').classList.toggle('hidden');
        }
        function closeSidePanel() {
            document.getElementById('side-panel-drawer').classList.add('hidden');
        }
        function openSidePanel() {
            document.getElementById('side-panel-drawer').classList.remove('hidden');
        }
        function returnToCountrySelect() {
            stopRealTimeLoop();
            document.getElementById('country-select-screen').classList.remove('hidden');
            document.getElementById('settings-dropdown').classList.add('hidden');
        }

        function buildDivisionsForCountry(c) {
            const totalArmy = Math.max(10, Math.round(c.army || 20));
            const count = c.id === state.playerId
                ? Math.max(4, Math.min(8, Math.round(totalArmy / 28)))
                : Math.max(2, Math.min(5, Math.round(totalArmy / 40)));
            const perDiv = Math.max(5, Math.round(totalArmy / count));
            const divs = [];
            for (let i = 0; i < count; i++) {
                const angle = (i / count) * Math.PI * 2;
                const radius = 14 + (i % 2) * 8;
                const isArm = (totalArmy >= 100 && i === count - 1);
                divs.push({
                    id: `div_${c.id}_${i + 1}`,
                    ownerId: c.id,
                    name: isArm ? `1. Zırhlı T.` : `${i + 1}. Piyade T.`,
                    kind: isArm ? 'arm' : 'inf',
                    strength: perDiv,
                    maxStrength: perDiv,
                    hp: 100,
                    x: +(c.cx + Math.cos(angle) * radius).toFixed(1),
                    y: +(c.cy + Math.sin(angle) * radius).toFixed(1),
                    targetX: null,
                    targetY: null,
                    targetCountryId: null,
                    targetProvId: null,
                    status: 'front'
                });
            }
            return divs;
        }

        function ensureDivisions() {
            if (!state.divisions || state.divisions.length === 0) {
                state.divisions = [];
                if (!state.trainingQueue) state.trainingQueue = [];
                COUNTRIES.forEach(c => {
                    if (state.annexed && state.annexed[c.id]) return;
                    state.divisions.push(...buildDivisionsForCountry(c));
                });
            }
        }

        function getPlayerDivisions() {
            ensureDivisions();
            return state.divisions.filter(d => d.ownerId === state.playerId && d.strength > 0);
        }

        function toggleDivisionSelect(divId, ev) {
            // Tümen seçme kaldırıldı: birlikler tamamen otomatik savaşır.
        }

        function selectAllDivisions() {
            selectedDivisionIds = getPlayerDivisions().map(d => d.id);
            playSound('click');
            updateCepheBanner();
            renderOrdularPanel();
            renderCepheLayer(true);
        }

        function clearDivisionSelection() {
            selectedDivisionIds = [];
            updateCepheBanner();
            renderOrdularPanel();
            renderCepheLayer(true);
        }

        function focusOnDivision(divId, ev) {
            if (ev) ev.stopPropagation();
            const d = state.divisions.find(x => x.id === divId);
            const svg = document.getElementById('map-svg');
            if (!d || !svg) return;
            const vbAttr = (svg.getAttribute('viewBox') || '-760 -520 1820 1120').split(/\s+/).map(Number);
            const centerX = vbAttr[0] + vbAttr[2] / 2;
            const centerY = vbAttr[1] + vbAttr[3] / 2;
            const rect = svg.getBoundingClientRect();
            const scalePx = Math.min(rect.width / vbAttr[2], rect.height / vbAttr[3]);
            mapTransform.scale = Math.max(mapTransform.scale, 1.45);
            mapTransform.x = (centerX - d.x) * scalePx * mapTransform.scale;
            mapTransform.y = (centerY - d.y) * scalePx * mapTransform.scale;
            applyMapTransform();
            playSound('click');
        }

        function updateCepheBanner() {
            const banner = document.getElementById('cephe-active-banner');
            const text = document.getElementById('cephe-banner-text');
            if (!banner || !text) return;
            if (selectedDivisionIds.length > 0) {
                banner.classList.remove('hidden');
                text.textContent = `${selectedDivisionIds.length} tümen seçili • Hedef düşman ülkeye tıkla`;
            } else {
                banner.classList.add('hidden');
            }
        }

        // SINIR BİTİŞİKLİK MOTORU:
        // Her zaman saldırganın mevcut sınırına (ve varsa son ele geçirilen eyalete)
        // EN YAKIN düşman eyaletini seçer. Ayrı ayrı bölgelerden atlamayı engeller!
        function pickFrontierProvince(defenderId, attackerId) {
            const enemyProvs = getOwnedProvinces(defenderId);
            if (enemyProvs.length === 0) return null;
            if (enemyProvs.length === 1) return enemyProvs[0];

            const myProvs = getOwnedProvinces(attackerId);
            const frontKey = `${attackerId}_${defenderId}`;
            const lastCap = lastCapturedByFront[frontKey];

            // Saldırganın sınırındaki en yakın düşman eyaletlerini puanla:
            // 1) Kendi topraklarımıza olan minimum mesafe (asıl sınır ölçütü)
            // 2) Eğer bu cephede yakın zamanda bir eyalet aldıysak ona olan yakınlık (hat kopmasın!)
            // 3) Başkentten önce sınır eyaletlerine öncelik (küçük ceza)
            let best = null;
            let bestScore = Infinity;

            for (let i = 0; i < enemyProvs.length; i++) {
                const ep = enemyProvs[i];
                const ex = ep.x ?? 0;
                const ey = ep.y ?? 0;

                const borderCrossing = (typeof getSharedBorderCrossing === 'function') ? getSharedBorderCrossing(attackerId, defenderId) : null;
                let minHomeDist = Infinity;
                if (borderCrossing) {
                    minHomeDist = Math.hypot(ex - borderCrossing.x, ey - borderCrossing.y);
                } else if (myProvs.length > 0) {
                    for (let j = 0; j < myProvs.length; j++) {
                        const mp = myProvs[j];
                        const d = Math.hypot(ex - (mp.x ?? 0), ey - (mp.y ?? 0));
                        if (d < minHomeDist) minHomeDist = d;
                    }
                } else {
                    const ac = getCountry(attackerId);
                    minHomeDist = Math.hypot(ex - (ac ? ac.cx : 0), ey - (ac ? ac.cy : 0));
                }

                let contiguityBias = 0;
                if (lastCap) {
                    const dLast = Math.hypot(ex - lastCap.x, ey - lastCap.y);
                    contiguityBias = dLast * 0.65;
                }

                const capPenalty = (ep.type === 'cap' && enemyProvs.length > 2) ? 32 : 0;
                const score = minHomeDist + contiguityBias + capPenalty;

                if (score < bestScore) {
                    bestScore = score;
                    best = ep;
                }
            }
            return best || enemyProvs[0];
        }

        function getClosestHomePoint(attackerId, tx, ty) {
            const myProvs = getOwnedProvinces(attackerId);
            if (myProvs.length > 0) {
                let best = myProvs[0];
                let bestD = Infinity;
                for (let i = 0; i < myProvs.length; i++) {
                    const mp = myProvs[i];
                    const d = Math.hypot((mp.x ?? 0) - tx, (mp.y ?? 0) - ty);
                    if (d < bestD) { bestD = d; best = mp; }
                }
                return { x: best.x ?? 0, y: best.y ?? 0 };
            }
            const ac = getCountry(attackerId);
            return { x: ac ? ac.cx : tx, y: ac ? ac.cy : ty };
        }

        function hasLandBorder(attackerId, defenderId) {
            if (attackerId === defenderId) return true;
            const attSet = new Set([attackerId]);
            Object.entries(state.annexed || {}).forEach(([cid, lord]) => { if (lord === attackerId) attSet.add(cid); });
            const defSet = new Set([defenderId]);
            Object.entries(state.annexed || {}).forEach(([cid, lord]) => { if (lord === defenderId) defSet.add(cid); });
            for (const a of attSet) {
                const nbs = LAND_NEIGHBORS[a] || [];
                for (const d of defSet) {
                    if (nbs.includes(d)) return true;
                }
            }
            return false;
        }

        function canAdvanceToCountry(attackerId, defenderId) {
            if (hasLandBorder(attackerId, defenderId)) return { ok: true, mode: 'land' };
            const wk = pairKey(attackerId, defenderId);
            if (navalWinners[wk] === attackerId) return { ok: true, mode: 'amphib' };
            return { ok: false, mode: 'sea_blocked' };
        }

        function getSharedBorderCrossing(attackerId, defenderId) {
            const attSet = [attackerId];
            Object.entries(state.annexed || {}).forEach(([cid, lord]) => { if (lord === attackerId) attSet.push(cid); });
            const defSet = [defenderId];
            Object.entries(state.annexed || {}).forEach(([cid, lord]) => { if (lord === defenderId) defSet.push(cid); });
            for (const a of attSet) {
                for (const d of defSet) {
                    const key = pairKey(a, d);
                    if (BORDER_CROSSINGS[key]) return BORDER_CROSSINGS[key];
                }
            }
            return null;
        }

        function assignDivisionsToFrontier(divs, attackerId, defenderId) {
            if (!divs || divs.length === 0) return null;
            const access = canAdvanceToCountry(attackerId, defenderId);
            if (!access.ok) {
                if (attackerId === state.playerId) {
                    showToast('⚓ Kara sınırı yok! Önce gemiler deniz savaşını kazanmalı (deniz üstünlüğü gerekiyor).', 'warn');
                }
                return null;
            }
            const targetProv = pickFrontierProvince(defenderId, attackerId);
            if (!targetProv) return null;
            const defC = getCountry(defenderId);
            const txBase = targetProv.x ?? (defC ? defC.cx : 0);
            const tyBase = targetProv.y ?? (defC ? defC.cy : 0);
            const borderPt = access.mode === 'land' ? getSharedBorderCrossing(attackerId, defenderId) : null;
            const homePt = borderPt || getClosestHomePoint(attackerId, txBase, tyBase);
            const ang = Math.atan2(tyBase - homePt.y, txBase - homePt.x);

            divs.forEach((d, idx) => {
                // Dar, gerçekçi sınır kümesi: tümenler asla kıtalar arası uzun çizgi oluşturmaz!
                const cols = Math.min(5, Math.max(1, divs.length));
                const colIdx = (idx % cols) - (cols - 1) / 2;
                const rowIdx = Math.floor(idx / cols);
                const spread = Math.max(-4.5, Math.min(4.5, colIdx * 2.1));
                const depth = 3.2 + Math.min(3, rowIdx) * 2.2;
                d.targetCountryId = defenderId;
                d.targetProvId = targetProv.id;
                d.targetX = +(txBase - Math.cos(ang) * depth + (-Math.sin(ang) * spread)).toFixed(1);
                d.targetY = +(tyBase - Math.sin(ang) * depth + (Math.cos(ang) * spread)).toFixed(1);
                if (borderPt) {
                    const distToBorder = Math.hypot(d.x - borderPt.x, d.y - borderPt.y);
                    const distToTarget = Math.hypot(d.x - d.targetX, d.y - d.targetY);
                    if (distToBorder > 8 && distToTarget > distToBorder * 0.7) {
                        d.wpX = +(borderPt.x + (-Math.sin(ang) * spread * 0.5)).toFixed(1);
                        d.wpY = +(borderPt.y + (Math.cos(ang) * spread * 0.5)).toFixed(1);
                    } else {
                        d.wpX = null; d.wpY = null;
                    }
                } else {
                    d.wpX = null; d.wpY = null;
                }
                d.status = Math.hypot(d.targetX - d.x, d.targetY - d.y) > 4.5 ? 'moving' : 'attacking';
            });
            cepheStaticDirty = true;
            return targetProv;
        }

        function autoDeployArmyToFront(attackerId, defenderId) {
            const attDivs = state.divisions.filter(d => d.ownerId === attackerId && d.strength > 0);
            return assignDivisionsToFrontier(attDivs, attackerId, defenderId);
        }

        function commandAllToWar(targetId) {
            const p = getPlayer();
            const access = canAdvanceToCountry(p.id, targetId);
            if (!access.ok) {
                showToast('⚓ Kara sınırı yok! Gemilerin deniz savaşını kazanana kadar kara ordusu geçemez.', 'warn');
                if (!state.rtRunning) toggleRealTime();
                syncNavalAndUavUnits();
                return;
            }
            const res = autoDeployArmyToFront(p.id, targetId);
            if (res) {
                playSound('war');
                showToast(`🏹 Tüm ordu ${res.name} ${access.mode === 'amphib' ? 'çıkarma noktasına' : 'kara sınır hattına'} sürüldü!`, 'info');
                if (!state.rtRunning) toggleRealTime();
                renderOrdularPanel();
                renderCepheLayer(true);
            }
        }

        function commandDivisionsToCountry(targetId) {
            const p = getPlayer();
            if (!targetId || targetId === p.id) return false;
            const target = getCountry(targetId);
            if (!target) return false;
            const k = pairKey(p.id, targetId);
            if (!state.wars[k]) {
                showToast(`ℹ️ ${target.name} ile savaşta değilsin! Önce sağ panelden savaş ilan et.`, 'info');
                return false;
            }
            const activeDivs = selectedDivisionIds
                .map(did => state.divisions.find(x => x.id === did && x.ownerId === p.id && x.strength > 0))
                .filter(Boolean);
            if (activeDivs.length === 0) return false;

            const nextProv = assignDivisionsToFrontier(activeDivs, p.id, targetId);
            if (!nextProv) return false;

            playSound('war');
            showToast(`🏹 ${activeDivs.length} tümen → ${nextProv.name} (${target.name}) sınır hattına sürüldü!`, 'info');
            if (!state.rtRunning) toggleRealTime();
            renderOrdularPanel();
            renderCepheLayer(true);
            return true;
        }

        function renderOrdularPanel() {
            ensureDivisions();
            const listEl = document.getElementById('ordular-list');
            const subEl = document.getElementById('ordular-subtitle');
            if (!listEl || !subEl) return;
            const divs = getPlayerDivisions();
            const totalStr = divs.reduce((s, d) => s + d.strength, 0);
            subEl.textContent = `${divs.length} tümen · 👥 ${totalStr}K`;
            if (divs.length === 0) {
                listEl.innerHTML = '<div class="text-center text-stone-400 text-xs py-6">Aktif tümen yok. Yeni tümen kur!</div>';
                return;
            }
            listEl.innerHTML = divs.map(d => {
                const sel = selectedDivisionIds.includes(d.id);
                const stText = d.status === 'moving' ? '→ Yolda' : (d.status === 'attacking' ? '⚔ Saldırıda' : '🛡 Cephede');
                const stColor = d.status === 'moving' ? 'text-amber-300' : (d.status === 'attacking' ? 'text-rose-300' : 'text-stone-300');
                const hpPct = Math.max(8, Math.min(100, Math.round((d.strength / Math.max(1, d.maxStrength)) * 100)));
                const barCol = hpPct >= 65 ? 'bg-emerald-500' : (hpPct >= 35 ? 'bg-amber-500' : 'bg-rose-500');
                return `
                <div onclick="toggleDivisionSelect('${d.id}', event)" class="div-card ${sel ? 'div-card-selected' : ''} rounded-lg p-2 cursor-pointer select-none">
                    <div class="flex items-center justify-between gap-2">
                        <div class="flex items-center gap-2 min-w-0">
                            <span class="w-6 h-6 rounded bg-stone-900 border border-stone-700 flex items-center justify-center text-xs shrink-0">${(UNIT_TYPES[d.kind] || UNIT_TYPES.inf).icon}</span>
                            <div class="min-w-0">
                                <div class="text-xs font-extrabold text-stone-100 truncate">${d.name}</div>
                                <div class="text-[10px] flex items-center gap-1.5 mt-0.5">
                                    <span class="text-sky-300 font-bold">👥${d.strength}</span>
                                    <span class="${stColor}">${stText}</span>
                                </div>
                            </div>
                        </div>
                        <div class="flex items-center gap-1 shrink-0">
                            ${d.strength < d.maxStrength ? `<button onclick="reinforceDivision('${d.id}', event)" title="Takviye Et (25 M$)" class="w-6 h-6 rounded bg-emerald-800/80 hover:bg-emerald-700 border border-emerald-500/50 flex items-center justify-center text-[11px] cursor-pointer">➕</button>` : ''}
                            <button onclick="focusOnDivision('${d.id}', event)" title="Haritada Göster" class="w-6 h-6 rounded bg-stone-800 hover:bg-stone-700 border border-stone-600/60 flex items-center justify-center text-[11px] cursor-pointer">📍</button>
                            <button onclick="disbandDivision('${d.id}', event)" title="Dağıt (+20 M$)" class="w-6 h-6 rounded bg-stone-900 hover:bg-rose-900/70 border border-stone-700 flex items-center justify-center text-[10px] cursor-pointer">✕</button>
                        </div>
                    </div>
                    <div class="w-full h-1 bg-stone-950 rounded-full overflow-hidden mt-1.5">
                        <div class="h-full ${barCol} transition-all" style="width:${hpPct}%"></div>
                    </div>
                </div>`;
            }).join('');
            lastOrdularRender = performance.now();
        }

        function spawnDmgText(x, y, text, color) {
            cepheDmgFx.push({ x, y, text, color, born: performance.now() });
            if (cepheDmgFx.length > 14) cepheDmgFx.shift();
        }

        function renderOccupationLayer() {
            const occLayer = document.getElementById('occupation-layer');
            if (!occLayer) return;
            occupationDirty = false;
            // Ülkeler savaş bitmeden ve ilhak edilmeden renk değiştirmez!
            occLayer.innerHTML = '';
            return;

            let svg = '';
            const occupiedByOrigin = {};
            Object.keys(state.provinces).forEach(origId => {
                const origCountry = getCountry(origId);
                if (!origCountry || (state.annexed && state.annexed[origId])) return;
                const foreignProvs = state.provinces[origId].filter(pr => pr.ownerId !== origId);
                if (foreignProvs.length > 0) {
                    occupiedByOrigin[origId] = { country: origCountry, provs: foreignProvs };
                }
            });

            Object.values(occupiedByOrigin).forEach(({ country, provs }) => {
                const clipId = `occ-clip-${country.id}`;
                svg += `<defs><clipPath id="${clipId}"><path d="${country.path}"/></clipPath></defs>`;
                svg += `<g clip-path="url(#${clipId})">`;
                provs.forEach(pr => {
                    const owner = getCountry(pr.ownerId);
                    if (!owner) return;
                    const px = pr.x ?? country.cx;
                    const py = pr.y ?? country.cy;
                    const rad = 26 + (pr.popShare || 0.1) * 90;
                    svg += `<circle cx="${px}" cy="${py}" r="${rad}" fill="${owner.color}" fill-opacity="0.72" stroke="#facc15" stroke-width="1.6" stroke-dasharray="4 3"/>`;
                });
                svg += `</g>`;
                provs.forEach(pr => {
                    const owner = getCountry(pr.ownerId);
                    const px = pr.x ?? country.cx;
                    const py = pr.y ?? country.cy;
                    svg += `<g transform="translate(${px}, ${py})">
                        <circle r="3.2" fill="${owner ? owner.color : '#22c55e'}" stroke="#fef08a" stroke-width="1"/>
                        <text text-anchor="middle" y="-6" fill="#fef08a" font-size="6.2" font-weight="800" stroke="#09090b" stroke-width="1.8" paint-order="stroke">${pr.name}</text>
                    </g>`;
                });
            });

            occLayer.innerHTML = svg;
        }

        // Hızlı DOM güncellemesi: hareket sırasında innerHTML YENİDEN OLUŞTURULMAZ!
        function updateDivisionTransformsFast() {
            const pId = state.playerId;
            for (let i = 0; i < state.divisions.length; i++) {
                const d = state.divisions[i];
                const entry = unitDomCache[d.id];
                if (!entry) continue;
                if (entry.g) {
                    entry.g.setAttribute('transform', `translate(${d.x.toFixed(1)}, ${d.y.toFixed(1)})`);
                }
                if (entry.arrow && d.targetX !== null && d.targetY !== null && (d.status === 'moving' || d.status === 'attacking')) {
                    const mx = (d.x + d.targetX) / 2;
                    const my = (d.y + d.targetY) / 2 - 7;
                    entry.arrow.setAttribute('d', `M ${d.x.toFixed(1)} ${d.y.toFixed(1)} Q ${mx.toFixed(1)} ${my.toFixed(1)} ${d.targetX} ${d.targetY}`);
                    if (entry.head) {
                        const ang = Math.atan2(d.targetY - my, d.targetX - mx) * 180 / Math.PI;
                        entry.head.setAttribute('transform', `translate(${d.targetX}, ${d.targetY}) rotate(${ang.toFixed(1)})`);
                    }
                }
            }
        }

        function renderCepheLayer(forceRebuild = false) {
            ensureDivisions();
            if (occupationDirty) renderOccupationLayer();

            const provLayer = document.getElementById('cephe-prov-targets');
            const arrowLayer = document.getElementById('cephe-arrows');
            const battleLayer = document.getElementById('cephe-battles');
            const unitLayer = document.getElementById('cephe-units');
            const fxLayer = document.getElementById('cephe-fx-layer');
            if (!unitLayer) return;

            if (forceRebuild || cepheStaticDirty) {
                cepheStaticDirty = false;
                if (provLayer) {
                    provLayer.innerHTML = '';
                    let pSvg = '';
                    if (false) {
                    Object.keys(state.wars).forEach(wk => {
                        const war = state.wars[wk];
                        if (!pairHas(wk, state.playerId)) return;
                        const enemyId = war.attacker === state.playerId ? war.defender : war.attacker;
                        getOwnedProvinces(enemyId).forEach(pr => {
                            if (pr.x === undefined || pr.y === undefined) return;
                            const isCap = pr.type === 'cap';
                            pSvg += `<g transform="translate(${pr.x}, ${pr.y})">
                                <circle r="${isCap ? 4.5 : 3}" fill="${isCap ? '#fbbf24' : '#ef4444'}" fill-opacity="0.7" stroke="#09090b" stroke-width="0.9"/>
                                <text text-anchor="middle" y="${isCap ? -7 : -5}" fill="${isCap ? '#fde68a' : '#fca5a5'}" font-size="5.6" font-weight="700" stroke="#09090b" stroke-width="1.5" paint-order="stroke">${pr.name}</text>
                            </g>`;
                        });
                    });
                    }
                }

                let aSvg = '';
                let uSvg = '';
                unitDomCache = {};

                state.divisions.forEach(d => {
                    if (d.strength <= 0) return;
                    const isPlayer = d.ownerId === state.playerId;
                    const isSel = selectedDivisionIds.includes(d.id);
                    const owner = getCountry(d.ownerId);
                    if (!owner) return;
                    const atWarWithP = !isPlayer && !!state.wars[pairKey(state.playerId, d.ownerId)];
                    const isAllyHelping = !isPlayer && !!state.alliances[pairKey(state.playerId, d.ownerId)] && Object.keys(state.wars).some(wk => pairHas(wk, d.ownerId));
                    if (!isPlayer && !atWarWithP && !isAllyHelping && d.ownerId !== state.selectedId) return;

                    if (d.targetX !== null && d.targetY !== null && (d.status === 'moving' || d.status === 'attacking')) {
                        const mx = (d.x + d.targetX) / 2;
                        const my = (d.y + d.targetY) / 2 - 7;
                        const col = d.status === 'attacking' ? '#ef4444' : (isPlayer ? '#facc15' : '#fb923c');
                        const ang = Math.atan2(d.targetY - my, d.targetX - mx) * 180 / Math.PI;
                        aSvg += `<path data-arrow="${d.id}" d="M ${d.x} ${d.y} Q ${mx} ${my} ${d.targetX} ${d.targetY}" fill="none" stroke="${col}" stroke-width="${isPlayer ? 0.65 : 0.5}" stroke-dasharray="2.0 1.6" stroke-linecap="round" class="cephe-arrow-anim" opacity="0.88"/>`;
                        aSvg += `<polygon data-head="${d.id}" points="0,-1.0 2.2,0 0,1.0" fill="${col}" transform="translate(${d.targetX}, ${d.targetY}) rotate(${ang})"/>`;
                    }

                    const fill = isPlayer ? '#2563eb' : (atWarWithP ? '#dc2626' : '#475569');
                    const stroke = '#f8fafc';
                    const symbol = d.kind === 'arm'
                        ? '<ellipse cx="0" cy="0" rx="1.6" ry="0.85" fill="none" stroke="#fff" stroke-width="0.35"/>'
                        : d.kind === 'art'
                            ? '<circle cx="0" cy="0" r="0.75" fill="#fff"/>'
                            : d.kind === 'spec'
                                ? '<polygon points="0,-1.1 1.0,0.85 -1.0,0.85" fill="#fde047"/>'
                                : '<line x1="-2.3" y1="-1.5" x2="2.3" y2="1.5" stroke="#fff" stroke-width="0.35"/><line x1="2.3" y1="-1.5" x2="-2.3" y2="1.5" stroke="#fff" stroke-width="0.35"/>';

                    uSvg += `<g data-div="${d.id}" transform="translate(${d.x}, ${d.y})" class="div-unit-g" pointer-events="none">
                        <rect x="-2.6" y="-1.8" width="5.2" height="3.6" rx="0.5" fill="${fill}" stroke="${stroke}" stroke-width="0.35"/>
                        ${symbol}
                        <text data-str="${d.id}" text-anchor="middle" y="4.3" fill="#fff" font-size="2.3" font-weight="800" stroke="#09090b" stroke-width="0.55" paint-order="stroke">${d.strength}</text>
                    </g>`;
                });

                if (arrowLayer) arrowLayer.innerHTML = aSvg;
                unitLayer.innerHTML = uSvg;

                unitLayer.querySelectorAll('g[data-div]').forEach(el => {
                    const id = el.getAttribute('data-div');
                    unitDomCache[id] = {
                        g: el,
                        strEl: el.querySelector(`text[data-str="${id}"]`),
                        arrow: arrowLayer ? arrowLayer.querySelector(`path[data-arrow="${id}"]`) : null,
                        head: arrowLayer ? arrowLayer.querySelector(`polygon[data-head="${id}"]`) : null
                    };
                });
            }

            if (battleLayer) {
                let bSvg = '';
                Object.values(cepheBattles).forEach(b => {
                    const bg = b.chance >= 60 ? '#16a34a' : (b.chance >= 40 ? '#d97706' : '#dc2626');
                    // Legacy SVG battle bubble superseded by crisp Canvas2D Cephe countdown circle
                    if (false) bSvg += `<g transform="translate(${b.x}, ${b.y})" opacity="0.88" pointer-events="none">
                        <circle r="6.2" fill="none" stroke="${bg}" stroke-width="0.55" class="cephe-pulse-ring"/>
                        <circle r="3.8" fill="${bg}" stroke="#fef3c7" stroke-width="0.5"/>
                        <text text-anchor="middle" y="1.15" fill="#fff" font-size="2.9" font-weight="900" font-family="Inter,sans-serif">${b.chance}</text>
                        <rect x="-9" y="4.8" width="18" height="1.5" rx="0.75" fill="#1c1917" stroke="#57534e" stroke-width="0.2"/>
                        <rect x="-9" y="4.8" width="${Math.max(1, Math.round(18 * (b.progress / 100)))}" height="1.5" rx="0.75" fill="${bg}"/>
                        <text text-anchor="middle" y="9.0" fill="#fde68a" font-size="2.2" font-weight="800" stroke="#09090b" stroke-width="0.45" paint-order="stroke">${b.provName} %${Math.round(b.progress)}</text>
                    </g>`;
                });
                battleLayer.innerHTML = bSvg;
            }

            if (fxLayer) {
                const now = performance.now();
                cepheDmgFx = cepheDmgFx.filter(fx => now - fx.born < 1100);
                if (cepheDmgFx.length !== lastFxRenderCount || cepheDmgFx.length > 0) {
                    fxLayer.innerHTML = cepheDmgFx.map(fx =>
                        `<text x="${fx.x}" y="${fx.y}" text-anchor="middle" fill="${fx.color}" font-size="4.8" font-weight="900" class="cephe-dmg-text">${fx.text}</text>`
                    ).join('');
                    lastFxRenderCount = cepheDmgFx.length;
                }
            }

            syncNavalAndUavUnits();
        }

        function syncNavalAndUavUnits() {
            const shipLayer = document.getElementById('cephe-ships');
            const uavLayer = document.getElementById('cephe-uavs');
            if (!shipLayer || !uavLayer) return;

            // Sadece OYUNCUNUN dahil olduğu savaşları haritada göster (AI-AI savaşları sadece gazetede yazsın!)
            const warPairs = Object.keys(state.wars).filter(wk => pairHas(wk, state.playerId));
            const activeCountries = new Set();
            activeCountries.add(state.playerId);
            warPairs.forEach(wk => {
                const w = state.wars[wk];
                if (w) { activeCountries.add(w.attacker); activeCountries.add(w.defender); }
            });

            // 1) Limanlar (eski SVG savaş gemileri temizlenir; açık deniz filo savaşı Canvas2D motorunda!)
            renderPortsLayer();
            if (shipLayer && shipLayer.innerHTML) shipLayer.innerHTML = '';
            if (typeof navalDomCache !== 'undefined') navalDomCache = {};
            // 2) UÇAKLAR (Hava sahası devriyesi & saldırı) - eski SVG gemi bloğu atlanır, uçaklara geçilir!
            const _skipLegacyShips = true;
            if (!_skipLegacyShips) {
            const nextNavalBattles = {};
            const shipBattleTargets = {};
            warPairs.forEach(wk => {
                const w = state.wars[wk];
                if (!w) return;
                const pA = COASTAL_PORTS[w.attacker];
                const pB = COASTAL_PORTS[w.defender];
                if (!pA || !pB || pA.length === 0 || pB.length === 0) return;
                let bestA = pA[0], bestB = pB[0], bestD = 1e9;
                pA.forEach(a => pB.forEach(b => {
                    const d = Math.hypot(a.x - b.x, a.y - b.y);
                    if (d < bestD) { bestD = d; bestA = a; bestB = b; }
                }));
                // İki ülkenin en yakın iki limanı arasındaki GERÇEK orta deniz noktasını kullan (Mısır gibi uzak denizlere kaymasın!)
                const portMidX = (bestA.x + bestB.x) / 2;
                const portMidY = (bestA.y + bestB.y) / 2;
                const defC = getCountry(w.defender);
                const outAng = Math.atan2(bestB.y - (defC ? defC.cy : bestB.y), bestB.x - (defC ? defC.cx : bestB.x));
                let seaMid = findOpenSeaPoint(portMidX, portMidY, outAng, 20);
                if (!seaMid) seaMid = findOpenSeaPoint(bestB.x + Math.cos(outAng) * 6, bestB.y + Math.sin(outAng) * 6, outAng, 18);
                if (!seaMid) seaMid = findOpenSeaPoint(bestA.x, bestA.y, outAng, 18);
                if (!seaMid) return;
                // Çok uzak bir denize savrulmasını engelle (en yakın limana yakın kalsın!)
                if (Math.hypot(seaMid.x - bestB.x, seaMid.y - bestB.y) > 36 && Math.hypot(seaMid.x - bestA.x, seaMid.y - bestA.y) > 36) return;
                const midX = seaMid.x;
                const midY = seaMid.y;
                const prev = navalBattles[wk];
                nextNavalBattles[wk] = {
                    wk,
                    a: w.attacker,
                    b: w.defender,
                    x: midX,
                    y: midY,
                    progress: prev ? prev.progress : 50,
                    winner: navalWinners[wk] || null
                };
                if (!navalWinners[wk]) {
                    const sideAng = Math.atan2(bestB.y - bestA.y, bestB.x - bestA.x);
                    const posA = findOpenSeaPoint(midX - Math.cos(sideAng) * 5.5, midY - Math.sin(sideAng) * 5.5, sideAng + Math.PI, 12) || seaMid;
                    const posB = findOpenSeaPoint(midX + Math.cos(sideAng) * 5.5, midY + Math.sin(sideAng) * 5.5, sideAng, 12) || seaMid;
                    shipBattleTargets[w.attacker] = { x: posA.x, y: posA.y, lineAng: outAng, ang: (sideAng + Math.PI) * 180 / Math.PI, enemyX: posB.x, enemyY: posB.y, wk };
                    shipBattleTargets[w.defender] = { x: posB.x, y: posB.y, lineAng: outAng, ang: sideAng * 180 / Math.PI, enemyX: posA.x, enemyY: posA.y, wk };
                }
            });
            navalBattles = nextNavalBattles;

            const nextShips = [];
            const hasNavTech = state.researchedTechs.includes('nav1') || state.researchedTechs.includes('nav2');
            activeCountries.forEach(cid => {
                const ports = COASTAL_PORTS[cid];
                if (!ports) return;
                const isPlayer = cid === state.playerId;
                const atWar = warPairs.some(wk => pairHas(wk, cid));
                const bTarget = shipBattleTargets[cid] || null;
                // Savaşta her iki taraf da birden fazla gemiyle (3'lü filo) çarpışsın!
                const maxShips = bTarget ? (isPlayer && hasNavTech ? 3 : 2 + (isPlayer ? 1 : 0)) : (isPlayer ? (hasNavTech ? Math.min(2, ports.length) : 1) : 1);
                for (let i = 0; i < maxShips; i++) {
                    const pt = ports[i % ports.length];
                    const old = shipUnits.find(s => s.id === `ship_${cid}_${i}`);
                    const offset = (i - (maxShips - 1) / 2) * 4.2;
                    const lAng = bTarget ? bTarget.lineAng : 0;
                    const rawHomeX = pt.x + (i > 0 ? (i * 3.5) : 0);
                    const rawHomeY = pt.y + (i > 0 ? (i * 2.2) : 0);
                    const seaHome = findOpenSeaPoint(rawHomeX, rawHomeY, pt.a || 0, 28) || { x: pt.x, y: pt.y };
                    const rawTx = bTarget ? bTarget.x + Math.cos(lAng) * offset : seaHome.x;
                    const rawTy = bTarget ? bTarget.y + Math.sin(lAng) * offset : seaHome.y;
                    const seaTgt = findOpenSeaPoint(rawTx, rawTy, lAng, 26) || seaHome;
                    nextShips.push({
                        id: `ship_${cid}_${i}`,
                        ownerId: cid,
                        isPlayer,
                        atWar,
                        homeX: seaHome.x,
                        homeY: seaHome.y,
                        x: (old && !isPointOnLand(old.x, old.y)) ? old.x : seaHome.x,
                        y: (old && !isPointOnLand(old.x, old.y)) ? old.y : seaHome.y,
                        ang: old ? old.ang : (pt.a || 0),
                        targetX: seaTgt.x,
                        targetY: seaTgt.y,
                        enemyX: bTarget ? bTarget.enemyX : null,
                        enemyY: bTarget ? bTarget.enemyY : null,
                        wk: bTarget ? bTarget.wk : null,
                        inBattle: false,
                        phase: (i * 2.1 + cid.charCodeAt(0) * 0.37) % 6.28
                    });
                }
            });

            const shipSig = nextShips.map(s => s.id).join('|');
            if (shipLayer.dataset.sig !== shipSig) {
                shipUnits = nextShips;
                navalDomCache = {};
                shipLayer.dataset.sig = shipSig;
                shipLayer.innerHTML = shipUnits.map(s => {
                    const hull = s.isPlayer ? '#38bdf8' : '#f87171';
                    const dark = s.isPlayer ? '#0c4a6e' : '#7f1d1d';
                    return `<g data-ship="${s.id}" class="ship-unit-g" transform="translate(${s.baseX}, ${s.baseY}) rotate(${s.baseAng})">
                        <ellipse cx="-3.8" cy="0" rx="2.3" ry="0.8" fill="#e0f2fe" class="ship-wake"/>
                        <path d="M-3.2,-0.95 L1.5,-0.95 L3.6,0 L1.5,0.95 L-3.2,0.95 Z" fill="${dark}" stroke="${hull}" stroke-width="0.4"/>
                        <rect x="-1.4" y="-0.5" width="2.1" height="1.0" rx="0.2" fill="#e2e8f0"/>
                        <circle cx="1.8" cy="0" r="0.42" fill="#fbbf24"/>
                        <line x1="1.8" y1="0" x2="3.1" y2="0" stroke="#fef08a" stroke-width="0.35"/>
                    </g>`;
                }).join('');
                shipLayer.querySelectorAll('g[data-ship]').forEach(el => {
                    navalDomCache[el.getAttribute('data-ship')] = el;
                });
            }

            }
            // 2) Aktif savaşlarda UÇAK / İHA / SİHA devriyesi ve hava saldırısı
            const nextUavs = [];
            const extraUav = state.researchedTechs.includes('uav2') || state.researchedTechs.includes('uav4');
            warPairs.forEach((wk, idx) => {
                const war = state.wars[wk];
                if (!war) return;
                const pC = getCountry(state.playerId);
                const eId = war.attacker === state.playerId ? war.defender : war.attacker;
                const eC = getCountry(eId);
                if (!pC || !eC) return;
                const mx = (pC.cx + eC.cx) / 2;
                const my = (pC.cy + eC.cy) / 2;
                const span = Math.max(8, Math.min(26, Math.hypot(eC.cx - pC.cx, eC.cy - pC.cy) * 0.42));
                const pCount = extraUav ? 2 : 1;
                // Oyuncu savaş uçakları (hava sahasında cepheye taarruz)
                for (let j = 0; j < pCount; j++) {
                    nextUavs.push({
                        id: `uav_p_${wk}_${j}`,
                        isPlayer: true,
                        cx: mx,
                        cy: my,
                        rx: span + j * 4,
                        ry: span * 0.58 + j * 2.8,
                        speed: 1.65 - j * 0.25,
                        phase: idx * 1.4 + j * 2.6
                    });
                }
                // Düşman önleme uçağı (kendi hava sahasında savunma)
                nextUavs.push({
                    id: `uav_e_${wk}_0`,
                    isPlayer: false,
                    cx: mx + (eC.cx - mx) * 0.35,
                    cy: my + (eC.cy - my) * 0.35,
                    rx: Math.max(6, span * 0.7),
                    ry: Math.max(4.5, span * 0.44),
                    speed: 1.35,
                    phase: idx * 1.9 + 3.14
                });
            });

            const uavSig = nextUavs.map(u => `${u.id}:${Math.round(u.cx)}:${Math.round(u.cy)}`).join('|');
            if (uavLayer.dataset.sig !== uavSig) {
                uavUnits = nextUavs;
                uavDomCache = {};
                uavLayer.dataset.sig = uavSig;
                uavLayer.innerHTML = uavUnits.map(u => {
                    const col = u.isPlayer ? '#38bdf8' : '#fb923c';
                    return `<g data-uav="${u.id}" class="uav-unit-g" transform="translate(${u.cx}, ${u.cy})">
                        <g transform="scale(0.62)">
                            <path d="M-3.4,-4.2 L-0.4,-1.0 L2.2,-0.7 L4.6,0 L2.2,0.7 L-0.4,1.0 L-3.4,4.2 L-2.1,0.9 L-3.9,1.9 L-3.2,0 L-3.9,-1.9 L-2.1,-0.9 Z" fill="rgba(0,0,0,0.32)" transform="translate(1.6, 2.4) scale(0.88)"/>
                            <ellipse cx="-4.2" cy="0" rx="1.6" ry="0.55" fill="#fbbf24" opacity="0.75"/>
                            <path d="M-3.4,-4.2 L-0.4,-1.0 L2.2,-0.7 L4.6,0 L2.2,0.7 L-0.4,1.0 L-3.4,4.2 L-2.1,0.9 L-3.9,1.9 L-3.2,0 L-3.9,-1.9 L-2.1,-0.9 Z" fill="${col}" stroke="#f8fafc" stroke-width="0.35" stroke-linejoin="round"/>
                            <path d="M-1.5,-0.35 L2.0,-0.25 L2.9,0 L2.0,0.25 L-1.5,0.35 Z" fill="#0f172a" opacity="0.65"/>
                            <circle cx="2.0" cy="0" r="0.42" fill="#e0f2fe"/>
                            <circle cx="-3.1" cy="-3.8" r="0.38" fill="#ef4444"/>
                            <circle cx="-3.1" cy="3.8" r="0.38" fill="#22c55e"/>
                        </g>
                    </g>`;
                }).join('');
                uavLayer.querySelectorAll('g[data-uav]').forEach(el => {
                    uavDomCache[el.getAttribute('data-uav')] = el;
                });
            }
            ensureAmbientLoop();
        }

        function animateNavalAndUavs(tsSec) {
            for (let i = 0; i < shipUnits.length; i++) {
                const s = shipUnits[i];
                const el = navalDomCache[s.id];
                if (!el) continue;
                const dx = (s.targetX ?? s.homeX) - s.x;
                const dy = (s.targetY ?? s.homeY) - s.y;
                const dist = Math.hypot(dx, dy);
                if (dist > 3.5) {
                    const step = Math.min(dist, 0.9);
                    s.x += (dx / dist) * step;
                    s.y += (dy / dist) * step;
                    s.ang = Math.atan2(dy, dx) * 180 / Math.PI;
                    s.inBattle = false;
                } else {
                    s.inBattle = !!(s.wk && s.enemyX !== null);
                    const sway = Math.sin(tsSec * (s.atWar ? 0.9 : 0.45) + s.phase) * (s.atWar ? 6 : 2.5);
                    if (s.inBattle) {
                        s.ang = Math.atan2(s.enemyY - s.y, s.enemyX - s.x) * 180 / Math.PI + sway * 0.6;
                    } else {
                        s.ang = (s.ang || 0) + Math.sin(tsSec * 0.35 + s.phase) * 0.08;
                    }
                }
                const bobX = Math.sin(tsSec * 0.55 + s.phase) * (s.atWar ? 2.6 : 1.0);
                const bobY = Math.cos(tsSec * 0.45 + s.phase) * (s.atWar ? 1.8 : 0.7);
                el.setAttribute('transform', `translate(${(s.x + bobX).toFixed(1)}, ${(s.y + bobY).toFixed(1)}) rotate(${s.ang.toFixed(1)})`);
            }
            for (let i = 0; i < uavUnits.length; i++) {
                const u = uavUnits[i];
                const el = uavDomCache[u.id];
                if (!el) continue;
                const ang = tsSec * u.speed + u.phase;
                const x = u.cx + Math.cos(ang) * u.rx;
                const y = u.cy + Math.sin(ang * 2) * (u.ry * 0.55);
                const dx = -Math.sin(ang) * u.rx * u.speed;
                const dy = Math.cos(ang * 2) * (u.ry * 0.55) * 2 * u.speed;
                const deg = Math.atan2(dy, dx) * 180 / Math.PI;
                el.setAttribute('transform', `translate(${x.toFixed(1)}, ${y.toFixed(1)}) rotate(${deg.toFixed(1)})`);
            }
        }

        function resolveCepheCombatTick() {
            if (state.gameOver) return;
            ensureDivisions();
            cepheTickCounter++;
            const pId = state.playerId;

            // Oyuncunun boşta duran tümenlerini aktif savaş varsa sınırdan cepheye sür
            const playerWarKeys = Object.keys(state.wars).filter(wk => pairHas(wk, pId));
            if (playerWarKeys.length > 0) {
                const firstWar = state.wars[playerWarKeys[0]];
                const enemyId = firstWar.attacker === pId ? firstWar.defender : firstWar.attacker;
                const idleDivs = state.divisions.filter(d => d.ownerId === pId && d.strength > 0 && (!d.targetCountryId || !state.wars[pairKey(pId, d.targetCountryId)]));
                if (idleDivs.length > 0) assignDivisionsToFrontier(idleDivs, pId, enemyId);
            }

            const activeBattles = {};
            let structuralChange = false;

            state.divisions.forEach(d => {
                if (d.strength <= 0 || !d.targetCountryId || d.targetX === null) return;
                const k = pairKey(d.ownerId, d.targetCountryId);
                const war = state.wars[k];
                if (!war) {
                    d.status = 'front'; d.targetX = null; d.targetY = null; d.targetCountryId = null; d.targetProvId = null;
                    structuralChange = true;
                    return;
                }
                const dist = Math.hypot(d.targetX - d.x, d.targetY - d.y);
                if (dist <= 7) {
                    if (d.status !== 'attacking') { d.status = 'attacking'; structuralChange = true; }
                    const bKey = `${d.ownerId}_${d.targetCountryId}`;
                    if (!activeBattles[bKey]) {
                        const prev = cepheBattles[bKey];
                        const targetProvs = getOwnedProvinces(d.targetCountryId);
                        let tProv = (prev && targetProvs.find(x => x.id === prev.provId))
                            || (d.targetProvId && targetProvs.find(x => x.id === d.targetProvId))
                            || pickFrontierProvince(d.targetCountryId, d.ownerId);
                        activeBattles[bKey] = {
                            attackerId: d.ownerId,
                            defenderId: d.targetCountryId,
                            provId: tProv ? tProv.id : null,
                            provName: tProv ? tProv.name : (getCountry(d.targetCountryId)?.capital || 'Cephe'),
                            progress: prev ? prev.progress : 0,
                            x: (tProv && tProv.x !== undefined) ? tProv.x : d.targetX,
                            y: (tProv && tProv.y !== undefined) ? tProv.y : d.targetY,
                            attStr: 0,
                            defStr: 0,
                            chance: 50
                        };
                    }
                    activeBattles[bKey].attStr += d.strength;
                }
            });

            Object.entries(activeBattles).forEach(([bKey, b]) => {
                const defDivs = state.divisions.filter(x => x.ownerId === b.defenderId && x.strength > 0);
                const attDivs = state.divisions.filter(x => x.ownerId === b.attackerId && x.targetCountryId === b.defenderId && x.status === 'attacking' && x.strength > 0);
                b.defStr = defDivs.reduce((s, x) => s + x.strength, 0);
                const armBonus = attDivs.some(x => x.kind === 'arm') ? 1.25 : 1.0;
                const effAtt = b.attStr * armBonus;
                const ratio = effAtt / Math.max(1, effAtt + b.defStr);

                // DÜZELTME: 'attack' yerine TECH_NODES ile uyumlu 'armyPower' + İHA/SİHA ve Donanma bonusları
                const attCoastBonus = COASTAL_PORTS[b.attackerId] ? (b.attackerId === pId ? 0.04 + getTechBonus('navalPower') : 0.03) : 0;
                const attUavBonus = b.attackerId === pId ? getTechBonus('uavPower') : 0;
                const techBonus = (b.attackerId === pId ? getTechBonus('armyPower') + attUavBonus : 0) + attCoastBonus - (b.defenderId === pId ? getTechBonus('defense') : 0);
                b.chance = Math.max(8, Math.min(99, Math.round(ratio * 100 + techBonus * 100)));

                if (cepheTickCounter % 2 === 0) {
                    const attLoss = Math.max(0, Math.round((1 - b.chance / 100) * 2.2));
                    const defLoss = Math.max(1, Math.round((b.chance / 100) * 2.8));
                    if (attLoss > 0 && attDivs.length > 0) {
                        const victim = attDivs[Math.floor(Math.random() * attDivs.length)];
                        victim.strength = Math.max(0, victim.strength - attLoss);
                        const cache = unitDomCache[victim.id];
                        if (cache && cache.strEl) cache.strEl.textContent = victim.strength;
                        spawnDmgText(victim.x, victim.y - 8, `-${attLoss}`, '#f87171');
                    }
                    if (defLoss > 0 && defDivs.length > 0) {
                        const victim = defDivs[Math.floor(Math.random() * defDivs.length)];
                        victim.strength = Math.max(0, victim.strength - defLoss);
                        const cache = unitDomCache[victim.id];
                        if (cache && cache.strEl) cache.strEl.textContent = victim.strength;
                        spawnDmgText(b.x + 12, b.y - 10, `-${defLoss}`, '#fbbf24');
                    }
                }

                const attC = getCountry(b.attackerId), defC = getCountry(b.defenderId);
                if (attC) attC.army = state.divisions.filter(x => x.ownerId === b.attackerId).reduce((s, x) => s + x.strength, 0);
                if (defC) defC.army = state.divisions.filter(x => x.ownerId === b.defenderId).reduce((s, x) => s + x.strength, 0);

                const artMult = attDivs.some(x => x.kind === 'art') ? 1.25 : 1.0;
                const pushRate = ((b.chance - 20) / 100) * 11 * artMult;
                b.progress = Math.max(0, Math.min(100, b.progress + Math.max(1.5, pushRate)));

                const wk = pairKey(b.attackerId, b.defenderId);
                const war = state.wars[wk];
                if (war) {
                    const delta = (b.chance >= 50 ? 1 : -0.5) * 0.6;
                    if (war.attacker === b.attackerId) war.progress = Math.max(0, Math.min(100, war.progress + delta));
                    else war.progress = Math.max(0, Math.min(100, war.progress - delta));
                }

                if (b.progress >= 100) {
                    const prov = b.provId ? findProvinceById(b.provId) : null;
                    const playerKeyWithDef = pairKey(state.playerId, b.defenderId);
                    const playerFightingSameEnemy = !!(state.wars && state.wars[playerKeyWithDef]);
                    const isAllyOfPlayer = !!(state.alliances && state.alliances[pairKey(state.playerId, b.attackerId)]);
                    // Müttefik bizimle aynı düşmana saldırıyorsa alınan topraklar BİZİM kontrolümüze geçer!
                    const effectiveOwner = (playerFightingSameEnemy && isAllyOfPlayer && b.attackerId !== state.playerId) ? state.playerId : b.attackerId;
                    const involvesPlayerNow = (effectiveOwner === state.playerId || b.defenderId === state.playerId);

                    if (prov && prov.ownerId === b.defenderId) {
                        prov.ownerId = effectiveOwner;
                        prov.loyalty = 44;
                        lastCapturedByFront[bKey] = { x: prov.x, y: prov.y, provId: prov.id };
                        occupationDirty = true;
                        cepheStaticDirty = true;
                        structuralChange = true;
                        if (involvesPlayerNow) {
                            playSound('build');
                            if (effectiveOwner === state.playerId) {
                                const allyNote = isAllyOfPlayer && b.attackerId !== state.playerId ? ` (${attC.name} desteğiyle size devredildi)` : '';
                                showToast(`🏴 ${prov.name} ele geçirildi!${allyNote}`, 'success');
                            } else {
                                showToast(`⚠️ ${attC.flag} ${attC.name}, ${prov.name} eyaletini ele geçirdi!`, 'error');
                            }
                            addInboxMessage(attC.flag, `${prov.name} Ele Geçirildi`, `${attC.name} birlikleri ilerledi; ${prov.name} artık ${getCountry(effectiveOwner).name} kontrolünde.`, 'war');
                        }
                        addTimeline(`🏴 ${getCountry(effectiveOwner).flag} ${getCountry(effectiveOwner).name}, ${prov.name} eyaletini ele geçirdi!`, 'war');
                    }
                    b.progress = 0;
                    const remProvs = getOwnedProvinces(b.defenderId);
                    if (remProvs.length === 0 || (war && getPlayerWarProgress(war, b.attackerId) >= 99)) {
                        if (effectiveOwner === state.playerId) {
                            pauseRealTimeForModal();
                            attDivs.forEach(dv => { dv.status = 'front'; dv.targetX = null; dv.targetY = null; dv.targetCountryId = null; dv.targetProvId = null; });
                            delete activeBattles[bKey];
                            if (playerFightingSameEnemy && wk !== playerKeyWithDef) delete state.wars[wk];
                            openVictoryChoiceModal(state.playerId, b.defenderId, playerFightingSameEnemy ? playerKeyWithDef : wk);
                            return;
                        } else {
                            delete state.wars[wk];
                            annexCountry(b.attackerId, b.defenderId);
                            attDivs.forEach(dv => { dv.status = 'front'; dv.targetX = null; dv.targetY = null; dv.targetCountryId = null; dv.targetProvId = null; });
                            delete activeBattles[bKey];
                            updateAllUI(); saveGame(false);
                        }
                    } else {
                        // Sonraki hedef: son ele geçirilen eyalete ve sınıra en yakın bitişik eyalet!
                        const nextP = pickFrontierProvince(b.defenderId, b.attackerId) || remProvs[0];
                        b.provId = nextP.id;
                        b.provName = nextP.name;
                        const allAttDivs = state.divisions.filter(x => x.ownerId === b.attackerId && x.targetCountryId === b.defenderId && x.strength > 0);
                        assignDivisionsToFrontier(allAttDivs, b.attackerId, b.defenderId);
                        structuralChange = true;
                        renderMap();
                    }
                }
            });

            const beforeCount = state.divisions.length;
            state.divisions = state.divisions.filter(d => d.strength > 0);
            if (state.divisions.length !== beforeCount) structuralChange = true;

            selectedDivisionIds = selectedDivisionIds.filter(id => state.divisions.some(d => d.id === id && d.strength > 0));
            cepheBattles = activeBattles;
            renderCepheLayer(structuralChange);

            const now = performance.now();
            if (structuralChange || now - lastOrdularRender > 420) renderOrdularPanel();
            if (now - lastHudRender > 350) { updateHUD(); lastHudRender = now; }
        }

        // 60 FPS akıcı animasyon döngüsü (tümenler sıçramadan, kasmadan kayar)
        function cepheRafLoop(ts) {
            if (!state.rtRunning || state.gameOver) { cepheRafId = null; return; }
            if (!lastRafTime) lastRafTime = ts;
            const dt = Math.min(0.08, (ts - lastRafTime) / 1000);
            lastRafTime = ts;

            const speedMult = state.rtSpeed === 4 ? 3.2 : (state.rtSpeed === 2 ? 1.8 : 1.0);
            const scaledDt = dt * speedMult;

            // Tümenleri her karede pürüzsüz hareket ettir
            let movedAny = false;
            for (let i = 0; i < state.divisions.length; i++) {
                const d = state.divisions[i];
                if (d.strength <= 0 || !d.targetCountryId || d.targetX === null) continue;
                const goalX = (d.wpX !== undefined && d.wpX !== null) ? d.wpX : d.targetX;
                const goalY = (d.wpY !== undefined && d.wpY !== null) ? d.wpY : d.targetY;
                const dx = goalX - d.x;
                const dy = goalY - d.y;
                const dist = Math.hypot(dx, dy);
                if (dist > 4.5) {
                    const pxPerSec = d.kind === 'spec' ? 24 : (d.kind === 'arm' ? 19 : 15);
                    const move = Math.min(dist, pxPerSec * scaledDt);
                    d.x += (dx / dist) * move;
                    d.y += (dy / dist) * move;
                    movedAny = true;
                } else if (d.wpX !== undefined && d.wpX !== null) {
                    d.wpX = null;
                    d.wpY = null;
                    movedAny = true;
                }
            }
            if (movedAny) updateDivisionTransformsFast();

            // Gün sayacı
            dayAccumSec += scaledDt;
            if (dayAccumSec >= 0.85) {
                dayAccumSec -= 0.85;
                state.day = (state.day || 1) + 1;
                advanceTrainingQueue(1);
                advanceResearch(1);
                if (state.day > 30) {
                    state.day = 1;
                    endTurn();
                    if (!state.rtRunning) { cepheRafId = null; return; }
                }
                const dEl = document.getElementById('hud-date');
                if (dEl) dEl.textContent = `${state.day} ${MONTHS[state.monthIdx]} ${state.year}`;
            }

            // Savaş mantığı (dengeli aralıkta çalışır, DOM'u boğmaz)
            combatAccumSec += scaledDt;
            if (combatAccumSec >= 0.65) {
                combatAccumSec -= 0.65;
                resolveCepheCombatTick();
            }

            cepheRafId = requestAnimationFrame(cepheRafLoop);
        }

        function stopRealTimeLoop() {
            state.rtRunning = false;
            if (cepheRafId) { cancelAnimationFrame(cepheRafId); cepheRafId = null; }
            lastRafTime = 0;
            const btn = document.getElementById('btn-rt-toggle');
            if (btn) btn.textContent = '▶';
        }

        function pauseRealTimeForModal() {
            if (state.rtRunning) stopRealTimeLoop();
        }

        function toggleRealTime() {
            if (state.rtRunning) {
                stopRealTimeLoop();
            } else {
                state.rtRunning = true;
                lastRafTime = 0;
                const btn = document.getElementById('btn-rt-toggle');
                if (btn) btn.textContent = '⏸';
                if (!cepheRafId) cepheRafId = requestAnimationFrame(cepheRafLoop);
            }
        }

        function cycleRealTimeSpeed() {
            state.rtSpeed = state.rtSpeed === 1 ? 2 : (state.rtSpeed === 2 ? 4 : 1);
            const sb = document.getElementById('btn-rt-speed');
            if (sb) sb.textContent = `×${state.rtSpeed}`;
        }

        // ============================================================
        // === OTOMATİK YATAY EKRAN (90° DÖNDÜRME) & MOBİL OPTİMİZASYON ===
        // ============================================================
        let forceLandscapeMode = (window.innerWidth <= 540 && window.innerHeight > window.innerWidth) ? 'rotated' : 'normal'; // Mobil dikey açılışta direkt yatay (sağa yatık) başla!
        let currentlyRotated = false;

        function toGameCoords(clientX, clientY) {
            if (!currentlyRotated) return { x: clientX, y: clientY };
            const vv = window.visualViewport;
            const w = vv ? vv.width : window.innerWidth;
            return { x: clientY, y: w - clientX };
        }

        function updateOrientationLayout() {
            const root = document.getElementById('game-root');
            if (!root) return;
            const vv = window.visualViewport;
            const vw = Math.round(vv ? vv.width : window.innerWidth);
            const vh = Math.round(vv ? vv.height : window.innerHeight);
            const shouldRotate = forceLandscapeMode === 'rotated';
            currentlyRotated = shouldRotate;

            if (shouldRotate) {
                root.style.width = vh + 'px';
                root.style.height = vw + 'px';
                root.style.left = vw + 'px';
                root.style.top = '0px';
                root.style.transform = 'rotate(90deg)';
                root.classList.toggle('is-compact-h', vw <= 520);
                root.classList.remove('is-portrait-m');
            } else {
                root.style.width = vw + 'px';
                root.style.height = vh + 'px';
                root.style.left = vv ? Math.round(vv.offsetLeft) + 'px' : '0px';
                root.style.top = vv ? Math.round(vv.offsetTop) + 'px' : '0px';
                root.style.transform = 'none';
                const isLandscapeCompact = (vh <= 500 && vw > vh);
                const isPortraitMobile = (vw <= 540 && vh >= vw);
                root.classList.toggle('is-compact-h', isLandscapeCompact);
                root.classList.toggle('is-portrait-m', isPortraitMobile);
            }

            const btn = document.getElementById('btn-rotate-toggle');
            if (btn) {
                btn.title = `Ekran Yönü: ${forceLandscapeMode === 'rotated' ? '90° Kilitli' : 'Doğal (Önerilen)'}`;
                btn.textContent = forceLandscapeMode === 'rotated' ? '🔒' : '📱';
            }
            const _tm = document.getElementById('tutorial-modal');
            if (_tm && !_tm.classList.contains('hidden') && typeof positionTutorialSpotlight === 'function') {
                setTimeout(() => {
                    const _l = (typeof I18N_UI !== 'undefined' && I18N_UI[window._gameLang]) ? window._gameLang : 'tr';
                    const _s = (typeof TUT_STEPS !== 'undefined' && TUT_STEPS[_l]) ? TUT_STEPS[_l] : [];
                    positionTutorialSpotlight(_s[_tutIdx] || _s[0]);
                }, 40);
            }
        }

        function toggleForceLandscape() {
            forceLandscapeMode = forceLandscapeMode === 'normal' ? 'rotated' : 'normal';
            if (forceLandscapeMode === 'rotated' && screen.orientation && screen.orientation.lock) {
                screen.orientation.lock('landscape').catch(() => {});
            }
            updateOrientationLayout();
            const label = forceLandscapeMode === 'rotated' ? '90° Yatay Ekran Kilitlendi' : 'Doğal Ekran Modu (Klavye Uyumlu)';
            showToast(`🔄 ${label}`, 'info');
        }

        window.addEventListener('resize', updateOrientationLayout);
        window.addEventListener('orientationchange', () => setTimeout(updateOrientationLayout, 150));
        if (window.visualViewport) {
            window.visualViewport.addEventListener('resize', updateOrientationLayout);
            window.visualViewport.addEventListener('scroll', updateOrientationLayout);
        }
        setTimeout(updateOrientationLayout, 30);

        // ============================================================
        // === ORDU BASMA, EĞİTİM KUYRUĞU, TAKVİYE & DAĞITMA ===
        // ============================================================
        const UNIT_TYPES = {
            inf:  { label: 'Piyade Tümeni',  icon: '🪖', cost: 185, days: 4, str: 22, upkeep: 7,  desc: 'Dengeli, hızlı ve ana muharebe birliği.' },
            arm:  { label: 'Zırhlı Tümen',   icon: '🛡️', cost: 340, days: 6, str: 38, upkeep: 14, desc: 'Yüksek taarruz gücü: kazanma şansına +25% etki!' },
            art:  { label: 'Topçu Tugayı',   icon: '🎯', cost: 260, days: 5, str: 26, upkeep: 11, desc: 'Cephe kırma uzmanı: eyalet ele geçirme hızı +25%.' },
            spec: { label: 'Özel Kuvvetler', icon: '⚡', cost: 300, days: 5, str: 24, upkeep: 9,  desc: '1.5× hızlı hareket eder ve çatışmada daha az kayıp verir.' }
        };

        function ensureTrainingQueue() {
            if (!state.trainingQueue) state.trainingQueue = [];
        }

        function openRecruitModal() {
            ensureProvinces();
            ensureTrainingQueue();
            renderRecruitModal();
            document.getElementById('recruit-modal').classList.remove('hidden');
        }

        function renderRecruitModal() {
            const p = getPlayer();
            ensureTrainingQueue();
            const sel = document.getElementById('recruit-prov-select');
            const provs = getOwnedProvinces(p.id);
            const prevVal = sel ? sel.value : '';
            if (sel) {
                sel.innerHTML = provs.map(pr => {
                    const origin = getCountry(pr.originId);
                    return `<option value="${pr.id}">${pr.name} (Lv.${pr.level}${origin && origin.id !== p.id ? ' • ' + origin.flag : ''})</option>`;
                }).join('');
                if (prevVal && provs.some(pr => pr.id === prevVal)) sel.value = prevVal;
            }
            const chosenProv = provs.find(pr => pr.id === (sel ? sel.value : '')) || provs[0];
            const lvlDiscount = chosenProv ? Math.max(0.75, 1 - (chosenProv.level - 1) * 0.05) : 1;

            const trEl = document.getElementById('recruit-treasury');
            const arEl = document.getElementById('recruit-army');
            if (trEl) trEl.textContent = p.treasury;
            if (arEl) arEl.textContent = p.army;

            const grid = document.getElementById('recruit-units-grid');
            if (grid) {
                grid.innerHTML = Object.entries(UNIT_TYPES).map(([kind, u]) => {
                    const finalCost = Math.round(u.cost * lvlDiscount);
                    const finalDays = Math.max(2, u.days - (chosenProv && chosenProv.level >= 4 ? 1 : 0));
                    const canAfford = p.treasury >= finalCost;
                    return `
                    <div class="div-card rounded-xl p-3 flex flex-col gap-2">
                        <div class="flex items-start justify-between gap-2">
                            <div class="flex items-center gap-2">
                                <span class="w-9 h-9 rounded-lg bg-stone-950 border border-amber-700/35 flex items-center justify-center text-xl">${u.icon}</span>
                                <div>
                                    <div class="font-extrabold text-stone-100 text-xs sm:text-sm">${u.label}</div>
                                    <div class="text-[10px] text-stone-400">👥 ${u.str}K • ⏱ ${finalDays} gün • Bakım +${u.upkeep} M$</div>
                                </div>
                            </div>
                        </div>
                        <p class="text-[11px] text-stone-300 leading-snug">${u.desc}</p>
                        <button onclick="queueDivision('${kind}')" ${!canAfford ? 'disabled' : ''} class="mt-auto w-full py-1.5 rounded-lg text-xs font-bold cursor-pointer transition-all ${canAfford ? 'bg-emerald-700 hover:bg-emerald-600 text-white' : 'bg-stone-800 text-stone-500 cursor-not-allowed'}">
                            ➕ Eğitime Al (${finalCost} M$)
                        </button>
                    </div>`;
                }).join('');
            }

            const qEl = document.getElementById('recruit-queue-list');
            const qcEl = document.getElementById('recruit-queue-count');
            if (qcEl) qcEl.textContent = `${state.trainingQueue.length} birim`;
            if (qEl) {
                if (state.trainingQueue.length === 0) {
                    qEl.innerHTML = '<div class="text-stone-500 text-[11px] py-2 text-center">Şu anda eğitimde birlik yok. Yukarıdan yeni tümen basabilirsin!</div>';
                } else {
                    qEl.innerHTML = state.trainingQueue.map(q => {
                        const u = UNIT_TYPES[q.kind] || UNIT_TYPES.inf;
                        const pct = Math.min(100, Math.round(((q.totalDays - q.daysLeft) / Math.max(1, q.totalDays)) * 100));
                        return `
                        <div class="bg-stone-900 border border-stone-800 rounded-lg p-2 flex flex-col gap-1">
                            <div class="flex items-center justify-between text-[11px]">
                                <span class="font-bold text-stone-100">${u.icon} ${q.name} <span class="text-stone-400 font-normal">(${q.provName})</span></span>
                                <span class="text-amber-300 font-bold">${q.daysLeft} gün kaldı</span>
                            </div>
                            <div class="w-full h-1.5 bg-stone-950 rounded-full overflow-hidden">
                                <div class="h-full bg-amber-400 transition-all" style="width:${pct}%"></div>
                            </div>
                        </div>`;
                    }).join('');
                }
            }
        }

        function queueDivision(kind) {
            const p = getPlayer();
            ensureTrainingQueue();
            const u = UNIT_TYPES[kind];
            if (!u) return;
            const sel = document.getElementById('recruit-prov-select');
            const provs = getOwnedProvinces(p.id);
            const chosenProv = provs.find(pr => pr.id === (sel ? sel.value : '')) || provs[0];
            const lvlDiscount = chosenProv ? Math.max(0.75, 1 - (chosenProv.level - 1) * 0.05) : 1;
            const finalCost = Math.round(u.cost * lvlDiscount);
            const finalDays = Math.max(2, u.days - (chosenProv && chosenProv.level >= 4 ? 1 : 0));

            if (p.treasury < finalCost) { showToast(`Yetersiz hazine! (${finalCost} M$ gerekli)`, 'error'); return; }
            p.treasury -= finalCost;

            const existingSame = getPlayerDivisions().filter(d => d.kind === kind).length
                + state.trainingQueue.filter(q => q.kind === kind).length;
            const name = `${existingSame + 1}. ${kind === 'arm' ? 'Zırhlı T.' : kind === 'art' ? 'Topçu T.' : kind === 'spec' ? 'Özel K.' : 'Piyade T.'}`;

            state.trainingQueue.push({
                id: `q_${Date.now()}_${Math.floor(Math.random() * 999)}`,
                kind,
                name,
                str: u.str,
                upkeep: u.upkeep,
                provId: chosenProv ? chosenProv.id : null,
                provName: chosenProv ? chosenProv.name : p.capital,
                originCountryId: chosenProv ? chosenProv.originId : p.id,
                daysLeft: finalDays,
                totalDays: finalDays
            });
            playSound('build');
            showToast(`🏭 ${name} (${chosenProv ? chosenProv.name : p.capital}) eğitime alındı! (${finalDays} gün)`, 'success');
            if (!state.rtRunning) toggleRealTime();
            renderRecruitModal();
            updateOrdularQueueMini();
            updateHUD();
            saveGame(false);
        }

        function advanceTrainingQueue(days = 1) {
            ensureTrainingQueue();
            if (state.trainingQueue.length === 0) return;
            const p = getPlayer();
            const remaining = [];
            let spawned = 0;
            state.trainingQueue.forEach(q => {
                q.daysLeft -= days;
                if (q.daysLeft <= 0) {
                    const spawnProv = q.provId ? findProvinceById(q.provId) : null;
                    const spawnCountry = getCountry(q.originCountryId) || p;
                    const baseX = spawnProv ? spawnProv.x : spawnCountry.cx;
                    const baseY = spawnProv ? spawnProv.y : spawnCountry.cy;
                    const newDiv = {
                        id: `div_${p.id}_${Date.now()}_${Math.floor(Math.random() * 999)}`,
                        ownerId: p.id,
                        name: q.name,
                        kind: q.kind,
                        strength: q.str,
                        maxStrength: q.str,
                        hp: 100,
                        x: +(baseX + (Math.random() - 0.5) * 10).toFixed(1),
                        y: +(baseY + (Math.random() - 0.5) * 10).toFixed(1),
                        targetX: null, targetY: null, targetCountryId: null, targetProvId: null,
                        status: 'front'
                    };
                    state.divisions.push(newDiv);
                    p.army += q.str;
                    p.upkeep += q.upkeep;
                    spawned++;
                    cepheStaticDirty = true;
                    addTimeline(`🎖️ ${p.flag} ${q.name}, ${q.provName} eyaletinde göreve başladı!`, 'war');
                    showToast(`🎖️ ${q.name} hazır ve Ordulara katıldı!`, 'success');
                } else {
                    remaining.push(q);
                }
            });
            state.trainingQueue = remaining;
            if (spawned > 0) { playSound('build'); renderCepheLayer(true); renderOrdularPanel(); }
            updateOrdularQueueMini();
            const rm = document.getElementById('recruit-modal');
            if (rm && !rm.classList.contains('hidden')) renderRecruitModal();
        }

        function updateOrdularQueueMini() {
            ensureTrainingQueue();
            const el = document.getElementById('ordular-queue-mini');
            if (!el) return;
            if (state.trainingQueue.length === 0) {
                el.classList.add('hidden');
            } else {
                const next = state.trainingQueue[0];
                el.classList.remove('hidden');
                el.textContent = `⏳ ${state.trainingQueue.length} eğitimde (${next.daysLeft}g)`;
            }
        }

        function reinforceDivision(divId, ev) {
            if (ev) ev.stopPropagation();
            const p = getPlayer();
            const d = state.divisions.find(x => x.id === divId && x.ownerId === p.id);
            if (!d) return;
            if (d.strength >= d.maxStrength) { showToast('Bu tümen zaten tam kadro!', 'info'); return; }
            const cost = 25;
            if (p.treasury < cost) { showToast(`Yetersiz hazine! (${cost} M$ gerekli)`, 'error'); return; }
            const missing = d.maxStrength - d.strength;
            const add = Math.min(missing, Math.max(6, Math.round(d.maxStrength * 0.45)));
            p.treasury -= cost;
            d.strength += add;
            p.army += add;
            cepheStaticDirty = true;
            playSound('build');
            showToast(`➕ ${d.name} +${add}K takviye edildi!`, 'success');
            renderOrdularPanel();
            renderCepheLayer(true);
            updateHUD();
            saveGame(false);
        }

        function disbandDivision(divId, ev) {
            if (ev) ev.stopPropagation();
            const p = getPlayer();
            const idx = state.divisions.findIndex(x => x.id === divId && x.ownerId === p.id);
            if (idx === -1) return;
            const d = state.divisions[idx];
            state.divisions.splice(idx, 1);
            selectedDivisionIds = selectedDivisionIds.filter(x => x !== divId);
            p.treasury += 20;
            p.army = Math.max(0, p.army - d.strength);
            p.upkeep = Math.max(0, p.upkeep - 3);
            cepheStaticDirty = true;
            showToast(`🔄 ${d.name} dağıtıldı (+20 M$ iade, bakım azaldı).`, 'info');
            renderOrdularPanel();
            renderCepheLayer(true);
            updateHUD();
            saveGame(false);
        }

        // ============================================================
        // === GELEN KUTUSU SİSTEMİ ===
        // ============================================================
        function ensureInbox() {
            if (!state.inbox) state.inbox = [];
        }

        function addInboxMessage(icon, subject, body, type = 'info') {
            ensureInbox();
            state.inbox.unshift({
                id: `msg_${Date.now()}_${Math.floor(Math.random() * 999)}`,
                icon, subject, body, type,
                date: `${state.day || 1} ${MONTHS[state.monthIdx]} ${state.year}`,
                read: false
            });
            if (state.inbox.length > 40) state.inbox = state.inbox.slice(0, 40);
            updateInboxBadge();
        }

        function updateInboxBadge() {
            ensureInbox();
            const unread = state.inbox.filter(m => !m.read).length;
            const b = document.getElementById('rail-inbox-badge');
            if (!b) return;
            if (unread > 0) {
                b.classList.remove('hidden');
                b.textContent = unread > 9 ? '9+' : unread;
            } else {
                b.classList.add('hidden');
            }
        }

        function openInboxModal() {
            ensureInbox();
            if (state.inbox.length === 0) {
                addInboxMessage('🏛️', 'Hoş Geldiniz', 'Diplomatik gelişmeler, savaş raporları, fethedilen eyaletler ve ani olay bildirimleri burada toplanır.', 'info');
            }
            state.inbox.forEach(m => { m.read = true; });
            updateInboxBadge();
            renderInboxModal();
            document.getElementById('inbox-modal').classList.remove('hidden');
        }

        function renderInboxModal() {
            ensureInbox();
            const el = document.getElementById('inbox-list');
            if (!el) return;
            if (state.inbox.length === 0) {
                el.innerHTML = '<div class="text-center text-stone-500 py-8">Gelen kutunuz boş.</div>';
                return;
            }
            el.innerHTML = state.inbox.map(m => {
                const border = m.type === 'war' ? 'border-rose-500/40' : (m.type === 'econ' ? 'border-emerald-500/40' : 'border-stone-700');
                return `
                <div class="bg-stone-900/90 border ${border} rounded-xl p-2.5 flex gap-2.5 items-start">
                    <span class="text-xl shrink-0">${m.icon}</span>
                    <div class="min-w-0 flex-1">
                        <div class="flex items-center justify-between gap-2">
                            <span class="font-bold text-stone-100 text-xs truncate">${m.subject}</span>
                            <span class="text-[10px] text-stone-400 shrink-0">${m.date}</span>
                        </div>
                        <p class="text-[11px] text-stone-300 mt-0.5 leading-snug">${m.body}</p>
                    </div>
                </div>`;
            }).join('');
        }

        function clearInboxMessages() {
            state.inbox = [];
            updateInboxBadge();
            renderInboxModal();
        }

        // ============================================================
        // === ZAFER / BARIŞ ŞARTLARI SEÇİM MODALI ===
        // ============================================================
        let pendingVictoryTreaty = null;

        function restoreCapturedProvinces(loserId, attackerId) {
            ensureProvinces();
            if (!state.provinces[loserId]) return;
            state.provinces[loserId].forEach(pr => {
                if (pr.ownerId === attackerId) {
                    pr.ownerId = loserId;
                    pr.loyalty = 68;
                }
            });
            occupationDirty = true;
            cepheStaticDirty = true;
        }

        function openVictoryChoiceModal(winnerId, loserId, warKey) {
            const w = getCountry(winnerId), l = getCountry(loserId);
            if (!w || !l) return;
            pendingVictoryTreaty = { winnerId, loserId, warKey };
            const repAmount = Math.max(180, Math.round(l.treasury * 0.65 + (l.tax + l.oil) * 1.4));
            const capturedCount = (state.provinces[loserId] || []).filter(pr => pr.ownerId === winnerId).length;

            document.getElementById('vc-flag').textContent = l.flag;
            document.getElementById('vc-title').textContent = `${l.name} Direnişi Kırıldı!`;
            document.getElementById('vc-sub').textContent = `${capturedCount} eyalet kontrolünde. Barış şartını kendin seç:`;
            document.getElementById('vc-choices').innerHTML = `
                <button onclick="resolveVictoryChoice('annex')" class="w-full text-left p-3 rounded-xl bg-rose-950/60 hover:bg-rose-900/70 border border-rose-500/50 transition-all cursor-pointer">
                    <div class="font-extrabold text-sm text-rose-200">🏴 Tamamen İlhak Et</div>
                    <div class="text-[11px] text-stone-300 mt-0.5">${l.name} topraklarının tamamı doğrudan ülkene katılır.</div>
                </button>
                <button onclick="resolveVictoryChoice('vassal')" class="w-full text-left p-3 rounded-xl bg-amber-950/60 hover:bg-amber-900/70 border border-amber-500/50 transition-all cursor-pointer">
                    <div class="font-extrabold text-sm text-amber-200">👑 Vasal Devlet Yap</div>
                    <div class="text-[11px] text-stone-300 mt-0.5">Ülke bağımsızlığını kaybedip her ay haraç (+35 M$) öder; sınırlar vasal adına korunur.</div>
                </button>
                <button onclick="resolveVictoryChoice('reparations', ${repAmount})" class="w-full text-left p-3 rounded-xl bg-emerald-950/60 hover:bg-emerald-900/70 border border-emerald-500/50 transition-all cursor-pointer">
                    <div class="font-extrabold text-sm text-emerald-200">💰 Ağır Savaş Tazminatı (+${repAmount} M$)</div>
                    <div class="text-[11px] text-stone-300 mt-0.5">Yüksek tazminat al, ele geçirilen eyaletleri iade et ve barış imzala.</div>
                </button>
                <button onclick="resolveVictoryChoice('partial')" class="w-full text-left p-3 rounded-xl bg-sky-950/60 hover:bg-sky-900/70 border border-sky-500/50 transition-all cursor-pointer">
                    <div class="font-extrabold text-sm text-sky-200">🗺️ Sadece Ele Geçirilenleri Tut (Kısmi Barış)</div>
                    <div class="text-[11px] text-stone-300 mt-0.5">Savaşta aldığın ${capturedCount} sınır eyaleti kalıcı olarak sende kalsın, kalanlarla barış yapılsın.</div>
                </button>
            `;
            document.getElementById('victory-choice-modal').classList.remove('hidden');
        }

        function resolveVictoryChoice(mode, repAmount = 200) {
            if (!pendingVictoryTreaty) return;
            const { winnerId, loserId, warKey } = pendingVictoryTreaty;
            const w = getCountry(winnerId), l = getCountry(loserId);
            delete state.wars[warKey];
            delete lastCapturedByFront[`${winnerId}_${loserId}`];
            delete lastCapturedByFront[`${loserId}_${winnerId}`];
            pendingVictoryTreaty = null;
            closeModal('victory-choice-modal');

            if (mode === 'annex') {
                annexCountry(winnerId, loserId);
                addInboxMessage('🏴', `${l.name} İlhak Edildi`, `${l.name} topraklarının tamamı doğrudan imparatorluğunuza katıldı.`, 'war');
                showToast(`🏴 ${l.name} tamamen ilhak edildi!`, 'success');
            } else if (mode === 'vassal') {
                restoreCapturedProvinces(loserId, winnerId);
                state.vassals[loserId] = winnerId;
                state.relations[pairKey(winnerId, loserId)] = 45;
                addTimeline(`👑 ${w.flag} ${w.name}, ${l.flag} ${l.name}'yi vasal yaptı!`, 'war');
                addInboxMessage('👑', `${l.name} Vasal Oldu`, `${l.name} artık haraç ödeyen bağlı devletiniz.`, 'war');
                showToast(`👑 ${l.name} vasalınız oldu!`, 'success');
            } else if (mode === 'reparations') {
                restoreCapturedProvinces(loserId, winnerId);
                const paid = Math.min(repAmount, Math.max(120, repAmount));
                w.treasury += paid;
                l.treasury = Math.max(0, l.treasury - Math.round(paid * 0.6));
                state.relations[pairKey(winnerId, loserId)] = -20;
                addTimeline(`💰 ${l.flag} ${l.name}, ${w.name}'ye ${paid} M$ savaş tazminatı ödedi.`, 'econ');
                addInboxMessage('💰', `Savaş Tazminatı Alındı`, `${l.name} ile barış imzalandı ve hazinenize +${paid} M$ girdi.`, 'econ');
                showToast(`💰 +${paid} M$ tazminat alındı ve barış imzalandı!`, 'success');
            } else if (mode === 'partial') {
                state.relations[pairKey(winnerId, loserId)] = -40;
                addTimeline(`🗺️ ${w.flag} ${w.name}, ${l.flag} ${l.name} ile kısmi sınır barışı imzaladı.`, 'war');
                addInboxMessage('🗺️', `Kısmi Barış İmzalandı`, `${l.name} ile yapılan savaş sona erdi; fethedilen sınır eyaletleri sizde kaldı.`, 'war');
                showToast(`🗺️ Kısmi barış imzalandı, alınan eyaletler sende!`, 'success');
            }

            playSound('build');
            updateAllUI();
            saveGame(false);
        }

        // ============================================================
        // === DİNAMİK ANİ OLAY KARTLARI (RETURN MESAJLARI DÜZELTİLDİ) ===
        // ============================================================
        function buildContextualDecisionEvent() {
            const p = getPlayer();
            const myWars = Object.keys(state.wars).filter(k => pairHas(k, p.id));
            const pool = [];

            if (myWars.length > 0) {
                const war = state.wars[myWars[0]];
                const enemy = getCountry(war.attacker === p.id ? war.defender : war.attacker);
                if (enemy) {
                    pool.push({
                        icon: '⚔️',
                        title: `${enemy.name} Cephesinde İkmal Fırsatı`,
                        desc: `${enemy.name} ile süren savaşta sınır hattındaki birlikleriniz ek mühimmat ve destek bekliyor.`,
                        choices: [
                            { label: 'Tam Destek Gönder (-80 M$)', effect: 'Tüm tümenlere +15K takviye & İstikrar +2', apply: () => { p.treasury -= 80; p.stability = Math.min(100, p.stability + 2); p.army += 15; getPlayerDivisions().forEach(d => { d.strength = Math.min(d.maxStrength + 5, d.strength + 3); }); return `${enemy.name} cephesine tam destek ulaştı (+15K, +2 istikrar).`; } },
                            { label: 'Mevcut İmkânlarla Devam Et', effect: 'Hazine korunur, İstikrar -2', apply: () => { p.stability = Math.max(0, p.stability - 2); return 'Hazine korundu, ancak cephe morali biraz düştü (-2 istikrar).'; } }
                        ]
                    });
                }
            }

            if (p.treasury < 100 || p.stability < 62) {
                pool.push({
                    icon: '📉',
                    title: `${p.name} Ekonomisinde Reform Çağrısı`,
                    desc: `Vatandaşlar ve iş dünyası mevcut mali tablodan endişeli. Kabine acil bir paket sunuyor.`,
                    choices: [
                        { label: 'Kemer Sıkma & Vergi Reformu', effect: '+140 M$ hazine, İstikrar -5', apply: () => { p.treasury += 140; p.stability = Math.max(0, p.stability - 5); return 'Reform paketi onaylandı (+140 M$, -5 istikrar).'; } },
                        { label: 'Sosyal Destek Paketi (-60 M$)', effect: 'İstikrar +8', apply: () => { p.treasury -= 60; p.stability = Math.min(100, p.stability + 8); return 'Sosyal destek paketi halkı rahatlattı (-60 M$, +8 istikrar).'; } }
                    ]
                });
            }

            // Yalnızca GERÇEK KARA SINIRI olan ve SAVAŞTA/VASAL/MÜTTEFİK OLMAYAN ülkelerde sınır gerilimi çıkar!
            const borderRivals = COUNTRIES.filter(c => {
                if (c.id === p.id) return false;
                if (state.annexed && state.annexed[c.id]) return false;
                if (state.vassals && state.vassals[c.id] === p.id) return false;
                const wk = pairKey(p.id, c.id);
                if (state.wars && state.wars[wk]) return false;
                if (state.alliances && state.alliances[wk]) return false;
                if (!hasLandBorder(p.id, c.id)) return false;
                return (state.relations[wk] || 0) < -15;
            });
            if (borderRivals.length > 0) {
                const r = borderRivals[Math.floor(Math.random() * borderRivals.length)];
                pool.push({
                    icon: '🚨',
                    title: `${r.name} ile Sınır Gerilimi`,
                    desc: `Ortak kara sınırımızda ${r.name} devriyeleri hareketlendi. Kamuoyu güçlü bir yanıt bekliyor.`,
                    choices: [
                        { label: 'Sert Yanıt & Sınır Takviyesi', effect: 'İstikrar +4, İlişki -15, Ordu +5K', apply: () => { p.stability = Math.min(100, p.stability + 4); p.army += 5; const k = pairKey(p.id, r.id); state.relations[k] = Math.max(-100, (state.relations[k] || 0) - 15); return `${r.name} sınırına takviye gönderildi (+4 istikrar, +5K ordu, -15 ilişki).`; } },
                        { label: 'Arabuluculuk Çağrısı (-40 M$)', effect: 'İlişki +20, Barışçıl imaj', apply: () => { p.treasury -= 40; const k = pairKey(p.id, r.id); state.relations[k] = Math.min(100, (state.relations[k] || 0) + 20); return `${r.name} ile diplomatik yumuşama sağlandı (+20 ilişki).`; } }
                    ]
                });
            }

            // Kara sınırı OLMAYAN rakiplerde "Sınır Gerilimi" değil, "Diplomatik Kriz" çıkar!
            const distantRivals = COUNTRIES.filter(c => {
                if (c.id === p.id) return false;
                if (state.annexed && state.annexed[c.id]) return false;
                const wk = pairKey(p.id, c.id);
                if (state.wars && state.wars[wk]) return false;
                if (hasLandBorder(p.id, c.id)) return false;
                return (state.relations[wk] || 0) < -25;
            });
            if (distantRivals.length > 0) {
                const dr = distantRivals[Math.floor(Math.random() * distantRivals.length)];
                pool.push({
                    icon: '🌐',
                    title: `${dr.name} ile Diplomatik Kriz`,
                    desc: `${dr.name} dışişleri bakanlığı uluslararası bir toplantıda ${p.name} aleyhinde sert açıklamalar yaptı.`,
                    choices: [
                        { label: 'Büyükelçiyi Geri Çağır', effect: 'İstikrar +5, İlişki -18', apply: () => { p.stability = Math.min(100, p.stability + 5); const k = pairKey(p.id, dr.id); state.relations[k] = Math.max(-100, (state.relations[k] || 0) - 18); return `${dr.name} ile diplomatik tansiyon yükseldi (+5 istikrar).`; } },
                        { label: 'Ortak Bildiri Çağrısı (-35 M$)', effect: 'İlişki +18, Ticaret +2', apply: () => { p.treasury -= 35; p.trade += 2; const k = pairKey(p.id, dr.id); state.relations[k] = Math.min(100, (state.relations[k] || 0) + 18); return `${dr.name} ile kriz yumuşatıldı (+18 ilişki, +2 ticaret).`; } }
                    ]
                });
            }

            // ZENGİNLEŞTİRİLMİŞ YENİ OLAY KARTLARI ÇEŞİTLİLİĞİ
            pool.push(
                {
                    icon: '⚡',
                    title: `${p.name} Enerji & Doğal Kaynak Keşfi`,
                    desc: `Mühendisler yeni bir doğal gaz ve maden rezervi tespit etti. İşletme stratejisini seçin.`,
                    choices: [
                        { label: 'Devlet Yatırımı (-70 M$)', effect: '+170 M$ gelir & Ticaret +4', apply: () => { p.treasury += 100; p.trade += 4; return 'Yeni rezerv üretime alındı (+100 M$ net, +4 ticaret).'; } },
                        { label: 'Yabancı Konsorsiyuma Ver', effect: '+110 M$ anında hazine', apply: () => { p.treasury += 110; return 'İmtiyaz anlaşması imzalandı (+110 M$).'; } }
                    ]
                },
                {
                    icon: '🎉',
                    title: `Ulusal Kültür & Bayram Şenlikleri`,
                    desc: `Ülke genelinde düzenlenen kutlamalar ve festivaller halkın moralini zirveye taşıyor.`,
                    choices: [
                        { label: 'Görkemli Kutlamalar (-45 M$)', effect: 'İstikrar +10', apply: () => { p.treasury -= 45; p.stability = Math.min(100, p.stability + 10); return 'Coşkulu kutlamalar milli birliği güçlendirdi (+10 istikrar).'; } },
                        { label: 'Mütevazı Törenler', effect: 'İstikrar +3', apply: () => { p.stability = Math.min(100, p.stability + 3); return 'Bayram törenleri başarıyla tamamlandı (+3 istikrar).'; } }
                    ]
                },
                {
                    icon: '🛫',
                    title: `Turizm Rekoru & Küresel Tanıtım`,
                    desc: `${p.name} bu sezon yabancı ziyaretçi rekoru kırıyor.`,
                    choices: [
                        { label: 'Yeni Havalimanı & Tanıtım (-50 M$)', effect: '+130 M$ & Ticaret +5', apply: () => { p.treasury += 80; p.trade += 5; return 'Turizm yatırımı meyvesini verdi (+80 M$ net, +5 ticaret).'; } },
                        { label: 'Mevcut Kapasiteyle Devam Et', effect: '+65 M$ gelir', apply: () => { p.treasury += 65; return 'Turizm geliri hazineye eklendi (+65 M$).'; } }
                    ]
                },
                {
                    icon: '🛰️',
                    title: `Savunma Sanayii & Siber Güvenlik Fuarı`,
                    desc: `Yerli mühendisler yeni radar, uydu ve siber savunma projelerini tanıttı.`,
                    choices: [
                        { label: 'Savunmaya Fon Ayır (-65 M$)', effect: 'Ordu +14K, İstikrar +3', apply: () => { p.treasury -= 65; p.army += 14; p.stability = Math.min(100, p.stability + 3); return 'Yeni savunma sistemleri envantere girdi (+14K ordu).'; } },
                        { label: 'İhracat Anlaşması Yap', effect: '+95 M$ gelir', apply: () => { p.treasury += 95; return 'Savunma ihracatı kasayı doldurdu (+95 M$).'; } }
                    ]
                },
                {
                    icon: '🎓',
                    title: `Üniversite & Teknoloji Atılımı`,
                    desc: `Genç araştırmacılar yapay zeka ve üretim verimliliği alanında önemli bir buluş yaptı.`,
                    choices: [
                        { label: 'Araştırmayı Destekle (-55 M$)', effect: 'Ticaret +6, İstikrar +4', apply: () => { p.treasury -= 55; p.trade += 6; p.stability = Math.min(100, p.stability + 4); return 'Teknoloji hamlesi büyümeyi hızlandırdı (+6 ticaret, +4 istikrar).'; } },
                        { label: 'Özel Sektöre Devret', effect: '+70 M$ lisans geliri', apply: () => { p.treasury += 70; return 'Patent lisansı devredildi (+70 M$).'; } }
                    ]
                },
                {
                    icon: '🌊',
                    title: `Bölgesel Sel & Doğal Afet Alarmı`,
                    desc: `Şiddetli yağışlar birkaç eyalette altyapıya zarar verdi. Hızlı karar gerekiyor.`,
                    choices: [
                        { label: 'Tam Seferberlik (-70 M$)', effect: 'İstikrar +6, Halktan büyük destek', apply: () => { p.treasury -= 70; p.stability = Math.min(100, p.stability + 6); return 'Afet ekipleri yaraları hızla sardı (+6 istikrar).'; } },
                        { label: 'Sınırlı Yardım Paketi', effect: 'Hazine korunur, İstikrar -4', apply: () => { p.stability = Math.max(0, p.stability - 4); return 'Sınırlı yardım tepki çekti (-4 istikrar).'; } }
                    ]
                }
            );

            const friends = COUNTRIES.filter(c => c.id !== p.id && !(state.annexed && state.annexed[c.id]) && (state.relations[pairKey(p.id, c.id)] || 0) > 35);
            if (friends.length > 0) {
                const f = friends[Math.floor(Math.random() * friends.length)];
                pool.push({
                    icon: '🤝',
                    title: `${f.name} ile Yeni Yatırım Koridoru`,
                    desc: `Yakın ilişkileriniz sayesinde ${f.name} ortak enerji ve ticaret anlaşması teklif ediyor.`,
                    choices: [
                        { label: 'Anlaşmayı İmzala (+90 M$)', effect: '+90 M$, Ticaret +4', apply: () => { p.treasury += 90; p.trade += 4; return `${f.name} ile yatırım koridoru açıldı (+90 M$, +4 ticaret).`; } },
                        { label: 'Askeri İşbirliğine Çevir', effect: 'Ordu +10K, İlişki +10', apply: () => { p.army += 10; const k = pairKey(p.id, f.id); state.relations[k] = Math.min(100, (state.relations[k] || 0) + 10); return `${f.name} ile askeri işbirliği kuruldu (+10K ordu, +10 ilişki).`; } }
                    ]
                });
            }

            if ((state.oilPrice || 82) >= 105 || (state.oilPrice || 82) <= 68) {
                const high = (state.oilPrice || 82) >= 105;
                pool.push({
                    icon: '🛢️',
                    title: high ? `Küresel Petrol Zirvesi ($${state.oilPrice}/v)` : `Enerji Fiyatları Geriledi ($${state.oilPrice}/v)`,
                    desc: high ? 'Yüksek varil fiyatları bütçe dengelerini sarsıyor.' : 'Düşen fiyatlar ithalatçılara nefes aldırdı; rezerv depolama fırsatı doğdu.',
                    choices: [
                        { label: 'Stratejik Rezerv Hamlesi', effect: high ? '+120 M$ gelir' : '+120 M$ tasarruf', apply: () => { p.treasury += 120; return high ? 'Yüksek fiyattan rezerv satışı (+120 M$).' : 'Ucuz enerjiyle bütçe tasarrufu (+120 M$).'; } },
                        { label: 'Yenilenebilir Enerjiye Yatırım (-50 M$)', effect: 'Vergi +6 kalıcı', apply: () => { p.treasury -= 50; p.tax += 6; return 'Yenilenebilir enerji yatırımı başladı (+6 kalıcı vergi).'; } }
                    ]
                });
            }

            const finalPool = (pool.length > 0 ? pool : DECISION_EVENTS).filter(ev => ev.title !== window._lastEventTitle);
            const pick = (finalPool.length > 0 ? finalPool : DECISION_EVENTS)[Math.floor(Math.random() * (finalPool.length > 0 ? finalPool.length : DECISION_EVENTS.length))];
            if (pick) window._lastEventTitle = pick.title;
            return pick;
        }

        // Dışarı tıklayınca sağ ray popover'larını kapat
        document.addEventListener('click', e => {
            const mmp = document.getElementById('map-mode-popover');
            if (mmp && !mmp.classList.contains('hidden') && !mmp.contains(e.target) && !e.target.closest('button[onclick="toggleMapModePopover()"]')) {
                mmp.classList.add('hidden');
            }
            const sd = document.getElementById('settings-dropdown');
            if (sd && !sd.classList.contains('hidden') && !sd.contains(e.target) && !e.target.closest('#settings-wrapper')) {
                sd.classList.add('hidden');
            }
        });
    </script>


        <script>
        // ============================================================
        // STRATEJİ & KÜRESEL YÖNETİM MERKEZİ (11 YENİ SİSTEM)
        // ============================================================
        const GS_GENERALS = [
            { id: 'gen_kara', name: 'Org. Demir Kaya', role: 'Kara Taktisyeni', icon: '⚔️', bonus: '+%15 Kara Saldırı', cost: 0 },
            { id: 'gen_sav', name: 'Org. Alper Yıldız', role: 'Savunma Uzmanı', icon: '🛡️', bonus: '+%18 Savunma & İstikrar', cost: 0 },
            { id: 'adm_deniz', name: 'Oramiral Deniz Aksoy', role: 'Donanma Komutanı', icon: '⚓', bonus: '+%25 Deniz Gücü', cost: 0 },
            { id: 'gen_iha', name: 'Tümg. Selim Arslan', role: 'İHA / SİHA Uzmanı', icon: '🛩️', bonus: '+%20 Hava & Füze Etkisi', cost: 0 },
            { id: 'gen_loj', name: 'Korg. Emre Şahin', role: 'Lojistik & İkmal', icon: '📦', bonus: '+%15 Vergi & Hızlı Takviye', cost: 0 },
            { id: 'gen_dip', name: 'Büyükelçi Leyla Aydın', role: 'Stratejik İstihbarat', icon: '🕵️', bonus: '+%25 İstihbarat Başarısı', cost: 0 }
        ];

        const GS_NUCLEAR_STAGES = [
            { name: 'Temel Nükleer Araştırma', cost: 520, desc: 'Bilim ekibi ve araştırma reaktörü kurulur.' },
            { name: 'Uranyum Zenginleştirme', cost: 680, desc: 'Yüksek güvenlikli santrifüj tesisi devreye girer.' },
            { name: 'Füze Başlığı Entegrasyonu', cost: 840, desc: 'Balistik füze taşıyıcı sistem hazırlanır.' },
            { name: 'Stratejik Caydırıcılık', cost: 1040, desc: 'Nihai caydırıcılık! Düşman saldırıları azalır, +60K caydırıcı güç.' }
        ];

        const GS_UN_RESOLUTIONS = [
            { id: 'un_energy', title: 'Küresel Enerji İstikrar Paktı', desc: 'Tüm üyelere +12 petrol ve +3 istikrar sağlar.', cost: 40, effectText: '+12 Petrol, +3 İstikrar' },
            { id: 'un_trade', title: 'Serbest Deniz Ticareti Koridoru', desc: 'Liman ve ticaret gelirlerini küresel ölçekte artırır.', cost: 50, effectText: '+18 Vergi/Ticaret, +70 M$' },
            { id: 'un_peace', title: 'BM Barış Gücü & Ateşkes Çağrısı', desc: 'Aktif savaşlarda yorgunluğu azaltır, istikrarı yükseltir.', cost: 35, effectText: '+5 İstikrar, +20 İlişki' }
        ];

        let gsCurrentTab = 'defense';
        let gsSelectedTarget = null;
        let _gsPausedBefore = false;

        function ensureGS() {
            if (!state) return null;
            if (!state.gs) {
                state.gs = {
                    airDefenseLevel: 0,
                    nuclearStage: 0,
                    activeGeneralId: null,
                    ownedGenerals: [],
                    embargoes: {},
                    intelReports: {},
                    claimedGoals: {},
                    resources: { gas: 18, mineral: 22, chip: 10 },
                    interceptedCount: 0,
                    unVoted: {}
                };
            }
            if (!state.gs.resources) state.gs.resources = { gas: 18, mineral: 22, chip: 10 };
            if (!state.gs.embargoes) state.gs.embargoes = {};
            if (!state.gs.intelReports) state.gs.intelReports = {};
            if (!state.gs.claimedGoals) state.gs.claimedGoals = {};
            if (!state.gs.ownedGenerals) state.gs.ownedGenerals = [];
            if (!state.gs.unVoted) state.gs.unVoted = {};
            return state.gs;
        }

        function openGrandStrategyModal(tab) {
            ensureGS();
            if (tab) gsCurrentTab = tab;
            const modal = document.getElementById('gs-modal');
            if (!modal) return;
            _gsPausedBefore = !!state.rtRunning;
            if (state.rtRunning && typeof toggleRealTime === 'function') toggleRealTime();
            modal.classList.remove('hidden');
            renderGrandStrategyModal();
        }

        document.addEventListener('keydown', e => {
            if (e.key === 'Escape') {
                const gm = document.getElementById('gs-modal');
                if (gm && !gm.classList.contains('hidden')) closeGrandStrategyModal();
            }
        });

        // Periyodik Birleşmiş Milletler (BM) Özel Oylama Kartı Sistemi
        const UN_SUMMIT_CARDS = [
            { id: 's_energy', icon: '⛽', title: 'Küresel Enerji Fiyat Tavanı', desc: 'Üye devletler petrol ve doğalgaz piyasalarında ortak fiyat tavanı oyluyor.', passText: '+14 Petrol, +90 M$ ticaret tasarrufu, +3 İstikrar', failText: 'Enerji piyasalarında dalgalanma (-35 M$, -2 İstikrar)', applyPass: p => { p.oil += 14; p.treasury += 90; p.stability = Math.min(100, p.stability + 3); }, applyFail: p => { p.treasury -= 35; p.stability = Math.max(0, p.stability - 2); } },
            { id: 's_peace', icon: '🕊️', title: 'BM Ateşkes & Barış Gücü Çağrısı', desc: 'Tüm bölgelerdeki sıcak çatışmaların durdurulması ve barış gücü gönderilmesi oylanıyor.', passText: '+6 İstikrar, savaş yorgunluğu -6', failText: 'Gerilim tırmandı (-3 İstikrar)', applyPass: p => { p.stability = Math.min(100, p.stability + 6); state.warExhaustion = Math.max(0, (state.warExhaustion || 0) - 6); }, applyFail: p => { p.stability = Math.max(0, p.stability - 3); } },
            { id: 's_trade', icon: '🚢', title: 'Uluslararası Serbest Deniz Koridoru', desc: 'Stratejik boğaz ve ticaret hatlarında gümrüksüz geçiş anlaşması masada.', passText: '+110 M$ nakit, +14 Vergi/Ticaret', failText: 'Koridor reddedildi (-20 M$)', applyPass: p => { p.treasury += 110; p.tax += 14; }, applyFail: p => { p.treasury -= 20; } },
            { id: 's_arms', icon: '🛡️', title: 'Küresel Silahlanma Sınırlaması', desc: 'Ağır silah ve ordu harcamalarına uluslararası kota getirilmesi oylanıyor.', passText: 'Bakım giderleri azaldı (+75 M$), +4 İstikrar', failText: 'Silahlanma yarışı hızlandı (-45 M$)', applyPass: p => { p.treasury += 75; p.stability = Math.min(100, p.stability + 4); }, applyFail: p => { p.treasury -= 45; } },
            { id: 's_climate', icon: '🌱', title: 'Küresel İklim & Yeşil Yatırım Fonu', desc: 'Temiz enerji ve doğa koruma projeleri için ortak BM fonu dağıtılacak.', passText: '+120 M$ yeşil destek fonu, +4 İstikrar', failText: 'Fon oluşturulamadı (-1 İstikrar)', applyPass: p => { p.treasury += 120; p.stability = Math.min(100, p.stability + 4); }, applyFail: p => { p.stability = Math.max(0, p.stability - 1); } },
            { id: 's_tech', icon: '🤖', title: 'Uluslararası Çip & Yapay Zeka Paylaşımı', desc: 'Ülkeler arasında kritik teknoloji ve yarı iletken erişimi anlaşması oylanıyor.', passText: '+8 Çip, +12 Vergi, +55 M$', failText: 'Teknoloji ambargosu sertleşti (-30 M$)', applyPass: p => { const gs = ensureGS(); gs.resources.chip += 8; p.tax += 12; p.treasury += 55; }, applyFail: p => { p.treasury -= 30; } }
        ];
        let _activeUNCard = null;
        let _unPausedBefore = false;

        function openUNSummitCard() {
            const modal = document.getElementById('un-summit-modal');
            const body = document.getElementById('un-summit-body');
            if (!modal || !body || !state || !state.playerId) return;
            _activeUNCard = UN_SUMMIT_CARDS[(Math.floor(state.turn / 5) + Math.floor(Math.random() * UN_SUMMIT_CARDS.length)) % UN_SUMMIT_CARDS.length];
            _unPausedBefore = !!state.rtRunning;
            if (state.rtRunning && typeof toggleRealTime === 'function') toggleRealTime();
            body.innerHTML = `
                <div class="text-center space-y-1.5">
                    <div class="text-3xl">${_activeUNCard.icon}</div>
                    <h3 class="text-sm sm:text-base font-extrabold text-white">${_activeUNCard.title}</h3>
                    <p class="text-[11px] text-stone-300">${_activeUNCard.desc}</p>
                </div>
                <div class="rounded-xl bg-stone-950/70 border border-sky-500/30 p-2.5 text-[11px] space-y-1">
                    <div class="text-emerald-300"><b>Kabul edilirse:</b> ${_activeUNCard.passText}</div>
                    <div class="text-rose-300"><b>Reddedilirse:</b> ${_activeUNCard.failText}</div>
                </div>
                <div class="grid grid-cols-3 gap-2 pt-1">
                    <button type="button" onclick="castUNSummitVote('yes')" class="py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold text-xs cursor-pointer">✅ Evet</button>
                    <button type="button" onclick="castUNSummitVote('no')" class="py-2 rounded-xl bg-rose-600 hover:bg-rose-500 text-white font-extrabold text-xs cursor-pointer">❌ Hayır</button>
                    <button type="button" onclick="castUNSummitVote('abstain')" class="py-2 rounded-xl bg-stone-700 hover:bg-stone-600 text-white font-extrabold text-xs cursor-pointer">➖ Çekimser</button>
                </div>
            `;
            modal.classList.remove('hidden');
            playSound('click');
        }

        function castUNSummitVote(vote) {
            const p = getPlayer();
            const body = document.getElementById('un-summit-body');
            if (!p || !body || !_activeUNCard) return;
            const allies = Object.keys(state.alliances || {}).filter(k => pairHas(k, p.id)).length;
            let yes = 85 + Math.floor(Math.random() * 55) + allies * 6;
            let no = 80 + Math.floor(Math.random() * 55);
            let abs = 25 + Math.floor(Math.random() * 20);
            if (vote === 'yes') yes += 22 + allies * 4;
            if (vote === 'no') no += 24 + allies * 4;
            const passed = yes >= no;
            if (passed) _activeUNCard.applyPass(p);
            else _activeUNCard.applyFail(p);
            addTimeline(`🌐 BM Oylaması (${_activeUNCard.title}): ${passed ? 'KABUL EDİLDİ' : 'REDDEDİLDİ'} (${yes}-${no})`, 'info');
            playSound('complete');
            body.innerHTML = `
                <div class="text-center space-y-2 py-1">
                    <div class="text-2xl font-extrabold ${passed ? 'text-emerald-400' : 'text-rose-400'}">${passed ? '✅ KARAR KABUL EDİLDİ' : '❌ KARAR REDDEDİLDİ'}</div>
                    <div class="text-xs text-stone-300">Sizin oyunuz: <b>${vote === 'yes' ? 'Evet' : (vote === 'no' ? 'Hayır' : 'Çekimser')}</b></div>
                    <div class="grid grid-cols-3 gap-1.5 text-center text-[11px] pt-1">
                        <div class="rounded-lg bg-emerald-950/60 border border-emerald-500/40 p-1.5"><div class="font-extrabold text-emerald-300">${yes}</div><div class="text-[9px] text-stone-400">Evet</div></div>
                        <div class="rounded-lg bg-rose-950/60 border border-rose-500/40 p-1.5"><div class="font-extrabold text-rose-300">${no}</div><div class="text-[9px] text-stone-400">Hayır</div></div>
                        <div class="rounded-lg bg-stone-900 border border-stone-700 p-1.5"><div class="font-extrabold text-stone-200">${abs}</div><div class="text-[9px] text-stone-400">Çekimser</div></div>
                    </div>
                    <div class="rounded-xl bg-stone-950/80 border border-amber-500/35 p-2 text-[11px] text-amber-200">${passed ? _activeUNCard.passText : _activeUNCard.failText}</div>
                    <button type="button" onclick="closeUNSummitCard()" class="mt-2 px-5 py-2 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 font-extrabold text-xs cursor-pointer">← Haritaya Dön</button>
                </div>
            `;
            updateAllUI();
        }

        function closeUNSummitCard() {
            const modal = document.getElementById('un-summit-modal');
            if (modal) modal.classList.add('hidden');
            if (_unPausedBefore && !state.rtRunning && typeof toggleRealTime === 'function') toggleRealTime();
        }

        function closeGrandStrategyModal() {
            const modal = document.getElementById('gs-modal');
            if (modal) modal.classList.add('hidden');
            if (_gsPausedBefore && !state.rtRunning && typeof toggleRealTime === 'function') toggleRealTime();
        }

        function setGSTab(tab) {
            gsCurrentTab = tab;
            renderGrandStrategyModal();
        }

        function getGSGoals() {
            const p = getPlayer();
            const gs = ensureGS();
            const lb = typeof getLeaderboard === 'function' ? getLeaderboard() : [];
            const rank = lb.findIndex(x => x.country.id === p.id) + 1 || 99;
            const allies = Object.keys(state.alliances || {}).filter(k => pairHas(k, p.id)).length;
            const annexed = Object.values(state.annexed || {}).filter(v => v === p.id).length;
            const ports = (COASTAL_PORTS && COASTAL_PORTS[p.id]) ? COASTAL_PORTS[p.id].length : 0;
            return [
                { id: 'g_rank10', title: 'İlk 10 Küresel Güç', prog: `#${rank} / İlk 10`, done: rank <= 10, reward: 220, stab: 4 },
                { id: 'g_dome', title: 'Tam Savunma Kubbesi', prog: `Seviye ${gs.airDefenseLevel}/3`, done: gs.airDefenseLevel >= 3, reward: 180, stab: 5 },
                { id: 'g_ally', title: 'Bölgesel İttifak Ağı', prog: `${allies}/3 Müttefik`, done: allies >= 3, reward: 150, stab: 3 },
                { id: 'g_tech', title: 'Teknoloji Lideri', prog: `${state.researchedTechs.length}/8 Teknoloji`, done: state.researchedTechs.length >= 8, reward: 240, stab: 4 },
                { id: 'g_emp', title: 'Yükselen İmparatorluk', prog: `${annexed}/3 İlhak`, done: annexed >= 3, reward: 300, stab: 5 },
                { id: 'g_port', title: 'Deniz Hakimiyeti', prog: `${ports} Kıyı Limanı`, done: ports >= 2, reward: 140, stab: 3 }
            ];
        }

        function renderGrandStrategyModal() {
            const body = document.getElementById('gs-body');
            if (!body) return;
            const p = getPlayer();
            const gs = ensureGS();
            if (!p || !gs) return;

            document.querySelectorAll('.gs-tab').forEach(btn => {
                const active = btn.getAttribute('data-gst') === gsCurrentTab;
                btn.className = `gs-tab px-2.5 py-1 rounded-lg font-bold whitespace-nowrap cursor-pointer transition-all ${active ? 'bg-amber-500 text-slate-950' : 'bg-stone-800/80 text-stone-300 hover:bg-stone-700'}`;
            });

            if (gsCurrentTab === 'defense') {
                const nextDomeCost = 140 + gs.airDefenseLevel * 110;
                const chancePct = Math.min(80, gs.airDefenseLevel * 22);
                const nextNuc = GS_NUCLEAR_STAGES[gs.nuclearStage];
                body.innerHTML = `
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                        <div class="rounded-xl bg-stone-950/70 border border-sky-500/35 p-3 flex flex-col gap-2">
                            <div class="flex items-center justify-between">
                                <span class="font-extrabold text-sky-300">🛡️ Hava Savunma Kubbesi</span>
                                <span class="text-[10px] font-bold px-1.5 py-0.5 rounded bg-sky-500/20 text-sky-200">Seviye ${gs.airDefenseLevel}/3</span>
                            </div>
                            <div class="text-[11px] text-stone-300">Gelen düşman füzelerini havada vurma şansı: <b class="text-emerald-400">%${chancePct}</b></div>
                            <div class="text-[10px] text-stone-400">Engellenen toplam füze: <b class="text-amber-300">${gs.interceptedCount || 0}</b></div>
                            <button onclick="upgradeAirDefense()" ${gs.airDefenseLevel >= 3 ? 'disabled' : ''} class="mt-auto py-1.5 rounded-lg text-[11px] font-bold cursor-pointer ${gs.airDefenseLevel >= 3 ? 'bg-emerald-900/50 text-emerald-300' : 'bg-sky-600 hover:bg-sky-500 text-white'}">${gs.airDefenseLevel >= 3 ? 'Maksimum Seviye Aktif ✓' : `Kubbe Yükselt (-${nextDomeCost} M$)`}</button>
                        </div>
                        <div class="rounded-xl bg-stone-950/70 border border-rose-500/35 p-3 flex flex-col gap-2">
                            <div class="flex items-center justify-between">
                                <span class="font-extrabold text-rose-300">☢️ Nükleer Caydırıcılık</span>
                                <span class="text-[10px] font-bold px-1.5 py-0.5 rounded bg-rose-500/20 text-rose-200">Aşama ${gs.nuclearStage}/4</span>
                            </div>
                            <div class="w-full h-2 rounded-full bg-stone-800 overflow-hidden"><div class="h-full bg-gradient-to-r from-amber-500 to-rose-500" style="width:${gs.nuclearStage * 25}%"></div></div>
                            <div class="text-[11px] text-stone-300">${nextNuc ? `Sıradaki: <b>${nextNuc.name}</b> — ${nextNuc.desc}` : 'Stratejik nükleer caydırıcılık tamamlandı! Rakipler saldırıdan çekiniyor.'}</div>
                            <button onclick="advanceNuclearProgram()" ${!nextNuc ? 'disabled' : ''} class="mt-auto py-1.5 rounded-lg text-[11px] font-bold cursor-pointer ${!nextNuc ? 'bg-emerald-900/50 text-emerald-300' : 'bg-rose-600 hover:bg-rose-500 text-white'}">${!nextNuc ? 'Caydırıcılık Aktif ✓' : `Aşamayı Başlat (-${nextNuc.cost} M$)`}</button>
                        </div>
                    </div>
                `;
            } else if (gsCurrentTab === 'command') {
                const lowLoyalty = [];
                Object.values(state.provinces || {}).flat().forEach(pr => {
                    if (pr.ownerId === p.id && pr.loyalty < 65) lowLoyalty.push(pr);
                });
                body.innerHTML = `
                    <div class="font-extrabold text-amber-300 mb-1">🎖️ Generaller & Amiraller</div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                        ${GS_GENERALS.map(g => {
                            const owned = gs.ownedGenerals.includes(g.id);
                            const active = gs.activeGeneralId === g.id;
                            return `<div class="rounded-xl bg-stone-950/70 border ${active ? 'border-amber-400' : 'border-stone-700/70'} p-2.5 flex items-center justify-between gap-2">
                                <div class="min-w-0">
                                    <div class="font-bold text-stone-100 truncate">${g.icon} ${g.name}</div>
                                    <div class="text-[10px] text-stone-400">${g.role} · <span class="text-emerald-400 font-semibold">${g.bonus}</span></div>
                                </div>
                                ${active
                                    ? '<span class="text-[10px] font-bold px-2 py-1 rounded bg-amber-500/20 text-amber-300 shrink-0">Görevde</span>'
                                    : (owned
                                        ? `<button onclick="assignGeneral('${g.id}')" class="px-2 py-1 rounded-lg bg-sky-600 hover:bg-sky-500 text-white text-[10px] font-bold cursor-pointer shrink-0">Ata</button>`
                                        : `<button onclick="hireGeneral('${g.id}')" class="px-2 py-1 rounded-lg bg-amber-600 hover:bg-amber-500 text-white text-[10px] font-bold cursor-pointer shrink-0">-${g.cost === 0 ? 'Ücretsiz' : g.cost + ' M$'}</button>`)}
                            </div>`;
                        }).join('')}
                    </div>
                    <div class="font-extrabold text-rose-300 pt-2">🔥 İsyan & Partizan Riskli Bölgeler (${lowLoyalty.length})</div>
                    ${lowLoyalty.length === 0
                        ? '<div class="rounded-xl bg-emerald-950/30 border border-emerald-500/30 p-2.5 text-emerald-300">Tüm bölgelerinde halk sadakati yüksek. Aktif isyan riski yok!</div>'
                        : `<div class="space-y-1.5">${lowLoyalty.slice(0, 6).map(pr => `
                            <div class="rounded-lg bg-stone-950/70 border border-rose-500/30 px-2.5 py-1.5 flex items-center justify-between gap-2">
                                <span><b>${pr.name}</b> — Sadakat <span class="text-rose-400 font-bold">%${Math.round(pr.loyalty)}</span></span>
                                <div class="flex gap-1 shrink-0">
                                    <button onclick="pacifyProvince('${pr.id}', 'invest')" class="px-2 py-0.5 rounded bg-emerald-700 hover:bg-emerald-600 text-white text-[10px] font-bold cursor-pointer">Yatırım (-30 M$)</button>
                                    <button onclick="pacifyProvince('${pr.id}', 'crack')" class="px-2 py-0.5 rounded bg-rose-700 hover:bg-rose-600 text-white text-[10px] font-bold cursor-pointer">Bastır</button>
                                </div>
                            </div>`).join('')}</div>`}
                `;
            } else if (gsCurrentTab === 'intel') {
                const targets = COUNTRIES.filter(c => c.id !== p.id && !(state.annexed && state.annexed[c.id])).slice(0, 80);
                if (!gsSelectedTarget || !getCountry(gsSelectedTarget)) gsSelectedTarget = targets[0] ? targets[0].id : null;
                const tc = getCountry(gsSelectedTarget);
                const report = gs.intelReports[gsSelectedTarget];
                const embargoed = !!gs.embargoes[gsSelectedTarget];
                body.innerHTML = `
                    <div class="flex flex-wrap items-center gap-2">
                        <label class="text-stone-300 font-bold">Hedef Ülke:</label>
                        <select onchange="gsSelectedTarget=this.value; renderGrandStrategyModal();" class="bg-stone-900 border border-stone-700 rounded-lg px-2 py-1 text-xs text-stone-100 flex-1 min-w-[160px]">
                            ${targets.map(c => `<option value="${c.id}" ${c.id === gsSelectedTarget ? 'selected' : ''}>${c.flag} ${c.name}</option>`).join('')}
                        </select>
                    </div>
                    ${tc ? `
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-1.5">
                        <button onclick="runIntelOp('report')" class="rounded-xl bg-sky-700 hover:bg-sky-600 text-white p-2 font-bold text-[11px] cursor-pointer">📋 Rapor Al<br><span class="text-[9px] opacity-80">-25 M$</span></button>
                        <button onclick="runIntelOp('sabotage')" class="rounded-xl bg-amber-700 hover:bg-amber-600 text-white p-2 font-bold text-[11px] cursor-pointer">💣 Sabotaj<br><span class="text-[9px] opacity-80">-55 M$</span></button>
                        <button onclick="runIntelOp('dissident')" class="rounded-xl bg-purple-700 hover:bg-purple-600 text-white p-2 font-bold text-[11px] cursor-pointer">🗣️ Muhalif Destek<br><span class="text-[9px] opacity-80">-65 M$</span></button>
                        <button onclick="toggleEmbargo('${tc.id}')" class="rounded-xl ${embargoed ? 'bg-emerald-700 hover:bg-emerald-600' : 'bg-rose-700 hover:bg-rose-600'} text-white p-2 font-bold text-[11px] cursor-pointer">${embargoed ? '✓ Ambargo Kaldır' : '🚫 Ambargo Uygula'}<br><span class="text-[9px] opacity-80">${embargoed ? 'Aktif' : 'Ticaret Kes'}</span></button>
                    </div>
                    ${report ? `<div class="rounded-xl bg-stone-950/80 border border-sky-500/35 p-2.5 text-[11px]">
                        <div class="font-bold text-sky-300 mb-1">Gizli İstihbarat Raporu: ${tc.flag} ${tc.name}</div>
                        Hazine: <b>${report.treasury} M$</b> · Ordu: <b>${report.army}K</b> · İstikrar: <b>%${report.stability}</b> · Vergi: <b>${report.tax}</b>
                    </div>` : ''}
                    ` : ''}
                `;
            } else if (gsCurrentTab === 'peace') {
                const myWars = Object.keys(state.wars || {}).filter(wk => pairHas(wk, p.id));
                body.innerHTML = `
                    <div class="font-extrabold text-amber-300">🕊️ Barış Masası (Aktif Savaşlar: ${myWars.length})</div>
                    ${myWars.length === 0
                        ? '<div class="rounded-xl bg-stone-950/60 border border-stone-700/60 p-2.5 text-stone-400">Şu anda yürütülen aktif bir savaş yok.</div>'
                        : `<div class="space-y-2">${myWars.map(wk => {
                            const w = state.wars[wk];
                            const eid = w.attacker === p.id ? w.defender : w.attacker;
                            const ec = getCountry(eid);
                            if (!ec) return '';
                            return `<div class="rounded-xl bg-stone-950/75 border border-amber-500/30 p-2.5 flex flex-col gap-2">
                                <div class="flex items-center justify-between">
                                    <span class="font-bold text-stone-100">${ec.flag} ${ec.name} ile Savaş</span>
                                    <span class="text-[10px] text-amber-300">İlerleme: %${Math.round(w.progress)}</span>
                                </div>
                                <div class="grid grid-cols-3 gap-1.5">
                                    <button onclick="signPeaceDeal('${wk}', 'reparations')" class="py-1 rounded-lg bg-emerald-700 hover:bg-emerald-600 text-white text-[10px] font-bold cursor-pointer">💰 Tazminat Al</button>
                                    <button onclick="signPeaceDeal('${wk}', 'vassal')" class="py-1 rounded-lg bg-sky-700 hover:bg-sky-600 text-white text-[10px] font-bold cursor-pointer">👑 Vasallaştır</button>
                                    <button onclick="signPeaceDeal('${wk}', 'white')" class="py-1 rounded-lg bg-stone-700 hover:bg-stone-600 text-white text-[10px] font-bold cursor-pointer">🤝 Beyaz Barış</button>
                                </div>
                            </div>`;
                        }).join('')}</div>`}
                    <div class="font-extrabold text-sky-300 pt-2">🌐 Birleşmiş Milletler / Küresel Oylama</div>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
                        ${GS_UN_RESOLUTIONS.map(r => {
                            const voted = !!gs.unVoted[r.id];
                            return `<div class="rounded-xl bg-stone-950/70 border border-sky-500/30 p-2.5 flex flex-col gap-1.5">
                                <div class="font-bold text-sky-200">${r.title}</div>
                                <div class="text-[10px] text-stone-400">${r.desc}</div>
                                <div class="text-[10px] text-emerald-400 font-bold">${r.effectText}</div>
                                <button onclick="voteUNResolution('${r.id}')" ${voted ? 'disabled' : ''} class="mt-auto py-1 rounded-lg text-[10px] font-bold cursor-pointer ${voted ? 'bg-emerald-900/50 text-emerald-300' : 'bg-sky-600 hover:bg-sky-500 text-white'}">${voted ? 'Kabul Edildi ✓' : `Oyla & Destekle (-${r.cost} M$)`}</button>
                            </div>`;
                        }).join('')}
                    </div>
                `;
            } else if (gsCurrentTab === 'trade') {
                const goals = getGSGoals();
                const res = gs.resources;
                body.innerHTML = `
                    <div class="font-extrabold text-amber-300">⛏️ Stratejik Kaynaklar</div>
                    <div class="grid grid-cols-4 gap-1.5 text-center">
                        <div class="rounded-xl bg-stone-950/75 border border-stone-700 p-2"><div class="text-base">🛢️</div><div class="font-bold text-amber-300">${p.oil}</div><div class="text-[9px] text-stone-400">Petrol</div></div>
                        <div class="rounded-xl bg-stone-950/75 border border-stone-700 p-2"><div class="text-base">🔥</div><div class="font-bold text-sky-300">${res.gas}</div><div class="text-[9px] text-stone-400">Doğalgaz</div></div>
                        <div class="rounded-xl bg-stone-950/75 border border-stone-700 p-2"><div class="text-base">⛏️</div><div class="font-bold text-stone-200">${res.mineral}</div><div class="text-[9px] text-stone-400">Maden</div></div>
                        <div class="rounded-xl bg-stone-950/75 border border-stone-700 p-2"><div class="text-base">💾</div><div class="font-bold text-emerald-300">${res.chip}</div><div class="text-[9px] text-stone-400">Çip</div></div>
                    </div>
                    <div class="grid grid-cols-2 sm:grid-cols-5 gap-1.5">
                        <button onclick="buildMapSite('mine')" class="py-1.5 rounded-lg bg-slate-700 hover:bg-slate-600 text-white text-[10px] font-bold cursor-pointer">⛏️ Maden (-85)</button>
                        <button onclick="buildMapSite('oil')" class="py-1.5 rounded-lg bg-sky-700 hover:bg-sky-600 text-white text-[10px] font-bold cursor-pointer">⛽ Petrol (-95)</button>
                        <button onclick="buildMapSite('airport')" class="py-1.5 rounded-lg bg-indigo-700 hover:bg-indigo-600 text-white text-[10px] font-bold cursor-pointer">✈️ Havaalanı (-110)</button>
                        <button onclick="buildMapSite('radar')" class="py-1.5 rounded-lg bg-emerald-700 hover:bg-emerald-600 text-white text-[10px] font-bold cursor-pointer">📡 Radar (-100)</button>
                        <button onclick="buyStrategicResources()" class="py-1.5 rounded-lg bg-amber-600 hover:bg-amber-500 text-white text-[10px] font-bold cursor-pointer">📦 İthal (-65)</button>
                    </div>
                    <div class="font-extrabold text-emerald-300 pt-1">🏆 Ulusal Hedefler & Başarımlar</div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                        ${goals.map(g => {
                            const claimed = !!gs.claimedGoals[g.id];
                            return `<div class="rounded-xl bg-stone-950/70 border ${g.done ? 'border-emerald-400/60' : 'border-stone-700/70'} p-2.5 flex items-center justify-between gap-2">
                                <div class="min-w-0">
                                    <div class="font-bold text-stone-100 truncate">${g.title}</div>
                                    <div class="text-[10px] text-stone-400">${g.prog} · Ödül: +${g.reward} M$</div>
                                </div>
                                ${claimed
                                    ? '<span class="text-[10px] text-emerald-400 font-bold shrink-0">Alındı ✓</span>'
                                    : (g.done
                                        ? `<button onclick="claimGoalReward('${g.id}', ${g.reward}, ${g.stab})" class="px-2 py-1 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white text-[10px] font-bold cursor-pointer shrink-0">Ödül Al</button>`
                                        : '<span class="text-[10px] text-stone-500 font-bold shrink-0">Sürüyor</span>')}
                            </div>`;
                        }).join('')}
                    </div>
                `;
            }
        }

        function upgradeAirDefense() {
            const p = getPlayer(), gs = ensureGS();
            if (gs.airDefenseLevel >= 3) return;
            const cost = 140 + gs.airDefenseLevel * 110;
            if (p.treasury < cost) return showToast(`Yetersiz bütçe! (${cost} M$ gerekli)`, 'warn');
            p.treasury -= cost;
            gs.airDefenseLevel += 1;
            playSound('complete');
            showToast(`🛡️ Hava Savunma Kubbesi Seviye ${gs.airDefenseLevel} aktif!`, 'success');
            updateAllUI(); renderGrandStrategyModal();
        }
        function advanceNuclearProgram() {
            const p = getPlayer(), gs = ensureGS();
            const st = GS_NUCLEAR_STAGES[gs.nuclearStage];
            if (!st) return;
            if (p.treasury < st.cost) return showToast(`Yetersiz bütçe! (${st.cost} M$ gerekli)`, 'warn');
            p.treasury -= st.cost;
            gs.nuclearStage += 1;
            if (gs.nuclearStage === 4) {
                p.army += 60;
                p.stability = Math.min(100, p.stability + 4);
                addTimeline(`☢️ ${p.flag} ${p.name} stratejik nükleer caydırıcılığı tamamladı!`, 'war');
            }
            playSound('complete');
            showToast(`☢️ ${st.name} tamamlandı!`, 'success');
            updateAllUI(); renderGrandStrategyModal();
        }
        function hireGeneral(id) {
            const p = getPlayer(), gs = ensureGS();
            const g = GS_GENERALS.find(x => x.id === id);
            if (!g || p.treasury < g.cost) return showToast('Yetersiz bütçe!', 'warn');
            p.treasury -= g.cost;
            gs.ownedGenerals.push(id);
            gs.activeGeneralId = id;
            p.army += 10;
            playSound('complete');
            showToast(`🎖️ ${g.name} göreve atandı! (${g.bonus})`, 'success');
            updateAllUI(); renderGrandStrategyModal();
        }
        function assignGeneral(id) {
            const gs = ensureGS();
            gs.activeGeneralId = id;
            const g = GS_GENERALS.find(x => x.id === id);
            showToast(`🎖️ Aktif komutan: ${g ? g.name : id}`, 'info');
            renderGrandStrategyModal();
        }
        function pacifyProvince(provId, mode) {
            const p = getPlayer();
            const pr = findProvinceById(provId);
            if (!pr) return;
            if (mode === 'invest') {
                if (p.treasury < 30) return showToast('30 M$ gerekli!', 'warn');
                p.treasury -= 30;
                pr.loyalty = Math.min(100, pr.loyalty + 28);
                showToast(`${pr.name} yatırım aldı (+28 sadakat).`, 'success');
            } else {
                pr.loyalty = Math.min(100, pr.loyalty + 16);
                p.stability = Math.max(0, p.stability - 1);
                showToast(`${pr.name} bölgesinde isyan bastırıldı.`, 'warn');
            }
            updateAllUI(); renderGrandStrategyModal();
        }
        function runIntelOp(op) {
            const p = getPlayer(), gs = ensureGS(), tc = getCountry(gsSelectedTarget);
            if (!tc) return;
            const cost = op === 'report' ? 25 : (op === 'sabotage' ? 55 : 65);
            if (p.treasury < cost) return showToast(`Yetersiz bütçe! (${cost} M$ gerekli)`, 'warn');
            p.treasury -= cost;
            if (op === 'report') {
                gs.intelReports[tc.id] = { treasury: tc.treasury, army: tc.army, stability: tc.stability, tax: tc.tax };
                showToast(`📋 ${tc.name} gizli raporu alındı!`, 'success');
            } else if (op === 'sabotage') {
                tc.treasury = Math.max(0, tc.treasury - 95);
                tc.tax = Math.max(5, tc.tax - 6);
                showToast(`💣 ${tc.name} altyapısına sabotaj yapıldı!`, 'success');
            } else {
                tc.stability = Math.max(10, tc.stability - 14);
                showToast(`🗣️ ${tc.name} içinde muhalifler desteklendi (-14 istikrar).`, 'success');
            }
            playSound('complete');
            updateAllUI(); renderGrandStrategyModal();
        }
        function toggleEmbargo(cid) {
            const gs = ensureGS(), tc = getCountry(cid);
            if (!tc) return;
            if (gs.embargoes[cid]) {
                delete gs.embargoes[cid];
                showToast(`${tc.name} ambargosu kaldırıldı.`, 'info');
            } else {
                gs.embargoes[cid] = true;
                tc.trade = Math.max(0, Math.round(tc.trade * 0.7));
                state.relations[pairKey(state.playerId, cid)] = Math.max(-100, (state.relations[pairKey(state.playerId, cid)] || 0) - 20);
                showToast(`🚫 ${tc.name} ülkesine ambargo uygulandı!`, 'warn');
            }
            updateAllUI(); renderGrandStrategyModal();
        }
        function signPeaceDeal(wk, mode) {
            const w = state.wars[wk]; if (!w) return;
            const p = getPlayer();
            const eid = w.attacker === p.id ? w.defender : w.attacker;
            const ec = getCountry(eid);
            delete state.wars[wk];
            if (typeof navalWinners !== 'undefined') delete navalWinners[wk];
            if (mode === 'reparations' && ec) {
                const amt = Math.min(280, Math.max(80, Math.round(ec.treasury * 0.35)));
                ec.treasury = Math.max(0, ec.treasury - amt);
                p.treasury += amt;
                showToast(`💰 ${ec.name} ile tazminatlı barış! (+${amt} M$)`, 'success');
            } else if (mode === 'vassal' && ec) {
                state.vassals[eid] = p.id;
                showToast(`👑 ${ec.name} vasalınız oldu!`, 'success');
            } else if (ec) {
                showToast(`🤝 ${ec.name} ile beyaz barış imzalandı.`, 'info');
            }
            addTimeline(`🕊️ ${p.name} ve ${ec ? ec.name : ''} barış antlaşması imzaladı.`, 'info');
            playSound('complete');
            updateAllUI(); renderMap(); renderGrandStrategyModal();
        }
        function voteUNResolution(id) {
            const p = getPlayer(), gs = ensureGS();
            const r = GS_UN_RESOLUTIONS.find(x => x.id === id);
            if (!r || gs.unVoted[id]) return;
            if (p.treasury < r.cost) return showToast(`${r.cost} M$ gerekli!`, 'warn');
            p.treasury -= r.cost;
            gs.unVoted[id] = true;
            if (id === 'un_energy') { p.oil += 12; p.stability = Math.min(100, p.stability + 3); }
            if (id === 'un_trade') { p.tax += 18; p.treasury += 70; }
            if (id === 'un_peace') { p.stability = Math.min(100, p.stability + 5); }
            addTimeline(`🌐 BM Oylaması: ${r.title} kabul edildi!`, 'info');
            playSound('complete');
            showToast(`🌐 ${r.title} kabul edildi!`, 'success');
            updateAllUI(); renderGrandStrategyModal();
        }
        function buildMapSite(kind) {
            const p = getPlayer(), gs = ensureGS();
            const meta = {
                mine:    { cost: 85,  icon: '⛏️', msg: '⛏️ Yeni Maden Ocağı açıldı! (+10 Maden, +7 Vergi)' },
                oil:     { cost: 95,  icon: '⛽', msg: '⛽ Yeni Petrol Kuyusu açıldı! (+12 Petrol, +6 Gaz)' },
                airport: { cost: 110, icon: '✈️', msg: '✈️ Yeni Havaalanı kuruldu! (+12K hava gücü, +5 Çip)' },
                radar:   { cost: 100, icon: '📡', msg: '📡 Yeni Radar İstasyonu kuruldu! (+%8 füze önleme şansı)' }
            }[kind] || { cost: 90, icon: '🏭', msg: 'Tesis kuruldu!' };
            if (p.treasury < meta.cost) return showToast(`Yetersiz bütçe! (${meta.cost} M$ gerekli)`, 'warn');
            p.treasury -= meta.cost;
            if (!state.factories) state.factories = [];
            const angle = (state.factories.length * 2.1 + Math.random() * 0.6) % (Math.PI * 2);
            const dist = 5 + (state.factories.length % 4) * 3.8;
            const x = Number((p.cx + Math.cos(angle) * dist).toFixed(1));
            const y = Number((p.cy + Math.sin(angle) * dist).toFixed(1));
            state.factories.push({
                id: `${kind}_${Date.now()}_${Math.floor(Math.random()*999)}`,
                countryId: p.id,
                kind,
                icon: meta.icon,
                x, y, level: 1
            });
            if (kind === 'mine') { gs.resources.mineral += 10; p.tax += 7; }
            else if (kind === 'oil') { p.oil += 12; gs.resources.gas += 6; }
            else if (kind === 'airport') { p.army += 12; gs.resources.chip += 5; }
            else if (kind === 'radar') { gs.radarBonus = (gs.radarBonus || 0) + 0.08; }
            showToast(meta.msg, 'success');
            factoriesDirty = true;
            if (typeof renderFactoriesLayer === 'function') renderFactoriesLayer();
            playSound('build');
            updateAllUI(); renderGrandStrategyModal();
        }
        function buyStrategicResources() {
            const p = getPlayer(), gs = ensureGS();
            if (p.treasury < 65) return showToast('65 M$ gerekli!', 'warn');
            p.treasury -= 65;
            gs.resources.gas += 6; gs.resources.mineral += 6; gs.resources.chip += 6;
            showToast('⛏️ +6 Doğalgaz, +6 Maden, +6 Çip eklendi!', 'success');
            updateAllUI(); renderGrandStrategyModal();
        }
        function claimGoalReward(id, reward, stab) {
            const p = getPlayer(), gs = ensureGS();
            if (gs.claimedGoals[id]) return;
            gs.claimedGoals[id] = true;
            p.treasury += reward;
            p.stability = Math.min(100, p.stability + stab);
            playSound('complete');
            showToast(`🏆 Hedef ödülü alındı! (+${reward} M$, +${stab} istikrar)`, 'success');
            updateAllUI(); renderGrandStrategyModal();
        }

        // Ticari deniz gemileri sistemi kullanıcı isteğiyle kaldırıldı.

    </script>

    <script>
        // ============================================================
        // ATACOPLAY / CEPHE TARZI CANLI CANVAS2D SAVAŞ MOTORU
        // (Kayan beyaz cephe hattı + paralel taburlar + geri sayan daire + akıllı roketler)
        // ============================================================
        (function () {
            const rockets = [];
            const blasts = [];
                        let lastRocketSpawn = 0;
            let lastSfxAt = 0;
            let _ac = null;

            function playFrontlineSfx(kind) {
                try {
                    const sndCb = document.getElementById('set-sound');
                    if (sndCb && !sndCb.checked) return;
                    const nowMs = performance.now();
                    if (kind === 'boom' && nowMs - lastSfxAt < 1400) return;
                    lastSfxAt = nowMs;
                    const AudioCtx = window.AudioContext || window.webkitAudioContext;
                    if (!AudioCtx) return;
                    if (!_ac) _ac = new AudioCtx();
                    if (_ac.state === 'suspended') _ac.resume().catch(() => {});
                    const t0 = _ac.currentTime;
                    if (kind === 'boom') {
                        const osc = _ac.createOscillator();
                        const gain = _ac.createGain();
                        osc.type = 'triangle';
                        osc.frequency.setValueAtTime(115, t0);
                        osc.frequency.exponentialRampToValueAtTime(34, t0 + 0.22);
                        gain.gain.setValueAtTime(0.06, t0);
                        gain.gain.exponentialRampToValueAtTime(0.001, t0 + 0.24);
                        osc.connect(gain); gain.connect(_ac.destination);
                        osc.start(t0); osc.stop(t0 + 0.25);
                    } else if (kind === 'drop') {
                        const osc = _ac.createOscillator();
                        const gain = _ac.createGain();
                        osc.type = 'sine';
                        osc.frequency.setValueAtTime(220, t0);
                        osc.frequency.exponentialRampToValueAtTime(95, t0 + 0.45);
                        gain.gain.setValueAtTime(0.09, t0);
                        gain.gain.exponentialRampToValueAtTime(0.001, t0 + 0.48);
                        osc.connect(gain); gain.connect(_ac.destination);
                        osc.start(t0); osc.stop(t0 + 0.5);
                    }
                } catch(e) {}
            }
            let lastT = performance.now();

            function resizeCanvasToContainer(canvas) {
                const parent = canvas.parentElement;
                if (!parent) return null;
                const dpr = Math.min(2, window.devicePixelRatio || 1);
                const w = canvas.clientWidth || parent.clientWidth;
                const h = canvas.clientHeight || parent.clientHeight;
                if (w < 10 || h < 10) return null;
                if (canvas.width !== Math.round(w * dpr) || canvas.height !== Math.round(h * dpr)) {
                    canvas.width = Math.round(w * dpr);
                    canvas.height = Math.round(h * dpr);
                }
                const ctx = canvas.getContext('2d');
                ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
                return { ctx, w, h };
            }

            // Dünya (SVG 0..2000 x 0..857) -> Canvas CSS koordinat dönüşümü (mapTransform ile birebir senkron!)
            function getWorldToCanvasMatrix(canvas) {
                const svg = document.getElementById('map-svg');
                if (!svg || !canvas) return null;
                const vp = document.getElementById('map-viewport');
                // getCTM() -> SVG iç koordinat (0..2000 x 0..857)
                const base = svg.getScreenCTM();
                if (!base) return null;
                const rect = canvas.getBoundingClientRect();
                const ctm = (vp && vp.getScreenCTM()) ? vp.getScreenCTM() : base;
                const rot = (typeof currentlyRotated !== 'undefined' && currentlyRotated);
                return { ctm, rect, rot };
            }
            function getWorldToCanvasProjector(canvas) {
                const m = getWorldToCanvasMatrix(canvas);
                if (!m) return null;
                const { ctm, rect, rot } = m;
                return (wx, wy) => {
                    const sx = ctm.a * wx + ctm.c * wy + ctm.e;
                    const sy = ctm.b * wx + ctm.d * wy + ctm.f;
                    if (rot) {
                        return { x: sy - rect.top, y: rect.right - sx };
                    }
                    return { x: sx - rect.left, y: sy - rect.top };
                };
            }

            function drawCepheFront(now) {
                requestAnimationFrame(drawCepheFront);
                const canvas = document.getElementById('cephe-fx-canvas');
                if (!canvas || typeof state === 'undefined' || !state || !state.playerId) return;
                const sized = resizeCanvasToContainer(canvas);
                if (!sized) return;
                const { ctx, w, h } = sized;
                ctx.clearRect(0, 0, w, h);

                const dt = Math.min(0.05, Math.max(0.001, (now - lastT) / 1000));
                lastT = now;

                const myWars = Object.keys(state.wars || {}).filter(wk => pairHas(wk, state.playerId));
                // Üst ortadaki ince savaş ilerleme % çubuğunu canlı güncelle
                const topBar = document.getElementById('top-war-progress');
                if (topBar) {
                    if (myWars.length === 0) {
                        if (!topBar.classList.contains('hidden')) topBar.classList.add('hidden');
                    } else {
                        topBar.classList.remove('hidden');
                        topBar.innerHTML = myWars.slice(0, 2).map(wk => {
                            const w = state.wars[wk];
                            if (!w) return '';
                            const isAtt = w.attacker === state.playerId;
                            const pC = getCountry(state.playerId);
                            const eC = getCountry(isAtt ? w.defender : w.attacker);
                            const pct = Math.max(0, Math.min(100, Math.round(isAtt ? w.progress : (100 - w.progress))));
                            if (!pC || !eC) return '';
                            return `<div class="bg-slate-950/80 border border-amber-500/45 rounded-full px-2.5 py-0.5 flex items-center gap-2 shadow-lg backdrop-blur-sm">
                                <span class="text-[10px] font-bold text-stone-100 whitespace-nowrap">${pC.flag} vs ${eC.flag}</span><span class="text-[9px] font-bold px-1.5 py-0.2 rounded-full ${(() => { const hl = hasLandBorder(state.playerId, eC.id); const hs = (COASTAL_PORTS && COASTAL_PORTS[state.playerId]?.length && COASTAL_PORTS[eC.id]?.length); return hl ? 'bg-amber-600/40 text-amber-200' : (hs ? 'bg-sky-600/45 text-sky-200' : 'bg-purple-600/50 text-purple-100'); })()}">${(() => { const hl = hasLandBorder(state.playerId, eC.id); const hs = (COASTAL_PORTS && COASTAL_PORTS[state.playerId]?.length && COASTAL_PORTS[eC.id]?.length); const _ui = (typeof I18N_UI !== 'undefined' && I18N_UI[window._gameLang]) ? I18N_UI[window._gameLang] : { land:'Kara', seaAir:'✈️ Deniz/Hava', airMissile:'✈️+🚀 Hava/Füze' }; return hl ? _ui.land : (hs ? _ui.seaAir : _ui.airMissile); })()}</span>
                                <div class="w-16 h-1.5 rounded-full bg-rose-900/90 overflow-hidden"><div class="h-full bg-sky-400 transition-all" style="width:${pct}%"></div></div>
                                <span class="text-[10px] font-extrabold text-amber-300">%${pct}</span>
                                
                            </div>`;
                        }).join('');
                    }
                }
                const _hasAnyLandWar = myWars.some(wk => {
                    const w = state.wars[wk];
                    if (!w) return false;
                    const eid = w.attacker === state.playerId ? w.defender : w.attacker;
                    return typeof hasLandBorder !== 'function' || hasLandBorder(state.playerId, eid);
                });
                if (!_hasAnyLandWar) {
                    const _tl = document.getElementById('cephe-territory-layer');
                    if (_tl && _tl.innerHTML) _tl.innerHTML = '';
                }
                if (myWars.length === 0 && rockets.length === 0 && blasts.length === 0) return;

                const proj = getWorldToCanvasProjector(canvas);
                if (!proj) return;

                // Zoom-aware crisp pixel scale
                const scale = (typeof mapTransform !== 'undefined' && mapTransform.scale) ? mapTransform.scale : 1;
                const unitPx = Math.max(0.65, Math.min(2.2, scale * 0.48));

                // 1) Her aktif oyuncu savaşı için GERÇEK SINIR İÇİNDEN GENİŞLEYEN TOPRAK + KAYAN CEPHE HATTI
                if (!window._cephePathCache) window._cephePathCache = {};
                myWars.forEach((wk, wi) => {
                    const war = state.wars[wk];
                    if (!war) return;
                    const isPlayerAtt = war.attacker === state.playerId;
                    const enemyId = isPlayerAtt ? war.defender : war.attacker;
                    const pC = getCountry(state.playerId);
                    const eC = getCountry(enemyId);
                    if (!pC || !eC || !eC.path) return;

                    // Kara sınırı YOKSA sahte kara cephesi / yürüyen piyade çizme (Deniz + Uzun Menzilli Hava Savaşı çalışır!)
                    if (typeof hasLandBorder === 'function' && !hasLandBorder(state.playerId, enemyId)) return;

                    // Düşman ülkenin gerçek SVG poligonu (kıyı/sınır dışına ASLA taşmaz!)
                    let enemyPath = window._cephePathCache[eC.id];
                    if (!enemyPath) {
                        try { enemyPath = new Path2D(eC.path); window._cephePathCache[eC.id] = enemyPath; } catch(e) { return; }
                    }

                    // Başlangıç noktası: ortak kara sınırı (varsa), yoksa düşmanın oyuncuya bakan kenarı
                    let baseX = (pC.cx + eC.cx) / 2;
                    let baseY = (pC.cy + eC.cy) / 2;
                    if (typeof getSharedBorderCrossing === 'function') {
                        const bp = getSharedBorderCrossing(state.playerId, enemyId);
                        if (bp && bp.x != null) { baseX = bp.x; baseY = bp.y; }
                    }

                    const dx = eC.cx - baseX;
                    const dy = eC.cy - baseY;
                    const len = Math.max(8, Math.hypot(dx, dy));
                    const nx = dx / len; // Sınırdan düşmanın merkezine/derinlerine yön
                    const ny = dy / len;
                    const tx = -ny;      // Cepheye paralel vektör
                    const ty = nx;

                    // Savaş ilerledikçe (progress 0..100) oyuncu sınırı düşman ülkesinin içine doğru GENİŞLER!
                    const pRatio = Math.max(0.02, Math.min(0.98, isPlayerAtt ? (war.progress / 100) : (1 - war.progress / 100)));
                    const sweepMax = len * 2.15;
                    const curDist = sweepMax * pRatio;
                    const cx = baseX + nx * curDist;
                    const cy = baseY + ny * curDist;

                    // Organik dalgalı cephe eğrisi (Cephe / atacoplay gibi doğal kıvrımlı!)
                    const halfSpan = Math.max(24, Math.min(90, len * 2.4));
                    const segs = 22;
                    const worldFront = [];
                    const pts = [];
                    for (let i = 0; i <= segs; i++) {
                        const u = (i / segs) * 2 - 1;
                        const wave = Math.sin(u * 5.2 + wi * 1.7 + now * 0.0014) * 1.9 + Math.cos(u * 2.7 - wi) * 2.2;
                        const wx = cx + tx * (u * halfSpan) + nx * wave;
                        const wy = cy + ty * (u * halfSpan) + ny * wave;
                        worldFront.push({ x: wx, y: wy });
                        pts.push(proj(wx, wy));
                    }

                    // A) Düşman ülkenin GERÇEK SINIRLARI İÇİNDE fethedilen bölgeyi DOĞRUDAN SVG <g id="cephe-territory-layer"> içine çiz!
                    // Haritayı kaydırıp/yakınlaştırınca ASLA denize taşmaz, %100 piksel kilitli kalır!
                    const _terrLayer = document.getElementById('cephe-territory-layer');
                    const _clipDefs = document.getElementById('cephe-clip-defs');
                    if (_terrLayer && _clipDefs) {
                        if (wi === 0) window._cepheSvgAcc = '';
                        const clipId = 'cephe-clip-' + eC.id.replace(/[^a-zA-Z0-9_-]/g, '');
                        if (!document.getElementById(clipId)) {
                            const cp = document.createElementNS('http://www.w3.org/2000/svg', 'clipPath');
                            cp.setAttribute('id', clipId);
                            const pEl = document.createElementNS('http://www.w3.org/2000/svg', 'path');
                            pEl.setAttribute('d', eC.path);
                            cp.appendChild(pEl);
                            _clipDefs.appendChild(cp);
                        }
                        const backDist = sweepMax + 80;
                        const polyPts = worldFront.map(wp => `${wp.x.toFixed(1)},${wp.y.toFixed(1)}`).join(' ')
                            + ` ${(cx + tx * halfSpan - nx * backDist).toFixed(1)},${(cy + ty * halfSpan - ny * backDist).toFixed(1)}`
                            + ` ${(cx - tx * halfSpan - nx * backDist).toFixed(1)},${(cy - ty * halfSpan - ny * backDist).toFixed(1)}`;
                        const frontD = worldFront.map((wp, idx) => (idx === 0 ? 'M' : 'L') + wp.x.toFixed(1) + ',' + wp.y.toFixed(1)).join(' ');
                        const bandW = Math.max(0.95, 1.75 / Math.max(0.7, scale)).toFixed(2);
                        const hotW = Math.max(0.55, 0.95 / Math.max(0.7, scale)).toFixed(2);
                        window._cepheSvgAcc += `<g clip-path="url(#${clipId})">`
                            + `<polygon points="${polyPts}" fill="${pC.color || '#2563eb'}" fill-opacity="0.88" />`
                            + `<path d="${frontD}" fill="none" stroke="rgba(220,38,38,0.8)" stroke-width="${bandW}" stroke-linecap="round" stroke-linejoin="round" />`
                            + `<path d="${frontD}" fill="none" stroke="#ffffff" stroke-width="${hotW}" stroke-linecap="round" stroke-linejoin="round" />`
                            + `</g>`;
                        if (wi === myWars.length - 1) {
                            _terrLayer.innerHTML = window._cepheSvgAcc;
                        }
                    }

                    ctx.save();
                    ctx.lineCap = 'round';
                    ctx.lineJoin = 'round';

                    // B) Cepheye PARALEL DİZİLMİŞ MİNİK TABURLAR (Mavi/Altın & Kırmızı)
                    const batCount = 6;
                    const boxW = Math.max(2.4, 3.6 * unitPx);
                    const boxH = Math.max(1.7, 2.5 * unitPx);
                    const angleRad = Math.atan2(pts[pts.length - 1].y - pts[0].y, pts[pts.length - 1].x - pts[0].x);
                    for (let i = 0; i < batCount; i++) {
                        const u = ((i + 0.5) / batCount) * 2 - 1;
                        const wave = Math.sin(u * 4.5 + wi * 1.7 + now * 0.0018) * 1.8 + Math.cos(u * 2.2) * 1.4;
                        // Oyuncu taburu (cephe arkasında)
                        const pp = proj(cx + tx * (u * halfSpan * 0.85) + nx * (wave - 4.4), cy + ty * (u * halfSpan * 0.85) + ny * (wave - 4.4));
                        ctx.save();
                        ctx.translate(pp.x, pp.y);
                        ctx.rotate(angleRad);
                        ctx.fillStyle = '#0ea5e9';
                        ctx.strokeStyle = '#020617';
                        ctx.lineWidth = 0.8;
                        ctx.fillRect(-boxW / 2, -boxH / 2, boxW, boxH);
                        ctx.strokeRect(-boxW / 2, -boxH / 2, boxW, boxH);
                        ctx.fillStyle = '#fde047';
                        ctx.fillRect(-boxW * 0.16, -boxH * 0.16, boxW * 0.32, boxH * 0.32);
                        ctx.restore();

                        // Düşman taburu (karşı cephe arkasında)
                        const ep = proj(cx + tx * (u * halfSpan * 0.85) + nx * (wave + 4.4), cy + ty * (u * halfSpan * 0.85) + ny * (wave + 4.4));
                        ctx.save();
                        ctx.translate(ep.x, ep.y);
                        ctx.rotate(angleRad);
                        ctx.fillStyle = '#ef4444';
                        ctx.strokeStyle = '#020617';
                        ctx.lineWidth = 0.8;
                        ctx.fillRect(-boxW / 2, -boxH / 2, boxW, boxH);
                        ctx.strokeRect(-boxW / 2, -boxH / 2, boxW, boxH);
                        ctx.fillStyle = '#fecaca';
                        ctx.fillRect(-boxW * 0.16, -boxH * 0.16, boxW * 0.32, boxH * 0.32);
                        ctx.restore();
                    }

                    // C) Hareketli Sarı Kesikli Taarruz Oku
                    const arrStart = proj(cx - nx * 11, cy - ny * 11);
                    const arrEnd = proj(cx + nx * 10, cy + ny * 10);
                    ctx.beginPath();
                    ctx.setLineDash([4 * unitPx, 3.2 * unitPx]);
                    ctx.lineDashOffset = -(now * 0.028);
                    ctx.moveTo(arrStart.x, arrStart.y);
                    ctx.lineTo(arrEnd.x, arrEnd.y);
                    ctx.strokeStyle = '#facc15';
                    ctx.lineWidth = Math.max(0.85, 1.25 * unitPx);
                    ctx.stroke();
                    ctx.setLineDash([]);

                    // Kırmızı çatışma dairesi kaldırıldı: ilerleme % ekranın üst çubuğunda gösterilir!

                    ctx.restore();

                    // E) Akıllı Roketler (Cephe arkasından düşmanın en değerli noktasına otomatik ateş!)
                    if (now - lastRocketSpawn > 1350) {
                        lastRocketSpawn = now;
                        const sx = cx - nx * (10 + Math.random() * 6) + tx * ((Math.random() - 0.5) * halfSpan);
                        const sy = cy - ny * (10 + Math.random() * 6) + ty * ((Math.random() - 0.5) * halfSpan);
                        const txR = cx + nx * (8 + Math.random() * 9) + tx * ((Math.random() - 0.5) * halfSpan * 0.8);
                        const tyR = cy + ny * (8 + Math.random() * 9) + ty * ((Math.random() - 0.5) * halfSpan * 0.8);
                        rockets.push({ sx, sy, tx: txR, ty: tyR, t: 0, dur: 0.72, col: '#facc15' });
                        if (Math.random() < 0.65) {
                            rockets.push({ sx: txR, sy: tyR, tx: sx, ty: sy, t: -0.25, dur: 0.78, col: '#fb7185' });
                        }
                    }
                });

                // 2) Akıllı Roket Animasyonları
                for (let i = rockets.length - 1; i >= 0; i--) {
                    const r = rockets[i];
                    r.t += dt / r.dur;
                    if (r.t < 0) continue;
                    if (r.t >= 1) {
                        blasts.push({ x: r.tx, y: r.ty, t: 0, col: r.col });
                        playFrontlineSfx('boom');
                        rockets.splice(i, 1);
                        continue;
                    }
                    const u = r.t;
                    const u0 = Math.max(0, u - 0.24);
                    const wx = r.sx + (r.tx - r.sx) * u;
                    const wy = r.sy + (r.ty - r.sy) * u - Math.sin(u * Math.PI) * 9;
                    const wx0 = r.sx + (r.tx - r.sx) * u0;
                    const wy0 = r.sy + (r.ty - r.sy) * u0 - Math.sin(u0 * Math.PI) * 9;
                    const p0 = proj(wx0, wy0);
                    const p1 = proj(wx, wy);

                    const ang = Math.atan2(p1.y - p0.y, p1.x - p0.x);
                    const ms = Math.max(0.95, Math.min(2.0, unitPx * 1.15));
                    ctx.save();
                    // Duman & egzoz izi
                    ctx.beginPath();
                    ctx.moveTo(p0.x, p0.y);
                    ctx.lineTo(p1.x, p1.y);
                    ctx.strokeStyle = 'rgba(226,232,240,0.42)';
                    ctx.lineWidth = 1.6 * ms;
                    ctx.lineCap = 'round';
                    ctx.stroke();
                    ctx.beginPath();
                    ctx.setLineDash([2, 2]);
                    ctx.moveTo(p0.x, p0.y);
                    ctx.lineTo(p1.x, p1.y);
                    ctx.strokeStyle = r.col;
                    ctx.globalAlpha = 0.75;
                    ctx.lineWidth = 0.7 * ms;
                    ctx.stroke();
                    ctx.setLineDash([]);
                    ctx.globalAlpha = 1;

                    // Gerçekçi füze gövdesi (sivri burun, kanatçıklar, alev kuyruğu)
                    ctx.translate(p1.x, p1.y);
                    ctx.rotate(ang);
                    // Alev kuyruğu
                    ctx.fillStyle = '#f97316';
                    ctx.beginPath();
                    ctx.moveTo(-2.6 * ms, 0);
                    ctx.lineTo(-6.2 * ms, -1.0 * ms);
                    ctx.lineTo(-5.0 * ms, 0);
                    ctx.lineTo(-6.2 * ms, 1.0 * ms);
                    ctx.closePath();
                    ctx.fill();
                    ctx.fillStyle = '#fef08a';
                    ctx.beginPath();
                    ctx.moveTo(-2.4 * ms, 0);
                    ctx.lineTo(-4.4 * ms, -0.5 * ms);
                    ctx.lineTo(-4.4 * ms, 0.5 * ms);
                    ctx.closePath();
                    ctx.fill();
                    // Arka denge kanatçıkları
                    ctx.fillStyle = r.col;
                    ctx.beginPath();
                    ctx.moveTo(-1.2 * ms, -0.65 * ms);
                    ctx.lineTo(-2.8 * ms, -1.9 * ms);
                    ctx.lineTo(-2.5 * ms, -0.65 * ms);
                    ctx.closePath();
                    ctx.fill();
                    ctx.beginPath();
                    ctx.moveTo(-1.2 * ms, 0.65 * ms);
                    ctx.lineTo(-2.8 * ms, 1.9 * ms);
                    ctx.lineTo(-2.5 * ms, 0.65 * ms);
                    ctx.closePath();
                    ctx.fill();
                    // Metalik gövde
                    ctx.fillStyle = '#f1f5f9';
                    ctx.strokeStyle = '#0f172a';
                    ctx.lineWidth = 0.35;
                    ctx.fillRect(-2.5 * ms, -0.65 * ms, 4.3 * ms, 1.3 * ms);
                    ctx.strokeRect(-2.5 * ms, -0.65 * ms, 4.3 * ms, 1.3 * ms);
                    // Kırmızı savaş başlığı burnu
                    ctx.fillStyle = '#ef4444';
                    ctx.beginPath();
                    ctx.moveTo(1.8 * ms, -0.65 * ms);
                    ctx.lineTo(4.0 * ms, 0);
                    ctx.lineTo(1.8 * ms, 0.65 * ms);
                    ctx.closePath();
                    ctx.fill();
                    ctx.restore();
                }
                // 3) Darbe Patlama Halkaları
                for (let i = blasts.length - 1; i >= 0; i--) {
                    const b = blasts[i];
                    b.t += dt / 0.45;
                    if (b.t >= 1) { blasts.splice(i, 1); continue; }
                    const bp = proj(b.x, b.y);
                    ctx.save();
                    ctx.globalAlpha = 1 - b.t;
                    ctx.beginPath();
                    ctx.arc(bp.x, bp.y, (1.2 + b.t * 5.6) * unitPx, 0, Math.PI * 2);
                    ctx.strokeStyle = b.col;
                    ctx.lineWidth = 1.15;
                    ctx.stroke();
                    ctx.restore();
                }

                // ============================================================
                // 3.5) KARA SINIRI OLMAYAN SAVAŞLAR: ÜLKEDEN KALKIP DÜŞMANI BOMBALAYAN UÇAK FİLOSU (NATIVE SVG!)
                const _airLayer = document.getElementById('cephe-air-raids');
                if (_airLayer) {
                    const airWars = Object.keys(state.wars || {}).filter(wk => {
                        if (!pairHas(wk, state.playerId)) return false;
                        const w = state.wars[wk];
                        if (!w) return false;
                        const eid = w.attacker === state.playerId ? w.defender : w.attacker;
                        return typeof hasLandBorder === 'function' && !hasLandBorder(state.playerId, eid);
                    });
                    if (airWars.length === 0) {
                        if (_airLayer.innerHTML) _airLayer.innerHTML = '';
                    } else {
                        const tSec = now * 0.001;
                        let airSvg = '';
                        const _drawJet = (x, y, angDeg, bodyCol, wingCol, sc) =>
                            `<g transform="translate(${x.toFixed(1)},${y.toFixed(1)}) rotate(${angDeg.toFixed(1)}) scale(${sc})">`
                            + `<path d="M5,0 L-1.5,-1.1 L-4.5,-0.5 L-5.2,0 L-4.5,0.5 L-1.5,1.1 Z" fill="${bodyCol}" stroke="#020617" stroke-width="0.3"/>`
                            + `<path d="M0.8,0 L-2.4,-4.4 L-3.6,-4.4 L-1.8,0 L-3.6,4.4 L-2.4,4.4 Z" fill="${wingCol}" stroke="#020617" stroke-width="0.25"/>`
                            + `<path d="M-3.5,0 L-4.8,-2.1 L-5.2,-2.1 L-4.4,0 L-5.2,2.1 L-4.8,2.1 Z" fill="${wingCol}"/>`
                            + `<circle cx="-5.5" cy="0" r="0.65" fill="#fef08a" opacity="0.85"/>`
                            + `</g>`;

                        airWars.forEach((wk, wi) => {
                            const w = state.wars[wk];
                            const pC = getCountry(state.playerId);
                            const eid = w.attacker === state.playerId ? w.defender : w.attacker;
                            const eC = getCountry(eid);
                            if (!pC || !eC) return;

                            const dx = eC.cx - pC.cx, dy = eC.cy - pC.cy;
                            const dist = Math.max(10, Math.hypot(dx, dy));
                            const nx = -dy / dist, ny = dx / dist;
                            const midX = (pC.cx + eC.cx) / 2, midY = (pC.cy + eC.cy) / 2;
                            const curve = Math.min(28, dist * 0.22);

                            // Hava koridoru çizgisi (kesikli mavi)
                            airSvg += `<path d="M${pC.cx.toFixed(1)},${pC.cy.toFixed(1)} Q${(midX + nx * curve).toFixed(1)},${(midY + ny * curve).toFixed(1)} ${eC.cx.toFixed(1)},${eC.cy.toFixed(1)}" fill="none" stroke="rgba(56,189,248,0.28)" stroke-width="0.38" stroke-dasharray="2.2 2.4"/>`;

                            // 2-3 oyuncu savaş uçağı: kendi ülkesinden kalkıp düşman üzerine uçup bomba/füze bırakıyor!
                            const jetCount = 3;
                            for (let j = 0; j < jetCount; j++) {
                                const spd = 0.22 + j * 0.03;
                                const raw = (tSec * spd + wi * 0.37 + j * 0.33) % 1;
                                const outbound = raw < 0.52;
                                const u = outbound ? (raw / 0.52) : (1 - (raw - 0.52) / 0.48);
                                const sign = outbound ? 1 : -1;
                                const cOff = curve * (0.75 + (j - 1) * 0.38) * sign;
                                const qx = midX + nx * cOff, qy = midY + ny * cOff;
                                const mt = 1 - u;
                                const x = mt * mt * pC.cx + 2 * mt * u * qx + u * u * eC.cx;
                                const y = mt * mt * pC.cy + 2 * mt * u * qy + u * u * eC.cy;
                                const tx = 2 * mt * (qx - pC.cx) + 2 * u * (eC.cx - qx);
                                const ty = 2 * mt * (qy - pC.cy) + 2 * u * (eC.cy - qy);
                                const angDeg = Math.atan2(ty * sign, tx * sign) * 180 / Math.PI;
                                airSvg += _drawJet(x, y, angDeg, '#38bdf8', '#0284c7', 0.85);

                                // Hedef ülke üzerinde bomba/hava saldırısı parlaması
                                if (outbound && u > 0.84) {
                                    const bt = (u - 0.84) / 0.16;
                                    airSvg += `<circle cx="${(eC.cx + (j - 1) * 3.5).toFixed(1)}" cy="${(eC.cy + (j % 2 ? 2 : -2)).toFixed(1)}" r="${(1.0 + bt * 3.6).toFixed(2)}" fill="none" stroke="#fb923c" stroke-width="0.55" opacity="${(1 - bt).toFixed(2)}"/>`;
                                }
                            }
                            // OTOMATİK BALİSTİK FÜZELER (Başkentten kalkıp düşman başkentine uçar — hava sahası izni otomatik!)
                            for (let m = 0; m < 2; m++) {
                                const mu = (tSec * (0.34 + m * 0.08) + wi * 0.4 + m * 0.5) % 1;
                                const mpu = Math.max(0, mu - 0.14);
                                const mCurve = curve * 1.45 + 10 + m * 5;
                                const mx = (1 - mu) * (1 - mu) * pC.cx + 2 * (1 - mu) * mu * (midX + nx * mCurve) + mu * mu * eC.cx;
                                const my = (1 - mu) * (1 - mu) * pC.cy + 2 * (1 - mu) * mu * (midY + ny * mCurve) + mu * mu * eC.cy;
                                const mpx = (1 - mpu) * (1 - mpu) * pC.cx + 2 * (1 - mpu) * mpu * (midX + nx * mCurve) + mpu * mpu * eC.cx;
                                const mpy = (1 - mpu) * (1 - mpu) * pC.cy + 2 * (1 - mpu) * mpu * (midY + ny * mCurve) + mpu * mpu * eC.cy;
                                const mAng = Math.atan2(my - mpy, mx - mpx) * 180 / Math.PI;
                                airSvg += `<line x1="${mpx.toFixed(1)}" y1="${mpy.toFixed(1)}" x2="${mx.toFixed(1)}" y2="${my.toFixed(1)}" stroke="#f8fafc" stroke-width="0.6" stroke-linecap="round" opacity="0.65"/>`
                                    + `<g transform="translate(${mx.toFixed(1)},${my.toFixed(1)}) rotate(${mAng.toFixed(1)})">`
                                    + `<rect x="-2.2" y="-0.55" width="3.4" height="1.1" rx="0.2" fill="#e2e8f0" stroke="#0f172a" stroke-width="0.2"/>`
                                    + `<polygon points="1.2,-0.55 2.8,0 1.2,0.55" fill="#ef4444"/>`
                                    + `<circle cx="-2.6" cy="0" r="0.6" fill="#fb923c" opacity="0.9"/>`
                                    + `</g>`;
                                if (mu > 0.90) {
                                    const bt = (mu - 0.90) / 0.10;
                                    airSvg += `<circle cx="${eC.cx.toFixed(1)}" cy="${eC.cy.toFixed(1)}" r="${(1.4 + bt * 5.2).toFixed(2)}" fill="none" stroke="#ef4444" stroke-width="0.7" opacity="${(1 - bt).toFixed(2)}"/>`;
                                }
                            }
                            // 1 düşman önleme uçağı (kendi ülkesinden kalkıp hava sahasında karşılıyor)
                            const eu = (tSec * 0.28 + wi * 0.5) % 1;
                            const eAng = eu * Math.PI * 2;
                            const ex = eC.cx + Math.cos(eAng) * 9.5;
                            const ey = eC.cy + Math.sin(eAng) * 6.5;
                            const eHead = Math.atan2(Math.cos(eAng) * 6.5, -Math.sin(eAng) * 9.5) * 180 / Math.PI;
                            airSvg += _drawJet(ex, ey, eHead, '#f87171', '#b91c1c', 0.78);
                        });
                        _airLayer.innerHTML = airSvg;
                    }
                }

                // 4) AÇIK DENİZ FİLO SAVAŞI MOTORU (NATIVE SVG inside #map-viewport)
                //    - Haritayı oynatınca/yakınlaştırınca ASLA kaymaz, karaya çıkmaz!
                //    - Savunan filo kendi kıyısını savunur; saldıran açık denizden top atar.
                // ============================================================
                const svgShipLayer = document.getElementById('cephe-ships');
                const svgFxLayer = document.getElementById('cephe-naval-fx');
                if (!window._c2dNaval) {
                    window._c2dNaval = { pairs: {}, shells: [], splashes: [], smoke: [], shotCd: 0, cacheTs: 0 };
                }
                const nv = window._c2dNaval;
                const playerWars = Object.keys(state.wars || {}).filter(wk => pairHas(wk, state.playerId));

                if (playerWars.length === 0) {
                    nv.pairs = {}; nv.shells = []; nv.splashes = []; nv.smoke = [];
                    if (svgShipLayer && svgShipLayer.innerHTML) svgShipLayer.innerHTML = '';
                    if (svgFxLayer && svgFxLayer.innerHTML) svgFxLayer.innerHTML = '';
                } else if (svgShipLayer && svgFxLayer) {
                    function _pickCoastWater(port, towardX, towardY) {
                        if (!port) return null;
                        const baseAng = Math.atan2(towardY - port.y, towardX - port.x);
                        let best = null, bestScore = 1e9;
                        for (let r = 3.5; r <= 15.5; r += 2.5) {
                            for (let s = 0; s < 16; s++) {
                                const ang = baseAng + (s === 0 ? 0 : (s % 2 === 1 ? 1 : -1) * Math.ceil(s / 2) * (Math.PI / 8));
                                const tx = port.x + Math.cos(ang) * r;
                                const ty = port.y + Math.sin(ang) * r;
                                if (tx < 8 || tx > 1992 || ty < 8 || ty > 849) continue;
                                if (isPointOnLand(tx, ty)) continue;
                                const dToTgt = Math.hypot(tx - towardX, ty - towardY);
                                const score = dToTgt + r * 0.55;
                                if (score < bestScore) { bestScore = score; best = { x: tx, y: ty }; }
                            }
                            if (best) return best;
                        }
                        return null;
                    }
                    function _pickAttackerWater(defWater, attPort) {
                        const baseAng = Math.atan2(attPort.y - defWater.y, attPort.x - defWater.x);
                        for (let d = 11; d <= 25; d += 3) {
                            for (let s = 0; s < 12; s++) {
                                const ang = baseAng + (s === 0 ? 0 : (s % 2 === 1 ? 1 : -1) * Math.ceil(s / 2) * (Math.PI / 6));
                                const ax = defWater.x + Math.cos(ang) * d;
                                const ay = defWater.y + Math.sin(ang) * d;
                                if (ax < 8 || ax > 1992 || ay < 8 || ay > 849) continue;
                                if (isPointOnLand(ax, ay)) continue;
                                if (doesSegmentCrossLand(defWater.x, defWater.y, ax, ay)) continue;
                                return { x: ax, y: ay, ang };
                            }
                        }
                        return null;
                    }

                    if (now - nv.cacheTs > 900) {
                        nv.cacheTs = now;
                        const activeSet = new Set(playerWars);
                        Object.keys(nv.pairs).forEach(k => { if (!activeSet.has(k)) delete nv.pairs[k]; });
                        playerWars.forEach(wk => {
                            const war = state.wars[wk];
                            if (!war || !COASTAL_PORTS) return;
                            const pA = COASTAL_PORTS[war.attacker];
                            const pB = COASTAL_PORTS[war.defender];
                            if (!pA || !pB || !pA.length || !pB.length) { delete nv.pairs[wk]; return; }
                            let bestA = pA[0], bestB = pB[0], bestD = 1e9;
                            pA.forEach(a => pB.forEach(b => {
                                const d = Math.hypot(a.x - b.x, a.y - b.y);
                                if (d < bestD) { bestD = d; bestA = a; bestB = b; }
                            }));
                            const defW = _pickCoastWater(bestB, bestA.x, bestA.y);
                            if (!defW) { delete nv.pairs[wk]; return; }
                            const attW = _pickAttackerWater(defW, bestA);
                            if (!attW) { delete nv.pairs[wk]; return; }
                            const axisAng = Math.atan2(defW.y - attW.y, defW.x - attW.x);
                            const perpAng = axisAng + Math.PI / 2;
                            const prev = nv.pairs[wk];
                            const defShips = [-2.5, 0, 2.5].map((off, i) => {
                                const sx = defW.x + Math.cos(perpAng) * off;
                                const sy = defW.y + Math.sin(perpAng) * off;
                                return !isPointOnLand(sx, sy) ? { x: sx, y: sy, id: 'd' + i } : null;
                            }).filter(Boolean);
                            const attShips = [-2.5, 0, 2.5].map((off, i) => {
                                const sx = attW.x + Math.cos(perpAng) * off;
                                const sy = attW.y + Math.sin(perpAng) * off;
                                return !isPointOnLand(sx, sy) ? { x: sx, y: sy, id: 'a' + i } : null;
                            }).filter(Boolean);
                            if (!defShips.length || !attShips.length) { delete nv.pairs[wk]; return; }
                            nv.pairs[wk] = {
                                wk, attacker: war.attacker, defender: war.defender,
                                defPort: bestB, defCenter: defW, attCenter: attW,
                                defShips, attShips, axisAng,
                                progress: prev ? prev.progress : 50,
                                winner: navalWinners[wk] || (prev ? prev.winner : null)
                            };
                        });
                    }

                    nv.shotCd -= dt;
                    const pairsList = Object.values(nv.pairs);
                    if (nv.shotCd <= 0 && pairsList.length > 0) {
                        nv.shotCd = 0.72;
                        pairsList.forEach(nb => {
                            const war = state.wars[nb.wk];
                            if (!war) return;
                            const cA = getCountry(nb.attacker), cB = getCountry(nb.defender);
                            const pId = state.playerId;
                            if (!nb.winner) {
                                const sA = nb.attShips[Math.floor(Math.random() * nb.attShips.length)];
                                const tB = nb.defShips[Math.floor(Math.random() * nb.defShips.length)];
                                nv.shells.push({ sx: sA.x, sy: sA.y, tx: tB.x + (Math.random() - 0.5) * 1.1, ty: tB.y + (Math.random() - 0.5) * 1.1, t: 0, dur: 0.62 + Math.random() * 0.2, col: '#fbbf24', isShore: false });
                                const sB = nb.defShips[Math.floor(Math.random() * nb.defShips.length)];
                                const tA = nb.attShips[Math.floor(Math.random() * nb.attShips.length)];
                                nv.shells.push({ sx: sB.x, sy: sB.y, tx: tA.x + (Math.random() - 0.5) * 1.1, ty: tA.y + (Math.random() - 0.5) * 1.1, t: -0.18, dur: 0.62 + Math.random() * 0.2, col: '#7dd3fc', isShore: false });
                                const strA = (nb.attacker === pId ? 1 + getTechBonus('navalPower') * 2.1 : 1) + Math.min(0.28, (cA?.portFee || 20) / 160);
                                const strB = (nb.defender === pId ? 1 + getTechBonus('navalPower') * 2.1 : 1) + Math.min(0.28, (cB?.portFee || 20) / 160);
                                nb.progress = Math.max(0, Math.min(100, nb.progress + (strA - strB) * 3.4 + (Math.random() - 0.45) * 2.8));
                                if (nb.progress >= 98) { nb.winner = nb.attacker; navalWinners[nb.wk] = nb.attacker; playFrontlineSfx('boom'); }
                                else if (nb.progress <= 2) { nb.winner = nb.defender; navalWinners[nb.wk] = nb.defender; playFrontlineSfx('boom'); }
                            } else if (nb.winner === nb.attacker) {
                                const sA = nb.attShips[Math.floor(Math.random() * nb.attShips.length)];
                                nv.shells.push({ sx: sA.x, sy: sA.y, tx: nb.defPort.x + (Math.random() - 0.5) * 1.8, ty: nb.defPort.y + (Math.random() - 0.5) * 1.8, t: 0, dur: 0.78 + Math.random() * 0.2, col: '#fb923c', isShore: true });
                            }
                        });
                    }

                    const tWave = now * 0.0028;
                    const _svgShip = (x, y, angDeg, hull, trim, bob, hpFrac, sinking) => {
                        const op = sinking ? '0.45' : '0.98';
                        const rot = (angDeg + (sinking ? 16 : 0)).toFixed(1);
                        const hpBar = (!sinking && hpFrac < 0.99)
                            ? `<g transform="translate(0,-2.1)"><rect x="-1.6" y="-0.3" width="3.2" height="0.55" fill="rgba(15,23,42,0.8)"/><rect x="-1.6" y="-0.3" width="${(3.2 * Math.max(0, hpFrac)).toFixed(2)}" height="0.55" fill="${hpFrac > 0.45 ? '#22c55e' : '#ef4444'}"/></g>`
                            : '';
                        return `<g transform="translate(${x.toFixed(2)},${(y + bob).toFixed(2)})" opacity="${op}">
                            <g transform="rotate(${rot})">
                                <!-- Çift köpük izi (modern destroyer wake) -->
                                <path d="M-2.7,-0.45 L-5.2,-1.15 M-2.7,0.45 L-5.2,1.15 M-2.9,0 L-4.6,0" stroke="#e0f2fe" stroke-width="0.24" opacity="0.52" stroke-linecap="round"/>
                                <!-- Gizli/stealth açılı ana gövde -->
                                <path d="M3.15,0 L1.85,-0.58 L0.2,-0.88 L-2.35,-0.76 L-2.85,-0.45 L-2.85,0.45 L-2.35,0.76 L0.2,0.88 L1.85,0.58 Z" fill="${hull}" stroke="#020617" stroke-width="0.22"/>
                                <!-- Renkli güverte bandı & baş taraf -->
                                <path d="M2.1,0 L0.6,-0.56 L-2.1,-0.52 L-2.1,0.52 L0.6,0.56 Z" fill="${trim}" opacity="0.82"/>
                                <!-- Kıç helikopter pisti (H) -->
                                <circle cx="-2.15" cy="0" r="0.46" fill="#1e293b" stroke="#f8fafc" stroke-width="0.12"/>
                                <path d="M-2.3,-0.18 L-2.3,0.18 M-2.0,-0.18 L-2.0,0.18 M-2.3,0 L-2.0,0" stroke="#f8fafc" stroke-width="0.1"/>
                                <!-- Katmanlı radar köprüsü & VLS füze hücreleri -->
                                <rect x="-0.95" y="-0.4" width="1.15" height="0.8" rx="0.12" fill="#e2e8f0" stroke="#0f172a" stroke-width="0.12"/>
                                <rect x="-0.3" y="-0.16" width="0.34" height="0.32" fill="#0f172a"/>
                                <rect x="0.45" y="-0.28" width="0.52" height="0.56" fill="#334155" stroke="#94a3b8" stroke-width="0.08"/>
                                <!-- Baş top tareti & uzun namlu -->
                                <circle cx="1.65" cy="0" r="0.3" fill="#f8fafc" stroke="#0f172a" stroke-width="0.12"/>
                                <line x1="1.8" y1="0" x2="3.2" y2="0" stroke="#fef08a" stroke-width="0.26" stroke-linecap="round"/>
                            </g>${hpBar}
                        </g>`;
                    };

                    let shipsSvg = '';
                    pairsList.forEach(nb => {
                        const cA = getCountry(nb.attacker), cB = getCountry(nb.defender);
                        const isPlayerAtt = nb.attacker === state.playerId;
                        const trimA = isPlayerAtt ? '#38bdf8' : (cA?.color || '#f43f5e');
                        const trimB = !isPlayerAtt ? '#38bdf8' : (cB?.color || '#fb7185');
                        shipsSvg += `<line x1="${nb.attCenter.x.toFixed(1)}" y1="${nb.attCenter.y.toFixed(1)}" x2="${nb.defCenter.x.toFixed(1)}" y2="${nb.defCenter.y.toFixed(1)}" stroke="rgba(125,211,252,0.34)" stroke-width="0.36" stroke-dasharray="1.6 1.6"/>`;
                        const attHp = Math.max(0.25, nb.progress / 100);
                        const defHp = Math.max(0.25, 1 - nb.progress / 100);
                        const angDeg = nb.axisAng * 180 / Math.PI;
                        nb.attShips.forEach((s, i) => {
                            shipsSvg += _svgShip(s.x, s.y, angDeg, '#334155', trimA, Math.sin(tWave + i * 1.4) * 0.25, attHp, nb.winner === nb.defender && i > 0);
                        });
                        nb.defShips.forEach((s, i) => {
                            shipsSvg += _svgShip(s.x, s.y, angDeg + 180, '#1e293b', trimB, Math.sin(tWave + i * 1.4 + 2.1) * 0.25, defHp, nb.winner === nb.attacker && i > 0);
                        });
                    });
                    svgShipLayer.innerHTML = shipsSvg;

                    let fxSvg = '';
                    for (let i = nv.shells.length - 1; i >= 0; i--) {
                        const sh = nv.shells[i];
                        sh.t += dt / sh.dur;
                        if (sh.t < 0) continue;
                        if (sh.t >= 1) {
                            nv.splashes.push({ x: sh.tx, y: sh.ty, t: 0, isShore: sh.isShore });
                            if (Math.random() < 0.65) nv.smoke.push({ x: sh.tx, y: sh.ty, t: 0, r: 0.7 + Math.random() * 0.6 });
                            nv.shells.splice(i, 1);
                            continue;
                        }
                        const u = sh.t, pu = Math.max(0, u - 0.16);
                        const cx = sh.sx + (sh.tx - sh.sx) * u, cy = sh.sy + (sh.ty - sh.sy) * u - Math.sin(u * Math.PI) * (sh.isShore ? 3.2 : 2.1);
                        const px = sh.sx + (sh.tx - sh.sx) * pu, py = sh.sy + (sh.ty - sh.sy) * pu - Math.sin(pu * Math.PI) * (sh.isShore ? 3.2 : 2.1);
                        fxSvg += `<line x1="${px.toFixed(2)}" y1="${py.toFixed(2)}" x2="${cx.toFixed(2)}" y2="${cy.toFixed(2)}" stroke="${sh.col}" stroke-width="0.45" stroke-linecap="round" opacity="0.82"/>`
                            + `<circle cx="${cx.toFixed(2)}" cy="${cy.toFixed(2)}" r="0.52" fill="#fffbeb"/>`;
                    }
                    for (let i = nv.splashes.length - 1; i >= 0; i--) {
                        const sp = nv.splashes[i];
                        sp.t += dt / 0.52;
                        if (sp.t >= 1) { nv.splashes.splice(i, 1); continue; }
                        fxSvg += `<circle cx="${sp.x.toFixed(2)}" cy="${sp.y.toFixed(2)}" r="${(0.45 + sp.t * 1.9).toFixed(2)}" fill="none" stroke="${sp.isShore ? '#fb923c' : '#e0f2fe'}" stroke-width="${sp.isShore ? '0.45' : '0.32'}" opacity="${((1 - sp.t) * 0.9).toFixed(2)}"/>`;
                    }
                    for (let i = nv.smoke.length - 1; i >= 0; i--) {
                        const sm = nv.smoke[i];
                        sm.t += dt / 0.85;
                        if (sm.t >= 1) { nv.smoke.splice(i, 1); continue; }
                        fxSvg += `<circle cx="${sm.x.toFixed(2)}" cy="${(sm.y - sm.t * 1.4).toFixed(2)}" r="${(sm.r + sm.t * 1.1).toFixed(2)}" fill="#cbd5e1" opacity="${((1 - sm.t) * 0.45).toFixed(2)}"/>`;
                    }
                    svgFxLayer.innerHTML = fxSvg;
                }

            }
            if (!window._cepheLoopStarted) { window._cepheLoopStarted = true; requestAnimationFrame(drawCepheFront); }
        })();
    </script>
</body>
</html>