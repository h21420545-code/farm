# farm[index.html](https://github.com/user-attachments/files/25896094/index.html)
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>夢幻農場：究極進化版</title>
    <style>
        :root { --main-bg: #aed581; --panel: #ffffff; --text: #2c3e50; }
        body { background: var(--main-bg); font-family: 'Segoe UI', 'Microsoft JhengHei', sans-serif; display: flex; justify-content: center; align-items: center; min-height: 100vh; margin: 0; overflow: hidden; }
        
        .game-container { background: var(--panel); padding: 30px; border-radius: 40px; box-shadow: 0 20px 50px rgba(0,0,0,0.2); border: 6px solid #fff; position: relative; width: 350px; }
        
        /* 頂部數據 */
        .header { display: flex; justify-content: space-between; margin-bottom: 20px; }
        .stat-card { background: #f9fbe7; padding: 10px 15px; border-radius: 20px; border: 2px solid #dce775; min-width: 100px; }
        .stat-card span { display: block; }
        .label { font-size: 12px; color: #757575; font-weight: bold; }
        .value { font-size: 22px; font-weight: 900; color: #33691e; }

        /* XP 進度條 */
        .xp-group { margin-bottom: 25px; }
        .xp-bg { height: 12px; background: #e0e0e0; border-radius: 10px; overflow: hidden; position: relative; box-shadow: inset 0 2px 4px rgba(0,0,0,0.1); }
        .xp-fill { height: 100%; background: linear-gradient(90deg, #4caf50, #8bc34a); width: 0%; transition: width 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275); }

        /* 農場核心 */
        .grid { display: grid; grid-template-columns: repeat(3, 100px); gap: 15px; justify-content: center; }
        .plot-container { position: relative; width: 100px; height: 100px; }
        .plot {
            width: 100px; height: 100px; background: #795548; border: 4px solid #3d2b24; border-radius: 20px;
            display: flex; align-items: center; justify-content: center; font-size: 45px; cursor: pointer;
            transition: all 0.15s cubic-bezier(0.175, 0.885, 0.32, 1.275); box-sizing: border-box;
            box-shadow: 0 6px 0 #3d2b24;
        }
        .plot:hover { transform: translateY(-2px); }
        .plot:active { transform: translateY(4px); box-shadow: none; }
        .locked { background: #bdc3c7; border-color: #7f8c8d; box-shadow: 0 6px 0 #7f8c8d; }
        
        /* 獨立進度條 */
        .mini-progress {
            position: absolute; bottom: 12px; left: 12px; width: 76px; height: 8px;
            background: rgba(0,0,0,0.4); border-radius: 4px; display: none; overflow: hidden; z-index: 10;
        }
        .mini-fill { height: 100%; width: 0%; background: #ffffff; border-radius: 4px; }

        /* 商店 */
        .shop { display: flex; justify-content: center; gap: 12px; margin-top: 30px; background: #fffde7; padding: 15px; border-radius: 25px; border: 3px dashed #fdd835; }
        .seed { background: #fff; padding: 10px; border-radius: 18px; border: 3px solid #eee; cursor: pointer; transition: 0.3s; width: 70px; }
        .seed.active { border-color: #4caf50; background: #f1f8e9; transform: scale(1.1); box-shadow: 0 10px 20px rgba(0,0,0,0.1); }
        .seed.locked { opacity: 0.4; filter: grayscale(1); cursor: not-allowed; }
        .price { font-weight: bold; font-size: 14px; color: #2e7d32; }

        /* 消息提示 */
        #msg { position: fixed; top: 20px; left: 50%; transform: translateX(-50%); background: #333; color: white; padding: 10px 20px; border-radius: 30px; opacity: 0; transition: 0.5s; font-size: 14px; pointer-events: none; }
    </style>
</head>
<body>

<div id="msg">訊息提示</div>

<div class="game-container">
    <div class="header">
        <div class="stat-card">
            <span class="label">💰 MONEY</span>
            <span class="value" id="money">50</span>
        </div>
        <div class="stat-card">
            <span class="label">⭐ LEVEL</span>
            <span class="value" id="lv">1</span>
        </div>
    </div>

    <div class="xp-group">
        <div class="xp-bg"><div id="xp-fill" class="xp-fill"></div></div>
    </div>

    <div id="main-grid" class="grid"></div>

    <div id="shop-container" class="shop"></div>

    <div style="margin-top:25px;">
        <button onclick="resetGame()" style="background:none; border:none; color:#bdc3c7; cursor:pointer; text-decoration:underline; font-size:12px;">重置遊戲數據</button>
    </div>
</div>

<script>
    let money = 50, lv = 1, xp = 0, selectedSeed = 0;
    let unlockedPlots = [true, true, true, false, false, false, false, false, false];
    let states = [0, 0, 0, 0, 0, 0, 0, 0, 0]; 
    let cropOnPlot = ["", "", "", "", "", "", "", "", ""];

    const crops = [
        { name: "蘿蔔", icon: "🥕", cost: 5, reward: 25, time: 10, xp: 30, req: 1 },
        { name: "草莓", icon: "🍓", cost: 20, reward: 120, time: 30, xp: 80, req: 2 },
        { name: "西瓜", icon: "🍉", cost: 100, reward: 600, time: 60, xp: 250, req: 3 }
    ];

    // 初始化音效 (使用瀏覽器振盪器，無需檔案)
    const playSound = (type) => {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.connect(gain); gain.connect(ctx.destination);
        if(type==='plant') { osc.frequency.setValueAtTime(440, ctx.currentTime); osc.type = 'sine'; }
        else { osc.frequency.setValueAtTime(880, ctx.currentTime); osc.type = 'square'; }
        osc.start(); gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.2); osc.stop(ctx.currentTime + 0.2);
    };

    function toast(text) {
        const m = document.getElementById('msg');
        m.innerText = text; m.style.opacity = 1;
        setTimeout(() => m.style.opacity = 0, 2000);
    }

    function initGrid() {
        const grid = document.getElementById('main-grid');
        grid.innerHTML = '';
        for (let i = 0; i < 9; i++) {
            const container = document.createElement('div');
            container.className = "plot-container";
            container.innerHTML = `
                <div id="p-${i}" class="plot" onclick="handleTap(${i})"></div>
                <div id="bar-${i}" class="mini-progress"><div id="fill-${i}" class="mini-fill"></div></div>
            `;
            grid.appendChild(container);
        }
    }

    function handleTap(i) {
        let crop = crops[selectedSeed];
        if (states[i] === 0 && unlockedPlots[i]) {
            if (money >= crop.cost) {
                money -= crop.cost;
                states[i] = 1; cropOnPlot[i] = crop.icon;
                playSound('plant');
                document.getElementById(`p-${i}`).innerText = "🌱";
                
                const bar = document.getElementById(`bar-${i}`), fill = document.getElementById(`fill-${i}`);
                bar.style.display = "block"; fill.style.transition = "none"; fill.style.width = "0%";
                setTimeout(() => { fill.style.transition = `width ${crop.time}s linear`; fill.style.width = "100%"; }, 50);

                setTimeout(() => {
                    states[i] = 2; bar.style.display = "none";
                    document.getElementById(`p-${i}`).innerText = cropOnPlot[i];
                    updateStats();
                }, crop.time * 1000);
                updateStats();
            } else { toast("餘額不足！"); }
        } 
        else if (states[i] === 2) {
            let harvested = crops.find(c => c.icon === cropOnPlot[i]);
            money += harvested.reward; xp += harvested.xp;
            playSound('harvest');
            if (xp >= lv * 100) { xp -= lv * 100; lv++; toast("LEVEL UP! ⭐"); }
            states[i] = 0; cropOnPlot[i] = "";
            document.getElementById(`p-${i}`).innerText = "🟫";
            updateStats(); updateShop();
        }
        else if (!unlockedPlots[i]) {
            if (money >= 150) { money -= 150; unlockedPlots[i] = true; updateStats(); refreshGrid(); toast("新土地已解鎖！"); }
            else { toast("需要 $150 開墾費用"); }
        }
    }

    function updateStats() {
        document.getElementById('money').innerText = money;
        document.getElementById('lv').innerText = lv;
        document.getElementById('xp-fill').style.width = (xp / (lv * 100) * 100) + "%";
        saveGame();
    }

    function refreshGrid() {
        unlockedPlots.forEach((isOk, i) => {
            const p = document.getElementById(`p-${i}`);
            p.className = "plot" + (isOk ? "" : " locked");
            if (!isOk) p.innerText = "🔒";
            else if (states[i] === 0) p.innerText = "🟫";
        });
    }

    function updateShop() {
        const s = document.getElementById('shop-container'); s.innerHTML = '';
        crops.forEach((c, index) => {
            const locked = lv < c.req;
            const btn = document.createElement('div');
            btn.className = `seed ${selectedSeed === index ? 'active' : ''} ${locked ? 'locked' : ''}`;
            btn.innerHTML = `<div>${locked ? '🔒' : c.icon}</div><div class="price">$${c.cost}</div>`;
            btn.onclick = () => { if (!locked) { selectedSeed = index; updateShop(); } };
            s.appendChild(btn);
        });
    }

    function saveGame() { localStorage.setItem('UltimateFarmSave', JSON.stringify({money, lv, xp, unlockedPlots})); }
    function loadGame() {
        const s = localStorage.getItem('UltimateFarmSave');
        if (s) { const d = JSON.parse(s); money = d.money; lv = d.lv; xp = d.xp; unlockedPlots = d.unlockedPlots; }
    }
    function resetGame() { if (confirm("確定重置所有進度？")) { localStorage.clear(); location.reload(); } }

    loadGame(); initGrid(); refreshGrid(); updateStats(); updateShop();
</script>

</body>
</html>
