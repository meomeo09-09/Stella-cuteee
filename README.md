# Stella-cuteee
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Trạm Nhân Vật</title>
    <!-- Font chữ Serif lãng mạn + Sans mềm mại hỗ trợ chuẩn tiếng Việt -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,600;0,700;1,400;1,600&display=swap" rel="stylesheet">

    <style>
        :root {
            --bg-color: #14050a;
            --bg-grad: radial-gradient(circle at 15% 10%, rgba(225, 29, 72, 0.22), transparent 45%),
                       radial-gradient(circle at 85% 85%, rgba(190, 18, 60, 0.18), transparent 45%);
            --card-bg: #200a12;
            --card-soft: rgba(255, 255, 255, 0.04);
            --text-color: #fff0f3;
            --text-muted: #d4a5b2;
            --accent: #e11d48;
            --accent-2: #fb7185;
            --accent-text: #ffffff;
            --border: rgba(251, 113, 133, 0.22);
            --radius: 22px;
            --shadow: 0 12px 32px rgba(0, 0, 0, 0.35);
            --bg-image: none;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            font-family: 'Be Vietnam Pro', sans-serif;
            background-color: var(--bg-color);
            background-image: var(--bg-image), var(--bg-grad);
            background-size: cover;
            background-attachment: fixed;
            color: var(--text-color);
            min-height: 100vh;
            overflow-x: hidden;
            transition: background-color 0.35s ease, color 0.35s ease;
        }

        .serif {
            font-family: 'Playfair Display', Georgia, serif;
        }

        /* Hiệu ứng rơi (Particles) */
        #particles-layer {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 5;
            overflow: hidden;
        }

        .particle {
            position: absolute;
            top: -40px;
            font-size: 18px;
            opacity: 0.7;
            user-select: none;
            animation: fallDown linear infinite;
            filter: drop-shadow(0 2px 6px rgba(0,0,0,0.25));
        }

        @keyframes fallDown {
            0% { transform: translateY(-10vh) translateX(0) rotate(0deg); opacity: 0; }
            15% { opacity: 0.8; }
            85% { opacity: 0.7; }
            100% { transform: translateY(110vh) translateX(30px) rotate(360deg); opacity: 0; }
        }

        /* ================= MÀN HÌNH CHÀO (SPLASH) ================= */
        #splashScreen {
            position: fixed;
            inset: 0;
            z-index: 200;
            background-color: var(--bg-color);
            background-image: var(--bg-image), var(--bg-grad);
            background-size: cover;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 28px;
            text-align: center;
            transition: opacity 0.5s ease, transform 0.5s ease;
        }

        #splashScreen.hidden {
            opacity: 0;
            pointer-events: none;
            transform: scale(1.04);
        }

        .splash-top-btn {
            position: absolute;
            top: 20px;
            right: 20px;
        }

        .emblem-circle {
            width: 58px;
            height: 58px;
            border-radius: 50%;
            background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.22), var(--card-bg));
            border: 1.5px solid var(--border);
            display: inline-flex;
            align-items: center;
            justify-content: center;
            font-size: 26px;
            box-shadow: 0 0 24px rgba(225, 29, 72, 0.35);
            position: relative;
        }

        .emblem-wrap {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 14px;
            margin-bottom: 16px;
        }

        .emblem-line {
            width: 44px;
            height: 1.5px;
            background: linear-gradient(90deg, transparent, var(--accent-2), transparent);
        }

        .splash-title {
            font-size: clamp(2rem, 8vw, 3rem);
            color: var(--accent-2);
            margin-bottom: 14px;
            text-shadow: 0 4px 20px rgba(225, 29, 72, 0.3);
        }

        .splash-subtitle {
            max-width: 420px;
            font-size: 1.02rem;
            line-height: 1.65;
            font-style: italic;
            color: var(--text-muted);
            margin-bottom: 34px;
        }

        /* ================= NÚT & THÀNH PHẦN CHUNG ================= */
        .pill-btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 7px;
            padding: 10px 18px;
            border-radius: 999px;
            font-size: 0.86rem;
            font-weight: 600;
            cursor: pointer;
            border: 1px solid var(--border);
            background: var(--card-soft);
            color: var(--text-color);
            backdrop-filter: blur(8px);
            text-decoration: none;
            transition: all 0.22s ease;
        }

        .pill-btn:active { transform: scale(0.95); }

        .pill-btn.primary {
            background: linear-gradient(135deg, var(--accent), var(--accent-2));
            color: var(--accent-text);
            border-color: transparent;
            box-shadow: 0 6px 20px rgba(225, 29, 72, 0.35);
        }

        .pill-btn.primary:hover {
            filter: brightness(1.08);
            transform: translateY(-1px);
        }

        .pill-btn.lg {
            padding: 14px 30px;
            font-size: 1rem;
        }

        /* ================= HEADER STICKY ================= */
        .topbar {
            position: sticky;
            top: 0;
            z-index: 50;
            background: rgba(20, 5, 10, 0.78);
            backdrop-filter: blur(14px);
            border-bottom: 1px solid var(--border);
            padding: 12px 16px;
        }

        body.light-mode .topbar {
            background: rgba(255, 245, 247, 0.85);
        }

        .topbar-inner {
            max-width: 1050px;
            margin: 0 auto;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
        }

        .brand-mini {
            font-size: 1.18rem;
            font-weight: 700;
            color: var(--accent-2);
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
            cursor: pointer;
        }

        .top-actions {
            display: flex;
            gap: 8px;
            align-items: center;
        }

        /* ================= NỘI DUNG CHÍNH ================= */
        .main-wrap {
            max-width: 1050px;
            margin: 0 auto;
            padding: 18px 14px 110px;
            position: relative;
            z-index: 10;
        }

        /* Hero Banner Card */
        .hero-card {
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: var(--radius);
            padding: 26px 18px;
            text-align: center;
            box-shadow: var(--shadow);
            position: relative;
            overflow: hidden;
            margin-bottom: 22px;
        }

        .hero-card::before {
            content: '';
            position: absolute;
            top: -50px;
            left: -40px;
            width: 160px;
            height: 160px;
            background: radial-gradient(circle, var(--accent), transparent 70%);
            opacity: 0.22;
            pointer-events: none;
        }

        .hero-card::after {
            content: '';
            position: absolute;
            bottom: -50px;
            right: -40px;
            width: 170px;
            height: 170px;
            background: radial-gradient(circle, var(--accent-2), transparent 70%);
            opacity: 0.18;
            pointer-events: none;
        }

        .hero-title {
            font-size: clamp(1.75rem, 6.5vw, 2.35rem);
            color: var(--accent-2);
            margin-bottom: 8px;
        }

        .hero-sub {
            font-size: 0.94rem;
            font-style: italic;
            color: var(--text-muted);
            line-height: 1.55;
            max-width: 480px;
            margin: 0 auto 18px;
        }

        .quote-banner {
            background: var(--card-soft);
            border: 1px solid var(--border);
            border-radius: 18px;
            padding: 12px 16px;
            max-width: 560px;
            margin: 0 auto 18px;
            font-size: 0.86rem;
            font-style: italic;
            color: var(--text-color);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            line-height: 1.5;
        }

        .hero-controls {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 8px;
        }

        .hero-controls .pill-btn {
            padding: 8px 14px;
            font-size: 0.8rem;
        }

        /* ================= KHU VỰC DANH SÁCH CHAR ================= */
        .section-head {
            display: flex;
            align-items: center;
            gap: 12px;
            margin-bottom: 14px;
        }

        .section-head .emblem-circle {
            width: 44px;
            height: 44px;
            font-size: 20px;
            flex-shrink: 0;
        }

        .section-head h2 {
            font-size: 1.55rem;
            line-height: 1.2;
        }

        .section-head p {
            font-size: 0.82rem;
            font-style: italic;
            color: var(--text-muted);
        }

        .toolbar-row {
            display: flex;
            gap: 10px;
            margin-bottom: 12px;
            flex-wrap: wrap;
        }

        .search-wrap {
            flex: 1;
            min-width: 170px;
            position: relative;
        }

        .search-wrap input {
            width: 100%;
            padding: 11px 14px 11px 38px;
            border-radius: 999px;
            border: 1px solid var(--border);
            background: var(--card-bg);
            color: var(--text-color);
            font-size: 0.88rem;
            outline: none;
        }

        .search-wrap input:focus {
            border-color: var(--accent-2);
        }

        .search-wrap span {
            position: absolute;
            left: 14px;
            top: 50%;
            transform: translateY(-50%);
            opacity: 0.7;
            font-size: 0.9rem;
        }

        /* Thanh lọc thể loại */
        .filter-box {
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: 20px;
            padding: 8px;
            display: flex;
            flex-wrap: wrap;
            gap: 6px;
            margin-bottom: 12px;
        }

        .cat-pill {
            padding: 7px 14px;
            border-radius: 999px;
            border: none;
            background: transparent;
            color: var(--text-muted);
            font-size: 0.82rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s;
        }

        .cat-pill.active {
            background: linear-gradient(135deg, var(--accent), var(--accent-2));
            color: var(--accent-text);
            box-shadow: 0 4px 12px rgba(225, 29, 72, 0.3);
        }

        .fav-filter-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 16px;
            gap: 8px;
        }

        /* ================= LƯỚI THẺ CHAR (2 CỘT TRÊN ĐIỆN THOẠI) ================= */
        .char-grid {
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 12px;
        }

        @media (min-width: 720px) {
            .char-grid {
                grid-template-columns: repeat(3, minmax(0, 1fr));
                gap: 18px;
            }
        }

        @media (min-width: 1000px) {
            .char-grid {
                grid-template-columns: repeat(4, minmax(0, 1fr));
            }
        }

        .char-card {
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: var(--radius);
            overflow: hidden;
            display: flex;
            flex-direction: column;
            box-shadow: var(--shadow);
            transition: transform 0.25s ease, border-color 0.25s ease;
        }

        .char-card:hover {
            transform: translateY(-4px);
            border-color: var(--accent-2);
        }

        .char-poster {
            position: relative;
            width: 100%;
            aspect-ratio: 3 / 4;
            background: rgba(0, 0, 0, 0.25);
            overflow: hidden;
        }

        .char-poster img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.45s ease;
        }

        .char-card:hover .char-poster img {
            transform: scale(1.05);
        }

        .poster-overlay {
            position: absolute;
            inset: 0;
            background: linear-gradient(to top, rgba(15, 4, 8, 0.92) 0%, rgba(15, 4, 8, 0.25) 45%, transparent 100%);
            display: flex;
            flex-direction: column;
            justify-content: flex-end;
            padding: 12px 10px 10px;
        }

        .badge-top-left {
            position: absolute;
            top: 8px;
            left: 8px;
            background: linear-gradient(135deg, var(--accent), var(--accent-2));
            color: var(--accent-text);
            font-size: 0.68rem;
            font-weight: 700;
            padding: 4px 9px;
            border-radius: 999px;
            max-width: 65%;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
            box-shadow: 0 4px 10px rgba(0,0,0,0.3);
        }

        .poster-top-right {
            position: absolute;
            top: 8px;
            right: 8px;
            display: flex;
            flex-direction: column;
            gap: 6px;
        }

        .circle-icon-btn {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            border: 1px solid rgba(255,255,255,0.22);
            background: rgba(20, 5, 10, 0.58);
            backdrop-filter: blur(6px);
            color: #fff;
            font-size: 0.85rem;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: transform 0.2s, background 0.2s;
        }

        .circle-icon-btn:active { transform: scale(0.9); }
        .circle-icon-btn.liked {
            background: var(--accent);
            border-color: var(--accent-2);
        }

        .char-meta-line {
            font-size: 0.7rem;
            color: #f3cdd7;
            margin-bottom: 3px;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .char-title {
            font-size: 1.08rem;
            font-weight: 700;
            color: #ffffff;
            line-height: 1.25;
            text-shadow: 0 2px 8px rgba(0,0,0,0.6);
        }

        .char-info {
            padding: 11px 10px 12px;
            display: flex;
            flex-direction: column;
            flex: 1;
            gap: 8px;
        }

        .char-quote {
            font-size: 0.78rem;
            font-style: italic;
            line-height: 1.45;
            color: var(--text-color);
            display: -webkit-box;
            -webkit-line-clamp: 3;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }

        .char-tags {
            font-size: 0.72rem;
            line-height: 1.45;
            color: var(--text-muted);
            flex: 1;
            display: -webkit-box;
            -webkit-line-clamp: 3;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }

        .char-btn-row {
            display: flex;
            gap: 6px;
            margin-top: 4px;
        }

        .char-btn-row .pill-btn {
            flex: 1;
            padding: 8px 6px;
            font-size: 0.76rem;
            border-radius: 14px;
            white-space: nowrap;
        }

        /* ================= THANH NHẠC NỔI & POPUP LỜI CHÚC ================= */
        .music-bar {
            position: fixed;
            bottom: 16px;
            left: 14px;
            z-index: 60;
            background: rgba(25, 7, 13, 0.86);
            backdrop-filter: blur(12px);
            border: 1px solid var(--border);
            border-radius: 999px;
            padding: 6px 14px 6px 8px;
            display: flex;
            align-items: center;
            gap: 8px;
            box-shadow: 0 8px 24px rgba(0,0,0,0.35);
            color: #fff;
            font-size: 0.78rem;
        }

        body.light-mode .music-bar {
            background: rgba(255, 255, 255, 0.92);
            color: var(--text-color);
        }

        .music-disc {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--accent), var(--accent-2));
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.85rem;
            color: #fff;
            cursor: pointer;
            border: none;
        }

        .music-disc.playing {
            animation: spin 4s linear infinite;
        }

        @keyframes spin { to { transform: rotate(360deg); } }

        .music-link {
            color: var(--accent-2);
            text-decoration: none;
            font-weight: 700;
            margin-left: 2px;
        }

        .wish-toast {
            position: fixed;
            bottom: 68px;
            left: 50%;
            transform: translateX(-50%) translateY(20px);
            width: calc(100% - 28px);
            max-width: 400px;
            background: var(--card-bg);
            border: 1px solid var(--accent-2);
            border-radius: 20px;
            padding: 14px 16px;
            box-shadow: 0 16px 40px rgba(0, 0, 0, 0.45);
            z-index: 70;
            opacity: 0;
            pointer-events: none;
            transition: all 0.3s ease;
        }

        .wish-toast.show {
            opacity: 1;
            pointer-events: auto;
            transform: translateX(-50%) translateY(0);
        }

        .wish-toast-head {
            display: flex;
            justify-content: space-between;
            align-items: center;
            color: var(--accent-2);
            font-size: 0.8rem;
            font-weight: 700;
            margin-bottom: 6px;
        }

        .wish-toast p {
            font-size: 0.86rem;
            font-style: italic;
            line-height: 1.5;
        }

        /* ================= MODALS ================= */
        .modal-bg {
            position: fixed;
            inset: 0;
            background: rgba(8, 2, 5, 0.72);
            backdrop-filter: blur(6px);
            z-index: 300;
            display: none;
            align-items: flex-end;
            justify-content: center;
            padding: 0;
        }

        @media (min-width: 600px) {
            .modal-bg { align-items: center; padding: 16px; }
        }

        .modal-bg.open { display: flex; }

        .modal-sheet {
            background: var(--card-bg);
            color: var(--text-color);
            border: 1px solid var(--border);
            width: 100%;
            max-width: 500px;
            max-height: 88vh;
            overflow-y: auto;
            border-radius: 26px 26px 0 0;
            padding: 20px 18px 28px;
            box-shadow: 0 -10px 40px rgba(0,0,0,0.45);
            animation: slideUp 0.25s ease;
        }

        @media (min-width: 600px) {
            .modal-sheet { border-radius: 26px; }
        }

        @keyframes slideUp {
            from { transform: translateY(40px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }

        .modal-head {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 16px;
        }

        .modal-head h3 {
            font-size: 1.25rem;
            color: var(--accent-2);
        }

        .tabs-row {
            display: flex;
            gap: 6px;
            background: var(--card-soft);
            padding: 5px;
            border-radius: 999px;
            border: 1px solid var(--border);
            margin-bottom: 16px;
        }

        .tab-btn {
            flex: 1;
            padding: 8px 10px;
            border-radius: 999px;
            border: none;
            background: transparent;
            color: var(--text-muted);
            font-size: 0.8rem;
            font-weight: 700;
            cursor: pointer;
        }

        .tab-btn.active {
            background: var(--accent);
            color: var(--accent-text);
        }

        .tab-panel { display: none; }
        .tab-panel.active { display: block; }

        .field { margin-bottom: 13px; }
        .field label {
            display: block;
            font-size: 0.8rem;
            font-weight: 600;
            color: var(--text-muted);
            margin-bottom: 5px;
        }

        .input {
            width: 100%;
            padding: 10px 13px;
            border-radius: 14px;
            border: 1px solid var(--border);
            background: rgba(0, 0, 0, 0.18);
            color: var(--text-color);
            font-family: inherit;
            font-size: 0.88rem;
            outline: none;
        }

        body.light-mode .input {
            background: rgba(255, 255, 255, 0.85);
        }

        .input:focus { border-color: var(--accent-2); }

        .row-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
        }

        .preset-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 8px;
            margin-bottom: 14px;
        }

        .preset-btn {
            padding: 10px 12px;
            border-radius: 14px;
            border: 1px solid var(--border);
            background: var(--card-soft);
            color: var(--text-color);
            font-size: 0.8rem;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 6px;
        }

        .color-dot {
            width: 14px;
            height: 14px;
            border-radius: 50%;
            display: inline-block;
            border: 1px solid rgba(255,255,255,0.4);
        }

        .color-picker-card {
            background: var(--card-soft);
            border: 1px solid var(--border);
            border-radius: 14px;
            padding: 8px 10px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            font-size: 0.8rem;
        }

        .color-picker-card input[type="color"] {
            width: 28px;
            height: 28px;
            border: none;
            background: none;
            cursor: pointer;
        }

        .img-preview {
            margin-top: 8px;
            width: 100%;
            height: 130px;
            border-radius: 14px;
            border: 1px dashed var(--border);
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            font-size: 0.8rem;
            color: var(--text-muted);
        }

        .img-preview img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        /* Modal Lật Thẻ Ngẫu Nhiên */
        .random-result {
            text-align: center;
        }

        .random-poster {
            width: 185px;
            height: 245px;
            margin: 0 auto 14px;
            border-radius: 20px;
            overflow: hidden;
            border: 2px solid var(--accent-2);
            box-shadow: 0 12px 30px rgba(225, 29, 72, 0.35);
            animation: flipIn 0.5s ease;
        }

        .random-poster img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        @keyframes flipIn {
            0% { transform: rotateY(90deg) scale(0.85); opacity: 0; }
            100% { transform: rotateY(0deg) scale(1); opacity: 1; }
        }

        .empty-box {
            grid-column: 1 / -1;
            text-align: center;
            padding: 40px 18px;
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: var(--radius);
        }
    </style>
