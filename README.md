<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>MEGAGAME 8-BIT • 6 В РЯД</title>
    <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
    <style>
        :root {
            --colorX: #ff0000;
            --colorO: #00ffff;
        }
        * { margin:0; padding:0; box-sizing:border-box; }
        html, body {
            width:100%; height:100%;
            background:#000;
            overflow:hidden;
            font-family:'Press Start 2P', cursive;
            color:#ffff00;
            touch-action:none;
            user-select:none;
            -webkit-user-select:none;
        }
        canvas {
            display:block;
            touch-action:none;
            user-select:none;
        }

        .overlay {
            position:absolute;
            inset:0;
            background:rgba(0,0,0,0.92);
            display:flex;
            flex-direction:column;
            align-items:center;
            justify-content:center;
            z-index:100;
        }
        .hidden { display:none !important; }

        .menu-box {
            width:88%;
            max-width:420px;
            text-align:center;
            border:4px solid #ffff00;
            padding:24px 16px;
            background:#000;
            box-shadow:8px 8px 0 #444;
        }

        .btn {
            display:block;
            width:100%;
            background:#ffff00;
            border:4px solid #888;
            padding:16px 0;
            margin:12px 0;
            font-family:'Press Start 2P';
            font-size:13px;
            cursor:pointer;
            color:#000;
            transition:transform 0.08s;
        }
        .btn:active { transform:translate(3px,3px); }

        #dev-btn {
            position:absolute;
            top:12px; right:12px;
            font-size:24px;
            cursor:pointer;
            z-index:110;
            color:#555;
        }
        #clock {
            position:absolute;
            top:18px; right:60px;
            font-size:11px;
            color:#fff;
            display:none;
            z-index:105;
        }
        #status-bar {
            position:absolute;
            top:12px; left:12px;
            font-size:10px;
            z-index:50;
            background:#000;
            padding:6px 10px;
            border:2px solid #ffff00;
            display:none;
            pointer-events:none;
        }

        input {
            width:90%;
            padding:12px;
            font-family:'Press Start 2P';
            font-size:11px;
            margin:12px 0;
            background:#222;
            color:#fff;
            border:2px solid #ffff00;
        }

        #pong-container {
            position:absolute;
            inset:0;
            background:#000;
            z-index:200;
            display:none;
        }

        .color-btn {
            width:36px !important;
            height:36px !important;
            margin:4px;
            border:2px solid #444;
        }
    </style>
</head>
<body>

<div id="dev-btn" onclick="toggleDevMenu()">?</div>
<div id="clock">00:00:00</div>
<div id="status-bar">ОЖИДАНИЕ...</div>

<!-- Главное меню -->
<div id="overlay-main" class="overlay">
    <div class="menu-box">
        <h1>6 В РЯД</h1>
        <button class="btn" onclick="startLocal()">ЛОКАЛЬНО</button>
        <button class="btn" onclick="switchMenu('main','online')">МУЛЬТИПЛЕЕР</button>
        <div id="score" style="font-size:11px; margin-top:16px;">X: 0 | O: 0</div>
    </div>
</div>

<!-- Мультиплеер -->
<div id="overlay-online" class="overlay hidden">
    <div class="menu-box">
        <h2>СЕТЬ</h2>
        <button class="btn" onclick="initHost()">СОЗДАТЬ КОМНАТУ</button>
        <div id="host-info" style="font-size:9px; color:#0f0; margin:8px 0; min-height:40px;"></div>
        <hr style="border:1px dashed #ffff00; margin:16px 0;">
        <input type="text" id="join-id-input" placeholder="ВВЕДИ ID">
        <button class="btn" onclick="initJoinManual()">ПОДКЛЮЧИТЬСЯ</button>
        <button class="btn" style="background:#555;color:#fff;" onclick="switchMenu('online','main')">НАЗАД</button>
    </div>
</div>

