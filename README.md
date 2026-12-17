<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cristian Martínez | Desarrollador Junior Full Stack</title>
  <meta name="description" content="Portafolio profesional de Cristian Andres Martinez Espitia, estudiante de Ingeniería de Software y desarrollador junior full stack en formación en Medellín, Colombia." />
  
  <!-- Google Fonts: Inter & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet" />
  
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            slatebg: '#0b1120',
            cardbg: '#111827',
            borderdark: '#1f2937',
          }
        }
      }
    }
  </script>

  <style>
    body {
      background-color: #0b1120;
      color: #f1f5f9;
      font-family: 'Inter', sans-serif;
    }
    .glass-nav {
      background: rgba(11, 17, 32, 0.85);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(30, 41, 59, 0.8);
    }
    .subtle-grid {
      background-image: linear-gradient(to right, rgba(30, 41, 59, 0.35) 1px, transparent 1px),
                        linear-gradient(to bottom, rgba(30, 41, 59, 0.35) 1px, transparent 1px);
      background-size: 40px 40px;
    }
    /* Animación suave para el modal */
    .modal-enter {
      animation: fadeInScale 0.22s ease-out forwards;
    }
    @keyframes fadeInScale {
      from { opacity: 0; transform: scale(0.97) translateY(8px); }
      to { opacity: 1; transform: scale(1) translateY(0); }
    }
  </style>
