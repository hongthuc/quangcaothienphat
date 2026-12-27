<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>CÔNG TY TNHH QUẢNG CÁO VÀ NỘI THẤT THIÊN PHÁT | quangcaothienphat.com</title>
    <meta name="description" content="CÔNG TY TNHH QUẢNG CÁO VÀ NỘI THẤT THIÊN PHÁT - Chuyên thiết kế, gia công, thi công bảng hiệu chữ nổi Mica, Inox, hộp đèn, LED, ốp mặt dựng Alu, nội thất tại 36 Tạ Mỹ Duật, Phường An Hải, TP Đà Nẵng. Hotline: 0975.009.944">

    <!-- Ảnh thumbnail logo khi chia sẻ đường link website trên Zalo, Facebook -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://quangcaothienphat.com/">
    <meta property="og:site_name" content="Quảng Cáo và Nội Thất Thiên Phát">
    <meta property="og:title" content="CÔNG TY TNHH QUẢNG CÁO VÀ NỘI THẤT THIÊN PHÁT - Đà Nẵng">
    <meta property="og:description" content="Thiết kế & thi công bảng hiệu quảng cáo, chữ nổi Mica/Inox, hộp đèn, mặt dựng Alu, vách CNC trọn gói tại Đà Nẵng. Hotline: 0975.009.944">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1SwW5nHo4EhcWRitUeChYYd1KwElKuhas&sz=w1000">
    <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1SwW5nHo4EhcWRitUeChYYd1KwElKuhas=w1000">
    <meta property="og:image:width" content="1000">
    <meta property="og:image:height" content="1000">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="CÔNG TY TNHH QUẢNG CÁO VÀ NỘI THẤT THIÊN PHÁT">
    <meta name="twitter:description" content="Thi công bảng hiệu quảng cáo & nội thất uy tín tại 36 Tạ Mỹ Duật, Phường An Hải, TP Đà Nẵng.">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1SwW5nHo4EhcWRitUeChYYd1KwElKuhas&sz=w1000">
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1SwW5nHo4EhcWRitUeChYYd1KwElKuhas&sz=w200">

    <!-- Font Inter & Font Awesome Icons -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            DEFAULT: '#B91C1C',   /* Đỏ đậm chủ đạo theo nhận diện quảng cáo Thiên Phát */
                            dark: '#991B1B',
                            light: '#FEF2F2',
                            gold: '#D97706',      /* Vàng đồng điểm nhấn sang trọng */
                            goldLight: '#F59E0B',
                            navy: '#1E293B',      /* Xám xanh đậm chuẩn Flatsome */
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Chống tràn viền ngang, chống lệch phải tuyệt đối trên mọi màn hình */
        html, body {
            max-width: 100%;
            overflow-x: hidden;
            scroll-behavior: smooth;
            font-family: 'Inter', sans-serif;
            background-color: #ffffff;
            color: #1e293b;
        }

        /* Chiều ngang giao diện máy tính = 98% màn hình, điện thoại căn đều gọn gàng */
        .container-98 {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
            box-sizing: border-box;
        }
        @media (min-width: 1024px) {
            .container-98 {
                width: 98%;
                max-width: 98%;
                padding-left: 0;
                padding-right: 0;
            }
        }

        /* Tiêu đề danh mục chuẩn theme Flatsome (Section Title Normal) */
        .flatsome-section-title {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #e2e8f0;
            margin-bottom: 16px;
        }
        .flatsome-section-title h2 {
            position: relative;
            display: inline-block;
            padding-bottom: 8px;
            margin-bottom: -2px;
            border-bottom: 2px solid #B91C1C;
            font-weight: 700;
            text-transform: uppercase;
            color: #1e293b;
        }

        /* Tỷ lệ 2 ảnh banner chuẩn 300x250 trên điện thoại và 1920x1000 trên máy tính */
        .hero-banner-box {
            width: 100%;
            aspect-ratio: 300 / 250;
            position: relative;
            overflow: hidden;
        }
        @media (min-width: 768px) {
            .hero-banner-box {
                aspect-ratio: 1920 / 1000;
            }
        }

        /* Dropdown menu trên máy tính chuẩn Flatsome */
        .nav-item-has-dropdown {
            position: relative;
        }
        .nav-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            pointer-events: none;
        }
        .nav-item-has-dropdown:hover .nav-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
            pointer-events: auto;
        }

        /* Hiệu ứng ảnh sản phẩm chuẩn Flatsome */
        .product-card-img {
            transition: transform 0.35s ease;
        }
        .product-card:hover .product-card-img {
            transform: scale(1.05);
        }

        /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
        @keyframes pulseRing {
            0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(185, 28, 28, 0.55); }
            70% { transform: scale(1); box-shadow: 0 0 0 12px rgba(185, 28, 28, 0); }
            100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(185, 28, 28, 0); }
        }
        .btn-hotline-pulse {
            animation: pulseRing 2s infinite;
        }
    </style>
