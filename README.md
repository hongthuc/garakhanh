<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Gara Khánh - Sửa Chữa &amp; Bảo Dưỡng Ô Tô Uy Tín Hòa Khánh, Đà Nẵng | garakhanh.com</title>
  <meta name="description" content="Gara Khánh tại Khu công nghiệp Hòa Khánh, Đà Nẵng. Chuyên bảo dưỡng định kỳ, sửa chữa động cơ hộp số, gầm lái phanh, điện lạnh ô tô và cứu hộ 24/7. Hotline: 0766.668.059." />

  <!-- Ảnh Thumbnail Logo Khi Chia Sẻ Link Trang Web (Open Graph / Zalo / Facebook) -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="Gara Khánh - garakhanh.com" />
  <meta property="og:url" content="https://garakhanh.com/" />
  <meta property="og:title" content="Gara Khánh - Sửa Chữa &amp; Bảo Dưỡng Ô Tô Uy Tín Hòa Khánh, Đà Nẵng" />
  <meta property="og:description" content="Bảo dưỡng định kỳ, sửa chữa động cơ - hộp số, gầm - lái - phanh, điện - điện lạnh ô tô &amp; cứu hộ 24/7 tại KCN Hòa Khánh, Đà Nẵng. Hotline: 0766.668.059." />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1oUpxZVPwSXleQbD1va9oyVGweb4VkgOr&amp;sz=w1000" />
  <meta property="og:image:alt" content="Logo Gara Khánh Đà Nẵng" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Gara Khánh - garakhanh.com" />
  <meta name="twitter:description" content="Gara sửa chữa, bảo dưỡng ô tô uy tín tại KCN Hòa Khánh, Đà Nẵng. Hotline: 0766.668.059." />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1oUpxZVPwSXleQbD1va9oyVGweb4VkgOr&amp;sz=w1000" />
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1oUpxZVPwSXleQbD1va9oyVGweb4VkgOr&amp;sz=w256" />

  <!-- Tailwind CSS & Font Inter -->
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <script>
    /* Cấu hình màu sắc chủ đạo hài hòa theo phong cách logo Gara ô tô & Flatsome */
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              primary: '#B91C1C',     /* Đỏ đậm mạnh mẽ theo tông logo gara */
              primaryDark: '#991B1B',
              secondary: '#0F172A',   /* Xanh đen công nghiệp hiện đại */
              accent: '#D97706',      /* Vàng đồng điểm nhấn */
              light: '#F8FAFC',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Thiết lập chuẩn chống tràn viền & chống lệch phải trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      width: 100%;
      max-width: 100%;
      margin: 0;
      padding: 0;
      overflow-x: hidden;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      background-color: #ffffff;
      color: #1e293b;
      scroll-behavior: smooth;
      -webkit-text-size-adjust: 100%;
    }

    /* Chiều ngang chuẩn Flatsome: 98% màn hình trên máy tính, full an toàn trên điện thoại */
    .gk-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }

    @media (min-width: 1024px) {
      .gk-container {
        width: 98%;
        max-width: 98%;
        padding-left: 16px;
        padding-right: 16px;
      }
    }

    /* Tiêu đề Section chuẩn Flatsome UX Builder */
    .flatsome-title {
      position: relative;
      display: inline-block;
      padding-bottom: 10px;
    }
    .flatsome-title::after {
      content: '';
      position: absolute;
      left: 50%;
      bottom: 0;
      transform: translateX(-50%);
      width: 56px;
      height: 3px;
      background-color: #B91C1C;
      border-radius: 999px;
    }
    .flatsome-title-left::after {
      left: 0;
      transform: none;
    }

    /* Khung Banner Tự Trượt: Điện thoại tỷ lệ 300x250px, Máy tính tỷ lệ 1920x1000px */
    .hero-banner-wrapper {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      position: relative;
      overflow: hidden;
      border-radius: 12px;
      background-color: #0F172A;
    }

    /* Tỷ lệ điện thoại đúng 300 x 250 px (6:5) */
    .hero-banner-viewport {
      width: 100%;
      aspect-ratio: 300 / 250;
      min-height: 250px;
      position: relative;
      overflow: hidden;
    }

    /* Tỷ lệ máy tính đúng 1920 x 1000 px */
    @media (min-width: 768px) {
      .hero-banner-viewport {
        aspect-ratio: 1920 / 1000;
        min-height: 380px;
        max-height: 1000px;
      }
    }

    .hero-slides-track {
      display: flex;
      width: 100%;
      height: 100%;
      transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
      will-change: transform;
    }

    .hero-slide-item {
      flex: 0 0 100%;
      width: 100%;
      height: 100%;
      position: relative;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* Menu dropdown mượt trên máy tính */
    .nav-dropdown:hover .nav-dropdown-menu,
    .nav-dropdown:focus-within .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    .nav-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(8px);
      transition: all 0.2s ease;
    }

    /* Hiệu ứng nút liên hệ nổi Zalo, Facebook, Hotline */
    @keyframes softPulse {
      0%, 100% {
        box-shadow: 0 0 0 0 rgba(185, 28, 28, 0.45);
      }
      50% {
        box-shadow: 0 0 0 10px rgba(185, 28, 28, 0);
      }
    }
    .btn-hotline-pulse {
      animation: softPulse 2.2s infinite;
    }

    /* Đảm bảo ảnh và iframe không bao giờ làm giãn ngang giao diện */
    img, iframe, table {
      max-width: 100%;
    }
  </style>
</head>

