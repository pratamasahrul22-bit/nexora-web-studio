
<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!-- SEO Dasar & Meta Tags -->
    <title>NEXORA WEB STUDIO | Premium Web Development & Digital Assets</title>
    <meta name="description" content="NEXORA WEB STUDIO adalah agensi pembuatan website profesional, desain UI/UX premium, dan penyedia produk digital modern untuk meningkatkan kredibilitas bisnis Anda.">
    <meta name="keywords" content="Jasa Pembuatan Website, Web Developer Indonesia, UI UX Designer, Template Website Premium, Nexora Web Studio, Jasa Web Profesional">
    <meta name="author" content="NEXORA WEB STUDIO">
    <meta property="og:title" content="NEXORA WEB STUDIO | Luxury & Modern Web Solutions">
    <meta property="og:description" content="Transformasi digital bisnis Anda dengan desain website kelas dunia, minimalis, dan berkonversi tinggi.">
    <meta property="og:type" content="website">
    
    <!-- Google Fonts: Plus Jakarta Sans & Playfair Display -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,600;0,700;1,600&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                        serif: ['"Playfair Display"', 'serif'],
                    },
                    colors: {
                        obsidian: '#08080A',
                        charcoal: '#111115',
                        carddark: '#16161C',
                        gold: {
                            light: '#F3E5AB',
                            DEFAULT: '#D4AF37',
                            dark: '#AA8220',
                            glow: 'rgba(212, 175, 55, 0.25)'
                        }
                    }
                }
            }
        }
    </script>

    <!-- Custom CSS untuk Estetika & Animasi -->
    <style>
        body {
            background-color: #08080A;
            color: #F8FAFC;
            overflow-x: hidden;
        }

        /* Gold Gradient Text */
        .text-gold-gradient {
            background: linear-gradient(135deg, #F3E5AB 0%, #D4AF37 50%, #AA8220 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        /* Gold Gradient Button */
        .btn-gold {
            background: linear-gradient(135deg, #E5C158 0%, #D4AF37 50%, #B38B22 100%);
            color: #08080A;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .btn-gold:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px -5px rgba(212, 175, 55, 0.45);
        }

        /* Subtle Luxury Card Border */
        .luxury-card {
            background: linear-gradient(180deg, rgba(22, 22, 28, 0.9) 0%, rgba(15, 15, 19, 0.95) 100%);
            border: 1px solid rgba(212, 175, 55, 0.15);
            transition: all 0.4s ease;
        }
        .luxury-card:hover {
            border-color: rgba(212, 175, 55, 0.55);
            transform: translateY(-6px);
            box-shadow: 0 20px 40px -15px rgba(0, 0, 0, 0.7), 0 0 20px rgba(212, 175, 55, 0.1);
        }

        /* Glassmorphism Navbar */
        .glass-nav {
            background: rgba(8, 8, 10, 0.82);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.06);
        }

        /* Reveal Animation */
        .reveal {
            opacity: 0;
            transform: translateY(28px);
            transition: all 0.8s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #08080A;
        }
        ::-webkit-scrollbar-thumb {
            background: #2A2A35;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #D4AF37;
        }
    </style>
</head>
<body class="antialiased selection:bg-gold selection:text-obsidian">

    <!-- ==================== HEADER / NAVBAR ==================== -->
    <header id="navbar" class="fixed top-0 left-0 right-0 z-50 glass-nav transition-all duration-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <!-- Brand Logo -->
                <a href="#home" class="flex items-center gap-3 group">
                    <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-gold-light via-gold to-gold-dark flex items-center justify-center text-obsidian font-serif font-bold text-xl shadow-lg group-hover:scale-105 transition-transform">
                        N
                    </div>
                    <div>
                        <span class="font-bold tracking-widest text-white text-lg block leading-none">NEXORA</span>
                        <span class="text-[10px] tracking-[0.28em] text-gold uppercase block mt-1">Web Studio</span>
                    </div>
                </a>

                <!-- Desktop Navigation -->
                <nav class="hidden lg:flex items-center space-x-7 text-sm font-medium text-gray-300">
                    <a href="#home" class="hover:text-gold transition-colors" data-i18n="nav_home">Home</a>
                    <a href="#about" class="hover:text-gold transition-colors" data-i18n="nav_about">Tentang Kami</a>
                    <a href="#services" class="hover:text-gold transition-colors" data-i18n="nav_services">Layanan Website</a>
                    <a href="#products" class="hover:text-gold transition-colors" data-i18n="nav_products">Produk Digital</a>
                    <a href="#portfolio" class="hover:text-gold transition-colors" data-i18n="nav_portfolio">Portfolio</a>
                    <a href="#pricing" class="hover:text-gold transition-colors" data-i18n="nav_pricing">Harga Paket</a>
                    <a href="#contact" class="hover:text-gold transition-colors" data-i18n="nav_contact">Kontak</a>
                </nav>

                <!-- Right Actions: Language Toggle & CTA -->
                <div class="hidden md:flex items-center gap-4">
                    <!-- Language Switcher -->
                    <button id="langToggle" onclick="toggleLanguage()" class="flex items-center gap-1.5 px-3 py-1.5 rounded-full border border-white/15 bg-white/5 hover:border-gold/60 text-xs font-semibold text-gray-200 transition-all cursor-pointer" title="Ganti Bahasa / Switch Language">
                        <i class="fa-solid fa-globe text-gold"></i>
                        <span id="langLabel">ID</span>
                    </button>

                    <!-- WhatsApp Direct CTA -->
                    <a href="#contact" class="btn-gold px-5 py-2.5 rounded-full text-xs font-bold tracking-wide uppercase flex items-center gap-2">
                        <i class="fa-brands fa-whatsapp text-base"></i>
                        <span data-i18n="nav_cta">Konsultasi</span>
                    </a>
                </div>

                <!-- Mobile Menu Button & Mobile Lang Toggle -->
                <div class="flex items-center gap-3 lg:hidden">
                    <button onclick="toggleLanguage()" class="px-2.5 py-1.5 rounded-lg border border-white/15 bg-white/5 text-xs font-bold text-gold">
                        <span id="langLabelMobile">ID</span>
                    </button>
                    <button id="mobileMenuBtn" class="p-2.5 rounded-xl bg-white/5 border border-white/10 text-white hover:text-gold focus:outline-none">
                        <i class="fa-solid fa-bars text-lg"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile Dropdown Navigation -->
        <div id="mobileMenu" class="hidden lg:hidden bg-charcoal border-b border-white/10 px-6 pt-4 pb-6 space-y-3">
            <a href="#home" class="mobile-link block py-2 text-gray-200 hover:text-gold font-medium" data-i18n="nav_home">Home</a>
            <a href="#about" class="mobile-link block py-2 text-gray-200 hover:text-gold font-medium" data-i18n="nav_about">Tentang Kami</a>
            <a href="#services" class="mobile-link block py-2 text-gray-200 hover:text-gold font-medium" data-i18n="nav_services">Layanan Website</a>
            <a href="#products" class="mobile-link block py-2 text-gray-200 hover:text-gold font-medium" data-i18n="nav_products">Produk Digital</a>
            <a href="#portfolio" class="mobile-link block py-2 text-gray-200 hover:text-gold font-medium" data-i18n="nav_portfolio">Portfolio</a>
            <a href="#pricing" class="mobile-link block py-2 text-gray-200 hover:text-gold font-medium" data-i18n="nav_pricing">Harga Paket</a>
            <a href="#contact" class="mobile-link block py-2 text-gray-200 hover:text-gold font-medium" data-i18n="nav_contact">Kontak</a>
            <div class="pt-3 border-t border-white/10">
                <a href="https://wa.me/6281234567890?text=Halo%20NEXORA%20WEB%20STUDIO,%20saya%20ingin%20konsultasi%20pembuatan%20website." target="_blank" class="btn-gold w-full py-3 rounded-xl text-center font-bold text-sm flex items-center justify-center gap-2">
                    <i class="fa-brands fa-whatsapp text-lg"></i>
                    <span data-i18n="hero_btn_wa">Chat WhatsApp Sekarang</span>
                </a>
            </div>
        </div>
    </header>

    <!-- ==================== 1. HOME / HERO SECTION ==================== -->
    <section id="home" class="relative pt-32 pb-20 lg:pt-44 lg:pb-32 overflow-hidden">
        <!-- Ambient Radial Glow -->
        <div class="absolute top-20 left-1/2 -translate-x-1/2 w-[600px] h-[600px] bg-gold/10 rounded-full blur-[140px] pointer-events-none"></div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 text-center">
            <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white/5 border border-gold/30 text-gold text-xs font-semibold tracking-wider uppercase mb-8 reveal">
                <span class="w-2 h-2 rounded-full bg-gold animate-pulse"></span>
                <span data-i18n="hero_badge">Premium Digital Agency & Web Engineering</span>
            </div>

            <h1 class="font-serif text-4xl sm:text-5xl lg:text-7xl font-bold text-white leading-tight max-w-4xl mx-auto mb-6 reveal">
                <span data-i18n="hero_title_1">Membangun Identitas Digital</span>
                <span class="text-gold-gradient italic block sm:inline" data-i18n="hero_title_2"> Berkelas & Berpengaruh</span>
            </h1>

            <p class="text-gray-400 text-base sm:text-lg lg:text-xl max-w-2xl mx-auto mb-10 leading-relaxed reveal" data-i18n="hero_subtitle">
                NEXORA WEB STUDIO merancang website modern, minimalis, cepat, serta aset digital siap pakai untuk mengangkat prestise dan konversi bisnis Anda ke level tertinggi.
            </p>

            <div class="flex flex-col sm:flex-row items-center justify-center gap-4 reveal">
                <a href="#pricing" class="btn-gold w-full sm:w-auto px-8 py-4 rounded-full font-bold text-sm tracking-wide uppercase flex items-center justify-center gap-2">
                    <span data-i18n="hero_btn_primary">Mulai Proyek Anda</span>
                    <i class="fa-solid fa-arrow-right"></i>
                </a>
                <a href="#products" class="w-full sm:w-auto px-8 py-4 rounded-full font-semibold text-sm tracking-wide uppercase border border-white/20 bg-white/5 hover:border-gold hover:text-gold text-white transition-all flex items-center justify-center gap-2">
                    <i class="fa-solid fa-layer-group text-gold"></i>
                    <span data-i18n="hero_btn_secondary">Katalog Produk Digital</span>
                </a>
            </div>

            <!-- Key Metrics / Trust Indicators -->
            <div class="grid grid-cols-2 md:grid-cols-4 gap-6 max-w-4xl mx-auto mt-20 pt-10 border-t border-white/10 reveal">
                <div>
                    <div class="text-3xl sm:text-4xl font-serif font-bold text-gold">120+</div>
                    <div class="text-xs sm:text-sm text-gray-400 mt-1" data-i18n="stat_projects">Proyek Selesai</div>
                </div>
                <div>
                    <div class="text-3xl sm:text-4xl font-serif font-bold text-white">99%</div>
                    <div class="text-xs sm:text-sm text-gray-400 mt-1" data-i18n="stat_satisfaction">Kepuasan Klien</div>
                </div>
                <div>
                    <div class="text-3xl sm:text-4xl font-serif font-bold text-gold">98/100</div>
                    <div class="text-xs sm:text-sm text-gray-400 mt-1" data-i18n="stat_speed">Skor Performa SEO</div>
                </div>
                <div>
                    <div class="text-3xl sm:text-4xl font-serif font-bold text-white">24/7</div>
                    <div class="text-xs sm:text-sm text-gray-400 mt-1" data-i18n="stat_support">Dukungan Prioritas</div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== 2. TENTANG KAMI (ABOUT US) ==================== -->
    <section id="about" class="py-20 lg:py-28 bg-charcoal border-y border-white/5">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 lg:gap-16 items-center">
                <!-- Left Visual Card -->
                <div class="relative reveal">
                    <div class="rounded-3xl overflow-hidden border border-gold/25 shadow-2xl relative aspect-[4/3] bg-carddark">
                        <img src="https://images.unsplash.com/photo-1497366216548-37526070297c?auto=format&fit=crop&w=1000&q=80" 
                             onerror="this.src='https://placehold.co/800x600/16161C/D4AF37?text=NEXORA+STUDIO'" 
                             alt="Nexora Web Studio Workspace" 
                             class="w-full h-full object-cover opacity-80 hover:scale-105 transition-transform duration-700">
                        <div class="absolute inset-0 bg-gradient-to-t from-obsidian via-obsidian/30 to-transparent"></div>
                        <div class="absolute bottom-6 left-6 right-6 p-5 rounded-2xl bg-obsidian/90 backdrop-blur-md border border-gold/30">
                            <p class="font-serif italic text-gold text-lg">"Design is not just what it looks like, it's how it elevates your business authority."</p>
                            <p class="text-xs text-gray-400 mt-2 uppercase tracking-widest">— NEXORA Creative Direction</p>
                        </div>
                    </div>
                </div>

                <!-- Right Content -->
                <div class="reveal">
                    <span class="text-gold text-xs font-bold uppercase tracking-[0.25em]" data-i18n="about_tag">Tentang Kami</span>
                    <h2 class="font-serif text-3xl sm:text-4xl lg:text-5xl font-bold text-white mt-3 mb-6 leading-tight" data-i18n="about_title">
                        Perpaduan Estetika Minimalis & Teknologi Web Mutakhir
                    </h2>
                    <p class="text-gray-400 leading-relaxed mb-6" data-i18n="about_desc_1">
                        NEXORA WEB STUDIO hadir sebagai mitra strategis bagi brand, perusahaan, dan kreator yang menginginkan kehadiran digital yang eksklusif. Kami percaya bahwa website bukan sekadar brosur online, melainkan mesin pertumbuhan dan simbol kepercayaan klien Anda.
                    </p>
                    <p class="text-gray-400 leading-relaxed mb-8" data-i18n="about_desc_2">
                        Setiap baris kode ditulis dengan standar kebersihan tinggi, kecepatan muat instan, optimalisasi mesin pencari (SEO), serta tampilan responsif sempurna di ponsel maupun desktop.
                    </p>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div class="flex items-start gap-3 p-4 rounded-2xl bg-obsidian/60 border border-white/5">
                            <i class="fa-solid fa-gem text-gold mt-1"></i>
                            <div>
                                <h4 class="font-semibold text-white text-sm" data-i18n="about_feat_1_title">Desain Eksklusif</h4>
                                <p class="text-xs text-gray-400 mt-1" data-i18n="about_feat_1_desc">UI/UX presisi dengan karakter brand yang kuat.</p>
                            </div>
                        </div>
                        <div class="flex items-start gap-3 p-4 rounded-2xl bg-obsidian/60 border border-white/5">
                            <i class="fa-solid fa-bolt text-gold mt-1"></i>
                            <div>
                                <h4 class="font-semibold text-white text-sm" data-i18n="about_feat_2_title">Performa & SEO</h4>
                                <p class="text-xs text-gray-400 mt-1" data-i18n="about_feat_2_desc">Struktur kode ringan dan ramah Google.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== 3. LAYANAN WEBSITE (SERVICES) ==================== -->
    <section id="services" class="py-20 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-16 reveal">
                <span class="text-gold text-xs font-bold uppercase tracking-[0.25em]" data-i18n="services_tag">Layanan Kami</span>
                <h2 class="font-serif text-3xl sm:text-4xl lg:text-5xl font-bold text-white mt-3 mb-4" data-i18n="services_title">
                    Solusi Website Profesional
                </h2>
                <p class="text-gray-400 text-sm sm:text-base" data-i18n="services_subtitle">
                    Kami merancang berbagai jenis platform digital yang disesuaikan secara spesifik dengan target pasar bisnis Anda.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 lg:gap-8">
                <!-- Service 1 -->
                <div class="luxury-card p-8 rounded-3xl reveal">
                    <div class="w-12 h-12 rounded-2xl bg-gold/10 border border-gold/30 flex items-center justify-center text-gold text-xl mb-6">
                        <i class="fa-solid fa-building"></i>
                    </div>
                    <h3 class="text-xl font-bold text-white mb-3" data-i18n="srv_1_title">Company Profile Eksekutif</h3>
                    <p class="text-gray-400 text-sm leading-relaxed mb-6" data-i18n="srv_1_desc">
                        Tingkatkan kredibilitas perusahaan di mata investor dan klien korporat dengan website profil berdesain elegan dan informatif.
                    </p>
                    <a href="#contact" onclick="selectOrderItem('Layanan: Company Profile Eksekutif')" class="inline-flex items-center gap-2 text-gold text-xs font-bold uppercase tracking-wider hover:underline">
                        <span data-i18n="srv_order_btn">Pesan Layanan</span>
                        <i class="fa-solid fa-arrow-right"></i>
                    </a>
                </div>

     
