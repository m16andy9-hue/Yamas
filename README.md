```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Amanda y Yamir | Para Siempre</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Tipografía cursiva elegante y serif moderna -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;0,700;1,400;1,600&family=Great+Vibes&family=Montserrat:wght@300;400;500;600&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        cream: '#FFF9F5',
                        blush: '#FCE4EC',
                        roseSoft: '#F48FB1',
                        roseDeep: '#C2185B',
                        goldSoft: '#D4AF37',
                        goldLight: '#F3E5AB',
                        ink: '#4A3B3C'
                    },
                    fontFamily: {
                        script: ['"Great Vibes"', 'cursive'],
                        serif: ['"Cormorant Garamond"', 'serif'],
                        sans: ['"Montserrat"', 'sans-serif']
                    }
                }
            }
        }
    </script>
    <style>
        html {
            scroll-behavior: smooth;
        }
        body {
            background: linear-gradient(135deg, #FFF9F5 0%, #FCE4EC 50%, #FFF3E0 100%);
            color: #4A3B3C;
            overflow-x: hidden;
        }

        /* Animación de corazones flotantes en el fondo */
        .floating-hearts-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .heart-particle {
            position: absolute;
            bottom: -40px;
            opacity: 0;
            animation: floatUp linear infinite;
            user-select: none;
        }

        @keyframes floatUp {
            0% {
                transform: translateY(0) scale(0.8) rotate(0deg);
                opacity: 0;
            }
            15% {
                opacity: 0.5;
            }
            85% {
                opacity: 0.4;
            }
            100% {
                transform: translateY(-110vh) scale(1.2) rotate(25deg);
                opacity: 0;
            }
        }

        /* Brillo dorado suave en el título */
        .gold-shimmer {
            background: linear-gradient(90deg, #B8860B, #D4AF37, #F3E5AB, #D4AF37, #B8860B);
            background-size: 200% auto;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: shimmer 5s linear infinite;
        }

        @keyframes shimmer {
            to {
                background-position: 200% center;
            }
        }

        /* Estilo de boleto perforado */
        .ticket-card {
            position: relative;
            background: linear-gradient(135deg, #1f1b1d 0%, #2d2226 100%);
            border: 1px solid rgba(212, 175, 55, 0.4);
        }
        .ticket-notch-left, .ticket-notch-right {
            position: absolute;
            top: 50%;
            width: 24px;
            height: 24px;
            background-color: #FCE8EF;
            border-radius: 9999px;
            transform: translateY(-50%);
            z-index: 10;
        }
        .ticket-notch-left { left: -12px; }
        .ticket-notch-right { right: -12px; }

        /* Barra de progreso del reproductor */
        .progress-track {
            background: rgba(212, 175, 55, 0.2);
        }
        .progress-fill {
            background: linear-gradient(90deg, #F48FB1, #D4AF37);
            transition: width 0.2s linear;
        }

        /* Confeti de corazones al hacer clic */
        .burst-heart {
            position: fixed;
            pointer-events: none;
            z-index: 9999;
            font-size: 24px;
            animation: burstFall 3.2s cubic-bezier(0.25, 0.46, 0.45, 0.94) forwards;
        }

        @keyframes burstFall {
            0% {
                transform: translate(0, 0) scale(0.5) rotate(0deg);
                opacity: 1;
            }
            100% {
                transform: translate(var(--tx), var(--ty)) scale(1.3) rotate(var(--rot));
                opacity: 0;
            }
        }

        /* Glassmorphism cálido */
        .glass-card {
            background: rgba(255, 255, 255, 0.72);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(212, 175, 55, 0.25);
        }

        /* Animación de disco / nota girando */
        .spin-slow {
            animation: spin 10s linear infinite;
        }
        .paused {
            animation-play-state: paused;
        }
        @keyframes spin {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
    </style>
</head>
<body class="antialiased selection:bg-blush selection:text-roseDeep">

    <!-- Fondo de corazones flotantes -->
    <div id="floating-hearts-bg" class="floating-hearts-bg" aria-hidden="true"></div>

    <!-- Contenido Principal -->
    <main class="relative z-10 w-full max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 pb-20">

        <!-- 1. PORTADA / HERO -->
        <section class="min-h-screen flex flex-col items-center justify-center text-center py-12">
            <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white/70 border border-goldSoft/40 shadow-sm mb-6">
                <span class="text-roseDeep text-sm">♥</span>
                <span class="font-sans text-xs tracking-[0.2em] uppercase text-ink/80 font-medium">Nuestra Historia Eterna</span>
                <span class="text-roseDeep text-sm">♥</span>
            </div>

            <h1 class="font-script text-6xl sm:text-7xl md:text-8xl lg:text-9xl gold-shimmer leading-tight drop-shadow-sm mb-4">
                Amanda &amp; Yamir
            </h1>

            <p class="font-serif italic text-xl sm:text-2xl md:text-3xl text-ink/90 max-w-2xl mx-auto leading-relaxed mb-10 px-2">
                “En un universo lleno de casualidades, coincidir contigo y elegirnos cada día es mi historia favorita.”
            </p>

            <div class="flex flex-col sm:flex-row items-center gap-4">
                <button onclick="openLetterModal()" class="w-full sm:w-auto px-8 py-4 rounded-full bg-gradient-to-r from-roseDeep to-pink-500 text-white font-sans text-sm tracking-widest uppercase font-medium shadow-lg shadow-pink-300/50 hover:shadow-xl hover:-translate-y-0.5 transition-all duration-300 flex items-center justify-center gap-2">
                    <span>💌</span>
                    <span>Abrir mi carta para ti</span>
                </button>
                <a href="#musica" class="w-full sm:w-auto px-8 py-4 rounded-full bg-white/80 text-ink border border-goldSoft/50 font-sans text-sm tracking-widest uppercase font-medium shadow-sm hover:bg-white hover:-translate-y-0.5 transition-all duration-300">
                    Deslizar ↓
                </a>
            </div>

            <div class="mt-16 animate-bounce text-goldSoft/80">
                <svg class="w-6 h-6 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M19 14l-7 7m0 0l-7-7m7 7V3"></path>
                </svg>
            </div>
        </section>

        <!-- 2. REPRODUCTOR DE MÚSICA ROMÁNTICO (Web Audio API) -->
        <section id="musica" class="py-16 scroll-mt-8">
            <div class="text-center mb-10">
                <span class="font-sans text-xs tracking-[0.25em] uppercase text-goldSoft font-semibold">Melodía Dedicada</span>
                <h2 class="font-script text-5xl sm:text-6xl text-roseDeep mt-2">Nuestra Canción</h2>
                <div class="w-24 h-0.5 bg-gradient-to-r from-transparent via-goldSoft to-transparent mx-auto mt-3"></div>
            </div>

            <div class="glass-card rounded-3xl p-6 sm:p-10 shadow-xl max-w-3xl mx-auto">
                <div class="flex flex-col md:flex-row items-center gap-8">
                    <!-- Disco / Vinilo estilizado -->
                    <div class="relative flex-shrink-0">
                        <div id="vinyl-disc" class="w-40 h-40 sm:w-44 sm:h-44 rounded-full bg-gradient-to-tr from-[#2d1e24] via-[#4a2e38] to-[#1a1114] shadow-2xl flex items-center justify-center border-4 border-goldSoft/40 spin-slow paused">
                            <div class="w-32 h-32 rounded-full border border-white/10 flex items-center justify-center">
                                <div class="w-16 h-16 rounded-full bg-gradient-to-br from-roseSoft to-goldSoft flex items-center justify-center shadow-inner">
                                    <span class="text-white text-2xl">♪</span>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Controles y detalles -->
                    <div class="w-full text-center md:text-left">
                        <p class="font-sans text-xs uppercase tracking-widest text-goldSoft font-semibold mb-1">Caja Musical Original</p>
                        <h3 class="font-serif text-3xl font-bold text-ink">Vals para Amanda &amp; Yamir</h3>
                        <p class="font-sans text-sm text-ink/70 mt-1 mb-6">Compuesta en tiempo real • Piano &amp; Caja Musical</p>

                        <!-- Barra de progreso -->
                        <div class="w-full h-2 rounded-full progress-track overflow-hidden mb-2">
                            <div id="progress-fill" class="h-full progress-fill w-0 rounded-full"></div>
                        </div>
                        <div class="flex justify-between font-sans text-xs text-ink/60 mb-6">
                            <span id="current-time">0:00</span>
                            <span id="total-time">0:48</span>
                        </div>

                        <!-- Botones -->
                        <div class="flex items-center justify-center md:justify-start gap-4">
                            <button id="play-pause-btn" onclick="toggleMusic()" class="px-7 py-3 rounded-full bg-gradient-to-r from-roseDeep to-pink-500 text-white font-sans text-sm font-medium shadow-md hover:shadow-lg transition-all flex items-center gap-2">
                                <span id="play-icon">▶</span>
                                <span id="play-text">Reproducir Melodía</span>
                            </button>
                            <button onclick="restartMusic()" class="p-3 rounded-full bg-white/80 border border-goldSoft/40 text-ink hover:bg-white transition-all" title="Reiniciar">
                                ↺
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Letra dedicada -->
                <div class="mt-8 pt-6 border-t border-goldSoft/20 text-center">
                    <p class="font-sans text-xs uppercase tracking-widest text-goldSoft font-semibold mb-3">Letra dedicada</p>
                    <p class="font-serif italic text-lg sm:text-xl text-ink/85 leading-relaxed">
                        “Si el tiempo se detiene al mirarte,<br>
                        si el mundo se vuelve pequeño en tu abrazo,<br>
                        es porque en tu sonrisa encontré mi hogar,<br>
                        y en tus manos, el lugar donde siempre quiero estar.”
                    </p>
                </div>
            </div>
        </section>

        <!-- 3. SECCIÓN DE POEMAS DE AMOR -->
        <section id="poemas" class="py-16">
            <div class="text-center mb-12">
                <span class="font-sans text-xs tracking-[0.25em] uppercase text-goldSoft font-semibold">Versos del Corazón</span>
                <h2 class="font-script text-5xl sm:text-6xl text-roseDeep mt-2">Poemas de Amor</h2>
                <div class="w-24 h-0.5 bg-gradient-to-r from-transparent via-goldSoft to-transparent mx-auto mt-3"></div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <!-- Poema 1 -->
                <article class="glass-card rounded-3xl p-7 shadow-lg hover:-translate-y-1 transition-transform duration-300 flex flex-col justify-between">
                    <div>
                        <div class="text-goldSoft text-2xl mb-3">✦</div>
                        <h3 class="font-serif text-2xl font-bold text-roseDeep mb-4">Tu Luz</h3>
                        <p class="font-serif italic text-lg text-ink/90 leading-relaxed">
                            No sé qué estrella me guio hasta ti,<br>
                            ni en qué instante el destino nos cruzó,<br>
                            solo sé que desde que te vi,<br>
                            cada día tiene un brillo mejor.
                        </p>
                    </div>
                    <p class="font-sans text-[11px] uppercase tracking-widest text-goldSoft mt-6">— Con todo mi amor</p>
                </article>

                <!-- Poema 2 -->
                <article class="glass-card rounded-3xl p-7 shadow-lg hover:-translate-y-1 transition-transform duration-300 flex flex-col justify-between">
                    <div>
                        <div class="text-goldSoft text-2xl mb-3">✦</div>
                        <h3 class="font-serif text-2xl font-bold text-roseDeep mb-4">Dos Almas</h3>
                        <p class="font-serif italic text-lg text-ink/90 leading-relaxed">
                            Amanda y Yamir, dos nombres en un latido,<br>
                            una promesa que el tiempo no borrará,<br>
                            porque cuando el amor es verdadero y vivido,<br>
                            hasta el silencio sabe a eternidad.
                        </p>
                    </div>
                    <p class="font-sans text-[11px] uppercase tracking-widest text-goldSoft mt-6">— Para siempre</p>
                </article>

                <!-- Poema 3 -->
                <article class="glass-card rounded-3xl p-7 shadow-lg hover:-translate-y-1 transition-transform duration-300 flex flex-col justify-between">
                    <div>
                        <div class="text-goldSoft text-2xl mb-3">✦</div>
                        <h3 class="font-serif text-2xl font-bold text-roseDeep mb-4">Nuestro Lugar</h3>
                        <p class="font-serif italic text-lg text-ink/90 leading-relaxed">
                            No importa si es una sala de cine oscura,<br>
                            o un paseo bajo la lluvia al caminar,<br>
                            contigo cualquier momento es aventura,<br>
                            y a tu lado siempre quiero regresar.
                        </p>
                    </div>
                    <p class="font-sans text-[11px] uppercase tracking-widest text-goldSoft mt-6">— Tuyo siempre</p>
                </article>
            </div>
        </section>

        <!-- 4. FRASES QUE NOS DEFINEN -->
        <section id="frases" class="py-16">
            <div class="text-center mb-12">
                <span class="font-sans text-xs tracking-[0.25em] uppercase text-goldSoft font-semibold">Pequeñas Verdades</span>
                <h2 class="font-script text-5xl sm:text-6xl text-roseDeep mt-2">Frases que nos definen</h2>
                <div class="w-24 h-0.5 bg-gradient-to-r from-transparent via-goldSoft to-transparent mx-auto mt-3"></div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 max-w-4xl mx-auto">
                <div class="glass-card rounded-2xl p-6 shadow-md border-l-4 border-roseSoft">
                    <p class="font-serif text-xl italic text-ink">“Tú eres mi coincidencia favorita en todo el universo.”</p>
                </div>
                <div class="glass-card rounded-2xl p-6 shadow-md border-l-4 border-goldSoft">
                    <p class="font-serif text-xl italic text-ink">“Donde sea, cuando sea, pero siempre de tu mano.”</p>
                </div>
                <div class="glass-card rounded-2xl p-6 shadow-md border-l-4 border-goldSoft">
                    <p class="font-serif text-xl italic text-ink">“Me encanta la persona que soy cuando estoy contigo.”</p>
                </div>
                <div class="glass-card rounded-2xl p-6 shadow-md border-l-4 border-roseSoft">
                    <p class="font-serif text-xl italic text-ink">“Si tuviera que volver a elegir, te elegiría mil veces más.”</p>
                </div>
            </div>
        </section>

        <!-- 5. BOLETO ESPECIAL DE NUESTRO AMOR -->
        <section id="boleto" class="py-16">
            <div class="text-center mb-10">
                <span class="font-sans text-xs tracking-[0.25em] uppercase text-goldSoft font-semibold">Nuestra Próxima Cita</span>
                <h2 class="font-script text-5xl sm:text-6xl text-roseDeep mt-2">Boleto Especial</h2>
                <div class="w-24 h-0.5 bg-gradient-to-r from-transparent via-goldSoft to-transparent mx-auto mt-3"></div>
            </div>

            <div class="max-w-2xl mx-auto px-2">
                <div class="ticket-card rounded-3xl p-6 sm:p-8 text-white shadow-2xl overflow-hidden">
                    <div class="ticket-notch-left hidden sm:block"></div>
                    <div class="ticket-notch-right hidden sm:block"></div>

                    <div class="flex flex-col sm:flex-row items-center justify-between gap-6">
                        <div class="text-center sm:text-left flex-1">
                            <div class="inline-block px-3 py-1 rounded-full bg-goldSoft/20 border border-goldSoft/50 text-goldLight font-sans text-[10px] tracking-[0.2em] uppercase mb-3">
                                Pase Dorado de Amor
                            </div>
                            <h3 class="font-script text-4xl sm:text-5xl text-goldLight mb-1">Amanda &amp; Yamir</h3>
                            <p class="font-serif italic text-pink-200 text-lg mb-5">Cinépolis Viaducto • Función Especial</p>

                            <div class="grid grid-cols-2 gap-4 text-left border-t border-white/15 pt-4">
                                <div>
                                    <span class="block font-sans text-[10px] uppercase tracking-widest text-goldLight/70">Fecha</span>
                                    <span class="font-sans text-sm sm:text-base font-semibold text-white">02 Enero 2027</span>
                                </div>
                                <div>
                                    <span class="block font-sans text-[10px] uppercase tracking-widest text-goldLight/70">Hora</span>
                                    <span class="font-sans text-sm sm:text-base font-semibold text-white">15:00 hrs</span>
                                </div>
                                <div class="col-span-2">
                                    <span class="block font-sans text-[10px] uppercase tracking-widest text-goldLight/70">Asientos Reservados</span>
                                    <span class="font-sans text-base sm:text-lg font-bold text-roseSoft">J-12 &amp; J-13</span>
                                </div>
                            </div>
                        </div>

                        <!-- Separador punteado -->
                        <div class="w-full h-px sm:w-px sm:h-40 border-t sm:border-t-0 sm:border-l border-dashed border-goldSoft/40"></div>

                        <!-- Talón del boleto -->
                        <div class="flex flex-col items-center justify-center text-center min-w-[120px]">
                            <div class="w-16 h-16 rounded-full bg-gradient-to-br from-roseSoft/30 to-goldSoft/30 border border-goldSoft/50 flex items-center justify-center mb-3">
                                <span class="text-3xl">🎟️</span>
                            </div>
                            <p class="font-sans text-[11px] uppercase tracking-widest text-goldLight font-semibold">Válido Para</p>
                            <p class="font-serif italic text-base text-pink-100">Una vida juntos</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 6. BOTÓN INTERACTIVO: LLUVIA DE CORAZONES Y MENSAJE SECRETO -->
        <section class="py-12 text-center">
            <div class="glass-card rounded-3xl p-8 sm:p-10 max-w-2xl mx-auto shadow-xl">
                <h3 class="font-serif text-3xl font-bold text-ink mb-3">Tengo un secreto para ti…</h3>
                <p class="font-sans text-sm text-ink/75 mb-7">Presiona el botón para liberar una lluvia de corazones y leer una nota especial.</p>
                
                <button onclick="triggerHeartRainAndSecret()" class="px-8 py-4 rounded-full bg-gradient-to-r from-goldSoft via-amber-400 to-goldSoft text-white font-sans text-sm tracking-widest uppercase font-semibold shadow-lg shadow-amber-200 hover:shadow-xl hover:scale-105 transition-all duration-300">
                    ✨ Lluvia de corazones y mensaje secreto ✨
                </button>

                <!-- Nota secreta desplegable -->
                <div id="secret-note" class="hidden mt-8 p-6 rounded-2xl bg-gradient-to-br from-white to-blush/60 border border-goldSoft/40 shadow-inner transition-all duration-500">
                    <p class="font-script text-4xl text-roseDeep mb-2">Te amo infinitamente</p>
                    <p class="font-serif italic text-xl text-ink leading-relaxed">
                        “Gracias por ser mi paz, mi risa y mi mejor aventura. Estoy contando los días para ver esa película a tu lado en nuestros asientos J-12 y J-13… y para seguir coleccionando momentos contigo toda la vida.”
                    </p>
                </div>
            </div>
        </section>

        <!-- Footer -->
        <footer class="text-center pt-10 pb-6 border-t border-goldSoft/20 mt-10">
            <p class="font-script text-3xl text-roseDeep">Amanda &amp; Yamir</p>
            <p class="font-sans text-xs tracking-widest uppercase text-ink/60 mt-2">Hecho con amor • 2027 y para siempre ♥</p>
        </footer>
    </main>

    <!-- MODAL DE LA CARTA DE AMOR -->
    <div id="letter-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/50 backdrop-blur-sm">
        <div class="bg-[#FFFDF9] rounded-3xl max-w-lg w-full p-7 sm:p-9 shadow-2xl border-2 border-goldSoft/40 relative transform transition-all">
            <button onclick="closeLetterModal()" class="absolute top-4 right-5 text-ink/50 hover:text-roseDeep text-2xl font-bold transition-colors" aria-label="Cerrar carta">×</button>
            
            <div class="text-center mb-5">
                <span class="text-3xl">💌</span>
                <h3 class="font-script text-4xl sm:text-5xl text-roseDeep mt-1">Para ti, mi amor</h3>
                <div class="w-16 h-0.5 bg-goldSoft/60 mx-auto mt-2"></div>
            </div>

            <div class="font-serif text-lg sm:text-xl text-ink/90 leading-relaxed space-y-4 text-justify">
                <p>
                    Si escaneaste este código, es porque quería recordarte lo especial que eres para mí en este preciso instante.
                </p>
                <p>
                    Cada día a tu lado se convierte en un recuerdo que guardo con todo mi corazón. Me fascina tu forma de sonreír, tu manera de ver el mundo y cómo haces que hasta lo más sencillo se sienta mágico.
                </p>
                <p class="italic text-roseDeep font-semibold text-center pt-2">
                    Gracias por existir y por compartir tu vida conmigo.
                </p>
            </div>

            <div class="mt-7 text-center">
                <button onclick="closeLetterModal(); launchHearts(25);" class="px-6 py-2.5 rounded-full bg-roseDeep text-white font-sans text-xs tracking-widest uppercase font-medium hover:bg-pink-700 transition-colors">
                    Guardar en mi corazón ♥
                </button>
            </div>
        </div>
    </div>

    <script>
        /* ==========================================
           1. CORAZONES FLOTANTES DE FONDO
        ========================================== */
        function createBackgroundHearts() {
            const container = document.getElementById('floating-hearts-bg');
            const symbols = ['♥', '♡', '✦', '❤'];
            const colors = ['#F48FB1', '#D4AF37', '#F8BBD0', '#E57373'];
            const count = 20;

            for (let i = 0; i < count; i++) {
                const heart = document.createElement('span');
                heart.className = 'heart-particle';
                heart.textContent = symbols[Math.floor(Math.random() * symbols.length)];
                heart.style.left = Math.random() * 100 + 'vw';
                heart.style.fontSize = (Math.random() * 16 + 12) + 'px';
                heart.style.color = colors[Math.floor(Math.random() * colors.length)];
                heart.style.animationDuration = (Math.random() * 10 + 10) + 's';
                heart.style.animationDelay = (Math.random() * 10) + 's';
                container.appendChild(heart);
            }
        }

        /* ==========================================
           2. MODAL DE CARTA DE AMOR
        ========================================== */
        function openLetterModal() {
            const modal = document.getElementById('letter-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeLetterModal() {
            const modal = document.getElementById('letter-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /* ==========================================
           3. LLUVIA DE CORAZONES Y MENSAJE SECRETO
        ========================================== */
        function launchHearts(amount = 40) {
            const emojis = ['❤️', '💖', '💕', '💗', '✨', '🌸'];
            for (let i = 0; i < amount; i++) {
                setTimeout(() => {
                    const el = document.createElement('span');
                    el.className = 'burst-heart';
                    el.textContent = emojis[Math.floor(Math.random() * emojis.length)];
                    
                    const startX = Math.random() * window.innerWidth;
                    const startY = -20;
                    const endX = (Math.random() - 0.5) * 180;
                    const endY = window.innerHeight + 60;
                    const rot = (Math.random() - 0.5) * 360;

                    el.style.left = startX + 'px';
                    el.style.top = startY + 'px';
                    el.style.setProperty('--tx', endX + 'px');
                    el.style.setProperty('--ty', endY + 'px');
                    el.style.setProperty('--rot', rot + 'deg');

                    document.body.appendChild(el);
                    setTimeout(() => el.remove(), 3300);
                }, i * 45);
            }
        }

        function triggerHeartRainAndSecret() {
            launchHearts(45);
            const note = document.getElementById('secret-note');
            note.classList.remove('hidden');
            note.scrollIntoView({ behavior: 'smooth', block: 'center' });
        }

        /* ==========================================
           4. REPRODUCTOR ROMÁNTICO (Web Audio API)
           Genera una melodía suave de caja musical/piano
        ========================================== */
        let audioCtx = null;
        let isPlaying = false;
        let melodyTimer = null;
        let progressTimer = null;
        let currentStep = 0;
        let elapsedSeconds = 0;

        // Melodía dulce en Do mayor (frecuencias en Hz)
        const melody = [
            { f: 523.25, d: 0.6 }, { f: 659.25, d: 0.6 }, { f: 783.99, d: 0.6 }, { f: 1046.50, d: 1.2 },
            { f: 987.77, d: 0.6 }, { f: 880.00, d: 0.6 }, { f: 783.99, d: 1.2 },
            { f: 698.46, d: 0.6 }, { f: 880.00, d: 0.6 }, { f: 783.99, d: 0.6 }, { f: 659.25, d: 1.2 },
            { f: 587.33, d: 0.6 }, { f: 659.25, d: 0.6 }, { f: 523.25, d: 1.5 },
            // Segunda frase
            { f: 659.25, d: 0.6 }, { f: 783.99, d: 0.6 }, { f: 880.00, d: 0.6 }, { f: 1174.66, d: 1.2 },
            { f: 1046.50, d: 0.6 }, { f: 987.77, d: 0.6 }, { f: 880.00, d: 1.2 },
            { f: 783.99, d: 0.6 }, { f: 659.25, d: 0.6 }, { f: 587.33, d: 0.6 }, { f: 659.25, d: 1.2 },
            { f: 523.25, d: 1.8 }
        ];

        const totalDuration = 24; // duración aproximada de la vuelta en segundos

        function playTone(freq, duration) {
            if (!audioCtx) return;
            const now = audioCtx.currentTime;

            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();

            osc.type = 'sine';
            osc.frequency.setValueAtTime(freq, now);

            // Envolvente suave tipo caja musical
            gain.gain.setValueAtTime(0.001, now);
            gain.gain.exponentialRampToValueAtTime(0.18, now + 0.04);
            gain.gain.exponentialRampToValueAtTime(0.001, now + duration * 1.4);

            osc.connect(gain);
            gain.connect(audioCtx.destination);

            osc.start(now);
            osc.stop(now + duration * 1.5);
        }

        function scheduleNextNote() {
            if (!isPlaying) return;
            const note = melody[currentStep];
            playTone(note.f, note.d);

            // Armonía suave una octava abajo
            if (currentStep % 4 === 0) {
                playTone(note.f / 2, note.d * 2.2);
            }

            currentStep = (currentStep + 1) % melody.length;
            melodyTimer = setTimeout(scheduleNextNote, note.d * 1000);
        }

        function updateProgressUI() {
            const fill = document.getElementById('progress-fill');
            const curEl = document.getElementById('current-time');
            const pct = Math.min((elapsedSeconds / totalDuration) * 100, 100);
            fill.style.width = pct + '%';

            const secs = Math.floor(elapsedSeconds);
            curEl.textContent = '0:' + (secs < 10 ? '0' + secs : secs);
        }

        function toggleMusic() {
            if (!audioCtx) {
                audioCtx = new (window.AudioContext || window.webkitAudioContext)();
            }
            if (audioCtx.state === 'suspended') {
                audioCtx.resume();
            }

            const btnIcon = document.getElementById('play-icon');
            const btnText = document.getElementById('play-text');
            const vinyl = document.getElementById('vinyl-disc');

            if (isPlaying) {
                isPlaying = false;
                clearTimeout(melodyTimer);
                clearInterval(progressTimer);
                btnIcon.textContent = '▶';
                btnText.textContent = 'Reproducir Melodía';
                vinyl.classList.add('paused');
            } else {
                isPlaying = true;
                btnIcon.textContent = '⏸';
                btnText.textContent = 'Pausar Melodía';
                vinyl.classList.remove('paused');
                scheduleNextNote();
                progressTimer = setInterval(() => {
                    elapsedSeconds += 0.25;
                    if (elapsedSeconds >= totalDuration) {
                        elapsedSeconds = 0;
                    }
                    updateProgressUI();
                }, 250);
            }
        }

        function restartMusic() {
            currentStep = 0;
            elapsedSeconds = 0;
            updateProgressUI();
            if (!isPlaying) {
                toggleMusic();
            }
        }

        // Inicialización al cargar la página
        window.addEventListener('DOMContentLoaded', () => {
            createBackgroundHearts();
            document.getElementById('total-time').textContent = '0:' + totalDuration;
        });
    </script>
</body>
</html>
```
