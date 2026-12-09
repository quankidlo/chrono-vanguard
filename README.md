<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>CHRONO VANGUARD: Thiên Thạch Nguyên Thủy</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Chakra+Petch:wght@400;600;700&family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-user-select: none;
        }
        body {
            margin: 0;
            padding: 0;
            background-color: #050814;
            color: #e2e8f0;
            font-family: 'Inter', sans-serif;
            overflow: hidden;
            touch-action: none;
        }
        .font-cyber {
            font-family: 'Chakra Petch', sans-serif;
        }
        .panel-glass {
            background: rgba(10, 16, 32, 0.86);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(99, 102, 241, 0.35);
            box-shadow: 0 0 24px rgba(14, 165, 233, 0.14);
        }
        .btn-action {
            transition: transform 0.15s ease, filter 0.15s ease;
        }
        .btn-action:hover:not(:disabled) {
            transform: translateY(-2px);
            filter: brightness(1.12);
        }
        .btn-action:active:not(:disabled) {
            transform: translateY(1px);
        }
        canvas {
            display: block;
            width: 100vw;
            height: 100vh;
        }
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: rgba(15, 23, 42, 0.6);
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(99, 102, 241, 0.5);
            border-radius: 3px;
        }
    </style>
</head>
<body class="bg-slate-950 text-slate-100">

    <canvas id="gameCanvas"></canvas>

    <!-- SẢNH CHÍNH -->
    <div id="lobbyScreen" class="fixed inset-0 z-30 flex flex-col justify-between p-3 md:p-5 bg-gradient-to-b from-slate-950/90 via-indigo-950/75 to-slate-950/95 overflow-y-auto">
        
        <!-- Header: Tên game mới, tài nguyên, nhập code & mở gacha -->
        <div class="flex flex-wrap items-center justify-between gap-2.5 max-w-7xl w-full mx-auto">
            <div class="flex items-center gap-3">
                <div class="w-11 h-11 rounded-xl bg-gradient-to-tr from-amber-500 via-rose-500 to-indigo-600 flex items-center justify-center shadow-lg shadow-rose-500/25 font-cyber font-bold text-lg text-white">
                    CV
                </div>
                <div>
                    <h1 class="font-cyber text-lg md:text-2xl font-bold tracking-wider text-transparent bg-clip-text bg-gradient-to-r from-amber-300 via-rose-400 to-indigo-300">
                        CHRONO VANGUARD
                    </h1>
                    <p class="text-[11px] text-slate-400 tracking-wider uppercase">Thiên Thạch Nguyên Thủy • Sinh Tồn & PvP</p>
                </div>
            </div>

            <div class="flex items-center gap-2 flex-wrap">
                <div class="flex items-center gap-1.5 bg-slate-900/95 px-3 py-1.5 rounded-xl border border-amber-500/35">
                    <span>🪙</span>
                    <div>
                        <div class="text-[9px] text-slate-400 leading-none">VÀNG</div>
                        <div id="goldDisplay" class="font-cyber font-bold text-amber-300 text-xs md:text-sm">0</div>
                    </div>
                </div>

                <div class="flex items-center gap-1.5 bg-slate-900/95 px-3 py-1.5 rounded-xl border border-cyan-500/35">
                    <span>💠</span>
                    <div>
                        <div class="text-[9px] text-slate-400 leading-none">ĐÁ QUÝ</div>
                        <div id="gemDisplay" class="font-cyber font-bold text-cyan-300 text-xs md:text-sm">0</div>
                    </div>
                </div>

                <button onclick="openGachaModal()" class="btn-action px-3 py-2 rounded-xl bg-gradient-to-r from-fuchsia-600 to-rose-600 font-cyber font-bold text-xs text-white shadow-lg shadow-fuchsia-600/25">
                    🎰 KHU GACHA
                </button>

                <button onclick="openCodeModal()" class="btn-action px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 border border-amber-400/40 font-cyber font-bold text-xs text-amber-300">
                    🎁 NHẬP CODE
                </button>

                <button id="toggleSoundBtn" onclick="toggleSound()" class="p-2 rounded-xl bg-slate-800/90 hover:bg-slate-700 border border-slate-700 text-sm" title="Âm thanh">
                    🔊
                </button>
            </div>
        </div>

        <!-- Khu vực giữa: Chọn Chiến Binh & Skin (trái) + 5 Ô Trang Bị & Nhẫn Nguyên Tố (phải) -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-3.5 max-w-7xl w-full mx-auto my-3">
            
            <!-- Cột trái (7 cột) -->
            <div class="lg:col-span-7 panel-glass rounded-2xl p-3.5 md:p-4 flex flex-col justify-between">
                <div>
                    <div class="flex items-center justify-between mb-2.5">
                        <h2 class="font-cyber text-sm md:text-base font-bold text-cyan-300">
                            ⚔️ CHIẾN BINH & TRANG PHỤC (SKIN)
                        </h2>
                        <span id="powerScoreBadge" class="text-xs font-cyber bg-slate-900 text-amber-300 px-3 py-1 rounded-full border border-amber-500/35">
                            Lực Chiến: 0
                        </span>
                    </div>

                    <!-- 3 nhân vật -->
                    <div class="grid grid-cols-3 gap-2 mb-3" id="heroCardsContainer"></div>

                    <!-- Bộ chọn Skin cho nhân vật đang chọn -->
                    <div class="bg-slate-950/75 rounded-xl p-2.5 border border-slate-800 mb-3">
                        <div class="text-[11px] font-cyber text-slate-300 mb-2">🎨 CHỌN SKIN NHÂN VẬT</div>
                        <div id="skinSelectorContainer" class="grid grid-cols-3 gap-2"></div>
                    </div>

                    <!-- 3 kỹ năng Q / E / R -->
                    <div id="heroSkillPreview" class="bg-slate-950/75 rounded-xl p-2.5 border border-slate-800"></div>
                </div>

                <div class="mt-2.5 pt-2 border-t border-slate-800/80 flex flex-wrap items-center justify-between gap-2 text-[11px] text-slate-400">
                    <span>🎮 Di chuyển: <b class="text-slate-200">WASD / Mũi tên</b></span>
                    <span>🖱️ Đánh: <b class="text-slate-200">Chuột trái</b></span>
                    <span>⚡ Kỹ năng: <b class="text-cyan-300">Q / E / R</b></span>
                </div>
            </div>

            <!-- Cột phải (5 cột): Tối đa 5 vật phẩm (Mũ, Dây, Thắt Lưng, Quần Áo, Nhẫn) -->
            <div class="lg:col-span-5 panel-glass rounded-2xl p-3.5 md:p-4 flex flex-col justify-between">
                <div>
                    <div class="flex items-center justify-between mb-2.5">
                        <h2 class="font-cyber text-sm md:text-base font-bold text-amber-300">
                            🛡️ TRANG BỊ (5 Ô TỐI ĐA)
                        </h2>
                        <span class="text-[11px] text-slate-400">Mũ • Dây • Thắt Lưng • Áo • Nhẫn</span>
                    </div>

                    <div class="space-y-2" id="equipmentContainer"></div>
                </div>

                <div id="totalStatsSummary" class="mt-2.5 pt-2 border-t border-slate-800/80 grid grid-cols-4 gap-1.5 text-center text-xs"></div>
            </div>
        </div>

        <!-- Khu vực dưới: 3 chế độ chơi -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-3 max-w-7xl w-full mx-auto">
            <button onclick="startMode('story')" class="btn-action text-left bg-gradient-to-br from-cyan-950/90 to-slate-900 p-3.5 rounded-2xl border border-cyan-500/40 group">
                <div class="flex items-center justify-between mb-1">
                    <span class="text-[11px] font-cyber uppercase text-cyan-400">Chế Độ 1 • 10 Wave</span>
                    <span id="storyProgressTag" class="text-[11px] bg-cyan-500/20 text-cyan-200 px-2 py-0.5 rounded-full">Kỷ lục: 0/10</span>
                </div>
                <div class="font-cyber text-base md:text-lg font-bold text-white group-hover:text-cyan-300">
                    📖 CỐT TRUYỆN THIÊN THẠCH
                </div>
                <p class="text-xs text-slate-400 mt-0.5">
                    Gặp NPC chỉ huy, hạ Boss phụ & Chúa Tể Malakor qua 10 đợt tấn công.
                </p>
            </button>

            <button onclick="startMode('endless')" class="btn-action text-left bg-gradient-to-br from-purple-950/90 to-slate-900 p-3.5 rounded-2xl border border-purple-500/40 group">
                <div class="flex items-center justify-between mb-1">
                    <span class="text-[11px] font-cyber uppercase text-purple-400">Chế Độ 2 • Vô Tận</span>
                    <span id="endlessRecordTag" class="text-[11px] bg-purple-500/20 text-purple-200 px-2 py-0.5 rounded-full">Kỷ lục: Wave 0</span>
                </div>
                <div class="font-cyber text-base md:text-lg font-bold text-white group-hover:text-purple-300">
                    ♾️ ĐẤU TRƯỜNG VÔ TẬN
                </div>
                <p class="text-xs text-slate-400 mt-0.5">
                    Quái và Boss mạnh dần không giới hạn, săn Vàng & Đá Quý.
                </p>
            </button>

            <button onclick="openPvpModal()" class="btn-action text-left bg-gradient-to-br from-rose-950/90 to-slate-900 p-3.5 rounded-2xl border border-rose-500/40 group">
                <div class="flex items-center justify-between mb-1">
                    <span class="text-[11px] font-cyber uppercase text-rose-400">Chế Độ 3 • 1v1</span>
                    <span class="text-[11px] bg-emerald-500/20 text-emerald-300 px-2 py-0.5 rounded-full">PvP / Bot AI</span>
                </div>
                <div class="font-cyber text-base md:text-lg font-bold text-white group-hover:text-rose-300">
                    ⚔️ ĐẤU TRƯỜNG PVP
                </div>
                <p class="text-xs text-slate-400 mt-0.5">
                    Tạo mã phòng đấu trực tuyến hoặc so tài cùng Bot AI.
                </p>
            </button>
        </div>
    </div>

    <!-- MODAL NHẬP 3 MÃ CODE MAX LEVEL -->
    <div id="codeModal" class="hidden fixed inset-0 z-40 flex items-center justify-center p-4 bg-slate-950/85 backdrop-blur-md">
        <div class="bg-slate-900 border border-amber-500/40 rounded-2xl max-w-md w-full p-5 shadow-2xl">
            <div class="flex items-center justify-between mb-3">
                <h3 class="font-cyber text-lg font-bold text-amber-300">🎁 NHẬP MÃ CODE MAX LEVEL</h3>
                <button onclick="closeCodeModal()" class="text-slate-400 hover:text-white text-xl leading-none">&times;</button>
            </div>
            <p class="text-xs text-slate-400 mb-3">
                Nhập code để mở tối đa cấp trang bị (Lv.20) kèm Vàng và Đá Quý. Có 3 mã có thể dùng:
            </p>
            <div class="flex flex-wrap gap-1.5 mb-3 text-[11px] font-cyber">
                <span class="px-2 py-1 rounded bg-slate-950 border border-slate-700 text-amber-300">VANGUARDMAX</span>
                <span class="px-2 py-1 rounded bg-slate-950 border border-slate-700 text-cyan-300">AETHERGOD99</span>
                <span class="px-2 py-1 rounded bg-slate-950 border border-slate-700 text-rose-300">CHRONO2026</span>
            </div>
            <div class="flex gap-2">
                <input id="giftCodeInput" type="text" placeholder="Nhập mã code..." class="flex-1 bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 font-cyber uppercase text-sm text-white focus:outline-none focus:border-amber-400">
                <button onclick="redeemGiftCode()" class="btn-action px-4 py-2 rounded-xl bg-gradient-to-r from-amber-500 to-orange-600 font-cyber font-bold text-xs text-slate-950">
                    XÁC NHẬN
                </button>
            </div>
        </div>
    </div>

    <!-- MODAL KHU GACHA VẬT PHẨM & NHẪN NGUYÊN TỐ -->
    <div id="gachaModal" class="hidden fixed inset-0 z-40 flex items-center justify-center p-4 bg-slate-950/85 backdrop-blur-md overflow-y-auto">
        <div class="bg-slate-900 border border-fuchsia-500/40 rounded-2xl max-w-2xl w-full p-5 shadow-2xl my-auto">
            <div class="flex items-center justify-between mb-3">
                <div>
                    <h3 class="font-cyber text-xl font-bold text-transparent bg-clip-text bg-gradient-to-r from-fuchsia-400 via-amber-300 to-rose-400">
                        🎰 KHU GACHA VẬT PHẨM
                    </h3>
                    <p class="text-xs text-slate-400">Dùng Đá Quý quay vật phẩm cho 5 ô trang bị & Nhẫn (Đóng Băng / Lửa / Đất / Điện)</p>
                </div>
                <div class="flex items-center gap-3">
                    <span class="text-xs font-cyber bg-slate-950 px-3 py-1.5 rounded-xl border border-cyan-500/40 text-cyan-300">
                        💠 <b id="gachaGemCount">0</b>
                    </span>
                    <button onclick="closeGachaModal()" class="text-slate-400 hover:text-white text-2xl leading-none">&times;</button>
                </div>
            </div>

            <!-- Tỉ lệ khung màu -->
            <div class="grid grid-cols-5 gap-1.5 text-center text-[10px] font-cyber mb-4">
                <div class="py-1 rounded bg-slate-800 border border-slate-500 text-slate-300">COMMON 45%</div>
                <div class="py-1 rounded bg-sky-950/80 border border-sky-400 text-sky-300">RARE 28%</div>
                <div class="py-1 rounded bg-purple-950/80 border border-purple-400 text-purple-300">EPIC 16%</div>
                <div class="py-1 rounded bg-amber-950/80 border border-amber-400 text-amber-300">LEGEND 8%</div>
                <div class="py-1 rounded bg-red-950/90 border border-red-500 text-red-400">MYTHIC 3%</div>
            </div>

            <!-- Kết quả quay gần nhất -->
            <div id="gachaResultBox" class="bg-slate-950/90 border border-slate-800 rounded-xl p-3.5 min-h-[110px] flex flex-wrap items-center justify-center gap-2.5 mb-4">
                <span class="text-xs text-slate-500">Chưa có lượt quay nào trong phiên này. Nhấn Quay 1 Lần hoặc Quay x5!</span>
            </div>

            <!-- Nút quay -->
            <div class="grid grid-cols-2 gap-3">
                <button onclick="pullGacha(1)" class="btn-action py-3 rounded-xl bg-gradient-to-r from-indigo-600 to-cyan-600 font-cyber font-bold text-sm text-white">
                    QUAY 1 LẦN (10 💠)
                </button>
                <button onclick="pullGacha(5)" class="btn-action py-3 rounded-xl bg-gradient-to-r from-fuchsia-600 via-rose-600 to-amber-500 font-cyber font-bold text-sm text-white">
                    QUAY X5 (45 💠)
                </button>
            </div>
        </div>
    </div>

    <!-- MODAL PVP -->
    <div id="pvpModal" class="hidden fixed inset-0 z-40 flex items-center justify-center p-4 bg-slate-950/85 backdrop-blur-md">
        <div class="bg-slate-900 border border-rose-500/40 rounded-2xl max-w-md w-full p-5 shadow-2xl">
            <div class="flex items-center justify-between mb-4">
                <h3 class="font-cyber text-lg font-bold text-rose-400">⚔️ ĐẤU TRƯỜNG PVP 1V1</h3>
                <button onclick="closePvpModal()" class="text-slate-400 hover:text-white text-xl leading-none">&times;</button>
            </div>

            <div id="pvpMenuContent" class="space-y-3.5">
                <div class="bg-slate-950/80 p-3.5 rounded-xl border border-slate-800">
                    <div class="text-sm font-semibold text-white mb-1">1. Tạo Phòng Online</div>
                    <p class="text-xs text-slate-400 mb-2.5">Tạo mã phòng 4 ký tự để mời bạn đấu trực tuyến.</p>
                    <button onclick="createPvpRoom()" class="btn-action w-full py-2 rounded-xl bg-gradient-to-r from-rose-600 to-orange-600 font-cyber font-bold text-xs text-white">
                        TẠO PHÒNG ONLINE
                    </button>
                </div>

                <div class="bg-slate-950/80 p-3.5 rounded-xl border border-slate-800">
                    <div class="text-sm font-semibold text-white mb-1">2. Nhập Mã Phòng</div>
                    <div class="flex gap-2 mt-2">
                        <input id="roomCodeInput" type="text" maxlength="6" placeholder="VD: X9K2" class="flex-1 bg-slate-900 border border-slate-700 rounded-xl px-3 py-2 font-cyber uppercase text-center tracking-widest text-white focus:outline-none focus:border-rose-400">
                        <button onclick="joinPvpRoom()" class="btn-action px-4 py-2 rounded-xl bg-cyan-600 hover:bg-cyan-500 font-cyber font-bold text-xs text-white">
                            VÀO PHÒNG
                        </button>
                    </div>
                </div>

                <button onclick="startPvpBot()" class="btn-action w-full py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600 font-cyber font-semibold text-xs text-cyan-300">
                    🤖 ĐẤU TẬP VỚI BOT AI
                </button>
            </div>

            <div id="pvpWaitingContent" class="hidden text-center py-4 space-y-3">
                <div class="text-xs text-slate-400 uppercase">Mã Phòng</div>
                <div id="displayRoomCode" class="font-cyber text-4xl font-bold tracking-widest text-amber-400 bg-slate-950 py-3 rounded-xl border border-amber-500/30 select-all">
                    ----
                </div>
                <p id="pvpStatusText" class="text-xs text-cyan-300 animate-pulse">Đang chờ đối thủ vào phòng...</p>
                <div class="flex gap-2 justify-center pt-1">
                    <button onclick="copyRoomCode()" class="px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs font-semibold text-white">
                        📋 Sao Chép
                    </button>
                    <button onclick="cancelPvpRoom()" class="px-4 py-2 rounded-xl bg-rose-950 hover:bg-rose-900 text-xs font-semibold text-rose-300 border border-rose-500/30">
                        Hủy Phòng
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- HUD TRONG TRẬN -->
    <div id="gameHud" class="hidden fixed inset-0 pointer-events-none z-20 flex flex-col justify-between p-3 md:p-4">
        <div class="flex items-start justify-between gap-2 max-w-7xl w-full mx-auto">
            <div class="bg-slate-950/85 backdrop-blur-md p-2.5 rounded-2xl border border-cyan-500/30 w-56 md:w-72 pointer-events-auto">
                <div class="flex items-center justify-between mb-1">
                    <span id="hudHeroName" class="font-cyber font-bold text-xs md:text-sm text-cyan-300">KAEL</span>
                    <span id="hudHpText" class="font-cyber text-xs text-slate-300">0 / 0</span>
                </div>
                <div class="w-full h-3 bg-slate-900 rounded-full overflow-hidden border border-slate-800 mb-1">
                    <div id="hudHpBar" class="h-full bg-gradient-to-r from-emerald-500 to-cyan-400 transition-all duration-150" style="width: 100%"></div>
                </div>
                <div id="hudRingBadge" class="text-[10px] font-cyber text-amber-300 truncate">Nhẫn: Chưa đeo</div>
            </div>

            <div class="bg-slate-950/85 backdrop-blur-md px-4 py-2 rounded-2xl border border-slate-700/80 text-center">
                <div id="hudModeTitle" class="text-[10px] font-cyber uppercase tracking-wider text-amber-400">CỐT TRUYỆN</div>
                <div id="hudWaveInfo" class="font-cyber text-base md:text-lg font-bold text-white">WAVE 1 / 10</div>
                <div id="hudEnemyCount" class="text-[11px] text-slate-400">Địch còn lại: 0</div>
            </div>

            <div class="flex items-center gap-2 pointer-events-auto">
                <div class="hidden sm:flex items-center gap-2 bg-slate-950/85 px-3 py-2 rounded-xl border border-slate-800 text-xs">
                    <span class="text-amber-400">🪙 <b id="hudSessionGold">0</b></span>
                    <span class="text-cyan-400">💠 <b id="hudSessionGems">0</b></span>
                </div>
                <button onclick="quitMatch()" class="px-3 py-2 rounded-xl bg-slate-900/90 hover:bg-rose-950 text-slate-300 hover:text-rose-300 border border-slate-700 text-xs font-cyber font-bold">
                    THOÁT
                </button>
            </div>
        </div>

        <!-- Thanh máu Boss phụ / Boss chính / Đối thủ PvP -->
        <div id="bossHudContainer" class="hidden max-w-xl w-full mx-auto -mt-2 bg-slate-950/90 px-4 py-2 rounded-2xl border border-rose-500/50 shadow-lg">
            <div class="flex justify-between items-center text-xs mb-1">
                <span id="bossNameText" class="font-cyber font-bold text-rose-400 uppercase">BOSS</span>
                <span id="bossHpText" class="font-cyber text-slate-300">0 / 0</span>
            </div>
            <div class="w-full h-3 bg-slate-900 rounded-full overflow-hidden border border-rose-950">
                <div id="bossHpBar" class="h-full bg-gradient-to-r from-rose-600 via-red-500 to-amber-500 transition-all duration-150" style="width: 100%"></div>
            </div>
        </div>

        <!-- Hộp thoại NPC / Cốt truyện -->
        <div id="storyDialogueBox" class="hidden max-w-2xl w-full mx-auto bg-slate-950/95 border border-cyan-500/50 rounded-2xl p-4 shadow-2xl pointer-events-auto">
            <div class="flex items-start gap-3">
                <div id="dialogueAvatar" class="w-12 h-12 rounded-xl bg-slate-900 border border-cyan-400/50 flex items-center justify-center text-2xl shrink-0">
                    🛡️
                </div>
                <div class="flex-1">
                    <div class="flex items-center justify-between">
                        <span id="dialogueSpeaker" class="font-cyber font-bold text-sm text-cyan-300">NPC CHỈ HUY</span>
                        <span class="text-[10px] text-slate-500 uppercase">Liên lạc chiến trường</span>
                    </div>
                    <p id="dialogueText" class="text-xs md:text-sm text-slate-200 mt-1 leading-relaxed"></p>
                    <div class="mt-2.5 flex justify-end">
                        <button onclick="closeDialogue()" class="px-4 py-1.5 rounded-lg bg-cyan-600 hover:bg-cyan-500 font-cyber font-bold text-xs text-white">
                            TIẾP TỤC ▶
                        </button>
                    </div>
                </div>
            </div>
        </div>

        <!-- Nút kỹ năng -->
        <div class="flex items-end justify-between max-w-7xl w-full mx-auto">
            <div id="mobileJoystickZone" class="md:hidden w-28 h-28 rounded-full bg-slate-900/50 border border-slate-700/60 relative pointer-events-auto flex items-center justify-center">
                <div id="mobileJoystickKnob" class="w-10 h-10 rounded-full bg-cyan-400/50 border border-cyan-300"></div>
            </div>
            <div class="hidden md:block text-xs text-slate-400 bg-slate-950/75 px-3 py-1.5 rounded-xl border border-slate-800">
                Di chuyển: <b class="text-white">WASD</b> • Ngắm & Đánh: <b class="text-white">Chuột</b>
            </div>

            <div class="flex items-center gap-2.5 pointer-events-auto">
                <button onpointerdown="triggerBasicAttack()" class="w-14 h-14 md:w-16 md:h-16 rounded-2xl bg-slate-900/90 border border-slate-600 flex flex-col items-center justify-center active:scale-95">
                    <span class="text-xl">⚔️</span>
                    <span class="text-[10px] font-cyber text-slate-300 mt-0.5">CHUỘT</span>
                </button>
                <button onpointerdown="useSkill(0)" class="relative w-14 h-14 md:w-16 md:h-16 rounded-2xl bg-slate-900/90 border border-cyan-500/50 flex flex-col items-center justify-center overflow-hidden active:scale-95">
                    <div id="cdOverlay0" class="absolute inset-0 bg-slate-950/85 flex items-center justify-center font-cyber font-bold text-sm text-cyan-300 hidden">3.0</div>
                    <span class="text-xl" id="iconSkill0">⚡</span>
                    <span class="text-[10px] font-cyber font-bold text-cyan-300 mt-0.5">[Q]</span>
                </button>
                <button onpointerdown="useSkill(1)" class="relative w-14 h-14 md:w-16 md:h-16 rounded-2xl bg-slate-900/90 border border-indigo-500/50 flex flex-col items-center justify-center overflow-hidden active:scale-95">
                    <div id="cdOverlay1" class="absolute inset-0 bg-slate-950/85 flex items-center justify-center font-cyber font-bold text-sm text-indigo-300 hidden">5.0</div>
                    <span class="text-xl" id="iconSkill1">🌀</span>
                    <span class="text-[10px] font-cyber font-bold text-indigo-300 mt-0.5">[E]</span>
                </button>
                <button onpointerdown="useSkill(2)" class="relative w-16 h-16 md:w-18 md:h-18 rounded-2xl bg-gradient-to-b from-amber-950/90 to-slate-900 border-2 border-amber-400/70 flex flex-col items-center justify-center overflow-hidden active:scale-95">
                    <div id="cdOverlay2" class="absolute inset-0 bg-slate-950/85 flex items-center justify-center font-cyber font-bold text-sm text-amber-300 hidden">10.0</div>
                    <span class="text-2xl" id="iconSkill2">🔥</span>
                    <span class="text-[10px] font-cyber font-bold text-amber-300 mt-0.5">[R]</span>
                </button>
            </div>
        </div>
    </div>

    <!-- MODAL KẾT QUẢ -->
    <div id="resultModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-950/90 backdrop-blur-md">
        <div class="bg-slate-900 border border-cyan-500/40 rounded-2xl max-w-md w-full p-6 text-center shadow-2xl">
            <div id="resultBadge" class="inline-block px-3 py-1 rounded-full text-xs font-cyber font-bold uppercase mb-2 bg-emerald-500/20 text-emerald-300">
                HOÀN THÀNH
            </div>
            <h2 id="resultTitle" class="font-cyber text-3xl font-bold text-white mb-2">CHIẾN THẮNG!</h2>
            <p id="resultDesc" class="text-sm text-slate-400 mb-5"></p>
            <div class="bg-slate-950/90 rounded-xl p-4 border border-slate-800 mb-5 flex justify-center gap-8">
                <div>
                    <div class="text-2xl font-cyber font-bold text-amber-400">+<span id="rewardGold">0</span> 🪙</div>
                    <div class="text-[11px] text-slate-400">Vàng</div>
                </div>
                <div>
                    <div class="text-2xl font-cyber font-bold text-cyan-400">+<span id="rewardGems">0</span> 💠</div>
                    <div class="text-[11px] text-slate-400">Đá Quý</div>
                </div>
            </div>
            <button onclick="returnToLobby()" class="btn-action w-full py-3 rounded-xl bg-gradient-to-r from-cyan-500 to-indigo-600 font-cyber font-bold text-white">
                VỀ SẢNH CHÍNH
            </button>
        </div>
    </div>

    <!-- TOAST -->
    <div id="toastBox" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 pointer-events-none transition-all duration-300 opacity-0 -translate-y-3">
        <div id="toastMsg" class="bg-slate-900/95 border border-cyan-400/50 text-cyan-200 px-4 py-2 rounded-xl text-xs font-semibold shadow-xl"></div>
    </div>

    <!-- FIREBASE PVP ONLINE -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, getDoc, updateDoc, onSnapshot, deleteDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        window.onlinePvp = {
            enabled: false,
            db: null,
            auth: null,
            userId: null,
            appId: typeof __app_id !== 'undefined' ? __app_id : 'chrono-vanguard-default',
            roomCode: null,
            isHost: false,
            unsub: null,
            lastSyncTime: 0
        };

        async function initOnlineServices() {
            try {
                if (typeof __firebase_config === 'undefined') return;
                const firebaseConfig = JSON.parse(__firebase_config);
                const app = initializeApp(firebaseConfig);
                const auth = getAuth(app);
                const db = getFirestore(app);
                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    await signInWithCustomToken(auth, __initial_auth_token);
                } else {
                    await signInAnonymously(auth);
                }
                window.onlinePvp.db = db;
                window.onlinePvp.auth = auth;
                window.onlinePvp.userId = auth.currentUser?.uid || ('p_' + Math.random().toString(36).slice(2, 8));
                window.onlinePvp.enabled = true;
            } catch (e) {}
        }
        initOnlineServices();

        window.createOnlineRoomDoc = async (code, hostState) => {
            if (!window.onlinePvp.enabled || !window.onlinePvp.userId) return false;
            try {
                const ref = doc(window.onlinePvp.db, 'artifacts', window.onlinePvp.appId, 'public', 'data', 'cv_pvp_rooms', code);
                await setDoc(ref, {
                    status: 'waiting',
                    hostId: window.onlinePvp.userId,
                    guestId: null,
                    hostState: JSON.stringify(hostState),
                    guestState: null,
                    updatedAt: Date.now()
                });
                return true;
            } catch (e) { return false; }
        };

        window.joinOnlineRoomDoc = async (code, guestState) => {
            if (!window.onlinePvp.enabled || !window.onlinePvp.userId) return { ok: false, msg: "Chưa kết nối máy chủ mạng!" };
            try {
                const ref = doc(window.onlinePvp.db, 'artifacts', window.onlinePvp.appId, 'public', 'data', 'cv_pvp_rooms', code);
                const snap = await getDoc(ref);
                if (!snap.exists()) return { ok: false, msg: "Không tìm thấy phòng!" };
                const data = snap.data();
                if (data.status !== 'waiting') return { ok: false, msg: "Phòng không khả dụng!" };
                await updateDoc(ref, {
                    status: 'playing',
                    guestId: window.onlinePvp.userId,
                    guestState: JSON.stringify(guestState),
                    updatedAt: Date.now()
                });
                return { ok: true, hostState: JSON.parse(data.hostState) };
            } catch (e) { return { ok: false, msg: "Lỗi kết nối!" }; }
        };

        window.listenOnlineRoom = (code, cb) => {
            if (!window.onlinePvp.enabled) return;
            const ref = doc(window.onlinePvp.db, 'artifacts', window.onlinePvp.appId, 'public', 'data', 'cv_pvp_rooms', code);
            window.onlinePvp.unsub = onSnapshot(ref, (snap) => {
                if (snap.exists()) cb(snap.data());
            });
        };

        window.syncOnlineState = async (code, isHost, stateObj) => {
            if (!window.onlinePvp.enabled || !code) return;
            const now = Date.now();
            if (now - window.onlinePvp.lastSyncTime < 90) return;
            window.onlinePvp.lastSyncTime = now;
            try {
                const ref = doc(window.onlinePvp.db, 'artifacts', window.onlinePvp.appId, 'public', 'data', 'cv_pvp_rooms', code);
                await updateDoc(ref, { [isHost ? 'hostState' : 'guestState']: JSON.stringify(stateObj), updatedAt: now });
            } catch (e) {}
        };

        window.cleanupOnlineRoom = async (code) => {
            if (window.onlinePvp.unsub) {
                window.onlinePvp.unsub();
                window.onlinePvp.unsub = null;
            }
            if (window.onlinePvp.enabled && code) {
                try {
                    const ref = doc(window.onlinePvp.db, 'artifacts', window.onlinePvp.appId, 'public', 'data', 'cv_pvp_rooms', code);
                    await deleteDoc(ref);
                } catch (e) {}
            }
        };
    </script>

    <script>
        /* =====================================================================
           1. DỮ LIỆU NHÂN VẬT, SKIN, 5 Ô TRANG BỊ, NHẪN NGUYÊN TỐ & GACHA
           ===================================================================== */
        const HEROES = {
            kael: {
                id: 'kael',
                name: 'KAEL',
                title: 'Kiếm Sĩ Lôi Điện',
                role: 'Cận chiến / Lướt',
                icon: '⚡',
                baseHp: 1150,
                baseAtk: 75,
                baseSpeed: 265,
                attackCooldown: 0.38,
                skins: [
                    { id: 'kael_default', name: 'Lôi Minh', color: '#38bdf8', accent: '#0284c7', visor: '#e0f2fe' },
                    { id: 'kael_crimson', name: 'Xích Hỏa', color: '#fb7185', accent: '#be123c', visor: '#ffe4e6' },
                    { id: 'kael_royal', name: 'Hoàng Kim', color: '#facc15', accent: '#ca8a04', visor: '#fef9c3' }
                ],
                skills: [
                    { key: 'Q', name: 'Lôi Ảnh Trảm', icon: '⚡', cd: 4.0, desc: 'Lướt chém mục tiêu, gây sát thương & choáng.' },
                    { key: 'E', name: 'Bão Kiếm Hộ Thể', icon: '🌀', cd: 6.5, desc: 'Xoay vòng kiếm quanh thân gây sát thương liên tục.' },
                    { key: 'R', name: 'Lôi Thần Giáng Thế', icon: '🌩️', cd: 12.0, desc: 'Nổ lôi diện rộng và cường hóa sức mạnh.' }
                ]
            },
            lyra: {
                id: 'lyra',
                name: 'LYRA',
                title: 'Pháp Sư Tinh Vân',
                role: 'Tầm xa / Khống chế',
                icon: '🔮',
                baseHp: 920,
                baseAtk: 92,
                baseSpeed: 245,
                attackCooldown: 0.45,
                skins: [
                    { id: 'lyra_default', name: 'Tinh Vân', color: '#c084fc', accent: '#7e22ce', visor: '#f3e8ff' },
                    { id: 'lyra_frost', name: 'Băng Tinh', color: '#22d3ee', accent: '#0e7490', visor: '#cffafe' },
                    { id: 'lyra_eclipse', name: 'Nhật Thực', color: '#f43f5e', accent: '#9f1239', visor: '#ffe4e6' }
                ],
                skills: [
                    { key: 'Q', name: 'Băng Ngục Tinh Vân', icon: '❄️', cd: 5.0, desc: 'Đóng băng & gây sát thương tại điểm ngắm.' },
                    { key: 'E', name: 'Dịch Chuyển Không Gian', icon: '✨', cd: 6.0, desc: 'Dịch chuyển tới điểm ngắm & tạo lá chắn.' },
                    { key: 'R', name: 'Thiên Thạch Hủy Diệt', icon: '☄️', cd: 13.0, desc: 'Gọi 3 thiên thạch giáng xuống khu vực ngắm.' }
                ]
            },
            vex: {
                id: 'vex',
                name: 'VEX',
                title: 'Xạ Thủ Bóng Đêm',
                role: 'Cơ động / Xả đạn',
                icon: '🔫',
                baseHp: 980,
                baseAtk: 68,
                baseSpeed: 280,
                attackCooldown: 0.24,
                skins: [
                    { id: 'vex_default', name: 'U Linh Xanh', color: '#34d399', accent: '#047857', visor: '#d1fae5' },
                    { id: 'vex_phantom', name: 'Bóng Ma Tím', color: '#a78bfa', accent: '#5b21b6', visor: '#ede9fe' },
                    { id: 'vex_solar', name: 'Bão Mặt Trời', color: '#fb923c', accent: '#c2410c', visor: '#ffedd5' }
                ],
                skills: [
                    { key: 'Q', name: 'Lựu Đạn Xung Điện', icon: '💣', cd: 4.5, desc: 'Ném lựu đạn nổ diện rộng & làm choáng.' },
                    { key: 'E', name: 'Tàng Hình Quang Học', icon: '👻', cd: 7.0, desc: 'Tàng hình, tăng tốc & chí mạng phát đánh tới.' },
                    { key: 'R', name: 'Mưa Đạn Bão Tố', icon: '🔥', cd: 11.5, desc: 'Bắn 36 tia đạn tỏa tròn 360 độ.' }
                ]
            }
        };

        // Đúng 5 ô trang bị: Mũ, Dây, Thắt Lưng, Quần Áo, Nhẫn
        const EQUIPMENT_SLOTS = [
            { id: 'hat', name: 'Mũ Chiến Giáp', icon: '🪖', statName: 'Máu & Chí Mạng', baseBonus: 120, color: 'text-emerald-400' },
            { id: 'necklace', name: 'Dây Chuyền Lõi', icon: '📿', statName: 'Sát Thương', baseBonus: 16, color: 'text-rose-400' },
            { id: 'belt', name: 'Thắt Lưng Chiến Thuật', icon: '🎗️', statName: 'Tốc Chạy & Máu', baseBonus: 10, color: 'text-cyan-400' },
            { id: 'armor', name: 'Quần Áo Hộ Thể', icon: '🧥', statName: 'Máu Tối Đa', baseBonus: 150, color: 'text-indigo-400' },
            { id: 'ring', name: 'Nhẫn Nguyên Tố', icon: '💍', statName: 'Hiệu Ứng Nguyên Tố', baseBonus: 14, color: 'text-amber-300' }
        ];

        // 4 hiệu ứng của Nhẫn: Đóng Băng, Lửa, Đất, Điện
        const RING_ELEMENTS = {
            ice: { id: 'ice', name: 'Nhẫn Đóng Băng', icon: '❄️', color: '#38bdf8', desc: 'Đóng băng mục tiêu 1.4s & gây thêm sát thương băng.' },
            fire: { id: 'fire', name: 'Nhẫn Lửa', icon: '🔥', color: '#f97316', desc: 'Thiêu đốt mục tiêu & gây nổ lửa diện nhỏ.' },
            earth: { id: 'earth', name: 'Nhẫn Đất', icon: '🪨', color: '#d97706', desc: 'Chấn động mặt đất gây sát thương cộng thêm & đẩy lùi.' },
            lightning: { id: 'lightning', name: 'Nhẫn Điện', icon: '⚡', color: '#facc15', desc: 'Phóng tia sét giật lan sang kẻ địch lân cận.' }
        };

        // Khung màu & tỉ lệ độ hiếm Gacha
        const RARITIES = [
            { id: 'common', label: 'COMMON', rate: 0.45, mult: 1.0, cardClass: 'border-slate-500 bg-slate-900 text-slate-300', badgeClass: 'bg-slate-700 text-slate-200', hex: '#94a3b8' },
            { id: 'rare', label: 'RARE', rate: 0.28, mult: 1.35, cardClass: 'border-sky-400 bg-sky-950/60 text-sky-200', badgeClass: 'bg-sky-600 text-white', hex: '#38bdf8' },
            { id: 'epic', label: 'EPIC', rate: 0.16, mult: 1.8, cardClass: 'border-purple-400 bg-purple-950/60 text-purple-200', badgeClass: 'bg-purple-600 text-white', hex: '#c084fc' },
            { id: 'legend', label: 'LEGEND', rate: 0.08, mult: 2.5, cardClass: 'border-amber-400 bg-amber-950/65 text-amber-200', badgeClass: 'bg-amber-500 text-slate-950', hex: '#facc15' },
            { id: 'mythic', label: 'MYTHIC', rate: 0.03, mult: 3.6, cardClass: 'border-red-500 bg-red-950/75 text-red-200 shadow-lg shadow-red-600/30', badgeClass: 'bg-red-600 text-white', hex: '#ef4444' }
        ];

        // 3 Mã code nhập vào là max level chỉ số (Lv.20 toàn bộ 5 ô trang bị) + thưởng lớn
        const MAX_LEVEL_CODES = ['VANGUARDMAX', 'AETHERGOD99', 'CHRONO2026'];

        const STORY_DIALOGUES = {
            1: {
                speaker: 'NPC TƯỚNG QUÂN MOREN',
                avatar: '🛡️',
                text: 'Chào mừng đến Chrono Vanguard! Thiên thạch đang rơi xuống chiến trường. Hãy hạ gục quái, Boss phụ và Chúa Tể Malakor qua 10 Wave!'
            },
            5: {
                speaker: 'NPC KỸ SƯ LUNA',
                avatar: '🧭',
                text: 'Cảnh báo! Boss phụ Vệ Binh Thạch Khối đã xuất hiện. Hãy dùng Nhẫn Nguyên Tố và kỹ năng [Q/E/R] để phá vỡ tuyến phòng thủ của hắn!'
            },
            10: {
                speaker: 'BOSS CHÍNH MALAKOR',
                avatar: '👑',
                text: 'Ta là Malakor, Chúa Tể Thiên Thạch! Không một chiến binh nào có thể sống sót qua đợt càn quét cuối cùng này!'
            },
            victory: {
                speaker: 'NPC TƯỚNG QUÂN MOREN',
                avatar: '🏅',
                text: 'Tuyệt vời! Bạn đã đánh bại Malakor và bảo vệ thành công Chrono Vanguard!'
            }
        };

        /* =====================================================================
           2. LƯU TRỮ DỮ LIỆU
           ===================================================================== */
        const SAVE_KEY = 'chrono_vanguard_save_v1';
        let playerSave = {
            gold: 800,
            gems: 30,
            selectedHero: 'kael',
            selectedSkin: {
                kael: 'kael_default',
                lyra: 'lyra_default',
                vex: 'vex_default'
            },
            activeRing: 'ice',
            storyMaxWave: 0,
            endlessMaxWave: 0,
            usedCodes: [],
            equip: {
                hat: 1,
                necklace: 1,
                belt: 1,
                armor: 1,
                ring: 1
            },
            itemRarityMult: {
                hat: 1.0,
                necklace: 1.0,
                belt: 1.0,
                armor: 1.0,
                ring: 1.0
            }
        };

        function loadSaveData() {
            try {
                const raw = localStorage.getItem(SAVE_KEY);
                if (raw) {
                    const parsed = JSON.parse(raw);
                    playerSave = {
                        ...playerSave,
                        ...parsed,
                        selectedSkin: { ...playerSave.selectedSkin, ...(parsed.selectedSkin || {}) },
                        equip: { ...playerSave.equip, ...(parsed.equip || {}) },
                        itemRarityMult: { ...playerSave.itemRarityMult, ...(parsed.itemRarityMult || {}) },
                        usedCodes: Array.isArray(parsed.usedCodes) ? parsed.usedCodes : []
                    };
                }
            } catch (e) {}
        }

        function writeSaveData() {
            try {
                localStorage.setItem(SAVE_KEY, JSON.stringify(playerSave));
            } catch (e) {}
        }

        /* =====================================================================
           3. ÂM THANH & THÔNG BÁO
           ===================================================================== */
        let soundEnabled = true;
        let audioCtx = null;

        function ensureAudio() {
            if (!audioCtx) {
                audioCtx = new (window.AudioContext || window.webkitAudioContext)();
            }
            if (audioCtx.state === 'suspended') audioCtx.resume();
        }

        function playSound(type) {
            if (!soundEnabled) return;
            try {
                ensureAudio();
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.connect(gain);
                gain.connect(audioCtx.destination);
                const now = audioCtx.currentTime;

                if (type === 'shoot') {
                    osc.type = 'sawtooth';
                    osc.frequency.setValueAtTime(520, now);
                    osc.frequency.exponentialRampToValueAtTime(140, now + 0.08);
                    gain.gain.setValueAtTime(0.07, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.08);
                    osc.start(now); osc.stop(now + 0.08);
                } else if (type === 'slash') {
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(320, now);
                    osc.frequency.exponentialRampToValueAtTime(95, now + 0.13);
                    gain.gain.setValueAtTime(0.13, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.13);
                    osc.start(now); osc.stop(now + 0.13);
                } else if (type === 'skill') {
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(300, now);
                    osc.frequency.exponentialRampToValueAtTime(760, now + 0.2);
                    gain.gain.setValueAtTime(0.14, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.2);
                    osc.start(now); osc.stop(now + 0.2);
                } else if (type === 'ult') {
                    osc.type = 'sawtooth';
                    osc.frequency.setValueAtTime(150, now);
                    osc.frequency.exponentialRampToValueAtTime(45, now + 0.4);
                    gain.gain.setValueAtTime(0.2, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.4);
                    osc.start(now); osc.stop(now + 0.4);
                } else if (type === 'hit') {
                    osc.type = 'square';
                    osc.frequency.setValueAtTime(175, now);
                    osc.frequency.exponentialRampToValueAtTime(65, now + 0.06);
                    gain.gain.setValueAtTime(0.06, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.06);
                    osc.start(now); osc.stop(now + 0.06);
                } else if (type === 'upgrade') {
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(440, now);
                    osc.frequency.setValueAtTime(660, now + 0.08);
                    osc.frequency.setValueAtTime(880, now + 0.16);
                    gain.gain.setValueAtTime(0.14, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.28);
                    osc.start(now); osc.stop(now + 0.28);
                }
            } catch (e) {}
        }

        function toggleSound() {
            soundEnabled = !soundEnabled;
            document.getElementById('toggleSoundBtn').textContent = soundEnabled ? '🔊' : '🔇';
        }

        function showToast(msg) {
            const box = document.getElementById('toastBox');
            document.getElementById('toastMsg').textContent = msg;
            box.classList.remove('opacity-0', '-translate-y-3');
            clearTimeout(window._toastTimer);
            window._toastTimer = setTimeout(() => {
                box.classList.add('opacity-0', '-translate-y-3');
            }, 2400);
        }

        /* =====================================================================
           4. MÃ CODE MAX LEVEL, KHU GACHA & CHỈ SỐ 5 Ô TRANG BỊ
           ===================================================================== */
        function openCodeModal() {
            document.getElementById('codeModal').classList.remove('hidden');
            document.getElementById('giftCodeInput').focus();
        }

        function closeCodeModal() {
            document.getElementById('codeModal').classList.add('hidden');
        }

        function redeemGiftCode() {
            const code = document.getElementById('giftCodeInput').value.trim().toUpperCase();
            if (!MAX_LEVEL_CODES.includes(code)) {
                showToast('Mã code không hợp lệ! Hãy thử 1 trong 3 mã gợi ý.');
                return;
            }
            if (playerSave.usedCodes.includes(code)) {
                showToast('Bạn đã nhập mã code này rồi!');
                return;
            }

            playerSave.usedCodes.push(code);
            // Đưa toàn bộ 5 ô trang bị lên max level (Lv.20)
            EQUIPMENT_SLOTS.forEach(slot => {
                playerSave.equip[slot.id] = 20;
            });
            playerSave.gold += 50000;
            playerSave.gems += 100;
            writeSaveData();
            playSound('upgrade');
            renderLobby();
            closeCodeModal();
            showToast(`Kích hoạt ${code}: Toàn bộ trang bị đạt Lv.20 +50,000 Vàng & +100 Đá Quý!`);
        }

        function openGachaModal() {
            document.getElementById('gachaGemCount').textContent = playerSave.gems;
            document.getElementById('gachaModal').classList.remove('hidden');
        }

        function closeGachaModal() {
            document.getElementById('gachaModal').classList.add('hidden');
        }

        function rollRarity() {
            const r = Math.random();
            let acc = 0;
            for (const rar of RARITIES) {
                acc += rar.rate;
                if (r <= acc) return rar;
            }
            return RARITIES[0];
        }

        function pullGacha(times) {
            const cost = times === 5 ? 45 : 10;
            if (playerSave.gems < cost) {
                showToast('Không đủ Đá Quý! Đánh quái, qua Wave hoặc nhập Code để nhận thêm.');
                return;
            }

            playerSave.gems -= cost;
            playSound('skill');
            const box = document.getElementById('gachaResultBox');
            box.innerHTML = '';

            const slotKeys = EQUIPMENT_SLOTS.map(s => s.id);
            const ringKeys = Object.keys(RING_ELEMENTS);

            for (let i = 0; i < times; i++) {
                const rar = rollRarity();
                const slotId = slotKeys[Math.floor(Math.random() * slotKeys.length)];
                const slotMeta = EQUIPMENT_SLOTS.find(s => s.id === slotId);

                let extraText = `x${rar.mult.toFixed(2)} chỉ số`;
                if (slotId === 'ring') {
                    const elKey = ringKeys[Math.floor(Math.random() * ringKeys.length)];
                    const elObj = RING_ELEMENTS[elKey];
                    if (rar.mult >= (playerSave.itemRarityMult.ring || 1.0)) {
                        playerSave.activeRing = elKey;
                    }
                    extraText = `${elObj.icon} ${elObj.name} (x${rar.mult.toFixed(2)})`;
                }

                if (rar.mult > (playerSave.itemRarityMult[slotId] || 1.0)) {
                    playerSave.itemRarityMult[slotId] = rar.mult;
                }

                const card = document.createElement('div');
                card.className = `px-3 py-2 rounded-xl border text-left min-w-[140px] ${rar.cardClass}`;
                card.innerHTML = `
                    <div class="flex items-center justify-between gap-2 mb-1">
                        <span class="text-base">${slotMeta.icon}</span>
                        <span class="text-[9px] font-cyber font-bold px-1.5 py-0.5 rounded ${rar.badgeClass}">${rar.label}</span>
                    </div>
                    <div class="font-cyber font-bold text-xs">${slotMeta.name}</div>
                    <div class="text-[10px] opacity-90 mt-0.5">${extraText}</div>
                `;
                box.appendChild(card);
            }

            writeSaveData();
            renderLobby();
            document.getElementById('gachaGemCount').textContent = playerSave.gems;
        }

        function getActiveSkin(heroId = playerSave.selectedHero) {
            const hero = HEROES[heroId];
            const skinId = playerSave.selectedSkin[heroId];
            return hero.skins.find(s => s.id === skinId) || hero.skins[0];
        }

        function computePlayerStats(heroId = playerSave.selectedHero, equipObj = playerSave.equip) {
            const base = HEROES[heroId];
            const m = playerSave.itemRarityMult;

            const hatLv = equipObj.hat || 1;
            const neckLv = equipObj.necklace || 1;
            const beltLv = equipObj.belt || 1;
            const armorLv = equipObj.armor || 1;
            const ringLv = equipObj.ring || 1;

            const bonusAtk = Math.round(((neckLv - 1) * 16 * (m.necklace || 1)) + ((ringLv - 1) * 14 * (m.ring || 1)));
            const bonusHp = Math.round(
                ((hatLv - 1) * 120 * (m.hat || 1)) +
                ((armorLv - 1) * 150 * (m.armor || 1)) +
                ((beltLv - 1) * 90 * (m.belt || 1))
            );
            const bonusSpeed = Math.round((beltLv - 1) * 10 * (m.belt || 1));
            const cdr = Math.min(0.42, (ringLv - 1) * 0.02);
            const critRate = Math.min(0.75, 0.12 + (hatLv - 1) * 0.03 * (m.hat || 1));
            const critDmg = 1.8 + (neckLv - 1) * 0.07;

            const maxHp = base.baseHp + bonusHp;
            const atk = base.baseAtk + bonusAtk;
            const speed = base.baseSpeed + bonusSpeed;
            const power = Math.round(maxHp * 0.45 + atk * 8.5 + speed * 1.2 + critRate * 1000);

            return { maxHp, atk, speed, cdr, critRate, critDmg, power };
        }

        function getUpgradeCost(currentLv) {
            return {
                gold: Math.round(120 * Math.pow(1.35, currentLv - 1)),
                gems: currentLv >= 4 ? Math.max(1, Math.floor((currentLv - 2) / 3)) : 0
            };
        }

        function upgradeEquipment(slotId) {
            const curLv = playerSave.equip[slotId];
            if (curLv >= 20) {
                showToast('Trang bị đã đạt cấp tối đa (Lv.20)!');
                return;
            }
            const cost = getUpgradeCost(curLv);
            if (playerSave.gold < cost.gold || playerSave.gems < cost.gems) {
                showToast('Không đủ Vàng hoặc Đá Quý!');
                return;
            }
            playerSave.gold -= cost.gold;
            playerSave.gems -= cost.gems;
            playerSave.equip[slotId] = curLv + 1;
            writeSaveData();
            playSound('upgrade');
            renderLobby();
        }

        function selectHero(heroId) {
            playerSave.selectedHero = heroId;
            writeSaveData();
            playSound('hit');
            renderLobby();
        }

        function selectSkin(heroId, skinId) {
            playerSave.selectedSkin[heroId] = skinId;
            writeSaveData();
            playSound('hit');
            renderLobby();
        }

        function cycleRingElement() {
            const keys = Object.keys(RING_ELEMENTS);
            const idx = keys.indexOf(playerSave.activeRing);
            playerSave.activeRing = keys[(idx + 1) % keys.length];
            writeSaveData();
            playSound('hit');
            renderLobby();
        }

        function renderLobby() {
            document.getElementById('goldDisplay').textContent = playerSave.gold.toLocaleString();
            document.getElementById('gemDisplay').textContent = playerSave.gems.toLocaleString();
            document.getElementById('storyProgressTag').textContent = `Kỷ lục: ${playerSave.storyMaxWave}/10`;
            document.getElementById('endlessRecordTag').textContent = `Kỷ lục: Wave ${playerSave.endlessMaxWave}`;

            const stats = computePlayerStats();
            document.getElementById('powerScoreBadge').textContent = `Lực Chiến: ${stats.power.toLocaleString()}`;

            // Thẻ 3 nhân vật
            document.getElementById('heroCardsContainer').innerHTML = Object.values(HEROES).map(h => {
                const active = h.id === playerSave.selectedHero;
                const sk = getActiveSkin(h.id);
                return `
                    <div onclick="selectHero('${h.id}')" class="cursor-pointer rounded-xl p-2.5 border transition-all ${active ? 'bg-slate-800/95 border-cyan-400 shadow-md' : 'bg-slate-950/70 border-slate-800 hover:border-slate-600'}">
                        <div class="flex items-center justify-between mb-1">
                            <span class="text-xl">${h.icon}</span>
                            <span class="w-3 h-3 rounded-full" style="background:${sk.color}"></span>
                        </div>
                        <div class="font-cyber font-bold text-sm" style="color:${sk.color}">${h.name}</div>
                        <div class="text-[11px] text-slate-300">${h.title}</div>
                        <div class="text-[10px] text-slate-500">${h.role}</div>
                    </div>
                `;
            }).join('');

            // Chọn Skin cho nhân vật hiện tại
            const curHero = HEROES[playerSave.selectedHero];
            const curSkin = getActiveSkin(curHero.id);
            document.getElementById('skinSelectorContainer').innerHTML = curHero.skins.map(sk => {
                const isSk = sk.id === curSkin.id;
                return `
                    <button onclick="selectSkin('${curHero.id}', '${sk.id}')" class="flex items-center gap-2 px-2.5 py-1.5 rounded-lg border text-left text-xs font-cyber ${isSk ? 'bg-slate-800 border-amber-400 text-white' : 'bg-slate-900 border-slate-800 text-slate-400 hover:text-white'}">
                        <span class="w-3 h-3 rounded-full shrink-0" style="background:${sk.color}"></span>
                        <span class="truncate">${sk.name}</span>
                    </button>
                `;
            }).join('');

            // Chi tiết 3 kỹ năng
            document.getElementById('heroSkillPreview').innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
                    ${curHero.skills.map(s => {
                        const cd = (s.cd * (1 - stats.cdr)).toFixed(1);
                        return `
                            <div class="bg-slate-900/90 p-2 rounded-lg border border-slate-800">
                                <div class="flex justify-between items-center text-xs font-cyber font-bold text-cyan-300 mb-0.5">
                                    <span>${s.icon} [${s.key}] ${s.name}</span>
                                    <span class="text-[10px] text-slate-400">${cd}s</span>
                                </div>
                                <p class="text-[10px] text-slate-400 leading-snug">${s.desc}</p>
                            </div>
                        `;
                    }).join('')}
                </div>
            `;

            // 5 Ô trang bị
            const ringObj = RING_ELEMENTS[playerSave.activeRing];
            document.getElementById('equipmentContainer').innerHTML = EQUIPMENT_SLOTS.map(slot => {
                const lv = playerSave.equip[slot.id];
                const cost = getUpgradeCost(lv);
                const canAfford = playerSave.gold >= cost.gold && playerSave.gems >= cost.gems && lv < 20;
                const mult = playerSave.itemRarityMult[slot.id] || 1.0;
                const rarInfo = RARITIES.slice().reverse().find(r => mult >= r.mult) || RARITIES[0];

                let subLine = `+${Math.round((lv - 1) * slot.baseBonus * mult)} ${slot.statName}`;
                if (slot.id === 'ring') {
                    subLine = `${ringObj.icon} <b>${ringObj.name}</b> • ${ringObj.desc}`;
                }

                return `
                    <div class="flex items-center justify-between gap-2 bg-slate-950/85 px-3 py-2 rounded-xl border" style="border-color: ${rarInfo.hex}55">
                        <div class="flex items-center gap-2.5 min-w-0">
                            <div class="w-9 h-9 rounded-lg bg-slate-900 border flex items-center justify-center text-lg shrink-0" style="border-color: ${rarInfo.hex}">
                                ${slot.id === 'ring' ? ringObj.icon : slot.icon}
                            </div>
                            <div class="min-w-0">
                                <div class="flex items-center gap-1.5 flex-wrap">
                                    <span class="text-xs font-bold text-slate-100">${slot.name}</span>
                                    <span class="text-[9px] font-cyber font-bold px-1.5 py-0.5 rounded ${rarInfo.badgeClass}">${rarInfo.label}</span>
                                    <span class="text-[10px] font-cyber text-amber-300">Lv.${lv}</span>
                                </div>
                                <div class="text-[10px] ${slot.color} truncate">${subLine}</div>
                            </div>
                        </div>
                        <div class="flex items-center gap-1.5 shrink-0">
                            ${slot.id === 'ring' ? `<button onclick="cycleRingElement()" class="px-2 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-[10px] font-cyber text-cyan-300 border border-slate-700">Đổi hệ</button>` : ''}
                            <button onclick="upgradeEquipment('${slot.id}')" ${!canAfford ? 'disabled' : ''} class="btn-action px-2.5 py-1.5 rounded-lg text-[11px] font-cyber font-bold ${canAfford ? 'bg-gradient-to-r from-amber-500 to-orange-600 text-slate-950' : 'bg-slate-800 text-slate-500 cursor-not-allowed'}">
                                ${lv >= 20 ? 'MAX' : `⬆️ ${cost.gold}🪙${cost.gems > 0 ? ` +${cost.gems}💠` : ''}`}
                            </button>
                        </div>
                    </div>
                `;
            }).join('');

            document.getElementById('totalStatsSummary').innerHTML = `
                <div class="bg-slate-950/80 py-1.5 rounded-lg border border-slate-800">
                    <div class="text-[10px] text-slate-400">MÁU</div>
                    <div class="font-cyber font-bold text-emerald-400">${stats.maxHp}</div>
                </div>
                <div class="bg-slate-950/80 py-1.5 rounded-lg border border-slate-800">
                    <div class="text-[10px] text-slate-400">CÔNG</div>
                    <div class="font-cyber font-bold text-rose-400">${stats.atk}</div>
                </div>
                <div class="bg-slate-950/80 py-1.5 rounded-lg border border-slate-800">
                    <div class="text-[10px] text-slate-400">CHÍ MẠNG</div>
                    <div class="font-cyber font-bold text-amber-300">${Math.round(stats.critRate * 100)}%</div>
                </div>
                <div class="bg-slate-950/80 py-1.5 rounded-lg border border-slate-800">
                    <div class="text-[10px] text-slate-400">NHẪN</div>
                    <div class="font-cyber font-bold text-cyan-300">${ringObj.icon} ${ringObj.name.replace('Nhẫn ', '')}</div>
                </div>
            `;
        }

        /* =====================================================================
           5. PVP ONLINE & BOT AI
           ===================================================================== */
        function openPvpModal() {
            document.getElementById('pvpModal').classList.remove('hidden');
            document.getElementById('pvpMenuContent').classList.remove('hidden');
            document.getElementById('pvpWaitingContent').classList.add('hidden');
        }

        function closePvpModal() {
            document.getElementById('pvpModal').classList.add('hidden');
        }

        async function createPvpRoom() {
            const code = Math.random().toString(36).substring(2, 6).toUpperCase();
            const stats = computePlayerStats();
            const sk = getActiveSkin();
            const initPacket = {
                heroId: playerSave.selectedHero,
                skinColor: sk.color,
                x: 350, y: 500, angle: 0,
                hp: stats.maxHp, maxHp: stats.maxHp,
                atk: stats.atk, speed: stats.speed,
                stealth: false, actionEvent: null
            };
            document.getElementById('pvpMenuContent').classList.add('hidden');
            document.getElementById('pvpWaitingContent').classList.remove('hidden');
            document.getElementById('displayRoomCode').textContent = code;

            if (!window.onlinePvp.enabled) {
                document.getElementById('pvpStatusText').textContent = 'Mạng trực tuyến chưa cấu hình trên môi trường này. Có thể dùng Đấu Tập Bot AI!';
                return;
            }
            const ok = await window.createOnlineRoomDoc(code, initPacket);
            if (!ok) {
                closePvpModal();
                showToast('Không tạo được phòng mạng, hãy thử Bot AI!');
                return;
            }
            window.onlinePvp.roomCode = code;
            window.onlinePvp.isHost = true;
            window.listenOnlineRoom(code, (roomData) => {
                if (roomData.status === 'playing' && roomData.guestState && !gameState.active) {
                    closePvpModal();
                    startMode('pvp_online', JSON.parse(roomData.guestState));
                } else if (gameState.active && gameState.mode === 'pvp_online' && roomData.guestState) {
                    applyRemotePvpPacket(JSON.parse(roomData.guestState));
                }
            });
        }

        async function joinPvpRoom() {
            const code = document.getElementById('roomCodeInput').value.trim().toUpperCase();
            if (code.length < 4) {
                showToast('Nhập mã phòng 4 ký tự!');
                return;
            }
            const stats = computePlayerStats();
            const sk = getActiveSkin();
            const guestPacket = {
                heroId: playerSave.selectedHero,
                skinColor: sk.color,
                x: 1250, y: 500, angle: Math.PI,
                hp: stats.maxHp, maxHp: stats.maxHp,
                atk: stats.atk, speed: stats.speed,
                stealth: false, actionEvent: null
            };
            const res = await window.joinOnlineRoomDoc(code, guestPacket);
            if (!res.ok) {
                showToast(res.msg);
                return;
            }
            window.onlinePvp.roomCode = code;
            window.onlinePvp.isHost = false;
            closePvpModal();
            startMode('pvp_online', res.hostState);
            window.listenOnlineRoom(code, (roomData) => {
                if (gameState.active && gameState.mode === 'pvp_online' && roomData.hostState) {
                    applyRemotePvpPacket(JSON.parse(roomData.hostState));
                }
            });
        }

        function copyRoomCode() {
            const code = document.getElementById('displayRoomCode').textContent;
            navigator.clipboard?.writeText(code).catch(() => {});
            showToast('Đã sao chép mã: ' + code);
        }

        async function cancelPvpRoom() {
            if (window.onlinePvp.roomCode) {
                await window.cleanupOnlineRoom(window.onlinePvp.roomCode);
                window.onlinePvp.roomCode = null;
            }
            closePvpModal();
        }

        function startPvpBot() {
            closePvpModal();
            startMode('pvp_bot');
        }

        /* =====================================================================
           6. ENGINE TRẬN ĐẤU, NPC, BOSS PHỤ & BOSS CHÍNH, HIỆU ỨNG NHẪN
           ===================================================================== */
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }
        window.addEventListener('resize', resizeCanvas);
        resizeCanvas();

        const ARENA_W = 1600;
        const ARENA_H = 1000;

        let gameState = {
            active: false,
            paused: false,
            mode: 'story',
            wave: 1,
            maxWaves: 10,
            sessionGold: 0,
            sessionGems: 0,
            shakeTime: 0,
            shakeIntensity: 0,
            lastRemoteEventId: 0,
            npc: null,
            player: null,
            enemies: [],
            projectiles: [],
            zones: [],
            particles: [],
            floatingTexts: []
        };

        const keys = {};
        const mouse = { x: canvas.width / 2, y: canvas.height / 2, down: false };
        const joystick = { active: false, dx: 0, dy: 0, originX: 0, originY: 0 };

        window.addEventListener('keydown', e => {
            keys[e.code] = true;
            if (!gameState.active || gameState.paused) return;
            if (e.code === 'KeyQ') useSkill(0);
            if (e.code === 'KeyE') useSkill(1);
            if (e.code === 'KeyR') useSkill(2);
            if (e.code === 'Space') triggerBasicAttack();
        });
        window.addEventListener('keyup', e => { keys[e.code] = false; });

        canvas.addEventListener('mousemove', e => { mouse.x = e.clientX; mouse.y = e.clientY; });
        canvas.addEventListener('mousedown', e => {
            if (e.button === 0 && gameState.active && !gameState.paused) {
                mouse.down = true;
                triggerBasicAttack();
            }
        });
        window.addEventListener('mouseup', () => { mouse.down = false; });

        const joyZone = document.getElementById('mobileJoystickZone');
        const joyKnob = document.getElementById('mobileJoystickKnob');
        joyZone.addEventListener('touchstart', e => {
            e.preventDefault();
            const t = e.touches[0];
            const rect = joyZone.getBoundingClientRect();
            joystick.active = true;
            joystick.originX = rect.left + rect.width / 2;
            joystick.originY = rect.top + rect.height / 2;
            updateJoystick(t.clientX, t.clientY);
        });
        joyZone.addEventListener('touchmove', e => {
            e.preventDefault();
            if (!joystick.active) return;
            updateJoystick(e.touches[0].clientX, e.touches[0].clientY);
        });
        joyZone.addEventListener('touchend', () => {
            joystick.active = false;
            joystick.dx = 0; joystick.dy = 0;
            joyKnob.style.transform = 'translate(0px, 0px)';
        });

        function updateJoystick(cx, cy) {
            const maxR = 36;
            let dx = cx - joystick.originX;
            let dy = cy - joystick.originY;
            const dist = Math.hypot(dx, dy);
            if (dist > maxR) { dx = (dx / dist) * maxR; dy = (dy / dist) * maxR; }
            joyKnob.style.transform = `translate(${dx}px, ${dy}px)`;
            joystick.dx = dx / maxR; joystick.dy = dy / maxR;
        }

        function triggerShake(duration = 0.14, intensity = 6) {
            gameState.shakeTime = Math.max(gameState.shakeTime, duration);
            gameState.shakeIntensity = Math.max(gameState.shakeIntensity, intensity);
        }

        function spawnFloatingText(x, y, text, color = '#fff', size = 15) {
            gameState.floatingTexts.push({ x, y, text, color, size, vy: -52, life: 0.85, maxLife: 0.85 });
        }

        function spawnParticles(x, y, color, count = 10, speed = 180) {
            for (let i = 0; i < count; i++) {
                const ang = Math.random() * Math.PI * 2;
                const spd = (0.3 + Math.random() * 0.7) * speed;
                gameState.particles.push({
                    x, y,
                    vx: Math.cos(ang) * spd,
                    vy: Math.sin(ang) * spd,
                    color,
                    size: 2.5 + Math.random() * 3.5,
                    life: 0.35 + Math.random() * 0.25,
                    maxLife: 0.6
                });
            }
        }

        function startMode(mode, remoteOpponentData = null) {
            ensureAudio();
            const hero = HEROES[playerSave.selectedHero];
            const skin = getActiveSkin(hero.id);
            const ring = RING_ELEMENTS[playerSave.activeRing];
            const stats = computePlayerStats();

            const startX = (mode === 'pvp_online' && !window.onlinePvp.isHost) ? 1250 : 350;
            const startY = ARENA_H / 2;

            gameState = {
                active: true,
                paused: false,
                mode,
                wave: 1,
                maxWaves: mode === 'story' ? 10 : 999,
                sessionGold: 0,
                sessionGems: 0,
                shakeTime: 0,
                shakeIntensity: 0,
                lastRemoteEventId: 0,
                // Skin NPC đứng gần điểm xuất phát ở chế độ cốt truyện
                npc: mode === 'story' ? {
                    name: 'Tướng Quân Moren',
                    x: 240,
                    y: startY - 120,
                    radius: 21,
                    robeColor: '#0284c7',
                    trimColor: '#fbbf24'
                } : null,
                player: {
                    heroId: hero.id,
                    name: hero.name,
                    skin,
                    ringId: ring.id,
                    x: startX, y: startY,
                    radius: 22,
                    angle: 0,
                    hp: stats.maxHp, maxHp: stats.maxHp,
                    atk: stats.atk, speed: stats.speed,
                    cdr: stats.cdr, critRate: stats.critRate, critDmg: stats.critDmg,
                    basicCd: 0,
                    skillCds: [0, 0, 0],
                    buffTimer: 0,
                    bladeStormTimer: 0,
                    bladeTick: 0,
                    shieldHp: 0,
                    stealthTimer: 0,
                    nextCritGuaranteed: false,
                    pendingRemoteEvent: null
                },
                enemies: [],
                projectiles: [],
                zones: [],
                particles: [],
                floatingTexts: []
            };

            document.getElementById('lobbyScreen').classList.add('hidden');
            document.getElementById('resultModal').classList.add('hidden');
            document.getElementById('gameHud').classList.remove('hidden');
            document.getElementById('bossHudContainer').classList.add('hidden');

            document.getElementById('hudHeroName').textContent = `${hero.icon} ${hero.name} (${skin.name})`;
            document.getElementById('hudRingBadge').textContent = `Nhẫn: ${ring.icon} ${ring.name}`;
            document.getElementById('iconSkill0').textContent = hero.skills[0].icon;
            document.getElementById('iconSkill1').textContent = hero.skills[1].icon;
            document.getElementById('iconSkill2').textContent = hero.skills[2].icon;

            if (mode === 'story' || mode === 'endless') {
                document.getElementById('hudModeTitle').textContent = mode === 'story' ? 'CỐT TRUYỆN THIÊN THẠCH' : 'ĐẤU TRƯỜNG VÔ TẬN';
                setupWave(1);
            } else if (mode === 'pvp_bot') {
                document.getElementById('hudModeTitle').textContent = 'ĐẤU TRƯỜNG PVP (BOT AI)';
                document.getElementById('hudWaveInfo').textContent = 'ĐỐI KHÁNG 1V1';
                spawnPvpOpponent(null);
            } else if (mode === 'pvp_online') {
                document.getElementById('hudModeTitle').textContent = 'ĐẤU TRƯỜNG PVP ONLINE';
                document.getElementById('hudWaveInfo').textContent = 'TRỰC TUYẾN 1V1';
                spawnPvpOpponent(remoteOpponentData);
            }
        }

        function showStoryDialogue(key) {
            const d = STORY_DIALOGUES[key];
            if (!d) return;
            gameState.paused = true;
            document.getElementById('dialogueAvatar').textContent = d.avatar;
            document.getElementById('dialogueSpeaker').textContent = d.speaker;
            document.getElementById('dialogueText').textContent = d.text;
            document.getElementById('storyDialogueBox').classList.remove('hidden');
        }

        function closeDialogue() {
            document.getElementById('storyDialogueBox').classList.add('hidden');
            gameState.paused = false;
        }

        function setupWave(waveNum) {
            gameState.wave = waveNum;
            gameState.enemies = [];
            document.getElementById('bossHudContainer').classList.add('hidden');

            document.getElementById('hudWaveInfo').textContent = gameState.mode === 'story' ? `WAVE ${waveNum} / 10` : `WAVE ${waveNum}`;
            if (gameState.mode === 'story' && STORY_DIALOGUES[waveNum]) {
                showStoryDialogue(waveNum);
            }

            const scale = 1 + (waveNum - 1) * 0.24;

            // Boss chính ở Wave 10 (hoặc mỗi 10 wave vô tận) và Boss phụ ở Wave 5 (hoặc mỗi 5 wave vô tận)
            if ((gameState.mode === 'story' && waveNum === 10) || (gameState.mode === 'endless' && waveNum % 10 === 0)) {
                spawnEnemy('main_boss', ARENA_W / 2, 220, scale * 1.15);
            } else if (waveNum % 5 === 0) {
                spawnEnemy('sub_boss', ARENA_W / 2, 220, scale);
            }

            const count = Math.min(22, 4 + waveNum * 2);
            for (let i = 0; i < count; i++) {
                let ex, ey;
                do {
                    ex = 100 + Math.random() * (ARENA_W - 200);
                    ey = 100 + Math.random() * (ARENA_H - 200);
                } while (Math.hypot(ex - gameState.player.x, ey - gameState.player.y) < 340);

                let type = 'melee';
                const r = Math.random();
                if (waveNum >= 2 && r < 0.3) type = 'ranged';
                else if (waveNum >= 3 && r < 0.5) type = 'bomber';
                else if (waveNum >= 4 && r < 0.68) type = 'tank';
                spawnEnemy(type, ex, ey, scale);
            }
        }

        function spawnEnemy(type, x, y, scale) {
            const configs = {
                melee: { name: 'Quái Hư Không', hp: 160, atk: 24, speed: 155, radius: 18, color: '#f43f5e', gold: 20, gemChance: 0.14 },
                ranged: { name: 'Xạ Thủ Bóng Tối', hp: 130, atk: 28, speed: 120, radius: 17, color: '#a855f7', gold: 25, gemChance: 0.18 },
                bomber: { name: 'Cảm Tử Quân', hp: 95, atk: 55, speed: 235, radius: 15, color: '#fb923c', gold: 22, gemChance: 0.16 },
                tank: { name: 'Hộ Vệ Giáp Nặng', hp: 360, atk: 34, speed: 95, radius: 25, color: '#64748b', gold: 35, gemChance: 0.24 },
                sub_boss: { name: 'BOSS PHỤ: VỆ BINH THẠCH KHỐI', hp: 2300, atk: 54, speed: 135, radius: 38, color: '#f59e0b', gold: 220, gemChance: 1.0, isBoss: true },
                main_boss: { name: 'BOSS CHÍNH: CHÚA TỂ MALAKOR', hp: 5400, atk: 78, speed: 145, radius: 48, color: '#dc2626', gold: 600, gemChance: 1.0, isBoss: true }
            };
            const c = configs[type];
            const enemy = {
                id: Math.random(),
                type,
                name: c.name,
                x, y,
                radius: c.radius,
                hp: Math.round(c.hp * scale),
                maxHp: Math.round(c.hp * scale),
                atk: Math.round(c.atk * scale),
                speed: c.speed,
                color: c.color,
                gold: c.gold,
                gemChance: c.gemChance,
                isBoss: !!c.isBoss,
                stunTimer: 0,
                burnTimer: 0,
                burnTick: 0,
                attackCd: 1.0 + Math.random(),
                skillCd: 3.4,
                angle: 0
            };
            gameState.enemies.push(enemy);
            if (enemy.isBoss) {
                document.getElementById('bossHudContainer').classList.remove('hidden');
                document.getElementById('bossNameText').textContent = enemy.name;
            }
        }

        function spawnPvpOpponent(remoteData) {
            const pStats = computePlayerStats();
            const keysArr = Object.keys(HEROES);
            const botHeroId = keysArr[Math.floor(Math.random() * keysArr.length)];
            const chosenHero = remoteData ? HEROES[remoteData.heroId || 'kael'] : HEROES[botHeroId];
            const oppX = (gameState.mode === 'pvp_online' && !window.onlinePvp.isHost) ? 350 : 1250;

            const opp = {
                id: 'pvp_opponent',
                type: 'pvp',
                name: remoteData ? `ĐỐI THỦ (${chosenHero.name})` : `BOT AI - ${chosenHero.name}`,
                x: remoteData ? remoteData.x : oppX,
                y: remoteData ? remoteData.y : ARENA_H / 2,
                radius: 22,
                hp: remoteData ? remoteData.maxHp : pStats.maxHp,
                maxHp: remoteData ? remoteData.maxHp : pStats.maxHp,
                atk: remoteData ? remoteData.atk : Math.round(pStats.atk * 0.9),
                speed: remoteData ? remoteData.speed : Math.round(pStats.speed * 0.92),
                color: remoteData?.skinColor || chosenHero.skins[1]?.color || chosenHero.skins[0].color,
                gold: 250,
                gemChance: 1.0,
                isBoss: true,
                stunTimer: 0,
                burnTimer: 0,
                burnTick: 0,
                stealth: false,
                attackCd: 0.6,
                skillCd: 2.5,
                angle: Math.PI
            };
            gameState.enemies.push(opp);
            document.getElementById('bossHudContainer').classList.remove('hidden');
            document.getElementById('bossNameText').textContent = opp.name;
        }

        function applyRemotePvpPacket(data) {
            const opp = gameState.enemies.find(e => e.type === 'pvp');
            if (!opp || !data) return;
            opp.x = data.x; opp.y = data.y; opp.angle = data.angle;
            opp.hp = data.hp; opp.maxHp = data.maxHp;
            opp.stealth = !!data.stealth;
            if (data.actionEvent && data.actionEvent.id !== gameState.lastRemoteEventId) {
                gameState.lastRemoteEventId = data.actionEvent.id;
                const ev = data.actionEvent;
                if (ev.kind === 'shoot') {
                    gameState.projectiles.push({
                        fromPlayer: false, x: ev.x, y: ev.y,
                        vx: Math.cos(ev.angle) * 680, vy: Math.sin(ev.angle) * 680,
                        radius: 7, damage: opp.atk, color: opp.color, life: 1.0
                    });
                } else if (ev.kind === 'aoe') {
                    gameState.zones.push({
                        fromPlayer: false, x: ev.tx, y: ev.ty,
                        radius: 110, damage: opp.atk * 1.4, stun: 1.0,
                        color: opp.color, life: 0.6, triggered: false
                    });
                }
            }
        }

        function getWorldMousePos() {
            const camX = Math.max(0, Math.min(ARENA_W - canvas.width, gameState.player.x - canvas.width / 2));
            const camY = Math.max(0, Math.min(ARENA_H - canvas.height, gameState.player.y - canvas.height / 2));
            return { x: mouse.x + camX, y: mouse.y + camY };
        }

        function applyRingElementOnHit(enemy, baseDmg) {
            const ringId = gameState.player.ringId;
            const ringLv = playerSave.equip.ring || 1;
            const mult = playerSave.itemRarityMult.ring || 1.0;
            const elemDmg = Math.round((baseDmg * 0.35 + ringLv * 12) * mult);

            if (ringId === 'ice') {
                // Đóng băng
                enemy.stunTimer = Math.max(enemy.stunTimer, 1.35);
                spawnParticles(enemy.x, enemy.y, '#38bdf8', 8, 150);
                spawnFloatingText(enemy.x, enemy.y - 26, `❄️ ĐÓNG BĂNG +${elemDmg}`, '#38bdf8', 13);
            } else if (ringId === 'fire') {
                // Lửa thiêu đốt
                enemy.burnTimer = 3.0;
                spawnParticles(enemy.x, enemy.y, '#f97316', 10, 170);
                spawnFloatingText(enemy.x, enemy.y - 26, `🔥 LỬA +${elemDmg}`, '#fb923c', 13);
            } else if (ringId === 'earth') {
                // Đất chấn động & đẩy lùi
                const ang = Math.atan2(enemy.y - gameState.player.y, enemy.x - gameState.player.x);
                if (!enemy.isBoss) {
                    enemy.x = Math.max(enemy.radius, Math.min(ARENA_W - enemy.radius, enemy.x + Math.cos(ang) * 32));
                    enemy.y = Math.max(enemy.radius, Math.min(ARENA_H - enemy.radius, enemy.y + Math.sin(ang) * 32));
                }
                spawnParticles(enemy.x, enemy.y, '#d97706', 10, 160);
                spawnFloatingText(enemy.x, enemy.y - 26, `🪨 ĐẤT +${elemDmg}`, '#fbbf24', 13);
            } else if (ringId === 'lightning') {
                // Điện giật lan mục tiêu gần nhất
                spawnParticles(enemy.x, enemy.y, '#facc15', 10, 190);
                spawnFloatingText(enemy.x, enemy.y - 26, `⚡ ĐIỆN +${elemDmg}`, '#fde047', 13);
                gameState.enemies.forEach(other => {
                    if (other !== enemy && other.hp > 0 && Math.hypot(other.x - enemy.x, other.y - enemy.y) <= 170) {
                        other.hp -= Math.round(elemDmg * 0.75);
                    }
                });
            }
            enemy.hp -= elemDmg;
        }

        function triggerBasicAttack() {
            if (!gameState.active || gameState.paused) return;
            const p = gameState.player;
            if (p.basicCd > 0) return;

            const hero = HEROES[p.heroId];
            const buffMult = p.buffTimer > 0 ? 1.35 : 1.0;
            p.basicCd = hero.attackCooldown / buffMult;

            const isCrit = p.nextCritGuaranteed || (Math.random() < p.critRate);
            p.nextCritGuaranteed = false;
            p.stealthTimer = 0;

            const dmg = Math.round(p.atk * buffMult * (isCrit ? p.critDmg : 1));
            const color = p.skin.color;

            if (p.heroId === 'kael') {
                playSound('slash');
                triggerShake(0.08, 3);
                gameState.projectiles.push({
                    fromPlayer: true,
                    x: p.x + Math.cos(p.angle) * 35, y: p.y + Math.sin(p.angle) * 35,
                    vx: Math.cos(p.angle) * 520, vy: Math.sin(p.angle) * 520,
                    radius: 26, damage: dmg, isCrit, pierce: true, color, life: 0.22
                });
            } else if (p.heroId === 'lyra') {
                playSound('shoot');
                gameState.projectiles.push({
                    fromPlayer: true,
                    x: p.x + Math.cos(p.angle) * 28, y: p.y + Math.sin(p.angle) * 28,
                    vx: Math.cos(p.angle) * 640, vy: Math.sin(p.angle) * 640,
                    radius: 10, damage: dmg, isCrit, pierce: false, color, life: 0.85
                });
            } else {
                playSound('shoot');
                const ang = p.angle + (Math.random() - 0.5) * 0.08;
                gameState.projectiles.push({
                    fromPlayer: true,
                    x: p.x + Math.cos(ang) * 30, y: p.y + Math.sin(ang) * 30,
                    vx: Math.cos(ang) * 820, vy: Math.sin(ang) * 820,
                    radius: 6, damage: dmg, isCrit, pierce: false, color, life: 0.75
                });
            }

            if (gameState.mode === 'pvp_online') {
                p.pendingRemoteEvent = { id: Date.now() + Math.random(), kind: 'shoot', x: p.x, y: p.y, angle: p.angle };
            }
        }

        function useSkill(idx) {
            if (!gameState.active || gameState.paused) return;
            const p = gameState.player;
            if (p.skillCds[idx] > 0) return;

            const hero = HEROES[p.heroId];
            const skill = hero.skills[idx];
            p.skillCds[idx] = skill.cd * (1 - p.cdr);
            p.stealthTimer = 0;

            const wm = getWorldMousePos();
            const tx = Math.max(40, Math.min(ARENA_W - 40, wm.x));
            const ty = Math.max(40, Math.min(ARENA_H - 40, wm.y));
            const color = p.skin.color;

            if (p.heroId === 'kael') {
                if (idx === 0) {
                    playSound('skill');
                    triggerShake(0.15, 6);
                    spawnParticles(p.x, p.y, color, 15, 220);
                    p.x = Math.max(30, Math.min(ARENA_W - 30, p.x + Math.cos(p.angle) * 230));
                    p.y = Math.max(30, Math.min(ARENA_H - 30, p.y + Math.sin(p.angle) * 230));
                    gameState.zones.push({ fromPlayer: true, x: p.x, y: p.y, radius: 105, damage: Math.round(p.atk * 1.9), stun: 1.2, color, life: 0.35, triggered: false });
                } else if (idx === 1) {
                    playSound('skill');
                    p.bladeStormTimer = 3.5;
                    spawnFloatingText(p.x, p.y - 30, 'BÃO KIẾM!', color, 18);
                } else {
                    playSound('ult');
                    triggerShake(0.35, 12);
                    p.buffTimer = 5.0;
                    gameState.zones.push({ fromPlayer: true, x: p.x, y: p.y, radius: 230, damage: Math.round(p.atk * 3.6), stun: 1.6, color: '#facc15', life: 0.65, triggered: false });
                }
            } else if (p.heroId === 'lyra') {
                if (idx === 0) {
                    playSound('skill');
                    gameState.zones.push({ fromPlayer: true, x: tx, y: ty, radius: 125, damage: Math.round(p.atk * 1.85), stun: 2.0, color: '#38bdf8', life: 0.85, triggered: false });
                    if (gameState.mode === 'pvp_online') p.pendingRemoteEvent = { id: Date.now() + Math.random(), kind: 'aoe', tx, ty };
                } else if (idx === 1) {
                    playSound('skill');
                    spawnParticles(p.x, p.y, color, 18, 220);
                    p.x = tx; p.y = ty;
                    p.shieldHp = Math.round(p.maxHp * 0.25);
                    spawnFloatingText(p.x, p.y - 30, `+${p.shieldHp} GIÁP`, '#e879f9', 15);
                } else {
                    playSound('ult');
                    triggerShake(0.4, 14);
                    for (let i = 0; i < 3; i++) {
                        gameState.zones.push({
                            fromPlayer: true,
                            x: tx + (Math.random() - 0.5) * 160,
                            y: ty + (Math.random() - 0.5) * 160,
                            radius: 155, damage: Math.round(p.atk * 1.7), stun: 0.8, color, life: 0.75 + i * 0.2, triggered: false
                        });
                    }
                }
            } else {
                if (idx === 0) {
                    playSound('skill');
                    triggerShake(0.18, 7);
                    gameState.zones.push({ fromPlayer: true, x: tx, y: ty, radius: 130, damage: Math.round(p.atk * 2.1), stun: 1.5, color, life: 0.55, triggered: false });
                    if (gameState.mode === 'pvp_online') p.pendingRemoteEvent = { id: Date.now() + Math.random(), kind: 'aoe', tx, ty };
                } else if (idx === 1) {
                    playSound('skill');
                    p.stealthTimer = 2.6;
                    p.nextCritGuaranteed = true;
                    spawnFloatingText(p.x, p.y - 30, 'TÀNG HÌNH!', color, 16);
                } else {
                    playSound('ult');
                    triggerShake(0.32, 10);
                    for (let i = 0; i < 36; i++) {
                        const ang = (Math.PI * 2 / 36) * i;
                        gameState.projectiles.push({
                            fromPlayer: true, x: p.x + Math.cos(ang) * 24, y: p.y + Math.sin(ang) * 24,
                            vx: Math.cos(ang) * 760, vy: Math.sin(ang) * 760,
                            radius: 7, damage: Math.round(p.atk * 1.45), isCrit: true, pierce: true, color, life: 0.7
                        });
                    }
                }
            }
        }

        function damagePlayer(amount) {
            const p = gameState.player;
            if (p.stealthTimer > 0 && gameState.mode !== 'pvp_online') return;
            if (p.shieldHp > 0) {
                const abs = Math.min(p.shieldHp, amount);
                p.shieldHp -= abs;
                amount -= abs;
            }
            if (amount > 0) {
                p.hp = Math.max(0, p.hp - amount);
                triggerShake(0.12, 5);
                spawnFloatingText(p.x, p.y - 20, `-${amount}`, '#f43f5e', 16);
            }
            if (p.hp <= 0) endMatch(false);
        }

        function damageEnemy(enemy, amount, isCrit = false, stunTime = 0) {
            enemy.hp -= amount;
            if (stunTime > 0) enemy.stunTimer = Math.max(enemy.stunTimer, stunTime);
            applyRingElementOnHit(enemy, amount);
            playSound('hit');
            spawnFloatingText(enemy.x + (Math.random() - 0.5) * 20, enemy.y - enemy.radius - 8, isCrit ? `💥${amount}!` : `${amount}`, isCrit ? '#fbbf24' : '#fff', isCrit ? 18 : 14);
            spawnParticles(enemy.x, enemy.y, enemy.color, isCrit ? 10 : 5, 150);

            if (enemy.hp <= 0) {
                enemy.hp = 0;
                if (enemy.type === 'pvp') {
                    endMatch(true);
                    return;
                }
                gameState.sessionGold += enemy.gold;
                if (Math.random() < enemy.gemChance) {
                    gameState.sessionGems += enemy.isBoss ? 8 : 1;
                }
                spawnParticles(enemy.x, enemy.y, '#fbbf24', enemy.isBoss ? 32 : 12, 230);
            }
        }

        function updateGame(dt) {
            if (!gameState.active || gameState.paused) return;
            const p = gameState.player;
            if (gameState.shakeTime > 0) gameState.shakeTime -= dt;
            if (p.basicCd > 0) p.basicCd -= dt;
            for (let i = 0; i < 3; i++) {
                if (p.skillCds[i] > 0) p.skillCds[i] = Math.max(0, p.skillCds[i] - dt);
            }
            if (p.buffTimer > 0) p.buffTimer -= dt;
            if (p.stealthTimer > 0) p.stealthTimer -= dt;

            if (p.bladeStormTimer > 0) {
                p.bladeStormTimer -= dt;
                p.bladeTick -= dt;
                if (p.bladeTick <= 0) {
                    p.bladeTick = 0.25;
                    gameState.enemies.forEach(e => {
                        if (e.hp > 0 && Math.hypot(e.x - p.x, e.y - p.y) <= 115 + e.radius) {
                            damageEnemy(e, Math.round(p.atk * 0.65), false, 0);
                        }
                    });
                }
            }

            let vx = 0, vy = 0;
            if (keys['KeyW'] || keys['ArrowUp']) vy -= 1;
            if (keys['KeyS'] || keys['ArrowDown']) vy += 1;
            if (keys['KeyA'] || keys['ArrowLeft']) vx -= 1;
            if (keys['KeyD'] || keys['ArrowRight']) vx += 1;
            if (joystick.active) { vx = joystick.dx; vy = joystick.dy; }

            const len = Math.hypot(vx, vy);
            if (len > 0) {
                const spdMult = (p.buffTimer > 0 ? 1.25 : 1) * (p.stealthTimer > 0 ? 1.45 : 1);
                p.x += (vx / Math.max(1, len)) * p.speed * spdMult * dt;
                p.y += (vy / Math.max(1, len)) * p.speed * spdMult * dt;
            }
            p.x = Math.max(p.radius, Math.min(ARENA_W - p.radius, p.x));
            p.y = Math.max(p.radius, Math.min(ARENA_H - p.radius, p.y));

            const wm = getWorldMousePos();
            p.angle = Math.atan2(wm.y - p.y, wm.x - p.x);
            if (mouse.down) triggerBasicAttack();

            for (let i = gameState.zones.length - 1; i >= 0; i--) {
                const z = gameState.zones[i];
                if (!z.triggered) {
                    z.triggered = true;
                    if (z.fromPlayer) {
                        gameState.enemies.forEach(e => {
                            if (e.hp > 0 && Math.hypot(e.x - z.x, e.y - z.y) <= z.radius + e.radius) {
                                damageEnemy(e, z.damage, true, z.stun || 0);
                            }
                        });
                    } else if (Math.hypot(p.x - z.x, p.y - z.y) <= z.radius + p.radius) {
                        damagePlayer(Math.round(z.damage));
                    }
                }
                z.life -= dt;
                if (z.life <= 0) gameState.zones.splice(i, 1);
            }

            for (let i = gameState.projectiles.length - 1; i >= 0; i--) {
                const proj = gameState.projectiles[i];
                proj.x += proj.vx * dt;
                proj.y += proj.vy * dt;
                proj.life -= dt;
                if (proj.fromPlayer) {
                    for (const e of gameState.enemies) {
                        if (e.hp > 0 && Math.hypot(e.x - proj.x, e.y - proj.y) <= proj.radius + e.radius) {
                            damageEnemy(e, proj.damage, proj.isCrit, 0);
                            if (!proj.pierce) { proj.life = 0; break; }
                        }
                    }
                } else if (Math.hypot(p.x - proj.x, p.y - proj.y) <= proj.radius + p.radius) {
                    damagePlayer(proj.damage);
                    proj.life = 0;
                }
                if (proj.life <= 0 || proj.x < 0 || proj.x > ARENA_W || proj.y < 0 || proj.y > ARENA_H) {
                    gameState.projectiles.splice(i, 1);
                }
            }

            for (let i = gameState.enemies.length - 1; i >= 0; i--) {
                const e = gameState.enemies[i];
                if (e.hp <= 0) { gameState.enemies.splice(i, 1); continue; }
                if (e.burnTimer > 0) {
                    e.burnTimer -= dt;
                    e.burnTick -= dt;
                    if (e.burnTick <= 0) {
                        e.burnTick = 0.5;
                        e.hp -= Math.max(8, Math.round(p.atk * 0.25));
                    }
                }
                if (e.type === 'pvp' && gameState.mode === 'pvp_online') continue;
                if (e.stunTimer > 0) { e.stunTimer -= dt; continue; }

                const dx = p.x - e.x, dy = p.y - e.y;
                const dist = Math.hypot(dx, dy);
                e.angle = Math.atan2(dy, dx);

                if (p.stealthTimer <= 0) {
                    if (e.type === 'ranged') {
                        if (dist > 340) { e.x += (dx / dist) * e.speed * dt; e.y += (dy / dist) * e.speed * dt; }
                        e.attackCd -= dt;
                        if (e.attackCd <= 0) {
                            e.attackCd = 1.6;
                            gameState.projectiles.push({ fromPlayer: false, x: e.x, y: e.y, vx: Math.cos(e.angle) * 420, vy: Math.sin(e.angle) * 420, radius: 7, damage: e.atk, color: e.color, life: 1.5 });
                        }
                    } else if (e.type === 'bomber') {
                        e.x += (dx / dist) * e.speed * dt; e.y += (dy / dist) * e.speed * dt;
                        if (dist <= e.radius + p.radius + 12) {
                            damagePlayer(e.atk);
                            spawnParticles(e.x, e.y, '#fb923c', 20, 240);
                            e.hp = 0;
                        }
                    } else if (e.type === 'pvp') {
                        if (dist > 180) { e.x += (dx / dist) * e.speed * dt; e.y += (dy / dist) * e.speed * dt; }
                        e.attackCd -= dt;
                        if (e.attackCd <= 0) {
                            e.attackCd = 0.58;
                            gameState.projectiles.push({ fromPlayer: false, x: e.x + Math.cos(e.angle) * 26, y: e.y + Math.sin(e.angle) * 26, vx: Math.cos(e.angle) * 620, vy: Math.sin(e.angle) * 620, radius: 8, damage: e.atk, color: e.color, life: 0.9 });
                        }
                    } else {
                        if (dist > e.radius + p.radius - 4) { e.x += (dx / dist) * e.speed * dt; e.y += (dy / dist) * e.speed * dt; }
                        else {
                            e.attackCd -= dt;
                            if (e.attackCd <= 0) { e.attackCd = 0.95; damagePlayer(e.atk); }
                        }
                        if (e.isBoss) {
                            e.skillCd -= dt;
                            if (e.skillCd <= 0) {
                                e.skillCd = 3.5;
                                const bullets = e.type === 'main_boss' ? 16 : 10;
                                for (let b = 0; b < bullets; b++) {
                                    const ang = e.angle + (Math.PI * 2 / bullets) * b;
                                    gameState.projectiles.push({ fromPlayer: false, x: e.x, y: e.y, vx: Math.cos(ang) * 380, vy: Math.sin(ang) * 380, radius: 8, damage: Math.round(e.atk * 0.8), color: e.color, life: 2.0 });
                                }
                            }
                        }
                    }
                }
                e.x = Math.max(e.radius, Math.min(ARENA_W - e.radius, e.x));
                e.y = Math.max(e.radius, Math.min(ARENA_H - e.radius, e.y));
            }

            for (let i = gameState.particles.length - 1; i >= 0; i--) {
                const pt = gameState.particles[i];
                pt.x += pt.vx * dt; pt.y += pt.vy * dt; pt.life -= dt;
                if (pt.life <= 0) gameState.particles.splice(i, 1);
            }
            for (let i = gameState.floatingTexts.length - 1; i >= 0; i--) {
                const ft = gameState.floatingTexts[i];
                ft.y += ft.vy * dt; ft.life -= dt;
                if (ft.life <= 0) gameState.floatingTexts.splice(i, 1);
            }

            if (gameState.mode === 'pvp_online' && window.onlinePvp.roomCode) {
                window.syncOnlineState(window.onlinePvp.roomCode, window.onlinePvp.isHost, {
                    heroId: p.heroId, skinColor: p.skin.color,
                    x: Math.round(p.x), y: Math.round(p.y), angle: Number(p.angle.toFixed(2)),
                    hp: p.hp, maxHp: p.maxHp, atk: p.atk, speed: p.speed,
                    stealth: p.stealthTimer > 0, actionEvent: p.pendingRemoteEvent
                });
                p.pendingRemoteEvent = null;
            }

            if ((gameState.mode === 'story' || gameState.mode === 'endless') && gameState.enemies.length === 0) {
                if (gameState.mode === 'story' && gameState.wave >= 10) {
                    playerSave.storyMaxWave = 10;
                    showStoryDialogue('victory');
                    endMatch(true);
                    return;
                }
                if (gameState.mode === 'story') playerSave.storyMaxWave = Math.max(playerSave.storyMaxWave, gameState.wave);
                else playerSave.endlessMaxWave = Math.max(playerSave.endlessMaxWave, gameState.wave);
                writeSaveData();

                p.hp = Math.min(p.maxHp, p.hp + Math.round(p.maxHp * 0.15));
                gameState.sessionGems += 2;
                spawnFloatingText(p.x, p.y - 35, 'QUA WAVE! +2 💠', '#38bdf8', 18);
                setupWave(gameState.wave + 1);
            }

            updateHudUI();
        }

        function updateHudUI() {
            const p = gameState.player;
            document.getElementById('hudHpText').textContent = `${Math.ceil(p.hp)} / ${p.maxHp}`;
            document.getElementById('hudHpBar').style.width = `${Math.max(0, (p.hp / p.maxHp) * 100)}%`;
            document.getElementById('hudEnemyCount').textContent = `Địch còn lại: ${gameState.enemies.length}`;
            document.getElementById('hudSessionGold').textContent = gameState.sessionGold;
            document.getElementById('hudSessionGems').textContent = gameState.sessionGems;

            for (let i = 0; i < 3; i++) {
                const el = document.getElementById(`cdOverlay${i}`);
                if (p.skillCds[i] > 0) {
                    el.classList.remove('hidden');
                    el.textContent = p.skillCds[i].toFixed(1);
                } else {
                    el.classList.add('hidden');
                }
            }

            const boss = gameState.enemies.find(e => e.isBoss);
            if (boss) {
                document.getElementById('bossHpText').textContent = `${Math.ceil(boss.hp)} / ${boss.maxHp}`;
                document.getElementById('bossHpBar').style.width = `${Math.max(0, (boss.hp / boss.maxHp) * 100)}%`;
            }
        }

        function drawCharacterSprite(x, y, radius, angle, mainColor, trimColor, isBoss = false, isNpc = false) {
            ctx.save();
            ctx.translate(x, y);

            // Áo choàng / thân trang phục
            ctx.beginPath();
            ctx.arc(0, 0, radius, 0, Math.PI * 2);
            ctx.fillStyle = mainColor;
            ctx.fill();
            ctx.lineWidth = isBoss ? 4 : 2.5;
            ctx.strokeStyle = trimColor;
            ctx.stroke();

            // Mũ / vương miện / mũ giáp theo hướng nhìn
            ctx.rotate(angle);
            ctx.fillStyle = trimColor;
            ctx.beginPath();
            ctx.moveTo(radius + 6, 0);
            ctx.lineTo(radius - 6, -8);
            ctx.lineTo(radius - 6, 8);
            ctx.closePath();
            ctx.fill();

            if (isBoss) {
                // Gai vai cho Boss phụ & Boss chính
                ctx.fillStyle = '#fef08a';
                ctx.fillRect(-8, -radius - 6, 16, 6);
                ctx.fillRect(-8, radius, 16, 6);
            }
            ctx.restore();

            if (isNpc) {
                ctx.fillStyle = '#fde047';
                ctx.font = 'bold 11px Inter';
                ctx.textAlign = 'center';
                ctx.fillText('NPC MOREN', x, y - radius - 10);
            }
        }

        function renderGame() {
            ctx.fillStyle = '#050814';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            if (!gameState.active || !gameState.player) {
                drawCyberGrid(0, 0, canvas.width, canvas.height);
                return;
            }

            const p = gameState.player;
            let camX = Math.max(0, Math.min(ARENA_W - canvas.width, p.x - canvas.width / 2));
            let camY = Math.max(0, Math.min(ARENA_H - canvas.height, p.y - canvas.height / 2));
            if (gameState.shakeTime > 0) {
                camX += (Math.random() - 0.5) * gameState.shakeIntensity * 2;
                camY += (Math.random() - 0.5) * gameState.shakeIntensity * 2;
            }

            ctx.save();
            ctx.translate(-camX, -camY);
            drawCyberGrid(0, 0, ARENA_W, ARENA_H);

            ctx.strokeStyle = '#6366f1';
            ctx.lineWidth = 4;
            ctx.strokeRect(2, 2, ARENA_W - 4, ARENA_H - 4);

            // Skin NPC
            if (gameState.npc) {
                drawCharacterSprite(gameState.npc.x, gameState.npc.y, gameState.npc.radius, 0.4, gameState.npc.robeColor, gameState.npc.trimColor, false, true);
            }

            // Vùng kỹ năng
            gameState.zones.forEach(z => {
                ctx.save();
                ctx.beginPath();
                ctx.arc(z.x, z.y, z.radius, 0, Math.PI * 2);
                ctx.fillStyle = z.color + '33';
                ctx.fill();
                ctx.lineWidth = 2.5;
                ctx.strokeStyle = z.color;
                ctx.stroke();
                ctx.restore();
            });

            // Bão kiếm
            if (p.bladeStormTimer > 0) {
                ctx.save();
                ctx.translate(p.x, p.y);
                ctx.rotate(Date.now() * 0.012);
                ctx.strokeStyle = p.skin.color;
                ctx.lineWidth = 4;
                ctx.beginPath();
                ctx.arc(0, 0, 105, 0, Math.PI * 1.6);
                ctx.stroke();
                ctx.restore();
            }

            // Kẻ địch & Boss (có skin/tạo hình riêng)
            gameState.enemies.forEach(e => {
                if (e.stealth) return;
                const trim = e.type === 'main_boss' ? '#facc15' : (e.type === 'sub_boss' ? '#fef08a' : '#ffffff');
                drawCharacterSprite(e.x, e.y, e.radius, e.angle, e.stunTimer > 0 ? '#38bdf8' : e.color, trim, e.isBoss, false);

                if (!e.isBoss) {
                    const bw = e.radius * 2.2;
                    ctx.fillStyle = '#0f172a';
                    ctx.fillRect(e.x - bw / 2, e.y - e.radius - 12, bw, 5);
                    ctx.fillStyle = '#f43f5e';
                    ctx.fillRect(e.x - bw / 2, e.y - e.radius - 12, bw * Math.max(0, e.hp / e.maxHp), 5);
                }
            });

            // Người chơi (theo skin đã chọn)
            ctx.save();
            ctx.globalAlpha = p.stealthTimer > 0 ? 0.42 : 1.0;
            drawCharacterSprite(p.x, p.y, p.radius, p.angle, p.skin.color, p.skin.visor, false, false);
            ctx.restore();

            // Đạn
            gameState.projectiles.forEach(proj => {
                ctx.save();
                ctx.beginPath();
                ctx.arc(proj.x, proj.y, proj.radius, 0, Math.PI * 2);
                ctx.fillStyle = proj.color;
                ctx.shadowColor = proj.color;
                ctx.shadowBlur = 10;
                ctx.fill();
                ctx.restore();
            });

            // Hạt hiệu ứng
            gameState.particles.forEach(pt => {
                ctx.save();
                ctx.globalAlpha = Math.max(0, pt.life / pt.maxLife);
                ctx.fillStyle = pt.color;
                ctx.beginPath();
                ctx.arc(pt.x, pt.y, pt.size, 0, Math.PI * 2);
                ctx.fill();
                ctx.restore();
            });

            // Chữ bay lên
            gameState.floatingTexts.forEach(ft => {
                ctx.save();
                ctx.globalAlpha = Math.max(0, ft.life / ft.maxLife);
                ctx.font = `bold ${ft.size}px 'Chakra Petch', sans-serif`;
                ctx.textAlign = 'center';
                ctx.fillStyle = ft.color;
                ctx.strokeStyle = '#020617';
                ctx.lineWidth = 3;
                ctx.strokeText(ft.text, ft.x, ft.y);
                ctx.fillText(ft.text, ft.x, ft.y);
                ctx.restore();
            });

            ctx.restore();
        }

        function drawCyberGrid(x, y, w, h) {
            const step = 80;
            ctx.strokeStyle = 'rgba(30, 41, 59, 0.55)';
            ctx.lineWidth = 1;
            ctx.beginPath();
            for (let gx = x; gx <= x + w; gx += step) { ctx.moveTo(gx, y); ctx.lineTo(gx, y + h); }
            for (let gy = y; gy <= y + h; gy += step) { ctx.moveTo(x, gy); ctx.lineTo(x + w, gy); }
            ctx.stroke();
        }

        function endMatch(isVictory) {
            if (!gameState.active) return;
            gameState.active = false;

            if (isVictory) {
                gameState.sessionGold += gameState.mode === 'story' ? 500 : 300;
                gameState.sessionGems += gameState.mode === 'story' ? 12 : 6;
            }
            playerSave.gold += gameState.sessionGold;
            playerSave.gems += gameState.sessionGems;
            writeSaveData();

            if (window.onlinePvp.roomCode) {
                window.cleanupOnlineRoom(window.onlinePvp.roomCode);
                window.onlinePvp.roomCode = null;
            }

            document.getElementById('gameHud').classList.add('hidden');
            document.getElementById('storyDialogueBox').classList.add('hidden');
            document.getElementById('resultModal').classList.remove('hidden');

            const badge = document.getElementById('resultBadge');
            const title = document.getElementById('resultTitle');
            const desc = document.getElementById('resultDesc');

            if (isVictory) {
                badge.className = 'inline-block px-3 py-1 rounded-full text-xs font-cyber font-bold uppercase mb-2 bg-emerald-500/20 text-emerald-300';
                badge.textContent = 'HOÀN THÀNH';
                title.textContent = 'CHIẾN THẮNG!';
                title.className = 'font-cyber text-3xl font-bold text-emerald-400 mb-2';
                desc.textContent = 'Bạn đã giành chiến thắng trong Chrono Vanguard!';
            } else {
                badge.className = 'inline-block px-3 py-1 rounded-full text-xs font-cyber font-bold uppercase mb-2 bg-rose-500/20 text-rose-300';
                badge.textContent = 'THẤT BẠI';
                title.textContent = 'GỤC NGÃ';
                title.className = 'font-cyber text-3xl font-bold text-rose-400 mb-2';
                desc.textContent = `Dừng lại ở Wave ${gameState.wave}. Hãy nâng cấp trang bị, quay Gacha hoặc nhập Code!`;
            }

            document.getElementById('rewardGold').textContent = gameState.sessionGold;
            document.getElementById('rewardGems').textContent = gameState.sessionGems;
        }

        function quitMatch() { endMatch(false); }

        function returnToLobby() {
            document.getElementById('resultModal').classList.add('hidden');
            document.getElementById('lobbyScreen').classList.remove('hidden');
            renderLobby();
        }

        let lastFrameTime = performance.now();
        function mainLoop(now) {
            const dt = Math.min(0.05, (now - lastFrameTime) / 1000);
            lastFrameTime = now;
            updateGame(dt);
            renderGame();
            requestAnimationFrame(mainLoop);
        }

        window.onload = () => {
            loadSaveData();
            renderLobby();
            requestAnimationFrame(mainLoop);
        };
    </script>
</body>
</html>
