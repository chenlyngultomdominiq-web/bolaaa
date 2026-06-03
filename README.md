<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>⚡ Bola Pantul Classic | Game Paddle & Bola</title>
    <style>
        * {
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background: linear-gradient(135deg, #0a1f1e 0%, #06212e 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Segoe UI', 'Poppins', 'Courier New', monospace;
            margin: 0;
            padding: 20px;
        }

        .game-wrapper {
            background: rgba(0, 0, 0, 0.4);
            border-radius: 56px;
            padding: 20px 24px 24px 24px;
            backdrop-filter: blur(3px);
            box-shadow: 0 20px 35px rgba(0, 0, 0, 0.5), inset 0 1px 1px rgba(255,255,240,0.1);
        }

        canvas {
            display: block;
            margin: 0 auto;
            border-radius: 28px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.5), 0 0 0 3px rgba(255, 200, 100, 0.5);
            cursor: none;
            background: #03061a;
        }

        .dashboard {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 18px;
            margin-bottom: 8px;
            gap: 18px;
            flex-wrap: wrap;
            justify-content: center;
        }

        .stats-card {
            background: #0f172ad9;
            backdrop-filter: blur(8px);
            padding: 6px 24px;
            border-radius: 60px;
            display: flex;
            gap: 36px;
            font-weight: bold;
            letter-spacing: 1px;
            color: #f3efcf;
            font-size: 1.25rem;
            border: 1px solid #ffcd7e55;
        }

        .stats-card div {
            display: flex;
            align-items: baseline;
            gap: 8px;
        }

        .stats-card span {
            color: #ffcd7e;
            font-size: 1.8rem;
            font-weight: 800;
            text-shadow: 0 0 5px #ffaa33;
        }

        button {
            background: #ff9f4a;
            border: none;
            font-weight: bold;
            font-size: 1.1rem;
            padding: 8px 28px;
            border-radius: 50px;
            color: #1e2a2a;
            font-family: inherit;
            cursor: pointer;
            transition: 0.2s;
            box-shadow: 0 5px 0 #a35117;
            letter-spacing: 1px;
        }

        button:active {
            transform: translateY(2px);
            box-shadow: 0 2px 0 #a35117;
        }

        .control-hint {
            background: #00000066;
            border-radius: 32px;
            padding: 6px 18px;
            font-size: 0.8rem;
            font-weight: 500;
            color: #dddbb0;
            backdrop-filter: blur(4px);
            display: inline-flex;
            gap: 18px;
        }

        .status-badge {
            background: #010a15cc;
            padding: 5px 20px;
            border-radius: 32px;
            font-weight: bold;
            font-size: 0.9rem;
            letter-spacing: 1px;
        }

        @media (max-width: 750px) {
            .stats-card { gap: 20px; padding: 5px 18px; font-size: 1rem; }
            .stats-card span { font-size: 1.4rem; }
            button { padding: 6px 20px; font-size: 0.9rem; }
        }
    </style>
</head>
<body>
<div>
    <div class="game-wrapper">
        <canvas id="gameCanvas" width="800" height="550"></canvas>
        <div class="dashboard">
            <div class="stats-card">
                <div>🏆 SKOR <span id="scoreValue">0</span></div>
                <div>❤️ NYAWA <span id="livesValue">3</span></div>
                <div>🎯 TERTINGGI <span id="highScoreValue">0</span></div>
            </div>
            <button id="resetButton">🔄 MULAI ULANG</button>
        </div>
        <div style="display: flex; justify-content: space-between; align-items: center; margin-top: 12px; flex-wrap: wrap; gap: 10px;">
            <div class="control-hint">
                🎮 <strong>←  →</strong> atau <strong>MOUSE / GESER</strong>
            </div>
            <div class="status-badge" id="gameStatusText">✨ BERMAIN</div>
        </div>
    </div>
</div>

