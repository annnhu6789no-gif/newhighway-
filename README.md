# thenewproject
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nguyễn Phương Anh - 12A13</title>
    <!-- Nhúng font Lobster và Patrick Hand (hỗ trợ đầy đủ tiếng Việt) từ Google Fonts -->
    <link rel="preconnect" href="https://googleapis.com">
    <link rel="preconnect" href="https://gstatic.com" crossorigin>
    <link href="https://googleapis.com" rel="stylesheet">
    
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            background-color: #e6d8eb; /* Màu nền tím pastel nhạt ngoài cùng */
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            font-family: 'Patrick Hand', cursive, sans-serif;
            padding: 20px;
            overflow-x: hidden;
        }

        /* Khung thẻ chính mô phỏng tờ giấy vẽ */
        .card-container {
            position: relative;
            width: 100%;
            max-width: 400px;
            background: radial-gradient(ellipse at center, #ffffff 55%, #cbb3d6 100%);
            border-radius: 16px;
            padding: 35px 25px;
            text-align: center;
            box-shadow: 0 10px 25px rgba(106, 27, 154, 0.15);
            overflow: hidden;
            z-index: 1;
        }

        /* 4 góc viền tím đậm */
        .corner {
            position: absolute;
            width: 45px;
            height: 45px;
            border-color: #8e24aa;
            border-style: solid;
        }
        .top-left { top: 12px; left: 12px; border-width: 5px 0 0 5px; border-top-left-radius: 6px; }
        .top-right { top: 12px; right: 12px; border-width: 5px 5px 0 0; border-top-right-radius: 6px; }
        .bottom-left { bottom: 12px; left: 12px; border-width: 0 0 5px 5px; border-bottom-left-radius: 6px; }
        .bottom-right { bottom: 12px; right: 12px; border-width: 0 5px 5px 0; border-bottom-right-radius: 6px; }

        /* Chữ nhỏ góc trên trái */
        .top-tag {
            position: absolute;
            top: 20px;
            left: 24px;
            font-size: 13px;
            color: #c62828;
            font-weight: bold;
            letter-spacing: 1px;
        }

        /* Hoa violet trên cùng */
        .violet-top {
            display: flex;
            justify-content: center;
            margin-bottom: 6px;
        }

        /* Tên chính - Font Lobster màu đỏ */
        h1 {
            font-family: 'Lobster', cursive;
            color: #c62828;
            font-size: 42px;
            line-height: 1.15;
            margin-bottom: 4px;
            font-weight: normal;
            text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.06);
        }

        /* Lớp học - Font Lobster màu đỏ */
        .class-name {
            font-family: 'Lobster', cursive;
            color: #c62828;
            font-size: 26px;
            margin-bottom: 8px;
            letter-spacing: 1px;
        }

        /* Nốt nhạc */
        .music-notes {
            font-size: 22px;
            color: #222;
            margin-bottom: 18px;
            letter-spacing: 8px;
        }

        /* Danh sách 4 khung nội dung */
        .info-list {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin-bottom: 18px;
        }

        /* 4 Box: Font Lobster, màu xanh navy, chiều cao thống nhất 35px */
        .info-box {
            height: 35px;
            display: flex;
            align-items: center;
            justify-content: center;
            border: 2px solid #9c27b0;
            border-radius: 10px;
            padding: 0 15px;
            font-family: 'Lobster', cursive;
            font-size: 19px;
            color: #001f5b; /* Màu xanh navy */
            background-color: rgba(255, 255, 255, 0.65);
            transition: transform 0.2s, background-color 0.2s;
            white-space: nowrap;
        }

        .info-box:hover {
            transform: scale(1.02);
            background-color: rgba(243, 229, 245, 0.9);
        }

        /* Biểu tượng hạt cà phê bên dưới hộp Chu du, tự do */
        .coffee-bean-divider {
            margin: 0 auto 14px auto;
            display: flex;
            justify-content: center;
            align-items: center;
            transition: transform 0.3s ease;
        }

        .coffee-bean-divider:hover {
            transform: rotate(25deg) scale(1.15);
        }

        /* Các câu quote */
        .quote-vi {
            font-size: 23px;
            color: #1f1f1f;
            margin-bottom: 14px;
        }

        .quote-en {
            font-size: 24px;
            color: #1f1f1f;
            margin-bottom: 16px;
        }

        /* Bó hoa violet phía dưới */
        .violet-bottom {
            display: flex;
            justify-content: center;
            margin-bottom: 12px;
        }

        /* Nút bấm Press It */
        .press-btn {
            display: inline-block;
            background: linear-gradient(135deg, #6a1b9a, #4a148c);
            color: #ffffff;
            font-family: 'Patrick Hand', cursive, sans-serif;
            font-size: 20px;
            padding: 8px 34px;
            border-radius: 25px;
            border: none;
            cursor: pointer;
            box-shadow: 0 4px 10px rgba(74, 20, 140, 0.3);
            transition: all 0.25s ease;
            user-select: none;
        }

        .press-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 14px rgba(74, 20, 140, 0.45);
            background: linear-gradient(135deg, #7b1fa2, #6a1b9a);
        }

        .press-btn:active {
            transform: scale(0.95);
        }

        /* CSS cho cánh hoa violet bay rơi */
        .violet-petal {
            position: fixed;
            top: -30px;
            pointer-events: none;
            z-index: 9999;
            border-radius: 15px 0 15px 0;
            box-shadow: 0 2px 5px rgba(74, 20, 140, 0.2);
            animation: fallAndSway linear forwards;
        }

        @keyframes fallAndSway {
            0% {
                transform: translateY(0) translateX(0) rotate(0deg) scale(0.8);
                opacity: 0;
            }
            15% {
                opacity: 0.95;
            }
            50% {
                transform: translateY(50vh) translateX(var(--sway-x)) rotate(180deg) scale(1);
            }
            85% {
                opacity: 0.9;
            }
            100% {
                transform: translateY(105vh) translateX(calc(var(--sway-x) * -0.5)) rotate(360deg) scale(0.9);
                opacity: 0;
            }
        }
    </style>
</head>
<body>

    <div class="card-container">
        <!-- 4 góc trang trí -->
        <div class="corner top-left"></div>
        <div class="corner top-right"></div>
        <div class="corner bottom-left"></div>
        <div class="corner bottom-right"></div>

        <div class="top-tag">MA</div>

        <!-- Bông hoa violet đơn phía trên -->
        <div class="violet-top" title="Hoa Violet">
            <svg width="42" height="48" viewBox="0 0 60 70" fill="none" xmlns="http://w3.org">
                <path d="M30 34V64" stroke="#2e7d32" stroke-width="3" stroke-linecap="round"/>
                <path d="M30 52C20 48 15 54 18 60C23 62 28 57 30 52Z" fill="#388e3c"/>
                <path d="M30 48C40 44 45 50 42 56C37 58 32 53 30 48Z" fill="#2e7d32"/>
                <ellipse cx="22" cy="18" rx="9" ry="11" transform="rotate(-25 22 18)" fill="#7b1fa2"/>
                <ellipse cx="38" cy="18" rx="9" ry="11" transform="rotate(25 38 18)" fill="#8e24aa"/>
                <ellipse cx="18" cy="29" rx="10" ry="8" transform="rotate(-15 18 29)" fill="#9c27b0"/>
                <ellipse cx="42" cy="29" rx="10" ry="8" transform="rotate(15 42 29)" fill="#ab47bc"/>
                <ellipse cx="30" cy="34" rx="10" ry="11" fill="#6a1b9a"/>
                <circle cx="30" cy="26" r="3.5" fill="#ffca28"/>
            </svg>
        </div>

        <!-- Tên và lớp (Font Lobster màu đỏ) -->
        <h1>Nguyễn Phương<br>Anh</h1>
        <div class="class-name">12a13</div>

        <!-- Nốt nhạc -->
        <div class="music-notes">♫ ♪</div>

        <!-- 4 khung sở thích / phong cách (Font Lobster, màu xanh navy, cao 35px) -->
        <div class="info-list">
            <div class="info-box">Quan sát, chiêm ngưỡng</div>
            <div class="info-box">Mô hình không gian</div>
            <div class="info-box">Làm nhạc và thiết kế</div>
            <div class="info-box">Chu du, tự do</div>
        </div>

        <!-- Hạt cà phê vẽ bằng SVG -->
        <div class="coffee-bean-divider" title="Hạt cà phê">
            <svg width="26" height="32" viewBox="0 0 36 44" fill="none" xmlns="http://w3.org">
                <g transform="rotate(-18 18 22)">
                    <ellipse cx="18" cy="22" rx="13" ry="18" fill="#5D3A1A" stroke="#3E2510" stroke-width="2"/>
                    <path d="M11 9C8 14 8 28 11 35" stroke="#8C5A2B" stroke-width="2.5" stroke-linecap="round"/>
                    <path d="M18 5C14 14 22 28 18 39" stroke="#2B1708" stroke-width="2.5" stroke-linecap="round"/>
                </g>
            </svg>
        </div>

        <!-- Các câu trích dẫn -->
        <div class="quote-vi">Tình tứ mang từ tính</div>
        <div class="quote-en">Don't forget your life</div>

        <!-- Bó hoa violet 3 bông phía dưới -->
        <div class="violet-bottom" title="Bó hoa Violet">
            <svg width="56" height="60" viewBox="0 0 80 85" fill="none" xmlns="http://w3.org">
                <!-- Các cành hoa đan chéo -->
                <path d="M24 32L40 76" stroke="#2e7d32" stroke-width="2.8" stroke-linecap="round"/>
                