</head>
<body class="bg-white text-slate-800 antialiased">

    <!-- ==================== HEADER CHUẨN FLATSOME ==================== -->
    <!-- Hàng trên: Logo gọn nhỏ, Ô tìm kiếm, Giỏ hàng (KHÔNG để nút Gọi ngay để tránh tràn viền) -->
    <header id="site-header" class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200 w-full">
        <div class="container-98 py-2.5">
            <div class="flex items-center justify-between gap-2 sm:gap-4">
                <!-- Nút mở menu trên điện thoại -->
                <button id="mobile-menu-btn" type="button" aria-label="Mở danh mục"
                    class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-slate-700 hover:bg-slate-100 shrink-0">
                    <i class="fa-solid fa-bars text-lg"></i>
                </button>

                <!-- Logo chỉnh gọn nhỏ lại + Tên thương hiệu ẩn gọn trên màn hình quá nhỏ -->
                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
                    <img src="https://drive.google.com/thumbnail?id=1SwW5nHo4EhcWRitUeChYYd1KwElKuhas&sz=w400"
                         data-drive-id="1SwW5nHo4EhcWRitUeChYYd1KwElKuhas"
                         data-fallback="Thien+Phat"
                         alt="Logo Công ty TNHH Quảng Cáo và Nội Thất Thiên Phát"
                         onerror="handleImgError(this)"
                         class="h-10 sm:h-11 md:h-12 w-auto max-w-[125px] sm:max-w-[150px] object-contain rounded-md">
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-xs md:text-sm font-extrabold text-brand tracking-tight uppercase">QUẢNG CÁO THIÊN PHÁT</span>
                        <span class="text-[10px] md:text-[11px] text-slate-500 font-medium">quangcaothienphat.com</span>
                    </div>
                </a>

                <!-- Ô tìm kiếm ở hàng trên -->
                <div class="flex-1 max-w-xl mx-1 sm:mx-3">
                    <form id="search-form" class="relative flex items-center w-full">
                        <input id="search-input" type="text"
                               placeholder="Tìm bảng hiệu, chữ nổi, hộp đèn..."
                               class="w-full pl-3 pr-10 py-2 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand focus:bg-white transition">
                        <button type="submit" aria-label="Tìm kiếm"
                                class="absolute right-1 top-1/2 -translate-y-1/2 w-8 h-8 flex items-center justify-center rounded-full bg-brand text-white hover:bg-brand-dark transition">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </form>
                </div>

                <!-- Nút giỏ hàng chuẩn Flatsome ở hàng trên -->
                <button id="cart-open-btn" type="button"
                        class="flex items-center gap-2 px-2.5 sm:px-3.5 py-2 rounded-full border border-slate-200 hover:border-brand hover:bg-brand-light transition shrink-0">
                    <span class="hidden md:inline text-xs font-semibold text-slate-700 uppercase">Giỏ hàng</span>
                    <div class="relative flex items-center justify-center text-brand">
                        <i class="fa-solid fa-bag-shopping text-lg"></i>
                        <span id="cart-badge-count"
                              class="absolute -top-2 -right-2.5 min-w-[18px] h-[18px] px-1 flex items-center justify-center rounded-full bg-brand text-white text-[10px] font-bold">0</span>
                    </div>
                </button>
            </div>
        </div>

        <!-- Hàng dưới: Thanh Danh Mục trên máy tính (chữ nhỏ gọn, viết liền 1 hàng, không xuống dòng tên danh mục) -->
        <nav class="hidden lg:block bg-brand text-white border-t border-brand-dark w-full">
            <div class="container-98">
                <ul class="flex items-center justify-center flex-wrap gap-x-4 xl:gap-x-6 py-0 text-[11px] xl:text-[12px] font-semibold uppercase tracking-tight">
                    <li>
                        <a href="#trang-chu" class="block py-2.5 whitespace-nowrap hover:text-amber-300 transition">Trang chủ</a>
                    </li>
                    <li>
                        <a href="#gioi-thieu" class="block py-2.5 whitespace-nowrap hover:text-amber-300 transition">Giới thiệu</a>
                    </li>

                    <!-- Dropdown Dịch vụ / Loại bảng hiệu -->
                    <li class="nav-item-has-dropdown">
                        <a href="#dich-vu" class="flex items-center gap-1 py-2.5 whitespace-nowrap hover:text-amber-300 transition">
                            <span>Dịch vụ / Loại bảng hiệu</span>
                            <i class="fa-solid fa-chevron-down text-[9px]"></i>
                        </a>
                        <div class="nav-dropdown-menu absolute left-0 top-full w-64 bg-white text-slate-800 shadow-xl rounded-b-lg border border-slate-200 py-2 z-50 normal-case font-medium text-xs">
                            <a href="#cat-chu-noi" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Bảng hiệu chữ nổi</a>
                            <a href="#cat-hop-den" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Bảng hiệu hộp đèn</a>
                            <a href="#cat-led" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Bảng hiệu đèn LED &amp; Điện tử</a>
                            <a href="#cat-mat-dung" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Mặt dựng &amp; Trang trí nội ngoại thất</a>
                            <a href="#cat-nganh-nghe" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Dịch vụ theo ngành nghề</a>
                        </div>
                    </li>

                    <!-- Dropdown Dự án đã làm -->
                    <li class="nav-item-has-dropdown">
                        <a href="#du-an" class="flex items-center gap-1 py-2.5 whitespace-nowrap hover:text-amber-300 transition">
                            <span>Dự án đã làm</span>
                            <i class="fa-solid fa-chevron-down text-[9px]"></i>
                        </a>
                        <div class="nav-dropdown-menu absolute left-0 top-full w-64 bg-white text-slate-800 shadow-xl rounded-b-lg border border-slate-200 py-2 z-50 normal-case font-medium text-xs">
                            <a href="#du-an" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                            <a href="#du-an" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Hộp đèn / LED vẫy</a>
                            <a href="#du-an" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Backdrop lễ tân / Văn phòng</a>
                            <a href="#du-an" class="block px-4 py-2 hover:bg-brand-light hover:text-brand transition">Chữ nổi nghệ thuật / Neon Sign</a>
                        </div>
                    </li>

                    <li>
                        <a href="#bang-gia" class="block py-2.5 whitespace-nowrap hover:text-amber-300 transition">Bảng giá</a>
                    </li>
                    <li>
                        <a href="#tin-tuc" class="block py-2.5 whitespace-nowrap hover:text-amber-300 transition">Tin tức</a>
                    </li>
                    <li>
                        <a href="#lien-he" class="block py-2.5 whitespace-nowrap hover:text-amber-300 transition">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>
    </header>

    <!-- ==================== MENU NGĂN KÉO ĐIỆN THOẠI (MOBILE DRAWER) ==================== -->
    <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
    <aside id="mobile-drawer"
           class="fixed top-0 left-0 bottom-0 w-[82%] max-w-[310px] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 bg-brand text-white">
            <span class="text-xs font-bold uppercase tracking-wide">Danh mục Thiên Phát</span>
            <button id="mobile-drawer-close" type="button" class="w-8 h-8 flex items-center justify-center rounded-full hover:bg-white/20">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto divide-y divide-slate-100 text-xs font-semibold uppercase text-slate-800">
            <a href="#trang-chu" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand">Trang chủ</a>
            <a href="#gioi-thieu" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand">Giới thiệu</a>

            <!-- Accordion Dịch vụ -->
            <div>
                <button type="button" onclick="toggleMobileSub('sub-dich-vu')"
                        class="w-full flex items-center justify-between px-4 py-3 hover:bg-brand-light hover:text-brand uppercase">
                    <span>Dịch vụ / Loại bảng hiệu</span>
                    <i class="fa-solid fa-chevron-down text-[10px]"></i>
                </button>
                <div id="sub-dich-vu" class="hidden bg-slate-50 normal-case font-medium text-slate-700 divide-y divide-slate-100">
                    <a href="#cat-chu-noi" class="mobile-nav-link block pl-7 pr-4 py-2.5 hover:text-brand">Bảng hiệu chữ nổi</a>
                    <a href="#cat-hop-den" class="mobile-nav-link block pl-7 pr-4 py-2.5 hover:text-brand">Bảng hiệu hộp đèn</a>
                    <a href="#cat-led" class="mobile-nav-link block pl-7 pr-4 py-2.5 hover:text-brand">Bảng hiệu đèn LED &amp; Điện tử</a>
                    <a href="#cat-mat-dung" class="mobile-nav-link block pl-7 pr-4 py-2.5 hover:text-brand">Mặt dựng &amp; Trang trí nội ngoại thất</a>
                    <a href="#cat-nganh-nghe" class="mobile-nav-link block pl-7 pr-4 py-2.5 hover:text-brand">Dịch vụ theo ngành nghề</a>
                </div>
            </div>

            <!-- Accordion Dự án -->
            <div>
                <button type="button" onclick="toggleMobileSub('sub-du-an')"
                        class="w-full flex items-center justify-between px-4 py-3 hover:bg-brand-light hover:text-brand uppercase">
                    <span>Dự án đã làm</span>
                    <i class="fa-solid fa-chevron-down text-[10px]"></i>
                </button>
                <div id="sub-du-an" class="hidden bg-slate-50 normal-case font-medium text-slate-700 divide-y divide-slate-100">
                    <a href="#du-an" class="mobile-nav-link block pl-7 pr-4 py-2.5 hover:text-brand">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                    <a href="#du-an" class="mobile-nav-link block pl-7 pr-4 py-2.5 hover:text-brand">Hộp đèn / LED vẫy</a>
                    <a href="#du-an" class="mobile-nav-link block pl-7 pr-4 py-2.5 hover:text-brand">Backdrop lễ tân / Văn phòng</a>
                    <a href="#du-an" class="mobile-nav-link block pl-7 pr-4 py-2.5 hover:text-brand">Chữ nổi nghệ thuật / Neon Sign</a>
                </div>
            </div>

            <a href="#bang-gia" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand">Bảng giá</a>
            <a href="#tin-tuc" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand">Tin tức</a>
            <a href="#lien-he" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand">Liên hệ</a>
        </div>
        <div class="p-4 border-t border-slate-200 bg-slate-50 text-[11px] text-slate-600 space-y-1">
            <p class="font-bold text-brand">CÔNG TY TNHH QUẢNG CÁO VÀ NỘI THẤT THIÊN PHÁT</p>
            <p><i class="fa-solid fa-location-dot text-brand mr-1"></i> 36 Tạ Mỹ Duật, P. An Hải, TP Đà Nẵng</p>
            <p><i class="fa-solid fa-phone text-brand mr-1"></i> Hotline/Zalo: 0975.009.944</p>
        </div>
    </aside>

    <!-- ==================== NỘI DUNG CHÍNH ==================== -->
    <main id="trang-chu" class="w-full">

        <!-- ==================== 2 ẢNH BANNER TỰ TRƯỢT 3 GIÂY (1920x1000 PC | 300x250 MOBILE) ==================== -->
        <section class="w-full pt-2 sm:pt-3 pb-4">
            <div class="container-98">
                <div id="hero-slider" class="hero-banner-box rounded-xl shadow-md bg-slate-900 select-none">
                    <!-- Track trượt ngang 2 banner kích thước bằng nhau tuyệt đối -->
                    <div id="hero-slides-track" class="flex w-full h-full transition-transform duration-700 ease-in-out">

                        <!-- BANNER 1 -->
                        <div class="w-full h-full shrink-0 relative overflow-hidden">
                            <!-- Ảnh nền thực tế công trình -->
                            <img src="https://drive.google.com/thumbnail?id=1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN&sz=w1600"
                                 data-drive-id="1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN"
                                 data-fallback="Quang+Cao+Thien+Phat"
                                 alt="Thi công bảng hiệu quảng cáo Thiên Phát Đà Nẵng"
                                 onerror="handleImgError(this)"
                                 class="w-full h-full object-cover object-center">
                            <!-- Lớp phủ tối tạo độ nổi bật cho chữ -->
                            <div class="absolute inset-0 bg-gradient-to-r from-slate-950/90 via-slate-900/75 to-brand-dark/50"></div>

                            <!-- Khung chữ có khoảng cách an toàn rộng rãi cách xa viền banner trên cả PC và Mobile -->
                            <div class="absolute inset-0 flex items-center justify-center md:justify-start px-9 py-7 sm:px-14 sm:py-10 md:px-20 md:py-14 lg:px-28 lg:py-16">
                                <div class="w-full max-w-2xl text-center md:text-left">
                                    <p class="text-[10px] sm:text-xs md:text-sm lg:text-base font-bold uppercase tracking-widest text-amber-400 mb-1.5 md:mb-3">
                                        QUẢNG CÁO &amp; NỘI THẤT THIÊN PHÁT — ĐÀ NẴNG
                                    </p>
                                    <h1 class="text-sm sm:text-xl md:text-3xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight drop-shadow-md mb-2 md:mb-4">
                                        THIẾT KẾ &amp; THI CÔNG BẢNG HIỆU QUẢNG CÁO CHUYÊN NGHIỆP
                                    </h1>
                                    <p class="text-[10px] sm:text-xs md:text-base lg:text-lg text-slate-100 leading-relaxed mb-3 md:mb-6">
                                        Chữ nổi Mica, Inox 304, hộp đèn hút nổi, LED ma trận &amp; mặt dựng Alu. Xưởng sản xuất trực tiếp — Báo giá gốc tại xưởng.
                                    </p>
                                    <div class="flex flex-wrap items-center justify-center md:justify-start gap-2 md:gap-3">
                                        <a href="#form-bao-gia"
                                           class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand hover:bg-brand-dark text-white text-[11px] sm:text-xs md:text-sm font-bold shadow-lg transition">
                                            <span>Nhận báo giá ngay</span>
                                            <i class="fa-solid fa-arrow-right text-[10px]"></i>
                                        </a>
                                        <a href="#dich-vu"
                                           class="inline-flex items-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] sm:text-xs md:text-sm font-semibold backdrop-blur-sm transition">
                                            Xem mẫu bảng hiệu
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- BANNER 2 -->
                        <div class="w-full h-full shrink-0 relative overflow-hidden">
                            <!-- Ảnh nền thực tế dự án nội thất & backdrop -->
                            <img src="https://drive.google.com/thumbnail?id=1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6&sz=w1600"
                                 data-drive-id="1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6"
                                 data-fallback="Noi+That+Thien+Phat"
                                 alt="Thi công nội ngoại thất, backdrop lễ tân Thiên Phát"
                                 onerror="handleImgError(this)"
                                 class="w-full h-full object-cover object-center">
                            <!-- Lớp phủ tối tạo độ tương phản cao -->
                            <div class="absolute inset-0 bg-gradient-to-r from-brand-dark/85 via-slate-950/80 to-slate-900/55"></div>

                            <!-- Khung chữ cách xa 4 viền banner đảm bảo không thiếu chữ trên điện thoại 300x250 & PC 1920x1000 -->
                            <div class="absolute inset-0 flex items-center justify-center md:justify-start px-9 py-7 sm:px-14 sm:py-10 md:px-20 md:py-14 lg:px-28 lg:py-16">
                                <div class="w-full max-w-2xl text-center md:text-left">
                                    <p class="text-[10px] sm:text-xs md:text-sm lg:text-base font-bold uppercase tracking-widest text-amber-300 mb-1.5 md:mb-3">
                                        TRỌN GÓI KHẢO SÁT — THIẾT KẾ — THI CÔNG
                                    </p>
                                    <h2 class="text-sm sm:text-xl md:text-3xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight drop-shadow-md mb-2 md:mb-4">
                                        MẶT DỰNG ALU, VÁCH CNC &amp; BACKDROP VĂN PHÒNG
                                    </h2>
                                    <p class="text-[10px] sm:text-xs md:text-base lg:text-lg text-slate-100 leading-relaxed mb-3 md:mb-6">
                                        Nâng tầm thương hiệu cho Spa, Quán Cafe, Shop thời trang, Showroom &amp; Công ty tại Đà Nẵng. Hotline: 0975.009.944.
                                    </p>
                                    <div class="flex flex-wrap items-center justify-center md:justify-start gap-2 md:gap-3">
                                        <a href="#du-an"
                                           class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-amber-500 hover:bg-amber-600 text-slate-950 text-[11px] sm:text-xs md:text-sm font-bold shadow-lg transition">
                                            <span>Xem dự án đã làm</span>
                                            <i class="fa-solid fa-arrow-right text-[10px]"></i>
                                        </a>
                                        <a href="#bang-gia"
                                           class="inline-flex items-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] sm:text-xs md:text-sm font-semibold backdrop-blur-sm transition">
                                            Tham khảo bảng giá
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>

                    </div>

                    <!-- Nút điều hướng Trái / Phải gọn sát viền, không che chữ -->
                    <button id="banner-prev" type="button" aria-label="Banner trước"
                            class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-9 sm:h-9 md:w-11 md:h-11 rounded-full bg-black/35 hover:bg-brand text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-left text-xs md:text-sm"></i>
                    </button>
                    <button id="banner-next" type="button" aria-label="Banner sau"
                            class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-9 sm:h-9 md:w-11 md:h-11 rounded-full bg-black/35 hover:bg-brand text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-right text-xs md:text-sm"></i>
                    </button>

                    <!-- Dấu chấm chỉ báo slide nằm gọn sát đáy -->
                    <div class="absolute bottom-2 sm:bottom-3 md:bottom-5 left-1/2 -translate-x-1/2 flex items-center gap-2">
                        <button type="button" data-slide="0" class="banner-dot w-5 sm:w-7 h-1.5 sm:h-2 rounded-full bg-amber-400 transition-all"></button>
                        <button type="button" data-slide="1" class="banner-dot w-2 sm:w-2.5 h-1.5 sm:h-2 rounded-full bg-white/50 hover:bg-white transition-all"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== THANH TÌM KIẾM KẾT QUẢ (HIỂN THỊ KHI TÌM KIẾM) ==================== -->
        <section id="search-results-section" class="hidden py-4 bg-slate-50 border-y border-slate-200">
            <div class="container-98">
                <div class="flex items-center justify-between mb-3">
                    <h2 id="search-results-title" class="text-sm sm:text-base font-bold text-slate-800 uppercase">Kết quả tìm kiếm</h2>
                    <button id="clear-search-btn" type="button" class="text-xs font-semibold text-brand hover:underline">Đóng kết quả</button>
                </div>
                <div id="search-results-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4"></div>
            </div>
        </section>

        <!-- ==================== THANH LỌC NHANH DANH MỤC GỌN GÀNG TRANG CHỦ ==================== -->
        <section id="dich-vu" class="py-3 bg-slate-50 border-y border-slate-200">
            <div class="container-98">
                <div class="flex items-center gap-2 overflow-x-auto pb-1 no-scrollbar justify-start lg:justify-center">
                    <a href="#cat-chu-noi" class="shrink-0 px-3 py-1.5 rounded-md bg-white border border-slate-200 hover:border-brand hover:text-brand text-[11px] sm:text-xs font-semibold text-slate-700 whitespace-nowrap transition">Bảng hiệu chữ nổi</a>
                    <a href="#cat-hop-den" class="shrink-0 px-3 py-1.5 rounded-md bg-white border border-slate-200 hover:border-brand hover:text-brand text-[11px] sm:text-xs font-semibold text-slate-700 whitespace-nowrap transition">Bảng hiệu hộp đèn</a>
                    <a href="#cat-led" class="shrink-0 px-3 py-1.5 rounded-md bg-white border border-slate-200 hover:border-brand hover:text-brand text-[11px] sm:text-xs font-semibold text-slate-700 whitespace-nowrap transition">Đèn LED &amp; Điện tử</a>
                    <a href="#cat-mat-dung" class="shrink-0 px-3 py-1.5 rounded-md bg-white border border-slate-200 hover:border-brand hover:text-brand text-[11px] sm:text-xs font-semibold text-slate-700 whitespace-nowrap transition">Mặt dựng &amp; Nội ngoại thất</a>
                    <a href="#cat-nganh-nghe" class="shrink-0 px-3 py-1.5 rounded-md bg-white border border-slate-200 hover:border-brand hover:text-brand text-[11px] sm:text-xs font-semibold text-slate-700 whitespace-nowrap transition">Dịch vụ theo ngành nghề</a>
                    <a href="#du-an" class="shrink-0 px-3 py-1.5 rounded-md bg-white border border-slate-200 hover:border-brand hover:text-brand text-[11px] sm:text-xs font-semibold text-slate-700 whitespace-nowrap transition">Dự án đã làm</a>
                </div>
            </div>
        </section>

        <!-- ==================== DANH MỤC 1: BẢNG HIỆU CHỮ NỔI ==================== -->
        <section id="cat-chu-noi" class="py-6 sm:py-8">
            <div class="container-98">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Bảng hiệu chữ nổi</h2>
                    <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-brand hover:underline whitespace-nowrap">Báo giá nhanh <i class="fa-solid fa-angle-right"></i></a>
                </div>
                <div id="grid-chu-noi" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- ==================== DANH MỤC 2: BẢNG HIỆU HỘP ĐÈN ==================== -->
        <section id="cat-hop-den" class="py-6 sm:py-8 bg-slate-50">
            <div class="container-98">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Bảng hiệu hộp đèn</h2>
                    <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-brand hover:underline whitespace-nowrap">Báo giá nhanh <i class="fa-solid fa-angle-right"></i></a>
                </div>
                <div id="grid-hop-den" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- ==================== DANH MỤC 3: BẢNG HIỆU ĐÈN LED & ĐIỆN TỬ ==================== -->
        <section id="cat-led" class="py-6 sm:py-8">
            <div class="container-98">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Bảng hiệu đèn LED &amp; Điện tử</h2>
                    <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-brand hover:underline whitespace-nowrap">Báo giá nhanh <i class="fa-solid fa-angle-right"></i></a>
                </div>
                <div id="grid-led" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-3 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- ==================== DANH MỤC 4: MẶT DỰNG & TRANG TRÍ NỘI NGOẠI THẤT ==================== -->
        <section id="cat-mat-dung" class="py-6 sm:py-8 bg-slate-50">
            <div class="container-98">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Mặt dựng &amp; Trang trí nội ngoại thất</h2>
                    <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-brand hover:underline whitespace-nowrap">Báo giá nhanh <i class="fa-solid fa-angle-right"></i></a>
                </div>
                <div id="grid-mat-dung" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-3 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- ==================== DANH MỤC 5: DỊCH VỤ THEO NGÀNH NGHỀ ==================== -->
        <section id="cat-nganh-nghe" class="py-6 sm:py-8">
            <div class="container-98">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Dịch vụ theo ngành nghề</h2>
                    <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-brand hover:underline whitespace-nowrap">Báo giá nhanh <i class="fa-solid fa-angle-right"></i></a>
                </div>
                <div id="grid-nganh-nghe" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- ==================== DỰ ÁN ĐÃ LÀM ==================== -->
        <section id="du-an" class="py-6 sm:py-8 bg-slate-50">
            <div class="container-98">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Dự án đã làm</h2>
                    <a href="https://www.facebook.com/profile.php?id=100095300866249" target="_blank" rel="noopener"
                       class="text-[11px] sm:text-xs font-semibold text-brand hover:underline whitespace-nowrap">Xem thêm trên Fanpage <i class="fa-solid fa-angle-right"></i></a>
                </div>
                <div id="grid-du-an" class="grid grid-cols-2 sm:grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- ==================== GIỚI THIỆU CÔNG TY (CẤU TRÚC 2 CỘT CHUẨN UX BUILDER) ==================== -->
        <section id="gioi-thieu" class="py-8 sm:py-10 bg-white">
            <div class="container-98">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Giới thiệu về Quảng Cáo &amp; Nội Thất Thiên Phát</h2>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="lg:col-span-5">
                        <div class="rounded-xl overflow-hidden shadow-md border border-slate-200 aspect-[4/3] bg-slate-100">
                            <img src="https://drive.google.com/thumbnail?id=1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC&sz=w1000"
                                 data-drive-id="1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC"
                                 data-fallback="Thien+Phat+Da+Nang"
                                 alt="Công ty TNHH Quảng Cáo và Nội Thất Thiên Phát Đà Nẵng"
                                 onerror="handleImgError(this)"
                                 class="w-full h-full object-cover">
                        </div>
                    </div>
                    <div class="lg:col-span-7 space-y-3 text-xs sm:text-sm text-slate-700 leading-relaxed">
                        <h3 class="text-base sm:text-lg font-extrabold text-brand uppercase">
                            CÔNG TY TNHH QUẢNG CÁO VÀ NỘI THẤT THIÊN PHÁT
                        </h3>
                        <p>
                            Với xưởng sản xuất trực tiếp đặt tại <strong>36 Tạ Mỹ Duật, Phường An Hải, TP Đà Nẵng</strong>, Thiên Phát chuyên tư vấn, thiết kế và thi công trọn gói các hạng mục bảng hiệu quảng cáo ngoài trời, chữ nổi Mica, chữ nổi Inox 304, hộp đèn hút nổi, đèn LED điện tử, ốp mặt dựng Aluminium và trang trí nội thất văn phòng, showroom.
                        </p>
                        <p>
                            Chúng tôi cam kết sử dụng vật liệu chính hãng, gia công sắc nét bằng máy CNC và Laser hiện đại, tiến độ bàn giao nhanh chóng cùng chế độ bảo hành dài hạn giúp thương hiệu của quý khách nổi bật và bền đẹp theo thời gian.
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-2">
                            <div class="flex items-center gap-2.5 p-2.5 rounded-lg bg-slate-50 border border-slate-200">
                                <i class="fa-solid fa-compass-drafting text-brand text-base"></i>
                                <span class="font-semibold text-slate-800 text-xs">Khảo sát &amp; thiết kế 2D/3D tận nơi</span>
                            </div>
                            <div class="flex items-center gap-2.5 p-2.5 rounded-lg bg-slate-50 border border-slate-200">
                                <i class="fa-solid fa-industry text-brand text-base"></i>
                                <span class="font-semibold text-slate-800 text-xs">Gia công trực tiếp tại xưởng Đà Nẵng</span>
                            </div>
                            <div class="flex items-center gap-2.5 p-2.5 rounded-lg bg-slate-50 border border-slate-200">
                                <i class="fa-solid fa-shield-halved text-brand text-base"></i>
                                <span class="font-semibold text-slate-800 text-xs">Bảo hành kết cấu &amp; hệ thống LED uy tín</span>
                            </div>
                            <div class="flex items-center gap-2.5 p-2.5 rounded-lg bg-slate-50 border border-slate-200">
                                <i class="fa-solid fa-tags text-brand text-base"></i>
                                <span class="font-semibold text-slate-800 text-xs">Báo giá minh bạch, tối ưu chi phí</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== BẢNG GIÁ THAM KHẢO (ĐƠN GIẢN, CHUẨN FLATSOME) ==================== -->
        <section id="bang-gia" class="py-8 sm:py-10 bg-slate-50">
            <div class="container-98">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Bảng giá thi công bảng hiệu tham khảo</h2>
                </div>
                <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse text-xs sm:text-sm">
                            <thead>
                                <tr class="bg-brand text-white">
                                    <th class="py-3 px-3 sm:px-4 font-semibold">Hạng mục thi công</th>
                                    <th class="py-3 px-3 sm:px-4 font-semibold">Quy cách vật liệu tiêu chuẩn</th>
                                    <th class="py-3 px-3 sm:px-4 font-semibold whitespace-nowrap">Đơn vị</th>
                                    <th class="py-3 px-3 sm:px-4 font-semibold whitespace-nowrap text-right">Giá tham khảo</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-slate-200 text-slate-700">
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3 px-3 sm:px-4 font-semibold text-slate-900">Ốp mặt dựng Alu ngoài trời</td>
                                    <td class="py-3 px-3 sm:px-4">Alu Alcorest / Trieuchen dày 3mm, khung sắt mạ kẽm 25x25</td>
                                    <td class="py-3 px-3 sm:px-4 whitespace-nowrap">m²</td>
                                    <td class="py-3 px-3 sm:px-4 font-bold text-brand text-right whitespace-nowrap">580.000đ - 850.000đ</td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3 px-3 sm:px-4 font-semibold text-slate-900">Chữ nổi Mica viền Inox vàng gương</td>
                                    <td class="py-3 px-3 sm:px-4">Mặt Mica Đài Loan 3mm, hông Inox 304, LED Hàn Quốc</td>
                                    <td class="py-3 px-3 sm:px-4 whitespace-nowrap">m²</td>
                                    <td class="py-3 px-3 sm:px-4 font-bold text-brand text-right whitespace-nowrap">2.800.000đ - 4.200.000đ</td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3 px-3 sm:px-4 font-semibold text-slate-900">Hộp đèn in bạt Hiflex / 3M</td>
                                    <td class="py-3 px-3 sm:px-4">Khung sắt hộp, bạt xuyên sáng in UV, đèn LED rọi trong</td>
                                    <td class="py-3 px-3 sm:px-4 whitespace-nowrap">m²</td>
                                    <td class="py-3 px-3 sm:px-4 font-bold text-brand text-right whitespace-nowrap">650.000đ - 1.350.000đ</td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3 px-3 sm:px-4 font-semibold text-slate-900">Hộp đèn hút nổi Mica 40x60cm</td>
                                    <td class="py-3 px-3 sm:px-4">Khung nhôm định hình, mặt Mica hút nổi 2 mặt có LED</td>
                                    <td class="py-3 px-3 sm:px-4 whitespace-nowrap">Bộ</td>
                                    <td class="py-3 px-3 sm:px-4 font-bold text-brand text-right whitespace-nowrap">1.150.000đ - 1.450.000đ</td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3 px-3 sm:px-4 font-semibold text-slate-900">Vách ngăn CNC trang trí</td>
                                    <td class="py-3 px-3 sm:px-4">Gỗ MDF chống ẩm / tấm nhựa PVC cắt CNC sơn hoàn thiện</td>
                                    <td class="py-3 px-3 sm:px-4 whitespace-nowrap">m²</td>
                                    <td class="py-3 px-3 sm:px-4 font-bold text-brand text-right whitespace-nowrap">950.000đ - 1.650.000đ</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                    <div class="px-4 py-2.5 bg-amber-50 border-t border-amber-100 text-[11px] sm:text-xs text-slate-700 flex flex-wrap items-center justify-between gap-2">
                        <span>* Đơn giá thực tế phụ thuộc vào kích thước, vị trí lắp đặt và quy cách vật tư. Liên hệ <strong>0975.009.944</strong> để khảo sát miễn phí.</span>
                        <a href="#form-bao-gia" class="font-bold text-brand hover:underline">Gửi yêu cầu báo giá chi tiết &rarr;</a>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC) ==================== -->
        <section id="tin-tuc" class="py-8 sm:py-10 bg-white">
            <div class="container-98">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Tin tức &amp; Kiến thức quảng cáo</h2>
                </div>
                <div id="grid-tin-tuc" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
            </div>
        </section>

        <!-- ==================== FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ ==================== -->
        <section id="form-bao-gia" class="py-8 sm:py-10 bg-slate-50 border-t border-slate-200">
            <div class="container-98">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Gửi yêu cầu tư vấn &amp; Báo giá miễn phí</h2>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                    <!-- Cột trái: Thông tin cam kết & liên hệ nhanh -->
                    <div class="lg:col-span-5 bg-brand text-white rounded-xl p-5 sm:p-7 flex flex-col justify-between shadow-sm">
                        <div class="space-y-4">
                            <h3 class="text-base sm:text-lg font-extrabold uppercase">Hỗ trợ khảo sát &amp; Báo giá nhanh</h3>
                            <p class="text-xs sm:text-sm text-red-100 leading-relaxed">
                                Để lại thông tin hạng mục bạn cần thi công, đội ngũ kỹ thuật của <strong>Quảng Cáo Thiên Phát</strong> sẽ liên hệ tư vấn chất liệu phù hợp và gửi báo giá chi tiết trong 15 phút.
                            </p>
                            <ul class="space-y-3 text-xs sm:text-sm pt-1">
                                <li class="flex items-start gap-2.5">
                                    <i class="fa-solid fa-location-dot mt-0.5 text-amber-300"></i>
                                    <span><strong>Địa chỉ:</strong> 36 Tạ Mỹ Duật, Phường An Hải, TP Đà Nẵng</span>
                                </li>
                                <li class="flex items-center gap-2.5">
                                    <i class="fa-solid fa-phone text-amber-300"></i>
                                    <span><strong>Hotline / Zalo:</strong> <a href="tel:0975009944" class="underline font-bold">0975.009.944</a></span>
                                </li>
                                <li class="flex items-center gap-2.5">
                                    <i class="fa-solid fa-globe text-amber-300"></i>
                                    <span><strong>Website:</strong> quangcaothienphat.com</span>
                                </li>
                                <li class="flex items-center gap-2.5">
                                    <i class="fa-solid fa-clock text-amber-300"></i>
                                    <span><strong>Giờ làm việc:</strong> 07:30 - 18:00 (Thứ 2 - Thứ 7)</span>
                                </li>
                            </ul>
                        </div>
                        <div class="mt-6 pt-4 border-t border-white/20 flex flex-wrap gap-2">
                            <a href="https://zalo.me/0975009944" target="_blank" rel="noopener"
                               class="inline-flex items-center gap-1.5 px-4 py-2 rounded-lg bg-white text-brand font-bold text-xs hover:bg-amber-300 hover:text-slate-900 transition">
                                <i class="fa-solid fa-comment-dots"></i> Nhắn Zalo ngay
                            </a>
                            <a href="tel:0975009944"
                               class="inline-flex items-center gap-1.5 px-4 py-2 rounded-lg bg-amber-400 text-slate-950 font-bold text-xs hover:bg-amber-300 transition">
                                <i class="fa-solid fa-phone-volume"></i> 0975.009.944
                            </a>
                        </div>
                    </div>

                    <!-- Cột phải: Form nhập yêu cầu báo giá -->
                    <div class="lg:col-span-7 bg-white rounded-xl p-5 sm:p-7 border border-slate-200 shadow-sm">
                        <form id="quote-request-form" class="space-y-4">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="q-name" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên <span class="text-brand">*</span></label>
                                    <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn"
                                           class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand">
                                </div>
                                <div>
                                    <label for="q-phone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo <span class="text-brand">*</span></label>
                                    <input id="q-phone" type="tel" required placeholder="VD: 0975.009.944"
                                           class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="q-service" class="block text-xs font-semibold text-slate-700 mb-1">Loại bảng hiệu / Dịch vụ quan tâm</label>
                                    <select id="q-service"
                                            class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand bg-white">
                                        <option value="Bảng hiệu chữ nổi (Mica / Inox / Tôn / Alu)">Bảng hiệu chữ nổi (Mica / Inox / Tôn / Alu)</option>
                                        <option value="Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)</option>
                                        <option value="Bảng hiệu đèn LED ma trận / Neon Sign / Màn hình LED">Bảng hiệu đèn LED ma trận / Neon Sign / Màn hình LED</option>
                                        <option value="Ốp mặt dựng Alu / Vách ngăn CNC / Tranh dán tường 3D">Ốp mặt dựng Alu / Vách ngăn CNC / Tranh dán tường 3D</option>
                                        <option value="Bảng hiệu Spa / Cafe / Shop thời trang / Công ty">Bảng hiệu Spa / Cafe / Shop thời trang / Công ty</option>
                                        <option value="Backdrop lễ tân / Văn phòng">Backdrop lễ tân / Văn phòng</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="q-size" class="block text-xs font-semibold text-slate-700 mb-1">Kích thước dự kiến / Địa chỉ lắp đặt</label>
                                    <input id="q-size" type="text" placeholder="VD: Ngang 4m x Cao 1.2m - Sơn Trà, Đà Nẵng"
                                           class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand">
                                </div>
                            </div>

                            <div>
                                <label for="q-note" class="block text-xs font-semibold text-slate-700 mb-1">Nội dung yêu cầu chi tiết</label>
                                <textarea id="q-note" rows="3" placeholder="Mô tả mẫu bảng hiệu mong muốn, yêu cầu ánh sáng hoặc thời gian cần lắp đặt..."
                                          class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand"></textarea>
                            </div>

                            <div class="flex flex-wrap items-center justify-between gap-3">
                                <button type="submit"
                                        class="px-6 py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs sm:text-sm font-bold shadow transition">
                                    <i class="fa-solid fa-paper-plane mr-1.5"></i> Gửi yêu cầu báo giá
                                </button>
                                <span id="quote-feedback" class="text-xs font-semibold text-emerald-700 hidden"></span>
                            </div>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ ==================== -->
        <section id="lien-he" class="py-8 sm:py-10 bg-white border-t border-slate-200">
            <div class="container-98">
                <div class="flatsome-section-title">
                    <h2 class="text-xs sm:text-sm md:text-base">Bản đồ chỉ đường &amp; Fanpage chính thức</h2>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                    <!-- Google Map trực tiếp tại trang chủ -->
                    <div class="lg:col-span-7 flex flex-col">
                        <div class="flex items-center justify-between mb-2">
                            <h3 class="text-xs sm:text-sm font-bold text-slate-800 uppercase">
                                <i class="fa-solid fa-map-location-dot text-brand mr-1.5"></i> Bản đồ 36 Tạ Mỹ Duật, Phường An Hải, TP Đà Nẵng
                            </h3>
                            <a href="https://maps.google.com/?q=36+Ta+My+Duat,+An+Hai,+Da+Nang" target="_blank" rel="noopener"
                               class="text-[11px] sm:text-xs font-semibold text-brand hover:underline whitespace-nowrap">Mở Google Maps</a>
                        </div>
                        <div class="rounded-xl overflow-hidden border border-slate-200 shadow-sm h-[320px] sm:h-[360px] w-full bg-slate-100">
                            <iframe title="Bản đồ Công ty TNHH Quảng Cáo và Nội Thất Thiên Phát - 36 Tạ Mỹ Duật, Đà Nẵng"
                                    src="https://maps.google.com/maps?q=36+T%E1%BA%A1+M%E1%BB%B9+Du%E1%BA%ADt,+Ph%C6%B0%E1%BB%9Dng+An+H%E1%BA%A3i,+%C4%90%C3%A0+N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                    class="w-full h-full border-0"
                                    loading="lazy"
                                    referrerpolicy="no-referrer-when-downgrade"></iframe>
                        </div>
                    </div>

                    <!-- Fanpage Facebook trực tiếp tại trang chủ -->
                    <div class="lg:col-span-5 flex flex-col">
                        <div class="flex items-center justify-between mb-2">
                            <h3 class="text-xs sm:text-sm font-bold text-slate-800 uppercase">
                                <i class="fa-brands fa-facebook text-blue-600 mr-1.5"></i> Fanpage Quảng Cáo Thiên Phát
                            </h3>
                            <a href="https://www.facebook.com/profile.php?id=100095300866249" target="_blank" rel="noopener"
                               class="text-[11px] sm:text-xs font-semibold text-blue-600 hover:underline whitespace-nowrap">Theo dõi Fanpage</a>
                        </div>
                        <div class="rounded-xl overflow-hidden border border-slate-200 shadow-sm bg-slate-50 flex flex-col h-[320px] sm:h-[360px]">
                            <!-- Thẻ nhận diện Fanpage rõ nét -->
                            <div class="p-3 bg-white border-b border-slate-200 flex items-center justify-between gap-2">
                                <div class="flex items-center gap-2.5 min-w-0">
                                    <img src="https://drive.google.com/thumbnail?id=1SwW5nHo4EhcWRitUeChYYd1KwElKuhas&sz=w200"
                                         data-drive-id="1SwW5nHo4EhcWRitUeChYYd1KwElKuhas"
                                         data-fallback="TP"
                                         alt="Avatar Fanpage Thiên Phát"
                                         onerror="handleImgError(this)"
                                         class="w-10 h-10 rounded-full object-contain border border-slate-200 bg-white shrink-0">
                                    <div class="min-w-0">
                                        <p class="text-xs font-bold text-slate-900 truncate">Quảng Cáo &amp; Nội Thất Thiên Phát</p>
                                        <p class="text-[11px] text-slate-500 truncate">Cập nhật công trình thực tế mỗi ngày</p>
                                    </div>
                                </div>
                                <a href="https://www.facebook.com/profile.php?id=100095300866249" target="_blank" rel="noopener"
                                   class="shrink-0 px-3 py-1.5 rounded-md bg-blue-600 hover:bg-blue-700 text-white text-[11px] font-bold transition">
                                    <i class="fa-brands fa-facebook-f mr-1"></i> Xem trang
                                </a>
                            </div>
                            <!-- Nhúng Facebook Page Plugin -->
                            <div class="flex-1 w-full overflow-hidden bg-white">
                                <iframe title="Fanpage Công ty TNHH Quảng Cáo và Nội Thất Thiên Phát"
                                        src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100095300866249&tabs=timeline&width=500&height=300&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                        class="w-full h-full border-0"
                                        scrolling="no"
                                        frameborder="0"
                                        allowfullscreen="true"
                                        allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"></iframe>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="bg-slate-900 text-slate-300 pt-10 pb-6 border-t-4 border-brand w-full">
        <div class="container-98">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-slate-800 text-xs sm:text-sm">
                <!-- Cột 1: Thông tin công ty -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img src="https://drive.google.com/thumbnail?id=1SwW5nHo4EhcWRitUeChYYd1KwElKuhas&sz=w300"
                             data-drive-id="1SwW5nHo4EhcWRitUeChYYd1KwElKuhas"
                             data-fallback="Thien+Phat"
                             alt="Logo Thiên Phát"
                             onerror="handleImgError(this)"
                             class="h-10 w-auto bg-white rounded-md p-1 object-contain">
                        <span class="font-extrabold text-white text-xs uppercase leading-snug">CÔNG TY TNHH QUẢNG CÁO VÀ NỘI THẤT THIÊN PHÁT</span>
                    </div>
                    <p class="text-xs text-slate-400 leading-relaxed">
                        Đơn vị thiết kế, gia công và thi công bảng hiệu quảng cáo, mặt dựng Alu, hộp đèn, chữ nổi và trang trí nội thất hàng đầu tại TP Đà Nẵng.
                    </p>
                    <p class="text-xs text-slate-400">MST: 0402145608</p>
                </div>

                <!-- Cột 2: Liên hệ -->
                <div class="space-y-2.5">
                    <h4 class="text-white font-bold uppercase text-xs tracking-wider border-b border-brand inline-block pb-1">Thông tin liên hệ</h4>
                    <ul class="space-y-2 text-xs text-slate-300">
                        <li class="flex items-start gap-2"><i class="fa-solid fa-location-dot text-amber-400 mt-0.5"></i><span>36 Tạ Mỹ Duật, Phường An Hải, TP Đà Nẵng</span></li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-phone text-amber-400"></i><a href="tel:0975009944" class="hover:text-white font-semibold">0975.009.944</a></li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-globe text-amber-400"></i><span>quangcaothienphat.com</span></li>
                        <li class="flex items-center gap-2"><i class="fa-brands fa-facebook text-amber-400"></i><a href="https://www.facebook.com/profile.php?id=100095300866249" target="_blank" rel="noopener" class="hover:text-white">Fanpage Quảng Cáo Thiên Phát</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Danh mục dịch vụ -->
                <div class="space-y-2.5">
                    <h4 class="text-white font-bold uppercase text-xs tracking-wider border-b border-brand inline-block pb-1">Dịch vụ chính</h4>
                    <ul class="space-y-1.5 text-xs text-slate-300">
                        <li><a href="#cat-chu-noi" class="hover:text-amber-400 transition">Bảng hiệu chữ nổi Mica, Inox, Tôn, Alu</a></li>
                        <li><a href="#cat-hop-den" class="hover:text-amber-400 transition">Bảng hiệu hộp đèn Hiflex, Hút nổi, Siêu mỏng</a></li>
                        <li><a href="#cat-led" class="hover:text-amber-400 transition">Bảng hiệu LED ma trận, Neon Sign, Màn hình LED</a></li>
                        <li><a href="#cat-mat-dung" class="hover:text-amber-400 transition">Ốp mặt dựng Alu, Vách ngăn CNC, Tranh 3D</a></li>
                        <li><a href="#cat-nganh-nghe" class="hover:text-amber-400 transition">Bảng hiệu Spa, Cafe, Shop, Công ty</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Liên kết nhanh -->
                <div class="space-y-2.5">
                    <h4 class="text-white font-bold uppercase text-xs tracking-wider border-b border-brand inline-block pb-1">Hỗ trợ khách hàng</h4>
                    <ul class="space-y-1.5 text-xs text-slate-300">
                        <li><a href="#gioi-thieu" class="hover:text-amber-400 transition">Giới thiệu công ty</a></li>
                        <li><a href="#du-an" class="hover:text-amber-400 transition">Dự án đã thi công</a></li>
                        <li><a href="#bang-gia" class="hover:text-amber-400 transition">Bảng giá thi công tham khảo</a></li>
                        <li><a href="#tin-tuc" class="hover:text-amber-400 transition">Tin tức &amp; Tư vấn chọn bảng hiệu</a></li>
                        <li><a href="#form-bao-gia" class="hover:text-amber-400 transition">Đăng ký khảo sát &amp; báo giá miễn phí</a></li>
                    </ul>
                </div>
            </div>

            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] sm:text-xs text-slate-400 text-center sm:text-left">
                <p>&copy; 2026 <strong class="text-white">CÔNG TY TNHH QUẢNG CÁO VÀ NỘI THẤT THIÊN PHÁT</strong> — quangcaothienphat.com</p>
                <p>Thiết kế giao diện tối ưu chuẩn Flatsome UX Builder</p>
            </div>
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT ZALO, FACEBOOK, HOTLINE (PC & MOBILE) ==================== -->
    <div class="fixed right-3 bottom-4 sm:right-5 sm:bottom-6 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0975009944" target="_blank" rel="noopener" aria-label="Chat Zalo 0975.009.944"
           class="group flex items-center gap-2 bg-sky-500 hover:bg-sky-600 text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition">
            <span class="hidden sm:inline text-xs font-bold pl-1">Zalo</span>
            <span class="w-6 h-6 sm:w-5 sm:h-5 flex items-center justify-center font-extrabold text-[11px] bg-white text-sky-600 rounded-full">Z</span>
        </a>

        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/profile.php?id=100095300866249" target="_blank" rel="noopener" aria-label="Fanpage Facebook Thiên Phát"
           class="group flex items-center gap-2 bg-blue-600 hover:bg-blue-700 text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition">
            <span class="hidden sm:inline text-xs font-bold pl-1">Facebook</span>
            <span class="w-6 h-6 sm:w-5 sm:h-5 flex items-center justify-center"><i class="fa-brands fa-facebook-f text-sm"></i></span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0975009944" aria-label="Gọi Hotline 0975.009.944"
           class="btn-hotline-pulse flex items-center gap-2 bg-brand hover:bg-brand-dark text-white rounded-full p-2.5 sm:px-4 sm:py-2.5 shadow-xl transition">
            <span class="hidden sm:inline text-xs font-bold">0975.009.944</span>
            <span class="w-6 h-6 sm:w-5 sm:h-5 flex items-center justify-center"><i class="fa-solid fa-phone-volume text-sm"></i></span>
        </a>
    </div>

    <!-- ==================== NGĂN KÉO GIỎ HÀNG CHUẨN FLATSOME ==================== -->
    <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
    <aside id="cart-drawer"
           class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[360px] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 border-b border-slate-200 bg-slate-50">
            <h3 class="text-sm font-bold uppercase text-slate-800">Giỏ hàng &amp; Dự toán</h3>
            <button id="cart-close-btn" type="button" class="w-8 h-8 flex items-center justify-center rounded-full hover:bg-slate-200 text-slate-700">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>
        <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3 text-xs"></div>
        <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-sm font-bold">
                <span class="text-slate-700">Tạm tính:</span>
                <span id="cart-total-price" class="text-brand text-base">0đ</span>
            </div>
            <button id="cart-checkout-btn" type="button"
                    class="w-full py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white font-bold text-xs uppercase transition">
                Gửi danh sách nhận báo giá
            </button>
        </div>
    </aside>

    <!-- ==================== MODAL XEM NHANH SẢN PHẨM / BÀI VIẾT ==================== -->
    <div id="detail-modal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3 sm:p-4">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button id="modal-close-btn" type="button" aria-label="Đóng"
                    class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-brand hover:text-white flex items-center justify-center text-slate-700 transition">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="modal-body" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- ==================== THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) ==================== -->
    <div id="toast-box"
         class="fixed top-20 right-4 z-50 hidden max-w-xs bg-slate-900 text-white text-xs font-medium px-4 py-3 rounded-lg shadow-xl border-l-4 border-amber-400">
    </div>

    <!-- ==================== JAVASCRIPT DỮ LIỆU & TƯƠNG TÁC ==================== -->
    <script>
        /* Hàm lấy URL ảnh Google Drive tối ưu và xử lý fallback dự phòng */
        function getDriveImg(id) {
            return `https://drive.google.com/thumbnail?id=${id}&sz=w800`;
        }

        function handleImgError(img) {
            const driveId = img.getAttribute('data-drive-id');
            const retry = parseInt(img.getAttribute('data-retry') || '0', 10);
            if (driveId && retry === 0) {
                img.setAttribute('data-retry', '1');
                img.src = `https://lh3.googleusercontent.com/d/${driveId}=w800`;
            } else {
                const label = img.getAttribute('data-fallback') || 'Thien+Phat';
                img.onerror = null;
                img.src = `https://placehold.co/600x450/f8fafc/b91c1c?text=${encodeURIComponent(label)}`;
            }
        }

        /* Định dạng tiền tệ VND chuẩn Flatsome */
        function formatVND(num) {
            return num.toLocaleString('vi-VN') + '₫';
        }

        /* ==================== DANH SÁCH ĐẦY ĐỦ SẢN PHẨM & DỰ ÁN TỪ GOOGLE DRIVE ==================== */
        const PRODUCTS = [
            // 1. Bảng hiệu chữ nổi
            {
                id: 'sp-1',
                category: 'chu-noi',
                subLabel: 'Chữ nổi Mica (có đèn / không đèn)',
                name: 'Chữ nổi mica vàng, viền inox vàng gương',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                oldPrice: 3600000,
                price: 3060000,
                discount: 15,
                unit: '/m²',
                desc: 'Mặt chữ Mica Đài Loan màu vàng xuyên sáng sắc nét, uốn hông viền Inox 304 vàng gương sáng bóng, kết hợp đèn LED hắt sáng mặt sang trọng, chịu nắng mưa ngoài trời cực tốt.'
            },
            {
                id: 'sp-2',
                category: 'chu-noi',
                subLabel: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
                name: 'Chữ nổi inox vàng đồng 304',
                driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                oldPrice: 4200000,
                price: 3570000,
                discount: 15,
                unit: '/m²',
                desc: 'Gia công bằng chất liệu Inox 304 chống gỉ sét tuyệt đối, cắt Laser Fiber chuẩn xác, hàn hông nổi sắc cạnh. Phù hợp mặt tiền công ty, showroom, spa cao cấp.'
            },
            {
                id: 'sp-3',
                category: 'chu-noi',
                subLabel: 'Chữ nổi Tôn sơn tĩnh điện',
                name: 'Chữ Tôn Sơn Tĩnh Điện',
                driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
                oldPrice: 2800000,
                price: 2380000,
                discount: 15,
                unit: '/m²',
                desc: 'Chữ nổi chất liệu Tôn mạ kẽm dày dặn, sơn tĩnh điện bền màu theo màu nhận diện thương hiệu. Lý tưởng cho bộ chữ kích thước lớn lắp đặt trên cao, nhà xưởng, tòa nhà.'
            },
            {
                id: 'sp-4',
                category: 'chu-noi',
                subLabel: 'Chữ nổi Alu',
                name: 'Chữ nổi Alu',
                driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
                oldPrice: 1850000,
                price: 1570000,
                discount: 15,
                unit: '/m²',
                desc: 'Chữ nổi cắt CNC từ tấm Aluminium ngoài trời siêu nhẹ, bền bỉ, không cong vênh, giá thành tiết kiệm mà vẫn đảm bảo thẩm mỹ hiện đại.'
            },

            // 2. Bảng hiệu hộp đèn
            {
                id: 'sp-5',
                category: 'hop-den',
                subLabel: 'Hộp đèn bạt Hiflex / bạt 3M',
                name: 'Hộp đèn in bạt Hiflex',
                driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
                oldPrice: 850000,
                price: 720000,
                discount: 15,
                unit: '/m²',
                desc: 'Khung sắt hộp mạ kẽm chắc chắn, căng bạt Hiflex hoặc bạt 3M xuyên sáng in kỹ thuật số sắc nét, hệ thống đèn LED chiếu sáng đều nổi bật vào ban đêm.'
            },
            {
                id: 'sp-6',
                category: 'hop-den',
                subLabel: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
                name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                oldPrice: 1450000,
                price: 1190000,
                discount: 18,
                unit: '/bộ',
                desc: 'Mặt Mica Đài Loan ép hút nổi 3D 2 mặt in UV trực tiếp, khung nhôm định hình sơn tĩnh điện có sẵn chân treo tường và bộ nguồn LED tiết kiệm điện.'
            },
            {
                id: 'sp-7',
                category: 'hop-den',
                subLabel: 'Hộp đèn siêu mỏng (tranh điện)',
                name: 'Hộp đèn siêu mỏng',
                driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
                oldPrice: 2200000,
                price: 1870000,
                discount: 15,
                unit: '/m²',
                desc: 'Tranh điện nắp hít hoặc nắp bật dày chỉ 1.5 - 2.5cm, tấm dẫn sáng công nghệ khắc Laser cho ánh sáng mịn đều, dễ dàng thay đổi nội dung poster backlit film.'
            },
            {
                id: 'sp-8',
                category: 'hop-den',
                subLabel: 'Hộp đèn LED vẫy',
                name: 'Hộp Đèn LED Vẫy',
                driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                oldPrice: 1950000,
                price: 1650000,
                discount: 15,
                unit: '/bộ',
                desc: 'Biển vẫy LED ruồi siêu sáng 2 mặt, lập trình hiệu ứng nhấp nháy thu hút người đi đường từ xa, chống nước ngoài trời, tuổi thọ bóng LED cao.'
            },

            // 3. Bảng hiệu đèn LED & Điện tử
            {
                id: 'sp-9',
                category: 'led',
                subLabel: 'Bảng hiệu LED ma trận (chạy chữ)',
                name: 'Biển LED ma trận',
                driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                oldPrice: 6500000,
                price: 5850000,
                discount: 10,
                unit: '/m²',
                desc: 'Module LED P10 đơn sắc, 3 màu hoặc Full Color ngoài trời, thay đổi nội dung chạy chữ quảng cáo nhanh chóng qua điện thoại Wifi.'
            },
            {
                id: 'sp-10',
                category: 'led',
                subLabel: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
                name: 'Thi công đèn Neon Sign LED',
                driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                oldPrice: 1650000,
                price: 1390000,
                discount: 16,
                unit: '/bộ',
                desc: 'Dây LED Neon dẻo Silicon 12V an toàn, không tỏa nhiệt, uốn chữ và biểu tượng nghệ thuật gắn nền Mica trong suốt cực kỳ bắt mắt cho quán cafe, bar, studio.'
            },
            {
                id: 'sp-11',
                category: 'led',
                subLabel: 'Màn hình LED quảng cáo',
                name: 'Màn hình LED quảng cáo',
                driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
                oldPrice: 14500000,
                price: 12900000,
                discount: 11,
                unit: '/m²',
                desc: 'Cung cấp và lắp đặt màn hình LED trong nhà và ngoài trời (P2.5, P3, P4, P5) trình chiếu video hình ảnh sắc nét, độ sáng cao, bảo hành tận nơi.'
            },

            // 4. Mặt dựng & Trang trí nội ngoại thất
            {
                id: 'sp-12',
                category: 'mat-dung',
                subLabel: 'Ốp mặt dựng Alu (Aluminium)',
                name: 'Thi công tấm Alu',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                oldPrice: 750000,
                price: 640000,
                discount: 15,
                unit: '/m²',
                desc: 'Thi công ốp mặt dựng Aluminium toàn bộ mặt tiền cửa hàng, showroom, tòa nhà. Khung sắt mạ kẽm gia cố vững chắc, đường ron thẳng đẹp, cách nhiệt chống thấm.'
            },
            {
                id: 'sp-13',
                category: 'mat-dung',
                subLabel: 'Vách ngăn CNC / Cắt khắc Laser',
                name: 'Vách ngăn CNC',
                driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
                oldPrice: 1350000,
                price: 1150000,
                discount: 15,
                unit: '/m²',
                desc: 'Cắt khắc CNC hoa văn tinh xảo trên gỗ MDF chống ẩm, nhựa PVC Pima, Mica tạo vách ngăn phòng khách, spa, văn phòng hiện đại và thông thoáng.'
            },
            {
                id: 'sp-14',
                category: 'mat-dung',
                subLabel: 'Tranh dán tường, decal kính văn phòng',
                name: 'Tranh Dán Tường 3D',
                driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
                oldPrice: 380000,
                price: 310000,
                discount: 18,
                unit: '/m²',
                desc: 'In UV tranh dán tường 3D vải lụa cao cấp không phai màu, kết hợp dán decal mờ cắt logo kính văn phòng giúp không gian làm việc chuyên nghiệp.'
            },

            // 5. Dịch vụ theo ngành nghề
            {
                id: 'sp-15',
                category: 'nganh-nghe',
                subLabel: 'Bảng hiệu Spa / Thẩm mỹ viện',
                name: 'Bảng Quảng Cáo Spa',
                driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                oldPrice: 9500000,
                price: 8200000,
                discount: 14,
                unit: '/trọn gói',
                desc: 'Thiết kế bảng hiệu Spa, Thẩm mỹ viện tinh tế với nền Alu/lam sóng kết hợp chữ nổi Inox vàng gương phát sáng chân tạo đẳng cấp sang trọng.'
            },
            {
                id: 'sp-16',
                category: 'nganh-nghe',
                subLabel: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
                name: 'Bảng hiệu Quán Cafe',
                driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                oldPrice: 7800000,
                price: 6650000,
                discount: 15,
                unit: '/trọn gói',
                desc: 'Thi công bảng hiệu quán Cafe, Trà sữa, Nhà hàng theo phong cách riêng biệt: chữ nổi LED ấm, đèn rọi, hộp đèn vẫy thu hút khách hàng trẻ.'
            },
            {
                id: 'sp-17',
                category: 'nganh-nghe',
                subLabel: 'Bảng hiệu Shop thời trang / Showroom',
                name: 'Bảng hiệu Shop thời trang',
                driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
                oldPrice: 8900000,
                price: 7550000,
                discount: 15,
                unit: '/trọn gói',
                desc: 'Mặt dựng hiện đại, chữ nổi sắc nét giúp Shop thời trang và Showroom nổi bật ngay mặt phố cả ban ngày lẫn buổi tối.'
            },
            {
                id: 'sp-18',
                category: 'nganh-nghe',
                subLabel: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
                name: 'Bảng hiệu Công ty',
                driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                oldPrice: 1200000,
                price: 980000,
                discount: 18,
                unit: '/bộ',
                desc: 'Thi công biển tên Công ty Inox ăn mòn, Mica in UV, bảng hiệu nhà xưởng và hệ thống nhận diện thương hiệu doanh nghiệp chuẩn quy định.'
            },

            // 6. Dự án đã làm
            {
                id: 'da-1',
                category: 'du-an',
                subLabel: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
                name: 'Quán sữa chua cô Tây',
                driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
                oldPrice: 12500000,
                price: 10800000,
                discount: 14,
                unit: '/công trình',
                desc: 'Dự án thi công hoàn thiện bảng hiệu mặt tiền ốp Alu và bộ chữ nổi có đèn cho Quán sữa chua cô Tây do Thiên Phát thực hiện trọn gói.'
            },
            {
                id: 'da-2',
                category: 'du-an',
                subLabel: 'Hộp đèn / LED vẫy',
                name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
                driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
                oldPrice: 9800000,
                price: 8500000,
                discount: 13,
                unit: '/công trình',
                desc: 'Thi công hạng mục hộp đèn quảng cáo và hệ thống biển nhận diện chuẩn màu thương hiệu cho Văn phòng bảo hiểm nhân thọ Hàn Quốc.'
            },
            {
                id: 'da-3',
                category: 'du-an',
                subLabel: 'Backdrop lễ tân / Văn phòng',
                name: 'Backdrop Quầy Lễ Tân',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                oldPrice: 6800000,
                price: 5780000,
                discount: 15,
                unit: '/công trình',
                desc: 'Thiết kế và lắp đặt vách Backdrop quầy lễ tân gắn logo chữ nổi Mica/Inox hắt sáng chân sang trọng, nâng tầm hình ảnh doanh nghiệp.'
            },
            {
                id: 'da-4',
                category: 'du-an',
                subLabel: 'Chữ nổi nghệ thuật / Neon Sign',
                name: 'Chữ nổi nghệ thuật',
                driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
                oldPrice: 4500000,
                price: 3820000,
                discount: 15,
                unit: '/công trình',
                desc: 'Gia công bộ chữ nổi nghệ thuật kết hợp hiệu ứng ánh sáng LED tinh tế, tạo điểm nhấn check-in ấn tượng cho không gian kinh doanh.'
            }
        ];

        /* ==================== DANH SÁCH BÀI VIẾT TIN TỨC TRANG CHỦ ==================== */
        const ARTICLES = [
            {
                id: 'bv-1',
                title: 'Nên chọn chữ nổi Mica viền Inox hay chữ Inox nguyên khối cho bảng hiệu?',
                date: '20/12/2026',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                excerpt: 'So sánh chi tiết độ bền, hiệu ứng phát sáng ban đêm và chi phí giữa chữ nổi Mica viền Inox vàng gương và chữ Inox 304.',
                content: 'Khi làm bảng hiệu mặt tiền tại Đà Nẵng — nơi chịu ảnh hưởng của gió biển và nắng gắt — chất liệu chữ nổi đóng vai trò quyết định đến độ bền. Chữ nổi Mica viền Inox vàng gương có ưu thế phát sáng rực rỡ toàn bộ mặt chữ vào ban đêm, rất phù hợp cho cửa hàng, spa, quán cafe hoạt động buổi tối. Trong khi đó, chữ Inox 304 nguyên khối mang lại vẻ sang trọng, đẳng cấp cho văn phòng công ty và showroom, có thể kết hợp LED hắt sáng chân cực kỳ tinh tế.'
            },
            {
                id: 'bv-2',
                title: 'Kinh nghiệm ốp mặt dựng Alu ngoài trời bền đẹp trên 10 năm tại Đà Nẵng',
                date: '15/12/2026',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                excerpt: 'Những lưu ý quan trọng về độ dày nhôm, khung sắt mạ kẽm và kỹ thuật bơm keo chống thấm khi thi công mặt dựng Aluminium.',
                content: 'Mặt dựng Alu ngoài trời cần sử dụng tấm Aluminium chuyên dụng ngoài trời (PVDF) có lớp nhôm dày từ 0.21mm trở lên để chống bay màu. Bên trong phải là hệ khung sắt hộp mạ kẽm hàn chắc chắn, chống gỉ sét và đi keo silicone kín khít tại các đường ron nhằm tránh nước mưa xâm nhập.'
            },
            {
                id: 'bv-3',
                title: 'Ưu điểm vượt trội của hộp đèn hút nổi Mica 40x60cm cho cửa hàng mặt phố',
                date: '08/12/2026',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                excerpt: 'Tại sao hộp đèn hút nổi Mica hai mặt lại giúp tăng tỷ lệ khách hàng chú ý ngay cả khi đi xe ngang qua cửa hàng?',
                content: 'Khác với bảng hiệu chính nằm song song mặt đường, hộp đèn hút nổi Mica vuông góc với hướng di chuyển của người đi đường, giúp khách hàng nhìn thấy logo thương hiệu từ khoảng cách xa ở cả 2 chiều. Thiết kế bo tròn mềm mại, ánh sáng LED tiết kiệm điện và chi phí đầu tư rất hợp lý.'
            },
            {
                id: 'bv-4',
                title: 'Thiết kế Backdrop quầy lễ tân văn phòng chuyên nghiệp giúp ghi điểm đối tác',
                date: '02/12/2026',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                excerpt: 'Gợi ý phối hợp vách ốp lam sóng, tấm PVC vân đá cùng chữ nổi phát sáng cho khu vực lễ tân doanh nghiệp.',
                content: 'Quầy lễ tân là bộ mặt đầu tiên khi khách hàng và đối tác bước vào công ty. Một vách Backdrop sử dụng nền gỗ, lam sóng hoặc tấm PVC vân đá kết hợp logo chữ nổi Inox/Mica gắn đèn LED hắt sáng chân sẽ tạo ấn tượng chuyên nghiệp, chỉn chu và củng cố niềm tin thương hiệu ngay từ cái nhìn đầu tiên.'
            }
        ];

        /* ==================== RENDER THẺ SẢN PHẨM CHUẨN FLATSOME ==================== */
        function createProductCardHTML(p) {
            return `
                <article class="product-card bg-white rounded-lg border border-slate-200 hover:border-brand/50 hover:shadow-md transition flex flex-col overflow-hidden">
                    <!-- Ảnh sản phẩm + % giảm giá góc trái bên trên chuẩn Flatsome -->
                    <div class="relative aspect-[4/3] w-full overflow-hidden bg-slate-100 cursor-pointer" onclick="openProductModal('${p.id}')">
                        <img src="${getDriveImg(p.driveId)}"
                             data-drive-id="${p.driveId}"
                             data-fallback="${p.name}"
                             alt="${p.name}"
                             loading="lazy"
                             onerror="handleImgError(this)"
                             class="product-card-img w-full h-full object-cover">
                        <span class="absolute top-2 left-2 w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-brand text-white text-[11px] sm:text-xs font-bold flex items-center justify-center shadow">
                            -${p.discount}%
                        </span>
                    </div>

                    <!-- Thông tin sản phẩm: chữ nhỏ chuẩn Flatsome, không tràn viền, không cắt thiếu chữ -->
                    <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between">
                        <div>
                            <p class="text-[10px] sm:text-[11px] text-slate-400 uppercase tracking-tight mb-0.5 break-words">${p.subLabel}</p>
                            <h3 onclick="openProductModal('${p.id}')"
                                class="text-[12px] sm:text-[13px] font-semibold text-slate-800 hover:text-brand leading-snug cursor-pointer break-words">
                                ${p.name}
                            </h3>
                        </div>

                        <div class="mt-2.5 pt-2 border-t border-slate-100">
                            <!-- Giá cũ gạch ngang + Giá giảm chuẩn Flatsome -->
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2">
                                <span class="text-[11px] text-slate-400 line-through">${formatVND(p.oldPrice)}</span>
                                <span class="text-[13px] sm:text-sm font-bold text-brand">${formatVND(p.price)}</span>
                                <span class="text-[10px] text-slate-500">${p.unit}</span>
                            </div>

                            <div class="flex items-center gap-1.5">
                                <button type="button" onclick="addToCart('${p.id}')"
                                        class="flex-1 py-1.5 px-2 rounded-md bg-brand hover:bg-brand-dark text-white text-[11px] font-semibold transition text-center">
                                    <i class="fa-solid fa-cart-plus mr-1"></i>Thêm giỏ
                                </button>
                                <button type="button" onclick="openProductModal('${p.id}')"
                                        class="py-1.5 px-2 rounded-md border border-slate-200 hover:border-brand hover:text-brand text-slate-600 text-[11px] font-semibold transition"
                                        aria-label="Xem chi tiết">
                                    <i class="fa-regular fa-eye"></i>
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `;
        }

        function renderAllSections() {
            const map = {
                'chu-noi': 'grid-chu-noi',
                'hop-den': 'grid-hop-den',
                'led': 'grid-led',
                'mat-dung': 'grid-mat-dung',
                'nganh-nghe': 'grid-nganh-nghe',
                'du-an': 'grid-du-an'
            };

            Object.keys(map).forEach(cat => {
                const el = document.getElementById(map[cat]);
                if (!el) return;
                const items = PRODUCTS.filter(p => p.category === cat);
                el.innerHTML = items.map(createProductCardHTML).join('');
            });

            // Render tin tức trang chủ
            const newsGrid = document.getElementById('grid-tin-tuc');
            if (newsGrid) {
                newsGrid.innerHTML = ARTICLES.map(a => `
                    <article onclick="openArticleModal('${a.id}')"
                             class="bg-white rounded-lg border border-slate-200 hover:border-brand/50 hover:shadow-md transition overflow-hidden flex flex-col cursor-pointer">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                            <img src="${getDriveImg(a.driveId)}"
                                 data-drive-id="${a.driveId}"
                                 data-fallback="Tin+Tuc"
                                 alt="${a.title}"
                                 loading="lazy"
                                 onerror="handleImgError(this)"
                                 class="w-full h-full object-cover hover:scale-105 transition duration-300">
                        </div>
                        <div class="p-3.5 flex-1 flex flex-col justify-between">
                            <div>
                                <span class="text-[11px] text-slate-400 font-medium"><i class="fa-regular fa-calendar mr-1"></i>${a.date}</span>
                                <h3 class="text-xs sm:text-sm font-bold text-slate-800 hover:text-brand leading-snug mt-1 mb-1.5">${a.title}</h3>
                                <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed">${a.excerpt}</p>
                            </div>
                            <span class="mt-3 text-[11px] font-bold text-brand inline-flex items-center gap-1">Đọc tiếp <i class="fa-solid fa-arrow-right text-[10px]"></i></span>
                        </div>
                    </article>
                `).join('');
            }
        }

        /* ==================== BANNER TỰ TRƯỢT 3 GIÂY ==================== */
        let currentSlide = 0;
        const totalSlides = 2;
        let sliderInterval = null;

        function updateBannerSlide(index) {
            currentSlide = (index + totalSlides) % totalSlides;
            const track = document.getElementById('hero-slides-track');
            if (track) {
                track.style.transform = `translateX(-${currentSlide * 100}%)`;
            }
            document.querySelectorAll('.banner-dot').forEach((dot, i) => {
                if (i === currentSlide) {
                    dot.classList.remove('w-2', 'sm:w-2.5', 'bg-white/50');
                    dot.classList.add('w-5', 'sm:w-7', 'bg-amber-400');
                } else {
                    dot.classList.remove('w-5', 'sm:w-7', 'bg-amber-400');
                    dot.classList.add('w-2', 'sm:w-2.5', 'bg-white/50');
                }
            });
        }

        function startBannerAutoSlide() {
            stopBannerAutoSlide();
            sliderInterval = setInterval(() => {
                updateBannerSlide(currentSlide + 1);
            }, 3000); // Tự trượt đúng 3 giây
        }

        function stopBannerAutoSlide() {
            if (sliderInterval) clearInterval(sliderInterval);
        }

        /* ==================== GIỎ HÀNG FLATSOME ==================== */
        let cart = [];

        function addToCart(productId) {
            const product = PRODUCTS.find(p => p.id === productId);
            if (!product) return;
            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${product.name}" vào giỏ hàng!`);
        }

        function updateCartQty(productId, delta) {
            const item = cart.find(i => i.id === productId);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter(i => i.id !== productId);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const countEl = document.getElementById('cart-badge-count');
            const container = document.getElementById('cart-items-container');
            const totalEl = document.getElementById('cart-total-price');

            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalPrice = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

            if (countEl) countEl.textContent = totalQty;
            if (totalEl) totalEl.textContent = formatVND(totalPrice);

            if (!container) return;
            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-10 text-slate-400 space-y-2">
                        <i class="fa-solid fa-bag-shopping text-3xl text-slate-300"></i>
                        <p>Chưa có sản phẩm nào trong giỏ hàng.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex gap-2.5 p-2.5 rounded-lg border border-slate-200 bg-white">
                    <img src="${getDriveImg(item.driveId)}"
                         data-drive-id="${item.driveId}"
                         data-fallback="${item.name}"
                         onerror="handleImgError(this)"
                         class="w-16 h-14 rounded object-cover shrink-0">
                    <div class="flex-1 min-w-0">
                        <p class="font-semibold text-slate-800 leading-snug break-words">${item.name}</p>
                        <p class="text-brand font-bold mt-0.5">${formatVND(item.price)} <span class="text-[10px] text-slate-400 font-normal">${item.unit}</span></p>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 flex items-center justify-center hover:bg-slate-100">-</button>
                            <span class="font-semibold">${item.qty}</span>
                            <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 flex items-center justify-center hover:bg-slate-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openCartDrawer() {
            document.getElementById('cart-overlay').classList.remove('hidden');
            document.getElementById('cart-drawer').classList.remove('translate-x-full');
        }

        function closeCartDrawer() {
            document.getElementById('cart-overlay').classList.add('hidden');
            document.getElementById('cart-drawer').classList.add('translate-x-full');
        }

        /* ==================== MODAL XEM CHI TIẾT SẢN PHẨM & TIN TỨC ==================== */
        function openProductModal(productId) {
            const p = PRODUCTS.find(x => x.id === productId);
            if (!p) return;
            const modalBody = document.getElementById('modal-body');
            modalBody.innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
                    <div class="relative rounded-lg overflow-hidden border border-slate-200 bg-slate-100 aspect-[4/3]">
                        <img src="${getDriveImg(p.driveId)}"
                             data-drive-id="${p.driveId}"
                             data-fallback="${p.name}"
                             onerror="handleImgError(this)"
                             class="w-full h-full object-cover">
                        <span class="absolute top-2.5 left-2.5 w-10 h-10 rounded-full bg-brand text-white text-xs font-bold flex items-center justify-center shadow">-${p.discount}%</span>
                    </div>
                    <div class="space-y-3">
                        <p class="text-[11px] font-semibold uppercase text-slate-400">${p.subLabel}</p>
                        <h3 class="text-base sm:text-lg font-extrabold text-slate-900 leading-snug">${p.name}</h3>
                        <div class="flex items-baseline gap-2">
                            <span class="text-xs text-slate-400 line-through">${formatVND(p.oldPrice)}</span>
                            <span class="text-lg font-extrabold text-brand">${formatVND(p.price)}</span>
                            <span class="text-xs text-slate-500">${p.unit}</span>
                        </div>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${p.desc}</p>
                        <div class="pt-2 flex flex-wrap gap-2">
                            <button type="button" onclick="addToCart('${p.id}'); closeDetailModal();"
                                    class="flex-1 py-2.5 px-4 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs font-bold transition">
                                <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ hàng
                            </button>
                            <a href="tel:0975009944"
                               class="py-2.5 px-4 rounded-lg bg-amber-400 hover:bg-amber-500 text-slate-950 text-xs font-bold transition">
                                <i class="fa-solid fa-phone mr-1"></i>0975.009.944
                            </a>
                        </div>
                    </div>
                </div>
            `;
            const modal = document.getElementById('detail-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function openArticleModal(articleId) {
            const a = ARTICLES.find(x => x.id === articleId);
            if (!a) return;
            const modalBody = document.getElementById('modal-body');
            modalBody.innerHTML = `
                <div class="space-y-3">
                    <span class="text-xs text-slate-400"><i class="fa-regular fa-calendar mr-1"></i>${a.date}</span>
                    <h3 class="text-base sm:text-xl font-extrabold text-slate-900 leading-snug">${a.title}</h3>
                    <div class="rounded-lg overflow-hidden aspect-[16/9] bg-slate-100">
                        <img src="${getDriveImg(a.driveId)}"
                             data-drive-id="${a.driveId}"
                             data-fallback="Tin+Tuc"
                             onerror="handleImgError(this)"
                             class="w-full h-full object-cover">
                    </div>
                    <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${a.content}</p>
                    <div class="pt-3 border-t border-slate-200 flex items-center justify-between flex-wrap gap-2">
                        <span class="text-xs font-semibold text-slate-600">Cần tư vấn chi tiết? Liên hệ Thiên Phát: 0975.009.944</span>
                        <a href="#form-bao-gia" onclick="closeDetailModal()"
                           class="px-4 py-2 rounded-lg bg-brand text-white text-xs font-bold hover:bg-brand-dark transition">Nhận báo giá ngay</a>
                    </div>
                </div>
            `;
            const modal = document.getElementById('detail-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeDetailModal() {
            const modal = document.getElementById('detail-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /* ==================== THÔNG BÁO TOAST ==================== */
        let toastTimer = null;
        function showToast(message) {
            const box = document.getElementById('toast-box');
            if (!box) return;
            box.textContent = message;
            box.classList.remove('hidden');
            if (toastTimer) clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                box.classList.add('hidden');
            }, 2800);
        }

        /* ==================== MENU ĐIỆN THOẠI ==================== */
        function toggleMobileSub(id) {
            const el = document.getElementById(id);
            if (el) el.classList.toggle('hidden');
        }

        function openMobileMenu() {
            document.getElementById('mobile-drawer-overlay').classList.remove('hidden');
            document.getElementById('mobile-drawer').classList.remove('-translate-x-full');
        }

        function closeMobileMenu() {
            document.getElementById('mobile-drawer-overlay').classList.add('hidden');
            document.getElementById('mobile-drawer').classList.add('-translate-x-full');
        }

        /* ==================== TÌM KIẾM SẢN PHẨM ==================== */
        function runProductSearch(keyword) {
            const kw = keyword.trim().toLowerCase();
            const section = document.getElementById('search-results-section');
            const grid = document.getElementById('search-results-grid');
            const title = document.getElementById('search-results-title');

            if (!kw) {
                section.classList.add('hidden');
                return;
            }

            const matched = PRODUCTS.filter(p =>
                p.name.toLowerCase().includes(kw) ||
                p.subLabel.toLowerCase().includes(kw) ||
                p.desc.toLowerCase().includes(kw)
            );

            title.textContent = `Kết quả tìm kiếm cho "${keyword}" (${matched.length} sản phẩm)`;
            if (matched.length === 0) {
                grid.innerHTML = `<p class="col-span-full text-xs sm:text-sm text-slate-500 py-4">Không tìm thấy sản phẩm phù hợp. Vui lòng thử từ khóa khác (VD: mica, inox, hộp đèn, alu, led...).</p>`;
            } else {
                grid.innerHTML = matched.map(createProductCardHTML).join('');
            }
            section.classList.remove('hidden');
            section.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }

        /* ==================== KHỞI TẠO SỰ KIỆN KHI TẢI TRANG ==================== */
        window.addEventListener('DOMContentLoaded', () => {
            renderAllSections();
            updateCartUI();
            startBannerAutoSlide();

            // Nút điều hướng banner
            document.getElementById('banner-prev').addEventListener('click', () => {
                updateBannerSlide(currentSlide - 1);
                startBannerAutoSlide();
            });
            document.getElementById('banner-next').addEventListener('click', () => {
                updateBannerSlide(currentSlide + 1);
                startBannerAutoSlide();
            });
            document.querySelectorAll('.banner-dot').forEach(dot => {
                dot.addEventListener('click', () => {
                    updateBannerSlide(parseInt(dot.getAttribute('data-slide'), 10));
                    startBannerAutoSlide();
                });
            });

            // Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner
            const heroSlider = document.getElementById('hero-slider');
            let touchStartX = 0;
            heroSlider.addEventListener('touchstart', (e) => {
                touchStartX = e.changedTouches[0].screenX;
                stopBannerAutoSlide();
            }, { passive: true });
            heroSlider.addEventListener('touchend', (e) => {
                const diff = touchStartX - e.changedTouches[0].screenX;
                if (Math.abs(diff) > 40) {
                    updateBannerSlide(diff > 0 ? currentSlide + 1 : currentSlide - 1);
                }
                startBannerAutoSlide();
            }, { passive: true });

            // Mobile menu events
            document.getElementById('mobile-menu-btn').addEventListener('click', openMobileMenu);
            document.getElementById('mobile-drawer-close').addEventListener('click', closeMobileMenu);
            document.getElementById('mobile-drawer-overlay').addEventListener('click', closeMobileMenu);
            document.querySelectorAll('.mobile-nav-link').forEach(link => {
                link.addEventListener('click', closeMobileMenu);
            });

            // Cart events
            document.getElementById('cart-open-btn').addEventListener('click', openCartDrawer);
            document.getElementById('cart-close-btn').addEventListener('click', closeCartDrawer);
            document.getElementById('cart-overlay').addEventListener('click', closeCartDrawer);
            document.getElementById('cart-checkout-btn').addEventListener('click', () => {
                if (cart.length === 0) {
                    showToast('Giỏ hàng đang trống. Vui lòng chọn sản phẩm cần báo giá.');
                    return;
                }
                const summary = cart.map(i => `${i.name} (SL: ${i.qty})`).join(', ');
                document.getElementById('q-note').value = `Yêu cầu báo giá các sản phẩm đã chọn: ${summary}`;
                closeCartDrawer();
                document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
                showToast('Đã điền danh sách sản phẩm vào form báo giá bên dưới!');
            });

            // Modal events
            document.getElementById('modal-close-btn').addEventListener('click', closeDetailModal);
            document.getElementById('detail-modal').addEventListener('click', (e) => {
                if (e.target.id === 'detail-modal') closeDetailModal();
            });

            // Search events
            document.getElementById('search-form').addEventListener('submit', (e) => {
                e.preventDefault();
                runProductSearch(document.getElementById('search-input').value);
            });
            document.getElementById('clear-search-btn').addEventListener('click', () => {
                document.getElementById('search-input').value = '';
                document.getElementById('search-results-section').classList.add('hidden');
            });

            // Form báo giá trang chủ
            document.getElementById('quote-request-form').addEventListener('submit', (e) => {
                e.preventDefault();
                const name = document.getElementById('q-name').value.trim();
                const feedback = document.getElementById('quote-feedback');
                feedback.textContent = `Cảm ơn ${name}! Thiên Phát đã nhận yêu cầu và sẽ gọi lại qua số điện thoại của bạn trong ít phút.`;
                feedback.classList.remove('hidden');
                showToast('Gửi yêu cầu báo giá thành công!');
                e.target.reset();
            });
        });
    </script>
</body>
</html>