</head>
<body>

    <!-- Lớp hiệu ứng icon rơi -->
    <div id="particles-layer"></div>

    <!-- Màn hình chào giống ảnh 3 -->
    <section id="splashScreen">
        <button class="pill-btn splash-top-btn" onclick="toggleLightDark()" id="splashModeBtn">☀️ Ban mai</button>

        <div class="emblem-wrap">
            <span class="emblem-line"></span>
            <div class="emblem-circle" id="splashIcon">🍒</div>
            <span class="emblem-line"></span>
        </div>

        <h1 class="serif splash-title" id="splashTitle">Trạm Của Tôi</h1>
        <p class="serif splash-subtitle" id="splashSubtitle">
            “một góc nhỏ, vạn câu chuyện. Một thế giới riêng cùng những nhân vật đặc biệt”
        </p>

        <button class="pill-btn primary lg" onclick="enterStation()">
            <span id="splashBtnIcon">🍒</span> Bước Vào Trạm →
        </button>
    </section>

    <!-- Thanh trên cùng -->
    <header class="topbar">
        <div class="topbar-inner">
            <div class="serif brand-mini" id="topBrand" onclick="showSplash()">Trạm Của Tôi</div>
            <div class="top-actions">
                <button class="pill-btn" style="padding: 8px 12px;" onclick="openSettingsModal()">🎨 Sửa Trạm</button>
                <button class="pill-btn primary" style="padding: 8px 13px;" onclick="openCharModal()">＋ Thêm Char</button>
            </div>
        </div>
    </header>

    <!-- Nội dung chính -->
    <main class="main-wrap">
        <!-- Thẻ Hero giống ảnh 1 -->
        <section class="hero-card">
            <div class="emblem-wrap">
                <span class="emblem-line"></span>
                <div class="emblem-circle" id="heroIcon">🍒</div>
                <span class="emblem-line"></span>
            </div>

            <h1 class="serif hero-title" id="heroTitle">Trạm Của Tôi</h1>
            <p class="serif hero-sub" id="heroSubtitle">
                “một góc nhỏ, vạn câu chuyện. Một thế giới riêng cùng những nhân vật đặc biệt”
            </p>

            <div class="quote-banner">
                <span>✨</span>
                <span id="heroQuote">“Dù hôm nay thế nào, mong bạn luôn bình an và có những giấc mơ thật ngọt ngào.”</span>
            </div>

            <div class="hero-controls">
                <button class="pill-btn" onclick="pickWish(true)">✨ Hái lời chúc</button>
                <button class="pill-btn" onclick="toggleParticles()" id="particleBtn">🍒 Hiệu ứng: Bật</button>
                <button class="pill-btn" onclick="toggleLightDark()" id="modeBtn">☀️ Ban mai</button>
                <button class="pill-btn" onclick="openSettingsModal('theme')">🎨 Đổi Theme</button>
            </div>
        </section>

        <!-- Khu vực danh sách Char giống ảnh 2 -->
        <section>
            <div class="section-head">
                <div class="emblem-circle" id="gardenIcon">🍒</div>
                <div>
                    <h2 class="serif" id="gardenTitle">Vườn Char</h2>
                    <p id="gardenSub">Chọn một nhân vật đặc biệt để ghé thăm và trò chuyện ♡</p>
                </div>
            </div>

            <div class="toolbar-row">
                <div class="search-wrap">
                    <span>🔍</span>
                    <input type="text" id="searchInput" placeholder="Tìm tên char, tag, câu thoại..." oninput="renderChars()">
                </div>
                <button class="pill-btn primary" onclick="openRandomPicker()">
                    🎲 Lật thẻ ngẫu nhiên
                </button>
            </div>

            <!-- Danh mục thể loại tự động sinh ra từ Char của bạn -->
            <div class="filter-box" id="categoryTabs"></div>

            <div class="fav-filter-row">
                <button class="pill-btn" id="favFilterBtn" onclick="toggleFavFilter()" style="padding: 7px 14px; font-size: 0.8rem;">
                    ❤️ Yêu thích (0)
                </button>
                <span style="font-size: 0.78rem; color: var(--text-muted);" id="charCountLabel">0 nhân vật</span>
            </div>

            <!-- Lưới thẻ 2 cột trên điện thoại -->
            <div class="char-grid" id="charGrid"></div>
        </section>
    </main>

    <!-- Thanh nhạc mini góc dưới trái -->
    <div class="music-bar" id="musicBar">
        <button class="music-disc" id="musicPlayBtn" onclick="toggleMusic()" title="Phát/Tạm dừng nhạc">🎵</button>
        <span id="musicLabel">Nhạc</span>
        <a id="musicMvLink" href="#" target="_blank" class="music-link" style="display:none;">MV ↗</a>
        <audio id="bgAudio" loop></audio>
    </div>

    <!-- Popup lời chúc góc dưới -->
    <div class="wish-toast" id="wishToast">
        <div class="wish-toast-head">
            <span>✨ Lời nhắn gửi bạn</span>
            <button onclick="closeWishToast()" style="background:none;border:none;color:inherit;cursor:pointer;font-size:1rem;">✕</button>
        </div>
        <p id="wishToastText"></p>
    </div>

    <!-- ================= MODAL THÊM / SỬA CHAR ================= -->
    <div class="modal-bg" id="charModal" onclick="backdropClose(event, 'charModal')">
        <div class="modal-sheet">
            <div class="modal-head">
                <h3 class="serif" id="charModalTitle">Thêm Char Mới</h3>
                <button class="circle-icon-btn" onclick="closeModal('charModal')">✕</button>
            </div>

            <form id="charForm" onsubmit="saveChar(event)">
                <input type="hidden" id="cId">

                <div class="field">
                    <label>Tên nhân vật *</label>
                    <input type="text" id="cName" class="input" placeholder="VD: Tần Mộ Châu, Cố Trầm Chu..." required>
                </div>

                <div class="row-2">
                    <div class="field">
                        <label>Thể loại (tạo tab lọc)</label>
                        <input type="text" id="cCategory" class="input" placeholder="VD: Tổng tài, Thanh xuân...">
                    </div>
                    <div class="field">
                        <label>Nhãn góc ảnh (tùy chọn)</label>
                        <input type="text" id="cBadge" class="input" placeholder="VD: ✨ Mới chín, Hot...">
                    </div>
                </div>

                <div class="field">
                    <label>Link chính (Nút "Vào Chat") *</label>
                    <input type="url" id="cLink" class="input" placeholder="https://character.ai/..." required>
                </div>

                <div class="row-2">
                    <div class="field">
                        <label>Tên nút phụ (tùy chọn)</label>
                        <input type="text" id="cSubBtnName" class="input" placeholder="VD: Điện Thoại / Info">
                    </div>
                    <div class="field">
                        <label>Link nút phụ (tùy chọn)</label>
                        <input type="url" id="cSubLink" class="input" placeholder="https://...">
                    </div>
                </div>

                <div class="field">
                    <label>Hình ảnh nhân vật (dán link hoặc tải từ máy)</label>
                    <div style="display:flex; gap:8px;">
                        <input type="text" id="cImg" class="input" placeholder="Dán link ảnh..." oninput="previewCharImg()">
                        <label class="pill-btn" style="padding: 8px 12px; white-space:nowrap; border-radius:14px;">
                            📷 Ảnh
                            <input type="file" accept="image/*" style="display:none;" onchange="uploadCharImg(event)">
                        </label>
                    </div>
                    <div class="img-preview" id="cImgPreview">Xem trước ảnh</div>
                </div>

                <div class="field">
                    <label>Câu thoại mở đầu (in nghiêng)</label>
                    <textarea id="cQuote" class="input" rows="2" placeholder="“Nếu biết trước tương lai, anh vẫn sẽ yêu em...”"></textarea>
                </div>

                <div class="field">
                    <label>Tag / Mô tả linh tinh</label>
                    <textarea id="cTags" class="input" rows="2" placeholder="VD: ngọt sủng · drama · simp vợ · chữa lành..."></textarea>
                </div>

                <div style="display:flex; gap:10px; margin-top:16px;">
                    <button type="button" id="deleteCharBtn" class="pill-btn" style="color:#fb7185; display:none;" onclick="deleteCurrentChar()">🗑 Xóa</button>
                    <button type="submit" class="pill-btn primary" style="flex:1;">Lưu Nhân Vật</button>
                </div>
            </form>
        </div>
    </div>

    <!-- ================= MODAL SỬA TRẠM & CHỈNH THEME ================= -->
    <div class="modal-bg" id="settingsModal" onclick="backdropClose(event, 'settingsModal')">
        <div class="modal-sheet">
            <div class="modal-head">
                <h3 class="serif">Tùy Chỉnh Trạm & Theme</h3>
                <button class="circle-icon-btn" onclick="closeModal('settingsModal')">✕</button>
            </div>

            <div class="tabs-row">
                <button class="tab-btn active" onclick="switchSettingsTab('info', this)">✨ Thông tin</button>
                <button class="tab-btn" onclick="switchSettingsTab('theme', this)">🎨 Theme</button>
                <button class="tab-btn" onclick="switchSettingsTab('extra', this)">🎵 Khác</button>
            </div>

            <!-- TAB 1: THÔNG TIN TRẠM -->
            <div class="tab-panel active" id="tab-info">
                <div class="field">
                    <label>Tên Trạm (Tiêu đề lớn)</label>
                    <input type="text" id="sTitle" class="input" oninput="liveSaveSiteInfo()">
                </div>
                <div class="field">
                    <label>Dòng mô tả (in nghiêng dưới tiêu đề)</label>
                    <textarea id="sSubtitle" class="input" rows="2" oninput="liveSaveSiteInfo()"></textarea>
                </div>
                <div class="row-2">
                    <div class="field">
                        <label>Icon chủ đạo</label>
                        <input type="text" id="sIcon" class="input" placeholder="🍒, 🦋, 🌙..." oninput="liveSaveSiteInfo()">
                    </div>
                    <div class="field">
                        <label>Icon hiệu ứng rơi</label>
                        <input type="text" id="sFallIcons" class="input" placeholder="🍒,🌸,🎀" oninput="liveSaveSiteInfo()">
                    </div>
                </div>
                <div class="row-2">
                    <div class="field">
                        <label>Tên khu vực Char</label>
                        <input type="text" id="sGardenTitle" class="input" placeholder="VD: Vườn Cherry" oninput="liveSaveSiteInfo()">
                    </div>
                    <div class="field">
                        <label>Mô tả khu vực Char</label>
                        <input type="text" id="sGardenSub" class="input" oninput="liveSaveSiteInfo()">
                    </div>
                </div>
                <div class="field">
                    <label>Danh sách lời chúc (mỗi dòng 1 câu)</label>
                    <textarea id="sWishes" class="input" rows="3" oninput="liveSaveSiteInfo()"></textarea>
                </div>
            </div>

            <!-- TAB 2: THEME & MÀU SẮC -->
            <div class="tab-panel" id="tab-theme">
                <label style="display:block;font-size:0.78rem;color:var(--text-muted);margin-bottom:8px;">Theme có sẵn</label>
                <div class="preset-grid" id="builtinThemeGrid"></div>

                <label style="display:block;font-size:0.78rem;color:var(--text-muted);margin-bottom:8px;">Theme bạn tự lưu</label>
                <div class="preset-grid" id="customThemeGrid"></div>

                <label style="display:block;font-size:0.78rem;color:var(--text-muted);margin-bottom:8px;">Tự phối màu trực tiếp</label>
                <div class="row-2" style="margin-bottom:10px;">
                    <div class="color-picker-card">
                        <span>Màu nền</span>
                        <input type="color" id="tBg" oninput="liveUpdateTheme()">
                    </div>
                    <div class="color-picker-card">
                        <span>Màu thẻ</span>
                        <input type="color" id="tCard" oninput="liveUpdateTheme()">
                    </div>
                    <div class="color-picker-card">
                        <span>Màu chữ</span>
                        <input type="color" id="tText" oninput="liveUpdateTheme()">
                    </div>
                    <div class="color-picker-card">
                        <span>Màu nhấn</span>
                        <input type="color" id="tAccent" oninput="liveUpdateTheme()">
                    </div>
                </div>

                <div class="field">
                    <label>Độ bo góc mềm mại: <span id="tRadiusVal">22px</span></label>
                    <input type="range" id="tRadius" min="10" max="34" style="width:100%; accent-color:var(--accent-2);" oninput="liveUpdateTheme()">
                </div>

                <div class="field">
                    <label>Ảnh nền trang web (link ảnh, để trống nếu không dùng)</label>
                    <input type="text" id="tBgImg" class="input" placeholder="https://..." oninput="liveUpdateTheme()">
                </div>

                <div class="field">
                    <label>Lưu màu hiện tại thành Theme mới</label>
                    <div style="display:flex; gap:8px;">
                        <input type="text" id="newThemeName" class="input" placeholder="Đặt tên theme...">
                        <button type="button" class="pill-btn primary" style="white-space:nowrap;" onclick="saveCustomTheme()">Lưu</button>
                    </div>
                </div>
            </div>

            <!-- TAB 3: NHẠC & SAO LƯU -->
            <div class="tab-panel" id="tab-extra">
                <div class="field">
                    <label>Tên hiển thị trên thanh nhạc</label>
                    <input type="text" id="sMusicName" class="input" placeholder="VD: Nhạc chill..." oninput="liveSaveSiteInfo()">
                </div>
                <div class="field">
                    <label>Link file nhạc (.mp3) để phát trực tiếp (tùy chọn)</label>
                    <input type="url" id="sAudioUrl" class="input" placeholder="https://.../music.mp3" oninput="liveSaveSiteInfo()">
                </div>
                <div class="field">
                    <label>Link MV (YouTube / Spotify... hiện nút MV ↗)</label>
                    <input type="url" id="sMvUrl" class="input" placeholder="https://youtube.com/..." oninput="liveSaveSiteInfo()">
                </div>

                <div class="field" style="margin-top:18px;">
                    <label>Sao lưu & Khôi phục toàn bộ dữ liệu</label>
                    <div class="row-2">
                        <button type="button" class="pill-btn" onclick="exportAll()">⬇ Xuất file (.json)</button>
                        <label class="pill-btn" style="margin:0;">
                            ⬆ Nhập file
                            <input type="file" accept=".json" style="display:none;" onchange="importAll(event)">
                        </label>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- ================= MODAL LẬT THẺ NGẪU NHIÊN ================= -->
    <div class="modal-bg" id="randomModal" onclick="backdropClose(event, 'randomModal')">
        <div class="modal-sheet random-result">
            <div class="modal-head">
                <h3 class="serif">🎲 Định Mệnh Gọi Tên</h3>
                <button class="circle-icon-btn" onclick="closeModal('randomModal')">✕</button>
            </div>
            <div id="randomContent"></div>
            <div style="display:flex; gap:10px; margin-top:18px;">
                <button class="pill-btn" style="flex:1;" onclick="rollRandomChar()">🔄 Lật lại</button>
                <a id="randomGoBtn" href="#" target="_blank" class="pill-btn primary" style="flex:1;">Vào Chat →</a>
            </div>
        </div>
    </div>