<script>
    (function(){
        // ---------- KANVAS ----------
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        
        // DIMENSI tetap
        const W = 800;
        const H = 550;
        
        // ---------- ELEMEN UI ----------
        const scoreSpan = document.getElementById('scoreValue');
        const livesSpan = document.getElementById('livesValue');
        const highScoreSpan = document.getElementById('highScoreValue');
        const resetBtn = document.getElementById('resetButton');
        const gameStatusSpan = document.getElementById('gameStatusText');
        
        // ---------- VARIABEL GAME ----------
        let score = 0;
        let lives = 3;
        let highScore = 0;
        let gameActive = true;      // true = permainan berjalan, false = game over / menang (tapi mode klasik hanya game over jika nyawa habis)
        
        // ----- PADDLE -----
        const PADDLE_W = 110;
        const PADDLE_H = 16;
        let paddleX = (W - PADDLE_W) / 2;
        const PADDLE_Y = H - PADDLE_H - 15;
        const PADDLE_SPEED = 8.2;
        
        // kontrol
        let leftPressed = false;
        let rightPressed = false;
        
        // ----- BOLA -----
        let ball = {
            x: W/2,
            y: H - 65,
            r: 7,
            dx: 3.2,
            dy: -3.8
        };
        
        const BASE_BALL_SPEED = 3.4;
        
        // ----- DINDING (wall bounce & nyawa) -----
        // efek partikel kecil (seru)
        let particles = [];
        
        // ----- HIGHSCORE dari localStorage -----
        function loadHighScore() {
            let stored = localStorage.getItem('bolaPaddleHighScore');
            if(stored && !isNaN(parseInt(stored))) {
                highScore = parseInt(stored);
                highScoreSpan.innerText = highScore;
            } else {
                highScore = 0;
                highScoreSpan.innerText = "0";
            }
        }
        
        function updateHighScoreUI() {
            highScoreSpan.innerText = highScore;
            if(score > highScore) {
                highScore = score;
                highScoreSpan.innerText = highScore;
                localStorage.setItem('bolaPaddleHighScore', highScore);
            }
        }
        
        // update score & cek highscore
        function addScore(points) {
            score += points;
            scoreSpan.innerText = score;
            if(score > highScore) {
                updateHighScoreUI();
            }
        }
        
        function resetGame() {
            score = 0;
            lives = 3;
            gameActive = true;
            scoreSpan.innerText = "0";
            livesSpan.innerText = "3";
            gameStatusSpan.innerText = "⚡ BERMAIN";
            gameStatusSpan.style.color = "#b9f6ca";
            // reset paddle posisi
            paddleX = (W - PADDLE_W) / 2;
            // reset bola sepenuhnya
            resetBallPosition(false);
            // partikel clear
            particles = [];
            leftPressed = false;
            rightPressed = false;
            // update highscore display (biar tetap di UI tertinggi yg tersimpan)
            loadHighScore();
            // jika score saat reset 0, highscore sudah sesuai
        }
        
        // reset bola setelah mati atau awal ronde
        function resetBallPosition(lostLife = true) {
            ball.x = W/2;
            ball.y = H - 65;
            // arah acak dengan kecenderungan ke atas, tapi tidak terlalu datar
            let angle = (Math.random() * Math.PI / 2.2) - Math.PI / 4.2; // -40° hingga +40° dari sumbu Y negatif
            let speed = BASE_BALL_SPEED;
            let dirX = Math.sin(angle);
            let dirY = -Math.cos(angle);
            ball.dx = dirX * speed;
            ball.dy = dirY * speed;
            // hindari kecepatan horizontal terlalu kecil
            if(Math.abs(ball.dx) < 1.4) ball.dx = ball.dx > 0 ? 1.7 : -1.7;
            if(ball.dy > -1.5) ball.dy = -2.8;
        }
        
        // Kehilangan nyawa karena bola jatuh ke bawah
        function loseLife() {
            if(!gameActive) return;
            lives--;
            livesSpan.innerText = lives;
            
            // efek partikel sedih saat jatuh
            for(let i=0;i<14;i++) {
                particles.push({
                    x: ball.x,
                    y: ball.y,
                    vx: (Math.random() - 0.5)*4,
                    vy: (Math.random() - 0.5)*3 + 1,
                    life: 0.75,
                    size: Math.random()*4 + 2,
                    color: `hsl(${Math.random() * 20 + 340}, 80%, 65%)`
                });
            }
            
            if(lives <= 0) {
                gameActive = false;
                gameStatusSpan.innerText = "💀 GAME OVER 💀";
                gameStatusSpan.style.color = "#ffa07a";
                // update highscore final saat game over
                updateHighScoreUI();
            } else {
                // masih punya nyawa, reset bola
                resetBallPosition(true);
                gameActive = true;   // pastikan aktif
                gameStatusSpan.innerText = "❤️ -1 NYAWA";
                gameStatusSpan.style.color = "#ffbb88";
                setTimeout(() => {
                    if(gameActive && lives>0) {
                        gameStatusSpan.innerText = "🎾 BERMAIN";
                        gameStatusSpan.style.color = "#b9f6ca";
                    } else if(lives<=0){
                        gameStatusSpan.innerText = "💀 GAME OVER 💀";
                    }
                }, 900);
            }
        }
        
        // update skor berdasarkan pantulan paddle (setiap pantulan paddle menambah 1 poin)
        let lastPaddleHitFrame = false;
        
        // ----- KOLISI DENGAN PADDLE & DINDING + UPDATE SKOR PANTUL -----
        function updateBallPhysics() {
            if(!gameActive) return;
            
            // gerakan bola
            ball.x += ball.dx;
            ball.y += ball.dy;
            
            // DINDING KIRI KANAN
            if(ball.x + ball.r >= W) {
                ball.x = W - ball.r;
                ball.dx = -ball.dx;
                addBounceParticle();
            } else if(ball.x - ball.r <= 0) {
                ball.x = ball.r;
                ball.dx = -ball.dx;
                addBounceParticle();
            }
            
            // DINDING ATAS
            if(ball.y - ball.r <= 0) {
                ball.y = ball.r;
                ball.dy = -ball.dy;
                addBounceParticle();
            }
            
            // CEK JATUH (bawah)
            if(ball.y + ball.r >= H) {
                loseLife();
                return;
            }
            
            // PANTUL PADDLE + skor tambahan (skill point)
            const ballBottom = ball.y + ball.r;
            const paddleTop = PADDLE_Y;
            const paddleLeft = paddleX;
            const paddleRight = paddleX + PADDLE_W;
            
            if(ballBottom >= paddleTop && ball.y - ball.r <= paddleTop + PADDLE_H &&
               ball.x + ball.r >= paddleLeft && ball.x - ball.r <= paddleRight) {
                // hitung impact point untuk efek sudut
                let hitPos = (ball.x - paddleLeft) / PADDLE_W; // 0..1
                // mapping sudut antara -0.75 hingga 0.75 radian (memberikan efek lebih seru)
                let angle = (hitPos - 0.5) * 1.5;
                let currentSpeed = Math.hypot(ball.dx, ball.dy);
                let newSpeed = Math.min(7.8, Math.max(BASE_BALL_SPEED, currentSpeed * 1.008));
                let newDirX = Math.sin(angle);
                let newDirY = -Math.cos(angle);
                ball.dx = newDirX * newSpeed;
                ball.dy = newDirY * newSpeed;
                // sedikit koreksi agar tidak menempel
                ball.y = paddleTop - ball.r;
                
                // TAMBAH SKOR setiap pantulan paddle (gameplay klasik seru)
                addScore(1);
                // tambah partikel gemerlap
                for(let i=0;i<6;i++) {
                    particles.push({
                        x: ball.x,
                        y: ball.y-2,
                        vx: (Math.random()-0.5)*2.5,
                        vy: (Math.random()-0.5)*2 - 1.2,
                        life: 0.55,
                        size: 2 + Math.random()*3,
                        color: `hsl(${45 + Math.random()*30}, 85%, 65%)`
                    });
                }
                // efek suara visual "ding"
                lastPaddleHitFrame = true;
            }
        }
        
        function addBounceParticle() {
            for(let i=0;i<3;i++) {
                particles.push({
                    x: ball.x,
                    y: ball.y,
                    vx: (Math.random()-0.5)*1.8,
                    vy: (Math.random()-0.5)*1.8,
                    life: 0.4,
                    size: 2,
                    color: "#aaffdd"
                });
            }
        }
        
        // update paddle berdasarkan input
        function updatePaddleMove() {
            if(!gameActive) return;
            if(leftPressed && paddleX > 0) {
                paddleX = Math.max(0, paddleX - PADDLE_SPEED);
            }
            if(rightPressed && paddleX < W - PADDLE_W) {
                paddleX = Math.min(W - PADDLE_W, paddleX + PADDLE_SPEED);
            }
        }
        
        // ----- PARTIKEL efek -----
        function updateParticles() {
            for(let i=0; i<particles.length; i++) {
                particles[i].x += particles[i].vx;
                particles[i].y += particles[i].vy;
                particles[i].life -= 0.025;
                if(particles[i].life <= 0 || particles[i].y > H+80 || particles[i].x < -80 || particles[i].x > W+80) {
                    particles.splice(i,1);
                    i--;
                }
            }
        }
        
        // ----- GAMBAR SEMUANYA (UI cantik)-----
        function draw() {
            ctx.clearRect(0, 0, W, H);
            
            // background gradasi dinamis
            let grad = ctx.createLinearGradient(0, 0, 0, H);
            grad.addColorStop(0, "#020617");
            grad.addColorStop(1, "#0a1a32");
            ctx.fillStyle = grad;
            ctx.fillRect(0, 0, W, H);
            
            // bintang-bintang berkedip
            ctx.fillStyle = "white";
            for(let i=0;i<250;i++) {
                let flicker = 0.4 + Math.sin(Date.now() * 0.002 + i) * 0.25;
                ctx.globalAlpha = flicker * 0.7;
                ctx.fillRect( (i*311)%W, (i*73)%H, 1.5, 1.5);
            }
            ctx.globalAlpha = 1;
            
            // ----- GAMBAR PADDLE (glossy)-----
            ctx.shadowBlur = 8;
            ctx.shadowColor = "#ffaa55";
            ctx.fillStyle = "#ffb45e";
            ctx.beginPath();
            ctx.roundRect(paddleX, PADDLE_Y, PADDLE_W, PADDLE_H, 12);
            ctx.fill();
            ctx.fillStyle = "#ffdd99";
            ctx.beginPath();
            ctx.roundRect(paddleX+6, PADDLE_Y-3, PADDLE_W-12, 5, 4);
            ctx.fill();
            ctx.fillStyle = "#c97e2a";
            ctx.beginPath();
            ctx.roundRect(paddleX+3, PADDLE_Y+PADDLE_H-4, PADDLE_W-6, 3, 3);
            ctx.fill();
            
            // ----- BOLA dengan efek glowing -----
            ctx.shadowBlur = 14;
            ctx.shadowColor = "orange";
            ctx.beginPath();
            ctx.arc(ball.x, ball.y, ball.r, 0, Math.PI*2);
            ctx.fillStyle = "#ffcf4a";
            ctx.fill();
            ctx.beginPath();
            ctx.arc(ball.x-1.2, ball.y-1.5, ball.r*0.35, 0, Math.PI*2);
            ctx.fillStyle = "#fffbd0";
            ctx.fill();
            ctx.shadowBlur = 2;
            
            // ----- partikel (efek ledakan kecil) -----
            for(let p of particles) {
                ctx.globalAlpha = Math.min(0.85, p.life * 1.2);
                ctx.fillStyle = p.color || "#ffa24b";
                ctx.beginPath();
                ctx.arc(p.x, p.y, p.size * p.life, 0, Math.PI*2);
                ctx.fill();
            }
            ctx.globalAlpha = 1;
            ctx.shadowBlur = 0;
            
            // ----- garis bantu + nyawa visual hati -----
            ctx.font = "bold 22px 'Segoe UI'";
            for(let i=0; i<lives; i++) {
                ctx.fillStyle = "#ff7272";
                ctx.fillText("❤️", 18 + i*34, 44);
            }
            
            // jika game over, tampilkan overlay
            if(!gameActive) {
                ctx.font = "bold 34 system-ui, 'Segoe UI'";
                ctx.fillStyle = "#ffdd99";
                ctx.shadowBlur = 12;
                ctx.shadowColor = "#000000";
                ctx.fillText("GAME OVER", W/2-115, H/2-35);
                ctx.font = "18px monospace";
                ctx.fillStyle = "#ffca7a";
                ctx.fillText("Klik 'MULAI ULANG' untuk bermain", W/2-150, H/2+30);
                ctx.shadowBlur = 0;
            }
            
            // Score besar di pojok kanan atas sebagai estetika
            ctx.font = "bold 28monospace";
            ctx.fillStyle = "#ffe2aa";
            ctx.shadowBlur = 4;
            ctx.fillText("⚡"+score, W-80, 55);
            ctx.font = "12px monospace";
            ctx.fillStyle = "#bbaa77";
            ctx.fillText("HIGH SCORE", W-105, 88);
            ctx.font = "bold 20monospace";
            ctx.fillStyle = "#ffd966";
            ctx.fillText(highScore, W-78, 112);
            ctx.shadowBlur = 0;
        }
        
        // helper roundRect
        if (!CanvasRenderingContext2D.prototype.roundRect) {
            CanvasRenderingContext2D.prototype.roundRect = function(x, y, w, h, r) {
                if (w < 2 * r) r = w / 2;
                if (h < 2 * r) r = h / 2;
                this.moveTo(x+r, y);
                this.lineTo(x+w-r, y);
                this.quadraticCurveTo(x+w, y, x+w, y+r);
                this.lineTo(x+w, y+h-r);
                this.quadraticCurveTo(x+w, y+h, x+w-r, y+h);
                this.lineTo(x+r, y+h);
                this.quadraticCurveTo(x, y+h, x, y+h-r);
                this.lineTo(x, y+r);
                this.quadraticCurveTo(x, y, x+r, y);
                return this;
            };
        }
        
        // ----- EVENT HANDLER (Keyboard, Mouse, Touch) -----
        function keyDownHandler(e) {
            if(e.key === 'ArrowLeft') {
                leftPressed = true;
                e.preventDefault();
            } else if(e.key === 'ArrowRight') {
                rightPressed = true;
                e.preventDefault();
            }
        }
        
        function keyUpHandler(e) {
            if(e.key === 'ArrowLeft') leftPressed = false;
            if(e.key === 'ArrowRight') rightPressed = false;
        }
        
        // mouse move (kontrol paddle langsung)
        let mouseOnCanvas = false;
        function mouseMoveHandler(e) {
            if(!gameActive) return;
            const rect = canvas.getBoundingClientRect();
            const scaleX = canvas.width / rect.width;
            let mouseX = (e.clientX - rect.left) * scaleX;
            mouseX = Math.min(Math.max(mouseX, 0), W);
            let newPaddle = mouseX - PADDLE_W/2;
            paddleX = Math.min(Math.max(newPaddle, 0), W - PADDLE_W);
        }
        
        function touchMoveHandler(e) {
        
