# Portofolio-Ryuga
```html
<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portofolio | A Journey of Knowledge, Care & Impact</title>
    
    <!-- Memuat Tailwind CSS via CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Memuat Font Google: Inter & Playfair Display untuk aksen elegan -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Playfair+Display:ital,wght@0,600;0,700;1,500&display=swap" rel="stylesheet">
    
    <!-- Konfigurasi Kustom Tailwind untuk palet Pink Pastel & Soft Yellow -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        serif: ['Playfair Display', 'serif'],
                    },
                    colors: {
                        pastel: {
                            pink: '#FDE2E4',       // Pink pastel lembut
                            pinkDark: '#E8B4BC',   // Pink sedikit lebih gelap untuk aksen/border
                            yellow: '#FFF1C1',     // Soft yellow hangat
                            yellowDark: '#F2D675', // Kuning lembut untuk aksen
                            bg: '#FFFCFA',         // Background terang (warm off-white)
                            text: '#3A3238',       // Teks gelap yang lembut (bukan hitam pekat)
                            muted: '#6E636A',      // Teks sekunder
                        }
                    },
                    animation: {
                        'float': 'float 6s ease-in-out infinite',
                    },
                    keyframes: {
                        float: {
                            '0%, 100%': { transform: 'translateY(0)' },
                            '50%': { transform: 'translateY(-10px)' },
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-pastel-bg text-pastel-text font-sans antialiased selection:bg-pastel-pink selection:text-pastel-text overflow-x-hidden">

    <!-- ==================== HEADER / NAVIGASI ==================== -->
    <header class="fixed top-0 left-0 right-0 z-50 bg-pastel-bg/85 backdrop-blur-md border-b border-pastel-pink/50 transition-all duration-300">
        <div class="max-w-6xl mx-auto px-6 py-4 flex justify-between items-center">
            <!-- Logo / Nama -->
            <a href="#hero" class="flex items-center gap-2 group">
                <span class="w-8 h-8 rounded-full bg-gradient-to-tr from-pastel-pink to-pastel-yellow flex items-center justify-center font-serif font-bold text-pastel-text shadow-sm group-hover:scale-105 transition-transform">
                    R
                </span>
                <span class="font-serif font-bold text-lg tracking-wide">Raden Ilhamuddin Ribeiro<span class="text-pastel-pinkDark">.</span></span>
            </a>

            <!-- Menu Desktop -->
            <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-pastel-muted">
                <a href="#hero" class="hover:text-pastel-text transition-colors">Beranda</a>
                <a href="#about" class="hover:text-pastel-text transition-colors">Tentang</a>
                <a href="#journal" class="hover:text-pastel-text transition-colors">Jurnal</a>
                <a href="#portfolio" class="hover:text-pastel-text transition-colors">Karya</a>
                <a href="#contact" class="px-5 py-2.5 rounded-full bg-pastel-pink text-pastel-text hover:bg-pastel-yellow transition-colors duration-300 shadow-sm">
                    Hubungi Saya
                </a>
            </nav>

            <!-- Tombol Menu Mobile -->
            <button id="mobile-menu-btn" aria-label="Buka Menu" class="md:hidden p-2 rounded-lg text-pastel-text hover:bg-pastel-pink/40 transition-colors">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                </svg>
            </button>
        </div>

        <!-- Menu Mobile Dropdown -->
        <div id="mobile-menu" class="hidden md:hidden bg-pastel-bg border-b border-pastel-pink/50 px-6 py-4 space-y-3 shadow-sm">
            <a href="#hero" class="block py-2 text-pastel-muted hover:text-pastel-text font-medium">Beranda</a>
            <a href="#about" class="block py-2 text-pastel-muted hover:text-pastel-text font-medium">Tentang</a>
            <a href="#journal" class="block py-2 text-pastel-muted hover:text-pastel-text font-medium">Jurnal</a>
            <a href="#portfolio" class="block py-2 text-pastel-muted hover:text-pastel-text font-medium">Karya</a>
            <a href="#contact" class="block py-2.5 text-center rounded-full bg-pastel-pink text-pastel-text font-medium">Hubungi Saya</a>
        </div>
    </header>

    <!-- ==================== HERO SECTION ==================== -->
    <section id="hero" class="relative min-h-screen flex items-center justify-center pt-24 pb-16 px-6 overflow-hidden">
        <!-- Elemen Dekoratif Latar Belakang (Pink Pastel & Soft Yellow Blobs) -->
        <div class="absolute top-20 -left-20 w-72 h-72 md:w-96 md:h-96 bg-pastel-pink/60 rounded-full mix-blend-multiply filter blur-3xl opacity-70 animate-float"></div>
        <div class="absolute bottom-10 -right-20 w-72 h-72 md:w-96 md:h-96 bg-pastel-yellow/70 rounded-full mix-blend-multiply filter blur-3xl opacity-70 animate-float" style="animation-delay: 2s;"></div>

        <div class="relative z-10 max-w-4xl mx-auto text-center">
            <!-- Badge Sapaan -->
            <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white/80 border border-pastel-pink shadow-sm mb-8">
                <span class="w-2 h-2 rounded-full bg-pastel-yellowDark"></span>
                <span class="text-xs md:text-sm font-medium text-pastel-muted tracking-wide uppercase">Mahasiswa Hukum &bull; Kreator Visual (RYUGA R.)</span>
            </div>

            <!-- Tagline Utama -->
            <h1 class="font-serif text-4xl sm:text-5xl md:text-7xl font-bold text-pastel-text leading-tight mb-6">
                A journey of <br class="hidden sm:block">
                <span class="italic relative inline-block">
                    <span class="relative z-10">Knowledge, Care</span>
                    <span class="absolute bottom-2 left-0 w-full h-3 md:h-4 bg-pastel-pink/80 -z-0 rounded-full"></span>
                </span>
                &amp;
                <span class="italic relative inline-block">
                    <span class="relative z-10">Impact</span>
                    <span class="absolute bottom-2 left-0 w-full h-3 md:h-4 bg-pastel-yellow -z-0 rounded-full"></span>
                </span>
            </h1>

            <!-- Deskripsi Singkat -->
            <p class="text-base sm:text-lg md:text-xl text-pastel-muted max-w-2xl mx-auto leading-relaxed mb-10">
                Halo, saya <strong>Raden Ilhamuddin Ribeiro</strong>. Mahasiswa hukum yang juga aktif berbagi ide visual, desain, proses editing, serta tips branding &amp; kreativitas anak muda.
            </p>

            <!-- Tombol Call to Action (CTA) -->
    <!-- ==================== ABOUT / TENTANG & PILAR UTAMA ==================== -->
    <section id="about" class="py-20 px-6 bg-white/60 border-y border-pastel-pink/40">
        <div class="max-w-6xl mx-auto">
            <!-- Profil Singkat & Statistik Kreator -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center mb-16">
                <div class="lg:col-span-7 space-y-5">
                    <span class="text-xs font-semibold uppercase tracking-widest text-pastel-pinkDark">Tentang Saya</span>
                    <h2 class="font-serif text-3xl md:text-4xl font-bold leading-snug">
                        Menjembatani Dunia Hukum &amp; Kreativitas Visual
                    </h2>
                    <p class="text-pastel-muted leading-relaxed">
                        Sebagai seorang <strong>Mahasiswa Hukum</strong>, saya terbiasa berpikir kritis, terstruktur, dan peduli terhadap isu-isu sosial—seperti program edukasi anti-perundungan dan pencegahan kekerasan seksual di lingkungan sekolah.
                    </p>
                    <p class="text-pastel-muted leading-relaxed">
                        Di luar ruang kuliah, saya dikenal sebagai <strong>RYUGA R.</strong> (<a href="https://linktr.ee/Ryuga_R_" target="_blank" rel="noopener noreferrer" class="underline decoration-pastel-pinkDark underline-offset-4 hover:text-pastel-text">linktr.ee/Ryuga_R_</a>). Saya senang berbagi ide visual, desain grafis, proses editing menggunakan Alight Motion, Canva, dan CapCut, serta tips branding untuk kreativitas anak muda.
                    </p>
                    <div class="flex flex-wrap gap-3 pt-2">
                        <span class="px-4 py-1.5 rounded-full text-xs font-medium bg-pastel-pink/70 text-pastel-text">Ilmu Hukum</span>
                        <span class="px-4 py-1.5 rounded-full text-xs font-medium bg-pastel-yellow text-pastel-text">Desain &amp; Editing</span>
                        <span class="px-4 py-1.5 rounded-full text-xs font-medium bg-white border border-pastel-pink text-pastel-text">Branding Kreatif</span>
                        <span class="px-4 py-1.5 rounded-full text-xs font-medium bg-white border border-pastel-yellowDark/60 text-pastel-text">Edukasi Sosial</span>
                    </div>
                </div>

                <!-- Kartu Ringkasan TikTok / Komunitas -->
                <div class="lg:col-span-5">
                    <div class="p-8 rounded-3xl bg-pastel-bg border border-pastel-pink/70 shadow-sm space-y-6">
                        <div class="flex items-center gap-4">
                            <div class="w-14 h-14 rounded-2xl bg-gradient-to-tr from-pastel-pink to-pastel-yellow flex items-center justify-center font-serif text-2xl font-bold text-pastel-text shadow-sm">
                                R
                            </div>
                            <div>
                                <h3 class="font-serif text-xl font-bold">RYUGA R.</h3>
                                <p class="text-sm text-pastel-muted">@raden.ilhamuddin.ribeiro</p>
                            </div>
                        </div>
                        <div class="grid grid-cols-3 gap-4 py-4 border-y border-pastel-pink/40 text-center">
                            <div>
                                <div class="font-serif text-xl font-bold text-pastel-text">571</div>
                                <div class="text-xs text-pastel-muted">Mengikuti</div>
                            </div>
                            <div>
                                <div class="font-serif text-xl font-bold text-pastel-text">1.458</div>
                                <div class="text-xs text-pastel-muted">Pengikut</div>
                            </div>
                            <div>
                                <div class="font-serif text-xl font-bold text-pastel-text">42,8 rb</div>
                                <div class="text-xs text-pastel-muted">Suka</div>
                            </div>
                        </div>
                        <a href="https://linktr.ee/Ryuga_R_" target="_blank" rel="noopener noreferrer" class="block w-full py-3 rounded-full bg-pastel-text text-white text-center text-sm font-medium hover:bg-pastel-text/90 transition-colors">
                            Kunjungi Linktree
                        </a>
                    </div>
                </div>
            </div>

            <div class="text-center max-w-2xl mx-auto mb-12">
                <h3 class="font-serif text-2xl md:text-3xl font-bold mb-3">Tiga Pilar Utama</h3>
                <p class="text-pastel-muted text-sm md:text-base">Setiap proyek dan tulisan yang saya buat selalu berlandaskan pada nilai-nilai inti untuk hasil yang bermanfaat.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Pilar 1: Knowledge -->
                <div class="p-8 rounded-3xl bg-pastel-bg border border-pastel-pink/60 hover:shadow-md transition-shadow">
                    <div class="w-12 h-12 rounded-2xl bg-pastel-pink flex items-center justify-center mb-6 text-pastel-text">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"></path>
                        </svg>
                    </div>
                    <h3 class="font-serif text-xl font-bold mb-3">Knowledge</h3>
                    <p class="text-sm text-pastel-muted leading-relaxed">Terus belajar, melakukan riset mendalam, dan mengeksplorasi teknologi terbaru untuk fondasi solusi yang kuat.</p>
                </div>

                <!-- Pilar 2: Care -->
                <div class="p-8 rounded-3xl bg-pastel-bg border border-pastel-yellowDark/50 hover:shadow-md transition-shadow">
                    <div class="w-12 h-12 rounded-2xl bg-pastel-yellow flex items-center justify-center mb-6 text-pastel-text">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"></path>
                        </svg>
                    </div>
                    <h3 class="font-serif text-xl font-bold mb-3">Care</h3>
                    <p class="text-sm text-pastel-muted leading-relaxed">Mengutamakan empati dalam memahami kebutuhan pengguna, menciptakan antarmuka yang ramah dan mudah diakses.</p>
                </div>

                <!-- Pilar 3: Impact -->
                <div class="p-8 rounded-3xl bg-pastel-bg border border-pastel-pink/60 hover:shadow-md transition-shadow">
                    <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-pastel-pink to-pastel-yellow flex items-center justify-center mb-6 text-pastel-text">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M13 10V3L4 14h7v7l9-11h-7z"></path>
                        </svg>
                    </div>
                    <h3 class="font-serif text-xl font-bold mb-3">Impact</h3>
                    <p class="text-sm text-pastel-muted leading-relaxed">Berfokus pada hasil nyata yang mampu menyelesaikan masalah serta memberikan nilai tambah yang berkelanjutan.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== JURNAL & TULISAN ==================== -->
    <section id="journal" class="py-20 px-6 bg-pastel-bg">
        <div class="max-w-6xl mx-auto">
            <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-4">
                <div>
                    <span class="text-xs font-semibold uppercase tracking-widest text-pastel-pinkDark">Jurnal &amp; Refleksi</span>
                    <h2 class="font-serif text-3xl md:text-4xl font-bold mt-2">Catatan Hukum, Desain &amp; Kehidupan</h2>
                </div>
                <p class="text-sm text-pastel-muted max-w-md">Ruang berbagi pemikiran seputar edukasi hukum, proses kreatif, serta catatan singkat yang dekat dengan keseharian anak muda.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Jurnal 1 -->
                <article class="p-7 rounded-3xl bg-white border border-pastel-pink/60 shadow-sm hover:shadow-md transition-all flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between text-xs text-pastel-muted mb-4">
                            <span class="px-3 py-1 rounded-full bg-pastel-pink/60 text-pastel-text font-medium">Jurnal Hukum</span>
                            <span>19 Nov 2025</span>
                        </div>
                        <h3 class="font-serif text-xl font-bold mb-3 leading-snug">Edukasi Anti Perundungan &amp; Kekerasan Seksual di Sekolah</h3>
                        <p class="text-sm text-pastel-muted leading-relaxed mb-6">
                            Refleksi dari kegiatan Projek Mata Kuliah Wajib Kurikulum (MKWK) mengenai pentingnya kesadaran hukum sejak dini di lingkungan sekolah di Boyolali.
                        </p>
                    </div>
                    <a href="#contact" class="inline-flex items-center text-sm font-medium text-pastel-text hover:text-pastel-pinkDark transition-colors">
                        Baca Selengkapnya &rarr;
                    </a>
                </article>

                <!-- Jurnal 2 -->
                <article class="p-7 rounded-3xl bg-white border border-pastel-yellowDark/50 shadow-sm hover:shadow-md transition-all flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between text-xs text-pastel-muted mb-4">
                            <span class="px-3 py-1 rounded-full bg-pastel-yellow text-pastel-text font-medium">Refleksi</span>
                            <span>Catatan</span>
                        </div>
                        <h3 class="font-serif text-xl font-bold mb-3 leading-snug">“Aku Tidak Pernah Sembuh, Aku Hanya Belajar Menerima”</h3>
                        <p class="text-sm text-pastel-muted leading-relaxed mb-6">
                            Sebuah tulisan singkat tentang penerimaan diri dan proses bertumbuh yang banyak mendapat apresiasi dari teman-teman di TikTok.
                        </p>
                    </div>
                    <a href="#contact" class="inline-flex items-center text-sm font-medium text-pastel-text hover:text-pastel-pinkDark transition-colors">
                        Baca Selengkapnya &rarr;
                    </a>
                </article>

                <!-- Jurnal 3 -->
                <article class="p-7 rounded-3xl bg-white border border-pastel-pink/60 shadow-sm hover:shadow-md transition-all flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between text-xs text-pastel-muted mb-4">
                            <span class="px-3 py-1 rounded-full bg-pastel-pink/60 text-pastel-text font-medium">Branding</span>
                            <span>Tips Kreatif</span>
                        </div>
                        <h3 class="font-serif text-xl font-bold mb-3 leading-snug">Membangun Identitas Visual dari Nol untuk Anak Muda</h3>
                        <p class="text-sm text-pastel-muted leading-relaxed mb-6">
                            Cara memadukan estetika desain, konsistensi warna, dan storytelling sederhana agar karya editing lebih menonjol di media sosial.
                        </p>
                    </div>
                    <a href="#contact" class="inline-flex items-center text-sm font-medium text-pastel-text hover:text-pastel-pinkDark transition-colors">
                        Baca Selengkapnya &rarr;
                    </a>
                </article>
            </div>
        </div>
    </section>

    <!-- ==================== PORTFOLIO SECTION ==================== -->
    <section id="portfolio" class="py-20 px-6 bg-white/50 border-t border-pastel-pink/40">
        <div class="max-w-6xl mx-auto">
            <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-4">
                <div>
                    <span class="text-xs font-semibold uppercase tracking-widest text-pastel-pinkDark">Karya Terpilih</span>
                    <h2 class="font-serif text-3xl md:text-4xl font-bold mt-2">Proyek &amp; Kolaborasi</h2>
                </div>
                <p class="text-sm text-pastel-muted max-w-md">Beberapa contoh proyek edukasi hukum, desain visual, dan layanan editing yang telah dikerjakan.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Proyek 1 (Video Thumbnail - Disematkan 972) -->
                <article class="group rounded-3xl overflow-hidden bg-white border border-pastel-pink/50 shadow-sm hover:shadow-lg transition-all duration-300">
                    <div class="relative h-56 bg-pastel-pink/40 flex items-center justify-center overflow-hidden">
                        <img src="https://placehold.co/600x400/FDE2E4/3A3238?text=Edukasi+MKWK" alt="Thumbnail Video Program Edukasi Anti Perundungan dan Kekerasan Seksual" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                        <!-- Overlay Gelap Halus -->
                        <div class="absolute inset-0 bg-gradient-to-t from-black/50 via-black/10 to-transparent"></div>
                        <!-- Label Disematkan -->
                        <span class="absolute top-3 left-3 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-pastel-pink text-pastel-text shadow-sm">
                            Disematkan
                        </span>
                        <!-- Ikon Play Video di Tengah -->
                        <div class="absolute inset-0 flex items-center justify-center">
                            <span class="w-12 h-12 rounded-full bg-white/90 text-pastel-text flex items-center justify-center shadow-md group-hover:scale-110 group-hover:bg-pastel-yellow transition-all duration-300">
                                <svg class="w-5 h-5 ml-0.5" fill="currentColor" viewBox="0 0 24 24">
                                    <path d="M8 5v14l11-7z"/>
                                </svg>
                            </span>
                        </div>
                        <!-- Jumlah Tayangan -->
                        <div class="absolute bottom-3 left-3 flex items-center gap-1.5 text-white text-xs font-medium drop-shadow">
                            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"/>
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                            </svg>
                            <span>972</span>
                        </div>
                    </div>
                    <div class="p-6">
                        <div class="flex gap-2 mb-3">
                            <span class="px-3 py-1 rounded-full text-xs font-medium bg-pastel-pink/60 text-pastel-text">Hukum</span>
                            <span class="px-3 py-1 rounded-full text-xs font-medium bg-pastel-yellow text-pastel-text">MKWK</span>
                        </div>
                        <h3 class="font-serif text-xl font-bold mb-2">Program Edukasi di Sekolah</h3>
                        <p class="text-sm text-pastel-muted mb-4">Kampanye komprehensif anti perundungan dan kekerasan seksual di lingkungan sekolah (Boyolali, Nov 2025).</p>
                        <a href="https://www.tiktok.com/@raden.ilhamuddin.ribeiro" target="_blank" rel="noopener noreferrer" class="inline-flex items-center text-sm font-medium text-pastel-text hover:text-pastel-pinkDark transition-colors">
                            Tonton / Pelajari &rarr;
                        </a>
                    </div>
                </article>

                <!-- Proyek 2 (Video Thumbnail - 286) -->
                <article class="group rounded-3xl overflow-hidden bg-white border border-pastel-yellowDark/40 shadow-sm hover:shadow-lg transition-all duration-300">
                    <div class="relative h-56 bg-pastel-yellow/40 flex items-center justify-center overflow-hidden">
                        <img src="https://placehold.co/600x400/FFF1C1/3A3238?text=Paid+Edit+Service" alt="Thumbnail Video Layanan Paid Edit Video dan Desain" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                        <!-- Overlay Gelap Halus -->
                        <div class="absolute inset-0 bg-gradient-to-t from-black/50 via-black/10 to-transparent"></div>
                        <!-- Ikon Play Video di Tengah -->
                        <div class="absolute inset-0 flex items-center justify-center">
                            <span class="w-12 h-12 rounded-full bg-white/90 text-pastel-text flex items-center justify-center shadow-md group-hover:scale-110 group-hover:bg-pastel-pink transition-all duration-300">
                                <svg class="w-5 h-5 ml-0.5" fill="currentColor" viewBox="0 0 24 24">
                                    <path d="M8 5v14l11-7z"/>
                                </svg>
                            </span>
                        </div>
                        <!-- Jumlah Tayangan -->
                        <div class="absolute bottom-3 left-3 flex items-center gap-1.5 text-white text-xs font-medium drop-shadow">
                            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"/>
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                            </svg>
                            <span>286</span>
                        </div>
                    </div>
                    <div class="p-6">
                        <div class="flex gap-2 mb-3">
                            <span class="px-3 py-1 rounded-full text-xs font-medium bg-pastel-yellow text-pastel-text">Editing</span>
                            <span class="px-3 py-1 rounded-full text-xs font-medium bg-pastel-pink/60 text-pastel-text">Desain</span>
                        </div>
                        <h3 class="font-serif text-xl font-bold mb-2">Layanan Paid Edit &amp; Desain</h3>
                        <p class="text-sm text-pastel-muted mb-4">Jasa edit video dan pembuatan desain kreatif menggunakan Alight Motion, Canva, dan CapCut dengan hasil profesional.</p>
                        <a href="https://linktr.ee/Ryuga_R_" target="_blank" rel="noopener noreferrer" class="inline-flex items-center text-sm font-medium text-pastel-text hover:text-pastel-pinkDark transition-colors">
                            Tonton / Pelajari &rarr;
                        </a>
                    </div>
                </article>

                <!-- Proyek 3 (Video Thumbnail - Disematkan 73,8 rb) -->
                <article class="group rounded-3xl overflow-hidden bg-white border border-pastel-pink/50 shadow-sm hover:shadow-lg transition-all duration-300">
                    <div class="relative h-56 bg-pastel-pink/40 flex items-center justify-center overflow-hidden">
                        <img src="https://placehold.co/600x400/FDE2E4/3A3238?text=Konten+Kreatif" alt="Thumbnail Video Konten Visual dan Refleksi TikTok" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                        <!-- Overlay Gelap Halus -->
                        <div class="absolute inset-0 bg-gradient-to-t from-black/50 via-black/10 to-transparent"></div>
                        <!-- Label Disematkan -->
                        <span class="absolute top-3 left-3 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-pastel-yellow text-pastel-text shadow-sm">
                            Disematkan
                        </span>
                        <!-- Ikon Play Video di Tengah -->
                        <div class="absolute inset-0 flex items-center justify-center">
                            <span class="w-12 h-12 rounded-full bg-white/90 text-pastel-text flex items-center justify-center shadow-md group-hover:scale-110 group-hover:bg-pastel-yellow transition-all duration-300">
                                <svg class="w-5 h-5 ml-0.5" fill="currentColor" viewBox="0 0 24 24">
                                    <path d="M8 5v14l11-7z"/>
                                </svg>
                            </span>
                        </div>
                        <!-- Jumlah Tayangan -->
                        <div class="absolute bottom-3 left-3 flex items-center gap-1.5 text-white text-xs font-medium drop-shadow">
                            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"/>
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                            </svg>
                            <span>73,8 rb</span>
                        </div>
                    </div>
                    <div class="p-6">
                        <div class="flex gap-2 mb-3">
                            <span class="px-3 py-1 rounded-full text-xs font-medium bg-pastel-pink/60 text-pastel-text">Branding</span>
                            <span class="px-3 py-1 rounded-full text-xs font-medium bg-pastel-yellow text-pastel-text">Konten</span>
                        </div>
                        <h3 class="font-serif text-xl font-bold mb-2">Konten Visual &amp; Storytelling</h3>
                        <p class="text-sm text-pastel-muted mb-4">Kurasi konten visual, tipografi, dan refleksi di TikTok (@raden.ilhamuddin.ribeiro) dengan puluhan ribu tayangan.</p>
                        <a href="https://linktr.ee/Ryuga_R_" target="_blank" rel="noopener noreferrer" class="inline-flex items-center text-sm font-medium text-pastel-text hover:text-pastel-pinkDark transition-colors">
                            Tonton / Pelajari &rarr;
                        </a>
                    </div>
                </article>
            </div>
        </div>
    </section>

    <!-- ==================== CONTACT & FOOTER ==================== -->
    <footer id="contact" class="py-16 px-6 bg-gradient-to-b from-pastel-bg to-pastel-pink/30 border-t border-pastel-pink/50">
        <div class="max-w-3xl mx-auto text-center">
            <h2 class="font-serif text-3xl md:text-4xl font-bold mb-4">Mari Berkolaborasi</h2>
            <p class="text-pastel-muted mb-8">Punya ide menarik atau ingin berdiskusi tentang proyek? Jangan ragu untuk menyapa melalui email atau media sosial.</p>
            
            <a href="mailto:halo@radenilhamuddin.com" class="inline-flex items-center gap-2 px-8 py-3.5 rounded-full bg-pastel-yellow text-pastel-text font-medium hover:bg-pastel-yellowDark transition-colors shadow-sm mb-12">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path>
                </svg>
                Kirim Email
            </a>

            <div class="flex justify-center gap-6 text-sm text-pastel-muted mb-8">
                <a href="https://linktr.ee/Ryuga_R_" target="_blank" rel="noopener noreferrer" class="hover:text-pastel-text transition-colors">Linktree</a>
                <a href="https://www.tiktok.com/@raden.ilhamuddin.ribeiro" target="_blank" rel="noopener noreferrer" class="hover:text-pastel-text transition-colors">TikTok (@raden.ilhamuddin.ribeiro)</a>
                <a href="https://linktr.ee/Ryuga_R_" target="_blank" rel="noopener noreferrer" class="hover:text-pastel-text transition-colors">Instagram</a>
            </div>

            <p class="text-xs text-pastel-muted/80">
                &copy; 2026 Raden Ilhamuddin Ribeiro. Dibuat dengan penuh perhatian.
            </p>
        </div>
    </footer>

    <!-- Script Interaksi Menu Mobile -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const btn = document.getElementById('mobile-menu-btn');
            const menu = document.getElementById('mobile-menu');

            if (btn && menu) {
                btn.addEventListener('click', () => {
                    menu.classList.toggle('hidden');
                });

                // Menutup menu mobile saat salah satu tautan diklik
                const links = menu.querySelectorAll('a');
                links.forEach(link => {
                    link.addEventListener('click', () => {
                        menu.classList.add('hidden');
                    });
                });
            }
        });
    </script>
</body>
</html>
```