<!-- Dev меню -->
<div id="overlay-dev" class="overlay hidden">
    <div class="menu-box">
        <h3>DEV MENU</h3>
        <p style="font-size:9px;margin:8px 0 4px;">ЦВЕТ X:</p>
        <div id="colorsX">
            <button class="color-btn" onclick="setCharColor('X','#ff0000')" style="background:red;"></button>
            <button class="color-btn" onclick="setCharColor('X','#0000ff')" style="background:blue;"></button>
            <button class="color-btn" onclick="setCharColor('X','#ffffff')" style="background:white;"></button>
            <button class="color-btn" onclick="setCharColor('X','#00ff00')" style="background:green;"></button>
        </div>
        <p style="font-size:9px;margin:12px 0 4px;">ЦВЕТ O:</p>
        <div id="colorsO">
            <button class="color-btn" onclick="setCharColor('O','#ff0000')" style="background:red;"></button>
            <button class="color-btn" onclick="setCharColor('O','#0000ff')" style="background:blue;"></button>
            <button class="color-btn" onclick="setCharColor('O','#ffffff')" style="background:white;"></button>
            <button class="color-btn" onclick="setCharColor('O','#00ff00')" style="background:green;"></button>
        </div>
        <button class="btn" onclick="toggleClock()" style="margin-top:20px;">ВКЛ/ВЫКЛ ЧАСЫ</button>
        <button class="btn" onclick="toggleDevMenu()">ЗАКРЫТЬ</button>
        <div id="ai_neko" onclick="nekoClick()" style="margin-top:16px;font-size:9px;color:#444;">#ai_neko</div>
    </div>
</div>

<!-- Победа -->
<div id="overlay-win" class="overlay hidden">
    <div class="menu-box">
        <h2 id="win-text">ПОБЕДА!</h2>
        <button class="btn" onclick="resetBoard()">ПРОДОЛЖИТЬ</button>
        <button class="btn" style="background:#555;color:#fff;" onclick="location.reload()">ГЛАВНОЕ МЕНЮ</button>
    </div>
</div>

<!-- Pong мини-игра -->
<div id="pong-container">
    <canvas id="pongCanvas"></canvas>
    <div style="position:absolute; bottom:16px; width:100%; text-align:center; font-size:11px; color:#aaa; pointer-events:auto;">
        Двигай ракетку слева/справа • <span onclick="closePong()" style="color:#f33;cursor:pointer;">ВЫХОД</span>
    </div>
</div>

<canvas id="gameCanvas"></canvas>

<script>
// ────────────────────────────────────────────────
// ГЛОБАЛЬНЫЕ ПЕРЕМЕННЫЕ
// ────────────────────────────────────────────────
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
let peer, conn, myRole = 'X', isMultiplayer = false, isMyTurn = true;
let board = {}, scores = {X:0, O:0}, gameOver = true;
const gridSize = 30;
let cellSize = 48;
let camera = {x:0, y:0, zoom:0.6};
let charColors = {X:'#ff0000', O:'#00ffff'};
let nekoCounter = 0;

// ────────────────────────────────────────────────
// УТИЛИТЫ
// ────────────────────────────────────────────────
function resizeCanvas() {
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
    const pc = document.getElementById('pongCanvas');
    if (pc) { pc.width = canvas.width; pc.height = canvas.height; }
    render();
}

window.addEventListener('resize', resizeCanvas);
window.addEventListener('orientationchange', resizeCanvas);

function switchMenu(from, to) {
    document.getElementById(`overlay-${from}`).classList.add('hidden');
    document.getElementById(`overlay-${to}`).classList.remove('hidden');
}

function toggleDevMenu() {
    document.getElementById('overlay-dev').classList.toggle('hidden');
}

function setCharColor(char, color) {
    charColors[char] = color;
    render();
}

function toggleClock() {
    const el = document.getElementById('clock');
    el.style.display = el.style.display === 'none' ? 'block' : 'none';
}

setInterval(() => {
    document.getElementById('clock').innerText = new Date().toLocaleTimeString('ru-RU');
}, 1000);

// ────────────────────────────────────────────────
// СЕТЬ (PeerJS)
// ────────────────────────────────────────────────
function initHost() {
    document.documentElement.requestFullscreen?.();
    peer = new Peer();
    peer.on('open', id => {
        const url = `${location.origin}${location.pathname}?room=${id}`;
        document.getElementById('host-info').innerHTML = `Твой ID: <b>${id}</b><br>Ссылка скопирована!`;
        navigator.clipboard.writeText(url).catch(()=>{});
        document.getElementById('status-bar').innerText = "ЖДЁМ СОПЕРНИКА...";
        document.getElementById('status-bar').style.display = "block";
    });
    peer.on('connection', c => {
        conn = c;
        setupConn();
        myRole = 'X'; isMyTurn = true; isMultiplayer = true;
        startGame();
    });
}

function initJoinManual() {
    const id = document.getElementById('join-id-input').value.trim();
    if (id) initJoin(id);
}