<body class="bg-white text-slate-800 antialiased overflow-x-hidden">

  <!-- =========================================================
       UX BUILDER SECTION: HEADER (2 HÀNG GỌN GÀNG - KHÔNG NÚT GỌI NGAY)
       Hàng 1: Logo nhỏ gọn + Ô tìm kiếm
       Hàng 2: Thanh danh mục nằm gọn 1 hàng, không xuống dòng tên mục
       ========================================================= -->
  <header class="sticky top-0 z-40 w-full bg-white border-b border-slate-200 shadow-sm">
    <!-- Hàng trên: Logo & Tìm kiếm -->
    <div class="gk-container py-2.5 md:py-3">
      <div class="flex items-center justify-between gap-2 sm:gap-4">
        <!-- Logo Gara Khánh chỉnh gọn nhỏ -->
        <a href="#trang-chu" class="flex items-center gap-2 sm:gap-2.5 shrink-0 min-w-0">
          <img
            src="https://drive.google.com/thumbnail?id=1oUpxZVPwSXleQbD1va9oyVGweb4VkgOr&amp;sz=w400"
            alt="Logo Gara Khánh"
            class="h-10 sm:h-11 md:h-12 w-auto max-w-[110px] sm:max-w-[140px] object-contain rounded-md"
            onerror="handleDriveImgError(this, '1oUpxZVPwSXleQbD1va9oyVGweb4VkgOr', 'GARA KHANH')"
          />
          <div class="leading-tight min-w-0">
            <div class="text-sm sm:text-base md:text-lg font-extrabold text-brand-secondary tracking-tight whitespace-nowrap">GARA KHÁNH</div>
            <div class="text-[10px] sm:text-xs font-medium text-brand-primary whitespace-nowrap">garakhanh.com</div>
          </div>
        </a>

        <!-- Thanh tìm kiếm ở hàng trên -->
        <form id="headerSearchForm" class="flex-1 max-w-md ml-auto flex items-center" onsubmit="handleSearchSubmit(event)">
          <div class="relative w-full flex items-center">
            <input
              id="headerSearchInput"
              type="text"
              placeholder="Tìm dịch vụ sửa chữa, bảo dưỡng..."
              aria-label="Tìm kiếm dịch vụ"
              class="w-full pl-3 pr-10 py-2 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary focus:bg-white transition-colors"
            />
            <button
              type="submit"
              aria-label="Nút tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 p-1.5 bg-brand-primary hover:bg-brand-primaryDark text-white rounded-md transition-colors cursor-pointer"
            >
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M10.5 18a7.5 7.5 0 100-15 7.5 7.5 0 000 15z"></path>
              </svg>
            </button>
          </div>
        </form>

        <!-- Nút mở menu trên điện thoại -->
        <button
          id="mobileMenuBtn"
          type="button"
          onclick="toggleMobileMenu()"
          aria-label="Mở danh mục trang web"
          class="md:hidden shrink-0 p-2 rounded-lg border border-slate-300 text-slate-700 hover:bg-slate-100 transition-colors"
        >
          <svg id="menuIconOpen" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"></path>
          </svg>
          <svg id="menuIconClose" class="w-5 h-5 hidden" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"></path>
          </svg>
        </button>
      </div>
    </div>

    <!-- Hàng dưới (Máy tính): Thanh danh mục chữ nhỏ gọn nằm liền trên 1 hàng, không xuống dòng tên danh mục -->
    <nav class="hidden md:block w-full bg-brand-secondary text-white border-t border-slate-800" aria-label="Danh mục chính máy tính">
      <div class="gk-container">
        <ul class="flex flex-wrap items-center justify-center gap-x-1 lg:gap-x-3 py-0.5">
          <li>
            <a href="#trang-chu" class="block px-3 py-2.5 text-[12px] lg:text-[13px] font-semibold uppercase tracking-normal whitespace-nowrap hover:text-amber-400 transition-colors">
              Trang chủ
            </a>
          </li>
          <li>
            <a href="#gioi-thieu" class="block px-3 py-2.5 text-[12px] lg:text-[13px] font-semibold uppercase tracking-normal whitespace-nowrap hover:text-amber-400 transition-colors">
              Giới thiệu
            </a>
          </li>
          <!-- Dropdown Dịch vụ sửa chữa -->
          <li class="relative nav-dropdown">
            <a href="#dich-vu" class="flex items-center gap-1 px-3 py-2.5 text-[12px] lg:text-[13px] font-semibold uppercase tracking-normal whitespace-nowrap hover:text-amber-400 transition-colors">
              <span>Dịch vụ sửa chữa</span>
              <svg class="w-3.5 h-3.5 shrink-0" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"></path>
              </svg>
            </a>
            <ul class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white text-slate-800 rounded-b-lg shadow-xl border border-slate-200 py-1.5 z-50">
              <li>
                <a href="#dich-vu" onclick="filterServices('bao-duong')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-brand-primary transition-colors">
                  Bảo dưỡng định kỳ
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="filterServices('dong-co')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-brand-primary transition-colors">
                  Sửa chữa Động cơ – Hộp số
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="filterServices('gam-lai')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-brand-primary transition-colors">
                  Sửa chữa Hệ thống Gầm – Lái – Phanh
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="filterServices('dien-lanh')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-brand-primary transition-colors">
                  Điện – Điện lạnh ô tô
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="filterServices('cuu-ho')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-brand-primary transition-colors">
                  Cứu hộ ô tô 24/7
                </a>
              </li>
            </ul>
          </li>
          <li>
            <a href="#bang-gia" class="block px-3 py-2.5 text-[12px] lg:text-[13px] font-semibold uppercase tracking-normal whitespace-nowrap hover:text-amber-400 transition-colors">
              Bảng giá
            </a>
          </li>
          <li>
            <a href="#tin-tuc" class="block px-3 py-2.5 text-[12px] lg:text-[13px] font-semibold uppercase tracking-normal whitespace-nowrap hover:text-amber-400 transition-colors">
              Tin tức
            </a>
          </li>
          <li>
            <a href="#lien-he" class="block px-3 py-2.5 text-[12px] lg:text-[13px] font-semibold uppercase tracking-normal whitespace-nowrap hover:text-amber-400 transition-colors">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Hàng danh mục nhanh trên điện thoại (gọn đẹp, không tràn viền) -->
    <div class="md:hidden w-full bg-brand-secondary text-white border-t border-slate-800">
      <div class="gk-container py-1.5">
        <div class="flex flex-wrap items-center justify-center gap-x-2.5 gap-y-1">
          <a href="#trang-chu" class="text-[11px] font-semibold uppercase whitespace-nowrap py-1 hover:text-amber-400">Trang chủ</a>
          <a href="#gioi-thieu" class="text-[11px] font-semibold uppercase whitespace-nowrap py-1 hover:text-amber-400">Giới thiệu</a>
          <a href="#dich-vu" class="text-[11px] font-semibold uppercase whitespace-nowrap py-1 hover:text-amber-400">Dịch vụ sửa chữa</a>
          <a href="#bang-gia" class="text-[11px] font-semibold uppercase whitespace-nowrap py-1 hover:text-amber-400">Bảng giá</a>
          <a href="#tin-tuc" class="text-[11px] font-semibold uppercase whitespace-nowrap py-1 hover:text-amber-400">Tin tức</a>
          <a href="#lien-he" class="text-[11px] font-semibold uppercase whitespace-nowrap py-1 hover:text-amber-400">Liên hệ</a>
        </div>
      </div>
    </div>

    <!-- Menu xổ xuống đầy đủ trên điện thoại (khi bấm nút 3 gạch) -->
    <div id="mobileMenuDrawer" class="hidden md:hidden w-full bg-white border-t border-slate-200 shadow-lg">
      <div class="gk-container py-3 space-y-1">
        <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-3 py-2 text-sm font-semibold text-slate-800 rounded-lg hover:bg-slate-100">Trang chủ</a>
        <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-3 py-2 text-sm font-semibold text-slate-800 rounded-lg hover:bg-slate-100">Giới thiệu</a>
        <div class="px-3 py-1.5">
          <a href="#dich-vu" onclick="closeMobileMenu()" class="block text-sm font-semibold text-brand-primary mb-1.5">Dịch vụ sửa chữa</a>
          <div class="pl-3 space-y-1.5 border-l-2 border-brand-primary/30">
            <a href="#dich-vu" onclick="filterServices('bao-duong'); closeMobileMenu();" class="block text-xs font-medium text-slate-700 py-1">• Bảo dưỡng định kỳ</a>
            <a href="#dich-vu" onclick="filterServices('dong-co'); closeMobileMenu();" class="block text-xs font-medium text-slate-700 py-1">• Sửa chữa Động cơ – Hộp số</a>
            <a href="#dich-vu" onclick="filterServices('gam-lai'); closeMobileMenu();" class="block text-xs font-medium text-slate-700 py-1">• Sửa chữa Hệ thống Gầm – Lái – Phanh</a>
            <a href="#dich-vu" onclick="filterServices('dien-lanh'); closeMobileMenu();" class="block text-xs font-medium text-slate-700 py-1">• Điện – Điện lạnh ô tô</a>
            <a href="#dich-vu" onclick="filterServices('cuu-ho'); closeMobileMenu();" class="block text-xs font-medium text-slate-700 py-1">• Cứu hộ ô tô 24/7</a>
          </div>
        </div>
        <a href="#bang-gia" onclick="closeMobileMenu()" class="block px-3 py-2 text-sm font-semibold text-slate-800 rounded-lg hover:bg-slate-100">Bảng giá</a>
        <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-3 py-2 text-sm font-semibold text-slate-800 rounded-lg hover:bg-slate-100">Tin tức</a>
        <a href="#lien-he" onclick="closeMobileMenu()" class="block px-3 py-2 text-sm font-semibold text-slate-800 rounded-lg hover:bg-slate-100">Liên hệ</a>
      </div>
    </div>
  </header>

  <main id="trang-chu" class="w-full overflow-x-hidden">

    <!-- =========================================================
         UX BUILDER SECTION: 2 ẢNH BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY)
         - Máy tính: tỷ lệ 1920 x 1000 px
         - Điện thoại: tỷ lệ 300 x 250 px
         - Toàn bộ ảnh và chữ nằm gọn trong vùng an toàn, cách xa viền
         ========================================================= -->
    <section class="w-full bg-slate-100 py-3 md:py-4">
      <div class="gk-container">
        <div class="hero-banner-wrapper shadow-md" onmouseenter="pauseHeroSlider()" onmouseleave="resumeHeroSlider()">
          <div class="hero-banner-viewport">
            <div id="heroSlidesTrack" class="hero-slides-track">

              <!-- BANNER 1 -->
              <div class="hero-slide-item">
                <img
                  src="https://drive.google.com/thumbnail?id=1jExzF72wBtUtRnMLuPbChR_xIO2amiqy&amp;sz=w1600"
                  alt="Gara Khánh Hòa Khánh Đà Nẵng - Bảo dưỡng và sửa chữa ô tô chuyên nghiệp"
                  class="absolute inset-0 w-full h-full object-cover object-center"
                  onerror="handleDriveImgError(this, '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', 'Gara Khanh Da Nang')"
                />
                <!-- Lớp phủ tối cân bằng để chữ nổi bật rõ nét -->
                <div class="absolute inset-0 bg-gradient-to-r from-slate-950/90 via-slate-900/75 to-slate-900/55"></div>

                <!-- Vùng an toàn chứa chữ và logo (cách xa viền ở cả mobile 300x250 và desktop 1920x1000) -->
                <div class="relative z-10 w-full h-full flex items-center justify-center px-7 py-5 sm:px-12 sm:py-8 md:px-20 lg:px-28">
                  <div class="w-full max-w-4xl text-center md:text-left">
                    <div class="inline-flex items-center gap-2 mb-1.5 md:mb-4">
                      <img
                        src="https://drive.google.com/thumbnail?id=1oUpxZVPwSXleQbD1va9oyVGweb4VkgOr&amp;sz=w256"
                        alt="Logo Gara Khánh"
                        class="h-6 sm:h-8 md:h-12 w-auto object-contain bg-white/95 p-1 rounded"
                        onerror="handleDriveImgError(this, '1oUpxZVPwSXleQbD1va9oyVGweb4VkgOr', 'Logo')"
                      />
                      <span class="text-[11px] sm:text-xs md:text-base font-bold uppercase tracking-wider text-amber-400">
                        Gara Khánh • Hòa Khánh, Đà Nẵng
                      </span>
                    </div>

                    <h1 class="text-sm sm:text-xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight mb-1.5 md:mb-4">
                      BẢO DƯỠNG &amp; SỬA CHỮA Ô TÔ CHUẨN CHUYÊN SÂU
                    </h1>

                    <p class="text-[11px] sm:text-xs md:text-lg text-slate-200 leading-relaxed max-w-2xl mx-auto md:mx-0 mb-3 md:mb-6">
                      Máy - Gầm - Điện - Điện lạnh, báo giá minh bạch, phụ tùng chính hãng tại KCN Hòa Khánh, Đà Nẵng.
                    </p>

                    <div class="flex flex-wrap items-center justify-center md:justify-start gap-2 md:gap-3">
                      <a href="#bao-gia-form" class="px-3.5 py-1.5 md:px-6 md:py-3 bg-brand-primary hover:bg-brand-primaryDark text-white text-[11px] md:text-sm font-bold rounded-lg transition-colors">
                        Nhận báo giá ngay
                      </a>
                      <a href="#dich-vu" class="px-3.5 py-1.5 md:px-6 md:py-3 bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] md:text-sm font-semibold rounded-lg transition-colors">
                        Xem dịch vụ
                      </a>
                    </div>
                  </div>
                </div>
              </div>

              <!-- BANNER 2 -->
              <div class="hero-slide-item">
                <img
                  src="https://drive.google.com/thumbnail?id=1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu&amp;sz=w1600"
                  alt="Gara Khánh - Cứu hộ ô tô 24/7 và đại tu động cơ hộp số Đà Nẵng"
                  class="absolute inset-0 w-full h-full object-cover object-center"
                  onerror="handleDriveImgError(this, '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', 'Cuu Ho O To 24/7')"
                />
                <div class="absolute inset-0 bg-gradient-to-r from-slate-950/90 via-slate-900/75 to-red-950/60"></div>

                <!-- Vùng an toàn chứa chữ và logo -->
                <div class="relative z-10 w-full h-full flex items-center justify-center px-7 py-5 sm:px-12 sm:py-8 md:px-20 lg:px-28">
                  <div class="w-full max-w-4xl text-center md:text-left">
                    <div class="inline-flex items-center gap-2 mb-1.5 md:mb-4">
                      <img
                        src="https://drive.google.com/thumbnail?id=1oUpxZVPwSXleQbD1va9oyVGweb4VkgOr&amp;sz=w256"
                        alt="Logo Gara Khánh"
                        class="h-6 sm:h-8 md:h-12 w-auto object-contain bg-white/95 p-1 rounded"
                        onerror="handleDriveImgError(this, '1oUpxZVPwSXleQbD1va9oyVGweb4VkgOr', 'Logo')"
                      />
                      <span class="text-[11px] sm:text-xs md:text-base font-bold uppercase tracking-wider text-amber-400">
                        Hỗ Trợ Nhanh 24/7 • 0766.668.059
                      </span>
                    </div>

                    <h2 class="text-sm sm:text-xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight mb-1.5 md:mb-4">
                      ĐẠI TU ĐỘNG CƠ – CỨU HỘ Ô TÔ 24/7 TẬN NƠI
                    </h2>

                    <p class="text-[11px] sm:text-xs md:text-lg text-slate-200 leading-relaxed max-w-2xl mx-auto md:mx-0 mb-3 md:mb-6">
                      Chẩn đoán lỗi bằng thiết bị hiện đại, kích bình, thay lốp, cẩu kéo khẩn cấp nhanh chóng trên toàn Đà Nẵng.
                    </p>

                    <div class="flex flex-wrap items-center justify-center md:justify-start gap-2 md:gap-3">
                      <a href="tel:0766668059" class="px-3.5 py-1.5 md:px-6 md:py-3 bg-brand-primary hover:bg-brand-primaryDark text-white text-[11px] md:text-sm font-bold rounded-lg transition-colors">
                        Gọi cứu hộ: 0766.668.059
                      </a>
                      <a href="#bang-gia" class="px-3.5 py-1.5 md:px-6 md:py-3 bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] md:text-sm font-semibold rounded-lg transition-colors">
                        Xem bảng giá
                      </a>
                    </div>
                  </div>
                </div>
              </div>

            </div>

            <!-- Nút chuyển trái/phải gọn ở 2 cạnh trên máy tính -->
            <button
              type="button"
              onclick="prevHeroSlide()"
              aria-label="Banner trước"
              class="hidden md:flex absolute left-3 top-1/2 -translate-y-1/2 z-20 w-10 h-10 items-center justify-center rounded-full bg-black/40 hover:bg-brand-primary text-white transition-colors"
            >
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"></path>
              </svg>
            </button>
            <button
              type="button"
              onclick="nextHeroSlide()"
              aria-label="Banner kế tiếp"
              class="hidden md:flex absolute right-3 top-1/2 -translate-y-1/2 z-20 w-10 h-10 items-center justify-center rounded-full bg-black/40 hover:bg-brand-primary text-white transition-colors"
            >
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"></path>
              </svg>
            </button>

            <!-- Chấm chỉ báo Slide -->
            <div class="absolute bottom-2.5 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
              <button type="button" onclick="goToHeroSlide(0)" id="dot-0" aria-label="Chuyển banner 1" class="w-6 h-2 rounded-full bg-brand-primary transition-all"></button>
              <button type="button" onclick="goToHeroSlide(1)" id="dot-1" aria-label="Chuyển banner 2" class="w-2.5 h-2 rounded-full bg-white/60 transition-all"></button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================
         UX BUILDER SECTION: THANH 4 CAM KẾT DỊCH VỤ (PHONG CÁCH OTOBAOKHOA)
         ========================================================= -->
    <section class="w-full bg-white py-5 border-b border-slate-200">
      <div class="gk-container">
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 md:gap-4">
          <div class="flex items-center gap-2.5 p-3 rounded-xl bg-slate-50 border border-slate-200">
            <div class="w-9 h-9 md:w-10 md:h-10 shrink-0 rounded-lg bg-brand-primary/10 text-brand-primary flex items-center justify-center">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path>
              </svg>
            </div>
            <div class="min-w-0">
              <div class="text-xs md:text-sm font-bold text-slate-900">Cứu hộ 24/7</div>
              <div class="text-[11px] md:text-xs text-slate-600">Có mặt nhanh toàn Đà Nẵng</div>
            </div>
          </div>

          <div class="flex items-center gap-2.5 p-3 rounded-xl bg-slate-50 border border-slate-200">
            <div class="w-9 h-9 md:w-10 md:h-10 shrink-0 rounded-lg bg-brand-primary/10 text-brand-primary flex items-center justify-center">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path>
              </svg>
            </div>
            <div class="min-w-0">
              <div class="text-xs md:text-sm font-bold text-slate-900">Phụ tùng chính hãng</div>
              <div class="text-[11px] md:text-xs text-slate-600">Bảo hành rõ ràng, chu đáo</div>
            </div>
          </div>

          <div class="flex items-center gap-2.5 p-3 rounded-xl bg-slate-50 border border-slate-200">
            <div class="w-9 h-9 md:w-10 md:h-10 shrink-0 rounded-lg bg-brand-primary/10 text-brand-primary flex items-center justify-center">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"></path>
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path>
              </svg>
            </div>
            <div class="min-w-0">
              <div class="text-xs md:text-sm font-bold text-slate-900">Kỹ thuật viên giỏi</div>
              <div class="text-[11px] md:text-xs text-slate-600">Chẩn đoán đúng bệnh</div>
            </div>
          </div>

          <div class="flex items-center gap-2.5 p-3 rounded-xl bg-slate-50 border border-slate-200">
            <div class="w-9 h-9 md:w-10 md:h-10 shrink-0 rounded-lg bg-brand-primary/10 text-brand-primary flex items-center justify-center">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
              </svg>
            </div>
            <div class="min-w-0">
              <div class="text-xs md:text-sm font-bold text-slate-900">Báo giá minh bạch</div>
              <div class="text-[11px] md:text-xs text-slate-600">Duyệt giá trước khi làm</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================
         UX BUILDER SECTION: DỊCH VỤ SỬA CHỮA & GÓI BẢO DƯỠNG
         - Chia 2 cột trên điện thoại, 3-5 cột trên máy tính
         - Không nhãn dán trên ảnh, tên sản phẩm/dịch vụ hiển thị đủ không bị cắt
         ========================================================= -->
    <section id="dich-vu" class="w-full py-10 md:py-14 bg-slate-50">
      <div class="gk-container">
        <div class="text-center mb-6 md:mb-8">
          <h2 class="flatsome-title text-xl md:text-2xl lg:text-3xl font-extrabold text-brand-secondary uppercase">
            Dịch Vụ Sửa Chữa Tại Gara Khánh
          </h2>
          <p class="mt-3 text-xs sm:text-sm md:text-base text-slate-600 max-w-2xl mx-auto">
            Giải pháp bảo dưỡng và sửa chữa ô tô toàn diện theo quy trình kỹ thuật chuẩn mực cho mọi dòng xe du lịch, bán tải và xe gia đình.
          </p>
        </div>

        <!-- Bộ lọc danh mục chữ nhỏ gọn -->
        <div class="flex flex-wrap items-center justify-center gap-2 mb-6 md:mb-8" id="serviceFilterBar">
          <button type="button" onclick="filterServices('all')" data-filter="all" class="filter-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-brand-primary text-white transition-colors whitespace-nowrap">
            Tất cả dịch vụ
          </button>
          <button type="button" onclick="filterServices('bao-duong')" data-filter="bao-duong" class="filter-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-white text-slate-700 border border-slate-300 hover:border-brand-primary transition-colors whitespace-nowrap">
            Bảo dưỡng định kỳ
          </button>
          <button type="button" onclick="filterServices('dong-co')" data-filter="dong-co" class="filter-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-white text-slate-700 border border-slate-300 hover:border-brand-primary transition-colors whitespace-nowrap">
            Động cơ – Hộp số
          </button>
          <button type="button" onclick="filterServices('gam-lai')" data-filter="gam-lai" class="filter-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-white text-slate-700 border border-slate-300 hover:border-brand-primary transition-colors whitespace-nowrap">
            Gầm – Lái – Phanh
          </button>
          <button type="button" onclick="filterServices('dien-lanh')" data-filter="dien-lanh" class="filter-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-white text-slate-700 border border-slate-300 hover:border-brand-primary transition-colors whitespace-nowrap">
            Điện – Điện lạnh
          </button>
          <button type="button" onclick="filterServices('cuu-ho')" data-filter="cuu-ho" class="filter-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-white text-slate-700 border border-slate-300 hover:border-brand-primary transition-colors whitespace-nowrap">
            Cứu hộ 24/7
          </button>
        </div>

        <!-- Kết quả tìm kiếm (hiển thị khi người dùng tìm trên thanh Header) -->
        <div id="searchStatusBanner" class="hidden mb-5 px-4 py-2.5 bg-white border border-slate-200 rounded-lg flex items-center justify-between text-xs sm:text-sm">
          <span id="searchStatusText" class="text-slate-700 font-medium"></span>
          <button type="button" onclick="resetSearch()" class="text-brand-primary font-semibold hover:underline ml-3 whitespace-nowrap">Xem tất cả</button>
        </div>

        <!-- Lưới 5 Dịch Vụ Chính + Các Hạng Mục Chuyên Sâu (2 cột trên mobile, 3-5 cột trên desktop) -->
        <div id="servicesGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-3 md:gap-4">
          <!-- Render động bằng JavaScript từ dữ liệu dịch vụ & ảnh Google Drive chính xác -->
        </div>
      </div>
    </section>

    <!-- =========================================================
         UX BUILDER SECTION: GIỚI THIỆU GARA KHÁNH (2 CỘT CHUẨN FLATSOME)
         ========================================================= -->
    <section id="gioi-thieu" class="w-full py-10 md:py-14 bg-white">
      <div class="gk-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-center">
          <!-- Cột ảnh thực tế tại xưởng -->
          <div class="lg:col-span-6">
            <div class="grid grid-cols-2 gap-3">
              <div class="col-span-2 overflow-hidden rounded-xl border border-slate-200">
                <img
                  src="https://drive.google.com/thumbnail?id=19FKSSFk_7mhto7FhTzZSajWCLP2X7oby&amp;sz=w1000"
                  alt="Xưởng sửa chữa ô tô Gara Khánh Hòa Khánh Đà Nẵng"
                  class="w-full h-52 sm:h-64 md:h-72 object-cover"
                  onerror="handleDriveImgError(this, '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', 'Xuong Gara Khanh')"
                />
              </div>
              <div class="overflow-hidden rounded-xl border border-slate-200">
                <img
                  src="https://drive.google.com/thumbnail?id=1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB&amp;sz=w800"
                  alt="Kỹ thuật viên Gara Khánh kiểm tra xe"
                  class="w-full h-32 sm:h-40 object-cover"
                  onerror="handleDriveImgError(this, '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', 'Kiem Tra Xe')"
                />
              </div>
              <div class="overflow-hidden rounded-xl border border-slate-200">
                <img
                  src="https://drive.google.com/thumbnail?id=1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r&amp;sz=w800"
                  alt="Thiết bị sửa chữa hiện đại tại Gara Khánh"
                  class="w-full h-32 sm:h-40 object-cover"
                  onerror="handleDriveImgError(this, '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', 'Thiet Bi Gara')"
                />
              </div>
            </div>
          </div>

          <!-- Cột nội dung giới thiệu -->
          <div class="lg:col-span-6 space-y-4">
            <h2 class="flatsome-title flatsome-title-left text-xl md:text-2xl lg:text-3xl font-extrabold text-brand-secondary uppercase">
              Về Gara Khánh Đà Nẵng
            </h2>

            <p class="text-sm md:text-base text-slate-700 leading-relaxed">
              Tọa lạc tại <strong>Khu công nghiệp Hòa Khánh, Đà Nẵng</strong>, <strong>Gara Khánh (garakhanh.com)</strong> là địa chỉ bảo dưỡng và sửa chữa ô tô tin cậy của đông đảo khách hàng khu vực Liên Chiểu, Hòa Khánh và toàn thành phố Đà Nẵng.
            </p>
            <p class="text-sm md:text-base text-slate-600 leading-relaxed">
              Xưởng được đầu tư đầy đủ cầu nâng thủy lực, máy chẩn đoán đọc lỗi hộp đen chuyên hãng cùng đội ngũ kỹ thuật viên giàu kinh nghiệm, am hiểu sâu các dòng xe Toyota, Hyundai, Kia, Mazda, Ford, Honda, Mitsubishi, VinFast và xe du lịch các loại.
            </p>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-2">
              <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200">
                <div class="text-sm font-bold text-brand-primary mb-1">Kiểm tra kỹ – Không vẽ bệnh</div>
                <p class="text-xs text-slate-600 leading-relaxed">Chụp hình, giải thích rõ nguyên nhân hư hỏng và gửi bảng báo giá chi tiết trước khi thực hiện.</p>
              </div>
              <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200">
                <div class="text-sm font-bold text-brand-primary mb-1">Phụ tùng nguồn gốc rõ ràng</div>
                <p class="text-xs text-slate-600 leading-relaxed">Dầu nhớt, lọc, má phanh, rô-tuyn và linh kiện điện chính hãng kèm chính sách bảo hành minh bạch.</p>
              </div>
            </div>

            <div class="pt-2 flex flex-wrap gap-3">
              <a href="#bao-gia-form" class="px-5 py-2.5 bg-brand-primary hover:bg-brand-primaryDark text-white text-xs sm:text-sm font-bold rounded-lg transition-colors">
                Đặt lịch kiểm tra xe
              </a>
              <a href="#hinh-anh-gara" class="px-5 py-2.5 bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs sm:text-sm font-semibold rounded-lg transition-colors">
                Xem hình ảnh thực tế
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================
         UX BUILDER SECTION: BẢNG GIÁ DỊCH VỤ MINH BẠCH
         ========================================================= -->
    <section id="bang-gia" class="w-full py-10 md:py-14 bg-slate-50 border-t border-slate-200">
      <div class="gk-container">
        <div class="text-center mb-8">
          <h2 class="flatsome-title text-xl md:text-2xl lg:text-3xl font-extrabold text-brand-secondary uppercase">
            Bảng Giá Dịch Vụ Tham Khảo
          </h2>
          <p class="mt-3 text-xs sm:text-sm md:text-base text-slate-600 max-w-2xl mx-auto">
            Chi phí rõ ràng theo từng hạng mục và cấp bảo dưỡng. Liên hệ trực tiếp <strong>0766.668.059</strong> để nhận báo giá chính xác theo dòng xe của bạn.
          </p>
        </div>

        <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse">
              <thead>
                <tr class="bg-brand-secondary text-white text-xs sm:text-sm">
                  <th class="py-3.5 px-3 sm:px-5 font-semibold">Hạng mục dịch vụ</th>
                  <th class="py-3.5 px-3 sm:px-5 font-semibold">Nội dung thực hiện chính</th>
                  <th class="py-3.5 px-3 sm:px-5 font-semibold text-right whitespace-nowrap">Giá tham khảo</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-200 text-xs sm:text-sm text-slate-700">
                <tr class="hover:bg-slate-50">
                  <td class="py-3.5 px-3 sm:px-5 font-bold text-slate-900">Bảo dưỡng cấp 1 (5.000 km)</td>
                  <td class="py-3.5 px-3 sm:px-5">Thay nhớt động cơ, vệ sinh lọc gió động cơ &amp; điều hòa, kiểm tra gầm, phanh, nước làm mát.</td>
                  <td class="py-3.5 px-3 sm:px-5 text-right font-bold text-brand-primary whitespace-nowrap">Từ 650.000đ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3.5 px-3 sm:px-5 font-bold text-slate-900">Bảo dưỡng cấp 2 (10.000 km)</td>
                  <td class="py-3.5 px-3 sm:px-5">Thay nhớt máy, thay lọc nhớt, bảo dưỡng phanh 4 bánh, đảo lốp, kiểm tra hệ thống lái.</td>
                  <td class="py-3.5 px-3 sm:px-5 text-right font-bold text-brand-primary whitespace-nowrap">Từ 1.150.000đ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3.5 px-3 sm:px-5 font-bold text-slate-900">Bảo dưỡng cấp lớn (40.000 km)</td>
                  <td class="py-3.5 px-3 sm:px-5">Thay nhớt máy, lọc nhớt, lọc gió động cơ/điều hòa, lọc nhiên liệu, dầu phanh, nước làm mát, bugi.</td>
                  <td class="py-3.5 px-3 sm:px-5 text-right font-bold text-brand-primary whitespace-nowrap">Từ 2.800.000đ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3.5 px-3 sm:px-5 font-bold text-slate-900">Sửa chữa Động cơ – Hộp số</td>
                  <td class="py-3.5 px-3 sm:px-5">Xử lý chảy nhớt, máy yếu, hao xăng, bảo dưỡng/đại tu động cơ &amp; hộp số tự động/số sàn.</td>
                  <td class="py-3.5 px-3 sm:px-5 text-right font-bold text-brand-primary whitespace-nowrap">Kiểm tra báo giá</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3.5 px-3 sm:px-5 font-bold text-slate-900">Hệ thống Gầm – Lái – Phanh</td>
                  <td class="py-3.5 px-3 sm:px-5">Cân chỉnh thước lái, thay phuộc giảm xóc, thay rô-tuyn, láng đĩa &amp; thay má phanh.</td>
                  <td class="py-3.5 px-3 sm:px-5 text-right font-bold text-brand-primary whitespace-nowrap">Từ 350.000đ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3.5 px-3 sm:px-5 font-bold text-slate-900">Điện – Điện lạnh ô tô</td>
                  <td class="py-3.5 px-3 sm:px-5">Bơm gas điều hòa R134a, vệ sinh dàn lạnh nội soi, đọc xóa lỗi máy chẩn đoán, sửa đề/máy phát.</td>
                  <td class="py-3.5 px-3 sm:px-5 text-right font-bold text-brand-primary whitespace-nowrap">Từ 450.000đ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3.5 px-3 sm:px-5 font-bold text-slate-900">Cứu hộ ô tô 24/7 Đà Nẵng</td>
                  <td class="py-3.5 px-3 sm:px-5">Kích bình ắc quy tận nơi, thay lốp dự phòng, cẩu kéo xe gặp sự cố về xưởng.</td>
                  <td class="py-3.5 px-3 sm:px-5 text-right font-bold text-brand-primary whitespace-nowrap">Từ 250.000đ</td>
                </tr>
              </tbody>
            </table>
          </div>
          <div class="px-4 py-3 bg-slate-50 border-t border-slate-200 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-600">
            <span>* Giá thực tế có thể thay đổi tùy phân khúc xe (4 chỗ, 7 chỗ, bán tải) và loại dầu nhớt/phụ tùng khách chọn.</span>
            <a href="#bao-gia-form" class="font-bold text-brand-primary hover:underline whitespace-nowrap">Yêu cầu báo giá chi tiết &rarr;</a>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================
         UX BUILDER SECTION: HÌNH ẢNH THỰC TẾ TẠI GARA KHÁNH (9 ẢNH)
         - Chia 2 cột trên điện thoại, 3 cột trên máy tính
         ========================================================= -->
    <section id="hinh-anh-gara" class="w-full py-10 md:py-14 bg-white">
      <div class="gk-container">
        <div class="text-center mb-8">
          <h2 class="flatsome-title text-xl md:text-2xl lg:text-3xl font-extrabold text-brand-secondary uppercase">
            Hình Ảnh Thực Tế Tại Gara Khánh
          </h2>
          <p class="mt-3 text-xs sm:text-sm md:text-base text-slate-600 max-w-2xl mx-auto">
            Không gian xưởng sửa chữa rộng rãi và quy trình tiếp nhận, chăm sóc xe thực tế mỗi ngày tại Khu công nghiệp Hòa Khánh, Đà Nẵng.
          </p>
        </div>

        <div id="galleryGrid" class="grid grid-cols-2 md:grid-cols-3 gap-3 md:gap-4">
          <!-- Render đủ 9 ảnh thực tế từ link Google Drive của khách -->
        </div>
      </div>
    </section>

    <!-- =========================================================
         UX BUILDER SECTION: DẢI LOGO DÒNG XE HỖ TRỢ TỰ TRƯỢT 3 GIÂY
         ========================================================= -->
    <section class="w-full py-6 bg-slate-100 border-y border-slate-200">
      <div class="gk-container">
        <div class="text-center mb-4">
          <h3 class="text-xs sm:text-sm font-bold uppercase tracking-wider text-slate-600">
            Tiếp nhận bảo dưỡng &amp; sửa chữa đa dạng các dòng xe
          </h3>
        </div>
        <div class="overflow-hidden w-full">
          <div id="brandLogoTrack" class="flex transition-transform duration-500 ease-in-out">
            <!-- Slide nhóm 1 -->
            <div class="w-full shrink-0 grid grid-cols-3 md:grid-cols-6 gap-2.5 md:gap-3">
              <div class="bg-white border border-slate-200 rounded-lg py-3 px-2 text-center font-extrabold text-xs sm:text-sm text-slate-700">TOYOTA</div>
              <div class="bg-white border border-slate-200 rounded-lg py-3 px-2 text-center font-extrabold text-xs sm:text-sm text-slate-700">HYUNDAI</div>
              <div class="bg-white border border-slate-200 rounded-lg py-3 px-2 text-center font-extrabold text-xs sm:text-sm text-slate-700">MAZDA</div>
              <div class="bg-white border border-slate-200 rounded-lg py-3 px-2 text-center font-extrabold text-xs sm:text-sm text-slate-700">FORD</div>
              <div class="bg-white border border-slate-200 rounded-lg py-3 px-2 text-center font-extrabold text-xs sm:text-sm text-slate-700">HONDA</div>
              <div class="bg-white border border-slate-200 rounded-lg py-3 px-2 text-center font-extrabold text-xs sm:text-sm text-slate-700">KIA</div>
            </div>
            <!-- Slide nhóm 2 -->
            <div class="w-full shrink-0 grid grid-cols-3 md:grid-cols-6 gap-2.5 md:gap-3">
              <div class="bg-white border border-slate-200 rounded-lg py-3 px-2 text-center font-extrabold text-xs sm:text-sm text-slate-700">MITSUBISHI</div>
              <div class="bg-white border border-slate-200 rounded-lg py-3 px-2 text-center font-extrabold text-xs sm:text-sm text-slate-700">VINFAST</div>
              <div class="bg-white border border-slate-200 rounded-lg py-3 px-2 text-center font-extrabold text-xs sm:text-sm text-slate-700">NISSAN</div>
              <div class="bg-white border border-slate-200 rounded-lg py-3 px-2 text-center font-extrabold text-xs sm:text-sm text-slate-700">SUZUKI</div>
              <div class="bg-white border border-slate-200 rounded-lg py-3 px-2 text-center font-extrabold text-xs sm:text-sm text-slate-700">MERCEDES</div>
              <div class="bg-white border border-slate-200 rounded-lg py-3 px-2 text-center font-extrabold text-xs sm:text-sm text-slate-700">BMW</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================
         UX BUILDER SECTION: DANH MỤC BÀI VIẾT / TIN TỨC TRANG CHỦ (3 ẢNH)
         ========================================================= -->
    <section id="tin-tuc" class="w-full py-10 md:py-14 bg-white">
      <div class="gk-container">
        <div class="text-center mb-8">
          <h2 class="flatsome-title text-xl md:text-2xl lg:text-3xl font-extrabold text-brand-secondary uppercase">
            Tin Tức &amp; Cẩm Nang Chăm Sóc Xe
          </h2>
          <p class="mt-3 text-xs sm:text-sm md:text-base text-slate-600 max-w-2xl mx-auto">
            Kiến thức thực tế giúp chủ xe nhận biết sớm dấu hiệu hư hỏng và tiết kiệm chi phí bảo dưỡng định kỳ.
          </p>
        </div>

        <div id="newsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 md:gap-6">
          <!-- Render 3 bài viết kèm đúng 3 ảnh Tin tức Google Drive -->
        </div>
      </div>
    </section>

    <!-- =========================================================
         UX BUILDER SECTION: FORM YÊU CẦU TƯ VẤN & BÁO GIÁ TRANG CHỦ
         ========================================================= -->
    <section id="bao-gia-form" class="w-full py-10 md:py-14 bg-brand-secondary text-white">
      <div class="gk-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-center">
          <div class="lg:col-span-5 space-y-4">
            <h2 class="flatsome-title flatsome-title-left text-xl md:text-2xl lg:text-3xl font-extrabold uppercase text-white">
              Gửi Yêu Cầu &amp; Nhận Báo Giá
            </h2>
            <p class="text-sm md:text-base text-slate-300 leading-relaxed">
              Để lại thông tin dòng xe và tình trạng gặp phải, kỹ thuật viên <strong>Gara Khánh</strong> sẽ gọi lại tư vấn phương án sửa chữa tiết kiệm và gửi báo giá chi tiết trong vòng 15 phút.
            </p>
            <div class="space-y-2.5 pt-2 text-sm text-slate-200">
              <div class="flex items-start gap-2.5">
                <span class="text-amber-400 font-bold">Địa chỉ:</span>
                <span>Khu công nghiệp Hòa Khánh, Đà Nẵng</span>
              </div>
              <div class="flex items-start gap-2.5">
                <span class="text-amber-400 font-bold">Hotline / Zalo:</span>
                <a href="tel:0766668059" class="font-bold text-white hover:text-amber-400">0766.668.059</a>
              </div>
              <div class="flex items-start gap-2.5">
                <span class="text-amber-400 font-bold">Website:</span>
                <span>garakhanh.com</span>
              </div>
              <div class="flex items-start gap-2.5">
                <span class="text-amber-400 font-bold">Giờ làm việc:</span>
                <span>07:30 – 18:00 (Thứ 2 – Chủ nhật) • Cứu hộ 24/7</span>
              </div>
            </div>
          </div>

          <div class="lg:col-span-7">
            <form id="quoteForm" onsubmit="handleQuoteSubmit(event)" class="bg-white text-slate-800 p-5 sm:p-6 md:p-7 rounded-xl shadow-lg space-y-4">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="customerName" class="block text-xs font-bold text-slate-700 mb-1.5">Họ và tên *</label>
                  <input id="customerName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
                </div>
                <div>
                  <label for="customerPhone" class="block text-xs font-bold text-slate-700 mb-1.5">Số điện thoại / Zalo *</label>
                  <input id="customerPhone" type="tel" required placeholder="Ví dụ: 0766.668.059" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="carModel" class="block text-xs font-bold text-slate-700 mb-1.5">Dòng xe / Đời xe</label>
                  <input id="carModel" type="text" placeholder="Ví dụ: Toyota Vios 2021, Ford Ranger..." class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
                </div>
                <div>
                  <label for="serviceSelect" class="block text-xs font-bold text-slate-700 mb-1.5">Dịch vụ cần tư vấn</label>
                  <select id="serviceSelect" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                    <option value="Bảo dưỡng định kỳ">Bảo dưỡng định kỳ (5.000km - 40.000km)</option>
                    <option value="Sửa chữa Động cơ – Hộp số">Sửa chữa Động cơ – Hộp số</option>
                    <option value="Sửa chữa Hệ thống Gầm – Lái – Phanh">Sửa chữa Hệ thống Gầm – Lái – Phanh</option>
                    <option value="Điện – Điện lạnh ô tô">Điện – Điện lạnh ô tô</option>
                    <option value="Cứu hộ ô tô 24/7">Cứu hộ ô tô 24/7</option>
                  </select>
                </div>
              </div>

              <div>
                <label for="customerNote" class="block text-xs font-bold text-slate-700 mb-1.5">Mô tả tình trạng xe hoặc yêu cầu</label>
                <textarea id="customerNote" rows="3" placeholder="Ví dụ: Xe đến mốc bảo dưỡng 10.000km, điều hòa mát yếu, phanh kêu..." class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
              </div>

              <button type="submit" class="w-full py-3 px-6 bg-brand-primary hover:bg-brand-primaryDark text-white font-bold text-sm rounded-lg transition-colors cursor-pointer">
                Gửi Yêu Cầu Báo Giá Ngay
              </button>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================
         UX BUILDER SECTION: LIÊN HỆ - GOOGLE MAP & FANPAGE NGOÀI TRANG CHỦ
         ========================================================= -->
    <section id="lien-he" class="w-full py-10 md:py-14 bg-slate-50">
      <div class="gk-container">
        <div class="text-center mb-8">
          <h2 class="flatsome-title text-xl md:text-2xl lg:text-3xl font-extrabold text-brand-secondary uppercase">
            Bản Đồ Chỉ Đường &amp; Fanpage Gara Khánh
          </h2>
          <p class="mt-3 text-xs sm:text-sm md:text-base text-slate-600 max-w-2xl mx-auto">
            Ghé trực tiếp xưởng tại Khu công nghiệp Hòa Khánh, Đà Nẵng hoặc theo dõi Fanpage để cập nhật ưu đãi bảo dưỡng mới nhất.
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
          <!-- Cột Google Map ra ngoài trang chủ -->
          <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
            <div class="p-4 border-b border-slate-200 flex flex-wrap items-center justify-between gap-2">
              <div>
                <h3 class="text-sm sm:text-base font-bold text-slate-900">Bản Đồ Google Map – Gara Khánh</h3>
                <p class="text-xs text-slate-600">Khu công nghiệp Hòa Khánh, Quận Liên Chiểu, TP. Đà Nẵng</p>
              </div>
              <a
                href="https://www.google.com/maps/search/?api=1&amp;query=Khu+c%C3%B4ng+nghi%E1%BB%87p+H%C3%B2a+Kh%C3%A1nh,+%C4%90%C3%A0+N%E1%BA%B5ng"
                target="_blank"
                rel="noopener noreferrer"
                class="px-3.5 py-2 bg-brand-primary hover:bg-brand-primaryDark text-white text-xs font-semibold rounded-lg transition-colors whitespace-nowrap"
              >
                Mở chỉ đường
              </a>
            </div>
            <div class="w-full flex-1 min-h-[300px] sm:min-h-[360px]">
              <iframe
                title="Bản đồ Gara Khánh Khu công nghiệp Hòa Khánh Đà Nẵng"
                src="https://maps.google.com/maps?q=Khu+c%C3%B4ng+nghi%E1%BB%87p+H%C3%B2a+Kh%C3%A1nh,+%C4%90%C3%A0+N%E1%BA%B5ng&amp;t=&amp;z=15&amp;ie=UTF8&amp;iwloc=&amp;output=embed"
                class="w-full h-full min-h-[300px] sm:min-h-[360px] border-0 block"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                allowfullscreen
              ></iframe>
            </div>
          </div>

          <!-- Cột Fanpage Facebook đưa ra ngoài trang chủ -->
          <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
            <div class="p-4 border-b border-slate-200 flex items-center justify-between gap-2">
              <div class="flex items-center gap-2">
                <span class="w-7 h-7 rounded-lg bg-[#1877F2] text-white flex items-center justify-center shrink-0">
                  <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24">
                    <path d="M22 12.06C22 6.5 17.52 2 12 2S2 6.5 2 12.06c0 5.02 3.66 9.18 8.44 9.94v-7.03H7.9v-2.91h2.54V9.84c0-2.52 1.49-3.91 3.78-3.91 1.09 0 2.24.2 2.24.2v2.47h-1.26c-1.24 0-1.63.78-1.63 1.57v1.89h2.78l-.44 2.91h-2.34V22c4.78-.76 8.43-4.92 8.43-9.94z"></path>
                  </svg>
                </span>
                <h3 class="text-sm sm:text-base font-bold text-slate-900">Fanpage Gara Khánh</h3>
              </div>
              <a
                href="https://www.facebook.com/"
                target="_blank"
                rel="noopener noreferrer"
                class="text-xs font-semibold text-[#1877F2] hover:underline whitespace-nowrap"
              >
                Truy cập trang
              </a>
            </div>

            <!-- Giao diện nhúng Fanpage chuẩn UX Builder (hiển thị đẹp 100% không bị lỗi trống khung) -->
            <div class="p-4 flex-1 flex flex-col justify-between gap-4">
              <div class="rounded-xl overflow-hidden border border-slate-200 bg-slate-50">
                <!-- Ảnh bìa Fanpage -->
                <div class="relative h-32 sm:h-36 w-full overflow-hidden bg-slate-900">
                  <img
                    src="https://drive.google.com/thumbnail?id=1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z&amp;sz=w800"
                    alt="Ảnh bìa Fanpage Gara Khánh"
                    class="w-full h-full object-cover opacity-85"
                    onerror="handleDriveImgError(this, '1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', 'Fanpage Gara Khanh')"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-slate-950/80 via-slate-900/30 to-transparent"></div>
                  <div class="absolute bottom-3 left-3 right-3 flex items-end gap-3">
                    <img
                      src="https://drive.google.com/thumbnail?id=1oUpxZVPwSXleQbD1va9oyVGweb4VkgOr&amp;sz=w256"
                      alt="Avatar Fanpage Gara Khánh"
                      class="w-12 h-12 rounded-lg bg-white p-1 object-contain border border-white shadow"
                      onerror="handleDriveImgError(this, '1oUpxZVPwSXleQbD1va9oyVGweb4VkgOr', 'Logo')"
                    />
                    <div class="text-white min-w-0">
                      <div class="text-sm font-bold leading-tight">Gara Khánh – Sửa Chữa Ô Tô Đà Nẵng</div>
                      <div class="text-[11px] text-slate-200">KCN Hòa Khánh • Hotline: 0766.668.059</div>
                    </div>
                  </div>
                </div>

                <!-- Bài đăng nổi bật mô phỏng bảng tin Fanpage -->
                <div class="p-3.5 space-y-2.5 bg-white">
                  <div class="text-xs text-slate-700 leading-relaxed">
                    <strong>Gara Khánh:</strong> Kiểm tra miễn phí 15 hạng mục an toàn khi khách hàng đặt lịch bảo dưỡng định kỳ hoặc nạp gas vệ sinh dàn lạnh ô tô tại xưởng Hòa Khánh.
                  </div>
                  <div class="grid grid-cols-2 gap-2">
                    <img
                      src="https://drive.google.com/thumbnail?id=1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY&amp;sz=w500"
                      alt="Hoạt động sửa xe tại Gara Khánh"
                      class="w-full h-24 object-cover rounded-lg"
                      onerror="handleDriveImgError(this, '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', 'Gara Khanh')"
                    />
                    <img
                      src="https://drive.google.com/thumbnail?id=1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr&amp;sz=w500"
                      alt="Bảo dưỡng ô tô tại Gara Khánh"
                      class="w-full h-24 object-cover rounded-lg"
                      onerror="handleDriveImgError(this, '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', 'Bao Duong')"
                    />
                  </div>
                </div>
              </div>

              <div class="grid grid-cols-2 gap-2.5">
                <a
                  href="https://www.facebook.com/"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="py-2.5 px-3 bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-bold rounded-lg text-center transition-colors"
                >
                  Theo dõi Fanpage
                </a>
                <a
                  href="https://zalo.me/0766668059"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="py-2.5 px-3 bg-[#0068FF] hover:bg-blue-600 text-white text-xs font-bold rounded-lg text-center transition-colors"
                >
                  Nhắn Zalo Gara
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- =========================================================
       UX BUILDER SECTION: FOOTER FLATSOME GỌN GÀNG
       ========================================================= -->
  <footer class="w-full bg-slate-950 text-slate-300 pt-10 pb-20 md:pb-10 border-t border-slate-800">
    <div class="gk-container">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-slate-800">
        <!-- Cột 1: Thông tin Gara Khánh -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://drive.google.com/thumbnail?id=1oUpxZVPwSXleQbD1va9oyVGweb4VkgOr&amp;sz=w300"
              alt="Logo Gara Khánh"
              class="h-10 w-auto bg-white p-1 rounded object-contain"
              onerror="handleDriveImgError(this, '1oUpxZVPwSXleQbD1va9oyVGweb4VkgOr', 'Gara Khanh')"
            />
            <div>
              <div class="text-base font-extrabold text-white">GARA KHÁNH</div>
              <div class="text-xs text-amber-400">garakhanh.com</div>
            </div>
          </div>
          <p class="text-xs leading-relaxed text-slate-400">
            Trung tâm sửa chữa, bảo dưỡng ô tô và cứu hộ 24/7 uy tín tại Khu công nghiệp Hòa Khánh, Đà Nẵng. Tận tâm – Minh bạch – Chính hãng.
          </p>
        </div>

        <!-- Cột 2: Dịch vụ sửa chữa -->
        <div>
          <h4 class="text-sm font-bold text-white uppercase mb-3">Dịch Vụ Sửa Chữa</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#dich-vu" onclick="filterServices('bao-duong')" class="hover:text-white transition-colors">Bảo dưỡng định kỳ</a></li>
            <li><a href="#dich-vu" onclick="filterServices('dong-co')" class="hover:text-white transition-colors">Sửa chữa Động cơ – Hộp số</a></li>
            <li><a href="#dich-vu" onclick="filterServices('gam-lai')" class="hover:text-white transition-colors">Hệ thống Gầm – Lái – Phanh</a></li>
            <li><a href="#dich-vu" onclick="filterServices('dien-lanh')" class="hover:text-white transition-colors">Điện – Điện lạnh ô tô</a></li>
            <li><a href="#dich-vu" onclick="filterServices('cuu-ho')" class="hover:text-white transition-colors">Cứu hộ ô tô 24/7</a></li>
          </ul>
        </div>

        <!-- Cột 3: Danh mục nhanh -->
        <div>
          <h4 class="text-sm font-bold text-white uppercase mb-3">Danh Mục Trang Web</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#trang-chu" class="hover:text-white transition-colors">Trang chủ</a></li>
            <li><a href="#gioi-thieu" class="hover:text-white transition-colors">Giới thiệu</a></li>
            <li><a href="#bang-gia" class="hover:text-white transition-colors">Bảng giá dịch vụ</a></li>
            <li><a href="#tin-tuc" class="hover:text-white transition-colors">Tin tức &amp; Cẩm nang xe</a></li>
            <li><a href="#lien-he" class="hover:text-white transition-colors">Liên hệ &amp; Bản đồ</a></li>
          </ul>
        </div>

        <!-- Cột 4: Thông tin liên hệ -->
        <div>
          <h4 class="text-sm font-bold text-white uppercase mb-3">Thông Tin Liên Hệ</h4>
          <ul class="space-y-2 text-xs">
            <li><strong class="text-white">Địa chỉ:</strong> Khu công nghiệp Hòa Khánh, Đà Nẵng</li>
            <li><strong class="text-white">Hotline:</strong> <a href="tel:0766668059" class="text-amber-400 font-bold hover:underline">0766.668.059</a></li>
            <li><strong class="text-white">Zalo:</strong> <a href="https://zalo.me/0766668059" target="_blank" rel="noopener noreferrer" class="hover:text-white">0766.668.059</a></li>
            <li><strong class="text-white">Website:</strong> garakhanh.com</li>
          </ul>
        </div>
      </div>

      <div class="pt-5 text-center text-xs text-slate-500">
        © 2026 Gara Khánh (garakhanh.com) – Khu công nghiệp Hòa Khánh, Đà Nẵng.
      </div>
    </div>
  </footer>

  <!-- =========================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
       - Tương thích đẹp trên máy tính (góc phải dưới) và điện thoại
       ========================================================= -->
  <div class="fixed right-3 bottom-4 md:right-5 md:bottom-6 z-50 flex flex-col items-end gap-2.5">
    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Liên hệ Facebook Gara Khánh"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-700 text-white px-3 py-2.5 md:px-3.5 md:py-2.5 rounded-full shadow-lg transition-all"
    >
      <svg class="w-5 h-5 fill-current shrink-0" viewBox="0 0 24 24">
        <path d="M22 12.06C22 6.5 17.52 2 12 2S2 6.5 2 12.06c0 5.02 3.66 9.18 8.44 9.94v-7.03H7.9v-2.91h2.54V9.84c0-2.52 1.49-3.91 3.78-3.91 1.09 0 2.24.2 2.24.2v2.47h-1.26c-1.24 0-1.63.78-1.63 1.57v1.89h2.78l-.44 2.91h-2.34V22c4.78-.76 8.43-4.92 8.43-9.94z"></path>
      </svg>
      <span class="hidden md:inline text-xs font-bold whitespace-nowrap">Facebook</span>
    </a>

    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0766668059"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo Gara Khánh 0766668059"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-600 text-white px-3 py-2.5 md:px-3.5 md:py-2.5 rounded-full shadow-lg transition-all"
    >
      <span class="w-5 h-5 flex items-center justify-center font-extrabold text-[11px] bg-white text-[#0068FF] rounded-full shrink-0">Z</span>
      <span class="hidden md:inline text-xs font-bold whitespace-nowrap">Zalo: 0766.668.059</span>
    </a>

    <!-- Nút Hotline -->
    <a
      href="tel:0766668059"
      aria-label="Gọi Hotline Gara Khánh 0766668059"
      class="btn-hotline-pulse flex items-center gap-2 bg-brand-primary hover:bg-brand-primaryDark text-white px-3.5 py-2.5 md:px-4 md:py-3 rounded-full shadow-xl transition-all"
    >
      <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path>
      </svg>
      <span class="text-xs font-extrabold whitespace-nowrap">0766.668.059</span>
    </a>
  </div>

  <!-- =========================================================
       MODAL CHI TIẾT DỊCH VỤ / BÀI VIẾT / ẢNH PHÓNG TO / THÔNG BÁO
       ========================================================= -->
  <div id="appModal" class="hidden fixed inset-0 z-50 bg-black/70 flex items-center justify-center p-3 sm:p-5" onclick="closeModalOnBackdrop(event)">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl border border-slate-200">
      <div class="sticky top-0 bg-white border-b border-slate-200 px-4 py-3 flex items-center justify-between gap-3 z-10">
        <h3 id="modalTitle" class="text-sm sm:text-base font-extrabold text-brand-secondary"></h3>
        <button type="button" onclick="closeModal()" aria-label="Đóng cửa sổ" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center font-bold">
          &times;
        </button>
      </div>
      <div id="modalBody" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- =========================================================
       JAVASCRIPT: DỮ LIỆU CHÍNH XÁC, SLIDER 3 GIÂY, LỌC & TÌM KIẾM
       ========================================================= -->
  <script>
    /* Hàm xử lý fallback khi tải ảnh Google Drive để không bao giờ bị lỗi ảnh trống */
    function handleDriveImgError(imgEl, fileId, fallbackText) {
      try {
        const step = Number(imgEl.getAttribute('data-err-step') || '0');
        if (step === 0) {
          imgEl.setAttribute('data-err-step', '1');
          imgEl.src = 'https://lh3.googleusercontent.com/d/' + fileId;
        } else if (step === 1) {
          imgEl.setAttribute('data-err-step', '2');
          imgEl.src = 'https://placehold.co/800x600/0F172A/FFFFFF?text=' + encodeURIComponent(fallbackText || 'Gara Khanh');
        }
      } catch (err) {
        imgEl.onerror = null;
      }
    }

    function getDriveImg(fileId, width) {
      return 'https://drive.google.com/thumbnail?id=' + fileId + '&sz=w' + (width || 900);
    }

    /* Dữ liệu 5 dịch vụ sửa chữa chính (đúng mô tả & link ảnh Google Drive của khách) */
    const SERVICES_DATA = [
      {
        id: 'bao-duong',
        category: 'bao-duong',
        title: 'Bảo dưỡng định kỳ',
        price: 'Từ 650.000đ',
        imgId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0',
        shortDesc: 'Thay nhớt, lọc nhớt, lọc gió, bảo dưỡng theo cấp (5.000km, 10.000km, 40.000km...).',
        fullDetails: [
          'Thay dầu nhớt động cơ chính hãng phù hợp từng dòng xe (5W30, 0W20, 10W40...).',
          'Thay lọc nhớt, vệ sinh hoặc thay mới lọc gió động cơ và lọc gió điều hòa.',
          'Bảo dưỡng đầy đủ theo mốc 5.000km, 10.000km, 20.000km, 40.000km và 80.000km.',
          'Kiểm tra tổng quát nước làm mát, dầu phanh, áp suất lốp, ắc quy và hệ thống gầm.'
        ]
      },
      {
        id: 'dong-co',
        category: 'dong-co',
        title: 'Sửa chữa Động cơ – Hộp số',
        price: 'Kiểm tra báo giá',
        imgId: '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX',
        shortDesc: 'Đại tu máy, sửa chữa hộp số tự động/số sàn, xử lý chảy nhớt, máy yếu, hao xăng.',
        fullDetails: [
          'Đại tu động cơ, thay xéc-măng, phớt git, gioăng quy lát xử lý triệt để hao nhớt và nóng máy.',
          'Sửa chữa, bảo dưỡng hộp số tự động (AT/CVT/DCT) và hộp số sàn (MT), khắc phục giật số, trượt số.',
          'Xử lý triệt để rò rỉ chảy nhớt mặt máy, phớt đuôi trục cơ, cacte.',
          'Vệ sinh kim phun, họng ga, buồng đốt khắc phục tình trạng máy yếu, rung giật, hao nhiên liệu.'
        ]
      },
      {
        id: 'gam-lai',
        category: 'gam-lai',
        title: 'Sửa chữa Hệ thống Gầm – Lái – Phanh',
        price: 'Từ 350.000đ',
        imgId: '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0',
        shortDesc: 'Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng hệ thống phanh (thắng), thay rô-tuyn.',
        fullDetails: [
          'Kiểm tra, phục hồi và cân chỉnh thước lái, khắc phục hiện tượng nhao lái, rung vô lăng.',
          'Thay phuộc nhún giảm xóc, bát bèo, cao su càng A giúp xe êm ái, hết tiếng kêu lục cục dưới gầm.',
          'Bảo dưỡng hệ thống phanh 4 bánh: vệ sinh ắc phanh, láng đĩa phanh, thay má phanh chính hãng.',
          'Thay rô-tuyn lái trong/ngoài, rô-tuyn trụ đứng, rô-tuyn cân bằng chuẩn thông số kỹ thuật.'
        ]
      },
      {
        id: 'dien-lanh',
        category: 'dien-lanh',
        title: 'Điện – Điện lạnh ô tô',
        price: 'Từ 450.000đ',
        imgId: '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ',
        shortDesc: 'Sửa chữa điều hòa (bơm gas, vệ sinh dàn lạnh), đọc lỗi chuyên dụng, sửa khởi động/máy phát.',
        fullDetails: [
          'Bảo dưỡng hệ thống điều hòa: vệ sinh dàn lạnh nội soi, nạp gas lạnh chuẩn áp suất, sửa lốc lạnh.',
          'Chẩn đoán lỗi chuyên sâu bằng máy đọc lỗi OBD-II/chuyên hãng, xóa lỗi đèn Check Engine, ABS, túi khí.',
          'Sửa chữa củ đề khởi động, máy phát điện, hệ thống sạc và kiểm tra ắc quy.',
          'Khắc phục chập cháy hệ thống điện thân xe, đèn chiếu sáng, quạt làm mát động cơ.'
        ]
      },
      {
        id: 'cuu-ho',
        category: 'cuu-ho',
        title: 'Cứu hộ ô tô 24/7',
        price: 'Từ 250.000đ',
        imgId: '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514',
        shortDesc: 'Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố nhanh chóng 24/7.',
        fullDetails: [
          'Kích bình ắc quy ô tô tận nơi hoặc thay mới bình ắc quy chính hãng bảo hành dài hạn.',
          'Hỗ trợ vá vỏ lưu động, thay lốp dự phòng an toàn ngay trên đường.',
          'Xe cứu hộ chuyên dụng cẩu kéo, vận chuyển xe gặp sự cố, ngập nước về Gara Khánh.',
          'Hỗ trợ 24/7 khu vực KCN Hòa Khánh, Liên Chiểu, đèo Hải Vân và toàn TP. Đà Nẵng.'
        ]
      }
    ];

    /* 9 ảnh thực tế tại Gara Khánh */
    const GALLERY_IMAGES = [
      { id: '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', caption: 'Khu vực tiếp nhận & sửa chữa tại Gara Khánh' },
      { id: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', caption: 'Không gian xưởng rộng rãi tại KCN Hòa Khánh' },
      { id: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', caption: 'Cầu nâng bảo dưỡng gầm và thay nhớt định kỳ' },
      { id: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', caption: 'Kỹ thuật viên kiểm tra khoang động cơ' },
      { id: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', caption: 'Kiểm tra hệ thống điện và máy chẩn đoán' },
      { id: '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', caption: 'Sửa chữa chuyên sâu hệ thống máy - hộp số' },
      { id: '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', caption: 'Bảo dưỡng hệ thống gầm, lái và phanh an toàn' },
      { id: '1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', caption: 'Chăm sóc và bàn giao xe cho khách hàng Đà Nẵng' },
      { id: '1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', caption: 'Hoạt động thực tế hàng ngày tại Gara Khánh' }
    ];

    /* 3 bài viết Tin tức kèm đúng 3 ảnh Google Drive */
    const NEWS_DATA = [
      {
        id: 'news-1',
        title: 'Lịch bảo dưỡng ô tô định kỳ theo các mốc 5.000km – 40.000km cần nhớ',
        date: 'Cẩm nang bảo dưỡng',
        imgId: '1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1',
        excerpt: 'Thực hiện bảo dưỡng đúng mốc giúp động cơ vận hành bền bỉ, tiết kiệm xăng và hạn chế tối đa hư hỏng nặng tốn kém.',
        content: 'Bảo dưỡng định kỳ là cách tốt nhất để giữ chiếc xe của bạn luôn ổn định. Ở mốc 5.000km cần thay nhớt máy và kiểm tra lọc gió; mốc 10.000km thay thêm lọc nhớt, đảo lốp và vệ sinh phanh; đặc biệt ở mốc cấp lớn 40.000km cần thay đồng bộ lọc nhiên liệu, dầu phanh, nước làm mát và kiểm tra dây curoa, hệ thống gầm lái. Gara Khánh luôn kiểm tra miễn phí tổng quát và báo giá rõ ràng trước khi làm.'
      },
      {
        id: 'news-2',
        title: 'Dấu hiệu hệ thống gầm, lái và phanh ô tô cần đưa đi kiểm tra ngay',
        date: 'Kinh nghiệm lái xe',
        imgId: '1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1',
        excerpt: 'Tiếng kêu lục cục khi qua gờ giảm tốc, vô lăng lệch hoặc phanh phát tiếng rít là những cảnh báo an toàn quan trọng.',
        content: 'Hệ thống gầm, thước lái và phanh ảnh hưởng trực tiếp đến sự an toàn trên mọi hành trình. Nếu xe có hiện tượng đạp phanh sâu không ăn, phanh kêu ken két, vô lăng rung lắc khi chạy tốc độ cao hoặc gầm có tiếng gõ khi đi đường xấu, chủ xe nên đưa xe tới Gara Khánh để nâng cầu kiểm tra rô-tuyn, phuộc giảm xóc và độ dày má phanh kịp thời.'
      },
      {
        id: 'news-3',
        title: 'Cách khắc phục điều hòa ô tô mát yếu và mùi hôi trong mùa nắng Đà Nẵng',
        date: 'Điện – Điện lạnh',
        imgId: '1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI',
        excerpt: 'Vệ sinh dàn lạnh định kỳ, thay lọc gió điều hòa và kiểm tra lượng gas giúp khoang xe mát sâu và bảo vệ sức khỏe.',
        content: 'Sau một thời gian sử dụng, bụi bẩn và nấm mốc bám dày trên dàn lạnh khiến gió điều hòa thổi yếu, có mùi ẩm mốc và tiêu tốn nhiên liệu hơn. Tại Gara Khánh, quy trình vệ sinh dàn lạnh nội soi kết hợp kiểm tra rò rỉ đường ống và nạp gas lạnh chuẩn thông số giúp điều hòa làm mát nhanh, sâu và bền lốc lạnh.'
      }
    ];

    /* Render danh sách dịch vụ (2 cột trên điện thoại, đầy đủ tên không bị cắt chữ) */
    function renderServices(list) {
      const grid = document.getElementById('servicesGrid');
      if (!grid) return;

      if (!list || list.length === 0) {
        grid.innerHTML = '<div class="col-span-2 md:col-span-3 lg:col-span-5 text-center py-8 bg-white rounded-xl border border-slate-200 text-sm text-slate-600">Không tìm thấy dịch vụ phù hợp với từ khóa. Vui lòng thử lại hoặc gọi <strong>0766.668.059</strong>.</div>';
        return;
      }

      grid.innerHTML = list.map(function (item) {
        return `
          <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-shadow flex flex-col">
            <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden">
              <img
                src="${getDriveImg(item.imgId, 700)}"
                alt="${item.title}"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                onerror="handleDriveImgError(this, '${item.imgId}', '${item.title}')"
              />
            </div>
            <div class="p-3 sm:p-3.5 flex-1 flex flex-col justify-between gap-2">
              <div>
                <h3 class="text-[13px] sm:text-sm font-bold text-slate-900 leading-snug break-words mb-1.5">
                  ${item.title}
                </h3>
                <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed break-words">
                  ${item.shortDesc}
                </p>
              </div>
              <div class="pt-2 border-t border-slate-100 flex flex-col gap-2">
                <div class="text-xs sm:text-sm font-extrabold text-brand-primary">${item.price}</div>
                <button
                  type="button"
                  onclick="openServiceModal('${item.id}')"
                  class="w-full py-2 px-2.5 bg-brand-secondary hover:bg-brand-primary text-white text-[11px] sm:text-xs font-semibold rounded-lg transition-colors cursor-pointer"
                >
                  Xem chi tiết
                </button>
              </div>
            </div>
          </article>
        `;
      }).join('');
    }

    /* Render 9 ảnh thực tế tại Gara */
    function renderGallery() {
      const grid = document.getElementById('galleryGrid');
      if (!grid) return;

      grid.innerHTML = GALLERY_IMAGES.map(function (img, idx) {
        return `
          <div
            onclick="openImageModal(${idx})"
            class="group cursor-pointer bg-slate-100 rounded-xl overflow-hidden border border-slate-200 shadow-sm"
          >
            <div class="w-full aspect-[4/3] overflow-hidden">
              <img
                src="${getDriveImg(img.id, 800)}"
                alt="${img.caption}"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                loading="lazy"
                onerror="handleDriveImgError(this, '${img.id}', 'Gara Khanh')"
              />
            </div>
          </div>
        `;
      }).join('');
    }

    /* Render 3 bài viết Tin tức */
    function renderNews() {
      const grid = document.getElementById('newsGrid');
      if (!grid) return;

      grid.innerHTML = NEWS_DATA.map(function (post) {
        return `
          <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-shadow flex flex-col">
            <div class="w-full aspect-[16/10] bg-slate-100 overflow-hidden">
              <img
                src="${getDriveImg(post.imgId, 800)}"
                alt="${post.title}"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                onerror="handleDriveImgError(this, '${post.imgId}', 'Tin Tuc Gara Khanh')"
              />
            </div>
            <div class="p-4 flex-1 flex flex-col justify-between gap-3">
              <div>
                <div class="text-[11px] font-semibold text-brand-primary uppercase mb-1.5">${post.date}</div>
                <h3 class="text-sm sm:text-base font-bold text-slate-900 leading-snug mb-2">
                  ${post.title}
                </h3>
                <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                  ${post.excerpt}
                </p>
              </div>
              <button
                type="button"
                onclick="openNewsModal('${post.id}')"
                class="self-start text-xs sm:text-sm font-bold text-brand-primary hover:underline cursor-pointer"
              >
                Đọc chi tiết &rarr;
              </button>
            </div>
          </article>
        `;
      }).join('');
    }

    /* Lọc dịch vụ theo danh mục */
    function filterServices(cat) {
      const statusBanner = document.getElementById('searchStatusBanner');
      if (statusBanner) statusBanner.classList.add('hidden');

      document.querySelectorAll('.filter-btn').forEach(function (btn) {
        const isActive = btn.getAttribute('data-filter') === cat;
        if (isActive) {
          btn.className = 'filter-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-brand-primary text-white transition-colors whitespace-nowrap';
        } else {
          btn.className = 'filter-btn px-3 py-1.5 text-xs font-semibold rounded-lg bg-white text-slate-700 border border-slate-300 hover:border-brand-primary transition-colors whitespace-nowrap';
        }
      });

      if (cat === 'all') {
        renderServices(SERVICES_DATA);
      } else {
        const filtered = SERVICES_DATA.filter(function (item) {
          return item.category === cat;
        });
        renderServices(filtered);
      }
    }

    /* Tìm kiếm dịch vụ từ thanh tìm kiếm hàng trên Header */
    function handleSearchSubmit(event) {
      event.preventDefault();
      const input = document.getElementById('headerSearchInput');
      const keyword = (input ? input.value : '').trim();
      if (!keyword) {
        resetSearch();
        return;
      }

      const normalized = keyword.toLowerCase();
      const matched = SERVICES_DATA.filter(function (item) {
        const haystack = (item.title + ' ' + item.shortDesc + ' ' + item.fullDetails.join(' ')).toLowerCase();
        return haystack.indexOf(normalized) !== -1;
      });

      renderServices(matched);
      const statusBanner = document.getElementById('searchStatusBanner');
      const statusText = document.getElementById('searchStatusText');
      if (statusBanner && statusText) {
        statusText.textContent = 'Kết quả tìm kiếm cho "' + keyword + '": ' + matched.length + ' dịch vụ phù hợp.';
        statusBanner.classList.remove('hidden');
      }

      const serviceSection = document.getElementById('dich-vu');
      if (serviceSection) {
        serviceSection.scrollIntoView({ behavior: 'smooth' });
      }
    }

    function resetSearch() {
      const input = document.getElementById('headerSearchInput');
      if (input) input.value = '';
      filterServices('all');
    }

    /* Đóng mở Menu điện thoại */
    function toggleMobileMenu() {
      const drawer = document.getElementById('mobileMenuDrawer');
      const iconOpen = document.getElementById('menuIconOpen');
      const iconClose = document.getElementById('menuIconClose');
      if (!drawer) return;
      const isHidden = drawer.classList.contains('hidden');
      drawer.classList.toggle('hidden', !isHidden);
      if (iconOpen && iconClose) {
        iconOpen.classList.toggle('hidden', isHidden);
        iconClose.classList.toggle('hidden', !isHidden);
      }
    }

    function closeMobileMenu() {
      const drawer = document.getElementById('mobileMenuDrawer');
      const iconOpen = document.getElementById('menuIconOpen');
      const iconClose = document.getElementById('menuIconClose');
      if (drawer) drawer.classList.add('hidden');
      if (iconOpen) iconOpen.classList.remove('hidden');
      if (iconClose) iconClose.classList.add('hidden');
    }

    /* Slider 2 Banner tự trượt mỗi 3 giây */
    let currentHeroIndex = 0;
    const totalHeroSlides = 2;
    let heroTimer = null;

    function updateHeroSlider() {
      const track = document.getElementById('heroSlidesTrack');
      if (track) {
        track.style.transform = 'translateX(-' + (currentHeroIndex * 100) + '%)';
      }
      for (let i = 0; i < totalHeroSlides; i++) {
        const dot = document.getElementById('dot-' + i);
        if (dot) {
          dot.className = i === currentHeroIndex
            ? 'w-6 h-2 rounded-full bg-brand-primary transition-all'
            : 'w-2.5 h-2 rounded-full bg-white/60 transition-all';
        }
      }
    }

    function nextHeroSlide() {
      currentHeroIndex = (currentHeroIndex + 1) % totalHeroSlides;
      updateHeroSlider();
    }

    function prevHeroSlide() {
      currentHeroIndex = (currentHeroIndex - 1 + totalHeroSlides) % totalHeroSlides;
      updateHeroSlider();
    }

    function goToHeroSlide(index) {
      currentHeroIndex = index;
      updateHeroSlider();
      resumeHeroSlider();
    }

    function pauseHeroSlider() {
      if (heroTimer) {
        clearInterval(heroTimer);
        heroTimer = null;
      }
    }

    function resumeHeroSlider() {
      pauseHeroSlider();
      heroTimer = setInterval(nextHeroSlide, 3000);
    }

    /* Dải Logo dòng xe tự trượt 3 giây */
    let currentBrandSlide = 0;
    function startBrandLogoAutoSlide() {
      const track = document.getElementById('brandLogoTrack');
      if (!track) return;
      setInterval(function () {
        currentBrandSlide = (currentBrandSlide + 1) % 2;
        track.style.transform = 'translateX(-' + (currentBrandSlide * 100) + '%)';
      }, 3000);
    }

    /* Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner */
    function initHeroTouchSwipe() {
      const viewport = document.querySelector('.hero-banner-viewport');
      if (!viewport) return;
      let startX = 0;
      viewport.addEventListener('touchstart', function (e) {
        startX = e.touches[0].clientX;
        pauseHeroSlider();
      }, { passive: true });
      viewport.addEventListener('touchend', function (e) {
        const endX = e.changedTouches[0].clientX;
        const diff = startX - endX;
        if (Math.abs(diff) > 40) {
          if (diff > 0) nextHeroSlide();
          else prevHeroSlide();
        }
        resumeHeroSlider();
      }, { passive: true });
    }

    /* Hệ thống Modal hiển thị chi tiết (thay thế hoàn toàn alert/confirm) */
    function openModal(title, htmlContent) {
      const modal = document.getElementById('appModal');
      const titleEl = document.getElementById('modalTitle');
      const bodyEl = document.getElementById('modalBody');
      if (!modal || !titleEl || !bodyEl) return;
      titleEl.textContent = title;
      bodyEl.innerHTML = htmlContent;
      modal.classList.remove('hidden');
      document.body.style.overflow = 'hidden';
    }

    function closeModal() {
      const modal = document.getElementById('appModal');
      if (modal) modal.classList.add('hidden');
      document.body.style.overflow = '';
    }

    function closeModalOnBackdrop(event) {
      if (event.target && event.target.id === 'appModal') {
        closeModal();
      }
    }

    function openServiceModal(serviceId) {
      const item = SERVICES_DATA.find(function (s) { return s.id === serviceId; });
      if (!item) return;
      const listHtml = item.fullDetails.map(function (line) {
        return '<li class="flex items-start gap-2"><span class="text-brand-primary font-bold">•</span><span>' + line + '</span></li>';
      }).join('');

      openModal(item.title, `
        <div class="space-y-4">
          <img
            src="${getDriveImg(item.imgId, 900)}"
            alt="${item.title}"
            class="w-full h-56 sm:h-64 object-cover rounded-xl border border-slate-200"
            onerror="handleDriveImgError(this, '${item.imgId}', '${item.title}')"
          />
          <div class="flex items-center justify-between gap-2 pb-2 border-b border-slate-200">
            <span class="text-xs font-semibold text-slate-500">Chi phí tham khảo</span>
            <span class="text-base font-extrabold text-brand-primary">${item.price}</span>
          </div>
          <ul class="space-y-2 text-xs sm:text-sm text-slate-700 leading-relaxed">
            ${listHtml}
          </ul>
          <div class="pt-3 flex flex-wrap gap-2.5">
            <a href="tel:0766668059" class="flex-1 text-center py-2.5 px-4 bg-brand-primary hover:bg-brand-primaryDark text-white text-xs sm:text-sm font-bold rounded-lg">
              Gọi tư vấn: 0766.668.059
            </a>
            <a href="#bao-gia-form" onclick="selectServiceAndClose('${item.title}')" class="flex-1 text-center py-2.5 px-4 bg-brand-secondary hover:bg-slate-800 text-white text-xs sm:text-sm font-bold rounded-lg">
              Nhận báo giá
            </a>
          </div>
        </div>
      `);
    }

    function selectServiceAndClose(serviceTitle) {
      const select = document.getElementById('serviceSelect');
      if (select) {
        for (let i = 0; i < select.options.length; i++) {
          if (select.options[i].value === serviceTitle) {
            select.selectedIndex = i;
            break;
          }
        }
      }
      closeModal();
    }

    function openNewsModal(newsId) {
      const post = NEWS_DATA.find(function (p) { return p.id === newsId; });
      if (!post) return;
      openModal(post.title, `
        <div class="space-y-4">
          <img
            src="${getDriveImg(post.imgId, 900)}"
            alt="${post.title}"
            class="w-full h-56 sm:h-64 object-cover rounded-xl border border-slate-200"
            onerror="handleDriveImgError(this, '${post.imgId}', 'Tin Tuc')"
          />
          <div class="text-xs font-bold text-brand-primary uppercase">${post.date} • Gara Khánh</div>
          <p class="text-sm text-slate-700 leading-relaxed">${post.content}</p>
          <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 text-xs text-slate-700">
            Cần kiểm tra xe hoặc tư vấn miễn phí? Liên hệ <strong>Gara Khánh – KCN Hòa Khánh, Đà Nẵng</strong> qua Hotline/Zalo: <a href="tel:0766668059" class="font-bold text-brand-primary">0766.668.059</a>.
          </div>
        </div>
      `);
    }

    function openImageModal(index) {
      const img = GALLERY_IMAGES[index];
      if (!img) return;
      openModal('Hình ảnh thực tế tại Gara Khánh', `
        <div class="space-y-3">
          <img
            src="${getDriveImg(img.id, 1200)}"
            alt="${img.caption}"
            class="w-full max-h-[65vh] object-contain rounded-xl bg-slate-100"
            onerror="handleDriveImgError(this, '${img.id}', 'Gara Khanh')"
          />
          <p class="text-xs sm:text-sm font-medium text-slate-700 text-center">${img.caption}</p>
        </div>
      `);
    }

    /* Xử lý gửi Form Yêu cầu & Báo giá */
    function handleQuoteSubmit(event) {
      event.preventDefault();
      const name = document.getElementById('customerName').value.trim();
      const phone = document.getElementById('customerPhone').value.trim();
      const car = document.getElementById('carModel').value.trim() || 'Chưa ghi rõ dòng xe';
      const service = document.getElementById('serviceSelect').value;

      openModal('Gửi yêu cầu báo giá thành công!', `
        <div class="text-center space-y-3 py-2">
          <div class="w-12 h-12 mx-auto rounded-full bg-green-100 text-green-600 flex items-center justify-center">
            <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path>
            </svg>
          </div>
          <p class="text-sm text-slate-700 leading-relaxed">
            Cảm ơn <strong>${name}</strong> đã liên hệ <strong>Gara Khánh</strong>. Kỹ thuật viên sẽ gọi lại số <strong>${phone}</strong> để tư vấn và báo giá dịch vụ <strong>${service}</strong> (${car}) trong thời gian sớm nhất.
          </p>
          <div class="pt-2 flex flex-wrap justify-center gap-2.5">
            <a href="tel:0766668059" class="px-4 py-2 bg-brand-primary text-white text-xs font-bold rounded-lg">Gọi ngay: 0766.668.059</a>
            <button type="button" onclick="closeModal()" class="px-4 py-2 bg-slate-200 text-slate-800 text-xs font-bold rounded-lg cursor-pointer">Đóng lại</button>
          </div>
        </div>
      `);

      document.getElementById('quoteForm').reset();
    }

    /* Khởi tạo toàn bộ giao diện khi tải trang */
    window.addEventListener('DOMContentLoaded', function () {
      renderServices(SERVICES_DATA);
      renderGallery();
      renderNews();
      updateHeroSlider();
      resumeHeroSlider();
      startBrandLogoAutoSlide();
      initHeroTouchSwipe();
    });
  </script>
</body>
</html>
