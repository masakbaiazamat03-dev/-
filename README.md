<!DOCTYPE html>
<html lang="kk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Үйлену тойына шақыру — Азамат пен ...</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Cormorant Garamond (Сәнді тақырыптар) және Montserrat (Негізгі мәтін) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500;1,600&family=Montserrat:wght@300;400;500;600&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        cream: '#FAF6F0',
                        sand: '#EFE6D8',
                        latte: '#DFD0BC',
                        caramel: '#B88B58',
                        bronze: '#8C6239',
                        espresso: '#4A3525',
                        darkwood: '#2E1F14',
                    },
                    fontFamily: {
                        serif: ['"Cormorant Garamond"', 'Georgia', 'serif'],
                        sans: ['"Montserrat"', 'sans-serif'],
                    }
                }
            }
        }
    </script>

    <style>
        /* Қазақша ою-өрнек және нәзік анимациялар */
        body {
            background-color: #FAF6F0;
            color: #4A3525;
            overflow-x: hidden;
            scroll-behavior: smooth;
        }

        .ornament-bg {
            background-image: radial-gradient(#B88B58 0.75px, transparent 0.75px), radial-gradient(#B88B58 0.75px, #FAF6F0 0.75px);
            background-size: 32px 32px;
            background-position: 0 0, 16px 16px;
        }

        .gold-gradient {
            background: linear-gradient(135deg, #C99E67 0%, #8C6239 100%);
        }

        .gold-text {
            background: linear-gradient(135deg, #9E7240 0%, #6E4722 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .card-shadow {
            box-shadow: 0 15px 35px -10px rgba(74, 53, 37, 0.1), 0 5px 15px -5px rgba(184, 139, 88, 0.08);
        }

        @keyframes pulse-soft {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        .music-pulse {
            animation: pulse-soft 2s infinite ease-in-out;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-6px); }
        }

        .float-slow {
            animation: float 4s ease-in-out infinite;
        }

        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #FAF6F0;
        }
        ::-webkit-scrollbar-thumb {
            background: #DFD0BC;
            border-radius: 10px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #B88B58;
        }
    </style>
</head>
<body class="font-sans antialiased selection:bg-caramel selection:text-white">

    <!-- Тікелей түпнұсқа аудио файл ойнатқышы (Ешқандай өзгеріссіз) -->
    <audio id="weddingAudio" loop preload="auto">
        <source src="https://lmu.kz/song/kairat-nurtas-asyl-zharym/233531" type="audio/mpeg">
        <source src="Асыл жарым - Kairat Nurtas (Backing Track) (MDX v2 Voc FT).mp3" type="audio/mpeg">
    </audio>
    <input type="file" id="audioFileInput" accept="audio/*" class="hidden" onchange="handleCustomAudioFile(event)">

    <!-- НЕГІЗГІ КОНТЕЙНЕР -->
    <div class="max-w-xl mx-auto min-h-screen bg-cream shadow-2xl border-x border-latte/60 relative overflow-hidden">

        <!-- Жоғарғы сәнді ою-өрнек жиегі -->
        <div class="w-full h-3 gold-gradient"></div>

        <!-- Жоғарғы Музыка Батырмасы -->
        <div class="px-6 pt-4 flex items-center justify-between gap-2">
            <div id="musicTooltip" onclick="triggerAudioUploadIfNeeded()" class="bg-espresso/90 text-cream text-xs px-3.5 py-2 rounded-full shadow-md backdrop-blur-sm transition-opacity duration-500 cursor-pointer truncate">
                🎵 Асыл жарым — Kairat Nurtas (Қосу)
            </div>
            <button id="musicToggleBtn" onclick="toggleOriginalMusic()" aria-label="Музыканы қосу немесе өшіру" class="w-11 h-11 shrink-0 rounded-full gold-gradient text-white shadow-lg flex items-center justify-center border-2 border-cream hover:scale-105 active:scale-95 transition-all cursor-pointer">
                <i id="musicIcon" data-lucide="volume-x" class="w-5 h-5"></i>
            </button>
        </div>

        <!-- 1. БАСТЫ БӨЛІМ (HERO) -->
        <header class="relative pt-6 pb-12 px-6 text-center ornament-bg border-b border-latte/50">
            <!-- Қазақша ою SVG -->
            <div class="flex justify-center mb-4 float-slow">
                <svg class="w-24 h-12 text-caramel" viewBox="0 0 120 60" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <path d="M60 10C48 10 42 22 30 22C18 22 12 12 12 24C12 36 26 42 38 34C46 28 52 20 60 20C68 20 74 28 82 34C94 42 108 36 108 24C108 12 102 22 90 22C78 22 72 10 60 10Z" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"/>
                    <path d="M60 28C54 28 50 36 42 36C34 36 32 46 42 48C50 50 56 42 60 42C64 42 70 50 78 48C88 46 86 36 78 36C70 36 66 28 60 28Z" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
                    <circle cx="60" cy="6" r="2.5" fill="currentColor"/>
                </svg>
            </div>

            <p class="uppercase tracking-[0.25em] text-xs font-semibold text-bronze mb-3">
                Құрметті ағайын-туыс, бауырлар, құда-жекжат!
            </p>

            <h2 class="font-serif italic text-2xl sm:text-3xl text-espresso/90 mb-2">
                Сіздерді балаларымыз
            </h2>

            <!-- Жас жұбайлардың есімі -->
            <div class="my-6 py-6 px-4 bg-white/80 backdrop-blur-sm rounded-3xl border border-latte card-shadow relative">
                <div class="absolute -top-3 left-1/2 -translate-x-1/2 bg-cream px-4 py-0.5 rounded-full border border-latte text-[11px] uppercase tracking-widest text-bronze font-semibold">
                    Үйлену тойы
                </div>
                <h1 class="font-serif text-5xl sm:text-6xl font-bold gold-text tracking-wide leading-tight">
                    Азамат
                </h1>
                <div class="flex items-center justify-center gap-3 my-2">
                    <span class="h-[1px] w-12 bg-caramel/50"></span>
                    <span class="font-serif italic text-2xl text-caramel">пен</span>
                    <span class="h-[1px] w-12 bg-caramel/50"></span>
                </div>
                <h1 class="font-serif text-4xl sm:text-5xl font-bold gold-text tracking-widest leading-tight">
                    ...
                </h1>
            </div>

            <p class="text-sm sm:text-base text-espresso/85 leading-relaxed max-w-md mx-auto font-normal">
                шаңырақ көтеру салтанатына арналған ақ дастарханымыздың қадірлі қонағы болуға шын жүректен шақырамыз!
            </p>
        </header>

        <!-- 2. ТОЙ ИЕЛЕРІ, БАҒДАРЛАМА ЖӘНЕ МЕКЕНЖАЙ БӨЛІМІ -->
        <section class="px-6 py-10 space-y-6">
            <!-- Той иелері -->
            <div class="bg-sand/60 rounded-3xl p-6 text-center border border-latte">
                <span class="inline-block text-xs uppercase tracking-widest text-bronze font-semibold mb-1">
                    Той иелері
                </span>
                <h3 class="font-serif text-3xl sm:text-4xl font-bold text-espresso">
                    Махмуджан — Гүлнұр
                </h3>
                <p class="text-xs text-bronze mt-2">Қуанышымызға ортақ болыңыздар!</p>
            </div>

            <!-- Уақыты мен Орны -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <!-- Күні мен бағдарламасы -->
                <div class="bg-white rounded-3xl p-5 border border-latte card-shadow flex flex-col items-center text-center">
                    <div class="w-11 h-11 rounded-2xl bg-sand flex items-center justify-center text-bronze mb-3">
                        <i data-lucide="calendar-heart" class="w-6 h-6"></i>
                    </div>
                    <span class="text-xs uppercase tracking-wider text-bronze font-semibold">Той күні</span>
                    <p class="font-serif text-2xl font-bold text-espresso mt-1">07.07.2027</p>
                    <div class="mt-2 pt-2 border-t border-latte/60 w-full space-y-1 text-xs text-espresso/90">
                        <p><span class="font-semibold text-bronze">17:00</span> — Беташар рәсімі</p>
                        <p><span class="font-semibold text-bronze">18:00</span> — Үйлену тойы</p>
                    </div>
                </div>

                <!-- Мекенжай: Grand Hall -->
                <div class="bg-white rounded-3xl p-5 border border-latte card-shadow flex flex-col items-center justify-center text-center">
                    <div class="w-11 h-11 rounded-2xl bg-sand flex items-center justify-center text-bronze mb-3">
                        <i data-lucide="map-pin" class="w-6 h-6"></i>
                    </div>
                    <span class="text-xs uppercase tracking-wider text-bronze font-semibold">Мекенжайымыз</span>
                    <p class="font-serif text-2xl font-bold text-espresso mt-1 tracking-wide">Grand Hall</p>
                    <p class="text-xs text-espresso/80 mt-1">Шымкент қаласы, салтанат сарайы</p>
                </div>
            </div>
        </section>

        <!-- 3. ҚОНАҚТАРҒА АРНАЛҒАН ИНТЕРАКТИВТІ АНКЕТА (RSVP & ТОЙАНА) -->
        <section class="px-6 pb-12">
            <div class="bg-white rounded-3xl p-6 sm:p-8 border border-latte card-shadow">
                <div class="text-center mb-6">
                    <span class="inline-block px-3 py-1 rounded-full bg-sand text-bronze text-xs font-semibold tracking-wider uppercase mb-2">
                        Қонақ кәдесі
                    </span>
                    <h2 class="font-serif text-3xl font-bold text-espresso">
                        Тойға қатысуыңызды растаңыз
                    </h2>
                    <p class="text-xs sm:text-sm text-espresso/75 mt-1">
                        Сіздің ақ тілегіңіз бен қатысуыңыз біз үшін үлкен мәртебе
                    </p>
                </div>

                <form id="rsvpForm" onsubmit="handleGuestSubmit(event)" class="space-y-6">
                    <!-- Қонақтың аты-жөні -->
                    <div>
                        <label for="guestName" class="block text-sm font-medium text-espresso mb-2">
                            Есіміңіз кім? (немесе отбасыңыздың аты) <span class="text-caramel">*</span>
                        </label>
                        <input type="text" id="guestName" required placeholder="Мысалы: Арман мен Айгүл"
                            class="w-full px-4 py-3.5 rounded-2xl bg-cream/70 border border-latte text-espresso placeholder-bronze/50 focus:outline-none focus:border-caramel focus:ring-2 focus:ring-caramel/20 transition">
                    </div>

                    <!-- Тойға келесіз бе? -->
                    <div>
                        <label class="block text-sm font-medium text-espresso mb-2.5">
                            Тойға келесіз бе? <span class="text-caramel">*</span>
                        </label>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
                            <label class="cursor-pointer">
                                <input type="radio" name="attendance" value="Жалғыз өзім келемін" class="peer sr-only" checked onchange="toggleToianaSection(true)">
                                <div class="p-3.5 rounded-2xl border border-latte bg-cream/40 text-center peer-checked:bg-espresso peer-checked:text-cream peer-checked:border-espresso transition-all">
                                    <div class="text-lg mb-0.5">😊</div>
                                    <div class="text-xs font-medium">Жалғыз келемін</div>
                                </div>
                            </label>

                            <label class="cursor-pointer">
                                <input type="radio" name="attendance" value="Жұбайыммен келемін" class="peer sr-only" onchange="toggleToianaSection(true)">
                                <div class="p-3.5 rounded-2xl border border-latte bg-cream/40 text-center peer-checked:bg-espresso peer-checked:text-cream peer-checked:border-espresso transition-all">
                                    <div class="text-lg mb-0.5">💑</div>
                                    <div class="text-xs font-medium">Жұбайыммен</div>
                                </div>
                            </label>

                            <label class="cursor-pointer">
                                <input type="radio" name="attendance" value="Өкінішке орай, келе алмаймын" class="peer sr-only" onchange="toggleToianaSection(false)">
                                <div class="p-3.5 rounded-2xl border border-latte bg-cream/40 text-center peer-checked:bg-espresso peer-checked:text-cream peer-checked:border-espresso transition-all">
                                    <div class="text-lg mb-0.5">💐</div>
                                    <div class="text-xs font-medium">Келе алмаймын</div>
                                </div>
                            </label>
                        </div>
                    </div>

                    <!-- Сыпайы Тойана таңдау бөлімі -->
                    <div id="toianaWrapper" class="pt-2 border-t border-latte/60 transition-all duration-300">
                        <div class="bg-sand/40 rounded-2xl p-4 mb-3 border border-latte/60">
                            <p class="text-xs sm:text-sm text-espresso/90 leading-relaxed text-center italic">
                                «Қуанышқа ортақтасып, жас жұбайларға ақ батамен сый-сияпат (тойана) жасаймын десеңіз, шын көңілмен ниетіңізді белгілеңіз ✨»
                            </p>
                        </div>

                        <div class="grid grid-cols-2 sm:grid-cols-3 gap-3" id="toianaOptions">
                            <!-- 20 мың -->
                            <button type="button" onclick="selectToiana(20000, this)" class="toiana-btn group p-3.5 rounded-2xl border-2 border-latte bg-cream/50 hover:border-caramel hover:bg-sand/50 transition-all text-center flex flex-col items-center justify-center cursor-pointer active:scale-95">
                                <span class="text-2xl mb-1 group-hover:scale-110 transition-transform">🌷</span>
                                <span class="font-serif text-xl font-bold text-espresso">20 000 ₸</span>
                                <span class="text-[11px] text-bronze mt-0.5">Ақ ниетпен</span>
                            </button>

                            <!-- 30 мың -->
                            <button type="button" onclick="selectToiana(30000, this)" class="toiana-btn group p-3.5 rounded-2xl border-2 border-latte bg-cream/50 hover:border-caramel hover:bg-sand/50 transition-all text-center flex flex-col items-center justify-center cursor-pointer active:scale-95">
                                <span class="text-2xl mb-1 group-hover:scale-110 transition-transform">🥂</span>
                                <span class="font-serif text-xl font-bold text-espresso">30 000 ₸</span>
                                <span class="text-[11px] text-bronze mt-0.5">Қуанышқа ортақ</span>
                            </button>

                            <!-- 40 мың -->
                            <button type="button" onclick="selectToiana(40000, this)" class="toiana-btn group p-3.5 rounded-2xl border-2 border-latte bg-cream/50 hover:border-caramel hover:bg-sand/50 transition-all text-center flex flex-col items-center justify-center cursor-pointer active:scale-95">
                                <span class="text-2xl mb-1 group-hover:scale-110 transition-transform">✨</span>
                                <span class="font-serif text-xl font-bold text-espresso">40 000 ₸</span>
                                <span class="text-[11px] text-bronze mt-0.5">Шын жүректен</span>
                            </button>

                            <!-- 50 мың -->
                            <button type="button" onclick="selectToiana(50000, this)" class="toiana-btn group p-3.5 rounded-2xl border-2 border-latte bg-cream/50 hover:border-caramel hover:bg-sand/50 transition-all text-center flex flex-col items-center justify-center cursor-pointer active:scale-95">
                                <span class="text-2xl mb-1 group-hover:scale-110 transition-transform">🎁</span>
                                <span class="font-serif text-xl font-bold text-espresso">50 000 ₸</span>
                                <span class="text-[11px] text-bronze mt-0.5">Берекелі сый</span>
                            </button>

                            <!-- 100 мың -->
                            <button type="button" onclick="selectToiana(100000, this)" class="toiana-btn group col-span-2 sm:col-span-2 p-3.5 rounded-2xl border-2 border-latte bg-gradient-to-r from-cream to-sand/70 hover:border-caramel transition-all text-center flex flex-col items-center justify-center cursor-pointer active:scale-95">
                                <span class="text-2xl mb-1 group-hover:scale-110 transition-transform">👑💎</span>
                                <span class="font-serif text-xl font-bold text-espresso">100 000 ₸</span>
                                <span class="text-[11px] text-bronze mt-0.5">Ерекше шашу &amp; Ақ бата</span>
                            </button>
                        </div>
                        <input type="hidden" id="selectedToiana" value="0">
                    </div>

                    <!-- Жылы лебіз / Тілек -->
                    <div>
                        <label for="guestWish" class="block text-sm font-medium text-espresso mb-2">
                            Жас жұбайларға ақ тілегіңіз (қалауыңыз бойынша)
                        </label>
                        <textarea id="guestWish" rows="2" placeholder="Бақытты болыңыздар! Шаңырақтарыңыз биік болсын..."
                            class="w-full px-4 py-3 rounded-2xl bg-cream/70 border border-latte text-espresso placeholder-bronze/50 focus:outline-none focus:border-caramel focus:ring-2 focus:ring-caramel/20 transition"></textarea>
                    </div>

                    <!-- Жіберу батырмасы -->
                    <button type="submit" class="w-full py-4 px-6 rounded-2xl gold-gradient text-white font-semibold text-base shadow-lg hover:opacity-95 active:scale-[0.98] transition-all flex items-center justify-center gap-2 cursor-pointer">
                        <span>Ақ тілекпен растау</span>
                        <i data-lucide="heart" class="w-5 h-5 fill-current"></i>
                    </button>
                </form>

                <!-- Жіберілгеннен кейінгі алғыс хабарламасы -->
                <div id="thankYouCard" class="hidden text-center py-6 space-y-4">
                    <div class="w-16 h-16 rounded-full bg-sand mx-auto flex items-center justify-center text-3xl">
                        🎉
                    </div>
                    <h3 class="font-serif text-3xl font-bold text-espresso">
                        Көп рақмет, <span id="thankYouName" class="text-caramel">Құрметті қонақ</span>!
                    </h3>
                    <p class="text-sm text-espresso/80 max-w-sm mx-auto leading-relaxed">
                        Сіздің жауабыңыз бен ақ ниетіңіз сәтті қабылданды. «Grand Hall» салтанат сарайында күтеміз!
                    </p>
                    <button type="button" onclick="resetForm()" class="mt-2 inline-flex items-center gap-1.5 text-xs font-semibold text-bronze hover:text-espresso underline cursor-pointer">
                        Тағы бір қонақ қосу
                    </button>
                </div>
            </div>
        </section>

        <!-- 4. ТӨМЕНГІ БӨЛІМ (FOOTER) ЖӘНЕ ТОЙ ИЕСІНІҢ ҚҰПИЯ БАТЫРМАСЫ -->
        <footer class="bg-sand/80 border-t border-latte px-6 py-8 text-center">
            <p class="font-serif italic text-xl text-espresso mb-1">
                Ізгі ниетпен: Махмуджан — Гүлнұр
            </p>
            <p class="text-xs text-bronze mb-3">
                Шымкент • Grand Hall • 07.07.2027
            </p>
            <p class="text-[11px] mb-5">
                <a href="https://lmu.kz/song/kairat-nurtas-asyl-zharym/233531" target="_blank" rel="noopener noreferrer" class="underline text-bronze hover:text-espresso transition">
                    🎵 Әнді lmu.kz бетінен ашу
                </a>
            </p>

            <!-- Тек той иесіне арналған құпия панельді ашу батырмасы -->
            <button onclick="openAdminModal()" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-full bg-cream/80 border border-latte text-[11px] text-bronze/80 hover:text-espresso hover:border-caramel transition cursor-pointer">
                <i data-lucide="lock" class="w-3 h-3"></i>
                <span>Той иесіне арналған есеп (Құпия)</span>
            </button>
        </footer>
    </div>

    <!-- ===================================================================== -->
    <!-- ТОЙ ИЕСІНЕ АРНАЛҒАН ҚҰПИЯ МОДАЛДЫ ТЕРЕЗЕ (ТЕК СІЗГЕ ҒАНА КӨРІНЕДІ) -->
    <!-- ===================================================================== -->
    <div id="adminModal" class="fixed inset-0 z-50 hidden bg-darkwood/70 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-cream w-full max-w-md rounded-3xl border border-caramel/50 shadow-2xl overflow-hidden">
            <!-- Модал тақырыбы -->
            <div class="gold-gradient px-6 py-4 flex items-center justify-between text-white">
                <div class="flex items-center gap-2">
                    <i data-lucide="shield-check" class="w-5 h-5"></i>
                    <h3 class="font-serif text-xl font-bold">Той иесінің құпия кабинеті</h3>
                </div>
                <button onclick="closeAdminModal()" class="p-1 rounded-full hover:bg-white/20 transition cursor-pointer">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <!-- 1. Құпия сөз енгізу бөлімі -->
            <div id="adminLoginSection" class="p-6 space-y-4">
                <p class="text-sm text-espresso/85">
                    Жалпы жиналған тойана сомасы мен қонақтар тізімін көру үшін құпия кодты енгізіңіз:
                </p>
                <div>
                    <input type="password" id="adminPinInput" placeholder="Құпия код (Мысалы: 7777)"
                        class="w-full px-4 py-3 rounded-2xl bg-white border border-latte text-center text-lg tracking-widest font-bold text-espresso focus:outline-none focus:border-caramel">
                    <p id="pinErrorMsg" class="hidden text-xs text-red-600 text-center mt-2">
                        Құпия код қате! Әдепкі код: <b>7777</b>
                    </p>
                </div>
                <button onclick="verifyAdminPin()" class="w-full py-3 rounded-2xl bg-espresso text-cream font-semibold hover:bg-darkwood transition cursor-pointer">
                    Кіру
                </button>
                <p class="text-[11px] text-center text-bronze">
                    * Ескерту: Сіз үшін сынақ құпия коды — <b>7777</b>
                </p>
            </div>

            <!-- 2. Есеп және Қонақтар тізімі (Құпия код дұрыс болғанда ашылады) -->
            <div id="adminDashboardSection" class="hidden p-6 max-h-[80vh] overflow-y-auto space-y-5">
                <!-- Жалпы сома карточкасы -->
                <div class="bg-espresso text-cream rounded-2xl p-5 text-center shadow-inner relative overflow-hidden">
                    <span class="text-xs uppercase tracking-widest text-latte block mb-1">
                        Жалпы күтілетін тойана сомасы
                    </span>
                    <div id="totalAmountDisplay" class="font-serif text-4xl font-bold text-caramel">
                        0 ₸
                    </div>
                    <div class="mt-3 pt-3 border-t border-white/10 flex justify-around text-xs text-sand">
                        <span>Келетін қонақ: <b id="comingCountDisplay" class="text-white">0</b></span>
                        <span>Жауап берген: <b id="totalGuestsDisplay" class="text-white">0</b></span>
                    </div>
                </div>

                <!-- Қонақтар тізімі -->
                <div>
                    <h4 class="text-xs uppercase tracking-wider font-bold text-bronze mb-3">
                        Қонақтар мен тойана тізімі:
                    </h4>
                    <div id="guestListContainer" class="space-y-2.5 max-h-60 overflow-y-auto pr-1">
                        <!-- JS арқылы толтырылады -->
                    </div>
                </div>

                <div class="pt-2 flex justify-between items-center border-t border-latte">
                    <button onclick="logoutAdmin()" class="text-xs text-bronze hover:text-espresso underline cursor-pointer">
                        Шығу (Құлыптау)
                    </button>
                    <button onclick="closeAdminModal()" class="px-5 py-2 rounded-xl bg-sand text-espresso text-xs font-semibold hover:bg-latte transition cursor-pointer">
                        Жабу
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- ХАБАРЛАМА (TOAST MESSAGE) -->
    <div id="toastNotification" class="fixed top-5 left-1/2 -translate-x-1/2 z-50 hidden bg-espresso text-cream px-5 py-3 rounded-full shadow-xl text-xs font-medium border border-caramel/40">
        Хабарлама
    </div>

    <!-- JAVASCRIPT ЛОГИКАСЫ -->
    <script>
        // Иконкаларды іске қосу
        lucide.createIcons();

        // ==========================================
        // 1. ТҮПНҰСҚА АУДИО ФАЙЛДЫ ОЙНАТУ (ЕШ ӨЗГЕРІССІЗ)
        // ==========================================
        const MUSIC_STREAM_URL = 'https://lmu.kz/song/kairat-nurtas-asyl-zharym/233531';
        let isMusicPlaying = false;
        let audioLoadFailed = false;
        const weddingAudio = document.getElementById('weddingAudio');
        weddingAudio.src = MUSIC_STREAM_URL;
        weddingAudio.addEventListener('error', () => {
            audioLoadFailed = true;
        });

        function updateMusicUI(playing) {
            const btn = document.getElementById('musicToggleBtn');
            const icon = document.getElementById('musicIcon');
            const tooltip = document.getElementById('musicTooltip');

            if (playing) {
                btn.classList.add('music-pulse');
                icon.setAttribute('data-lucide', 'volume-2');
                tooltip.textContent = "🎶 Асыл жарым — Kairat Nurtas (Ойнап тұр)";
            } else {
                btn.classList.remove('music-pulse');
                icon.setAttribute('data-lucide', 'volume-x');
                tooltip.textContent = audioLoadFailed
                    ? "📂 Аудио файлды таңдау үшін басыңыз"
                    : "🎵 Асыл жарым — Kairat Nurtas (Қосу)";
            }
            lucide.createIcons();
        }

        function toggleOriginalMusic() {
            if (!isMusicPlaying) {
                weddingAudio.play().then(() => {
                    isMusicPlaying = true;
                    audioLoadFailed = false;
                    updateMusicUI(true);
                }).catch(() => {
                    // Егер браузер қауіпсіздік шектеуіне байланысты файл жолын оқи алмаса,
                    // қолданушыға сол MP3 файлды бір рет таңдау терезесін ашады
                    audioLoadFailed = true;
                    updateMusicUI(false);
                    showToast("Сілтеме бетін ашып көріңіз немесе құрылғыңыздағы MP3 файлын таңдаңыз 🎵");
                });
            } else {
                weddingAudio.pause();
                isMusicPlaying = false;
                updateMusicUI(false);
            }
        }

        function triggerAudioUploadIfNeeded() {
            if (audioLoadFailed) {
                document.getElementById('audioFileInput').click();
            } else {
                toggleOriginalMusic();
            }
        }

        function handleCustomAudioFile(event) {
            const file = event.target.files[0];
            if (!file) return;
            const fileUrl = URL.createObjectURL(file);
            weddingAudio.src = fileUrl;
            audioLoadFailed = false;
            weddingAudio.play().then(() => {
                isMusicPlaying = true;
                updateMusicUI(true);
                showToast(`«${file.name}» қосылды 🎶`);
            }).catch(() => {
                isMusicPlaying = false;
                updateMusicUI(false);
                showToast("Аудио файлды ойнату мүмкін болмады");
            });
        }

        // Сілтеме ашылғанда және код жүктелгенде музыканы бірден қосуға тырысу
        function attemptAutoPlayMusic() {
            if (isMusicPlaying) return;
            weddingAudio.play().then(() => {
                isMusicPlaying = true;
                audioLoadFailed = false;
                updateMusicUI(true);
            }).catch(() => {
                // Браузер автоойнатуды шектесе, бірінші әрекетте немесе рұқсат берілгенде қосылады
            });
        }

        weddingAudio.addEventListener('playing', () => {
            isMusicPlaying = true;
            audioLoadFailed = false;
            updateMusicUI(true);
        });

        weddingAudio.addEventListener('canplaythrough', () => {
            attemptAutoPlayMusic();
        });

        window.addEventListener('DOMContentLoaded', () => {
            weddingAudio.load();
            attemptAutoPlayMusic();
        });

        window.addEventListener('load', () => {
            attemptAutoPlayMusic();
        });

        ['pointerdown', 'touchstart', 'keydown'].forEach(eventName => {
            document.addEventListener(eventName, function onFirstInteraction(e) {
                if (e.target && (e.target.closest('#musicToggleBtn') || e.target.closest('#musicTooltip') || e.target.closest('#audioFileInput'))) {
                    return;
                }
                if (!isMusicPlaying) {
                    attemptAutoPlayMusic();
                }
                document.removeEventListener(eventName, onFirstInteraction);
            }, { once: true });
        });

        // ==========================================
        // 2. ҚОНАҚТАР МЕН ТОЙАНА ЛОГИКАСЫ (RSVP & ADMIN)
        // ==========================================
        const STORAGE_KEY = 'azamat_wedding_guests_2027';
        const ADMIN_PIN = '7777';

        function getGuestsData() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                return raw ? JSON.parse(raw) : [];
            } catch (e) {
                return [];
            }
        }

        function saveGuestsData(list) {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(list));
            } catch (e) {
                showToast("Сақтау кезінде қате шықты");
            }
        }

        function toggleToianaSection(show) {
            const wrapper = document.getElementById('toianaWrapper');
            if (show) {
                wrapper.classList.remove('opacity-40', 'pointer-events-none');
            } else {
                wrapper.classList.add('opacity-40', 'pointer-events-none');
                selectToiana(0, null);
            }
        }

        function selectToiana(amount, btnElement) {
            document.getElementById('selectedToiana').value = amount;
            const allBtns = document.querySelectorAll('.toiana-btn');
            allBtns.forEach(btn => {
                btn.classList.remove('border-caramel', 'bg-sand', 'ring-2', 'ring-caramel/30');
                btn.classList.add('border-latte');
            });

            if (btnElement) {
                btnElement.classList.remove('border-latte');
                btnElement.classList.add('border-caramel', 'bg-sand', 'ring-2', 'ring-caramel/30');
            }
        }

        function handleGuestSubmit(event) {
            event.preventDefault();
            const nameInput = document.getElementById('guestName').value.trim();
            if (!nameInput) return;

            const attendance = document.querySelector('input[name="attendance"]:checked').value;
            const toianaAmount = parseInt(document.getElementById('selectedToiana').value, 10) || 0;
            const wish = document.getElementById('guestWish').value.trim();

            const guests = getGuestsData();
            guests.unshift({
                id: Date.now(),
                name: nameInput,
                attendance: attendance,
                toiana: toianaAmount,
                wish: wish,
                date: new Date().toLocaleDateString('kk-KZ')
            });
            saveGuestsData(guests);

            document.getElementById('thankYouName').textContent = nameInput;
            document.getElementById('rsvpForm').classList.add('hidden');
            document.getElementById('thankYouCard').classList.remove('hidden');
            showToast("Жауабыңыз бен ақ тілегіңіз сақталды! ✨");
        }

        function resetForm() {
            document.getElementById('rsvpForm').reset();
            selectToiana(0, null);
            toggleToianaSection(true);
            document.getElementById('thankYouCard').classList.add('hidden');
            document.getElementById('rsvpForm').classList.remove('hidden');
        }

        // Құпия кабинет (Той иесіне ғана көрінетін есеп)
        function openAdminModal() {
            document.getElementById('adminModal').classList.remove('hidden');
            document.getElementById('adminPinInput').value = '';
            document.getElementById('pinErrorMsg').classList.add('hidden');
        }

        function closeAdminModal() {
            document.getElementById('adminModal').classList.add('hidden');
        }

        function verifyAdminPin() {
            const entered = document.getElementById('adminPinInput').value.trim();
            if (entered === ADMIN_PIN) {
                document.getElementById('pinErrorMsg').classList.add('hidden');
                document.getElementById('adminLoginSection').classList.add('hidden');
                document.getElementById('adminDashboardSection').classList.remove('hidden');
                renderAdminStats();
            } else {
                document.getElementById('pinErrorMsg').classList.remove('hidden');
            }
        }

        function logoutAdmin() {
            document.getElementById('adminDashboardSection').classList.add('hidden');
            document.getElementById('adminLoginSection').classList.remove('hidden');
            document.getElementById('adminPinInput').value = '';
        }

        function renderAdminStats() {
            const guests = getGuestsData();
            let totalSum = 0;
            let comingCount = 0;

            guests.forEach(g => {
                totalSum += (g.toiana || 0);
                if (g.attendance && !g.attendance.includes('келе алмаймын')) {
                    comingCount++;
                }
            });

            document.getElementById('totalAmountDisplay').textContent = totalSum.toLocaleString('ru-RU') + ' ₸';
            document.getElementById('comingCountDisplay').textContent = comingCount;
            document.getElementById('totalGuestsDisplay').textContent = guests.length;

            const container = document.getElementById('guestListContainer');
            if (guests.length === 0) {
                container.innerHTML = `<p class="text-xs text-center text-bronze py-4">Әзірге жауап берген қонақтар жоқ.</p>`;
                return;
            }

            container.innerHTML = guests.map(g => `
                <div class="bg-white rounded-2xl p-3.5 border border-latte flex items-center justify-between gap-2">
                    <div>
                        <div class="font-semibold text-sm text-espresso">${escapeHtml(g.name)}</div>
                        <div class="text-[11px] text-bronze">${escapeHtml(g.attendance)}</div>
                        ${g.wish ? `<div class="text-[11px] italic text-espresso/75 mt-1">«${escapeHtml(g.wish)}»</div>` : ''}
                    </div>
                    <div class="text-right shrink-0">
                        <span class="inline-block px-2.5 py-1 rounded-xl bg-sand font-serif font-bold text-sm text-espresso">
                            ${g.toiana > 0 ? g.toiana.toLocaleString('ru-RU') + ' ₸' : 'Белгіленбеген'}
                        </span>
                    </div>
                </div>
            `).join('');
        }

        // Қосымша көмекші функциялар
        function showToast(msg) {
            const toast = document.getElementById('toastNotification');
            toast.textContent = msg;
            toast.classList.remove('hidden');
            setTimeout(() => {
                toast.classList.add('hidden');
            }, 3000);
        }

        function escapeHtml(text) {
            const div = document.createElement('div');
            div.textContent = text;
            return div.innerHTML;
        }
    </script>
</body>
</html>