</head>
<body class="antialiased selection:bg-cyan-500/30 selection:text-cyan-200 overflow-x-hidden">

  <!-- HEADER / NAVBAR FIJO -->
  <header class="fixed top-0 left-0 right-0 z-40 glass-nav">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
      <!-- Logo / Nombre -->
      <a href="#inicio" class="flex items-center gap-2.5 group">
        <div class="w-9 h-9 rounded-lg bg-gradient-to-br from-cyan-500 to-emerald-500 flex items-center justify-center text-slate-950 font-mono font-bold text-sm shadow-lg shadow-cyan-500/20 group-hover:scale-105 transition-transform">
          CM
        </div>
        <span class="font-semibold text-slate-100 tracking-tight text-sm sm:text-base">Cristian Martínez</span>
      </a>

      <!-- Navegación Escritorio -->
      <nav class="hidden md:flex items-center gap-6 text-sm font-medium text-slate-300">
        <a href="#inicio" class="hover:text-cyan-400 transition-colors">Inicio</a>
        <a href="#sobre-mi" class="hover:text-cyan-400 transition-colors">Sobre mí</a>
        <a href="#habilidades" class="hover:text-cyan-400 transition-colors">Habilidades</a>
        <a href="#proyectos" class="hover:text-cyan-400 transition-colors">Proyectos</a>
        <a href="#formacion" class="hover:text-cyan-400 transition-colors">Formación</a>
        <a href="#contacto" class="px-4 py-2 rounded-lg bg-cyan-500/10 text-cyan-300 border border-cyan-500/30 hover:bg-cyan-500/20 transition-colors">Contacto</a>
      </nav>

      <!-- Botón Menú Hamburguesa Móvil -->
      <button id="menu-btn" type="button" aria-label="Abrir menú de navegación" class="md:hidden p-2 rounded-lg text-slate-300 hover:bg-slate-800 hover:text-white transition-colors">
        <svg id="menu-icon-open" class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
        </svg>
        <svg id="menu-icon-close" class="w-6 h-6 hidden" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
        </svg>
      </button>
    </div>

    <!-- Menú Desplegable Móvil -->
    <div id="mobile-menu" class="hidden md:hidden border-t border-slate-800 bg-slate-950/95 px-4 py-4 space-y-2">
      <a href="#inicio" class="mobile-link block px-3 py-2.5 rounded-lg text-slate-200 hover:bg-slate-800 hover:text-cyan-400 transition-colors">Inicio</a>
      <a href="#sobre-mi" class="mobile-link block px-3 py-2.5 rounded-lg text-slate-200 hover:bg-slate-800 hover:text-cyan-400 transition-colors">Sobre mí</a>
      <a href="#habilidades" class="mobile-link block px-3 py-2.5 rounded-lg text-slate-200 hover:bg-slate-800 hover:text-cyan-400 transition-colors">Habilidades</a>
      <a href="#proyectos" class="mobile-link block px-3 py-2.5 rounded-lg text-slate-200 hover:bg-slate-800 hover:text-cyan-400 transition-colors">Proyectos</a>
      <a href="#formacion" class="mobile-link block px-3 py-2.5 rounded-lg text-slate-200 hover:bg-slate-800 hover:text-cyan-400 transition-colors">Formación</a>
      <a href="#contacto" class="mobile-link block px-3 py-2.5 rounded-lg bg-cyan-500/10 text-cyan-300 border border-cyan-500/30 font-medium">Contacto</a>
    </div>
  </header>

  <main>
    <!-- 1. INICIO (HERO) -->
    <section id="inicio" class="relative pt-28 pb-20 sm:pt-36 sm:pb-28 subtle-grid border-b border-slate-800/80 overflow-hidden">
      <!-- Resplandores decorativos sutiles -->
      <div class="pointer-events-none absolute -top-24 left-1/2 -translate-x-1/2 w-[36rem] h-[20rem] bg-cyan-500/10 blur-[100px] rounded-full"></div>
      <div class="pointer-events-none absolute bottom-0 right-0 w-[20rem] h-[20rem] bg-emerald-500/10 blur-[100px] rounded-full"></div>

      <div class="relative max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="max-w-3xl">
          <!-- Badge de ubicación y disponibilidad -->
          <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-emerald-500/10 border border-emerald-500/30 text-emerald-300 text-xs sm:text-sm font-mono mb-6">
            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
            Medellín, Colombia · Disponibilidad 100%
          </div>

          <!-- Nombre -->
          <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-white tracking-tight leading-tight">
            Cristian Andres <br class="hidden sm:block" />
            <span class="bg-gradient-to-r from-cyan-400 to-emerald-400 bg-clip-text text-transparent">Martinez Espitia</span>
          </h1>

          <!-- Rol -->
          <p class="mt-4 font-mono text-sm sm:text-base text-cyan-300">
            Estudiante de Ingeniería de Software · Desarrollador Junior Full Stack en formación
          </p>

          <!-- Propuesta de valor -->
          <p class="mt-5 text-base sm:text-lg text-slate-300 leading-relaxed max-w-2xl">
            Transformo procesos manuales y necesidades reales de negocio en aplicaciones web organizadas, prácticas y fáciles de usar, combinando código limpio, interfaces claras y aprendizaje constante.
          </p>

          <!-- Botones de acción -->
          <div class="mt-8 flex flex-wrap gap-4">
            <a href="#proyectos" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-cyan-500 hover:bg-cyan-400 text-slate-950 font-semibold transition-all shadow-lg shadow-cyan-500/20">
              Explorar proyectos
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
              </svg>
            </a>
            <a href="#contacto" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-slate-100 border border-slate-700 font-semibold transition-all">
              Contáctame
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
              </svg>
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- 2. SOBRE MÍ -->
    <section id="sobre-mi" class="py-20 border-b border-slate-800/80">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-12">
          <span class="font-mono text-xs uppercase tracking-widest text-cyan-400">01 / Perfil</span>
          <h2 class="mt-2 text-3xl sm:text-4xl font-bold text-white tracking-tight">Sobre mí</h2>
        </div>

        <!-- Presentación auténtica -->
        <div class="bg-slate-900/70 border border-slate-800 rounded-2xl p-6 sm:p-8 mb-10">
          <p class="text-slate-300 text-base sm:text-lg leading-relaxed">
            Estudiante de Ingeniería de Software (próximo a iniciar 3.er semestre) con formación práctica en desarrollo web full stack con JavaScript y fundamentos de Python. Enfocado en convertir necesidades reales de negocios locales en aplicaciones web organizadas, funcionales y fáciles de usar. Disfruto construir desde la interfaz hasta la base de datos, priorizando el orden, la claridad del código y el aprendizaje constante. Busco mi primera oportunidad como desarrollador junior para aportar valor técnico y seguir creciendo en equipo.
          </p>
        </div>

        <!-- Fortalezas respaldadas por ejemplos reales -->
        <h3 class="text-lg font-semibold text-white mb-5">Fortalezas respaldadas por la práctica</h3>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-10">
          <div class="bg-slate-900/60 border border-slate-800 rounded-2xl p-6 hover:border-cyan-500/40 transition-colors">
            <div class="w-10 h-10 rounded-xl bg-cyan-500/10 border border-cyan-500/20 flex items-center justify-center text-cyan-400 mb-4">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z"/>
              </svg>
            </div>
            <h4 class="text-white font-semibold mb-2">Resolución de problemas reales</h4>
            <p class="text-slate-400 text-sm leading-relaxed">
              Digitalización de historias clínicas en <span class="text-slate-200 font-medium">My Visión Care</span> y organización del flujo de recepción y facturación en <span class="text-slate-200 font-medium">Serviteca</span>.
            </p>
          </div>

          <div class="bg-slate-900/60 border border-slate-800 rounded-2xl p-6 hover:border-emerald-500/40 transition-colors">
            <div class="w-10 h-10 rounded-xl bg-emerald-500/10 border border-emerald-500/20 flex items-center justify-center text-emerald-400 mb-4">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0z"/>
              </svg>
            </div>
            <h4 class="text-white font-semibold mb-2">Comunicación y trabajo con usuarios</h4>
            <p class="text-slate-400 text-sm leading-relaxed">
              Levantamiento de requerimientos directamente con el consultorio optométrico antes de programar para asegurar que la plataforma resolviera sus necesidades diarias.
            </p>
          </div>

          <div class="bg-slate-900/60 border border-slate-800 rounded-2xl p-6 hover:border-cyan-500/40 transition-colors">
            <div class="w-10 h-10 rounded-xl bg-cyan-500/10 border border-cyan-500/20 flex items-center justify-center text-cyan-400 mb-4">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/>
              </svg>
            </div>
            <h4 class="text-white font-semibold mb-2">Enfoque autodidacta y estructurado</h4>
            <p class="text-slate-400 text-sm leading-relaxed">
              Aprendizaje continuo complementando la universidad con cursos Full Stack y Python, llevando mis proyectos a despliegue real en Vercel y GitHub.
            </p>
          </div>
        </div>

        <!-- Intereses profesionales -->
        <div>
          <h3 class="text-sm font-mono uppercase tracking-wider text-slate-400 mb-3">Intereses profesionales</h3>
          <div class="flex flex-wrap gap-2.5">
            <span class="px-3.5 py-1.5 rounded-full bg-slate-900 border border-slate-700 text-slate-200 text-sm">Desarrollo Web Full Stack</span>
            <span class="px-3.5 py-1.5 rounded-full bg-slate-900 border border-slate-700 text-slate-200 text-sm">Digitalización de Procesos</span>
            <span class="px-3.5 py-1.5 rounded-full bg-slate-900 border border-slate-700 text-slate-200 text-sm">Interfaces UX/UI Funcionales</span>
            <span class="px-3.5 py-1.5 rounded-full bg-slate-900 border border-slate-700 text-slate-200 text-sm">Bases de Datos y APIs REST</span>
            <span class="px-3.5 py-1.5 rounded-full bg-slate-900 border border-slate-700 text-slate-200 text-sm">Buenas Prácticas y Clean Code</span>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. HABILIDADES Y HERRAMIENTAS (SIN BARRAS DE PORCENTAJE) -->
    <section id="habilidades" class="py-20 border-b border-slate-800/80 bg-slate-950/40">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-12">
          <span class="font-mono text-xs uppercase tracking-widest text-cyan-400">02 / Stack Técnico</span>
          <h2 class="mt-2 text-3xl sm:text-4xl font-bold text-white tracking-tight">Habilidades y herramientas</h2>
          <p class="mt-3 text-slate-400 max-w-2xl">
            Organizadas por categorías y conectadas directamente con los proyectos en los que las he aplicado.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
          <!-- Frontend y UI -->
          <div class="bg-slate-900/70 border border-slate-800 rounded-2xl p-6">
            <h3 class="text-white font-semibold mb-1">Frontend y UI</h3>
            <p class="text-xs font-mono text-cyan-400 mb-4">Aplicado en My Visión Care y Serviteca</p>
            <div class="flex flex-wrap gap-2">
              <span class="px-3 py-1 rounded-lg bg-slate-800 text-slate-200 text-sm font-mono">HTML5</span>
              <span class="px-3 py-1 rounded-lg bg-slate-800 text-slate-200 text-sm font-mono">CSS3</span>
              <span class="px-3 py-1 rounded-lg bg-slate-800 text-slate-200 text-sm font-mono">JavaScript</span>
              <span class="px-3 py-1 rounded-lg bg-slate-800 text-slate-200 text-sm font-mono">React</span>
              <span class="px-3 py-1 rounded-lg bg-slate-800 text-slate-200 text-sm font-mono">Vite</span>
              <span class="px-3 py-1 rounded-lg bg-slate-800 text-slate-200 text-sm font-mono">Tailwind CSS</span>
            </div>
          </div>

          <!-- Backend y Datos -->
          <div class="bg-slate-900/70 border border-slate-800 rounded-2xl p-6">
            <h3 class="text-white font-semibold mb-1">Backend y Datos</h3>
            <p class="text-xs font-mono text-emerald-400 mb-4">Supabase aplicado en My Visión Care</p>
            <div class="flex flex-wrap gap-2">
              <span class="px-3 py-1 rounded-lg bg-slate-800 text-slate-200 text-sm font-mono">Python (fundamentos)</span>
              <span class="px-3 py-1 rounded-lg bg-slate-800 text-slate-200 text-sm font-mono">Supabase</span>
              <span class="px-3 py-1 rounded-lg bg-slate-800 text-slate-200 text-sm font-mono">Lógica de Roles y Flujos</span>
            </div>
          </div>

          <!-- Herramientas y Despliegue -->
          <div class="bg-slate-900/70 border border-slate-800 rounded-2xl p-6">
            <h3 class="text-white font-semibold mb-1">Herramientas y Despliegue</h3>
            <p class="text-xs font-mono text-cyan-400 mb-4">Aplicado en ambos proyectos</p>
            <div class="flex flex-wrap gap-2">
              <span class="px-3 py-1 rounded-lg bg-slate-800 text-slate-200 text-sm font-mono">Visual Studio Code</span>
              <span class="px-3 py-1 rounded-lg bg-slate-800 text-slate-200 text-sm font-mono">Git</span>
              <span class="px-3 py-1 rounded-lg bg-slate-800 text-slate-200 text-sm font-mono">GitHub</span>
              <span class="px-3 py-1 rounded-lg bg-slate-800 text-slate-200 text-sm font-mono">Vercel</span>
            </div>
          </div>

          <!-- Habilidades transversales -->
          <div class="bg-slate-900/70 border border-slate-800 rounded-2xl p-6 md:col-span-2">
            <h3 class="text-white font-semibold mb-1">Habilidades transversales</h3>
            <p class="text-xs font-mono text-slate-400 mb-4">Presentes en todo el ciclo de desarrollo</p>
            <div class="flex flex-wrap gap-2">
              <span class="px-3 py-1 rounded-lg bg-slate-800/80 border border-slate-700 text-slate-200 text-sm">Levantamiento de requerimientos</span>
              <span class="px-3 py-1 rounded-lg bg-slate-800/80 border border-slate-700 text-slate-200 text-sm">Pensamiento lógico</span>
              <span class="px-3 py-1 rounded-lg bg-slate-800/80 border border-slate-700 text-slate-200 text-sm">Organización de procesos</span>
              <span class="px-3 py-1 rounded-lg bg-slate-800/80 border border-slate-700 text-slate-200 text-sm">Aprendizaje continuo</span>
            </div>
          </div>

          <!-- Idiomas -->
          <div class="bg-slate-900/70 border border-slate-800 rounded-2xl p-6">
            <h3 class="text-white font-semibold mb-1">Idiomas</h3>
            <p class="text-xs font-mono text-slate-400 mb-4">Nivel actual</p>
            <ul class="space-y-2 text-sm text-slate-200">
              <li class="flex justify-between items-center bg-slate-800/60 px-3 py-2 rounded-lg">
                <span>Español</span>
                <span class="font-mono text-xs text-emerald-400">Nativo</span>
              </li>
              <li class="flex justify-between items-center bg-slate-800/60 px-3 py-2 rounded-lg">
                <span>Inglés</span>
                <span class="font-mono text-xs text-cyan-400">Básico</span>
              </li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- 4. PROYECTOS -->
    <section id="proyectos" class="py-20 border-b border-slate-800/80">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-12">
          <span class="font-mono text-xs uppercase tracking-widest text-cyan-400">03 / Evidencias</span>
          <h2 class="mt-2 text-3xl sm:text-4xl font-bold text-white tracking-tight">Proyectos destacados</h2>
          <p class="mt-3 text-slate-400 max-w-2xl">
            Soluciones creadas para necesidades reales de negocio. Selecciona un proyecto para explorar el caso de estudio completo.
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
          
          <!-- TARJETA PROYECTO 1: MY VISIÓN CARE -->
          <article class="flex flex-col bg-slate-900/80 border border-slate-800 rounded-2xl overflow-hidden hover:border-cyan-500/50 transition-all group">
            <!-- Ilustración SVG Minimalista (Mockup de referencia) -->
            <div class="relative bg-slate-950 border-b border-slate-800 p-5 overflow-hidden">
              <svg viewBox="0 0 420 210" class="w-full h-auto rounded-lg border border-slate-800 bg-slate-900" role="img" aria-label="Vista ilustrativa de referencia de My Visión Care">
                <!-- Barra superior de navegador -->
                <rect x="0" y="0" width="420" height="24" fill="#0f172a"/>
                <circle cx="14" cy="12" r="3.5" fill="#475569"/>
                <circle cx="26" cy="12" r="3.5" fill="#475569"/>
                <circle cx="38" cy="12" r="3.5" fill="#475569"/>
                <rect x="60" y="6" width="180" height="12" rx="4" fill="#1e293b"/>
                <!-- Sidebar -->
                <rect x="0" y="24" width="84" height="186" fill="#0b1120"/>
                <rect x="12" y="38" width="60" height="8" rx="3" fill="#06b6d4" opacity="0.8"/>
                <rect x="12" y="58" width="52" height="6" rx="2" fill="#334155"/>
                <rect x="12" y="74" width="56" height="6" rx="2" fill="#334155"/>
                <rect x="12" y="90" width="48" height="6" rx="2" fill="#334155"/>
                <!-- Contenido principal: Ficha de historia clínica -->
                <rect x="100" y="38" width="150" height="10" rx="3" fill="#e2e8f0"/>
                <rect x="100" y="58" width="300" height="58" rx="6" fill="#1e293b" stroke="#334155" stroke-width="1"/>
                <circle cx="122" cy="87" r="12" fill="#06b6d4" opacity="0.25"/>
                <path d="M116 87 Q122 80 128 87 Q122 94 116 87 Z" fill="none" stroke="#22d3ee" stroke-width="1.5"/>
                <circle cx="122" cy="87" r="2.2" fill="#22d3ee"/>
                <rect x="144" y="74" width="110" height="7" rx="2" fill="#cbd5e1"/>
                <rect x="144" y="88" width="160" height="5" rx="2" fill="#64748b"/>
                <rect x="144" y="99" width="120" height="5" rx="2" fill="#64748b"/>
                <!-- Bloque Fórmula Óptica -->
                <rect x="100" y="128" width="144" height="66" rx="6" fill="#1e293b" stroke="#334155" stroke-width="1"/>
                <rect x="112" y="140" width="76" height="6" rx="2" fill="#10b981"/>
                <rect x="112" y="155" width="116" height="5" rx="2" fill="#64748b"/>
                <rect x="112" y="167" width="90" height="5" rx="2" fill="#64748b"/>
                <rect x="256" y="128" width="144" height="66" rx="6" fill="#1e293b" stroke="#334155" stroke-width="1"/>
                <rect x="268" y="140" width="60" height="6" rx="2" fill="#22d3ee"/>
                <rect x="268" y="155" width="116" height="5" rx="2" fill="#64748b"/>
                <rect x="268" y="167" width="84" height="5" rx="2" fill="#64748b"/>
              </svg>
              <p class="mt-2.5 text-[11px] font-mono text-slate-500 text-center">Vista ilustrativa de referencia (no corresponde a captura real)</p>
            </div>

            <!-- Contenido de la tarjeta -->
            <div class="p-6 flex flex-col flex-1">
              <div class="flex items-center justify-between gap-2 mb-3">
                <span class="px-2.5 py-1 rounded-md bg-cyan-500/10 border border-cyan-500/30 text-cyan-300 font-mono text-xs">Académico y Personal</span>
                <span class="font-mono text-xs text-emerald-400">Publicado</span>
              </div>
              <h3 class="text-2xl font-bold text-white group-hover:text-cyan-300 transition-colors">My Visión Care</h3>
              <p class="mt-3 text-slate-300 text-sm leading-relaxed flex-1">
                Plataforma web creada a la medida para un consultorio optométrico para registrar historias clínicas, organizar el historial por paciente y generar fórmulas ópticas.
              </p>

              <div class="mt-5 flex flex-wrap gap-2">
                <span class="px-2.5 py-1 rounded bg-slate-800 text-slate-300 text-xs font-mono">React</span>
                <span class="px-2.5 py-1 rounded bg-slate-800 text-slate-300 text-xs font-mono">Vite</span>
                <span class="px-2.5 py-1 rounded bg-slate-800 text-slate-300 text-xs font-mono">Tailwind CSS</span>
                <span class="px-2.5 py-1 rounded bg-slate-800 text-slate-300 text-xs font-mono">Supabase</span>
              </div>

              <div class="mt-6 pt-5 border-t border-slate-800 flex flex-wrap gap-3">
                <button type="button" onclick="openProjectModal('my-vision-care')" class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-cyan-500 hover:bg-cyan-400 text-slate-950 font-semibold text-sm transition-colors">
                  Ver caso de estudio
                </button>
                <a href="https://my-vision-care.vercel.app/" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-1.5 px-4 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 font-medium text-sm border border-slate-700 transition-colors">
                  En vivo
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/>
                  </svg>
                </a>
              </div>
            </div>
          </article>

          <!-- TARJETA PROYECTO 2: SERVITECA -->
          <article class="flex flex-col bg-slate-900/80 border border-slate-800 rounded-2xl overflow-hidden hover:border-emerald-500/50 transition-all group">
            <!-- Ilustración SVG Minimalista (Mockup de referencia) -->
            <div class="relative bg-slate-950 border-b border-slate-800 p-5 overflow-hidden">
              <svg viewBox="0 0 420 210" class="w-full h-auto rounded-lg border border-slate-800 bg-slate-900" role="img" aria-label="Vista ilustrativa de referencia de Serviteca">
                <!-- Barra superior -->
                <rect x="0" y="0" width="420" height="24" fill="#0f172a"/>
                <circle cx="14" cy="12" r="3.5" fill="#475569"/>
                <circle cx="26" cy="12" r="3.5" fill="#475569"/>
                <circle cx="38" cy="12" r="3.5" fill="#475569"/>
                <rect x="60" y="6" width="180" height="12" rx="4" fill="#1e293b"/>
                <!-- Título flujo de roles -->
                <rect x="20" y="38" width="160" height="10" rx="3" fill="#e2e8f0"/>
                <!-- 3 Columnas representando los roles -->
                <!-- Rol 1: Líder de patio -->
                <rect x="20" y="62" width="118" height="126" rx="6" fill="#1e293b" stroke="#334155" stroke-width="1"/>
                <rect x="30" y="74" width="76" height="7" rx="2" fill="#22d3ee"/>
                <rect x="30" y="92" width="98" height="24" rx="4" fill="#0f172a"/>
                <rect x="30" y="124" width="98" height="24" rx="4" fill="#0f172a"/>
                <rect x="30" y="156" width="60" height="18" rx="4" fill="#06b6d4" opacity="0.25"/>
                <!-- Flecha -->
                <path d="M142 124 L148 124" stroke="#64748b" stroke-width="2" stroke-linecap="round"/>
                <!-- Rol 2: Mecánico -->
                <rect x="151" y="62" width="118" height="126" rx="6" fill="#1e293b" stroke="#334155" stroke-width="1"/>
                <rect x="161" y="74" width="58" height="7" rx="2" fill="#f59e0b"/>
                <rect x="161" y="92" width="98" height="24" rx="4" fill="#0f172a"/>
                <rect x="161" y="124" width="98" height="24" rx="4" fill="#0f172a"/>
                <rect x="161" y="156" width="60" height="18" rx="4" fill="#f59e0b" opacity="0.2"/>
                <!-- Flecha -->
                <path d="M273 124 L279 124" stroke="#64748b" stroke-width="2" stroke-linecap="round"/>
                <!-- Rol 3: Contabilidad / Facturación -->
                <rect x="282" y="62" width="118" height="126" rx="6" fill="#1e293b" stroke="#334155" stroke-width="1"/>
                <rect x="292" y="74" width="92" height="7" rx="2" fill="#10b981"/>
                <rect x="292" y="92" width="98" height="24" rx="4" fill="#0f172a"/>
                <rect x="292" y="124" width="98" height="24" rx="4" fill="#0f172a"/>
                <rect x="292" y="156" width="76" height="18" rx="4" fill="#10b981" opacity="0.25"/>
              </svg>
              <p class="mt-2.5 text-[11px] font-mono text-slate-500 text-center">Vista ilustrativa de referencia (no corresponde a captura real)</p>
            </div>

            <!-- Contenido de la tarjeta -->
            <div class="p-6 flex flex-col flex-1">
              <div class="flex items-center justify-between gap-2 mb-3">
                <span class="px-2.5 py-1 rounded-md bg-emerald-500/10 border border-emerald-500/30 text-emerald-300 font-mono text-xs">Personal</span>
                <span class="font-mono text-xs text-amber-400">En desarrollo</span>
              </div>
              <h3 class="text-2xl font-bold text-white group-hover:text-emerald-300 transition-colors">Serviteca</h3>
              <p class="mt-3 text-slate-300 text-sm leading-relaxed flex-1">
                Sistema web orientado a organizar la recepción de vehículos en una serviteca de estación de gasolina, reemplazando formatos en papel para conectar el trabajo del líder de patio, el mecánico y el área de facturación/contabilidad.
              </p>

              <div class="mt-5 flex flex-wrap gap-2">
                <span class="px-2.5 py-1 rounded bg-slate-800 text-slate-300 text-xs font-mono">Líder de patio</span>
                <span class="px-2.5 py-1 rounded bg-slate-800 text-slate-300 text-xs font-mono">Mecánico</span>
                <span class="px-2.5 py-1 rounded bg-slate-800 text-slate-300 text-xs font-mono">Contabilidad / Facturación</span>
              </div>

              <div class="mt-6 pt-5 border-t border-slate-800 flex flex-wrap gap-3">
                <button type="button" onclick="openProjectModal('serviteca')" class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-semibold text-sm transition-colors">
                  Ver caso de estudio
                </button>
                <a href="https://servicentro-eta.vercel.app/" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-1.5 px-4 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 font-medium text-sm border border-slate-700 transition-colors">
                  En vivo
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/>
                  </svg>
                </a>
              </div>
            </div>
          </article>

        </div>
      </div>
    </section>

    <!-- 5. FORMACIÓN -->
    <section id="formacion" class="py-20 border-b border-slate-800/80 bg-slate-950/40">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-12">
          <span class="font-mono text-xs uppercase tracking-widest text-cyan-400">04 / Educación</span>
          <h2 class="mt-2 text-3xl sm:text-4xl font-bold text-white tracking-tight">Formación y cursos</h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
          <!-- Carrera -->
          <div class="lg:col-span-2 bg-slate-900/70 border border-slate-800 rounded-2xl p-6 sm:p-8 space-y-6">
            <div class="flex items-start gap-4 pb-6 border-b border-slate-800">
              <div class="w-11 h-11 rounded-xl bg-cyan-500/10 border border-cyan-500/20 flex items-center justify-center text-cyan-400 shrink-0">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path d="M12 14l9-5-9-5-9 5 9 5z"/>
                  <path d="M12 14l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14z"/>
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 14l9-5-9-5-9 5 9 5zm0 0l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14zm-4 6v-7.5l4-2.222"/>
                </svg>
              </div>
              <div>
                <h3 class="text-lg font-bold text-white">Ingeniería de Software</h3>
                <p class="text-sm font-mono text-cyan-400 mt-0.5">Estudiante · Próximo a cursar 3.er semestre</p>
                <p class="text-sm text-slate-400 mt-2">
                  Formación universitaria orientada al desarrollo de software, lógica de programación y fundamentos de ingeniería.
                </p>
              </div>
            </div>

            <div class="flex items-start gap-4 pb-6 border-b border-slate-800">
              <div class="w-11 h-11 rounded-xl bg-emerald-500/10 border border-emerald-500/20 flex items-center justify-center text-emerald-400 shrink-0">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"/>
                </svg>
              </div>
              <div>
                <h3 class="text-lg font-bold text-white">Desarrollo Web y Aplicaciones con JavaScript Full Stack</h3>
                <p class="text-sm font-mono text-emerald-400 mt-0.5">Sapiencia - Institución Universitaria Esumer · 92 horas · 12 de diciembre de 2026</p>
                <p class="text-sm text-slate-400 mt-2">
                  Ruta formativa Habilidades Digitales (Educación para el Trabajo y el Desarrollo Humano, vigilada por Mineducación), expedida en Medellín, Colombia. Base aplicada en proyectos como My Visión Care.
                </p>
              </div>
            </div>

            <div class="flex items-start gap-4">
              <div class="w-11 h-11 rounded-xl bg-cyan-500/10 border border-cyan-500/20 flex items-center justify-center text-cyan-400 shrink-0">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 9l3 3-3 3m5 0h3M5 20h14a2 2 0 002-2V6a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"/>
                </svg>
              </div>
              <div>
                <h3 class="text-lg font-bold text-white">Fundamentos de Programación con Python</h3>
                <p class="text-sm font-mono text-cyan-400 mt-0.5">Estud-IA (Alcaldía de Medellín) · Operado por Nodo EAFIT - Universidad EAFIT</p>
                <p class="text-sm text-slate-400 mt-2">
                  Capa 1, grupo <span class="font-mono text-slate-200">C1-PROG-VS18-G2</span>, modalidad virtual con sesiones sincrónicas por Zoom (13 de noviembre al 5 de diciembre de 2026) y ruta asincrónica en Platzi. Constancia expedida el 17 de diciembre de 2026.
                </p>
              </div>
            </div>
          </div>

          <!-- Certificados y constancias verificadas -->
          <div class="bg-slate-900/70 border border-slate-800 rounded-2xl p-6 sm:p-8 flex flex-col justify-between space-y-5">
            <div>
              <div class="w-11 h-11 rounded-xl bg-emerald-500/10 border border-emerald-500/20 flex items-center justify-center text-emerald-400 mb-4">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
                </svg>
              </div>
              <h3 class="text-lg font-bold text-white">Certificados y constancias</h3>
              <p class="text-xs text-slate-400 mt-1">
                Documentos verificados incorporados al perfil:
              </p>

              <div class="mt-4 space-y-3">
                <div class="p-3.5 rounded-xl bg-slate-950/80 border border-emerald-500/25">
                  <span class="font-mono text-[11px] text-emerald-400 uppercase">Certificado · 92 horas</span>
                  <p class="text-sm font-semibold text-white mt-0.5">Desarrollo Web y Aplicaciones con JavaScript Full Stack</p>
                  <p class="text-xs text-slate-400 mt-1">Sapiencia - Institución Universitaria Esumer (12 de dic. de 2026, Medellín).</p>
                </div>

                <div class="p-3.5 rounded-xl bg-slate-950/80 border border-cyan-500/25">
                  <span class="font-mono text-[11px] text-cyan-400 uppercase">Constancia de programa/cohorte</span>
                  <p class="text-sm font-semibold text-white mt-0.5">Fundamentos de Programación con Python (Capa 1 · C1-PROG-VS18-G2)</p>
                  <p class="text-xs text-slate-400 mt-1">Estud-IA · Nodo EAFIT - Universidad EAFIT (17 de dic. de 2026). Corresponde a constancia de matrícula/formación en el programa y no a certificado final de aprobación.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 6. CONTACTO -->
    <section id="contacto" class="py-20">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-12">
          <span class="font-mono text-xs uppercase tracking-widest text-cyan-400">05 / Contacto</span>
          <h2 class="mt-2 text-3xl sm:text-4xl font-bold text-white tracking-tight">Hablemos</h2>
          <p class="mt-3 text-slate-400 max-w-2xl">
            ¿Buscas un desarrollador junior full stack con disposición para aprender y aportar desde el primer día? Estoy disponible para oportunidades laborales, colaboraciones y proyectos.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
          <!-- Correo -->
          <div class="bg-slate-900/70 border border-slate-800 rounded-2xl p-6 flex flex-col justify-between">
            <div>
              <span class="font-mono text-xs text-cyan-400 uppercase tracking-wider">Correo electrónico</span>
              <p class="mt-2 text-white font-medium break-all text-sm sm:text-base">cristianmartinez0360@gmail.com</p>
            </div>
            <div class="mt-5 flex flex-wrap gap-2">
              <a href="mailto:cristianmartinez0360@gmail.com" class="inline-flex items-center justify-center gap-1.5 px-4 py-2 rounded-lg bg-cyan-500 hover:bg-cyan-400 text-slate-950 font-semibold text-sm transition-colors">
                Enviar correo
              </a>
              <button id="copy-email-btn" type="button" onclick="copyEmail()" class="inline-flex items-center justify-center gap-1.5 px-4 py-2 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 text-sm transition-colors">
                Copiar
              </button>
            </div>
            <p id="copy-feedback" class="mt-2 text-xs font-mono text-emerald-400 hidden">Correo copiado al portapapeles.</p>
          </div>

          <!-- LinkedIn -->
          <a href="https://www.linkedin.com/in/cristian-andres-martinez-espitia" target="_blank" rel="noopener noreferrer" class="bg-slate-900/70 border border-slate-800 hover:border-cyan-500/40 rounded-2xl p-6 flex flex-col justify-between transition-colors group">
            <div>
              <span class="font-mono text-xs text-cyan-400 uppercase tracking-wider">LinkedIn</span>
              <p class="mt-2 text-white font-medium group-hover:text-cyan-300 transition-colors">cristian-andres-martinez-espitia</p>
            </div>
            <span class="mt-5 inline-flex items-center gap-1.5 text-sm font-medium text-slate-300 group-hover:text-cyan-300">
              Ver perfil
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/>
              </svg>
            </span>
          </a>

          <!-- GitHub -->
          <a href="https://github.com/CristianAndres16" target="_blank" rel="noopener noreferrer" class="bg-slate-900/70 border border-slate-800 hover:border-emerald-500/40 rounded-2xl p-6 flex flex-col justify-between transition-colors group">
            <div>
              <span class="font-mono text-xs text-emerald-400 uppercase tracking-wider">GitHub</span>
              <p class="mt-2 text-white font-medium group-hover:text-emerald-300 transition-colors">github.com/CristianAndres16</p>
            </div>
            <span class="mt-5 inline-flex items-center gap-1.5 text-sm font-medium text-slate-300 group-hover:text-emerald-300">
              Explorar repositorios
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/>
              </svg>
            </span>
          </a>
        </div>

        <div class="mt-8 bg-slate-900/50 border border-slate-800 rounded-xl px-5 py-4 inline-flex items-center gap-3 text-sm text-slate-300">
          <span class="w-2.5 h-2.5 rounded-full bg-emerald-400"></span>
          <span>Ubicación: <strong class="text-white">Medellín, Colombia</strong> · Disponibilidad <strong class="text-emerald-300">100%</strong></span>
        </div>
      </div>
    </section>
  </main>

  <!-- FOOTER -->
  <footer class="border-t border-slate-800/80 bg-slate-950/60 py-8">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-sm text-slate-400">
      <p>© 2026 Cristian Andres Martinez Espitia.</p>
      <div class="flex flex-wrap items-center gap-5">
        <a href="#inicio" class="hover:text-cyan-400 transition-colors">Inicio</a>
        <a href="#sobre-mi" class="hover:text-cyan-400 transition-colors">Sobre mí</a>
        <a href="#proyectos" class="hover:text-cyan-400 transition-colors">Proyectos</a>
        <a href="#contacto" class="hover:text-cyan-400 transition-colors">Contacto</a>
      </div>
    </div>
  </footer>

  <!-- MODAL DE CASO DE ESTUDIO -->
  <div id="project-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-950/80 backdrop-blur-sm" role="dialog" aria-modal="true" aria-labelledby="modal-title">
    <div class="modal-enter relative w-full max-w-3xl max-h-[90vh] overflow-y-auto bg-slate-900 border border-slate-700 rounded-2xl shadow-2xl">
      <!-- Encabezado del Modal -->
      <div class="sticky top-0 z-10 bg-slate-900/95 backdrop-blur border-b border-slate-800 px-6 py-4 flex items-center justify-between">
        <div>
          <span id="modal-badge" class="font-mono text-xs uppercase tracking-wider text-cyan-400"></span>
          <h3 id="modal-title" class="text-xl sm:text-2xl font-bold text-white"></h3>
        </div>
        <button type="button" onclick="closeProjectModal()" aria-label="Cerrar detalle del proyecto" class="p-2 rounded-lg text-slate-400 hover:bg-slate-800 hover:text-white transition-colors">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
          </svg>
        </button>
      </div>

      <!-- Cuerpo dinámico del Modal -->
      <div id="modal-content" class="p-6 space-y-6 text-slate-300 text-sm sm:text-base leading-relaxed">
        <!-- Se llena dinámicamente con JavaScript -->
      </div>

      <!-- Pie del Modal -->
      <div class="border-t border-slate-800 px-6 py-4 flex flex-wrap items-center justify-between gap-3 bg-slate-900/80">
        <a id="modal-live-link" href="#" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-cyan-500 hover:bg-cyan-400 text-slate-950 font-semibold text-sm transition-colors">
          Abrir proyecto en vivo
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/>
          </svg>
        </a>
        <button type="button" onclick="closeProjectModal()" class="px-5 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 font-medium text-sm border border-slate-700 transition-colors">
          Cerrar
        </button>
      </div>
    </div>
  </div>

  <!-- JAVASCRIPT VANILLA -->
  <script>
    // Menú hamburguesa móvil
    const menuBtn = document.getElementById('menu-btn');
    const mobileMenu = document.getElementById('mobile-menu');
    const iconOpen = document.getElementById('menu-icon-open');
    const iconClose = document.getElementById('menu-icon-close');
    const mobileLinks = document.querySelectorAll('.mobile-link');

    function toggleMenu() {
      const isHidden = mobileMenu.classList.contains('hidden');
      mobileMenu.classList.toggle('hidden');
      iconOpen.classList.toggle('hidden', isHidden);
      iconClose.classList.toggle('hidden', !isHidden);
    }

    menuBtn.addEventListener('click', toggleMenu);
    mobileLinks.forEach(link => {
      link.addEventListener('click', () => {
        mobileMenu.classList.add('hidden');
        iconOpen.classList.remove('hidden');
        iconClose.classList.add('hidden');
      });
    });

    // Copiar correo al portapapeles (usando execCommand para máxima compatibilidad)
    function copyEmail() {
      const email = 'cristianmartinez0360@gmail.com';
      const tempInput = document.createElement('textarea');
      tempInput.value = email;
      document.body.appendChild(tempInput);
      tempInput.select();
      try {
        document.execCommand('copy');
        const feedback = document.getElementById('copy-feedback');
        feedback.classList.remove('hidden');
        setTimeout(() => {
          feedback.classList.add('hidden');
        }, 3000);
      } catch (err) {
        console.error('No se pudo copiar el correo:', err);
      }
      document.body.removeChild(tempInput);
    }

    // Datos de los casos de estudio (veraces y sin inventar métricas ni nombres de terceros)
    const projectsData = {
      'my-vision-care': {
        badge: 'Académico y Personal · Publicado',
        title: 'My Visión Care',
        liveUrl: 'https://my-vision-care.vercel.app/',
        content: `
          <div>
            <h4 class="text-white font-semibold mb-1.5">Contexto y necesidad</h4>
            <p class="text-slate-300">Aplicación web diseñada especialmente para un consultorio optométrico con el fin de ayudar a la profesional a registrar sus historias clínicas, guardarlas de forma organizada y generar fórmulas ópticas para los pacientes.</p>
          </div>
          <div>
            <h4 class="text-white font-semibold mb-1.5">Objetivo</h4>
            <p class="text-slate-300">Digitalizar y ordenar el manejo de las historias clínicas por paciente, facilitando la consulta del historial y la generación de fórmulas ópticas desde un mismo lugar.</p>
          </div>
          <div>
            <h4 class="text-white font-semibold mb-1.5">Mi rol y contribución</h4>
            <p class="text-slate-300">Desarrollé toda la página desde cero aplicando tecnologías de desarrollo web modernas, aportando mayor orden al consultorio para llevar un historial estructurado de historias clínicas por paciente.</p>
          </div>
          <div>
            <h4 class="text-white font-semibold mb-1.5">Proceso</h4>
            <p class="text-slate-300">La iniciativa surgió en el curso de desarrollo web full stack, donde nos pidieron un proyecto. Decidí enfocarlo en un caso real (un consultorio optométrico), conversando directamente con la usuaria final para levantar requerimientos y entender qué necesitaba y cómo lo quería.</p>
          </div>
          <div>
            <h4 class="text-white font-semibold mb-2">Herramientas utilizadas</h4>
            <div class="flex flex-wrap gap-2">
              <span class="px-3 py-1 rounded-lg bg-slate-800 text-cyan-300 font-mono text-xs">React</span>
              <span class="px-3 py-1 rounded-lg bg-slate-800 text-cyan-300 font-mono text-xs">Vite</span>
              <span class="px-3 py-1 rounded-lg bg-slate-800 text-cyan-300 font-mono text-xs">Tailwind CSS</span>
              <span class="px-3 py-1 rounded-lg bg-slate-800 text-cyan-300 font-mono text-xs">Supabase</span>
              <span class="px-3 py-1 rounded-lg bg-slate-800 text-cyan-300 font-mono text-xs">GitHub</span>
              <span class="px-3 py-1 rounded-lg bg-slate-800 text-cyan-300 font-mono text-xs">Vercel</span>
              <span class="px-3 py-1 rounded-lg bg-slate-800 text-cyan-300 font-mono text-xs">Visual Studio Code</span>
            </div>
          </div>
          <div>
            <h4 class="text-white font-semibold mb-1.5">Entregables y evidencias</h4>
            <p class="text-slate-300">Aplicación web desplegada y funcional disponible en <a href="https://my-vision-care.vercel.app/" target="_blank" rel="noopener noreferrer" class="text-cyan-400 underline hover:text-cyan-300">my-vision-care.vercel.app</a>.</p>
          </div>
          <div class="bg-cyan-500/10 border border-cyan-500/20 rounded-xl p-4">
            <h4 class="text-cyan-300 font-semibold mb-1">Aprendizajes</h4>
            <p class="text-slate-300 text-sm">Comprender cómo crear soluciones digitales enfocadas en una necesidad específica de un negocio real y transformar procesos manuales en herramientas web útiles y organizadas.</p>
          </div>
        `
      },
      'serviteca': {
        badge: 'Personal · En desarrollo',
        title: 'Serviteca',
        liveUrl: 'https://servicentro-eta.vercel.app/',
        content: `
          <div>
            <h4 class="text-white font-semibold mb-1.5">Contexto y necesidad</h4>
            <p class="text-slate-300">Proyecto enfocado en organizar la recepción de clientes en una serviteca de estación de gasolina. Actualmente se manejan formatos en hojas físicas para servicios como balanceo, cambios de aceite y mecánica en general, lo que genera desorden y vacíos de información al momento de enviar los datos a facturación y contabilidad.</p>
          </div>
          <div>
            <h4 class="text-white font-semibold mb-1.5">Objetivo</h4>
            <p class="text-slate-300">Conectar la operación diaria en una plataforma web donde el <strong class="text-white">Líder de patio</strong> registre la recepción del vehículo, el <strong class="text-white">Mecánico</strong> agregue los servicios realizados y <strong class="text-white">Contabilidad / Facturación</strong> pueda visualizar toda la información completa para facturar sin vacíos.</p>
          </div>
          <div>
            <h4 class="text-white font-semibold mb-1.5">Estado actual y roles implementados</h4>
            <p class="text-slate-300 mb-3">El proyecto se encuentra en desarrollo (aún falta la landing page). Por el momento se ha avanzado en la estructura de usuarios por rol:</p>
            <ul class="list-disc list-inside space-y-1 text-slate-300 text-sm">
              <li><strong class="text-cyan-300">Líder de patio:</strong> gestión inicial de los clientes y vehículos que solicitan servicio.</li>
              <li><strong class="text-amber-300">Mecánico:</strong> registro de los trabajos y servicios realizados a cada vehículo.</li>
              <li><strong class="text-emerald-300">Contabilidad / Facturación:</strong> visualización centralizada para administrar y facturar lo ejecutado.</li>
            </ul>
          </div>
          <div>
            <h4 class="text-white font-semibold mb-1.5">Entregables y evidencias</h4>
            <p class="text-slate-300">Avance desplegado en <a href="https://servicentro-eta.vercel.app/" target="_blank" rel="noopener noreferrer" class="text-emerald-400 underline hover:text-emerald-300">servicentro-eta.vercel.app</a>.</p>
          </div>
          <div class="bg-amber-500/10 border border-amber-500/20 rounded-xl p-4">
            <h4 class="text-amber-300 font-semibold mb-1">Nota editable (en progreso)</h4>
            <p class="text-slate-300 text-sm">Aquí podrás agregar la lista definitiva de herramientas utilizadas, el proceso técnico detallado y capturas reales de la aplicación una vez finalices la landing page y completes las pruebas.</p>
          </div>
        `
      }
    };

    const modal = document.getElementById('project-modal');
    const modalBadge = document.getElementById('modal-badge');
    const modalTitle = document.getElementById('modal-title');
    const modalContent = document.getElementById('modal-content');
    const modalLiveLink = document.getElementById('modal-live-link');

    function openProjectModal(projectId) {
      const data = projectsData[projectId];
      if (!data) return;

      modalBadge.textContent = data.badge;
      modalTitle.textContent = data.title;
      modalContent.innerHTML = data.content;
      modalLiveLink.href = data.liveUrl;

      modal.classList.remove('hidden');
      modal.classList.add('flex');
      document.body.classList.add('overflow-hidden');
    }

    function closeProjectModal() {
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      document.body.classList.remove('overflow-hidden');
    }

    // Cerrar modal al hacer clic fuera del cuadro
    modal.addEventListener('click', (e) => {
      if (e.target === modal) {
        closeProjectModal();
      }
    });

    // Cerrar modal con tecla Escape
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && !modal.classList.contains('hidden')) {
        closeProjectModal();
      }
    });
  </script>
</body>
</html>
