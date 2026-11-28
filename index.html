<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>تحدي الفجر | My Best Friend</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700;900&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --bg-black: #0a0a0a;
            --card-dark: #141414;
            --gold: #d4af37;
            --gold-light: #f3e5ab;
            --white: #ffffff;
            --gray: #555555;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Cairo', sans-serif;
        }

        body {
            background-color: var(--bg-black);
            color: var(--white);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        /* شاشة الباسورد */
        #login-screen {
            position: fixed;
            inset: 0;
            background: var(--bg-black);
            z-index: 1000;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .login-box {
            background: var(--card-dark);
            border: 2px solid var(--gold);
            padding: 30px;
            border-radius: 15px;
            text-align: center;
            width: 100%;
            max-width: 350px;
            box-shadow: 0 0 25px rgba(212, 175, 55, 0.2);
        }

        .login-box h2 {
            color: var(--gold);
            margin-bottom: 20px;
        }

        .login-box input {
            width: 100%;
            padding: 12px;
            border-radius: 8px;
            border: 1px solid var(--gold);
            background: #000;
            color: var(--white);
            text-align: center;
            font-size: 16px;
            margin-bottom: 15px;
        }

        .btn-gold {
            background: linear-gradient(45deg, #b8860b, var(--gold));
            color: #000;
            font-weight: bold;
            border: none;
            padding: 10px 25px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 16px;
            transition: 0.3s;
        }

        .btn-gold:hover {
            transform: scale(1.03);
            box-shadow: 0 0 15px rgba(212, 175, 55, 0.5);
        }

        /* الهيدر */
        header {
            width: 100%;
            max-width: 900px;
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #222;
        }

        .fajr-timer {
            font-size: 14px;
            color: var(--gold-light);
        }

        .settings-btn {
            background: transparent;
            border: 1px solid var(--gold);
            color: var(--gold);
            padding: 6px 12px;
            border-radius: 8px;
            cursor: pointer;
        }

        /* التقسيمة الرئيسية */
        .arena {
            display: flex;
            width: 100%;
            max-width: 900px;
            flex: 1;
            margin: 20px auto;
            position: relative;
            padding: 0 10px;
        }

        /* الخط الفاصل في النص */
        .arena::after {
            content: '';
            position: absolute;
            top: 10px;
            bottom: 10px;
            left: 50%;
            width: 2px;
            background: linear-gradient(to bottom, transparent, var(--gold), transparent);
            transform: translateX(-50%);
        }

        .player-col {
            width: 50%;
            padding: 15px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        /* منطقة الصورة والتاج والكأس */
        .avatar-wrapper {
            position: relative;
            width: 110px;
            height: 110px;
            margin-top: 25px;
            margin-bottom: 10px;
        }

        .avatar {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            object-fit: cover;
            border: 3px solid var(--gold);
            background: #222;
        }

        .badge-crown {
            position: absolute;
            top: -28px;
            left: 50%;
            transform: translateX(-50%);
            color: var(--gold);
            font-size: 26px;
            filter: drop-shadow(0 0 8px rgba(212, 175, 55, 0.8));
            display: none;
        }

        .badge-trophy {
            position: absolute;
            bottom: -5px;
            right: -10px;
            background: var(--bg-black);
            border: 2px solid var(--gold);
            color: var(--gold);
            width: 36px;
            height: 36px;
            border-radius: 50%;
            display: none;
            justify-content: center;
            align-items: center;
            font-size: 16px;
        }

        .star-title {
            background: rgba(212, 175, 55, 0.15);
            border: 1px solid var(--gold);
            color: var(--gold);
            padding: 2px 12px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: bold;
            margin-bottom: 5px;
            display: none;
        }

        .is-winner .badge-crown,
        .is-winner .star-title {
            display: block;
        }
        .is-winner .badge-trophy {
            display: flex;
        }

        .player-name {
            font-size: 20px;
            font-weight: 900;
            color: var(--white);
            margin-bottom: 5px;
        }

        .stats-bar {
            display: flex;
            gap: 10px;
            font-size: 11px;
            color: #aaa;
            margin-bottom: 20px;
            background: var(--card-dark);
            padding: 5px 10px;
            border-radius: 8px;
            border: 1px solid #222;
        }

        .stats-bar span b {
            color: var(--gold);
        }

        /* قائمة الأيام */
        .days-list {
            width: 100%;
            max-width: 260px;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .day-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: var(--card-dark);
            padding: 10px 15px;
            border-radius: 10px;
            border: 1px solid #252525;
            transition: 0.2s;
        }

        .day-item.active-day {
            border-color: var(--gold);
            box-shadow: 0 0 10px rgba(212, 175, 55, 0.15);
        }

        .day-item.locked {
            opacity: 0.55;
        }

        .day-name {
            font-weight: bold;
            font-size: 15px;
        }

        /* مربع التصويت */
        .checkbox-btn {
            width: 28px;
            height: 28px;
            border-radius: 6px;
            border: 2px solid var(--gold);
            background: transparent;
            color: #000;
            display: flex;
            justify-content: center;
            align-items: center;
            cursor: pointer;
            font-size: 16px;
        }

        .checkbox-btn.checked {
            background: var(--gold);
            color: #000;
        }

        .checkbox-btn:disabled {
            border-color: var(--gray);
            cursor: not-allowed;
        }

        .checkbox-btn.checked:disabled {
            background: #8a7324;
            border-color: #8a7324;
        }

        /* نافذة الإعدادات */
        .modal {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(0,0,0,0.85);
            z-index: 900;
            justify-content: center;
            align-items: center;
            padding: 15px;
        }

        .modal-content {
            background: var(--card-dark);
            border: 1px solid var(--gold);
            border-radius: 15px;
            padding: 20px;
            width: 100%;
            max-width: 420px;
            max-height: 90vh;
            overflow-y: auto;
        }

        .modal-content h3 {
            color: var(--gold);
            margin-bottom: 15px;
            border-bottom: 1px solid #333;
            padding-bottom: 8px;
        }

        .form-group {
            margin-bottom: 12px;
        }

        .form-group label {
            display: block;
            font-size: 13px;
            color: var(--gold-light);
            margin-bottom: 4px;
        }

        .form-group input {
            width: 100%;
            padding: 8px;
            border-radius: 6px;
            border: 1px solid #444;
            background: #000;
            color: #fff;
        }

        @media (max-width: 600px) {
            .player-col { padding: 8px; }
            .avatar-wrapper { width: 85px; height: 85px; }
            .stats-bar { flex-direction: column; gap: 2px; text-align: center; }
        }
    </style>
</head>
<body>

    <!-- شاشة القفل -->
    <div id="login-screen">
        <div class="login-box">
            <i class="fa-solid fa-mosque" style="font-size: 40px; color: var(--gold); margin-bottom: 10px;"></i>
            <h2>تحدي صلاة الفجر</h2>
            <p style="font-size: 13px; color: #aaa; margin-bottom: 15px;">اكتب كلمة السر للدخول</p>
            <input type="password" id="pass-input" placeholder="Password..." onkeydown="if(event.key==='Enter') checkPassword()">
            <button class="btn-gold" onclick="checkPassword()">دخول</button>
            <p id="pass-error" style="color: #ff4d4d; font-size: 13px; margin-top: 10px; display: none;">كلمة السر غلط!</p>
        </div>
    </div>

    <!-- الهيدر -->
    <header>
        <div class="fajr-timer">
            <i class="fa-regular fa-clock"></i> الفجر: <b id="display-fajr-time">05:00</b> | 
            <span id="status-text" style="color: var(--gold);">جاري التحميل...</span>
        </div>
        <button class="settings-btn" onclick="openSettings()"><i class="fa-solid fa-gear"></i> الإعدادات والصور</button>
    </header>

    <!-- ساحة التحدي (مقسومة نصين) -->
    <div class="arena">
        <!-- النص اليمين (إنت) -->
        <div class="player-col" id="col-p1">
            <div class="avatar-wrapper">
                <i class="fa-solid fa-crown badge-crown"></i>
                <img src="https://via.placeholder.com/150/111111/d4af37?text=Me" id="img-p1" class="avatar" alt="صورة اللاعب الأول">
                <div class="badge-trophy"><i class="fa-solid fa-trophy"></i></div>
            </div>
            <div class="star-title">نجم الأسبوع ⭐</div>
            <div class="player-name" id="name-p1">غنوة</div>
            <div class="stats-bar">
                <span>الفوز: <b id="wins-p1">0</b></span>
                <span>إجمالي الأيام: <b id="total-p1">0</b></span>
            </div>
            <div class="days-list" id="days-p1"></div>
        </div>

        <!-- النص الشمال (صاحبتك) -->
        <div class="player-col" id="col-p2">
            <div class="avatar-wrapper">
                <i class="fa-solid fa-crown badge-crown"></i>
                <img src="https://via.placeholder.com/150/111111/d4af37?text=Friend" id="img-p2" class="avatar" alt="صورة اللاعب الثاني">
                <div class="badge-trophy"><i class="fa-solid fa-trophy"></i></div>
            </div>
            <div class="star-title">نجم الأسبوع ⭐</div>
            <div class="player-name" id="name-p2">Best Friend</div>
            <div class="stats-bar">
                <span>الفوز: <b id="wins-p2">0</b></span>
                <span>إجمالي الأيام: <b id="total-p2">0</b></span>
            </div>
            <div class="days-list" id="days-p2"></div>
        </div>
    </div>

    <!-- نافذة الإعدادات -->
    <div class="modal" id="settings-modal">
        <div class="modal-content">
            <h3><i class="fa-solid fa-sliders"></i> إعدادات التحدي</h3>
            
            <div class="form-group">
                <label>وقت أذان الفجر (بداية اليوم الجديد):</label>
                <input type="time" id="set-fajr-time" value="05:00">
            </div>
            <div class="form-group">
                <label>مدة السماح بالتصويت بعد الأذان (بالساعات):</label>
                <input type="number" id="set-window-hours" value="2" min="1" max="12">
            </div>

            <hr style="border-color: #333; margin: 15px 0;">

            <div class="form-group">
                <label>اسمك (اليمين):</label>
                <input type="text" id="set-name-p1">
            </div>
            <div class="form-group">
                <label>تغيير صورتك:</label>
                <input type="file" accept="image/*" onchange="uploadImage(event, 'p1')">
            </div>

            <hr style="border-color: #333; margin: 15px 0;">

            <div class="form-group">
                <label>اسمها (الشمال):</label>
                <input type="text" id="set-name-p2">
            </div>
            <div class="form-group">
                <label>تغيير صورتها:</label>
                <input type="file" accept="image/*" onchange="uploadImage(event, 'p2')">
            </div>

            <div style="display: flex; gap: 10px; margin-top: 20px;">
                <button class="btn-gold" style="flex: 1;" onclick="saveSettings()">حفظ التغييرات</button>
                <button class="settings-btn" onclick="closeSettings()">إغلاق</button>
            </div>
        </div>
    </div>

    <script>
        // رابط قاعدة بيانات Firebase Realtime Database الخاصة بك
        const FIREBASE_URL = "https://fajr-challenge-55719-default-rtdb.firebaseio.com"; 

        const DAYS_AR = ["الأحد", "الإثنين", "الثلاثاء", "الأربعاء", "الخميس", "الجمعة", "السبت"];
        
        // الحالة الافتراضية للموقع
        let appData = {
            weekId: "",
            fajrTime: "05:00",
            windowHours: 2,
            winnerBadge: "none",
            p1: { name: "غنوة", avatar: "", days: [false,false,false,false,false,false,false], wins: 0, totalDays: 0 },
            p2: { name: "Best Friend", avatar: "", days: [false,false,false,false,false,false,false], wins: 0, totalDays: 0 }
        };

        // التحقق من الباسورد
        function checkPassword() {
            const val = document.getElementById("pass-input").value.trim();
            if (val.toLowerCase() === "my best friend") {
                document.getElementById("login-screen").style.display = "none";
                localStorage.setItem("fajr_unlocked", "true");
                initApp();
            } else {
                document.getElementById("pass-error").style.display = "block";
            }
        }

        if (localStorage.getItem("fajr_unlocked") === "true") {
            document.getElementById("login-screen").style.display = "none";
            window.onload = initApp;
        }

        // جلب البيانات من Firebase مع الحفاظ على البنية كاملة
        async function loadData() {
            try {
                const res = await fetch(`${FIREBASE_URL}/challenge.json`);
                const data = await res.json();
                if (data) {
                    appData = {
                        ...appData,
                        ...data,
                        p1: { ...appData.p1, ...(data.p1 || {}) },
                        p2: { ...appData.p2, ...(data.p2 || {}) }
                    };
                }
            } catch (e) {
                console.error("خطأ في الاتصال بـ Firebase:", e);
                const local = localStorage.getItem("fajr_app_data");
                if (local) appData = JSON.parse(local);
            }
        }

        // حفظ البيانات في Firebase و LocalStorage
        async function saveData() {
            const statusEl = document.getElementById("status-text");
            statusEl.innerText = "جاري الحفظ...";
            statusEl.style.color = "var(--gold)";
            localStorage.setItem("fajr_app_data", JSON.stringify(appData));
            try {
                await fetch(`${FIREBASE_URL}/challenge.json`, {
                    method: "PUT",
                    headers: { "Content-Type": "application/json" },
                    body: JSON.stringify(appData)
                });
            } catch (e) {
                console.error("خطأ في الحفظ بـ Firebase:", e);
            }
        }

        // حساب اليوم الفعلي بناءً على وقت الفجر
        function getFajrAdjustedDate() {
            const now = new Date();
            const [fHour, fMin] = (appData.fajrTime || "05:00").split(":").map(Number);
            const fajrToday = new Date(now.getFullYear(), now.getMonth(), now.getDate(), fHour, fMin, 0);
            
            if (now < fajrToday) {
                now.setDate(now.getDate() - 1);
            }
            return now;
        }

        // معرفة رقم الأسبوع (يبدأ من الأحد)
        function getWeekIdentifier(dateObj) {
            const d = new Date(dateObj);
            d.setHours(0,0,0,0);
            d.setDate(d.getDate() - d.getDay());
            return `${d.getFullYear()}-${d.getMonth()+1}-${d.getDate()}`;
        }

        // التحقق هل التصويت مفتوح الآن أم مغلق
        function isVotingOpen() {
            const now = new Date();
            const [fHour, fMin] = (appData.fajrTime || "05:00").split(":").map(Number);
            const fajrToday = new Date(now.getFullYear(), now.getMonth(), now.getDate(), fHour, fMin, 0);
            const closeTime = new Date(fajrToday.getTime() + ((Number(appData.windowHours) || 2) * 60 * 60 * 1000));
            
            return now >= fajrToday && now <= closeTime;
        }

        async function initApp() {
            await loadData();
            checkWeeklyReset();
            renderUI();
            
            // تحديث تلقائي كل 5 ثواني لمزامنة التغييرات فوراً
            setInterval(async () => {
                await loadData();
                checkWeeklyReset();
                renderUI();
            }, 5000);
        }

        // منطق الريستارت الأسبوعي وتوزيع الكأس والتاج
        function checkWeeklyReset() {
            const adjDate = getFajrAdjustedDate();
            const currentWeekId = getWeekIdentifier(adjDate);

            if (!appData.weekId) {
                appData.weekId = currentWeekId;
                saveData();
                return;
            }

            if (appData.weekId !== currentWeekId) {
                const p1Score = appData.p1.days.filter(Boolean).length;
                const p2Score = appData.p2.days.filter(Boolean).length;

                if (p1Score > p2Score) {
                    appData.p1.wins += 1;
                    appData.winnerBadge = "p1";
                } else if (p2Score > p1Score) {
                    appData.p2.wins += 1;
                    appData.winnerBadge = "p2";
                } else if (p1Score === p2Score && p1Score > 0) {
                    appData.p1.wins += 1;
                    appData.p2.wins += 1;
                    appData.winnerBadge = "both";
                }

                appData.p1.days = [false,false,false,false,false,false,false];
                appData.p2.days = [false,false,false,false,false,false,false];
                appData.weekId = currentWeekId;
                saveData();
            }
        }

        // تحديث الشاشة
        function renderUI() {
            const adjDate = getFajrAdjustedDate();
            const todayIndex = adjDate.getDay();
            const votingOpen = isVotingOpen();

            document.getElementById("display-fajr-time").innerText = appData.fajrTime;
            const statusEl = document.getElementById("status-text");
            if (votingOpen) {
                statusEl.innerText = "التصويت مفتوح الآن ✅";
                statusEl.style.color = "#4ade80";
            } else {
                statusEl.innerText = "التصويت مغلق حالياً 🔒";
                statusEl.style.color = "#f87171";
            }

            ["p1", "p2"].forEach(player => {
                const pData = appData[player];
                const col = document.getElementById(`col-${player}`);
                
                const currentScore = pData.days.filter(Boolean).length;
                const otherPlayer = player === "p1" ? "p2" : "p1";
                const otherScore = appData[otherPlayer].days.filter(Boolean).length;

                let hasCrown = (appData.winnerBadge === player || appData.winnerBadge === "both");
                if (currentScore === 7 && otherScore < 7) hasCrown = true;
                if (currentScore === 7 && otherScore === 7) hasCrown = true;

                if (hasCrown) col.classList.add("is-winner");
                else col.classList.remove("is-winner");

                document.getElementById(`name-${player}`).innerText = pData.name;
                if (pData.avatar) document.getElementById(`img-${player}`).src = pData.avatar;
                document.getElementById(`wins-${player}`).innerText = pData.wins;
                document.getElementById(`total-${player}`).innerText = pData.totalDays;

                const daysContainer = document.getElementById(`days-${player}`);
                daysContainer.innerHTML = "";

                DAYS_AR.forEach((dayName, idx) => {
                    const isToday = (idx === todayIndex);
                    const isChecked = pData.days[idx];
                    const canClick = isToday && votingOpen && !isChecked;

                    const row = document.createElement("div");
                    row.className = `day-item ${isToday ? 'active-day' : 'locked'}`;
                    row.innerHTML = `
                        <span class="day-name">${dayName}</span>
                        <button class="checkbox-btn ${isChecked ? 'checked' : ''}" 
                                ${canClick ? '' : 'disabled'} 
                                onclick="voteDay('${player}', ${idx})">
                            ${isChecked ? '<i class="fa-solid fa-check"></i>' : ''}
                        </button>
                    `;
                    daysContainer.appendChild(row);
                });
            });
        }

        // تسجيل صلاة اليوم
        async function voteDay(player, dayIdx) {
            if (!isVotingOpen()) return;
            
            appData[player].days[dayIdx] = true;
            appData[player].totalDays += 1;

            const p1Score = appData.p1.days.filter(Boolean).length;
            const p2Score = appData.p2.days.filter(Boolean).length;
            if (p1Score === 7 && p2Score === 7) appData.winnerBadge = "both";
            else if (p1Score === 7) appData.winnerBadge = "p1";
            else if (p2Score === 7) appData.winnerBadge = "p2";

            renderUI();
            await saveData();
            renderUI();
        }

        // الإعدادات وتغيير الصور
        function openSettings() {
            document.getElementById("set-fajr-time").value = appData.fajrTime;
            document.getElementById("set-window-hours").value = appData.windowHours;
            document.getElementById("set-name-p1").value = appData.p1.name;
            document.getElementById("set-name-p2").value = appData.p2.name;
            document.getElementById("settings-modal").style.display = "flex";
        }

        function closeSettings() {
            document.getElementById("settings-modal").style.display = "none";
        }

        // ضغط الصورة وتحويلها لـ Base64 عشان تتحفظ بسهولة في الداتابيز
        function uploadImage(event, player) {
            const file = event.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function(e) {
                const img = new Image();
                img.onload = function() {
                    const canvas = document.createElement("canvas");
                    const size = 200;
                    canvas.width = size;
                    canvas.height = size;
                    const ctx = canvas.getContext("2d");
                    ctx.drawImage(img, 0, 0, size, size);
                    appData[player].avatar = canvas.toDataURL("image/jpeg", 0.7);
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
        }

        async function saveSettings() {
            appData.fajrTime = document.getElementById("set-fajr-time").value || "05:00";
            appData.windowHours = Number(document.getElementById("set-window-hours").value) || 2;
            appData.p1.name = document.getElementById("set-name-p1").value.trim() || "غنوة";
            appData.p2.name = document.getElementById("set-name-p2").value.trim() || "Best Friend";
            
            closeSettings();
            renderUI();
            await saveData();
            renderUI();
        }
    </script>
</body>
</html>