function initJoin(id) {
    document.documentElement.requestFullscreen?.();
    peer = new Peer();
    peer.on('open', () => {
        conn = peer.connect(id);
        setupConn();
        myRole = 'O'; isMyTurn = false; isMultiplayer = true;
        document.getElementById('status-bar').innerText = "ПОДКЛЮЧАЕМСЯ...";
        document.getElementById('status-bar').style.display = "block";
    });
}

function setupConn() {
    conn.on('open', startGame);
    conn.on('data', data => {
        if (data.type === 'move') {
            applyMove(data.x, data.y, data.player);
            isMyTurn = true;
            updateStatus();
        }
        if (data.type === 'reset') resetBoard(false);
    });
}

// ────────────────────────────────────────────────
// ИГРА
// ────────────────────────────────────────────────
function startLocal() {
    document.documentElement.requestFullscreen?.();
    isMultiplayer = false;
    myRole = 'X';
    isMyTurn = true;
    startGame();
}

function startGame() {
    document.querySelectorAll('.overlay').forEach(el => el.classList.add('hidden'));
    gameOver = false;
    document.getElementById('status-bar').style.display = 'block';
    updateStatus();
    centerOn(15, 15);
    render();
}

function updateStatus() {
    if (!isMultiplayer) {
        document.getElementById('status-bar').innerText = `ХОД: ${Object.keys(board).length % 2 === 0 ? 'X' : 'O'}`;
    } else {
        document.getElementById('status-bar').innerText = isMyTurn ? `ТВОЙ ХОД (${myRole})` : `ЖДЁМ (${myRole==='X'?'O':'X'})`;
    }
}

function centerOn(gx, gy) {
    camera.x = canvas.width/2 - (gx * cellSize * camera.zoom);
    camera.y = canvas.height/2 - (gy * cellSize * camera.zoom);
}

function render() {
    ctx.fillStyle = '#000';
    ctx.fillRect(0,0,canvas.width,canvas.height);

    ctx.save();
    ctx.translate(camera.x, camera.y);
    ctx.scale(camera.zoom, camera.zoom);

    // сетка
    ctx.strokeStyle = '#ffff0044';
    ctx.lineWidth = 1;
    ctx.beginPath();
    for (let i = 0; i <= gridSize; i++) {
        ctx.moveTo(i*cellSize, 0);
        ctx.lineTo(i*cellSize, gridSize*cellSize);
        ctx.moveTo(0, i*cellSize);
        ctx.lineTo(gridSize*cellSize, i*cellSize);
    }
    ctx.stroke();

    // символы
    ctx.font = `${cellSize*0.72}px 'Press Start 2P'`;
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    for (let key in board) {
        const [x,y] = key.split(',').map(Number);
        ctx.fillStyle = charColors[board[key]];
        ctx.fillText(board[key], x*cellSize + cellSize/2, y*cellSize + cellSize/2);
    }

    ctx.restore();
}

function applyMove(cx, cy, player) {
    const key = `${cx},${cy}`;
    if (board[key]) return;
    board[key] = player;

    if (checkWin(cx, cy, player)) {
        scores[player]++;
        document.getElementById('score').innerText = `X: ${scores.X} | O: ${scores.O}`;
        document.getElementById('win-text').innerText = `ПОБЕДА ${player}!`;
        document.getElementById('overlay-win').classList.remove('hidden');
        gameOver = true;
    }
    render();
}

function checkWin(cx, cy, p) {
    const dirs = [[1,0],[0,1],[1,1],[1,-1]];
    for (let [dx,dy] of dirs) {
        let count = 1;
        // вперёд
        for (let i = 1; i < 6; i++) {
            if (board[`${cx+dx*i},${cy+dy*i}`] === p) count++;
            else break;
        }
        // назад
        for (let i = 1; i < 6; i++) {
            if (board[`${cx-dx*i},${cy-dy*i}`] === p) count++;
            else break;
        }
        if (count >= 6) return true;
    }
    return false;
}

function resetBoard(send = true) {
    board = {};
    gameOver = false;
    document.getElementById('overlay-win').classList.add('hidden');
    if (send && isMultiplayer && conn?.open) conn.send({type:'reset'});
    updateStatus();
    render();
}

// ────────────────────────────────────────────────
// УПРАВЛЕНИЕ — POINTER EVENTS (мышь + touch)
// ────────────────────────────────────────────────
let isDragging = false;
let lastPx = 0, lastPy = 0;
let tapStartTime = 0;

