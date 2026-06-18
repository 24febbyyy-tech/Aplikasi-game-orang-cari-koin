<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
    <title>Eby Mau Terbang</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: #1a1a2e;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
            touch-action: none;
            user-select: none;
            -webkit-user-select: none;
        }

        .game-wrapper {
            background: #16213e;
            border-radius: 24px;
            padding: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.8);
            border: 2px solid #0f3460;
        }

        canvas {
            display: block;
            margin: 0 auto;
            border-radius: 16px;
            background: #0a0a1a;
            cursor: none;
            touch-action: none;
            width: 100%;
            height: auto;
            max-width: 800px;
            aspect-ratio: 800 / 600;
        }

        .game-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 8px 16px 8px;
            color: #e0e0e0;
            flex-wrap: wrap;
            gap: 8px;
        }

        .game-title {
            font-size: 28px;
            font-weight: 800;
            background: linear-gradient(135deg, #f7971e, #ffd200);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            text-shadow: none;
            letter-spacing: 2px;
        }

        .game-stats {
            display: flex;
            gap: 24px;
            font-size: 16px;
            background: rgba(255,255,255,0.05);
            padding: 8px 18px;
            border-radius: 40px;
            border: 1px solid rgba(255,255,255,0.08);
        }

        .game-stats span {
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .game-stats i {
            font-style: normal;
        }

        .stat-value {
            font-weight: 700;
            color: #ffd700;
            font-size: 18px;
        }

        .controls-info {
            color: #8888aa;
            font-size: 13px;
            padding: 6px 0 0 8px;
            letter-spacing: 0.5px;
        }

        .btn-restart {
            background: rgba(255,255,255,0.08);
            border: 1px solid rgba(255,255,255,0.15);
            color: #ccc;
            padding: 6px 16px;
            border-radius: 30px;
            cursor: pointer;
            font-size: 14px;
            transition: 0.2s;
            font-family: inherit;
        }

        .btn-restart:hover {
            background: rgba(255,255,255,0.15);
            transform: scale(1.05);
        }

        .game-over-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.7);
            backdrop-filter: blur(4px);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            border-radius: 16px;
            opacity: 0;
            pointer-events: none;
            transition: 0.4s;
        }

        .game-over-overlay.show {
            opacity: 1;
            pointer-events: all;
        }

        .game-over-overlay h2 {
            color: #ff6b6b;
            font-size: 48px;
            margin-bottom: 8px;
            text-shadow: 0 4px 20px rgba(255,0,0,0.3);
        }

        .game-over-overlay p {
            color: #ddd;
            font-size: 20px;
            margin-bottom: 6px;
        }

        .game-over-overlay .final-score {
            color: #ffd700;
            font-size: 32px;
            font-weight: 700;
            margin: 8px 0 20px;
        }

        .game-over-overlay .btn-restart-big {
            background: #ffd700;
            color: #1a1a2e;
            border: none;
            padding: 14px 48px;
            border-radius: 60px;
            font-size: 20px;
            font-weight: 700;
            cursor: pointer;
            transition: 0.2s;
            font-family: inherit;
            box-shadow: 0 8px 30px rgba(255,215,0,0.3);
        }

        .game-over-overlay .btn-restart-big:hover {
            transform: scale(1.08);
            box-shadow: 0 12px 40px rgba(255,215,0,0.5);
        }

        .canvas-wrapper {
            position: relative;
            border-radius: 16px;
            overflow: hidden;
        }

        @media (max-width: 600px) {
            .game-title { font-size: 20px; }
            .game-stats { font-size: 13px; padding: 6px 12px; gap: 12px; }
            .game-wrapper { padding: 12px; }
        }
    </style>
</head>
<body>

<div class="game-wrapper">
    <div class="game-header">
        <div class="game-title">🐛 Eby Mau Terbang</div>
        <div class="game-stats">
            <span>📏 <span class="stat-value" id="lengthDisplay">3</span></span>
            <span>⭐ <span class="stat-value" id="scoreDisplay">0</span></span>
        </div>
        <button class="btn-restart" id="restartBtn">↻ Restart</button>
    </div>

    <div class="canvas-wrapper">
        <canvas id="gameCanvas" width="800" height="600"></canvas>
        <div class="game-over-overlay" id="gameOverOverlay">
            <h2>💥 Eby Jatuh!</h2>
            <p>Panjang tubuhmu</p>
            <div class="final-score" id="finalLength">0</div>
            <button class="btn-restart-big" id="restartBigBtn">🚀 Terbang Lagi</button>
        </div>
    </div>

    <div class="controls-info">
        🖱️ Gerakkan mouse / sentuh layar untuk mengarahkan Eby • Makan bintang untuk terbang lebih tinggi!
    </div>
</div>

