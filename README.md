小精靈
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>小精靈：經典重製版</title>
    <style>
        body {
            background-color: #000;
            color: #fff;
            margin: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            font-family: 'Courier New', Courier, monospace;
            overflow: hidden;
            touch-action: none;
        }
        #game-container {
            position: relative;
            user-select: none;
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        canvas {
            display: block;
            background-color: #000;
            max-width: 95vw;
            max-height: 60vh;
            border: 2px solid #222;
        }
        .hud {
            width: 100%;
            display: flex;
            justify-content: space-between;
            padding: 5px 0;
            font-size: 18px;
            font-weight: bold;
            color: #ffff00;
        }
        #overlay {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.9);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 10;
            text-align: center;
        }
        button {
            padding: 12px 24px;
            font-size: 18px;
            background: #ffff00;
            border: none;
            cursor: pointer;
            font-weight: bold;
            border-radius: 5px;
            margin-bottom: 10px;
        }
        button:active { background: #cc9900; }
        
        .controls {
            display: grid;
            grid-template-columns: repeat(3, 50px);
            grid-template-rows: repeat(2, 50px);
            gap: 10px;
            margin-top: 15px;
        }
        .ctrl-btn {
            background: #333;
            color: white;
            border: 1px solid #555;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            cursor: pointer;
            user-select: none;
        }
        .ctrl-btn:active { background: #666; }
        .up { grid-column: 2; }
        .left { grid-column: 1; grid-row: 2; }
        .down { grid-column: 2; grid-row: 2; }
        .right { grid-column: 3; grid-row: 2; }

        @media (min-height: 700px) {
            .controls { display: grid; }
        }
    </style>
</head>
<body>

    <div id="game-container">
        <div class="hud">
            <div>分數: <span id="score">0</span></div>
            <div>最高: <span id="highScore">0</span></div>
        </div>
        
        <canvas id="gameCanvas"></canvas>

        <div id="overlay">
            <h1 id="status-text" style="color: #ffff00; margin-bottom: 20px;">PAC-MAN</h1>
            <button id="start-btn">開始遊戲</button>
            <p style="font-size: 12px; color: #888;">電腦: 方向鍵 或 WASD<br>手機: 點擊下方按鈕</p>
        </div>

        <div class="controls">
            <div class="ctrl-btn up" onmousedown="setDir(0, -1)" ontouchstart="setDir(0, -1)">▲</div>
            <div class="ctrl-btn left" onmousedown="setDir(-1, 0)" ontouchstart="setDir(-1, 0)">◀</div>
            <div class="ctrl-btn down" onmousedown="setDir(0, 1)" ontouchstart="setDir(0, 1)">▼</div>
            <div class="ctrl-btn right" onmousedown="setDir(1, 0)" ontouchstart="setDir(1, 0)">▶</div>
        </div>
    </div>

<script>
// --- 初始化配置 ---
const TILE_SIZE = 20;
const MAP = [
    [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
    [1,0,0,0,0,0,0,0,0,1,0,0,0,0,0,0,0,0,1],
    [1,0,1,1,0,1,1,1,0,1,0,1,1,1,0,1,1,0,1],
    [1,0,1,1,0,1,1,1,0,1,0,1,1,1,0,1,1,0,1],
    [1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1],
    [1,0,1,1,0,1,0,1,1,1,1,1,0,1,0,1,1,0,1],
    [1,0,0,0,0,1,0,0,0,1,0,0,0,1,0,0,0,0,1],
    [1,1,1,1,0,1,1,1,2,1,2,1,1,1,0,1,1,1,1],
    [1,2,2,1,0,1,2,2,2,2,2,2,2,1,0,1,2,2,1],
    [1,1,1,1,0,1,2,1,1,2,1,1,2,1,0,1,1,1,1],
    [2,2,2,2,0,2,2,1,2,2,2,1,2,2,0,2,2,2,2],
    [1,1,1,1,0,1,2,1,1,1,1,1,2,1,0,1,1,1,1],
    [1,2,2,1,0,1,2,2,2,2,2,2,2,1,0,1,2,2,1],
    [1,1,1,1,0,1,2,1,1,1,1,1,2,1,0,1,1,1,1],
    [1,0,0,0,0,0,0,0,0,1,0,0,0,0,0,0,0,0,1],
    [1,0,1,1,0,1,1,1,0,1,0,1,1,1,0,1,1,0,1],
    [1,0,0,1,0,0,0,0,0,2,0,0,0,0,0,1,0,0,1],
    [1,1,0,1,0,1,0,1,1,1,1,1,0,1,0,1,0,1,1],
    [1,0,0,0,0,1,0,0,0,1,0,0,0,1,0,0,0,0,1],
    [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1]
];

const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
canvas.width = MAP[0].length * TILE_SIZE;
canvas.height = MAP.length * TILE_SIZE;

let score = 0;
let highScore = 0;
try { highScore = localStorage.getItem('pacmanHighScore') || 0; } catch(e){}
document.getElementById('highScore').innerText = highScore;

let gameRunning = false;
let audioCtx = null;

// --- 音效函數 ---
function playSound(freq, duration, type='triangle') {
    if (!audioCtx) return;
    try {
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = type;
        osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
        osc.frequency.exponentialRampToValueAtTime(10, audioCtx.currentTime + duration);
        gain.gain.setValueAtTime(0.05, audioCtx.currentTime);
        gain.gain.linearRampToValueAtTime(0, audioCtx.currentTime + duration);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + duration);
    } catch(e) {}
}

// --- 角色類別 ---
class Entity {
    constructor(x, y, speed, color) {
        this.gridX = x;
        this.gridY = y;
        this.pixelX = x * TILE_SIZE;
        this.pixelY = y * TILE_SIZE;
        this.speed = speed;
        this.color = color;
        this.dir = {x: 0, y: 0};
        this.nextDir = {x: 0, y: 0};
    }

    update() {
        // 到達格子中心
        if (Math.abs(this.pixelX - this.gridX * TILE_SIZE) < this.speed && 
            Math.abs(this.pixelY - this.gridY * TILE_SIZE) < this.speed) {
            
            this.pixelX = this.gridX * TILE_SIZE;
            this.pixelY = this.gridY * TILE_SIZE;

            if (this.canMove(this.nextDir.x, this.nextDir.y)) {
                this.dir = {...this.nextDir};
            } else if (!this.canMove(this.dir.x, this.dir.y)) {
                this.dir = {x: 0, y: 0};
            }

            this.gridX += this.dir.x;
            this.gridY += this.dir.y;
        }

        this.pixelX += this.dir.x * this.speed;
        this.pixelY += this.dir.y * this.speed;
    }

    canMove(dx, dy) {
        if (dx === 0 && dy === 0) return true;
        const nx = this.gridX + dx;
        const ny = this.gridY + dy;
        return MAP[ny] && MAP[ny][nx] !== 1;
    }
}

const pacman = new Entity(9, 15, 2, 'yellow');
const ghosts = [
    new Entity(9, 8, 1.25, 'red'),
    new Entity(1, 1, 1, 'pink'),
    new Entity(17, 1, 1, 'cyan')
];

// --- 繪圖函數 ---
function drawWall(x, y) {
    ctx.strokeStyle = '#2222FF';
    ctx.lineWidth = 1.5;
    const px = x * TILE_SIZE, py = y * TILE_SIZE, pad = 3;
    const up = MAP[y-1] && MAP[y-1][x] === 1;
    const down = MAP[y+1] && MAP[y+1][x] === 1;
    const left = MAP[y][x-1] === 1;
    const right = MAP[y][x+1] === 1;
    
    if (left) ctx.strokeRect(px, py + pad, TILE_SIZE/2, TILE_SIZE - pad*2);
    if (right) ctx.strokeRect(px + TILE_SIZE/2, py + pad, TILE_SIZE/2, TILE_SIZE - pad*2);
    if (up) ctx.strokeRect(px + pad, py, TILE_SIZE - pad*2, TILE_SIZE/2);
    if (down) ctx.strokeRect(px + pad, py + TILE_SIZE/2, TILE_SIZE - pad*2, TILE_SIZE/2);
    if (!up && !down && !left && !right) ctx.strokeRect(px+pad, py+pad, TILE_SIZE-pad*2, TILE_SIZE-pad*2);
}

function getGhostMove(ghost, target) {
    const queue = [{x: ghost.gridX, y: ghost.gridY, path: []}];
    const visited = new Set([`${ghost.gridX},${ghost.gridY}`]);
    const dirs = [{x:0,y:-1},{x:0,y:1},{x:-1,y:0},{x:1,y:0}];
    
    let iterations = 0;
    while(queue.length > 0 && iterations < 300) {
        iterations++;
        const curr = queue.shift();
        if(curr.x === target.gridX && curr.y === target.gridY) return curr.path[0] || {x:0,y:0};
        
        for(let d of dirs) {
            let nx = curr.x+d.x, ny = curr.y+d.y;
            if(MAP[ny] && MAP[ny][nx] !== 1 && !visited.has(`${nx},${ny}`)) {
                visited.add(`${nx},${ny}`);
                queue.push({x:nx, y:ny, path: [...curr.path, d]});
            }
        }
    }
    return dirs[Math.floor(Math.random()*4)];
}

let mouth = 0, mouthDir = 0.1;
function loop() {
    if (!gameRunning) return;

    ctx.fillStyle = 'black';
    ctx.fillRect(0, 0, canvas.width, canvas.height);

    // 繪製地圖
    for(let y=0; y<MAP.length; y++) {
        for(let x=0; x<MAP[y].length; x++) {
            if(MAP[y][x] === 1) drawWall(x, y);
            else if(MAP[y][x] === 0) {
                ctx.fillStyle = '#ffb8ae';
                ctx.beginPath();
                ctx.arc(x*TILE_SIZE+TILE_SIZE/2, y*TILE_SIZE+TILE_SIZE/2, 2, 0, 7);
                ctx.fill();
            }
        }
    }

    // 更新與繪製小精靈
    pacman.update();
    if(MAP[pacman.gridY] && MAP[pacman.gridY][pacman.gridX] === 0) {
        MAP[pacman.gridY][pacman.gridX] = 2;
        score += 10;
        document.getElementById('score').innerText = score;
        playSound(600, 0.05);
    }

    mouth += mouthDir;
    if(mouth > 0.4 || mouth < 0) mouthDir *= -1;
    ctx.fillStyle = 'yellow';
    ctx.beginPath();
    const angle = Math.atan2(pacman.dir.y, pacman.dir.x);
    ctx.moveTo(pacman.pixelX+TILE_SIZE/2, pacman.pixelY+TILE_SIZE/2);
    ctx.arc(pacman.pixelX+TILE_SIZE/2, pacman.pixelY+TILE_SIZE/2, TILE_SIZE/2-1, angle+mouth, angle+2*Math.PI-mouth);
    ctx.fill();

    // 更新與繪製鬼魂
    ghosts.forEach(g => {
        if(g.pixelX === g.gridX * TILE_SIZE && g.pixelY === g.gridY * TILE_SIZE) {
            g.nextDir = getGhostMove(g, pacman);
        }
        g.update();
        
        ctx.fillStyle = g.color;
        ctx.beginPath();
        ctx.arc(g.pixelX+TILE_SIZE/2, g.pixelY+TILE_SIZE/2, TILE_SIZE/2-1, Math.PI, 0);
        ctx.lineTo(g.pixelX+TILE_SIZE-1, g.pixelY+TILE_SIZE-1);
        ctx.lineTo(g.pixelX+1, g.pixelY+TILE_SIZE-1);
        ctx.fill();

        if(Math.hypot(pacman.pixelX - g.pixelX, pacman.pixelY - g.pixelY) < TILE_SIZE*0.8) {
            gameOver();
        }
    });

    if(!MAP.flat().includes(0)) { alert("你贏了！"); reset(); }
    
    requestAnimationFrame(loop);
}

function gameOver() {
    gameRunning = false;
    playSound(200, 0.5, 'sawtooth');
    if(score > highScore) {
        highScore = score;
        try { localStorage.setItem('pacmanHighScore', score); } catch(e){}
        document.getElementById('highScore').innerText = score;
    }
    document.getElementById('status-text').innerText = "遊戲結束";
    document.getElementById('overlay').style.display = 'flex';
}

function reset() { location.reload(); }

window.setDir = function(x, y) {
    pacman.nextDir = {x, y};
};

document.getElementById('start-btn').onclick = function() {
    if(!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    document.getElementById('overlay').style.display = 'none';
    gameRunning = true;
    loop();
};

window.addEventListener('keydown', e => {
    if(["ArrowUp","ArrowDown","ArrowLeft","ArrowRight"," "].includes(e.key)) e.preventDefault();
    const key = e.key.toLowerCase();
    if(key === 'arrowup' || key === 'w') setDir(0, -1);
    if(key === 'arrowdown' || key === 's') setDir(0, 1);
    if(key === 'arrowleft' || key === 'a') setDir(-1, 0);
    if(key === 'arrowright' || key === 'd') setDir(1, 0);
});
</script>
</body>
</html>
