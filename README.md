<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Nhịp Đập Vũ Trụ - Tặng Mẹ</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@1,600&family=Quicksand:wght@300;500&display=swap');

        body, html {
            margin: 0; padding: 0; width: 100%; height: 100%;
            background: #000; overflow: hidden;
            font-family: 'Quicksand', sans-serif;
            touch-action: none; /* Chống cuộn trang trên mobile */
        }

        #starfield {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%; z-index: 1;
        }

        /* Lớp sương mù mờ ảo */
        .nebula {
            position: absolute; top: 50%; left: 50%; width: 150vw; height: 150vw;
            transform: translate(-50%, -50%);
            background: radial-gradient(circle, rgba(255,183,197,0.15) 0%, transparent 60%);
            z-index: 2; pointer-events: none; transition: 2s ease-in-out;
            opacity: 0.5;
        }

        /* Khung chứa Lời Chúc (Ban đầu ẩn) */
        .message-container {
            position: absolute; top: 40%; left: 50%; transform: translate(-50%, -50%);
            z-index: 10; width: 85%; max-width: 600px; text-align: center;
            opacity: 0; filter: blur(20px);
            transition: opacity 3s ease, filter 3s ease, top 3s ease;
            pointer-events: none;
        }

        .message-container.revealed {
            opacity: 1; filter: blur(0); top: 50%;
        }

        h1 {
            font-family: 'Cormorant Garamond', serif; font-size: 4rem; margin: 0;
            background: linear-gradient(to right, #fff, #ffd1d8);
            -webkit-background-clip: text; -webkit-text-fill-color: transparent;
            text-shadow: 0 0 30px rgba(255,255,255,0.4);
        }

        p {
            font-size: 1.2rem; line-height: 2; color: #f0f0f0;
            font-weight: 300; margin-top: 20px;
            text-shadow: 0 0 10px rgba(0,0,0,0.8);
        }

        /* Nút Chạm & Giữ Thần Thánh */
        .hold-zone {
            position: absolute; bottom: 15%; left: 50%; transform: translateX(-50%);
            z-index: 20; display: flex; flex-direction: column; align-items: center;
            cursor: pointer;
        }

        .fingerprint {
            width: 80px; height: 80px; border-radius: 50%;
            background: rgba(255, 255, 255, 0.05);
            border: 2px solid rgba(255, 255, 255, 0.3);
            display: flex; justify-content: center; align-items: center;
            position: relative; box-shadow: 0 0 20px rgba(255, 183, 197, 0.2);
            transition: 0.3s;
        }

        .fingerprint::before {
            content: ''; position: absolute; width: 100%; height: 100%;
            border-radius: 50%; border: 2px solid #ffb7c5;
            transform: scale(1.2); opacity: 0; animation: pulseRing 2s infinite;
        }

        @keyframes pulseRing {
            0% { transform: scale(0.8); opacity: 0.8; }
            100% { transform: scale(1.5); opacity: 0; }
        }

        .hold-text {
            margin-top: 15px; font-size: 0.9rem; color: #aaa;
            letter-spacing: 3px; text-transform: uppercase;
            transition: 0.5s;
        }

        /* Hiệu ứng khi đang giữ ngón tay */
        body.holding .fingerprint {
            transform: scale(0.9); background: rgba(255, 183, 197, 0.2);
            border-color: #ffb7c5; box-shadow: 0 0 50px #ffb7c5;
        }
        body.holding .nebula { opacity: 1; transform: translate(-50%, -50%) scale(1.2); }
        body.holding .hold-text { color: #ffb7c5; font-weight: bold; letter-spacing: 5px; }
        
        /* Chữ ký */
        .signature {
            position: absolute; bottom: 20px; width: 100%; text-align: center;
            color: rgba(255,255,255,0.2); font-size: 0.7rem; letter-spacing: 2px; z-index: 5;
        }
    </style>
</head>
<body>

    <div class="nebula"></div>
    <canvas id="starfield"></canvas>

    <div class="message-container" id="secretMessage">
        <h1>Mẹ Yêu</h1>
        <p>Vũ trụ có hàng tỷ vì sao, nhưng với con, ánh sáng rực rỡ và ấm áp nhất luôn là tình yêu của Mẹ.<br><br>Cảm ơn Mẹ vì đã là người phụ nữ vĩ đại nhất trong cuộc đời con. Chúc Mẹ ngày 8/3 ngập tràn bình yên và hạnh phúc! ❤️</p>
    </div>

    <div class="hold-zone" id="holdBtn">
        <div class="fingerprint">❤️</div>
        <div class="hold-text" id="instruction">Chạm & Giữ</div>
    </div>

    <div class="signature">CREATED WITH INFINITE LOVE • 08.03.2026</div>

    <script>
        const canvas = document.getElementById('starfield');
        const ctx = canvas.getContext('2d');
        let stars = [];
        let speedMultiplier = 1; // Tốc độ sao rơi
        let isHolding = false;
        let holdTimer;
        let isRevealed = false;

        function resize() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }
        window.addEventListener('resize', resize);
        resize();

        class Star {
            constructor() {
                this.reset();
            }
            reset() {
                this.x = (Math.random() - 0.5) * canvas.width * 2;
                this.y = (Math.random() - 0.5) * canvas.height * 2;
                this.z = Math.random() * canvas.width;
                this.size = Math.random() * 1.5 + 0.5;
            }
            update() {
                this.z -= 2 * speedMultiplier; // Trôi về phía màn hình
                if (this.z <= 0) {
                    this.reset();
                    this.z = canvas.width;
                }
            }
            draw() {
                let x = (this.x / this.z) * canvas.width + canvas.width / 2;
                let y = (this.y / this.z) * canvas.height + canvas.height / 2;
                let radius = (1 - this.z / canvas.width) * this.size * (speedMultiplier > 1 ? 2 : 1);
                let opacity = (1 - this.z / canvas.width);

                ctx.beginPath();
                ctx.globalAlpha = opacity;
                ctx.fillStyle = speedMultiplier > 1 ? '#ffb7c5' : '#ffffff'; // Sao hóa hồng khi tăng tốc
                ctx.arc(x, y, radius, 0, Math.PI * 2);
                ctx.fill();

                // Tạo vệt sao kéo dài khi bay nhanh
                if (speedMultiplier > 1) {
                    let prevX = (this.x / (this.z + 10 * speedMultiplier)) * canvas.width + canvas.width / 2;
                    let prevY = (this.y / (this.z + 10 * speedMultiplier)) * canvas.height + canvas.height / 2;
                    ctx.beginPath();
                    ctx.moveTo(x, y);
                    ctx.lineTo(prevX, prevY);
                    ctx.strokeStyle = `rgba(255, 183, 197, ${opacity})`;
                    ctx.lineWidth = radius;
                    ctx.stroke();
                }
            }
        }

        for (let i = 0; i < 400; i++) stars.push(new Star());

        function animate() {
            ctx.fillStyle = speedMultiplier > 1 ? 'rgba(0, 0, 0, 0.2)' : 'rgba(0, 0, 0, 0.8)';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            
            stars.forEach(star => {
                star.update();
                star.draw();
            });
            requestAnimationFrame(animate);
        }
        animate();

        // Xử lý logic Chạm & Giữ
        const holdBtn = document.getElementById('holdBtn');
        const instruction = document.getElementById('instruction');

        function startHold(e) {
            if (e.type === 'touchstart') e.preventDefault(); // Ngăn cuộn màn hình
            if (isRevealed) return;
            
            isHolding = true;
            document.body.classList.add('holding');
            instruction.innerText = "Giữ để cảm nhận...";
            
            // Tăng tốc độ sao từ từ
            let speedInt = setInterval(() => {
                if(speedMultiplier < 15) speedMultiplier += 0.5;
            }, 50);

            // Sau 2.5 giây giữ liên tục, hiện điều kỳ diệu
            holdTimer = setTimeout(() => {
                clearInterval(speedInt);
                revealMagic();
            }, 2500);
        }

        function endHold(e) {
            if (e.type === 'touchend') e.preventDefault();
            if (isRevealed) return;
            
            isHolding = false;
            document.body.classList.remove('holding');
            instruction.innerText = "Chạm & Giữ";
            clearTimeout(holdTimer);
            speedMultiplier = 1; // Trả lại tốc độ cũ
        }

        function revealMagic() {
            isRevealed = true;
            document.body.classList.remove('holding');
            holdBtn.style.opacity = 0;
            holdBtn.style.pointerEvents = "none";
            
            // Đưa tốc độ sao về trạng thái trôi chậm lãng mạn
            speedMultiplier = 0.5;
            
            // Hiện lời chúc
            document.getElementById('secretMessage').classList.add('revealed');
        }

        // Hỗ trợ cả chuột (Máy tính) và Chạm (Điện thoại)
        holdBtn.addEventListener('mousedown', startHold);
        holdBtn.addEventListener('mouseup', endHold);
        holdBtn.addEventListener('mouseleave', endHold);

        holdBtn.addEventListener('touchstart', startHold, {passive: false});
        holdBtn.addEventListener('touchend', endHold);
        holdBtn.addEventListener('touchcancel', endHold);
    </script>
</body>
</html>