function getGridPos(e) {
    const r = canvas.getBoundingClientRect();
    const x = e.clientX - r.left;
    const y = e.clientY - r.top;
    return {
        cx: Math.floor( (x - camera.x) / camera.zoom / cellSize ),
        cy: Math.floor( (y - camera.y) / camera.zoom / cellSize )
    };
}

canvas.addEventListener('pointerdown', e => {
    if (e.button > 0) return; // только левая кнопка
    e.preventDefault();
    isDragging = true;
    lastPx = e.clientX;
    lastPy = e.clientY;
    tapStartTime = Date.now();
});

canvas.addEventListener('pointermove', e => {
    if (!isDragging) return;
    e.preventDefault();
    const dx = e.clientX - lastPx;
    const dy = e.clientY - lastPy;
    camera.x += dx;
    camera.y += dy;
    lastPx = e.clientX;
    lastPy = e.clientY;
    render();
});

canvas.addEventListener('pointerup', e => {
    if (!isDragging) return;
    e.preventDefault();
    isDragging = false;

    if (Date.now() - tapStartTime < 220) { // короткий тап/клик
        const { cx, cy } = getGridPos(e);
        if (cx >= 0 && cy >= 0 && cx < gridSize && cy < gridSize &&
            !board[`${cx},${cy}`] && !gameOver &&
            (!isMultiplayer || isMyTurn)) {

            const player = isMultiplayer ? myRole : (Object.keys(board).length % 2 === 0 ? 'X' : 'O');
            applyMove(cx, cy, player);

            if (isMultiplayer && conn?.open) {
                conn.send({type:'move', x:cx, y:cy, player:myRole});
                isMyTurn = false;
                updateStatus();
            } else {
                updateStatus();
            }
        }
    }
});

canvas.addEventListener('pointercancel', () => { isDragging = false; });

// ────────────────────────────────────────────────
// SECRET PONG
// ────────────────────────────────────────────────
function nekoClick() {
    nekoCounter++;
    if (nekoCounter >= 5) {
        document.getElementById('pong-container').style.display = 'block';
        initPong();
    }
}

function closePong() {
    document.getElementById('pong-container').style.display = 'none';
    nekoCounter = 0;
}

let pCtx, pAni;
let pBall = {x:0,y:0,dx:5,dy:5,r:12};
let pPad = {w:120, h:24, x:0};

function initPong() {
    const pc = document.getElementById('pongCanvas');
    pc.width = canvas.width;
    pc.height = canvas.height;
    pCtx = pc.getContext('2d');
    pBall.x = pc.width/2;
    pBall.y = pc.height/2;
    pPad.x = pc.width/2 - pPad.w/2;

    pc.addEventListener('pointermove', e => {
        e.preventDefault();
        pPad.x = e.clientX - pPad.w/2;
        pPad.x = Math.max(0, Math.min(pc.width - pPad.w, pPad.x));
    });

    function loop() {
        pCtx.fillStyle = '#000';
        pCtx.fillRect(0,0,pc.width,pc.height);

        // мяч
        pCtx.fillStyle = '#fff';
        pCtx.beginPath();
        pCtx.arc(pBall.x, pBall.y, pBall.r, 0, Math.PI*2);
        pCtx.fill();

        // ракетка
        pCtx.fillRect(pPad.x, pc.height-80, pPad.w, pPad.h);

        // движение мяча
        pBall.x += pBall.dx;
        pBall.y += pBall.dy;

        if (pBall.x <= pBall.r || pBall.x >= pc.width - pBall.r) pBall.dx *= -1;
        if (pBall.y <= pBall.r) pBall.dy *= -1;

        // отскок от ракетки
        if (pBall.y >= pc.height-80 - pBall.r &&
            pBall.y <= pc.height-80 + pPad.h + pBall.r &&
            pBall.x >= pPad.x && pBall.x <= pPad.x + pPad.w) {
            pBall.dy *= -1.08;
            pBall.dy = Math.max(-12, Math.min(-4, pBall.dy)); // ограничение ускорения
        }

        // проигрыш
        if (pBall.y > pc.height + pBall.r) {
            pBall.x = pc.width/2;
            pBall.y = pc.height/2;
            pBall.dy = 5 * (Math.random() > 0.5 ? 1 : -1);
        }

        pAni = requestAnimationFrame(loop);
    }
    loop();
}

// ────────────────────────────────────────────────
// ЗАПУСК
// ────────────────────────────────────────────────
window.onload = () => {
    resizeCanvas();
    render();

    const params = new URLSearchParams(location.search);
    const room = params.get('room');
    if (room) initJoin(room);
};
</script>
</body>
</html>