<script>
    // ================= THEME MẪU =================
    const BUILTIN_THEMES = [
        { name: '🍒 Đêm Cherry', isLight: false, bg: '#14050a', card: '#200a12', text: '#fff0f3', accent: '#e11d48', accent2: '#fb7185', radius: 22, bgImg: '' },
        { name: '☀️ Ban Mai Hồng', isLight: true, bg: '#fff5f7', card: '#ffffff', text: '#3d1622', accent: '#e11d48', accent2: '#fb7185', radius: 22, bgImg: '' },
        { name: '💜 Đêm Oải Hương', isLight: false, bg: '#110d1c', card: '#1c152e', text: '#f3efff', accent: '#7c3aed', accent2: '#c084fc', radius: 24, bgImg: '' },
        { name: '🍵 Vườn Matcha', isLight: true, bg: '#f2f7f2', card: '#ffffff', text: '#1f3628', accent: '#4d7c58', accent2: '#84b88d', radius: 24, bgImg: '' },
        { name: '🌙 Biển Đêm', isLight: false, bg: '#07131f', card: '#0f2236', text: '#e8f4ff', accent: '#0284c7', accent2: '#60a5fa', radius: 22, bgImg: '' },
        { name: '🍯 Trà Sữa Kem', isLight: true, bg: '#faf4ec', card: '#fffdf9', text: '#423026', accent: '#b4693e', accent2: '#dba074', radius: 22, bgImg: '' }
    ];

    // ================= DỮ LIỆU MẶC ĐỊNH =================
    const DEFAULT_SITE = {
        title: 'Trạm Nhỏ Của Tôi',
        subtitle: '“một góc nhỏ, vạn câu chuyện. Một thế giới riêng cùng những nhân vật đặc biệt”',
        icon: '🍒',
        fallIcons: '🍒,🌸,🎀,✨',
        gardenTitle: 'Vườn Char',
        gardenSub: 'Chọn một nhân vật đặc biệt để ghé thăm và trò chuyện ♡',
        wishes: [
            '“Dù hôm nay thế nào, mong bạn luôn bình an và có những giấc mơ thật ngọt ngào.”',
            '“Hôm nay vất vả rồi, ghé trạm nghỉ ngơi một chút và trò chuyện cùng char yêu thích nhé!”',
            '“Mỗi nhân vật ở đây đều đang chờ bạn mở lời đó ♡”',
            '“Chúc bạn một ngày dịu dàng như ánh nắng sớm mai.”'
        ],
        musicName: 'Nhạc',
        audioUrl: '',
        mvUrl: ''
    };

    const DEFAULT_CHARS = [
        {
            id: 'c1',
            name: 'Tần Mộ Châu',
            category: 'Bad Boy Si Tình',
            badge: '✨ Mới chín',
            link: 'https://character.ai',
            subBtnName: 'Profile',
            subLink: '',
            img: 'https://images.unsplash.com/photo-1519085360753-af0119f7cbe7?auto=format&fit=crop&w=600&q=80',
            quote: '“Nếu biết năm 28 tuổi phải hối hận thế này thì năm 18 tuổi anh đã không để em đi.”',
            tags: 'drama · gương vỡ lại lành · simp vợ · chiếm hữu nhẹ',
            liked: false
        },
        {
            id: 'c2',
            name: 'Cố Trầm Chu',
            category: 'Tổng tài',
            badge: '',
            link: 'https://character.ai',
            subBtnName: '',
            subLink: '',
            img: 'https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?auto=format&fit=crop&w=600&q=80',
            quote: '“Anh yêu em, nhưng thế giới của anh lại quá nhiều giông bão.”',
            tags: 'ngọt sủng · drama thượng lưu · tổng tài · chữa lành',
            liked: true
        }
    ];

    // ================= STATE =================
    let siteInfo = JSON.parse(localStorage.getItem('tram_siteInfo')) || DEFAULT_SITE;
    let chars = JSON.parse(localStorage.getItem('tram_chars')) || DEFAULT_CHARS;
    let currentTheme = JSON.parse(localStorage.getItem('tram_theme')) || BUILTIN_THEMES[0];
    let customThemes = JSON.parse(localStorage.getItem('tram_customThemes')) || [];
    let particlesOn = localStorage.getItem('tram_particles') !== 'off';
    let activeCategory = 'Tất cả';
    let favOnly = false;

    // ================= KHỞI TẠO =================
    function init() {
        applyTheme(currentTheme);
        applySiteInfo();
        renderThemeLists();
        syncThemeInputs();
        syncSiteInputs();
        renderParticles();
        renderChars();
    }

    function esc(s) {
        return String(s || '').replace(/[&<>"']/g, m => ({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;' }[m]));
    }

    // ================= MÀN HÌNH CHÀO =================
    function enterStation() {
        document.getElementById('splashScreen').classList.add('hidden');
        setTimeout(() => pickWish(true), 600);
    }

    function showSplash() {
        document.getElementById('splashScreen').classList.remove('hidden');
    }

    // ================= THÔNG TIN TRẠM =================
    function applySiteInfo() {
        document.title = siteInfo.title || 'Trạm Char';
        document.getElementById('splashTitle').textContent = siteInfo.title;
        document.getElementById('heroTitle').textContent = siteInfo.title;
        document.getElementById('topBrand').textContent = siteInfo.title;

        document.getElementById('splashSubtitle').textContent = siteInfo.subtitle;
        document.getElementById('heroSubtitle').textContent = siteInfo.subtitle;

        const ic = siteInfo.icon || '🍒';
        document.getElementById('splashIcon').textContent = ic;
        document.getElementById('splashBtnIcon').textContent = ic;
        document.getElementById('heroIcon').textContent = ic;
        document.getElementById('gardenIcon').textContent = ic;

        document.getElementById('gardenTitle').textContent = siteInfo.gardenTitle || 'Vườn Char';
        document.getElementById('gardenSub').textContent = siteInfo.gardenSub || '';

        if (siteInfo.wishes && siteInfo.wishes.length > 0) {
            document.getElementById('heroQuote').textContent = siteInfo.wishes[0];
        }

        // Nhạc
        document.getElementById('musicLabel').textContent = siteInfo.musicName || 'Nhạc';
        const audio = document.getElementById('bgAudio');
        if (siteInfo.audioUrl && audio.src !== siteInfo.audioUrl) {
            audio.src = siteInfo.audioUrl;
        }
        const mvLink = document.getElementById('musicMvLink');
        if (siteInfo.mvUrl) {
            mvLink.href = siteInfo.mvUrl;
            mvLink.style.display = 'inline';
        } else {
            mvLink.style.display = 'none';
        }

        updateParticleBtn();
    }

    function syncSiteInputs() {
        document.getElementById('sTitle').value = siteInfo.title || '';
        document.getElementById('sSubtitle').value = siteInfo.subtitle || '';
        document.getElementById('sIcon').value = siteInfo.icon || '';
        document.getElementById('sFallIcons').value = siteInfo.fallIcons || '';
        document.getElementById('sGardenTitle').value = siteInfo.gardenTitle || '';
        document.getElementById('sGardenSub').value = siteInfo.gardenSub || '';
        document.getElementById('sWishes').value = (siteInfo.wishes || []).join('\n');
        document.getElementById('sMusicName').value = siteInfo.musicName || '';
        document.getElementById('sAudioUrl').value = siteInfo.audioUrl || '';
        document.getElementById('sMvUrl').value = siteInfo.mvUrl || '';
    }

    function liveSaveSiteInfo() {
        siteInfo = {
            title: document.getElementById('sTitle').value || 'Trạm Của Tôi',
            subtitle: document.getElementById('sSubtitle').value,
            icon: document.getElementById('sIcon').value.trim() || '🍒',
            fallIcons: document.getElementById('sFallIcons').value.trim() || '🍒,🌸',
            gardenTitle: document.getElementById('sGardenTitle').value || 'Vườn Char',
            gardenSub: document.getElementById('sGardenSub').value,
            wishes: document.getElementById('sWishes').value.split('\n').map(x => x.trim()).filter(Boolean),
            musicName: document.getElementById('sMusicName').value.trim() || 'Nhạc',
            audioUrl: document.getElementById('sAudioUrl').value.trim(),
            mvUrl: document.getElementById('sMvUrl').value.trim()
        };
        localStorage.setItem('tram_siteInfo', JSON.stringify(siteInfo));
        applySiteInfo();
        renderParticles();
    }

    // ================= HIỆU ỨNG RƠI =================
    function renderParticles() {
        const layer = document.getElementById('particles-layer');
        layer.innerHTML = '';
        if (!particlesOn) return;

        const icons = (siteInfo.fallIcons || '🍒,🌸').split(',').map(s => s.trim()).filter(Boolean);
        if (!icons.length) return;

        for (let i = 0; i < 12; i++) {
            const el = document.createElement('div');
            el.className = 'particle';
            el.textContent = icons[i % icons.length];
            el.style.left = Math.random() * 96 + 'vw';
            el.style.fontSize = (13 + Math.random() * 11) + 'px';
            el.style.animationDuration = (8 + Math.random() * 9) + 's';
            el.style.animationDelay = (-Math.random() * 12) + 's';
            layer.appendChild(el);
        }
    }

    function toggleParticles() {
        particlesOn = !particlesOn;
        localStorage.setItem('tram_particles', particlesOn ? 'on' : 'off');
        renderParticles();
        updateParticleBtn();
    }

    function updateParticleBtn() {
        const ic = siteInfo.icon || '🍒';
        document.getElementById('particleBtn').textContent = `${ic} Hiệu ứng: ${particlesOn ? 'Bật' : 'Tắt'}`;
    }

    // ================= HÁI LỜI CHÚC =================
    let toastTimer;
    function pickWish(showToastPopup = true) {
        const list = siteInfo.wishes && siteInfo.wishes.length ? siteInfo.wishes : DEFAULT_SITE.wishes;
        const msg = list[Math.floor(Math.random() * list.length)];
        document.getElementById('heroQuote').textContent = msg;

        if (showToastPopup) {
            document.getElementById('wishToastText').textContent = msg;
            const toast = document.getElementById('wishToast');
            toast.classList.add('show');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => toast.classList.remove('show'), 5500);
        }
    }

    function closeWishToast() {
        document.getElementById('wishToast').classList.remove('show');
    }

    // ================= NHẠC =================
    function toggleMusic() {
        const audio = document.getElementById('bgAudio');
        const btn = document.getElementById('musicPlayBtn');
        if (!siteInfo.audioUrl) {
            if (siteInfo.mvUrl) {
                window.open(siteInfo.mvUrl, '_blank');
            } else {
                openSettingsModal('extra');
            }
            return;
        }
        if (audio.paused) {
            audio.play().then(() => btn.classList.add('playing')).catch(() => alert('Không phát được link nhạc này. Hãy dùng link .mp3 trực tiếp hoặc dán link MV YouTube nhé!'));
        } else {
            audio.pause();
            btn.classList.remove('playing');
        }
    }

    // ================= QUẢN LÝ THEME =================
    function isLightColor(hex) {
        const c = hex.replace('#', '');
        if (c.length !== 6) return false;
        const r = parseInt(c.substr(0,2), 16), g = parseInt(c.substr(2,2), 16), b = parseInt(c.substr(4,2), 16);
        return ((r * 299 + g * 587 + b * 114) / 1000) > 155;
    }

    function applyTheme(t) {
        const r = document.documentElement;
        const light = isLightColor(t.bg);
        document.body.classList.toggle('light-mode', light);

        r.style.setProperty('--bg-color', t.bg);
        r.style.setProperty('--card-bg', t.card);
        r.style.setProperty('--text-color', t.text);
        r.style.setProperty('--text-muted', t.text + 'a6');
        r.style.setProperty('--accent', t.accent);
        r.style.setProperty('--accent-2', t.accent2 || t.accent);
        r.style.setProperty('--accent-text', isLightColor(t.accent) ? '#1f1015' : '#ffffff');
        r.style.setProperty('--border', light ? 'rgba(0,0,0,0.09)' : (t.accent2 || t.accent) + '3b');
        r.style.setProperty('--card-soft', light ? 'rgba(0,0,0,0.035)' : 'rgba(255,255,255,0.045)');
        r.style.setProperty('--radius', (t.radius || 22) + 'px');
        r.style.setProperty('--bg-image', t.bgImg ? `url("${t.bgImg}")` : 'none');

        const modeTxt = light ? '🌙 Màn đêm' : '☀️ Ban mai';
        document.getElementById('modeBtn').textContent = modeTxt;
        document.getElementById('splashModeBtn').textContent = modeTxt;

        currentTheme = { ...t };
        localStorage.setItem('tram_theme', JSON.stringify(currentTheme));
    }

    function toggleLightDark() {
        const currentlyLight = isLightColor(currentTheme.bg);
        const target = currentlyLight ? BUILTIN_THEMES[0] : BUILTIN_THEMES[1];
        applyTheme({ ...target, accent: currentTheme.accent, accent2: currentTheme.accent2 || currentTheme.accent, radius: currentTheme.radius });
        syncThemeInputs();
    }

    function syncThemeInputs() {
        document.getElementById('tBg').value = currentTheme.bg;
        document.getElementById('tCard').value = currentTheme.card;
        document.getElementById('tText').value = currentTheme.text;
        document.getElementById('tAccent').value = currentTheme.accent;
        document.getElementById('tRadius').value = currentTheme.radius || 22;
        document.getElementById('tRadiusVal').textContent = (currentTheme.radius || 22) + 'px';
        document.getElementById('tBgImg').value = currentTheme.bgImg || '';
    }

    function liveUpdateTheme() {
        const accent = document.getElementById('tAccent').value;
        const rad = Number(document.getElementById('tRadius').value);
        document.getElementById('tRadiusVal').textContent = rad + 'px';
        applyTheme({
            name: 'Tùy chỉnh',
            bg: document.getElementById('tBg').value,
            card: document.getElementById('tCard').value,
            text: document.getElementById('tText').value,
            accent: accent,
            accent2: accent,
            radius: rad,
            bgImg: document.getElementById('tBgImg').value.trim()
        });
    }

    function selectPresetTheme(t) {
        applyTheme(t);
        syncThemeInputs();
    }

    function saveCustomTheme() {
        const name = document.getElementById('newThemeName').value.trim();
        if (!name) return alert('Bạn hãy đặt tên cho theme mới nhé!');
        customThemes.push({ ...currentTheme, id: 'ct-' + Date.now(), name });
        localStorage.setItem('tram_customThemes', JSON.stringify(customThemes));
        document.getElementById('newThemeName').value = '';
        renderThemeLists();
    }

    function deleteCustomTheme(e, id) {
        e.stopPropagation();
        customThemes = customThemes.filter(t => t.id !== id);
        localStorage.setItem('tram_customThemes', JSON.stringify(customThemes));
        renderThemeLists();
    }

    function renderThemeLists() {
        document.getElementById('builtinThemeGrid').innerHTML = BUILTIN_THEMES.map((t, i) => `
            <button type="button" class="preset-btn" onclick="selectPresetTheme(BUILTIN_THEMES[${i}])">
                <span style="overflow:hidden;text-overflow:ellipsis;white-space:nowrap;">${esc(t.name)}</span>
                <span style="display:flex;gap:3px;">
                    <i class="color-dot" style="background:${t.bg}"></i>
                    <i class="color-dot" style="background:${t.accent}"></i>
                </span>
            </button>
        `).join('');

        const cGrid = document.getElementById('customThemeGrid');
        if (!customThemes.length) {
            cGrid.innerHTML = `<div style="grid-column:1/-1;font-size:0.78rem;color:var(--text-muted);">Chưa có theme tự lưu.</div>`;
        } else {
            cGrid.innerHTML = customThemes.map((t, i) => `
                <button type="button" class="preset-btn" onclick="selectPresetTheme(customThemes[${i}])">
                    <span style="overflow:hidden;text-overflow:ellipsis;white-space:nowrap;">${esc(t.name)}</span>
                    <span style="display:flex;align-items:center;gap:5px;">
                        <i class="color-dot" style="background:${t.accent}"></i>
                        <span onclick="deleteCustomTheme(event, '${t.id}')" style="color:#fb7185;font-weight:700;">✕</span>
                    </span>
                </button>
            `).join('');
        }
    }

    // ================= DANH SÁCH CHAR & LỌC =================
    function renderCategoryTabs() {
        const cats = ['Tất cả', ...new Set(chars.map(c => c.category).filter(Boolean))];
        if (!cats.includes(activeCategory)) activeCategory = 'Tất cả';

        document.getElementById('categoryTabs').innerHTML = cats.map(cat => `
            <button class="cat-pill ${cat === activeCategory ? 'active' : ''}" onclick="setCategory('${esc(cat).replace(/'/g, "\\'")}')">
                ${esc(cat)}
            </button>
        `).join('');
    }

    function setCategory(cat) {
        activeCategory = cat;
        renderChars();
    }

    function toggleFavFilter() {
        favOnly = !favOnly;
        renderChars();
    }

    function toggleLike(id) {
        const c = chars.find(x => x.id === id);
        if (!c) return;
        c.liked = !c.liked;
        localStorage.setItem('tram_chars', JSON.stringify(chars));
        renderChars();
    }

    function renderChars() {
        renderCategoryTabs();

        const favCount = chars.filter(c => c.liked).length;
        const favBtn = document.getElementById('favFilterBtn');
        favBtn.textContent = `❤️ Yêu thích (${favCount})`;
        favBtn.classList.toggle('primary', favOnly);

        const q = document.getElementById('searchInput').value.trim().toLowerCase();
        const list = chars.filter(c => {
            if (favOnly && !c.liked) return false;
            if (activeCategory !== 'Tất cả' && c.category !== activeCategory) return false;
            if (q) {
                const hay = `${c.name} ${c.category} ${c.quote} ${c.tags} ${c.badge}`.toLowerCase();
                return hay.includes(q);
            }
            return true;
        });

        document.getElementById('charCountLabel').textContent = `${list.length} nhân vật`;

        const grid = document.getElementById('charGrid');
        if (!list.length) {
            grid.innerHTML = `
                <div class="empty-box">
                    <div style="font-size:34px;margin-bottom:8px;">${esc(siteInfo.icon || '🍒')}</div>
                    <p style="color:var(--text-muted);font-size:0.88rem;margin-bottom:14px;">Chưa có nhân vật nào ở mục này.</p>
                    <button class="pill-btn primary" onclick="openCharModal()">＋ Thêm Char Ngay</button>
                </div>
            `;
            return;
        }

        const fallback = 'data:image/svg+xml;utf8,' + encodeURIComponent(`<svg xmlns="http://www.w3.org/2000/svg" width="300" height="400"><rect width="300" height="400" fill="#2b0f1a"/><text x="50%" y="50%" text-anchor="middle" fill="#fda4af" font-size="18" font-family="sans-serif">Chưa có ảnh</text></svg>`);

        grid.innerHTML = list.map(c => {
            const url = /^https?:\/\//i.test(c.link) ? c.link : 'https://' + c.link;
            const subUrl = c.subLink ? (/^https?:\/\//i.test(c.subLink) ? c.subLink : 'https://' + c.subLink) : '';
            return `
                <article class="char-card">
                    <div class="char-poster">
                        <img src="${esc(c.img || fallback)}" alt="${esc(c.name)}" onerror="this.src='${fallback}'">
                        ${c.badge ? `<span class="badge-top-left">${esc(c.badge)}</span>` : ''}
                        <div class="poster-top-right">
                            <button class="circle-icon-btn ${c.liked ? 'liked' : ''}" onclick="toggleLike('${c.id}')" title="Yêu thích">${c.liked ? '♥' : '♡'}</button>
                            <button class="circle-icon-btn" onclick="openCharModal('${c.id}')" title="Chỉnh sửa">✎</button>
                        </div>
                        <div class="poster-overlay">
                            ${c.category ? `<div class="char-meta-line">${esc(c.category)}</div>` : ''}
                            <h3 class="serif char-title">${esc(c.name)}</h3>
                        </div>
                    </div>
                    <div class="char-info">
                        ${c.quote ? `<p class="serif char-quote">${esc(c.quote)}</p>` : ''}
                        ${c.tags ? `<p class="char-tags">${esc(c.tags)}</p>` : '<div style="flex:1"></div>'}
                        <div class="char-btn-row">
                            ${subUrl ? `<a href="${esc(subUrl)}" target="_blank" class="pill-btn">${esc(c.subBtnName || 'Info')}</a>` : ''}
                            <a href="${esc(url)}" target="_blank" class="pill-btn primary">Vào Chat</a>
                        </div>
                    </div>
                </article>
            `;
        }).join('');
    }

    // ================= THÊM / SỬA / XÓA CHAR =================
    function openCharModal(id = null) {
        document.getElementById('charForm').reset();
        const c = id ? chars.find(x => x.id === id) : null;
        document.getElementById('cId').value = c ? c.id : '';
        document.getElementById('charModalTitle').textContent = c ? 'Chỉnh Sửa Char' : 'Thêm Char Mới';
        document.getElementById('deleteCharBtn').style.display = c ? 'inline-flex' : 'none';

        if (c) {
            document.getElementById('cName').value = c.name || '';
            document.getElementById('cCategory').value = c.category || '';
            document.getElementById('cBadge').value = c.badge || '';
            document.getElementById('cLink').value = c.link || '';
            document.getElementById('cSubBtnName').value = c.subBtnName || '';
            document.getElementById('cSubLink').value = c.subLink || '';
            document.getElementById('cImg').value = c.img || '';
            document.getElementById('cQuote').value = c.quote || '';
            document.getElementById('cTags').value = c.tags || '';
        }

        previewCharImg();
        document.getElementById('charModal').classList.add('open');
    }

    function previewCharImg() {
        const val = document.getElementById('cImg').value.trim();
        const box = document.getElementById('cImgPreview');
        box.innerHTML = val ? `<img src="${esc(val)}" onerror="this.parentElement.innerHTML='Không tải được ảnh'">` : 'Xem trước ảnh';
    }

    function uploadCharImg(e) {
        const file = e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = ev => {
            const img = new Image();
            img.onload = () => {
                const canvas = document.createElement('canvas');
                const max = 650;
                let w = img.width, h = img.height;
                if (w > h && w > max) { h *= max / w; w = max; }
                else if (h > max) { w *= max / h; h = max; }
                canvas.width = w; canvas.height = h;
                canvas.getContext('2d').drawImage(img, 0, 0, w, h);
                document.getElementById('cImg').value = canvas.toDataURL('image/jpeg', 0.82);
                previewCharImg();
            };
            img.src = ev.target.result;
        };
        reader.readAsDataURL(file);
    }

    function saveChar(e) {
        e.preventDefault();
        const id = document.getElementById('cId').value;
        const existing = id ? chars.find(x => x.id === id) : null;
        const obj = {
            id: id || 'c-' + Date.now(),
            name: document.getElementById('cName').value.trim(),
            category: document.getElementById('cCategory').value.trim(),
            badge: document.getElementById('cBadge').value.trim(),
            link: document.getElementById('cLink').value.trim(),
            subBtnName: document.getElementById('cSubBtnName').value.trim(),
            subLink: document.getElementById('cSubLink').value.trim(),
            img: document.getElementById('cImg').value.trim(),
            quote: document.getElementById('cQuote').value.trim(),
            tags: document.getElementById('cTags').value.trim(),
            liked: existing ? existing.liked : false
        };

        if (id) {
            const idx = chars.findIndex(x => x.id === id);
            if (idx !== -1) chars[idx] = obj;
        } else {
            chars.unshift(obj);
        }

        try {
            localStorage.setItem('tram_chars', JSON.stringify(chars));
        } catch {
            alert('Bộ nhớ đầy do tải nhiều ảnh từ máy! Bạn hãy dán link ảnh online thay thế nhé.');
            return;
        }

        closeModal('charModal');
        renderChars();
    }

    function deleteCurrentChar() {
        const id = document.getElementById('cId').value;
        if (!id || !confirm('Bạn có chắc muốn xóa nhân vật này?')) return;
        chars = chars.filter(x => x.id !== id);
        localStorage.setItem('tram_chars', JSON.stringify(chars));
        closeModal('charModal');
        renderChars();
    }

    // ================= LẬT THẺ NGẪU NHIÊN =================
    function openRandomPicker() {
        if (!chars.length) return alert('Bạn hãy thêm ít nhất 1 nhân vật trước nhé!');
        document.getElementById('randomModal').classList.add('open');
        rollRandomChar();
    }

    function rollRandomChar() {
        const c = chars[Math.floor(Math.random() * chars.length)];
        const url = /^https?:\/\//i.test(c.link) ? c.link : 'https://' + c.link;
        document.getElementById('randomGoBtn').href = url;
        document.getElementById('randomContent').innerHTML = `
            <div class="random-poster" key="${Date.now()}">
                <img src="${esc(c.img)}" alt="${esc(c.name)}">
            </div>
            <div style="font-size:0.78rem;color:var(--accent-2);margin-bottom:4px;">${esc(c.category || siteInfo.gardenTitle)}</div>
            <h3 class="serif" style="font-size:1.45rem;margin-bottom:8px;">${esc(c.name)}</h3>
            <p class="serif" style="font-size:0.88rem;font-style:italic;color:var(--text-muted);">${esc(c.quote || c.tags || 'Nhấn Vào Chat để gặp nhân vật này ngay!')}</p>
        `;
    }

    // ================= MODAL & SAO LƯU =================
    function openSettingsModal(tab = 'info') {
        document.getElementById('settingsModal').classList.add('open');
        const btnMap = { info: 0, theme: 1, extra: 2 };
        const btns = document.querySelectorAll('#settingsModal .tab-btn');
        switchSettingsTab(tab, btns[btnMap[tab] || 0]);
    }

    function switchSettingsTab(name, btn) {
        document.querySelectorAll('#settingsModal .tab-btn').forEach(b => b.classList.remove('active'));
        document.querySelectorAll('#settingsModal .tab-panel').forEach(p => p.classList.remove('active'));
        btn.classList.add('active');
        document.getElementById('tab-' + name).classList.add('active');
    }

    function closeModal(id) {
        document.getElementById(id).classList.remove('open');
    }

    function backdropClose(e, id) {
        if (e.target.id === id) closeModal(id);
    }

    function exportAll() {
        const data = { siteInfo, chars, currentTheme, customThemes };
        const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
        const a = document.createElement('a');
        a.href = URL.createObjectURL(blob);
        a.download = 'tram-char-backup.json';
        a.click();
    }

    function importAll(e) {
        const file = e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = ev => {
            try {
                const d = JSON.parse(ev.target.result);
                if (d.siteInfo) { siteInfo = d.siteInfo; localStorage.setItem('tram_siteInfo', JSON.stringify(siteInfo)); }
                if (Array.isArray(d.chars)) { chars = d.chars; localStorage.setItem('tram_chars', JSON.stringify(chars)); }
                if (d.customThemes) { customThemes = d.customThemes; localStorage.setItem('tram_customThemes', JSON.stringify(customThemes)); }
                if (d.currentTheme) applyTheme(d.currentTheme);
                init();
                alert('Khôi phục dữ liệu thành công!');
            } catch {
                alert('File sao lưu không hợp lệ.');
            }
        };
        reader.readAsText(file);
    }

    init();
</script>
</body>
</html>
