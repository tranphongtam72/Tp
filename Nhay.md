<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>ATPhong🌊 - Độ Nhạy FF OB54</title>
<style>
    :root {
        --bg-main: #f2f5f9;
        --text-dark: #1d1d1f;
        --text-gray: #86868b;
        --rainbow-grad: linear-gradient(135deg, #ff1a1a, #ff7f00, #ffea00, #00e676, #00b0ff, #651fff, #ff1a1a);
    }

    * {
        box-sizing: border-box;
        margin: 0;
        padding: 0;
        font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        -webkit-tap-highlight-color: transparent;
    }

    body {
        background-color: var(--bg-main);
        color: var(--text-dark);
        min-height: 100vh;
        display: flex;
        flex-direction: column;
        overflow-x: hidden;
        overflow-y: auto;
        padding-bottom: 100px;
    }

    /* ===== LOGIN OVERLAY ===== */
    #login-overlay {
        position: fixed;
        top: 0;
        left: 0;
        right: 0;
        bottom: 0;
        background: linear-gradient(180deg, #EEF2F7 0%, #F8F9FC 100%);
        z-index: 99999;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        padding: 24px;
        transition: opacity 0.5s ease, transform 0.5s ease;
    }

    #login-overlay.hidden {
        opacity: 0;
        transform: scale(1.05);
        pointer-events: none;
    }

    .login-box {
        width: 100%;
        max-width: 340px;
        background: rgba(255, 255, 255, 0.9);
        border: 1px solid rgba(255, 255, 255, 1);
        backdrop-filter: blur(20px);
        -webkit-backdrop-filter: blur(20px);
        border-radius: 28px;
        padding: 26px 22px;
        text-align: center;
        box-shadow: 0 10px 30px rgba(0,0,0,0.05);
    }

    .login-box .logo {
        width: 72px;
        height: 72px;
        border-radius: 20px;
        object-fit: cover;
        margin-bottom: 12px;
        border: 1px solid rgba(255,255,255,0.8);
        box-shadow: 0 4px 12px rgba(0,0,0,0.04);
    }

    .login-box .title {
        font-size: 20px;
        font-weight: 700;
        margin-bottom: 4px;
        background: var(--rainbow-grad);
        background-size: 200% auto;
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        animation: flowRainbow 4s linear infinite;
    }

    .login-box .sub {
        font-size: 12px;
        color: var(--text-gray);
        margin-bottom: 20px;
    }

    .login-box .sub b {
        color: var(--text-dark);
    }

    .login-box input {
        width: 100%;
        padding: 14px 16px;
        background: rgba(255,255,255,0.7);
        border: 1px solid rgba(0,0,0,0.05);
        border-radius: 16px;
        color: var(--text-dark);
        font-size: 14px;
        font-weight: 600;
        text-align: center;
        outline: none;
        margin-bottom: 14px;
        box-shadow: inset 0 2px 4px rgba(0,0,0,0.02), 0 8px 18px rgba(0,0,0,0.03);
        transition: border-color 0.3s;
    }

    .login-box input:focus {
        border-color: #007aff;
    }

    .login-box input::placeholder {
        color: #aaa;
        font-weight: 400;
    }

    .login-box .btn-login {
        width: 100%;
        padding: 14px;
        background: var(--rainbow-grad);
        background-size: 300% 100%;
        border: none;
        border-radius: 14px;
        color: #fff;
        font-size: 15px;
        font-weight: 800;
        cursor: pointer;
        transition: all 0.3s;
        animation: flowRainbow 3s linear infinite;
    }

    .login-box .btn-login:active {
        transform: scale(0.97);
    }

    .login-box .btn-login:disabled {
        opacity: 0.6;
        transform: none;
    }

    .login-box .error-msg {
        color: #ff3b30;
        font-size: 12px;
        font-weight: 500;
        margin-top: 8px;
        min-height: 20px;
        opacity: 0;
        transition: opacity 0.3s;
    }

    .login-box .error-msg.show {
        opacity: 1;
    }

    .login-box .device-id {
        margin-top: 16px;
        font-size: 11px;
        color: var(--text-gray);
        background: rgba(0,0,0,0.03);
        padding: 8px 12px;
        border-radius: 10px;
        font-family: monospace;
        display: inline-block;
    }

    .login-box .device-id span {
        color: var(--text-dark);
        font-weight: 600;
    }

    /* ===== HEADER ===== */
    .header-rainbow {
        width: 100%;
        max-width: 300px;
        height: 4px;
        border-radius: 999px;
        background: var(--rainbow-grad);
        background-size: 300% 100%;
        animation: flowRainbow 3s linear infinite;
        margin-top: 4px;
    }

    header {
        position: sticky;
        top: 0;
        z-index: 999;
        background: rgba(242, 245, 249, 0.85);
        backdrop-filter: blur(35px) saturate(220%);
        -webkit-backdrop-filter: blur(35px) saturate(220%);
        border-bottom: 1px solid rgba(255, 255, 255, 0.7);
        padding: 16px;
        display: flex;
        align-items: center;
        gap: 14px;
    }

    .header-logo {
        width: 46px;
        height: 46px;
        border-radius: 14px;
        object-fit: cover;
        border: 1px solid rgba(255, 255, 255, 0.8);
        box-shadow: 0 4px 12px rgba(0,0,0,0.04);
    }

    .header-text {
        display: flex;
        flex-direction: column;
        gap: 2px;
        flex: 1;
    }

    .header-title {
        font-size: 16px;
        font-weight: 900;
        letter-spacing: -0.3px;
        background: var(--rainbow-grad);
        background-size: 200% auto;
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        animation: flowRainbow 4s linear infinite;
    }

    .header-subtitle {
        font-size: 11px;
        color: var(--text-gray);
        font-weight: 500;
    }

    .header-subtitle b {
        color: #000000;
        font-weight: 700;
    }

    .content-container {
        padding: 16px;
        flex: 1;
    }

    /* ===== DEVICE SELECTOR ===== */
    .section-title {
        font-size: 13px;
        font-weight: 700;
        color: var(--text-gray);
        text-transform: uppercase;
        letter-spacing: 0.6px;
        margin-bottom: 12px;
        margin-top: 16px;
        display: flex;
        align-items: center;
        gap: 8px;
    }

    .section-title::before {
        content: '';
        display: inline-block;
        width: 4px;
        height: 14px;
        background: var(--rainbow-grad);
        background-size: 200% auto;
        border-radius: 3px;
        animation: flowRainbow 4s linear infinite;
        box-shadow: 0 0 6px rgba(255, 26, 26, 0.4);
    }

    .device-selector {
        display: flex;
        flex-wrap: wrap;
        gap: 6px;
        margin-bottom: 16px;
        max-height: 180px;
        overflow-y: auto;
        padding: 4px;
    }

    .device-btn {
        padding: 8px 14px;
        background: rgba(255,255,255,0.7);
        border: 1px solid rgba(0,0,0,0.05);
        border-radius: 10px;
        color: var(--text-dark);
        font-size: 11px;
        font-weight: 600;
        cursor: pointer;
        transition: all 0.3s;
        white-space: nowrap;
        box-shadow: 0 2px 8px rgba(0,0,0,0.02);
    }

    .device-btn.active {
        background: var(--rainbow-grad);
        color: #fff;
        border-color: transparent;
        box-shadow: 0 4px 20px rgba(255,26,26,0.15);
        animation: flowRainbow 3s linear infinite;
        background-size: 300% 100%;
    }

    .device-btn:active { transform: scale(0.95); }
    .device-btn .icon { margin-right: 4px; }
    .device-btn .hz { 
        font-size: 9px; 
        color: #007aff; 
        background: rgba(0,122,255,0.1); 
        padding: 1px 6px; 
        border-radius: 10px; 
        margin-left: 4px; 
    }
    .device-btn.active .hz { color: #fff; background: rgba(255,255,255,0.2); }

    /* ===== DEVICE INFO ===== */
    .device-info {
        background: rgba(255,255,255,0.7);
        border-radius: 12px;
        padding: 12px 16px;
        margin-bottom: 16px;
        font-size: 13px;
        color: var(--text-gray);
        display: flex;
        justify-content: space-between;
        align-items: center;
        flex-wrap: wrap;
        gap: 6px;
        border: 1px solid rgba(0,0,0,0.03);
        box-shadow: 0 2px 8px rgba(0,0,0,0.02);
    }
    .device-info .name { color: var(--text-dark); font-weight: 600; }
    .device-info .hz { color: #007aff; font-size: 12px; }
    .device-info .maxsens { color: #ff9500; font-size: 12px; font-weight: 600; }

    /* ===== SENSITIVITY CARDS ===== */
    .glass-box {
        background: rgba(255, 255, 255, 0.85);
        border: 1px solid rgba(255, 255, 255, 0.8);
        backdrop-filter: blur(30px);
        -webkit-backdrop-filter: blur(30px);
        border-radius: 24px;
        padding: 4px 0;
        margin-bottom: 16px;
        box-shadow: 
            inset 0 3px 6px rgba(255, 255, 255, 1),
            inset 0 -2px 5px rgba(0, 0, 0, 0.02),
            0 12px 28px rgba(142, 142, 147, 0.18),
            0 2px 5px rgba(0, 0, 0, 0.03);
    }

    .sens-card {
        padding: 14px 16px;
        border-bottom: 1px solid rgba(0, 0, 0, 0.03);
        display: flex;
        justify-content: space-between;
        align-items: center;
    }

    .sens-card:last-child { border-bottom: none; }

    .sens-card .label {
        display: flex;
        flex-direction: column;
        gap: 2px;
    }
    .sens-card .label-text { font-size: 14px; font-weight: 600; color: var(--text-dark); }
    .sens-card .label-desc { font-size: 11px; color: var(--text-gray); }
    .sens-card .value {
        font-size: 20px;
        font-weight: 800;
        background: var(--rainbow-grad);
        background-size: 200% auto;
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        animation: flowRainbow 3s linear infinite;
        min-width: 45px;
        text-align: right;
    }
    .sens-card .value .max {
        font-size: 11px;
        color: var(--text-gray);
        font-weight: 400;
    }

    /* ===== CURSOR ===== */
    .cursor-card {
        padding: 16px;
        display: flex;
        justify-content: space-between;
        align-items: center;
        border-top: 1px solid rgba(0,0,0,0.03);
    }

    .cursor-card .title { 
        font-size: 14px; 
        font-weight: 600; 
        color: var(--text-dark); 
        display: flex; 
        align-items: center; 
        gap: 8px; 
    }
    .cursor-card .title .desc { font-size: 11px; color: var(--text-gray); font-weight: 400; }
    .cursor-card .value { 
        font-size: 28px; 
        font-weight: 800; 
        background: var(--rainbow-grad);
        background-size: 200% auto;
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        animation: flowRainbow 3s linear infinite;
        min-width: 50px; 
        text-align: right;
    }
    .cursor-card .value .unit { font-size: 14px; color: var(--text-gray); }

    /* ===== STATUS BAR ===== */
    .status-bar {
        background: rgba(0,0,0,0.03);
        border-radius: 8px;
        padding: 8px 12px;
        margin-top: 8px;
        font-size: 11px;
        color: var(--text-gray);
        display: flex;
        justify-content: space-between;
        align-items: center;
    }
    .status-bar .label { font-weight: 500; }
    .status-bar .value { color: var(--text-dark); font-weight: 600; }

    /* ===== BUTTONS ===== */
    .btn-primary {
        width: 100%;
        padding: 14px;
        background: var(--rainbow-grad);
        background-size: 300% 100%;
        border: none;
        border-radius: 14px;
        color: #fff;
        font-size: 15px;
        font-weight: 700;
        cursor: pointer;
        transition: all 0.3s;
        margin-top: 12px;
        animation: flowRainbow 3s linear infinite;
    }
    .btn-primary:active { transform: scale(0.97); }

    /* ===== TOAST ===== */
    .toast {
        position: fixed;
        bottom: 90px;
        left: 50%;
        transform: translateX(-50%) translateY(100px);
        background: rgba(0,0,0,0.8);
        backdrop-filter: blur(10px);
        color: #fff;
        padding: 12px 24px;
        border-radius: 12px;
        font-size: 14px;
        font-weight: 600;
        opacity: 0;
        transition: all 0.3s;
        pointer-events: none;
        z-index: 999;
        box-shadow: 0 8px 32px rgba(0,0,0,0.2);
    }
    .toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }

    /* ===== ANIMATIONS ===== */
    @keyframes flowRainbow { 
        0% { background-position: 0% 50%; } 
        50% { background-position: 100% 50%; } 
        100% { background-position: 0% 50%; } 
    }

    /* ===== RESPONSIVE ===== */
    @media (max-width: 480px) {
        .header-title { font-size: 17px; }
        .device-btn { font-size: 10px; padding: 6px 10px; }
        .sens-card { padding: 12px 14px; }
        .sens-card .label-text { font-size: 13px; }
        .sens-card .value { font-size: 17px; }
        .cursor-card .value { font-size: 22px; }
        .device-selector { max-height: 140px; }
        .header-rainbow { max-width: 200px; }
        .login-box { padding: 20px 16px; }
        .login-box .logo { width: 56px; height: 56px; }
    }
</style>
</head>
<body>

<!-- ===== LOGIN OVERLAY ===== -->
<div id="login-overlay">
    <div class="login-box">
        <img class="logo" src="https://files.catbox.moe/bhac43.webp" alt="Logo">
        <div class="title">ATPhong🌊</div>
        <div class="sub">Nhập mật khẩu để truy cập ứng dụng</div>
        
        <input type="password" id="passwordInput" placeholder="🔑 Nhập mật khẩu..." onkeydown="if(event.key==='Enter') login()">
        
        <button class="btn-login" id="loginBtn" onclick="login()">🔓 Đăng Nhập</button>
        
        <div class="error-msg" id="errorMsg">❌ Mật khẩu không chính xác!</div>
        
        <div class="device-id">🔑 UID: <span id="displayUID">383f97cb4d43d76a9a1935ea34bd6c60bcaf5131</span></div>
    </div>
</div>

<!-- ===== HEADER ===== -->
<header>
    <img class="header-logo" src="https://files.catbox.moe/bhac43.webp" alt="Logo">
    <div class="header-text">
        <div class="header-title">ATPhong🌊</div>
        <div class="header-rainbow"></div>
        <div class="header-subtitle">Version 1.0</div>
    </div>
</header>

<div class="content-container">
    
    <!-- ===== DEVICE SELECTOR ===== -->
    <div class="section-title">📱 Chọn thiết bị của bạn</div>
    <div class="device-selector" id="deviceSelector">
        <!-- Generated by JS -->
    </div>

    <!-- ===== DEVICE INFO ===== -->
    <div id="deviceInfo" class="device-info">
        <!-- Generated by JS -->
    </div>

    <!-- ===== SENSITIVITY ===== -->
    <div class="section-title">🎯 Độ nhạy đề xuất cho thiết bị (Max 200)</div>
    <div class="glass-box" id="sensitivityArea">
        <!-- Generated by JS -->
    </div>

    <!-- ===== TOAST ===== -->
    <div class="toast" id="toast">✅ Đã sao chép!</div>

</div>

<script>
    // ============================================================
    // PASSWORD
    // ============================================================
    const PASSWORD = "AnhTphong";

    // ============================================================
    // LOGIN
    // ============================================================
    function login() {
        const input = document.getElementById('passwordInput');
        const errorMsg = document.getElementById('errorMsg');
        const btn = document.getElementById('loginBtn');
        const password = input.value.trim();

        if (password === "") {
            errorMsg.textContent = '⚠️ Vui lòng nhập mật khẩu!';
            errorMsg.classList.add('show');
            return;
        }

        if (password === PASSWORD) {
            // Đăng nhập thành công
            errorMsg.classList.remove('show');
            btn.textContent = '✅ Đang đăng nhập...';
            btn.disabled = true;

            setTimeout(() => {
                document.getElementById('login-overlay').classList.add('hidden');
                btn.textContent = '🔓 Đăng Nhập';
                btn.disabled = false;
                // Lưu trạng thái đăng nhập
                localStorage.setItem('atphong_logged_in', 'true');
                showToast('✅ Chào mừng ATPhong🌊!');
            }, 600);
        } else {
            // Sai mật khẩu
            errorMsg.textContent = '❌ Mật khẩu không chính xác!';
            errorMsg.classList.add('show');
            input.value = '';
            input.focus();
            
            // Rung hiệu ứng
            input.style.animation = 'none';
            setTimeout(() => {
                input.style.animation = 'shake 0.4s ease';
            }, 10);
        }
    }

    // ===== THÊM HIỆU ỨNG SHAKE =====
    const style = document.createElement('style');
    style.textContent = `
        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-8px); }
            75% { transform: translateX(8px); }
        }
    `;
    document.head.appendChild(style);

    // ===== KIỂM TRA ĐĂNG NHẬP ĐÃ LƯU =====
    document.addEventListener('DOMContentLoaded', function() {
        const loggedIn = localStorage.getItem('atphong_logged_in');
        if (loggedIn === 'true') {
            document.getElementById('login-overlay').classList.add('hidden');
        }
        
        // Focus vào ô nhập mật khẩu
        document.getElementById('passwordInput').focus();
    });

    // ============================================================
    // DATA - TẤT CẢ DÒNG MÁY (OB54 - Max 200)
    // ============================================================
    const devices = {
        // ===== IPHONE CŨ (60Hz) =====
        'iphone2g': { name: 'iPhone 2G', icon: '📱', hz: 60, general: 200, redDot: 190, scope2x: 170, scope4x: 150, sniper: 110, freeLook: 185, cursorSpeed: 30 },
        'iphone3g': { name: 'iPhone 3G', icon: '📱', hz: 60, general: 195, redDot: 185, scope2x: 165, scope4x: 145, sniper: 105, freeLook: 180, cursorSpeed: 32 },
        'iphone3gs': { name: 'iPhone 3GS', icon: '📱', hz: 60, general: 190, redDot: 180, scope2x: 160, scope4x: 140, sniper: 100, freeLook: 175, cursorSpeed: 35 },
        'iphone4': { name: 'iPhone 4', icon: '📱', hz: 60, general: 185, redDot: 175, scope2x: 155, scope4x: 135, sniper: 95, freeLook: 170, cursorSpeed: 38 },
        'iphone4s': { name: 'iPhone 4S', icon: '📱', hz: 60, general: 180, redDot: 170, scope2x: 150, scope4x: 130, sniper: 90, freeLook: 165, cursorSpeed: 40 },
        'iphone5': { name: 'iPhone 5', icon: '📱', hz: 60, general: 175, redDot: 165, scope2x: 145, scope4x: 125, sniper: 85, freeLook: 160, cursorSpeed: 42 },
        'iphone5c': { name: 'iPhone 5c', icon: '📱', hz: 60, general: 175, redDot: 165, scope2x: 145, scope4x: 125, sniper: 85, freeLook: 160, cursorSpeed: 42 },
        'iphone5s': { name: 'iPhone 5s', icon: '📱', hz: 60, general: 170, redDot: 160, scope2x: 140, scope4x: 120, sniper: 80, freeLook: 155, cursorSpeed: 44 },
        'iphone6': { name: 'iPhone 6', icon: '📱', hz: 60, general: 165, redDot: 155, scope2x: 135, scope4x: 115, sniper: 78, freeLook: 150, cursorSpeed: 46 },
        'iphone6plus': { name: 'iPhone 6 Plus', icon: '📱', hz: 60, general: 163, redDot: 153, scope2x: 133, scope4x: 113, sniper: 76, freeLook: 148, cursorSpeed: 45 },
        'iphone6s': { name: 'iPhone 6s', icon: '📱', hz: 60, general: 160, redDot: 150, scope2x: 130, scope4x: 110, sniper: 75, freeLook: 145, cursorSpeed: 48 },
        'iphone6splus': { name: 'iPhone 6s Plus', icon: '📱', hz: 60, general: 158, redDot: 148, scope2x: 128, scope4x: 108, sniper: 73, freeLook: 143, cursorSpeed: 47 },
        'iphonese1': { name: 'iPhone SE (1st)', icon: '📱', hz: 60, general: 160, redDot: 150, scope2x: 130, scope4x: 110, sniper: 75, freeLook: 145, cursorSpeed: 48 },
        'iphone7': { name: 'iPhone 7', icon: '📱', hz: 60, general: 155, redDot: 145, scope2x: 125, scope4x: 105, sniper: 70, freeLook: 140, cursorSpeed: 50 },
        'iphone7plus': { name: 'iPhone 7 Plus', icon: '📱', hz: 60, general: 153, redDot: 143, scope2x: 123, scope4x: 103, sniper: 68, freeLook: 138, cursorSpeed: 49 },
        'iphone8': { name: 'iPhone 8', icon: '📱', hz: 60, general: 150, redDot: 140, scope2x: 120, scope4x: 100, sniper: 65, freeLook: 135, cursorSpeed: 52 },
        'iphone8plus': { name: 'iPhone 8 Plus', icon: '📱', hz: 60, general: 148, redDot: 138, scope2x: 118, scope4x: 98, sniper: 63, freeLook: 133, cursorSpeed: 51 },
        'iphonex': { name: 'iPhone X', icon: '📱', hz: 60, general: 145, redDot: 135, scope2x: 115, scope4x: 95, sniper: 60, freeLook: 130, cursorSpeed: 54 },
        'iphonexr': { name: 'iPhone XR', icon: '📱', hz: 60, general: 142, redDot: 132, scope2x: 112, scope4x: 92, sniper: 58, freeLook: 128, cursorSpeed: 53 },
        'iphonexs': { name: 'iPhone XS', icon: '📱', hz: 60, general: 140, redDot: 130, scope2x: 110, scope4x: 90, sniper: 56, freeLook: 126, cursorSpeed: 55 },
        'iphonexsmax': { name: 'iPhone XS Max', icon: '📱', hz: 60, general: 138, redDot: 128, scope2x: 108, scope4x: 88, sniper: 54, freeLook: 124, cursorSpeed: 54 },

        // ===== IPHONE 11-13 =====
        'iphone11': { name: 'iPhone 11', icon: '📱', hz: 60, general: 135, redDot: 125, scope2x: 105, scope4x: 85, sniper: 50, freeLook: 120, cursorSpeed: 58 },
        'iphone11pro': { name: 'iPhone 11 Pro', icon: '📱', hz: 60, general: 133, redDot: 123, scope2x: 103, scope4x: 83, sniper: 48, freeLook: 118, cursorSpeed: 60 },
        'iphone11promax': { name: 'iPhone 11 Pro Max', icon: '📱', hz: 60, general: 130, redDot: 120, scope2x: 100, scope4x: 80, sniper: 46, freeLook: 116, cursorSpeed: 59 },
        'iphonese2': { name: 'iPhone SE (2nd)', icon: '📱', hz: 60, general: 138, redDot: 128, scope2x: 108, scope4x: 88, sniper: 52, freeLook: 122, cursorSpeed: 56 },
        'iphone12': { name: 'iPhone 12', icon: '📱', hz: 60, general: 128, redDot: 118, scope2x: 98, scope4x: 78, sniper: 44, freeLook: 115, cursorSpeed: 62 },
        'iphone12mini': { name: 'iPhone 12 mini', icon: '📱', hz: 60, general: 130, redDot: 120, scope2x: 100, scope4x: 80, sniper: 46, freeLook: 117, cursorSpeed: 60 },
        'iphone12pro': { name: 'iPhone 12 Pro', icon: '📱', hz: 60, general: 126, redDot: 116, scope2x: 96, scope4x: 76, sniper: 42, freeLook: 113, cursorSpeed: 63 },
        'iphone12promax': { name: 'iPhone 12 Pro Max', icon: '📱', hz: 60, general: 124, redDot: 114, scope2x: 94, scope4x: 74, sniper: 40, freeLook: 111, cursorSpeed: 62 },
        'iphone13': { name: 'iPhone 13', icon: '📱', hz: 60, general: 125, redDot: 115, scope2x: 95, scope4x: 75, sniper: 41, freeLook: 112, cursorSpeed: 64 },
        'iphone13mini': { name: 'iPhone 13 mini', icon: '📱', hz: 60, general: 127, redDot: 117, scope2x: 97, scope4x: 77, sniper: 43, freeLook: 114, cursorSpeed: 62 },
        'iphone13pro': { name: 'iPhone 13 Pro', icon: '📱', hz: 120, general: 118, redDot: 108, scope2x: 88, scope4x: 68, sniper: 36, freeLook: 105, cursorSpeed: 70 },
        'iphone13promax': { name: 'iPhone 13 Pro Max', icon: '📱', hz: 120, general: 116, redDot: 106, scope2x: 86, scope4x: 66, sniper: 34, freeLook: 103, cursorSpeed: 69 },
        'iphonese3': { name: 'iPhone SE (3rd)', icon: '📱', hz: 60, general: 135, redDot: 125, scope2x: 105, scope4x: 85, sniper: 50, freeLook: 120, cursorSpeed: 58 },

        // ===== IPHONE 14-15 =====
        'iphone14': { name: 'iPhone 14', icon: '📱', hz: 60, general: 122, redDot: 112, scope2x: 92, scope4x: 72, sniper: 38, freeLook: 109, cursorSpeed: 66 },
        'iphone14plus': { name: 'iPhone 14 Plus', icon: '📱', hz: 60, general: 124, redDot: 114, scope2x: 94, scope4x: 74, sniper: 40, freeLook: 111, cursorSpeed: 64 },
        'iphone14pro': { name: 'iPhone 14 Pro', icon: '📱', hz: 120, general: 110, redDot: 100, scope2x: 80, scope4x: 60, sniper: 30, freeLook: 98, cursorSpeed: 75 },
        'iphone14promax': { name: 'iPhone 14 Pro Max', icon: '📱', hz: 120, general: 108, redDot: 98, scope2x: 78, scope4x: 58, sniper: 28, freeLook: 96, cursorSpeed: 74 },
        'iphone15': { name: 'iPhone 15', icon: '📱', hz: 60, general: 120, redDot: 110, scope2x: 90, scope4x: 70, sniper: 36, freeLook: 107, cursorSpeed: 68 },
        'iphone15plus': { name: 'iPhone 15 Plus', icon: '📱', hz: 60, general: 122, redDot: 112, scope2x: 92, scope4x: 72, sniper: 38, freeLook: 109, cursorSpeed: 66 },
        'iphone15pro': { name: 'iPhone 15 Pro', icon: '📱', hz: 120, general: 106, redDot: 96, scope2x: 76, scope4x: 56, sniper: 26, freeLook: 94, cursorSpeed: 78 },
        'iphone15promax': { name: 'iPhone 15 Pro Max', icon: '📱', hz: 120, general: 104, redDot: 94, scope2x: 74, scope4x: 54, sniper: 24, freeLook: 92, cursorSpeed: 77 },

        // ===== IPAD =====
        'ipad1': { name: 'iPad 1', icon: '📱', hz: 60, general: 195, redDot: 185, scope2x: 165, scope4x: 145, sniper: 105, freeLook: 180, cursorSpeed: 32 },
        'ipad2': { name: 'iPad 2', icon: '📱', hz: 60, general: 190, redDot: 180, scope2x: 160, scope4x: 140, sniper: 100, freeLook: 175, cursorSpeed: 35 },
        'ipad3': { name: 'iPad 3', icon: '📱', hz: 60, general: 185, redDot: 175, scope2x: 155, scope4x: 135, sniper: 95, freeLook: 170, cursorSpeed: 38 },
        'ipad4': { name: 'iPad 4', icon: '📱', hz: 60, general: 180, redDot: 170, scope2x: 150, scope4x: 130, sniper: 90, freeLook: 165, cursorSpeed: 40 },
        'ipadair1': { name: 'iPad Air 1', icon: '📱', hz: 60, general: 175, redDot: 165, scope2x: 145, scope4x: 125, sniper: 85, freeLook: 160, cursorSpeed: 42 },
        'ipadair2': { name: 'iPad Air 2', icon: '📱', hz: 60, general: 170, redDot: 160, scope2x: 140, scope4x: 120, sniper: 80, freeLook: 155, cursorSpeed: 44 },
        'ipadmini1': { name: 'iPad Mini 1', icon: '📱', hz: 60, general: 185, redDot: 175, scope2x: 155, scope4x: 135, sniper: 95, freeLook: 170, cursorSpeed: 38 },
        'ipadmini2': { name: 'iPad Mini 2', icon: '📱', hz: 60, general: 180, redDot: 170, scope2x: 150, scope4x: 130, sniper: 90, freeLook: 165, cursorSpeed: 40 },
        'ipadmini3': { name: 'iPad Mini 3', icon: '📱', hz: 60, general: 178, redDot: 168, scope2x: 148, scope4x: 128, sniper: 88, freeLook: 163, cursorSpeed: 41 },
        'ipadmini4': { name: 'iPad Mini 4', icon: '📱', hz: 60, general: 175, redDot: 165, scope2x: 145, scope4x: 125, sniper: 85, freeLook: 160, cursorSpeed: 42 },
        'ipadmini5': { name: 'iPad Mini 5', icon: '📱', hz: 60, general: 160, redDot: 150, scope2x: 130, scope4x: 110, sniper: 75, freeLook: 145, cursorSpeed: 48 },
        'ipadmini6': { name: 'iPad Mini 6', icon: '📱', hz: 60, general: 145, redDot: 135, scope2x: 115, scope4x: 95, sniper: 60, freeLook: 130, cursorSpeed: 54 },

        // ===== IPAD PRO =====
        'ipadpro97': { name: 'iPad Pro 9.7', icon: '📱', hz: 60, general: 155, redDot: 145, scope2x: 125, scope4x: 105, sniper: 70, freeLook: 140, cursorSpeed: 50 },
        'ipadpro105': { name: 'iPad Pro 10.5 (7,4)', icon: '📱', hz: 60, general: 140, redDot: 130, scope2x: 105, scope4x: 85, sniper: 58, freeLook: 125, cursorSpeed: 50 },
        'ipadpro11': { name: 'iPad Pro 11', icon: '📱', hz: 120, general: 115, redDot: 105, scope2x: 85, scope4x: 65, sniper: 35, freeLook: 102, cursorSpeed: 72 },
        'ipadpro11m2': { name: 'iPad Pro 11 M2', icon: '📱', hz: 120, general: 110, redDot: 100, scope2x: 80, scope4x: 60, sniper: 30, freeLook: 98, cursorSpeed: 75 },
        'ipadpro129': { name: 'iPad Pro 12.9', icon: '📱', hz: 120, general: 112, redDot: 102, scope2x: 82, scope4x: 62, sniper: 32, freeLook: 100, cursorSpeed: 73 },
        'ipadpro129m2': { name: 'iPad Pro 12.9 M2', icon: '📱', hz: 120, general: 108, redDot: 98, scope2x: 78, scope4x: 58, sniper: 28, freeLook: 96, cursorSpeed: 76 },
        'ipadair3': { name: 'iPad Air 3', icon: '📱', hz: 60, general: 155, redDot: 145, scope2x: 125, scope4x: 105, sniper: 70, freeLook: 140, cursorSpeed: 50 },
        'ipadair4': { name: 'iPad Air 4', icon: '📱', hz: 60, general: 135, redDot: 125, scope2x: 105, scope4x: 85, sniper: 50, freeLook: 120, cursorSpeed: 58 },
        'ipadair5': { name: 'iPad Air 5', icon: '📱', hz: 60, general: 125, redDot: 115, scope2x: 95, scope4x: 75, sniper: 41, freeLook: 112, cursorSpeed: 64 },
        'ipad10': { name: 'iPad 10th Gen', icon: '📱', hz: 60, general: 130, redDot: 120, scope2x: 100, scope4x: 80, sniper: 46, freeLook: 117, cursorSpeed: 60 }
    };

    // ============================================================
    // STATE
    // ============================================================
    let currentDevice = 'ipadpro105';

    // ============================================================
    // FUNCTIONS
    // ============================================================

    function loadDevices() {
        const container = document.getElementById('deviceSelector');
        container.innerHTML = '';
        
        const groups = {
            'iPhone Cũ': ['iphone2g','iphone3g','iphone3gs','iphone4','iphone4s','iphone5','iphone5c','iphone5s','iphone6','iphone6plus','iphone6s','iphone6splus','iphonese1','iphone7','iphone7plus','iphone8','iphone8plus','iphonex','iphonexr','iphonexs','iphonexsmax'],
            'iPhone 11-13': ['iphone11','iphone11pro','iphone11promax','iphonese2','iphone12','iphone12mini','iphone12pro','iphone12promax','iphone13','iphone13mini','iphone13pro','iphone13promax','iphonese3'],
            'iPhone 14-15': ['iphone14','iphone14plus','iphone14pro','iphone14promax','iphone15','iphone15plus','iphone15pro','iphone15promax'],
            'iPad': ['ipad1','ipad2','ipad3','ipad4','ipadair1','ipadair2','ipadmini1','ipadmini2','ipadmini3','ipadmini4','ipadmini5','ipadmini6','ipadair3','ipadair4','ipadair5','ipad10'],
            'iPad Pro': ['ipadpro97','ipadpro105','ipadpro11','ipadpro11m2','ipadpro129','ipadpro129m2']
        };

        Object.keys(groups).forEach(groupName => {
            const keys = groups[groupName];
            keys.forEach(key => {
                const device = devices[key];
                if (!device) return;
                const btn = document.createElement('button');
                btn.className = `device-btn ${key === currentDevice ? 'active' : ''}`;
                btn.innerHTML = `${device.icon} ${device.name} <span class="hz">${device.hz}Hz</span>`;
                btn.onclick = () => selectDevice(key);
                container.appendChild(btn);
            });
        });
    }

    function selectDevice(key) {
        currentDevice = key;
        loadDevices();
        updateDeviceInfo();
        loadSensitivity();
    }

    function updateDeviceInfo() {
        const device = devices[currentDevice];
        if (!device) return;
        document.getElementById('deviceInfo').innerHTML = `
            <span><span class="name">${device.icon} ${device.name}</span></span>
            <span>
                <span class="hz">📊 ${device.hz}Hz</span>
                <span class="maxsens">• Max 200</span>
                <span class="hz">• 🖱️ ${device.cursorSpeed}%</span>
            </span>
        `;
    }

    function loadSensitivity() {
        const device = devices[currentDevice];
        if (!device) return;

        const container = document.getElementById('sensitivityArea');
        
        const fields = [
            { key: 'general', label: 'General', desc: 'Di chuyển cơ bản' },
            { key: 'redDot', label: 'Red Dot', desc: 'Ống ngắm điểm đỏ' },
            { key: 'scope2x', label: '2x Scope', desc: 'Ống ngắm 2x' },
            { key: 'scope4x', label: '4x Scope', desc: 'Ống ngắm 4x' },
            { key: 'sniper', label: 'Sniper', desc: 'Ống ngắm bắn tỉa' },
            { key: 'freeLook', label: 'Free Look', desc: 'Nhìn xung quanh' }
        ];

        let html = '';
        
        fields.forEach(field => {
            const value = device[field.key] || 50;
            html += `
                <div class="sens-card">
                    <div class="label">
                        <span class="label-text">${field.label}</span>
                        <span class="label-desc">${field.desc}</span>
                    </div>
                    <span class="value">${value} <span class="max">/ 200</span></span>
                </div>
            `;
        });

        // ===== CURSOR SPEED =====
        const cursorVal = device.cursorSpeed || 50;
        let cursorStatus = 'Trung bình';
        let cursorEmoji = '⚖️';
        if (cursorVal <= 25) { cursorStatus = 'Rất chậm'; cursorEmoji = '🐢'; }
        else if (cursorVal <= 40) { cursorStatus = 'Chậm'; cursorEmoji = '🐇'; }
        else if (cursorVal <= 55) { cursorStatus = 'Trung bình'; cursorEmoji = '⚖️'; }
        else if (cursorVal <= 70) { cursorStatus = 'Nhanh'; cursorEmoji = '🚀'; }
        else { cursorStatus = 'Rất nhanh'; cursorEmoji = '⚡'; }

        html += `
            <div class="cursor-card">
                <div class="title">
                    🖱️ Tốc độ con trỏ
                    <span class="desc">Phù hợp với thiết bị</span>
                </div>
                <span class="value">${cursorVal}<span class="unit">%</span></span>
            </div>
        `;

        // ===== STATUS =====
        html += `
            <div class="status-bar">
                <span class="label">📊 Trạng thái</span>
                <span class="value">${cursorEmoji} ${cursorStatus}</span>
            </div>
        `;

        html += `
            <button class="btn-primary" onclick="copySensitivity()">📋 Sao Chép Cài Đặt</button>
        `;

        container.innerHTML = html;
    }

    function copySensitivity() {
        const device = devices[currentDevice];
        if (!device) return;
        
        const text = `
📱 ${device.icon} ${device.name} (${device.hz}Hz)
━━━━━━━━━━━━━━━━━━━━━━━━━━━
🎯 ĐỘ NHẠY (OB54 - Max 200):
• General: ${device.general}
• Red Dot: ${device.redDot}
• 2x Scope: ${device.scope2x}
• 4x Scope: ${device.scope4x}
• Sniper: ${device.sniper}
• Free Look: ${device.freeLook}
🖱️ Tốc độ con trỏ: ${device.cursorSpeed}% (${getCursorStatusText(device.cursorSpeed)})
━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ Đã sao chép!
        `;

        if (navigator.clipboard) {
            navigator.clipboard.writeText(text).then(() => {
                showToast('✅ Đã sao chép cài đặt của ' + device.name);
            }).catch(() => {
                copyFallback(text);
            });
        } else {
            copyFallback(text);
        }
    }

    function copyFallback(text) {
        const textarea = document.createElement('textarea');
        textarea.value = text;
        document.body.appendChild(textarea);
        textarea.select();
        document.execCommand('copy');
        document.body.removeChild(textarea);
        showToast('✅ Đã sao chép cài đặt của ' + devices[currentDevice].name);
    }

    function getCursorStatusText(value) {
        if (value <= 25) return 'Rất chậm 🐢';
        if (value <= 40) return 'Chậm 🐇';
        if (value <= 55) return 'Trung bình ⚖️';
        if (value <= 70) return 'Nhanh 🚀';
        return 'Rất nhanh ⚡';
    }

    function showToast(message) {
        const toast = document.getElementById('toast');
        toast.textContent = message;
        toast.classList.add('show');
        clearTimeout(toast._timeout);
        toast._timeout = setTimeout(() => toast.classList.remove('show'), 2500);
    }

    // ============================================================
    // INIT
    // ============================================================
    document.addEventListener('DOMContentLoaded', function() {
        loadDevices();
        updateDeviceInfo();
        loadSensitivity();
    });
</script>

</body>
</html>