<script>
    // ============ GAME ENGINE ============
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    const W = 800, H = 600;

    // DOM elements
    const lengthDisplay = document.getElementById('lengthDisplay');
    const scoreDisplay = document.getElementById('scoreDisplay');
    const gameOverOverlay = document.getElementById('gameOverOverlay');
    const finalLength = document.getElementById('finalLength');

    // ============ GAME STATE ============
    let gameRunning = true;
    let score = 0;

    // Player (cacing/ular)
    const player = {
        segments: [],
        angle: 0, // radians
        speed: 3.8,
        turnSpeed: 0.12,
        headSize: 14,
        bodySize: 12,
    };

    // Food (bintang)
    let foods = [];
    const MAX_FOODS = 40;
    const FOOD_SIZE = 10;

    // Mouse / touch position
    let mouseX = W/2;
    let mouseY = H/2;
    let mouseInside = true;

    // ============ INIT ============
    function initGame() {
        // Reset player: 3 segmen di tengah
        const startX = W/2;
        const startY = H/2;
        player.segments = [];
        for (let i = 0; i < 3; i++) {
            player.segments.push({
                x: startX - i * 16,
                y: startY,
                radius: i === 0 ? player.headSize : player.bodySize
            });
        }
        player.angle = 0;
        score = 0;
        gameRunning = true;
        gameOverOverlay.classList.remove('show');
        foods = [];
        // Generate food awal
        for (let i = 0; i < 25; i++) {
            spawnFood();
        }
        updateUI();
    }

    // ============ FOOD ============
    function spawnFood() {
        if (foods.length >= MAX_FOODS) return;
        let attempts = 0;
        let pos;
        let valid;
        do {
            pos = {
                x: 20 + Math.random() * (W - 40),
                y: 20 + Math.random() * (H - 40),
                radius: FOOD_SIZE
            };
            valid = true;
            // Jangan spawn di atas player
            for (const seg of player.segments) {
                const dx = pos.x - seg.x;
                const dy = pos.y - seg.y;
                if (dx*dx + dy*dy < (seg.radius + FOOD_SIZE + 20) ** 2) {
                    valid = false;
                    break;
                }
            }
            // Jangan spawn terlalu dekat dengan food lain
            for (const f of foods) {
                const dx = pos.x - f.x;
                const dy = pos.y - f.y;
                if (dx*dx + dy*dy < (FOOD_SIZE * 2 + 8) ** 2) {
                    valid = false;
                    break;
                }
            }
            attempts++;
            if (attempts > 50) break;
        } while (!valid);
        if (valid) {
            foods.push(pos);
        }
    }

    // ============ UPDATE ============
    function update() {
        if (!gameRunning) return;

        // === 1. Arahkan ke mouse ===
        const head = player.segments[0];
        const dx = mouseX - head.x;
        const dy = mouseY - head.y;
        const dist = Math.sqrt(dx*dx + dy*dy);
        if (dist > 3) {
            const targetAngle = Math.atan2(dy, dx);
            let diff = targetAngle - player.angle;
            while (diff > Math.PI) diff -= 2 * Math.PI;
            while (diff < -Math.PI) diff += 2 * Math.PI;
            player.angle += Math.sign(diff) * Math.min(Math.abs(diff), player.turnSpeed);
        }

        // === 2. Gerakkan kepala ===
        const moveX = Math.cos(player.angle) * player.speed;
        const moveY = Math.sin(player.angle) * player.speed;
        head.x += moveX;
        head.y += moveY;

        // Wrap around (teleport ke sisi lain)
        if (head.x < -20) head.x = W + 20;
        if (head.x > W + 20) head.x = -20;
        if (head.y < -20) head.y = H + 20;
        if (head.y > H + 20) head.y = -20;

        // === 3. Update body segments (ikuti kepala) ===
        for (let i = player.segments.length - 1; i > 0; i--) {
            const prev = player.segments[i-1];
            const curr = player.segments[i];
            const dx2 = prev.x - curr.x;
            const dy2 = prev.y - curr.y;
            const dist2 = Math.sqrt(dx2*dx2 + dy2*dy2);
            const targetDist = (prev.radius + curr.radius) * 0.85;
            if (dist2 > 0.1) {
                const ratio = targetDist / dist2;
                curr.x = prev.x - dx2 * ratio;
                curr.y = prev.y - dy2 * ratio;
            }
        }

        // === 4. Makan makanan ===
        for (let i = foods.length - 1; i >= 0; i--) {
            const f = foods[i];
            const dx3 = head.x - f.x;
            const dy3 = head.y - f.y;
            const dist3 = Math.sqrt(dx3*dx3 + dy3*dy3);
            if (dist3 < head.radius + f.radius) {
                // Makan!
                foods.splice(i, 1);
                score += 10;
                // Tambah segmen baru di belakang
                const last = player.segments[player.segments.length - 1];
                const newSeg = {
                    x: last.x + (Math.random() - 0.5) * 6,
                    y: last.y + (Math.random() - 0.5) * 6,
                    radius: player.bodySize
                };
                player.segments.push(newSeg);
                spawnFood(); // spawn pengganti
                updateUI();
            }
        }

        // === 5. Tabrakan dengan diri sendiri (Game Over) ===
        for (let i = 3; i < player.segments.length; i++) {
            const seg = player.segments[i];
            const dx4 = head.x - seg.x;
            const dy4 = head.y - seg.y;
            const dist4 = Math.sqrt(dx4*dx4 + dy4*dy4);
            if (dist4 < head.radius + seg.radius - 2) {
                gameOver();
                return;
            }
        }

        // === 6. Tabrakan dengan dinding (opsional: lembut) ===
        // Kita biarkan wrap, jadi tidak mati

        // === 7. Spawn food tambahan jika kurang ===
        while (foods.length < MAX_FOODS * 0.6) {
            spawnFood();
        }
    }

    // ============ GAME OVER ============
    function gameOver() {
        if (!gameRunning) return;
        gameRunning = false;
        finalLength.textContent = player.segments.length;
        gameOverOverlay.classList.add('show');
    }

    // ============ RENDER ============
    function draw() {
        ctx.clearRect(0, 0, W, H);

        // === Grid background (space theme) ===
        ctx.fillStyle = '#0a0a1a';
        ctx.fillRect(0, 0, W, H);
        // Bintang kecil di background
        ctx.fillStyle = 'rgba(255,255,255,0.06)';
        for (let i = 0; i < 80; i++) {
            const x = (i * 137 + 50) % W;
            const y = (i * 251 + 30) % H;
            const r = 0.5 + (i % 3) * 0.5;
            ctx.beginPath();
            ctx.arc(x, y, r, 0, Math.PI * 2);
            ctx.fill();
        }

        // === Gambar makanan (bintang) ===
        for (const f of foods) {
            const grad = ctx.createRadialGradient(f.x-3, f.y-3, 2, f.x, f.y, f.radius+2);
            grad.addColorStop(0, '#ffd700');
            grad.addColorStop(0.7, '#f7971e');
            grad.addColorStop(1, '#e67e22');
            ctx.shadowColor = '#ffd700';
            ctx.shadowBlur = 18;
            // Bintang 5 sudut
            drawStar(ctx, f.x, f.y, 5, f.radius, f.radius * 0.5);
            ctx.shadowBlur = 0;
        }

        // === Gambar player (cacing) ===
        const segs = player.segments;
        // Gambar dari ekor ke kepala
        for (let i = segs.length - 1; i >= 0; i--) {
            const seg = segs[i];
            const isHead = (i === 0);
            const radius = isHead ? player.headSize : player.bodySize;
            // Warna gradasi: hijau ke emas
            const ratio = i / segs.length;
            const r = 30 + 80 * (1 - ratio);
            const g = 180 + 60 * ratio;
            const b = 40 + 30 * ratio;
            const color = `rgb(${r}, ${g}, ${b})`;
            const grad = ctx.createRadialGradient(seg.x-4, seg.y-4, 2, seg.x, seg.y, radius+2);
            grad.addColorStop(0, isHead ? '#7bed9f' : `rgb(${r+40}, ${g+20}, ${b+10})`);
            grad.addColorStop(0.6, color);
            grad.addColorStop(1, `rgb(${r-30}, ${g-30}, ${b-20})`);

            ctx.shadowColor = isHead ? '#7bed9f' : 'rgba(255,215,0,0.2)';
            ctx.shadowBlur = isHead ? 25 : 10;
            ctx.beginPath();
            ctx.arc(seg.x, seg.y, radius, 0, Math.PI * 2);
            ctx.fillStyle = grad;
            ctx.fill();
            ctx.shadowBlur = 0;

            // Mata di kepala
            if (isHead) {
                const eyeOff = 5;
                const angle = player.angle;
                for (let side = -1; side <= 1; side += 2) {
                    const ex = seg.x + Math.cos(angle + side * 0.5) * 6;
                    const ey = seg.y + Math.sin(angle + side * 0.5) * 6;
                    ctx.beginPath();
                    ctx.arc(ex, ey, 3.5, 0, Math.PI * 2);
                    ctx.fillStyle = '#fff';
                    ctx.fill();
                    ctx.beginPath();
                    ctx.arc(ex + Math.cos(angle) * 2, ey + Math.sin(angle) * 2, 1.8, 0, Math.PI * 2);
                    ctx.fillStyle = '#1a1a2e';
                    ctx.fill();
                }
                // Senyum kecil
                ctx.beginPath();
                ctx.arc(seg.x + Math.cos(angle) * 3, seg.y + Math.sin(angle) * 3 + 2, 4, 0.1, Math.PI - 0.1);
                ctx.strokeStyle = '#1a1a2e';
                ctx.lineWidth = 1.5;
                ctx.stroke();
            }
        }

        // === Efek sayap (dekorasi) ===
        const head2 = player.segments[0];
        const wingAngle = player.angle + Math.PI / 2;
        ctx.globalAlpha = 0.15 + 0.1 * Math.sin(Date.now() / 300);
        ctx.fillStyle = '#ffd700';
        ctx.shadowColor = '#ffd700';
        ctx.shadowBlur = 30;
        for (let side = -1; side <= 1; side += 2) {
            ctx.beginPath();
            const wx = head2.x + Math.cos(wingAngle) * side * 18;
            const wy = head2.y + Math.sin(wingAngle) * side * 18;
            const ww = 22 + 4 * Math.sin(Date.now() / 200 + side);
            ctx.ellipse(wx, wy, ww, 8, player.angle + side * 0.3, 0, Math.PI * 2);
            ctx.fillStyle = 'rgba(255, 215, 0, 0.25)';
            ctx.fill();
        }
        ctx.globalAlpha = 1;
        ctx.shadowBlur = 0;
    }

    // Helper: draw star
    function drawStar(ctx, cx, cy, spikes, outerR, innerR) {
        let rot = -Math.PI / 2;
        const step = Math.PI / spikes;
        ctx.beginPath();
        for (let i = 0; i < spikes * 2; i++) {
            const r = i % 2 === 0 ? outerR : innerR;
            const x = cx + Math.cos(rot) * r;
            const y = cy + Math.sin(rot) * r;
            if (i === 0) ctx.moveTo(x, y);
            else ctx.lineTo(x, y);
            rot += step;
        }
        ctx.closePath();
        ctx.fill();
    }

    // ============ UI UPDATE ============
    function updateUI() {
        lengthDisplay.textContent = player.segments.length;
        scoreDisplay.textContent = score;
    }

    // ============ GAME LOOP ============
    function gameLoop() {
        update();
        draw();
        requestAnimationFrame(gameLoop);
    }

    // ============ EVENT LISTENERS ============
    // Mouse
    canvas.addEventListener('mousemove', (e) => {
        const rect = canvas.getBoundingClientRect();
        const scaleX = canvas.width / rect.width;
        const scaleY = canvas.height / rect.height;
        mouseX = (e.clientX - rect.left) * scaleX;
        mouseY = (e.clientY - rect.top) * scaleY;
        mouseX = Math.max(0, Math.min(W, mouseX));
        mouseY = Math.max(0, Math.min(H, mouseY));
        mouseInside = true;
    });

    canvas.addEventListener('mouseleave', () => {
        mouseInside = false;
        // Biarkan arah terakhir
    });

    // Touch
    canvas.addEventListener('touchmove', (e) => {
        e.preventDefault();
        const rect = canvas.getBoundingClientRect();
        const touch = e.touches[0];
        const scaleX = canvas.width / rect.width;
        const scaleY = canvas.height / rect.height;
        mouseX = (touch.clientX - rect.left) * scaleX;
        mouseY = (touch.clientY - rect.top) * scaleY;
        mouseX = Math.max(0, Math.min(W, mouseX));
        mouseY = Math.max(0, Math.min(H, mouseY));
        mouseInside = true;
    }, { passive: false });

    canvas.addEventListener('touchstart', (e) => {
        e.preventDefault();
        const rect = canvas.getBoundingClientRect();
        const touch = e.touches[0];
        const scaleX = canvas.width / rect.width;
        const scaleY = canvas.height / rect.height;
        mouseX = (touch.clientX - rect.left) * scaleX;
        mouseY = (touch.clientY - rect.top) * scaleY;
        mouseX = Math.max(0, Math.min(W, mouseX));
        mouseY = Math.max(0, Math.min(H, mouseY));
        mouseInside = true;
    }, { passive: false });

    // Restart buttons
    function restartGame() {
        initGame();
    }

    document.getElementById('restartBtn').addEventListener('click', restartGame);
    document.getElementById('restartBigBtn').addEventListener('click', restartGame);

    // ============ START ============
    initGame();
    gameLoop();

    // Spawn food periodically
    setInterval(() => {
        if (gameRunning && foods.length < MAX_FOODS) {
            spawnFood();
        }
    }, 800);

    console.log('🐛 Eby Mau Terbang - Game siap!');
    console.log('🎯 Gerakkan mouse untuk mengarahkan Eby, makan bintang untuk tumbuh!');
</script>
</body>
</html>
