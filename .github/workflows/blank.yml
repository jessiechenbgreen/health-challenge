<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>健康帶回家 - 30天律動挑戰</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700&display=swap');
        body {
            font-family: 'Noto Sans TC', sans-serif;
            background-color: #f3f4f6;
        }
        .line-green { background-color: #06C755; }
        .line-text { color: #06C755; }
        .progress-ring { transition: stroke-dashoffset 0.35s; transform: rotate(-90deg); transform-origin: 50% 50%; }
    </style>
</head>
<body class="max-w-md mx-auto shadow-2xl min-h-screen bg-white">

    <!-- 頂部導航 -->
    <header class="line-green text-white p-4 sticky top-0 z-10 flex justify-between items-center">
        <h1 class="font-bold text-lg">健康帶回家挑戰</h1>
        <div class="flex gap-3">
            <button onclick="switchTab('admin')" class="text-sm bg-white/20 px-2 py-1 rounded">管理端</button>
            <i class="fas fa-bell"></i>
        </div>
    </header>

    <!-- 主要內容區 -->
    <main id="app-content" class="p-4 pb-24">
        <!-- 狀態進度卡片 -->
        <div id="user-dashboard" class="bg-white rounded-2xl shadow-md p-6 mb-6 border border-gray-100">
            <div class="flex justify-between items-center mb-4">
                <div>
                    <h2 class="text-gray-500 text-sm">您的挑戰進度</h2>
                    <p class="text-2xl font-bold text-gray-800"><span id="count-display">0</span> / 20 次</p>
                </div>
                <div class="relative w-16 h-16">
                    <svg class="w-16 h-16">
                        <circle class="text-gray-200" stroke-width="4" stroke="currentColor" fill="transparent" r="28" cx="32" cy="32"/>
                        <circle id="progress-circle" class="line-text" stroke-width="4" stroke-dasharray="175.9" stroke-dashoffset="175.9" stroke-linecap="round" stroke="currentColor" fill="transparent" r="28" cx="32" cy="32"/>
                    </svg>
                    <span class="absolute inset-0 flex items-center justify-center text-xs font-bold" id="percent-display">0%</span>
                </div>
            </div>
            <div class="w-full bg-gray-100 h-2 rounded-full overflow-hidden">
                <div id="progress-bar" class="line-green h-full transition-all duration-500" style="width: 0%"></div>
            </div>
            <p class="text-xs text-gray-400 mt-2 italic">* 距離挑戰結束還有 <span id="days-left">30</span> 天</p>
        </div>

        <!-- 互動區 -->
        <div id="checkin-section">
            <div id="timer-card" class="hidden bg-gray-50 rounded-xl p-8 text-center border-2 border-dashed border-green-300 mb-6">
                <h3 class="text-lg font-medium mb-4">律動訓練中...</h3>
                <div class="text-4xl font-mono font-bold line-text mb-4" id="timer-display">15:00</div>
                <p class="text-sm text-gray-500 mb-6">請保持律動機運作，時間結束後即可打卡</p>
                <div class="w-full bg-gray-200 h-1 mb-6">
                    <div id="timer-progress" class="line-green h-1 w-0 transition-all"></div>
                </div>
            </div>

            <button id="start-btn" onclick="startTraining()" class="w-full line-green text-white rounded-xl py-4 font-bold text-lg shadow-lg active:scale-95 transition-transform mb-4">
                <i class="fas fa-play mr-2"></i> 開始今日訓練
            </button>

            <button id="submit-btn" disabled class="w-full bg-gray-300 text-white rounded-xl py-4 font-bold text-lg cursor-not-allowed mb-4 hidden">
                完成並上傳照片
            </button>

            <!-- 規則說明 -->
            <div class="bg-blue-50 p-4 rounded-xl border border-blue-100">
                <h4 class="text-blue-800 font-bold text-sm mb-2"><i class="fas fa-info-circle mr-1"></i> 活動要點</h4>
                <ul class="text-xs text-blue-700 space-y-1">
                    <li>• 安裝後 30 天內需完成 20 次訓練。</li>
                    <li>• 每次訓練需滿 15 分鐘。</li>
                    <li>• 每日僅計算一次有效訓練。</li>
                    <li>• 申請退費需負擔 $5,000 物流整新費。</li>
                </ul>
            </div>
        </div>

        <!-- 管理端視圖 (隱藏) -->
        <div id="admin-section" class="hidden">
            <h2 class="font-bold mb-4">後台數據模擬</h2>
            <div class="space-y-4">
                <div class="bg-gray-800 text-white p-4 rounded-lg text-xs font-mono">
                    <pre id="data-log">初始化數據...</pre>
                </div>
                <button onclick="resetData()" class="w-full border border-red-500 text-red-500 py-2 rounded">重置所有資料</button>
                <button onclick="switchTab('user')" class="w-full bg-gray-200 py-2 rounded">返回用戶介面</button>
            </div>
        </div>
    </main>

    <!-- 下方選單模擬 -->
    <nav class="fixed bottom-0 max-w-md w-full bg-white border-t flex justify-around py-3">
        <div onclick="switchTab('user')" class="text-center flex-1 cursor-pointer line-text">
            <i class="fas fa-home block text-xl"></i>
            <span class="text-[10px]">首頁</span>
        </div>
        <div onclick="showHistory()" class="text-center flex-1 cursor-pointer text-gray-400">
            <i class="fas fa-history block text-xl"></i>
            <span class="text-[10px]">進度紀錄</span>
        </div>
        <div onclick="showRefund()" class="text-center flex-1 cursor-pointer text-gray-400">
            <i class="fas fa-undo block text-xl"></i>
            <span class="text-[10px]">退費申請</span>
        </div>
    </nav>

    <!-- 彈窗 -->
    <div id="modal" class="fixed inset-0 bg-black/50 hidden z-50 flex items-center justify-center p-6">
        <div class="bg-white rounded-2xl w-full max-w-xs p-6 text-center">
            <div id="modal-icon" class="text-5xl mb-4 text-green-500">
                <i class="fas fa-check-circle"></i>
            </div>
            <h3 id="modal-title" class="text-xl font-bold mb-2">打卡成功</h3>
            <p id="modal-body" class="text-gray-600 mb-6 text-sm">恭喜！您已完成今日訓練。</p>
            <button onclick="closeModal()" class="w-full line-green text-white py-3 rounded-xl font-bold">確定</button>
        </div>
    </div>

    <script>
        // 狀態管理
        let state = {
            count: 0,
            daysLeft: 30,
            lastCheckIn: null,
            isTraining: false,
            logs: []
        };

        // 初始化
        window.onload = () => {
            const saved = localStorage.getItem('health_challenge_state');
            if (saved) {
                state = JSON.parse(saved);
            }
            updateUI();
        };

        function updateUI() {
            document.getElementById('count-display').innerText = state.count;
            document.getElementById('days-left').innerText = state.daysLeft;
            
            const progress = (state.count / 20) * 100;
            document.getElementById('progress-bar').style.width = `${Math.min(progress, 100)}%`;
            document.getElementById('percent-display').innerText = `${Math.round(Math.min(progress, 100))}%`;
            
            // 圓形進度條
            const offset = 175.9 - (175.9 * Math.min(progress, 100)) / 100;
            document.getElementById('progress-circle').style.strokeDashoffset = offset;

            // 管理端日誌
            document.getElementById('data-log').innerText = JSON.stringify(state, null, 2);
        }

        function startTraining() {
            // 檢查今日是否已打卡 (模擬)
            const today = new Date().toDateString();
            if (state.lastCheckIn === today) {
                showModal("今天已經打過卡囉！", "每天限打卡一次，請明天再繼續加油。", "fa-exclamation-circle", "text-orange-500");
                return;
            }

            state.isTraining = true;
            document.getElementById('start-btn').classList.add('hidden');
            document.getElementById('timer-card').classList.remove('hidden');
            
            // 模擬計時 (展示用縮短為 10 秒)
            let seconds = 10; 
            const timerDisplay = document.getElementById('timer-display');
            const timerProgress = document.getElementById('timer-progress');
            
            const interval = setInterval(() => {
                seconds--;
                const mins = Math.floor(seconds / 60);
                const secs = seconds % 60;
                timerDisplay.innerText = `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`;
                timerProgress.style.width = `${((10 - seconds) / 10) * 100}%`;

                if (seconds <= 0) {
                    clearInterval(interval);
                    finishTraining();
                }
            }, 1000);
        }

        function finishTraining() {
            document.getElementById('timer-card').innerHTML = `
                <div class="text-green-500 text-5xl mb-2"><i class="fas fa-camera"></i></div>
                <p class="font-bold mb-4">訓練完成！請拍照上傳</p>
                <input type="file" id="photo-upload" accept="image/*" class="hidden" onchange="processUpload()">
                <label for="photo-upload" class="bg-gray-800 text-white px-6 py-2 rounded-full cursor-pointer">選擇照片</label>
            `;
        }

        function processUpload() {
            state.count++;
            state.lastCheckIn = new Date().toDateString();
            state.logs.push({
                date: new Date().toLocaleString(),
                type: '訓練打卡'
            });
            save();
            
            showModal("打卡成功！", `這是您的第 ${state.count} 次訓練。持續維持健康！`, "fa-check-circle", "text-green-500");
            
            // 恢復介面
            setTimeout(() => {
                document.getElementById('start-btn').classList.remove('hidden');
                document.getElementById('timer-card').classList.add('hidden');
                // 重置計時卡片內容以便下次使用
                document.getElementById('timer-card').innerHTML = `
                    <h3 class="text-lg font-medium mb-4">律動訓練中...</h3>
                    <div class="text-4xl font-mono font-bold line-text mb-4" id="timer-display">15:00</div>
                    <p class="text-sm text-gray-500 mb-6">請保持律動機運作，時間結束後即可打卡</p>
                    <div class="w-full bg-gray-200 h-1 mb-6">
                        <div id="timer-progress" class="line-green h-1 w-0 transition-all"></div>
                    </div>
                `;
                updateUI();
            }, 500);
        }

        function showRefund() {
            if (state.count >= 20) {
                showModal("符合退費資格", "您已完成 20 次訓練，若感無感可申請退費。注意：需扣除 $5,000 整新費。", "fa-info-circle", "text-blue-500");
            } else {
                showModal("不符退費資格", `您目前僅完成 ${state.count} 次，需達 20 次方可申請無感退費。`, "fa-times-circle", "text-red-500");
            }
        }

        function switchTab(tab) {
            if (tab === 'admin') {
                document.getElementById('user-dashboard').classList.add('hidden');
                document.getElementById('checkin-section').classList.add('hidden');
                document.getElementById('admin-section').classList.remove('hidden');
            } else {
                document.getElementById('user-dashboard').classList.remove('hidden');
                document.getElementById('checkin-section').classList.remove('hidden');
                document.getElementById('admin-section').classList.add('hidden');
            }
        }

        function showModal(title, body, icon, iconColor) {
            document.getElementById('modal-title').innerText = title;
            document.getElementById('modal-body').innerText = body;
            const iconEl = document.getElementById('modal-icon');
            iconEl.innerHTML = `<i class="fas ${icon}"></i>`;
            iconEl.className = `text-5xl mb-4 ${iconColor}`;
            document.getElementById('modal').classList.remove('hidden');
        }

        function closeModal() {
            document.getElementById('modal').classList.add('hidden');
        }

        function save() {
            localStorage.setItem('health_challenge_state', JSON.stringify(state));
        }

        function resetData() {
            if(confirm('確定要清除所有進度嗎？')) {
                localStorage.removeItem('health_challenge_state');
                location.reload();
            }
        }
    </script>
</body>
</html>
