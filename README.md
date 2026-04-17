# steamprogect
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>每日定时打卡提醒</title>
    <style>
        body {
            background-color: #f8f8f8;
            text-align: center;
            padding: 50px 20px;
            font-family: Arial, sans-serif;
        }
        .title {
            font-size: 36px;
            color: #333;
            margin-bottom: 40px;
        }
        .status {
            font-size: 32px;
            color: #ff4444;
            margin: 30px 0;
        }
        .check-btn {
            font-size: 28px;
            padding: 18px 45px;
            background-color: #2196F3;
            color: white;
            border: none;
            border-radius: 12px;
            cursor: pointer;
            margin-bottom: 20px;
        }
        .reminder {
            font-size: 22px;
            color: #666;
            margin-top: 20px;
        }
    </style>
</head>
<body>
    <h1 class="title">每日打卡提醒</h1>
    <div class="status" id="status">未打卡</div>
    <button class="check-btn" onclick="checkIn()">点击打卡</button>
    <div class="reminder" id="reminderText">每日 9:00 记得打卡哦</div>

    <script>
        // ---------- 可修改的参数 ----------
        const REMIND_TIME = "09:00"; // 每天提醒的时间
        const RESET_TIME = "23:59";  // 每天重置状态的时间
        // --------------------------------

        const statusElement = document.getElementById("status");
        const reminderElement = document.getElementById("reminderText");
        let hasCheckedIn = false; // 标记当天是否打卡

        // 页面加载时，检查本地存储的打卡状态
        window.onload = function() {
            const today = getToday();
            const savedStatus = localStorage.getItem(`checkIn_${today}`);
            if (savedStatus === "done") {
                updateStatus(true);
            }
            // 启动定时检查
            startTimers();
        };

        // 打卡按钮功能
        function checkIn() {
            if (hasCheckedIn) return;
            updateStatus(true);
            // 保存状态到本地，当天不会重置
            const today = getToday();
            localStorage.setItem(`checkIn_${today}`, "done");
            alert("打卡成功啦！");
        }

        // 更新页面状态
        function updateStatus(isDone) {
            hasCheckedIn = isDone;
            if (isDone) {
                statusElement.innerText = "已打卡";
                statusElement.style.color = "#2ECC40";
                reminderElement.innerText = "今天已经打卡完成，明天见~";
            } else {
                statusElement.innerText = "未打卡";
                statusElement.style.color = "#ff4444";
                reminderElement.innerText = `每日 ${REMIND_TIME} 记得打卡哦`;
            }
        }

        // 获取今天的日期（格式：年-月-日）
        function getToday() {
            const d = new Date();
            return `${d.getFullYear()}-${d.getMonth()+1}-${d.getDate()}`;
        }

        // 启动定时提醒和重置
        function startTimers() {
            // 每秒检查一次时间
            setInterval(function() {
                const now = new Date();
                const currentTime = `${now.getHours().toString().padStart(2, '0')}:${now.getMinutes().toString().padStart(2, '0')}`;
                
                // 到提醒时间且未打卡，弹提醒
                if (currentTime === REMIND_TIME && !hasCheckedIn) {
                    reminderElement.innerText = "⏰ 打卡时间到啦！";
                    alert("⏰ 今日打卡时间到啦，记得点击按钮打卡哦！");
                }

                // 到重置时间，清空状态
                if (currentTime === RESET_TIME) {
                    updateStatus(false);
                    localStorage.removeItem(`checkIn_${getToday()}`);
                }
            }, 1000);
        }
    </script>
</body>
</html>
