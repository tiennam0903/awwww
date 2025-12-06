<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>❤️</title>
<link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600;700&family=Poppins:wght@300;600&display=swap" rel="stylesheet">
<style>
/* NỀN VÀ FONT */
body {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    margin: 0;
    overflow: hidden;
    font-family: 'Poppins', sans-serif;
    /* NỀN HỒNG MỘNG MƠ */
    background: linear-gradient(180deg,
        #ffb6df 0%,
        #ffc5e9 30%,
        #ffe4f5 60%,
        #fff7fb 100%
    );
    color: #d14688;
}

/* ======= MÂY UYỂN CHUYỂN ======= */
.cloud {
    --s: 1;
    position: absolute;
    background: white;
    width: 200px;
    height: 70px;
    border-radius: 50px;
    opacity: 0.85;
    filter: drop-shadow(0 0 8px rgba(255,255,255,0.9));
    animation: moveCloud 45s linear infinite;
    transform: scale(var(--s));
    z-index: 5;
}

.cloud::before, .cloud::after {
    content: '';
    position: absolute;
    background: white;
    border-radius: 50%;
}
.cloud::before { width: 120px; height: 120px; top: -50px; left: 20px; }
.cloud::after { width: 140px; height: 140px; top: -40px; left: 70px; }

@keyframes moveCloud {
    0%   { transform: translateX(-300px) scale(var(--s)); }
    100% { transform: translateX(120vw) scale(var(--s)); }
}

/* ============= TRÁI TIM ĐANG ĐẬP ============= */
.heart-container {
    position: relative;
    z-index: 10;
    display: flex;
    justify-content: center;
    align-items: center;
    transition: transform 0.5s ease-out;
}

.beating-heart {
    font-size: 250px;
    color: #ff4d94;
    text-shadow: 0 0 20px rgba(255, 77, 148, 0.7);
    animation: heartBeat 1.2s infinite ease-in-out;
    cursor: pointer; /* Cho phép tương tác */
    transition: font-size 0.5s, opacity 0.5s;
}

@keyframes heartBeat {
    0% { transform: scale(1); }
    15% { transform: scale(1.1); }
    30% { transform: scale(1); }
    45% { transform: scale(1.1); }
    60% { transform: scale(1); }
    100% { transform: scale(1); }
}

/* ============= HỘP THÔNG BÁO TƯƠNG TÁC ============= */
.proposal-box {
    position: absolute;
    width: 350px;
    background: #fff0f5;
    border: 3px solid #ff9dcc;
    border-radius: 15px;
    padding: 25px;
    text-align: center;
    box-shadow: 0 10px 30px rgba(255, 100, 150, 0.5);
    z-index: 20;
    opacity: 0;
    transform: scale(0.5);
    pointer-events: none;
    transition: all 0.4s ease-in-out;
}

.proposal-box.active {
    opacity: 1;
    transform: scale(1);
    pointer-events: auto;
}

.proposal-text {
    font-family: 'Dancing Script', cursive;
    font-size: 2em;
    font-weight: 700;
    color: #e60073;
    margin-bottom: 20px;
}

.button-group {
    display: flex;
    justify-content: space-around;
}

.btn {
    padding: 10px 20px;
    border: none;
    border-radius: 8px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s;
    font-size: 1.1em;
}

#yes-btn {
    background-color: #ff4d94;
    color: white;
    box-shadow: 0 4px 0 #e60073;
}

#yes-btn:hover {
    background-color: #e60073;
    transform: translateY(-2px);
    box-shadow: 0 6px 0 #c2005a;
}

#no-btn {
    background-color: #fce4ec;
    color: #ff4d94;
    /* Dùng biến đổi để thu nhỏ */
    transform-origin: center;
}

#no-btn:hover {
    background-color: #f8bbd0;
}

/* MÀN HÌNH KẾT QUẢ ĐỒNG Ý */
#result-text {
    position: absolute;
    font-size: 3em;
    font-family: 'Dancing Script', cursive;
    font-weight: 700;
    color: #e60073;
    text-shadow: 2px 2px 5px rgba(255, 255, 255, 0.8);
    opacity: 0;
    transform: scale(0);
    transition: all 0.5s ease-out;
    z-index: 30;
}

#result-text.show {
    opacity: 1;
    transform: scale(1.5);
}

/* ============= ĐƯỜNG NHỊP TIM (ECG) ============= */
.ecg-line {
    position: absolute;
    width: 300px;
    height: 40px;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    overflow: hidden;
}

