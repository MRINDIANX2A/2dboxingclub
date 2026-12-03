<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>X2A Arcade Boxing 2D</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@500;700;800;900&family=Noto+Sans+Devanagari:wght@600;700;800&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            background-color: #090d16;
            font-family: 'Inter', 'Noto Sans Devanagari', sans-serif;
            touch-action: none;
            user-select: none;
        }
        canvas {
            display: block;
            width: 100%;
            height: 100%;
        }
        .punch-btn {
            background: linear-gradient(135deg, #ef4444, #b91c1c);
            box-shadow: 0 5px 16px rgba(239, 68, 68, 0.45);
        }
        .punch-btn:active {
            transform: scale(0.92);
        }
        .hook-btn {
            background: linear-gradient(135deg, #f97316, #c2410c);
            box-shadow: 0 5px 16px rgba(249, 115, 22, 0.45);
        }
        .hook-btn:active {
            transform: scale(0.92);
        }
        .super-btn {
            background: linear-gradient(135deg, #facc15, #ca8a04);
            box-shadow: 0 5px 18px rgba(250, 204, 21, 0.55);
        }
        .super-btn:active {
            transform: scale(0.92);
        }
        .lobby-banner-bg {
            background-size: cover;
            background-position: center;
        }
    </style>
</head>
<body>
    <!-- Main 2D Boxing Ring Canvas -->
    <canvas id="boxingCanvas"></canvas>

    <!-- Non-blocking Toast Banner (No alert/confirm) -->
    <div id="gameToast" class="hidden fixed top-4 inset-x-0 z-50 flex justify-center pointer-events-none px-4">
        <div id="gameToastText" class="px-4 py-2 rounded-2xl bg-slate-950/95 border border-amber-400/60 text-amber-200 font-black text-xs sm:text-sm shadow-2xl">
            ✅ Ready
        </div>
    </div>

    <!-- Match Top HUD -->
    <div id="matchHud" class="hidden fixed top-3 inset-x-3 z-20 pointer-events-none">
        <div class="max-w-4xl w-full mx-auto bg-slate-950/85 backdrop-blur-md border border-white/15 rounded-2xl p-2.5 sm:p-3.5 shadow-2xl space-y-2">
            <div class="grid grid-cols-11 items-center gap-2">
                <!-- P1 HP & Super Meter -->
                <div class="col-span-5 space-y-1">
                    <div class="flex items-center justify-between text-[11px] sm:text-xs font-black">
                        <span id="hudP1Name" class="text-sky-300 truncate">FIGHTER X2A</span>
                        <span id="hudP1HpText" class="text-white">100%</span>
                    </div>
                    <div class="h-3 bg-slate-800 rounded-full overflow-hidden border border-white/10">
                        <div id="hudP1HpBar" class="h-full bg-gradient-to-r from-sky-400 to-emerald-400 transition-all duration-150" style="width: 100%"></div>
                    </div>
                    <div class="h-1.5 bg-slate-800 rounded-full overflow-hidden">
                        <div id="hudP1SuperBar" class="h-full bg-gradient-to-r from-amber-400 to-pink-500 transition-all duration-150" style="width: 25%"></div>
                    </div>
                </div>

                <!-- Round & Timer -->
                <div class="col-span-1 flex flex-col items-center justify-center text-center">
                    <span id="hudRoundText" class="text-[10px] font-black text-amber-300 uppercase">R1/1</span>
                    <span id="hudTimerText" class="text-sm sm:text-lg font-black text-white leading-none">60</span>
                    <span id="hudComboText" class="hidden mt-0.5 px-1.5 py-0.2 rounded-full bg-amber-400 text-slate-950 text-[9px] font-black">0x</span>
                </div>

                <!-- P2 HP & Super Meter -->
                <div class="col-span-5 space-y-1">
                    <div class="flex items-center justify-between text-[11px] sm:text-xs font-black">
                        <span id="hudP2HpText" class="text-white">100%</span>
                        <span id="hudP2Name" class="text-rose-300 truncate">ROOKIE BOT</span>
                    </div>
                    <div class="h-3 bg-slate-800 rounded-full overflow-hidden border border-white/10 flex justify-end">
                        <div id="hudP2HpBar" class="h-full bg-gradient-to-l from-rose-500 to-amber-400 transition-all duration-150" style="width: 100%"></div>
                    </div>
                    <div class="h-1.5 bg-slate-800 rounded-full overflow-hidden flex justify-end">
                        <div id="hudP2SuperBar" class="h-full bg-gradient-to-l from-pink-500 to-amber-400 transition-all duration-150" style="width: 15%"></div>
                    </div>
                </div>
            </div>

            <div class="flex items-center justify-between text-[11px] pointer-events-auto">
                <span id="modeBadgeLabel" class="px-2.5 py-0.5 rounded-full bg-white/10 text-amber-200 font-extrabold">1P VS CPU</span>
                <div class="flex items-center gap-2">
                    <button id="soundBtn" type="button" onclick="toggleSound()" class="px-2.5 py-1 rounded-xl bg-white/10 hover:bg-white/20 text-white font-bold cursor-pointer">
                        🔊 Sound
                    </button>
                    <button type="button" onclick="openLobby()" class="px-3 py-1 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-black cursor-pointer">
                        🏠 LOBBY
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Center Impact / Round Banner -->
    <div id="calloutBanner" class="hidden fixed top-1/3 inset-x-0 z-20 flex justify-center pointer-events-none">
        <div id="calloutText" class="px-5 py-2 rounded-2xl bg-slate-950/90 border-2 border-amber-400 text-amber-300 font-black text-base sm:text-xl tracking-wide shadow-2xl">
            🔔 ROUND 1 - FIGHT!
        </div>
    </div>

    <!-- Bottom Touch / Arcade Controls -->
    <div id="bottomControls" class="hidden fixed bottom-4 inset-x-4 z-20 flex items-end justify-between gap-3 pointer-events-none">
        <div class="flex items-center gap-2 pointer-events-auto">
            <button id="moveLeftBtn" type="button" class="w-14 h-14 rounded-2xl bg-slate-900/85 border border-white/20 text-white font-black text-lg flex items-center justify-center shadow-lg cursor-pointer">
                ◀
            </button>
            <button id="moveRightBtn" type="button" class="w-14 h-14 rounded-2xl bg-slate-900/85 border border-white/20 text-white font-black text-lg flex items-center justify-center shadow-lg cursor-pointer">
                ▶
            </button>
            <button id="guardBtn" type="button" class="px-3.5 h-14 rounded-2xl bg-emerald-600/90 border border-emerald-300/40 text-white font-black text-xs flex items-center justify-center shadow-lg cursor-pointer">
                🛡️ GUARD
            </button>
        </div>

        <div class="flex items-center gap-2 pointer-events-auto">
            <button type="button" onclick="triggerPunch(0, 'jab')" class="punch-btn w-14 h-14 sm:w-16 sm:h-16 rounded-full text-white font-black text-[11px] flex flex-col items-center justify-center cursor-pointer">
                <span>👊</span>
                <span>JAB</span>
            </button>
            <button type="button" onclick="triggerPunch(0, 'hook')" class="hook-btn w-14 h-14 sm:w-16 sm:h-16 rounded-full text-white font-black text-[11px] flex flex-col items-center justify-center cursor-pointer">
                <span>🥊</span>
                <span>HOOK</span>
            </button>
            <button id="superBtnP1" type="button" onclick="triggerPunch(0, 'super')" class="super-btn w-14 h-14 sm:w-16 sm:h-16 rounded-full text-slate-950 font-black text-[11px] flex flex-col items-center justify-center cursor-pointer">
                <span>⚡</span>
                <span>SUPER</span>
            </button>
        </div>
    </div>

    <!-- Fighter Lobby & Customization Modal (Standalone Colorful Ring Dressing Room) -->
    <div id="lobbyOverlay" class="fixed inset-0 z-30 bg-gradient-to-br from-indigo-950/95 via-fuchsia-950/90 to-slate-950/95 backdrop-blur-md flex items-center justify-center p-2.5 sm:p-4 overflow-y-auto">
        <div class="max-w-5xl w-full bg-slate-900/95 border-2 border-amber-400/40 rounded-3xl overflow-hidden text-white shadow-2xl my-auto">

            <!-- Dynamic Profile Banner Header -->
            <div id="lobbyProfileBanner" class="lobby-banner-bg relative p-4 sm:p-5 bg-gradient-to-r from-indigo-700 via-fuchsia-700 to-amber-600 border-b border-white/15">
                <div class="flex flex-wrap items-center justify-between gap-3">
                    <!-- Profile Avatar + Name + Badges -->
                    <div class="flex items-center gap-3 bg-slate-950/65 backdrop-blur-md p-2.5 pr-4 rounded-2xl border border-white/15">
                        <div class="relative">
                            <img id="lobbyAvatarImg" src="https://placehold.co/96x96/0284c7/ffffff?text=X2A" onerror="this.src='https://placehold.co/96x96/0284c7/ffffff?text=X2A'" alt="Profile" class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl object-cover border-2 border-amber-300">
                            <button type="button" onclick="openProfileCustomizeModal()" title="Profile Photo & Banner" class="absolute -bottom-1.5 -right-1.5 w-6 h-6 rounded-full bg-amber-400 text-slate-950 font-black text-xs flex items-center justify-center shadow cursor-pointer">
                                ✏️
                            </button>
                        </div>
                        <div>
                            <div class="flex flex-wrap items-center gap-1.5">
                                <span id="lobbyDisplayName" class="text-sm sm:text-base font-black text-white">FIGHTER X2A</span>
                                <span id="badgeV" class="hidden px-1.5 py-0.5 rounded bg-rose-500 text-white text-[10px] font-black">V BADGE</span>
                                <span id="badgePro" class="hidden px-1.5 py-0.5 rounded bg-amber-400 text-slate-950 text-[10px] font-black">PRO</span>
                                <span id="badgeMod" class="hidden px-1.5 py-0.5 rounded bg-cyan-400 text-slate-950 text-[10px] font-black">MOD</span>
                            </div>
                            <div class="flex flex-wrap items-center gap-1.5 mt-0.5">
                                <span class="text-[11px] font-extrabold text-amber-300 bg-slate-900/90 border border-amber-400/30 px-2 py-0.5 rounded-lg">
                                    UID: <span id="lobbyUidText">84729104</span>
                                </span>
                                <button type="button" onclick="copyPlayerUid()" title="UID कॉपी करें" class="px-1.5 py-0.5 rounded-lg bg-white/15 hover:bg-white/25 text-[10px] font-black text-white cursor-pointer">
                                    📋 Copy
                                </button>
                            </div>
                            <div class="flex items-center gap-2 text-[11px] text-slate-200 font-bold mt-0.5">
                                <span>🏆 Wins: <strong id="lobbyWinsCount" class="text-emerald-300">0</strong></span>
                                <span>•</span>
                                <span>💥 KO: <strong id="lobbyKoCount" class="text-amber-300">0</strong></span>
                            </div>
                        </div>
                    </div>

                    <!-- Gold, Diamonds, Profile Edit, Events & Admin Buttons -->
                    <div class="flex flex-wrap items-center gap-2">
                        <div class="flex items-center gap-1.5 bg-slate-950/75 px-3 py-1.5 rounded-2xl border border-amber-400/40 text-xs font-black">
                            <span>🪙</span>
                            <span id="goldBalanceText" class="text-amber-300">1500</span>
                        </div>
                        <div class="flex items-center gap-1.5 bg-slate-950/75 px-3 py-1.5 rounded-2xl border border-cyan-400/40 text-xs font-black">
                            <span>💎</span>
                            <span id="diamondBalanceText" class="text-cyan-300">150</span>
                        </div>
                        <button type="button" onclick="openProfileCustomizeModal()" class="px-3 py-2 rounded-2xl bg-slate-950/80 hover:bg-slate-900 border border-white/20 text-xs font-black text-white cursor-pointer">
                        🖼️ Profile & Banner
                    </button>
                    <button type="button" onclick="openPlayerLoginModal()" class="px-3 py-2 rounded-2xl bg-gradient-to-r from-sky-400 to-indigo-500 text-slate-950 text-xs font-black shadow-lg cursor-pointer">
                        🔐 LOGIN
                    </button>
                    <button type="button" onclick="openParivartanModal()" class="px-3 py-2 rounded-2xl bg-gradient-to-r from-violet-400 to-fuchsia-400 text-slate-950 text-xs font-black shadow-lg cursor-pointer">
                        ✨ 25 PARIVARTAN
                    </button>
                    <button type="button" onclick="openCharacterShopModal()" class="px-3.5 py-2 rounded-2xl bg-gradient-to-r from-cyan-400 via-sky-400 to-indigo-400 text-slate-950 text-xs font-black shadow-lg cursor-pointer">
                        🥊 CHARACTERS
                    </button>
                    <button type="button" onclick="openEventsShopModal()" class="px-3.5 py-2 rounded-2xl bg-gradient-to-r from-pink-500 to-amber-400 text-slate-950 text-xs font-black shadow-lg cursor-pointer">
                        🎪 EVENTS SHOP
                    </button>
                        <button type="button" onclick="openPlayerLoginModal()" class="px-3 py-2 rounded-2xl bg-gradient-to-r from-sky-400 to-indigo-500 text-slate-950 text-xs font-black shadow-lg cursor-pointer">
                            🔐 LOGIN
                        </button>
                        <button type="button" onclick="openEventsShopModal()" class="px-3.5 py-2 rounded-2xl bg-gradient-to-r from-pink-500 to-amber-400 text-slate-950 text-xs font-black shadow-lg cursor-pointer">
                            🎪 EVENTS SHOP
                        </button>
                        <button type="button" onclick="openLeaderboardModal()" class="px-3 py-2 rounded-2xl bg-gradient-to-r from-emerald-400 to-cyan-400 text-slate-950 text-xs font-black shadow-lg cursor-pointer">
                            🏆 LEADERBOARD
                        </button>
                        <button type="button" onclick="openAdminModal()" class="px-3 py-2 rounded-2xl bg-slate-950/85 hover:bg-slate-900 border border-amber-400/50 text-xs font-black text-amber-300 cursor-pointer">
                            🛡️ ADMIN
                        </button>
                    </div>
                </div>
            </div>

            <!-- Main Lobby Body -->
            <div class="p-4 sm:p-6 space-y-4">
                <div class="grid grid-cols-1 md:grid-cols-12 gap-5 items-start">
                    <!-- Left Column: Live Boxer Preview Card -->
                    <div class="md:col-span-5 bg-gradient-to-b from-slate-800/90 to-slate-950 border border-white/15 rounded-2xl p-4 flex flex-col items-center text-center space-y-3">
                        <div class="w-full flex items-center justify-between text-[11px] font-extrabold text-slate-400">
                            <span>BOXER LOADOUT</span>
                            <span id="lobbyStyleLabel" class="text-amber-300">⚡ SPEEDSTER</span>
                        </div>

                        <canvas id="lobbyPreviewCanvas" width="240" height="165" class="w-full max-w-[240px] h-[165px] rounded-2xl bg-gradient-to-t from-indigo-900/70 via-purple-900/40 to-slate-950 border border-white/10"></canvas>

                        <div id="equippedBundleLabel" class="text-[11px] font-black text-fuchsia-300 bg-fuchsia-500/15 border border-fuchsia-400/30 px-3 py-1 rounded-full">
                            Outfit: Classic Striker
                        </div>

                        <div class="w-full space-y-1.5">
                            <label for="fighterNameInput" class="block text-[11px] font-bold text-slate-300">आपका बॉक्सर नाम</label>
                            <input type="text" id="fighterNameInput" maxlength="16" value="FIGHTER X2A" oninput="syncNameAndPreview()"
                                class="w-full px-3 py-2 bg-slate-900 border border-white/15 rounded-xl text-sm font-black text-center text-amber-300 focus:outline-none focus:ring-2 focus:ring-amber-400">
                        </div>

                        <!-- Quick Unlocked/Default Swatches -->
                        <div class="w-full pt-1">
                            <span class="block text-[11px] font-bold text-slate-400 mb-1.5">Gloves & Strip Color</span>
                            <div class="flex items-center justify-center gap-2.5">
                                <button type="button" onclick="selectGloveColor('#38bdf8', '#2563eb', this)" class="color-swatch w-8 h-8 rounded-full bg-sky-400 ring-2 ring-white cursor-pointer"></button>
                                <button type="button" onclick="selectGloveColor('#facc15', '#d97706', this)" class="color-swatch w-8 h-8 rounded-full bg-amber-400 cursor-pointer"></button>
                                <button type="button" onclick="selectGloveColor('#4ade80', '#16a34a', this)" class="color-swatch w-8 h-8 rounded-full bg-emerald-400 cursor-pointer"></button>
                                <button type="button" onclick="selectGloveColor('#c084fc', '#9333ea', this)" class="color-swatch w-8 h-8 rounded-full bg-purple-400 cursor-pointer"></button>
                                <button type="button" onclick="selectGloveColor('#fb7185', '#e11d48', this)" class="color-swatch w-8 h-8 rounded-full bg-rose-400 cursor-pointer"></button>
                            </div>
                        </div>
                    </div>

                    <!-- Right Column: Fight Mode, Rounds & Arena -->
                    <div class="md:col-span-7 space-y-4">
                        <div>
                            <label class="block text-xs font-extrabold text-slate-300 mb-1.5">1. फाइट मोड चुनें (Fight Mode)</label>
                            <div class="grid grid-cols-3 gap-2">
                                <button type="button" onclick="selectMode('CPU_EASY', this)" class="mode-pill py-2.5 px-2 rounded-xl bg-slate-800 border-2 border-amber-400 text-xs font-black text-sky-300 cursor-pointer">
                                    1P VS CPU
                                </button>
                                <button type="button" onclick="selectMode('CPU_PRO', this)" class="mode-pill py-2.5 px-2 rounded-xl bg-slate-800 border border-white/10 text-xs font-black text-amber-300 cursor-pointer">
                                    1P PRO BOT
                                </button>
                                <button type="button" onclick="selectMode('2P_LOCAL', this)" class="mode-pill py-2.5 px-2 rounded-xl bg-slate-800 border border-white/10 text-xs font-black text-pink-300 cursor-pointer">
                                    2 PLAYERS
                                </button>
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div>
                                <label class="block text-xs font-extrabold text-slate-300 mb-1.5">2. फाइटिंग स्टाइल</label>
                                <div class="grid grid-cols-2 gap-2">
                                    <button type="button" onclick="selectFightStyle('SPEED', this)" class="style-pill py-2 px-2 rounded-xl bg-slate-800 border-2 border-cyan-400 text-[11px] font-black text-cyan-300 cursor-pointer">
                                        ⚡ Speedster
                                    </button>
                                    <button type="button" onclick="selectFightStyle('POWER', this)" class="style-pill py-2 px-2 rounded-xl bg-slate-800 border border-white/10 text-[11px] font-black text-rose-300 cursor-pointer">
                                        💥 Heavy Slugger
                                    </button>
                                </div>
                            </div>

                            <div>
                                <label class="block text-xs font-extrabold text-slate-300 mb-1.5">3. राउंड्स (Rounds)</label>
                                <div class="grid grid-cols-2 gap-2">
                                    <button type="button" onclick="selectMaxRounds(1, this)" class="round-pill py-2 px-2 rounded-xl bg-slate-800 border-2 border-emerald-400 text-[11px] font-black text-emerald-300 cursor-pointer">
                                        1 Round Quick
                                    </button>
                                    <button type="button" onclick="selectMaxRounds(2, this)" class="round-pill py-2 px-2 rounded-xl bg-slate-800 border border-white/10 text-[11px] font-black text-amber-300 cursor-pointer">
                                        2 Rounds Match
                                    </button>
                                </div>
                            </div>
                        </div>

                        <div>
                            <label class="block text-xs font-extrabold text-slate-300 mb-1.5">4. स्टेडियम अरीना थीम</label>
                            <div class="grid grid-cols-2 sm:grid-cols-5 gap-2">
                                <button type="button" onclick="selectArena('NEON', this)" class="arena-pill py-2.5 px-2 rounded-xl bg-gradient-to-r from-indigo-600 to-pink-600 border-2 border-white text-[11px] font-black text-white cursor-pointer">
                                    🌃 Neon Arena
                                </button>
                                <button type="button" onclick="selectArena('CAGE', this)" class="arena-pill py-2.5 px-2 rounded-xl bg-gradient-to-r from-pink-700 to-orange-500 border border-white/15 text-[11px] font-black text-white cursor-pointer">
                                    🔥 Crimson Club
                                </button>
                                <button type="button" onclick="selectArena('GOLD', this)" class="arena-pill py-2.5 px-2 rounded-xl bg-gradient-to-r from-amber-600 to-yellow-400 border border-white/15 text-[11px] font-black text-slate-950 cursor-pointer">
                                    👑 Gold Stadium
                                </button>
                                <button type="button" onclick="selectArena('ROYAL_DOME', this)" class="arena-pill py-2.5 px-2 rounded-xl bg-gradient-to-r from-cyan-600 to-blue-800 border border-white/15 text-[11px] font-black text-white cursor-pointer">
                                    🏟️ Royal Dome
                                </button>
                                <button type="button" onclick="selectArena('SUNSET_COLOSSEUM', this)" class="arena-pill py-2.5 px-2 rounded-xl bg-gradient-to-r from-rose-600 to-amber-500 border border-white/15 text-[11px] font-black text-white cursor-pointer">
                                    🌅 Colosseum
                                </button>
                            </div>
                        </div>

                        <div class="bg-slate-950/85 border border-white/10 rounded-2xl p-3 text-[11px] text-slate-300 space-y-1">
                            <p><strong class="text-sky-300">P1:</strong> <span class="text-white font-bold">A / D</span> चलें • <span class="text-white font-bold">S</span> Guard • <span class="text-white font-bold">J</span> Jab • <span class="text-white font-bold">K</span> Hook • <span class="text-amber-300 font-bold">L</span> Super KO</p>
                            <p><strong class="text-pink-300">P2:</strong> <span class="text-white font-bold">◀ / ▶</span> चलें • <span class="text-white font-bold">▼</span> Guard • <span class="text-white font-bold">M / 1</span> Jab • <span class="text-amber-300 font-bold">, / 2</span> Hook</p>
                        </div>
                    </div>
                </div>

                <button type="button" onclick="startFightFromLobby()" class="w-full py-3.5 rounded-2xl bg-gradient-to-r from-amber-400 via-pink-500 to-cyan-400 text-slate-950 font-black text-base tracking-wide shadow-xl cursor-pointer hover:brightness-105 transition">
                    🔔 START CHAMPIONSHIP FIGHT!
                </button>
            </div>
        </div>
    </div>

    <!-- Profile Picture & Banner Customization Modal -->
    <div id="profileCustomizeModal" class="hidden fixed inset-0 z-40 bg-slate-950/85 backdrop-blur-md flex items-center justify-center p-4 overflow-y-auto">
        <div class="max-w-md w-full bg-slate-900 border border-white/15 rounded-3xl p-5 text-white shadow-2xl space-y-4 my-auto">
            <div class="flex items-center justify-between border-b border-white/10 pb-3">
                <h2 class="text-base sm:text-lg font-black text-amber-300">🖼️ Profile Picture & Banner</h2>
                <button type="button" onclick="closeProfileCustomizeModal()" class="px-2.5 py-1 rounded-xl bg-slate-800 text-xs font-bold cursor-pointer">✕</button>
            </div>

            <div class="space-y-2">
                <label class="block text-xs font-bold text-slate-300">Profile Picture चुनें या अपलोड करें</label>
                <div class="grid grid-cols-4 gap-2">
                    <button type="button" onclick="setAvatarPreset('https://placehold.co/96x96/0284c7/ffffff?text=X2A')" class="h-12 rounded-xl bg-sky-600 text-xs font-black cursor-pointer">X2A</button>
                    <button type="button" onclick="setAvatarPreset('https://placehold.co/96x96/e11d48/ffffff?text=KO')" class="h-12 rounded-xl bg-rose-600 text-xs font-black cursor-pointer">KO</button>
                    <button type="button" onclick="setAvatarPreset('https://placehold.co/96x96/16a34a/ffffff?text=PRO')" class="h-12 rounded-xl bg-emerald-600 text-xs font-black cursor-pointer">PRO</button>
                    <button type="button" onclick="setAvatarPreset('https://placehold.co/96x96/9333ea/ffffff?text=👑')" class="h-12 rounded-xl bg-purple-600 text-xs font-black cursor-pointer">👑</button>
                </div>
                <input type="file" accept="image/*" onchange="handleAvatarFileChange(event)" class="w-full text-xs text-slate-300 file:mr-2 file:py-1.5 file:px-3 file:rounded-xl file:border-0 file:font-bold file:bg-amber-400 file:text-slate-950 cursor-pointer">
            </div>

            <div class="space-y-2">
                <label class="block text-xs font-bold text-slate-300">Lobby Banner चुनें या अपलोड करें</label>
                <div class="grid grid-cols-3 gap-2">
                    <button type="button" onclick="setBannerPreset('linear-gradient(to right, #4338ca, #c026d3, #d97706)')" class="py-2 rounded-xl bg-gradient-to-r from-indigo-700 via-fuchsia-600 to-amber-600 text-[11px] font-black cursor-pointer">Neon Ring</button>
                    <button type="button" onclick="setBannerPreset('linear-gradient(to right, #991b1b, #ea580c, #facc15)')" class="py-2 rounded-xl bg-gradient-to-r from-red-800 via-orange-600 to-yellow-400 text-[11px] font-black cursor-pointer">Inferno</button>
                    <button type="button" onclick="setBannerPreset('linear-gradient(to right, #065f46, #0284c7, #7c3aed)')" class="py-2 rounded-xl bg-gradient-to-r from-emerald-800 via-sky-600 to-violet-600 text-[11px] font-black cursor-pointer">Cyber Champ</button>
                </div>
                <input type="file" accept="image/*" onchange="handleBannerFileChange(event)" class="w-full text-xs text-slate-300 file:mr-2 file:py-1.5 file:px-3 file:rounded-xl file:border-0 file:font-bold file:bg-cyan-400 file:text-slate-950 cursor-pointer">
            </div>

            <button type="button" onclick="closeProfileCustomizeModal()" class="w-full py-2.5 rounded-2xl bg-amber-400 text-slate-950 font-black text-sm cursor-pointer">
                SAVE & DONE
            </button>
        </div>
    </div>

    <!-- Player Login Modal -->
    <div id="playerLoginModal" class="hidden fixed inset-0 z-40 bg-slate-950/85 backdrop-blur-md flex items-center justify-center p-4 overflow-y-auto">
        <div class="max-w-md w-full bg-slate-900 border border-sky-400/40 rounded-3xl p-5 text-white shadow-2xl space-y-4 my-auto">
            <div class="flex items-center justify-between border-b border-white/10 pb-3">
                <div>
                    <span class="text-[10px] font-black uppercase tracking-widest text-sky-400">FIGHTER ACCOUNT</span>
                    <h2 class="text-base sm:text-lg font-black text-amber-300">🔐 PLAYER LOGIN</h2>
                </div>
                <button type="button" onclick="closePlayerLoginModal()" class="px-2.5 py-1 rounded-xl bg-slate-800 text-xs font-bold cursor-pointer">✕</button>
            </div>

            <form id="playerLoginForm" onsubmit="handlePlayerLoginSubmit(event)" class="space-y-3">
                <div>
                    <label for="loginPlayerNameInput" class="block text-xs font-bold text-slate-300 mb-1">बॉक्सर का नाम (Player Name) *</label>
                    <input type="text" id="loginPlayerNameInput" maxlength="16" required placeholder="अपना नाम दर्ज करें..."
                        class="w-full px-3.5 py-2.5 bg-slate-950 border border-white/15 rounded-xl text-sm font-black text-amber-300 focus:outline-none focus:ring-2 focus:ring-sky-400">
                </div>
                <div>
                    <label for="loginPlayerUidInput" class="block text-xs font-bold text-slate-300 mb-1">प्लेयर UID (8 अंकों का)</label>
                    <input type="text" id="loginPlayerUidInput" maxlength="12" placeholder="जैसे: 84729104"
                        class="w-full px-3.5 py-2.5 bg-slate-950 border border-white/15 rounded-xl text-sm font-black text-sky-300 focus:outline-none focus:ring-2 focus:ring-sky-400">
                </div>
                <div>
                    <label for="loginPlayerPassInput" class="block text-xs font-bold text-slate-300 mb-1">पासवर्ड (Password) *</label>
                    <input type="password" id="loginPlayerPassInput" maxlength="24" required placeholder="अपना पासवर्ड दर्ज करें..."
                        class="w-full px-3.5 py-2.5 bg-slate-950 border border-white/15 rounded-xl text-sm font-black text-emerald-300 focus:outline-none focus:ring-2 focus:ring-sky-400">
                </div>
                <button type="submit" class="w-full py-2.5 rounded-2xl bg-gradient-to-r from-sky-400 to-emerald-400 text-slate-950 font-black text-sm cursor-pointer">
                    ✅ LOGIN & CONTINUE
                </button>
            </form>

            <div class="border-t border-white/10 pt-3 space-y-2">
                <p class="text-[11px] font-bold text-slate-400">त्वरित लॉगिन (Quick Profiles):</p>
                <div class="grid grid-cols-2 gap-2">
                    <button type="button" onclick="quickLoginProfile('FIGHTER X2A', '84729104')" class="py-2 px-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 border border-white/10 text-xs font-black text-sky-300 cursor-pointer">
                        ⚡ FIGHTER X2A
                    </button>
                    <button type="button" onclick="quickLoginProfile('KING KO MP', '99281736')" class="py-2 px-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 border border-white/10 text-xs font-black text-amber-300 cursor-pointer">
                        👑 KING KO MP
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Events Shop Modal (Gloves, Strip & Cloths / Bundles) -->
    <div id="eventsShopModal" class="hidden fixed inset-0 z-40 bg-slate-950/85 backdrop-blur-md flex items-center justify-center p-4 overflow-y-auto">
        <div class="max-w-2xl w-full bg-slate-900 border border-amber-400/35 rounded-3xl p-5 text-white shadow-2xl space-y-4 my-auto">
            <div class="flex flex-wrap items-center justify-between gap-2 border-b border-white/10 pb-3">
                <div>
                    <span id="shopEventBadgeLabel" class="text-[10px] font-black uppercase tracking-widest text-pink-400">LIMITED ARENA EVENT</span>
                    <h2 id="shopEventTitleHeading" class="text-lg sm:text-xl font-black text-amber-300">🎪 GLOVES, STRIP & CLOTHS EVENT</h2>
                </div>
                <div class="flex items-center gap-2">
                    <span class="bg-slate-950 px-3 py-1 rounded-xl text-xs font-black text-amber-300 border border-amber-400/30">🪙 <span id="shopGoldText">1500</span></span>
                    <span class="bg-slate-950 px-3 py-1 rounded-xl text-xs font-black text-cyan-300 border border-cyan-400/30">💎 <span id="shopDiamondText">150</span></span>
                    <button type="button" onclick="closeEventsShopModal()" class="px-2.5 py-1 rounded-xl bg-slate-800 text-xs font-bold cursor-pointer">✕</button>
                </div>
            </div>

            <div id="eventShopItemsList" class="grid grid-cols-1 sm:grid-cols-2 gap-3 max-h-[62vh] overflow-y-auto pr-1"></div>
        </div>
    </div>

    <!-- Character Shop Modal (Each Character Costs 500 Diamonds or 5000 Gold) -->
    <div id="characterShopModal" class="hidden fixed inset-0 z-40 bg-slate-950/85 backdrop-blur-md flex items-center justify-center p-4 overflow-y-auto">
        <div class="max-w-2xl w-full bg-slate-900 border border-cyan-400/40 rounded-3xl p-5 text-white shadow-2xl space-y-4 my-auto">
            <div class="flex flex-wrap items-center justify-between gap-2 border-b border-white/10 pb-3">
                <div>
                    <span class="text-[10px] font-black uppercase tracking-widest text-cyan-400">FIGHTER ROSTER SHOP</span>
                    <h2 class="text-lg sm:text-xl font-black text-amber-300">🥊 CHARACTER SHOP (500 💎 या 5000 🪙)</h2>
                </div>
                <div class="flex items-center gap-2">
                    <span class="bg-slate-950 px-3 py-1 rounded-xl text-xs font-black text-amber-300 border border-amber-400/30">🪙 <span id="charShopGoldText">1500</span></span>
                    <span class="bg-slate-950 px-3 py-1 rounded-xl text-xs font-black text-cyan-300 border border-cyan-400/30">💎 <span id="charShopDiamondText">150</span></span>
                    <button type="button" onclick="closeCharacterShopModal()" class="px-2.5 py-1 rounded-xl bg-slate-800 text-xs font-bold cursor-pointer">✕</button>
                </div>
            </div>

            <div id="characterShopItemsList" class="grid grid-cols-1 sm:grid-cols-2 gap-3 max-h-[62vh] overflow-y-auto pr-1"></div>
        </div>
    </div>

    <!-- 25 Naye Parivartan Modal -->
    <div id="parivartanModal" class="hidden fixed inset-0 z-40 bg-slate-950/85 backdrop-blur-md flex items-center justify-center p-4 overflow-y-auto">
        <div class="max-w-2xl w-full bg-slate-900 border border-violet-400/40 rounded-3xl p-5 text-white shadow-2xl space-y-4 my-auto">
            <div class="flex items-center justify-between border-b border-white/10 pb-3">
                <div>
                    <span class="text-[10px] font-black uppercase tracking-widest text-violet-400">MEGA UPGRADE EDITION</span>
                    <h2 class="text-base sm:text-lg font-black text-amber-300">✨ 25 नए परिवर्तन (25 Naye Parivartan)</h2>
                </div>
                <button type="button" onclick="closeParivartanModal()" class="px-2.5 py-1 rounded-xl bg-slate-800 text-xs font-bold cursor-pointer">✕</button>
            </div>

            <div id="parivartanListGrid" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 max-h-[62vh] overflow-y-auto pr-1 text-xs"></div>

            <button type="button" onclick="closeParivartanModal()" class="w-full py-2.5 rounded-2xl bg-gradient-to-r from-violet-400 to-fuchsia-400 text-slate-950 font-black text-sm cursor-pointer">
                LOBBY MEIN WAPAS JAYEIN
            </button>
        </div>
    </div>

    <!-- Leaderboard Modal -->
    <div id="leaderboardModal" class="hidden fixed inset-0 z-40 bg-slate-950/85 backdrop-blur-md flex items-center justify-center p-4 overflow-y-auto">
        <div class="max-w-lg w-full bg-slate-900 border border-emerald-400/40 rounded-3xl p-5 text-white shadow-2xl space-y-4 my-auto">
            <div class="flex items-center justify-between border-b border-white/10 pb-3">
                <div>
                    <span class="text-[10px] font-black uppercase tracking-widest text-emerald-400">CHAMPIONSHIP RANKINGS</span>
                    <h2 class="text-base sm:text-lg font-black text-amber-300">🏆 X2A BOXING LEADERBOARD</h2>
                </div>
                <button type="button" onclick="closeLeaderboardModal()" class="px-2.5 py-1 rounded-xl bg-slate-800 text-xs font-bold cursor-pointer">✕</button>
            </div>

            <div id="leaderboardRowsContainer" class="space-y-2 max-h-[60vh] overflow-y-auto pr-1"></div>

            <button type="button" onclick="closeLeaderboardModal()" class="w-full py-2.5 rounded-2xl bg-emerald-400 text-slate-950 font-black text-sm cursor-pointer">
                BACK TO LOBBY
            </button>
        </div>
    </div>

    <!-- Admin Panel Modal (Password: Hellomy125) -->
    <div id="adminModal" class="hidden fixed inset-0 z-40 bg-slate-950/85 backdrop-blur-md flex items-center justify-center p-4 overflow-y-auto">
        <div class="max-w-lg w-full bg-slate-900 border border-amber-400/40 rounded-3xl p-5 text-white shadow-2xl space-y-4 my-auto">
            <div class="flex items-center justify-between border-b border-white/10 pb-3">
                <h2 class="text-base sm:text-lg font-black text-amber-300">🛡️ X2A BOXING ADMIN PANEL</h2>
                <button type="button" onclick="closeAdminModal()" class="px-2.5 py-1 rounded-xl bg-slate-800 text-xs font-bold cursor-pointer">✕</button>
            </div>

            <!-- Password Gate -->
            <form id="adminAuthForm" onsubmit="handleAdminLogin(event)" class="space-y-3">
                <label for="adminPassInput" class="block text-xs font-bold text-slate-300">Admin Password दर्ज करें</label>
                <input type="password" id="adminPassInput" required placeholder="Password..."
                    class="w-full px-3.5 py-2.5 bg-slate-950 border border-white/15 rounded-xl text-sm font-bold text-white focus:outline-none focus:ring-2 focus:ring-amber-400">
                <p id="adminPassError" class="hidden text-xs font-bold text-rose-400">गलत पासवर्ड! सही पासवर्ड डालें।</p>
                <button type="submit" class="w-full py-2.5 rounded-xl bg-amber-400 text-slate-950 font-black text-sm cursor-pointer">
                    UNLOCK ADMIN
                </button>
            </form>

            <!-- Unlocked Admin Controls -->
            <div id="adminPanelBody" class="hidden space-y-4">
                <!-- Admin: Login As Any Player Profile -->
                <div class="bg-slate-950/90 border border-sky-400/40 rounded-2xl p-3.5 space-y-2.5">
                    <p class="text-xs font-black text-sky-300">🎭 किसी भी खिलाड़ी की प्रोफ़ाइल लॉगिन करें (Admin Login as Player)</p>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                        <input type="text" id="adminImpersonateNameInput" placeholder="खिलाड़ी का नाम (जैसे: KING KO MP)"
                            class="w-full px-3 py-2 bg-slate-900 border border-white/15 rounded-xl text-xs font-black text-amber-300 focus:outline-none focus:ring-2 focus:ring-sky-400">
                        <input type="text" id="adminImpersonateUidInput" placeholder="UID (जैसे: 99281736)"
                            class="w-full px-3 py-2 bg-slate-900 border border-white/15 rounded-xl text-xs font-black text-sky-300 focus:outline-none focus:ring-2 focus:ring-sky-400">
                    </div>
                    <div class="flex flex-wrap items-center gap-1.5">
                        <button type="button" onclick="adminLoginAsPlayerProfile('FIGHTER X2A', '84729104')" class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 text-[11px] font-black text-sky-300 cursor-pointer">⚡ FIGHTER X2A</button>
                        <button type="button" onclick="adminLoginAsPlayerProfile('KING KO MP', '99281736')" class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 text-[11px] font-black text-amber-300 cursor-pointer">👑 KING KO MP</button>
                        <button type="button" onclick="adminLoginAsPlayerProfile('THUNDER KING', '77441122')" class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 text-[11px] font-black text-rose-300 cursor-pointer">🔥 THUNDER KING</button>
                    </div>
                    <button type="button" onclick="adminLoginFromInputs()" class="w-full py-2 rounded-xl bg-gradient-to-r from-sky-400 to-indigo-500 text-slate-950 text-xs font-black cursor-pointer">
                        🎭 इस खिलाड़ी की प्रोफ़ाइल लॉगिन करें
                    </button>
                </div>

                <div class="bg-slate-950/80 border border-white/10 rounded-2xl p-3 space-y-1.5">
                    <label for="adminTargetUidInput" class="block text-xs font-black text-sky-300">🎯 Target Player UID</label>
                    <input type="text" id="adminTargetUidInput" value="84729104" placeholder="Player UID डालें..."
                        class="w-full px-3 py-2 bg-slate-900 border border-white/15 rounded-xl text-xs font-black text-amber-300 focus:outline-none focus:ring-2 focus:ring-amber-400">
                </div>

                <div class="bg-slate-950/80 border border-white/10 rounded-2xl p-3.5 space-y-2.5">
                    <p class="text-xs font-black text-amber-300">💰 Gold & Diamonds दें</p>
                    <div class="grid grid-cols-2 gap-2">
                        <button type="button" onclick="adminGrantCurrency(2000, 0)" class="py-2 rounded-xl bg-amber-500/20 border border-amber-400/50 text-amber-200 text-xs font-black cursor-pointer">+2,000 Gold</button>
                        <button type="button" onclick="adminGrantCurrency(0, 250)" class="py-2 rounded-xl bg-cyan-500/20 border border-cyan-400/50 text-cyan-200 text-xs font-black cursor-pointer">+250 Diamonds</button>
                    </div>
                </div>

                <div class="bg-slate-950/80 border border-white/10 rounded-2xl p-3.5 space-y-2.5">
                    <p class="text-xs font-black text-fuchsia-300">🎁 Special Bundles दें</p>
                    <div class="grid grid-cols-2 gap-2">
                        <button type="button" onclick="adminGrantBundle('Golden Champion Bundle', '#facc15', '#b45309')" class="py-2 rounded-xl bg-fuchsia-500/20 border border-fuchsia-400/50 text-fuchsia-200 text-xs font-black cursor-pointer">Golden Bundle</button>
                        <button type="button" onclick="adminGrantBundle('Shadow Viper Bundle', '#c084fc', '#581c87')" class="py-2 rounded-xl bg-purple-500/20 border border-purple-400/50 text-purple-200 text-xs font-black cursor-pointer">Shadow Bundle</button>
                    </div>
                </div>

                <div class="bg-slate-950/80 border border-white/10 rounded-2xl p-3.5 space-y-2.5">
                    <p class="text-xs font-black text-emerald-300">🏅 Badges Toggle (V Badge / Pro / Moderator)</p>
                    <div class="grid grid-cols-3 gap-2">
                        <button type="button" onclick="adminToggleBadge('vBadge', 'V Badge')" class="py-2 rounded-xl bg-rose-500/20 border border-rose-400/50 text-rose-200 text-xs font-black cursor-pointer">V Badge</button>
                        <button type="button" onclick="adminToggleBadge('proBadge', 'Pro Badge')" class="py-2 rounded-xl bg-amber-500/20 border border-amber-400/50 text-amber-200 text-xs font-black cursor-pointer">Pro Badge</button>
                        <button type="button" onclick="adminToggleBadge('modBadge', 'Mod Badge')" class="py-2 rounded-xl bg-cyan-500/20 border border-cyan-400/50 text-cyan-200 text-xs font-black cursor-pointer">Mod Badge</button>
                    </div>
                </div>

                <!-- Admin: Create New Event & Launch -->
                <div class="bg-slate-950/80 border border-pink-400/30 rounded-2xl p-3.5 space-y-2.5">
                    <p class="text-xs font-black text-pink-300">🎪 नया Event बनाएं और Shop में लाएं</p>
                    <input type="text" id="adminNewEventTitleInput" placeholder="Event नाम (जैसे: Diwali Knockout Event)"
                        class="w-full px-3 py-2 bg-slate-900 border border-white/15 rounded-xl text-xs font-bold text-white focus:outline-none focus:ring-2 focus:ring-pink-400">
                    <input type="text" id="adminNewEventTagInput" placeholder="Tag (जैसे: MEGA FESTIVAL EVENT)"
                        class="w-full px-3 py-2 bg-slate-900 border border-white/15 rounded-xl text-xs font-bold text-amber-200 focus:outline-none focus:ring-2 focus:ring-pink-400">
                    <button type="button" onclick="adminCreateNewEvent()" class="w-full py-2 rounded-xl bg-gradient-to-r from-pink-500 to-amber-400 text-slate-950 text-xs font-black cursor-pointer">
                        🚀 नया Event शुरू करें
                    </button>
                </div>

                <!-- Admin: Create New Bundle & Add to Events Shop -->
                <div class="bg-slate-950/80 border border-amber-400/30 rounded-2xl p-3.5 space-y-2.5">
                    <p class="text-xs font-black text-amber-300">📦 नया Bundle बनाएं और Shop में जोड़ें</p>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                        <input type="text" id="adminNewBundleNameInput" placeholder="Bundle नाम (जैसे: Dragon Fury Bundle)"
                            class="w-full px-3 py-2 bg-slate-900 border border-white/15 rounded-xl text-xs font-bold text-white focus:outline-none focus:ring-2 focus:ring-amber-400">
                        <input type="text" id="adminNewBundleCatInput" placeholder="Category (जैसे: Mythic Bundle)"
                            class="w-full px-3 py-2 bg-slate-900 border border-white/15 rounded-xl text-xs font-bold text-cyan-200 focus:outline-none focus:ring-2 focus:ring-amber-400">
                    </div>
                    <div class="grid grid-cols-3 gap-2">
                        <div>
                            <label class="block text-[10px] font-bold text-slate-400 mb-1">Diamonds कीमत</label>
                            <input type="number" id="adminNewBundleDiamondInput" min="0" value="100"
                                class="w-full px-2.5 py-1.5 bg-slate-900 border border-white/15 rounded-xl text-xs font-black text-cyan-300">
                        </div>
                        <div>
                            <label class="block text-[10px] font-bold text-slate-400 mb-1">Glove Color</label>
                            <input type="color" id="adminNewBundleGloveColor" value="#f43f5e"
                                class="w-full h-8 bg-slate-900 border border-white/15 rounded-xl cursor-pointer">
                        </div>
                        <div>
                            <label class="block text-[10px] font-bold text-slate-400 mb-1">Strip Color</label>
                            <input type="color" id="adminNewBundleStripColor" value="#7c3aed"
                                class="w-full h-8 bg-slate-900 border border-white/15 rounded-xl cursor-pointer">
                        </div>
                    </div>
                    <button type="button" onclick="adminCreateNewBundle()" class="w-full py-2 rounded-xl bg-gradient-to-r from-cyan-400 to-emerald-400 text-slate-950 text-xs font-black cursor-pointer">
                        ➕ नया Bundle Shop में लाएं
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Match End Result Modal -->
    <div id="resultModal" class="hidden fixed inset-0 z-30 bg-slate-950/80 backdrop-blur-md flex items-center justify-center p-4">
        <div class="max-w-sm w-full bg-slate-900 border border-white/15 rounded-3xl p-6 text-center text-white shadow-2xl space-y-4">
            <div id="resultEmoji" class="text-5xl">🏆</div>
            <h2 id="resultTitle" class="text-2xl font-black text-amber-300">KNOCKOUT WIN!</h2>
            <p id="resultDesc" class="text-xs sm:text-sm text-slate-300">शानदार मुक्केबाज़ी!</p>
            <div class="grid grid-cols-2 gap-2.5 pt-1">
                <button type="button" onclick="openLobby()" class="py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 border border-white/15 text-xs font-black text-white cursor-pointer">
                    🏠 LOBBY
                </button>
                <button type="button" onclick="startFightFromLobby()" class="py-2.5 rounded-xl bg-gradient-to-r from-sky-400 to-pink-500 text-slate-950 text-xs font-black cursor-pointer">
                    🔄 REMATCH
                </button>
            </div>
        </div>
    </div>

    <script>
        const canvas = document.getElementById('boxingCanvas');
        const ctx = canvas.getContext('2d');

        // Lobby & Career State
        let selectedMode = 'CPU_EASY';
        let selectedArena = 'NEON';
        let selectedFightStyle = 'SPEED';
        let selectedMaxRounds = 1;
        let p1GloveColor = '#38bdf8';
        let p1ShortsColor = '#2563eb';
        let careerStats = { wins: 0, kos: 0 };

        // Player Economy, Customization & Admin State
        const ADMIN_SECRET_PASS = 'Hellomy125';
        let isAdminAuthenticated = false;
        let playerEconomy = {
            uid: '84729104',
            gold: 1500,
            diamonds: 150,
            avatar: 'https://placehold.co/96x96/0284c7/ffffff?text=X2A',
            banner: 'linear-gradient(to right, #4338ca, #c026d3, #d97706)',
            bundleName: 'Classic Striker',
            characterName: 'Fighter X2A',
            ownedIds: ['classic_blue'],
            ownedCharacterIds: ['char_default_x2a'],
            badges: { vBadge: false, proBadge: false, modBadge: false }
        };

        const CHARACTER_PRICE_DIAMONDS = 500;
        const CHARACTER_PRICE_GOLD = 5000;

        const FIGHTER_CHARACTERS = [
            { id: 'char_default_x2a', name: 'Fighter X2A', role: 'Starter Ring Boxer', skin: '#f1c27d', glove: '#38bdf8', shorts: '#2563eb', freeStarter: true },
            { id: 'char_blaze_fury', name: 'Blaze Fury', role: 'Flame Knockout Fighter', skin: '#e0ac69', glove: '#f97316', shorts: '#b91c1c' },
            { id: 'char_cyber_phantom', name: 'Cyber Phantom', role: 'Neon Speed Striker', skin: '#ffdbac', glove: '#22d3ee', shorts: '#4f46e5' },
            { id: 'char_golden_emperor', name: 'Golden Emperor', role: 'Royal Arena Champion', skin: '#c68642', glove: '#facc15', shorts: '#854d0e' },
            { id: 'char_venom_viper', name: 'Venom Viper', role: 'Precision Counter Boxer', skin: '#8d5524', glove: '#4ade80', shorts: '#065f46' },
            { id: 'char_shadow_reaper', name: 'Shadow Reaper', role: 'Midnight Power Slugger', skin: '#f1c27d', glove: '#c084fc', shorts: '#581c87' }
        ];

        let activeShopEvent = {
            tag: 'LIMITED ARENA EVENT',
            title: '🎪 GLOVES, STRIP & CLOTHS EVENT'
        };

        const NAYE_25_PARIVARTAN = [
            '1. Player Login में Password सुरक्षा विकल्प जोड़ा गया',
            '2. 2 नए Stadiums: Royal Dome और Sunset Colosseum',
            '3. नई Colorful Champions Lobby और Live Preview कार्ड',
            '4. UID One-Click Copy बटन और Badge डिस्प्ले',
            '5. Profile Photo & Custom Banner अपलोड सुविधा',
            '6. Quick Profile Login (FIGHTER X2A / KING KO MP)',
            '7. 2-Round Championship Match मोड',
            '8. Speedster और Heavy Slugger फाइटिंग स्टाइल्स',
            '9. Combo Counter (2x, 3x+ Combo) ट्रैकर',
            '10. रिंग में Energy Pickup (+20 HP & +35 SUPER)',
            '11. Guard Shield Visual Ring और 75% Damage Reduction',
            '12. Super Punch Shockwave Sound Effect',
            '13. Round Bell Audio synthesized WebAudio',
            '14. Sound Mute / Unmute टॉगल बटन',
            '15. Dynamic Spotlight Cones स्टेडियम लाइटिंग',
            '16. Animated Crowd Cheer Dots रिंग क्राउड',
            '17. Corner Ring Posts और 3-Tier Colorful Ropes',
            '18. Responsive High-DPI Canvas स्केलिंग',
            '19. Touch Joystick / Arcade Buttons मोबाइल सपोर्ट',
            '20. Keyboard Shortcuts (A/D, S, J, K, L)',
            '21. Events Shop में Gloves, Strip व Cloths Bundles',
            '22. Live Points Leaderboard रैंकिंग सिस्टम',
            '23. Admin Panel में Gold, Diamonds व Badges कंट्रोल',
            '24. Admin से नया Event और नया Bundle लाइव करने की सुविधा',
            '25. Non-blocking Toast Alerts (बिना pop-up रुकावट)'
        ];

        function openLobby() {
            isFighting = false;
            touchMoveLeft = false;
            touchMoveRight = false;
            touchGuarding = false;

            document.getElementById('matchHud')?.classList.add('hidden');
            document.getElementById('bottomControls')?.classList.add('hidden');
            document.getElementById('resultModal')?.classList.add('hidden');
            document.getElementById('calloutBanner')?.classList.add('hidden');
            document.getElementById('lobbyOverlay')?.classList.remove('hidden');

            if (typeof refreshLobbyAccountUI === 'function') {
                refreshLobbyAccountUI();
            }
            if (typeof drawLobbyPreview === 'function') {
                drawLobbyPreview();
            }
        }

        function startFightFromLobby() {
            const pName = (document.getElementById('fighterNameInput')?.value || '').trim() || 'FIGHTER X2A';
            const oppName = selectedMode === '2P_LOCAL'
                ? 'PLAYER 2'
                : (selectedMode === 'CPU_PRO' ? 'THUNDER KING' : 'ROOKIE BOT');

            const w = canvas.width;
            const floorY = canvas.height * 0.72;
            fighters = [
                {
                    index: 0,
                    name: pName,
                    x: w * 0.34,
                    y: floorY,
                    hp: 100,
                    superMeter: 35,
                    facing: 1,
                    guarding: false,
                    hurtTimer: 0,
                    punch: null,
                    isBot: false,
                    aiTimer: 0,
                    skinColor: '#f1c27d',
                    gloveColor: p1GloveColor,
                    shortsColor: p1ShortsColor
                },
                {
                    index: 1,
                    name: oppName,
                    x: w * 0.66,
                    y: floorY,
                    hp: 100,
                    superMeter: 20,
                    facing: -1,
                    guarding: false,
                    hurtTimer: 0,
                    punch: null,
                    isBot: selectedMode !== '2P_LOCAL',
                    aiTimer: 0.7,
                    skinColor: '#d99b66',
                    gloveColor: selectedMode === 'CPU_PRO' ? '#f43f5e' : '#fb923c',
                    shortsColor: selectedMode === 'CPU_PRO' ? '#9f1239' : '#c2410c'
                }
            ];

            roundNum = 1;
            roundTimer = 60;
            p1ComboCount = 0;
            p1ComboResetTimer = 0;
            energyPickup = null;
            energySpawnTimer = 6;
            sparks = [];
            isFighting = true;

            const modeBadge = document.getElementById('modeBadgeLabel');
            if (modeBadge) {
                modeBadge.textContent = selectedMode === '2P_LOCAL'
                    ? '2 PLAYERS LOCAL'
                    : (selectedMode === 'CPU_PRO' ? '1P PRO BOT' : '1P VS CPU');
            }

            document.getElementById('lobbyOverlay')?.classList.add('hidden');
            document.getElementById('resultModal')?.classList.add('hidden');
            document.getElementById('matchHud')?.classList.remove('hidden');
            document.getElementById('bottomControls')?.classList.remove('hidden');

            updateHud();
            playSfx('bell');
            showBanner('🔔 ROUND 1 - FIGHT!');
        }

        function openProfileCustomizeModal() {
            document.getElementById('profileCustomizeModal')?.classList.remove('hidden');
        }

        function openPlayerLoginModal() {
            const currentName = (document.getElementById('fighterNameInput')?.value || '').trim() || 'FIGHTER X2A';
            const nameEl = document.getElementById('loginPlayerNameInput');
            const uidEl = document.getElementById('loginPlayerUidInput');
            const passEl = document.getElementById('loginPlayerPassInput');
            if (nameEl) nameEl.value = currentName;
            if (uidEl) uidEl.value = playerEconomy.uid || '84729104';
            if (passEl) passEl.value = '';
            document.getElementById('playerLoginModal')?.classList.remove('hidden');
        }

        function closePlayerLoginModal() {
            document.getElementById('playerLoginModal')?.classList.add('hidden');
        }

        function applyPlayerLogin(rawName, rawUid, rawPass) {
            const cleanName = (rawName || '').trim() || 'FIGHTER X2A';
            const cleanUid = (rawUid || '').trim() || String(Math.floor(10000000 + Math.random() * 90000000));
            const cleanPass = String(rawPass || '').trim();
            if (cleanPass.length < 4) {
                showGameToast('❌ कृपया कम से कम 4 अक्षरों का पासवर्ड डालें!');
                return;
            }
            const nameInput = document.getElementById('fighterNameInput');
            if (nameInput) nameInput.value = cleanName;
            playerEconomy.uid = cleanUid;
            const adminTargetEl = document.getElementById('adminTargetUidInput');
            if (adminTargetEl) adminTargetEl.value = cleanUid;
            refreshLobbyAccountUI();
            drawLobbyPreview();
            closePlayerLoginModal();
            showGameToast(`🔐 पासवर्ड लॉगिन सफल: ${cleanName} (UID: ${cleanUid})`);
        }

        function handlePlayerLoginSubmit(e) {
            e.preventDefault();
            const nVal = document.getElementById('loginPlayerNameInput')?.value || '';
            const uVal = document.getElementById('loginPlayerUidInput')?.value || '';
            const pVal = document.getElementById('loginPlayerPassInput')?.value || '';
            applyPlayerLogin(nVal, uVal, pVal);
        }

        function quickLoginProfile(pName, pUid) {
            applyPlayerLogin(pName, pUid, 'x2a1234');
        }

        function openParivartanModal() {
            const grid = document.getElementById('parivartanListGrid');
            if (grid) {
                grid.innerHTML = NAYE_25_PARIVARTAN.map(item => `
                    <div class="p-2.5 rounded-2xl bg-slate-950/85 border border-violet-400/25 text-slate-200 font-bold leading-snug">
                        ${item}
                    </div>
                `).join('');
            }
            document.getElementById('parivartanModal')?.classList.remove('hidden');
        }

        function closeParivartanModal() {
            document.getElementById('parivartanModal')?.classList.add('hidden');
        }

        function closeProfileCustomizeModal() {
            document.getElementById('profileCustomizeModal')?.classList.add('hidden');
        }

        function setAvatarPreset(url) {
            playerEconomy.avatar = url;
            refreshLobbyAccountUI();
            showGameToast('✅ Profile Picture बदल गई!');
        }

        function handleAvatarFileChange(e) {
            const file = e.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = () => {
                playerEconomy.avatar = String(reader.result || '');
                refreshLobbyAccountUI();
                showGameToast('✅ नई Profile Picture सेट हो गई!');
            };
            reader.readAsDataURL(file);
        }

        function setBannerPreset(gradientCss) {
            playerEconomy.banner = gradientCss;
            refreshLobbyAccountUI();
            showGameToast('✅ Lobby Banner बदल गया!');
        }

        function handleBannerFileChange(e) {
            const file = e.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = () => {
                playerEconomy.banner = String(reader.result || '');
                refreshLobbyAccountUI();
                showGameToast('✅ नया Lobby Banner सेट हो गया!');
            };
            reader.readAsDataURL(file);
        }

        function openEventsShopModal() {
            renderEventShopList();
            document.getElementById('eventsShopModal')?.classList.remove('hidden');
        }

        function renderEventShopList() {
            const badgeEl = document.getElementById('shopEventBadgeLabel');
            const headingEl = document.getElementById('shopEventTitleHeading');
            const goldEl = document.getElementById('shopGoldText');
            const diaEl = document.getElementById('shopDiamondText');
            const listEl = document.getElementById('eventShopItemsList');

            if (badgeEl) badgeEl.textContent = activeShopEvent.tag;
            if (headingEl) headingEl.textContent = activeShopEvent.title;
            if (goldEl) goldEl.textContent = String(playerEconomy.gold);
            if (diaEl) diaEl.textContent = String(playerEconomy.diamonds);
            if (!listEl) return;

            listEl.innerHTML = EVENT_SHOP_ITEMS.map(item => {
                const isOwned = playerEconomy.ownedIds.includes(item.id);
                const isEquipped = playerEconomy.bundleName === item.bundle &&
                    p1GloveColor.toLowerCase() === item.glove.toLowerCase() &&
                    p1ShortsColor.toLowerCase() === item.shorts.toLowerCase();

                let costLabel = 'FREE';
                if (!isOwned) {
                    if (item.diamondCost > 0 && item.goldCost > 0) {
                        costLabel = `🪙 ${item.goldCost} / 💎 ${item.diamondCost}`;
                    } else if (item.diamondCost > 0) {
                        costLabel = `💎 ${item.diamondCost}`;
                    } else if (item.goldCost > 0) {
                        costLabel = `🪙 ${item.goldCost}`;
                    }
                }

                const btnText = isEquipped ? '✅ EQUIPPED' : (isOwned ? 'EQUIP NOW' : `BUY (${costLabel})`);
                const btnStyle = isEquipped
                    ? 'bg-emerald-500/20 border border-emerald-400/50 text-emerald-300'
                    : (isOwned
                        ? 'bg-sky-500 hover:bg-sky-400 text-slate-950'
                        : 'bg-gradient-to-r from-amber-400 to-pink-500 hover:brightness-105 text-slate-950');

                return `
                    <div class="bg-slate-950/85 border border-white/10 rounded-2xl p-3.5 flex flex-col justify-between gap-3">
                        <div class="flex items-start justify-between gap-2">
                            <div>
                                <span class="text-[10px] font-black uppercase tracking-wider text-pink-400">${item.cat}</span>
                                <h3 class="text-xs sm:text-sm font-black text-white mt-0.5">${item.name}</h3>
                            </div>
                            <div class="flex items-center gap-1 shrink-0">
                                <span class="w-5 h-5 rounded-full border border-white/40" style="background:${item.glove}" title="Glove Color"></span>
                                <span class="w-5 h-5 rounded-full border border-white/40" style="background:${item.shorts}" title="Strip Color"></span>
                            </div>
                        </div>
                        <button type="button" onclick="purchaseOrEquipShopItem('${item.id}')" class="w-full py-2 rounded-xl text-xs font-black cursor-pointer transition ${btnStyle}">
                            ${btnText}
                        </button>
                    </div>
                `;
            }).join('');
        }

        function purchaseOrEquipShopItem(itemId) {
            const item = EVENT_SHOP_ITEMS.find(entry => entry.id === itemId);
            if (!item) return;

            const alreadyOwned = playerEconomy.ownedIds.includes(item.id);
            if (!alreadyOwned) {
                if (item.diamondCost > 0) {
                    if (playerEconomy.diamonds < item.diamondCost) {
                        showGameToast('❌ पर्याप्त Diamonds नहीं हैं!');
                        return;
                    }
                    playerEconomy.diamonds -= item.diamondCost;
                }
                if (item.goldCost > 0) {
                    if (playerEconomy.gold < item.goldCost) {
                        showGameToast('❌ पर्याप्त Gold नहीं हैं!');
                        return;
                    }
                    playerEconomy.gold -= item.goldCost;
                }
                playerEconomy.ownedIds.push(item.id);
                showGameToast(`🎉 ${item.name} खरीदा और पहना गया!`);
            } else {
                showGameToast(`✅ ${item.bundle} पहन लिया गया!`);
            }

            p1GloveColor = item.glove;
            p1ShortsColor = item.shorts;
            playerEconomy.bundleName = item.bundle;

            document.querySelectorAll('.color-swatch').forEach(el => el.classList.remove('ring-2', 'ring-white'));
            refreshLobbyAccountUI();
            drawLobbyPreview();
            renderEventShopList();
        }

        function closeEventsShopModal() {
            document.getElementById('eventsShopModal')?.classList.add('hidden');
        }

        function openCharacterShopModal() {
            if (!Array.isArray(playerEconomy.ownedCharacterIds)) {
                playerEconomy.ownedCharacterIds = ['char_default_x2a'];
            }
            renderCharacterShopList();
            document.getElementById('characterShopModal')?.classList.remove('hidden');
        }

        function closeCharacterShopModal() {
            document.getElementById('characterShopModal')?.classList.add('hidden');
        }

        function renderCharacterShopList() {
            const goldEl = document.getElementById('charShopGoldText');
            const diaEl = document.getElementById('charShopDiamondText');
            const listEl = document.getElementById('characterShopItemsList');
            if (goldEl) goldEl.textContent = String(playerEconomy.gold);
            if (diaEl) diaEl.textContent = String(playerEconomy.diamonds);
            if (!listEl) return;

            listEl.innerHTML = FIGHTER_CHARACTERS.map(ch => {
                const isOwned = ch.freeStarter || playerEconomy.ownedCharacterIds.includes(ch.id);
                const isSelected = playerEconomy.characterName === ch.name;

                let actionButtonsHtml = '';
                if (isSelected) {
                    actionButtonsHtml = `
                        <button type="button" onclick="equipCharacter('${ch.id}')" class="w-full py-2 rounded-xl text-xs font-black bg-emerald-500/20 border border-emerald-400/50 text-emerald-300 cursor-pointer">
                            ✅ SELECTED IN RING
                        </button>
                    `;
                } else if (isOwned) {
                    actionButtonsHtml = `
                        <button type="button" onclick="equipCharacter('${ch.id}')" class="w-full py-2 rounded-xl text-xs font-black bg-sky-500 hover:bg-sky-400 text-slate-950 cursor-pointer">
                            SELECT CHARACTER
                        </button>
                    `;
                } else {
                    actionButtonsHtml = `
                        <div class="grid grid-cols-2 gap-2">
                            <button type="button" onclick="buyCharacterWithCurrency('${ch.id}', 'diamonds')" class="py-2 px-2 rounded-xl text-[11px] font-black bg-gradient-to-r from-cyan-400 to-sky-500 hover:brightness-105 text-slate-950 cursor-pointer">
                                💎 ${CHARACTER_PRICE_DIAMONDS} Diamonds
                            </button>
                            <button type="button" onclick="buyCharacterWithCurrency('${ch.id}', 'gold')" class="py-2 px-2 rounded-xl text-[11px] font-black bg-gradient-to-r from-amber-400 to-yellow-500 hover:brightness-105 text-slate-950 cursor-pointer">
                                🪙 ${CHARACTER_PRICE_GOLD} Gold
                            </button>
                        </div>
                    `;
                }

                return `
                    <div class="bg-slate-950/85 border ${isSelected ? 'border-emerald-400/60' : 'border-white/10'} rounded-2xl p-3.5 flex flex-col justify-between gap-3">
                        <div class="flex items-start justify-between gap-2">
                            <div>
                                <span class="text-[10px] font-black uppercase tracking-wider text-cyan-400">${ch.role}</span>
                                <h3 class="text-sm font-black text-white mt-0.5">${ch.name}</h3>
                                <p class="text-[11px] text-slate-400 mt-0.5">${ch.freeStarter ? 'Starter Fighter' : `कीमत: ${CHARACTER_PRICE_DIAMONDS} 💎 या ${CHARACTER_PRICE_GOLD} 🪙`}</p>
                            </div>
                            <div class="flex items-center gap-1 shrink-0">
                                <span class="w-5 h-5 rounded-full border border-white/40" style="background:${ch.skin}" title="Skin Tone"></span>
                                <span class="w-5 h-5 rounded-full border border-white/40" style="background:${ch.glove}" title="Glove Color"></span>
                                <span class="w-5 h-5 rounded-full border border-white/40" style="background:${ch.shorts}" title="Shorts Color"></span>
                            </div>
                        </div>
                        ${actionButtonsHtml}
                    </div>
                `;
            }).join('');
        }

        function applyCharacterVisuals(ch) {
            playerEconomy.characterName = ch.name;
            p1GloveColor = ch.glove;
            p1ShortsColor = ch.shorts;
            const nameInput = document.getElementById('fighterNameInput');
            if (nameInput) nameInput.value = ch.name.slice(0, 16);
            if (typeof refreshLobbyAccountUI === 'function') refreshLobbyAccountUI();
            if (typeof drawLobbyPreview === 'function') drawLobbyPreview();
        }

        function equipCharacter(charId) {
            const ch = FIGHTER_CHARACTERS.find(item => item.id === charId);
            if (!ch) return;
            applyCharacterVisuals(ch);
            renderCharacterShopList();
            showGameToast(`🥊 कैरेक्टर ${ch.name} चुन लिया गया!`);
        }

        function buyCharacterWithCurrency(charId, currencyType) {
            const ch = FIGHTER_CHARACTERS.find(item => item.id === charId);
            if (!ch) return;

            if (currencyType === 'diamonds') {
                if (playerEconomy.diamonds < CHARACTER_PRICE_DIAMONDS) {
                    showGameToast(`❌ ${ch.name} के लिए ${CHARACTER_PRICE_DIAMONDS} Diamonds चाहिए!`);
                    return;
                }
                playerEconomy.diamonds -= CHARACTER_PRICE_DIAMONDS;
            } else {
                if (playerEconomy.gold < CHARACTER_PRICE_GOLD) {
                    showGameToast(`❌ ${ch.name} के लिए ${CHARACTER_PRICE_GOLD} Gold चाहिए!`);
                    return;
                }
                playerEconomy.gold -= CHARACTER_PRICE_GOLD;
            }

            if (!playerEconomy.ownedCharacterIds.includes(ch.id)) {
                playerEconomy.ownedCharacterIds.push(ch.id);
            }
            applyCharacterVisuals(ch);
            renderCharacterShopList();
            showGameToast(`🎉 ${ch.name} खरीदा और चुना गया!`);
        }

        function closeLeaderboardModal() {
            document.getElementById('leaderboardModal')?.classList.add('hidden');
        }

        function renderLeaderboardTable() {
            const container = document.getElementById('leaderboardRowsContainer');
            if (!container) return;
            const myName = (document.getElementById('fighterNameInput')?.value || '').trim() || 'FIGHTER X2A';
            const myPts = careerStats.wins * 100 + careerStats.kos * 50;

            const board = [
                { name: 'THUNDER KING', wins: 14, kos: 11, pts: 1950 },
                { name: 'IRON TITAN', wins: 10, kos: 8, pts: 1400 },
                { name: 'ROOKIE REX', wins: 6, kos: 4, pts: 800 },
                { name: myName, wins: careerStats.wins, kos: careerStats.kos, pts: myPts, isMe: true }
            ].sort((a, b) => b.pts - a.pts);

            container.innerHTML = board.map((row, i) => `
                <div class="flex items-center justify-between p-3 rounded-2xl ${row.isMe ? 'bg-emerald-500/15 border border-emerald-400/50' : 'bg-slate-950/80 border border-white/10'} text-xs">
                    <div class="flex items-center gap-2.5">
                        <span class="w-6 h-6 rounded-full bg-amber-400 text-slate-950 font-black flex items-center justify-center">#${i + 1}</span>
                        <div>
                            <p class="font-black text-white">${row.name} ${row.isMe ? '<span class="text-emerald-300">(YOU)</span>' : ''}</p>
                            <p class="text-[11px] text-slate-400">Wins: ${row.wins} • KO: ${row.kos}</p>
                        </div>
                    </div>
                    <span class="font-black text-amber-300 text-sm">${row.pts} PTS</span>
                </div>
            `).join('');
        }

        function openAdminModal() {
            document.getElementById('adminModal').classList.remove('hidden');
            document.getElementById('adminPassError').classList.add('hidden');
            if (isAdminAuthenticated) {
                document.getElementById('adminAuthForm').classList.add('hidden');
                document.getElementById('adminPanelBody').classList.remove('hidden');
            } else {
                document.getElementById('adminAuthForm').classList.remove('hidden');
                document.getElementById('adminPanelBody').classList.add('hidden');
                document.getElementById('adminPassInput').value = '';
            }
        }

        function closeAdminModal() {
            document.getElementById('adminModal').classList.add('hidden');
        }

        function handleAdminLogin(e) {
            e.preventDefault();
            const entered = document.getElementById('adminPassInput')?.value || '';
            if (entered === ADMIN_SECRET_PASS) {
                isAdminAuthenticated = true;
                document.getElementById('adminPassError').classList.add('hidden');
                document.getElementById('adminAuthForm').classList.add('hidden');
                document.getElementById('adminPanelBody').classList.remove('hidden');
                showGameToast('🔓 Admin Panel Unlocked!');
            } else {
                document.getElementById('adminPassError').classList.remove('hidden');
            }
        }

        function adminGrantCurrency(addGold, addDiamonds) {
            const targetUid = getAdminTargetUidLabel();
            playerEconomy.gold += addGold;
            playerEconomy.diamonds += addDiamonds;
            refreshLobbyAccountUI();
            showGameToast(`✅ Admin ने UID ${targetUid} को +${addGold} Gold और +${addDiamonds} Diamonds दिए!`);
        }

        function adminGrantBundle(bundleTitle, gloveHex, shortsHex) {
            const targetUid = getAdminTargetUidLabel();
            p1GloveColor = gloveHex;
            p1ShortsColor = shortsHex;
            playerEconomy.bundleName = bundleTitle;
            refreshLobbyAccountUI();
            drawLobbyPreview();
            showGameToast(`🎁 Admin ने UID ${targetUid} को ${bundleTitle} दिया!`);
        }

        function adminToggleBadge(key, label) {
            const targetUid = getAdminTargetUidLabel();
            playerEconomy.badges[key] = !playerEconomy.badges[key];
            refreshLobbyAccountUI();
            showGameToast(`🏅 UID ${targetUid} • ${label}: ${playerEconomy.badges[key] ? 'ON' : 'OFF'}`);
        }

        function adminLoginAsPlayerProfile(rawName, rawUid) {
            const cleanName = (rawName || '').trim() || 'PLAYER X2A';
            const cleanUid = (rawUid || '').trim() || String(Math.floor(10000000 + Math.random() * 90000000));

            const nameInput = document.getElementById('fighterNameInput');
            if (nameInput) nameInput.value = cleanName;
            playerEconomy.uid = cleanUid;

            const targetUidEl = document.getElementById('adminTargetUidInput');
            if (targetUidEl) targetUidEl.value = cleanUid;
            const impNameEl = document.getElementById('adminImpersonateNameInput');
            if (impNameEl) impNameEl.value = cleanName;
            const impUidEl = document.getElementById('adminImpersonateUidInput');
            if (impUidEl) impUidEl.value = cleanUid;

            refreshLobbyAccountUI();
            drawLobbyPreview();
            closeAdminModal();
            showGameToast(`🎭 Admin लॉगिन: अब आप ${cleanName} (UID: ${cleanUid}) की प्रोफ़ाइल में हैं!`);
        }

        function adminLoginFromInputs() {
            const nVal = document.getElementById('adminImpersonateNameInput')?.value || '';
            const uVal = document.getElementById('adminImpersonateUidInput')?.value || '';
            adminLoginAsPlayerProfile(nVal, uVal);
        }

        function adminCreateNewEvent() {
            const rawTitle = (document.getElementById('adminNewEventTitleInput')?.value || '').trim();
            const rawTag = (document.getElementById('adminNewEventTagInput')?.value || '').trim();
            if (!rawTitle) {
                showGameToast('❌ कृपया नया Event नाम डालें!');
                return;
            }
            activeShopEvent = {
                tag: (rawTag || 'SPECIAL ADMIN EVENT').toUpperCase(),
                title: `🎪 ${rawTitle.toUpperCase()}`
            };
            document.getElementById('adminNewEventTitleInput').value = '';
            document.getElementById('adminNewEventTagInput').value = '';
            renderEventShopList();
            showGameToast(`🚀 नया Event "${rawTitle}" Shop में लाइव हो गया!`);
        }

        function adminCreateNewBundle() {
            const rawName = (document.getElementById('adminNewBundleNameInput')?.value || '').trim();
            const rawCat = (document.getElementById('adminNewBundleCatInput')?.value || '').trim() || 'Special Bundle';
            const diaCost = Math.max(0, parseInt(document.getElementById('adminNewBundleDiamondInput')?.value || '0', 10) || 0);
            const gloveHex = document.getElementById('adminNewBundleGloveColor')?.value || '#f43f5e';
            const stripHex = document.getElementById('adminNewBundleStripColor')?.value || '#7c3aed';

            if (!rawName) {
                showGameToast('❌ कृपया नया Bundle नाम डालें!');
                return;
            }

            const newId = 'custom_bundle_' + Date.now();
            EVENT_SHOP_ITEMS.unshift({
                id: newId,
                name: `${rawName} Gloves & Strip`,
                cat: rawCat,
                goldCost: 0,
                diamondCost: diaCost,
                glove: gloveHex,
                shorts: stripHex,
                bundle: rawName
            });

            document.getElementById('adminNewBundleNameInput').value = '';
            document.getElementById('adminNewBundleCatInput').value = '';
            renderEventShopList();
            showGameToast(`📦 नया Bundle "${rawName}" Events Shop में जोड़ दिया गया!`);
        }

        function triggerPunch(fighterIdx, kind) {
            if (!isFighting) return;
            const f = fighters[fighterIdx];
            if (!f) return;
            f.guarding = false;
            f.punch = {
                kind,
                progress: 0,
                hitApplied: false
            };
        }

        function endMatch(winnerIdx, isKo) {
            isFighting = false;
            playSfx('bell');
            document.getElementById('matchHud').classList.add('hidden');
            document.getElementById('bottomControls').classList.add('hidden');

            const winner = fighters[winnerIdx];
            if (winnerIdx === 0 && selectedMode !== '2P_LOCAL') {
                careerStats.wins += 1;
                if (isKo) careerStats.kos += 1;
            }
            renderLeaderboardTable();

            document.getElementById('resultEmoji').textContent = isKo ? '💥' : '🏆';
            document.getElementById('resultTitle').textContent = isKo ? `${winner.name} KO WIN!` : `${winner.name} WINS!`;
            document.getElementById('resultDesc').textContent = isKo
                ? 'ज़ोरदार नॉकआउट पंच से मैच समाप्त!'
                : 'समय समाप्त होने पर बढ़त के साथ जीत!';
            document.getElementById('resultModal').classList.remove('hidden');
        }

        function updateHud() {
            if (fighters.length < 2) return;
            const p1 = fighters[0];
            const p2 = fighters[1];

            const hp1 = Math.max(0, Math.round(p1.hp));
            const hp2 = Math.max(0, Math.round(p2.hp));

            document.getElementById('hudP1Name').textContent = p1.name;
            document.getElementById('hudP2Name').textContent = p2.name;
            document.getElementById('hudP1HpText').textContent = `${hp1}%`;
            document.getElementById('hudP2HpText').textContent = `${hp2}%`;
            document.getElementById('hudP1HpBar').style.width = `${hp1}%`;
            document.getElementById('hudP2HpBar').style.width = `${hp2}%`;
            document.getElementById('hudP1SuperBar').style.width = `${Math.min(100, Math.round(p1.superMeter))}%`;
            document.getElementById('hudP2SuperBar').style.width = `${Math.min(100, Math.round(p2.superMeter))}%`;

            document.getElementById('hudRoundText').textContent = `R${roundNum}/${selectedMaxRounds}`;
            document.getElementById('hudTimerText').textContent = String(Math.max(0, Math.ceil(roundTimer)));

            const comboEl = document.getElementById('hudComboText');
            if (comboEl) {
                if (p1ComboCount >= 2) {
                    comboEl.textContent = `${p1ComboCount}x COMBO`;
                    comboEl.classList.remove('hidden');
                } else {
                    comboEl.classList.add('hidden');
                }
            }

            const superBtn = document.getElementById('superBtnP1');
            if (superBtn) {
                superBtn.style.opacity = p1.superMeter >= 100 ? '1' : '0.45';
            }
        }

        function updateFight(dt) {
            if (!isFighting || fighters.length < 2) return;

            const w = canvas.width;
            const ringLeft = w * 0.12;
            const ringRight = w * 0.88;

            if (p1ComboCount > 0) {
                p1ComboResetTimer -= dt;
                if (p1ComboResetTimer <= 0) {
                    p1ComboCount = 0;
                }
            }

            roundTimer -= dt;
            if (roundTimer <= 0) {
                if (roundNum < selectedMaxRounds) {
                    roundNum += 1;
                    roundTimer = 60;
                    fighters[0].hp = Math.min(100, fighters[0].hp + 20);
                    fighters[1].hp = Math.min(100, fighters[1].hp + 20);
                    playSfx('bell');
                    showBanner(`🔔 ROUND ${roundNum} START!`);
                } else {
                    const winIdx = fighters[0].hp >= fighters[1].hp ? 0 : 1;
                    endMatch(winIdx, false);
                    return;
                }
            }

            // Spawn Energy / Health Bottle Pickup in Ring
            if (!energyPickup) {
                energySpawnTimer -= dt;
                if (energySpawnTimer <= 0) {
                    energySpawnTimer = 9;
                    energyPickup = {
                        x: ringLeft + 90 + Math.random() * Math.max(60, (ringRight - ringLeft) - 180),
                        bobPhase: 0
                    };
                }
            } else {
                energyPickup.bobPhase += dt * 5;
            }

            const p1 = fighters[0];
            const p2 = fighters[1];

            // P1 Controls
            let p1Dir = 0;
            if (keysDown['KeyA'] || touchMoveLeft) p1Dir -= 1;
            if (keysDown['KeyD'] || touchMoveRight) p1Dir += 1;
            p1.guarding = Boolean(keysDown['KeyS'] || touchGuarding) && !p1.punch;

            if (!p1.punch && p1.hurtTimer <= 0) {
                const baseMoveSpd = selectedFightStyle === 'SPEED' ? 280 : 215;
                const spd = p1.guarding ? 120 : baseMoveSpd;
                p1.x += p1Dir * spd * dt;
            }

            // P2 Controls (2P Local or AI Bot)
            let p2Dir = 0;
            if (!p2.isBot) {
                if (keysDown['ArrowLeft']) p2Dir -= 1;
                if (keysDown['ArrowRight']) p2Dir += 1;
                p2.guarding = Boolean(keysDown['ArrowDown']) && !p2.punch;
                if (!p2.punch && p2.hurtTimer <= 0) {
                    p2.x += p2Dir * (p2.guarding ? 120 : 240) * dt;
                }
            } else {
                p2.aiTimer -= dt * (selectedMode === 'CPU_PRO' ? 1.35 : 0.95);
                const distToP1 = p1.x - p2.x;
                const absDist = Math.abs(distToP1);
                if (!p2.punch && p2.hurtTimer <= 0) {
                    if (absDist > 92) {
                        p2.x += Math.sign(distToP1) * (selectedMode === 'CPU_PRO' ? 195 : 145) * dt;
                    } else if (absDist < 62) {
                        p2.x -= Math.sign(distToP1) * 110 * dt;
                    }
                }
                if (p2.aiTimer <= 0) {
                    p2.aiTimer = selectedMode === 'CPU_PRO' ? 0.55 + Math.random() * 0.45 : 0.95 + Math.random() * 0.75;
                    if (absDist <= 105 && !p2.punch) {
                        if (p2.superMeter >= 100 && Math.random() < 0.55) {
                            triggerPunch(1, 'super');
                        } else if (Math.random() < 0.25) {
                            p2.guarding = true;
                        } else {
                            p2.guarding = false;
                            triggerPunch(1, Math.random() > 0.5 ? 'hook' : 'jab');
                        }
                    } else {
                        p2.guarding = false;
                    }
                }
            }

            // Clamp inside Ring & Keep Minimum Distance
            p1.x = Math.max(ringLeft + 36, Math.min(ringRight - 36, p1.x));
            p2.x = Math.max(ringLeft + 36, Math.min(ringRight - 36, p2.x));
            if (Math.abs(p2.x - p1.x) < 54) {
                const mid = (p1.x + p2.x) * 0.5;
                p1.x = mid - 27;
                p2.x = mid + 27;
            }

            // Face Opponent
            p1.facing = p2.x >= p1.x ? 1 : -1;
            p2.facing = p1.x >= p2.x ? 1 : -1;

            // Collect Energy Bottle
            if (energyPickup) {
                fighters.forEach(f => {
                    if (Math.abs(f.x - energyPickup.x) < 42) {
                        f.hp = Math.min(100, f.hp + 20);
                        f.superMeter = Math.min(100, f.superMeter + 35);
                        energyPickup = null;
                        playSfx('pickup');
                        showBanner(`⚡ ${f.name} +20 HP & +35 SUPER!`);
                    }
                });
            }

            // Update Punches & Collision Damage
            [p1, p2].forEach((attacker, idx) => {
                const defender = fighters[1 - idx];
                if (attacker.hurtTimer > 0) attacker.hurtTimer -= dt;

                if (attacker.punch) {
                    const pSpeed = attacker.punch.kind === 'jab' ? 5.8 : 4.2;
                    attacker.punch.progress += pSpeed * dt;

                    if (!attacker.punch.hitApplied && attacker.punch.progress >= 0.45 && attacker.punch.progress <= 0.78) {
                        attacker.punch.hitApplied = true;
                        const reach = attacker.punch.kind === 'super' ? 145 : (attacker.punch.kind === 'hook' ? 115 : 105);
                        const dist = Math.abs(defender.x - attacker.x);
                        const facingRightWay = (attacker.facing === 1 && defender.x >= attacker.x) || (attacker.facing === -1 && defender.x <= attacker.x);

                        if (dist <= reach && facingRightWay) {
                            const styleDmgBonus = (attacker.index === 0 && selectedFightStyle === 'POWER') ? 5 : 0;
                            let dmg = (attacker.punch.kind === 'jab' ? 8 : (attacker.punch.kind === 'hook' ? 14 : 28)) + styleDmgBonus;
                            if (defender.guarding && attacker.punch.kind !== 'super') {
                                dmg = Math.max(2, Math.round(dmg * 0.25));
                                spawnSparks(defender.x, canvas.height * 0.65 - 75, ['#4ade80', '#38bdf8']);
                            } else {
                                defender.hurtTimer = 0.2;
                                defender.x += attacker.facing * (attacker.punch.kind === 'super' ? 38 : 16);
                                attacker.superMeter = Math.min(100, attacker.superMeter + 18);
                                if (attacker.index === 0) {
                                    p1ComboCount += 1;
                                    p1ComboResetTimer = 2.4;
                                }
                                spawnSparks(defender.x, canvas.height * 0.65 - 75, ['#facc15', '#f43f5e', '#38bdf8']);
                                if (attacker.punch.kind === 'super') playSfx('super');
                            }

                            defender.hp = Math.max(0, defender.hp - dmg);
                            if (defender.hp <= 0) {
                                endMatch(idx, true);
                                return;
                            }
                        }
                    }

                    if (attacker.punch.progress >= 1) {
                        attacker.punch = null;
                    }
                }
            });

            // Update Sparks
            for (let i = sparks.length - 1; i >= 0; i--) {
                const s = sparks[i];
                s.life -= dt;
                s.vy += 420 * dt;
                s.x += s.vx * dt;
                s.y += s.vy * dt;
                if (s.life <= 0) sparks.splice(i, 1);
            }

            updateHud();
        }

        function drawFighter(f, floorY) {
            const baseY = floorY + (f.hurtTimer > 0 ? 4 : 0);
            ctx.save();
            ctx.translate(f.x, baseY);
            ctx.scale(f.facing, 1);

            // Shadow
            ctx.fillStyle = 'rgba(0, 0, 0, 0.35)';
            ctx.beginPath();
            ctx.ellipse(0, 4, 34, 8, 0, 0, Math.PI * 2);
            ctx.fill();

            // Legs & Boxing Shorts
            ctx.fillStyle = f.skinColor;
            ctx.fillRect(-16, -34, 11, 34);
            ctx.fillRect(5, -34, 11, 34);

            ctx.fillStyle = f.shortsColor;
            ctx.beginPath();
            ctx.roundRect(-21, -54, 42, 24, 6);
            ctx.fill();

            // Torso
            ctx.fillStyle = f.hurtTimer > 0 ? '#ffffff' : f.skinColor;
            ctx.beginPath();
            ctx.roundRect(-20, -92, 40, 42, 10);
            ctx.fill();

            // Head
            ctx.fillStyle = f.hurtTimer > 0 ? '#fca5a5' : f.skinColor;
            ctx.beginPath();
            ctx.arc(2, -108, 16, 0, Math.PI * 2);
            ctx.fill();

            // Gloves (Idle / Guard / Punch Extension)
            let frontGloveX = 20;
            let frontGloveY = -78;
            if (f.guarding) {
                frontGloveX = 18;
                frontGloveY = -102;
            } else if (f.punch) {
                const ext = Math.sin(Math.min(Math.PI, f.punch.progress * Math.PI)) * (f.punch.kind === 'super' ? 68 : 48);
                frontGloveX = 20 + ext;
                frontGloveY = f.punch.kind === 'hook' ? -96 : -82;
            }

            ctx.fillStyle = f.gloveColor;
            ctx.beginPath();
            ctx.arc(-8, -74, 11, 0, Math.PI * 2);
            ctx.fill();

            ctx.beginPath();
            ctx.arc(frontGloveX, frontGloveY, f.punch?.kind === 'super' ? 16 : 12.5, 0, Math.PI * 2);
            ctx.fill();

            // Guard Shield Ring
            if (f.guarding) {
                ctx.strokeStyle = '#4ade80';
                ctx.lineWidth = 3;
                ctx.beginPath();
                ctx.arc(24, -84, 24, -0.8, 0.8);
                ctx.stroke();
            }

            ctx.restore();
        }

        function renderFrame(dt) {
            const w = canvas.width;
            const h = canvas.height;
            const floorY = h * 0.72;

            // Stadium Crowd Backdrop (Vibrant Colorful Retro Arena)
            const bgGrad = ctx.createLinearGradient(0, 0, 0, h);
            if (selectedArena === 'CAGE') {
                bgGrad.addColorStop(0, '#2e0224');
                bgGrad.addColorStop(0.55, '#9d174d');
                bgGrad.addColorStop(1, '#f97316');
            } else if (selectedArena === 'GOLD') {
                bgGrad.addColorStop(0, '#1e1b4b');
                bgGrad.addColorStop(0.55, '#b45309');
                bgGrad.addColorStop(1, '#facc15');
            } else if (selectedArena === 'ROYAL_DOME') {
                bgGrad.addColorStop(0, '#082f49');
                bgGrad.addColorStop(0.55, '#0284c7');
                bgGrad.addColorStop(1, '#38bdf8');
            } else if (selectedArena === 'SUNSET_COLOSSEUM') {
                bgGrad.addColorStop(0, '#4c0519');
                bgGrad.addColorStop(0.55, '#e11d48');
                bgGrad.addColorStop(1, '#f59e0b');
            } else {
                bgGrad.addColorStop(0, '#0f172a');
                bgGrad.addColorStop(0.55, '#4f46e5');
                bgGrad.addColorStop(1, '#ec4899');
            }
            ctx.fillStyle = bgGrad;
            ctx.fillRect(0, 0, w, h);

            // Overhead Colorful Spotlight Cones
            const spotlightColors = ['rgba(56, 189, 248, 0.16)', 'rgba(250, 204, 21, 0.15)', 'rgba(244, 63, 94, 0.16)'];
            [-0.25, 0, 0.25].forEach((offsetX, idx) => {
                ctx.fillStyle = spotlightColors[idx % spotlightColors.length];
                ctx.beginPath();
                ctx.moveTo(w * (0.5 + offsetX) - 24, 0);
                ctx.lineTo(w * (0.5 + offsetX) + 24, 0);
                ctx.lineTo(w * (0.5 + offsetX * 1.4) + 130, floorY + 20);
                ctx.lineTo(w * (0.5 + offsetX * 1.4) - 130, floorY + 20);
                ctx.closePath();
                ctx.fill();
            });

            // Animated Colorful Crowd Cheer Dots
            crowdWave += dt * 4.5;
            const crowdColors = ['#facc15', '#38bdf8', '#f472b6', '#4ade80', '#fb923c', '#c084fc'];
            const cols = Math.floor(w / 24);
            for (let i = 0; i < cols; i++) {
                const cx = i * 24 + 14;
                const cy = h * 0.36 + Math.sin(crowdWave + i * 0.7) * 7;
                ctx.fillStyle = crowdColors[i % crowdColors.length];
                ctx.beginPath();
                ctx.arc(cx, cy, 5.5, 0, Math.PI * 2);
                ctx.fill();
            }

            // Boxing Ring Canvas Floor & Vibrant Ropes
            const ringLeft = w * 0.08;
            const ringRight = w * 0.92;
            const matColorMap = {
                CAGE: '#db2777',
                GOLD: '#d97706',
                ROYAL_DOME: '#0369a1',
                SUNSET_COLOSSEUM: '#ea580c',
                NEON: '#2563eb'
            };
            ctx.fillStyle = matColorMap[selectedArena] || '#2563eb';
            ctx.fillRect(ringLeft, floorY, ringRight - ringLeft, 30);
            ctx.fillStyle = '#0f172a';
            ctx.fillRect(ringLeft, floorY + 30, ringRight - ringLeft, h - floorY);

            // Colorful Ring Ropes
            const ropePalette = ['#ef4444', '#facc15', '#22d3ee'];
            [floorY - 95, floorY - 62, floorY - 30].forEach((ry, rIdx) => {
                ctx.strokeStyle = ropePalette[rIdx % ropePalette.length];
                ctx.lineWidth = 4;
                ctx.beginPath();
                ctx.moveTo(ringLeft, ry);
                ctx.lineTo(ringRight, ry);
                ctx.stroke();
            });

            // Corner Ring Posts
            ctx.fillStyle = '#38bdf8';
            ctx.fillRect(ringLeft - 6, floorY - 120, 12, 150);
            ctx.fillStyle = '#fb7185';
            ctx.fillRect(ringRight - 6, floorY - 120, 12, 150);

            // Energy Bottle Pickup
            if (energyPickup) {
                const bobY = floorY - 22 + Math.sin(energyPickup.bobPhase) * 6;
                ctx.fillStyle = '#22c55e';
                ctx.beginPath();
                ctx.arc(energyPickup.x, bobY, 13, 0, Math.PI * 2);
                ctx.fill();
                ctx.fillStyle = '#ffffff';
                ctx.font = 'bold 12px Inter, sans-serif';
                ctx.textAlign = 'center';
                ctx.fillText('⚡', energyPickup.x, bobY + 4);
            }

            // Draw Fighters
            fighters.forEach(f => drawFighter(f, floorY));

            // Draw Impact Sparks
            sparks.forEach(s => {
                ctx.fillStyle = s.color;
                ctx.beginPath();
                ctx.arc(s.x, s.y, 4, 0, Math.PI * 2);
                ctx.fill();
            });
        }

        function gameLoop(ts) {
            animFrameId = requestAnimationFrame(gameLoop);
            const dt = Math.min(0.05, (ts - lastTs) / 1000 || 0.016);
            lastTs = ts;

            if (isFighting) {
                updateFight(dt);
            }
            renderFrame(dt);
        }

        function bindControls() {
            window.addEventListener('keydown', (e) => {
                keysDown[e.code] = true;
                if (e.code === 'KeyJ') triggerPunch(0, 'jab');
                if (e.code === 'KeyK') triggerPunch(0, 'hook');
                if (e.code === 'KeyL') triggerPunch(0, 'super');
                if (e.code === 'Numpad1' || e.code === 'KeyM') triggerPunch(1, 'jab');
                if (e.code === 'Numpad2' || e.code === 'Comma') triggerPunch(1, 'hook');
            });

            window.addEventListener('keyup', (e) => {
                keysDown[e.code] = false;
            });

            const bindHoldBtn = (id, setter) => {
                const el = document.getElementById(id);
                if (!el) return;
                el.addEventListener('mousedown', () => setter(true));
                el.addEventListener('mouseup', () => setter(false));
                el.addEventListener('mouseleave', () => setter(false));
                el.addEventListener('touchstart', (e) => { e.preventDefault(); setter(true); });
                el.addEventListener('touchend', (e) => { e.preventDefault(); setter(false); });
                el.addEventListener('touchcancel', () => setter(false));
            };

            bindHoldBtn('moveLeftBtn', v => { touchMoveLeft = v; });
            bindHoldBtn('moveRightBtn', v => { touchMoveRight = v; });
            bindHoldBtn('guardBtn', v => { touchGuarding = v; });

            window.addEventListener('resize', resizeCanvas);
        }

        window.onload = function () {
            resizeCanvas();
            bindControls();
            refreshLobbyAccountUI();
            drawLobbyPreview();
            gameLoop(0);
        };
    </script>
</body>
</html>