.ecg-path {
    position: absolute;
    height: 100%;
    width: 100%;
    background: url("data:image/svg+xml;charset=UTF-8,%3csvg viewBox='0 0 100 40' xmlns='http://www.w3.org/2000/svg'%3e%3cpath d='M0 20 L25 20 L30 15 L35 25 L40 20 L60 20 L65 10 L70 30 L75 20 L100 20' stroke='%23e60073' stroke-width='1.5' fill='none' /%3e%3c/svg%3e");
    background-repeat: repeat-x;
    background-size: 100px 40px;
    animation: moveECG 1.2s linear infinite;
}

@keyframes moveECG {
    0% { background-position-x: 0; }
    100% { background-position-x: -100px; }
}

/* HIỆU ỨNG RƠI TIM/SAO */
.fall {
    position: absolute;
    font-size: 30px;
    top: -50px;
    animation: falling linear infinite;
    pointer-events: none;
    z-index: 15;
    color: #ff88b8;
}

@keyframes falling {
    0% { transform: translateY(0) rotate(0deg); opacity: 1; }
    100% { transform: translateY(110vh) rotate(360deg); opacity: 0.5; }
}
</style>
</head>

<body>

<div class="cloud" style="top:40px; left:-50px; --s:1.1;"></div>
<div class="cloud" style="top:120px; left:-100px; --s:1.4; animation-delay:8s;"></div>
<div class="cloud" style="top:230px; left:-20px; --s:0.9; animation-delay:15s;"></div>
<div class="cloud" style="top:330px; left:-150px; --s:1.7; animation-delay:22s;"></div>
<div class="cloud" style="top:440px; left:-80px; --s:1;"></div>

<div class="heart-container">
    <div class="beating-heart" onclick="openProposal()">❤️</div>
    
    <div class="ecg-line">
        <div class="ecg-path"></div>
    </div>

    <div class="proposal-box" id="proposalBox">
        <div class="proposal-text">Thảo đồng ý làm công chúa của Nam nhaa</div>
        <div class="button-group">
            <button id="yes-btn" class="btn" onclick="handleYes()">ĐỒNG Ý</button>
            <button id="no-btn" class="btn" onclick="handleNo()">KHÔNG ĐỒNG Ý</button>
        </div>
    </div>

    <div id="result-text">Yeee ❤️❤️😍❤️❤️</div>
</div>

<script>
// Logic Nhịp Tim và Hiệu ứng rơi (Giữ nguyên)
let active = 0;
const max = 80;

function fall(icon){
    if(active >= max) return;
    const e = document.createElement("div");
    e.className = "fall";
    e.textContent = icon;
    e.style.left = Math.random()*100+"vw";
    const d = 5 + Math.random()*5;
    e.style.animationDuration = d+"s";
    e.style.opacity = 0.8 + Math.random()*0.2;
    document.body.appendChild(e);
    active++;
    setTimeout(()=>{ e.remove(); active--; }, d*1000);
}

setInterval(()=>fall("💖"), 600);
setInterval(()=>fall("✨"), 900);
setInterval(()=>fall("🌸"), 1200);

// LOGIC TƯƠNG TÁC MỚI
const heart = document.querySelector('.beating-heart');
const proposalBox = document.getElementById('proposalBox');
const resultText = document.getElementById('result-text');
const noButton = document.getElementById('no-btn');

let noAttempts = 0;

function openProposal() {
    heart.style.animation = 'none'; // Dừng tim đập khi hộp thoại mở
    proposalBox.classList.add('active');
}

function handleYes() {
    // 1. Trái tim nổ (Phóng to và biến mất)
    heart.style.transition = 'all 0.3s ease-out';
    heart.style.fontSize = '400px';
    heart.style.opacity = '0';
    heart.style.cursor = 'default';
    
    // 2. Hiện dòng chữ "yeee, cảm ơn"
    proposalBox.classList.remove('active');
    resultText.classList.add('show');

    // 3. Tăng cường hiệu ứng rơi khi đồng ý
    for(let i = 0; i < 50; i++) {
        setTimeout(() => fall("🎉"), Math.random() * 800);
        setTimeout(() => fall("👑"), Math.random() * 800);
        setTimeout(() => fall("💍"), Math.random() * 800);
    }
}

function handleNo() {
    noAttempts++;
    
    // 1. Ồ thu nhỏ lại kèm emoji buồn
    noButton.textContent = `KHÔNG ĐỒNG Ý 😭`;
    noButton.style.transform = `scale(${1 - 0.1 * noAttempts})`;
    
    // 2. Trái tim đập nhanh hơn (tùy chọn)
    heart.style.animationDuration = '0.6s'; 

    // 3. Khi nút quá nhỏ, reset hoặc ẩn đi
    if (noAttempts >= 5) {
        noButton.textContent = `Đừng mà, không có lựa chọn đó nữa! 😢`;
        noButton.disabled = true;
        noButton.style.cursor = 'default';
        noButton.style.transform = 'scale(1)';
    }
}
</script>

</body>
</html>
