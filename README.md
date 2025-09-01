# instalaciones
Mantenimiento
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Mi Sitio — Página de Inicio</title>
  <meta name="description" content="Landing page moderna y responsive." />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg: #0b1020;
      --bg-soft:#121935;
      --text:#e6e8ef;
      --muted:#abb3c7;
      --primary:#7c5cff;
      --accent:#00d1b2;
      --card:#0f1530;
      --ring: rgba(124,92,255,.35);
      --shadow: 0 10px 30px rgba(0,0,0,.35);
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0; font-family:Inter, system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, Noto Sans, "Helvetica Neue", Arial, "Apple Color Emoji", "Segoe UI Emoji";
      color:var(--text); background: radial-gradient(1000px 500px at 80% -100px, rgba(124,92,255,.15), transparent 60%),
      radial-gradient(800px 400px at -10% -150px, rgba(0,209,178,.12), transparent 60%), var(--bg);
      line-height:1.6;
    }
    a{color:var(--text); text-decoration:none}
    .container{max-width:1100px; margin:0 auto; padding:0 20px}
    header{position:sticky; top:0; z-index:40; backdrop-filter:saturate(1.2) blur(8px); background:rgba(11,16,32,.6); border-bottom:1px solid rgba(255,255,255,.06)}
    .nav{display:flex; align-items:center; justify-content:space-between; height:64px}
    .brand{display:flex; gap:.6rem; align-items:center; font-weight:800; letter-spacing:.2px}
    .logo{width:34px; height:34px; border-radius:10px; background:linear-gradient(135deg,var(--primary),var(--accent)); box-shadow:0 6px 18px rgba(124,92,255,.35)}
    .nav-links{display:flex; gap:1rem}
    .nav-links a{padding:.55rem .8rem; border-radius:12px; color:var(--muted)}
    .nav-links a:hover{background:rgba(255,255,255,.06); color:var(--text)}
    .btn{display:inline-flex; align-items:center; gap:.5rem; padding:.8rem 1.1rem; background:linear-gradient(135deg, var(--primary), #5a37ff); border:none; color:#fff; border-radius:14px; box-shadow:0 10px 24px var(--ring); cursor:pointer; font-weight:700}
    .btn:hover{transform:translateY(-1px)}
    .ghost{background:transparent; border:1px solid rgba(255,255,255,.15); color:var(--text); box-shadow:none}
    .hero{padding:72px 0 36px}
    .hero .content{display:grid; grid-template-columns: 1.2fr 1fr; gap:48px; align-items:center}
    .badge{display:inline-flex; gap:.5rem; align-items:center; color:var(--accent); background:rgba(0,209,178,.08); border:1px solid rgba(0,209,178,.25); padding:.35rem .6rem; border-radius:999px; font-weight:700; font-size:.82rem}
    h1{font-size: clamp(2rem, 3.5vw + .8rem, 3.25rem); line-height:1.1; margin:.6rem 0 1rem}
    p.lead{color:var(--muted); font-size: clamp(1rem, .4vw + .9rem, 1.2rem)}
    .cta{display:flex; gap:.6rem; flex-wrap:wrap; margin-top:1.2rem}
    .hero-visual{position:relative}
    .glass{background:linear-gradient(180deg, rgba(255,255,255,.08), rgba(255,255,255,.02)); border:1px solid rgba(255,255,255,.12); border-radius:18px; box-shadow:var(--shadow)}
    .card{padding:18px}
    .hero-card{display:grid; gap:12px}
    .kpis{display:grid; grid-template-columns: repeat(3,1fr); gap:10px}
    .kpi{background:var(--card); border:1px solid rgba(255,255,255,.08); border-radius:14px; padding:12px}
    .kpi .num{font-size:1.4rem; font-weight:800}
    .floating{position:absolute; inset:auto 0 -22px auto; transform:rotate(-3deg)}

    .section{padding:64px 0}
    .section h2{font-size: clamp(1.6rem, 1.8vw + .8rem, 2.2rem); margin:0 0 12px}
    .muted{color:var(--muted)}

    .grid{display:grid; gap:18px}
    .grid.cols-3{grid-template-columns: repeat(auto-fit, minmax(240px, 1fr))}

    .feature{background:var(--card); border:1px solid rgba(255,255,255,.08); border-radius:18px; padding:18px; transition:.2s}
    .feature:hover{transform:translateY(-2px)}

    .about{display:grid; grid-template-columns:1.1fr 1fr; gap:28px; align-items:center}
    .about img{width:100%; border-radius:18px; border:1px solid rgba(255,255,255,.12)}

    .contact{display:grid; grid-template-columns:1fr 1fr; gap:24px}
    .field{display:grid; gap:6px}
    .input{background:rgba(255,255,255,.04); border:1px solid rgba(255,255,255,.14); color:var(--text); padding:.9rem 1rem; border-radius:12px}
    textarea.input{min-height:140px; resize:vertical}

    footer{padding:36px 0; color:var(--muted); border-top:1px solid rgba(255,255,255,.06)}

    .tag{font-size:.8rem; padding:.25rem .55rem; border-radius:999px; border:1px dashed rgba(255,255,255,.2); color:var(--muted)}

    @media (max-width: 900px){
      .hero .content{grid-template-columns:1fr}
      .about{grid-template-columns:1fr}
      .contact{grid-template-columns:1fr}
      .floating{position:static; transform:none; margin-top:12px}
    }
  </style>
</head>
<body>
  <header>
    <div class="container nav">
      <a class="brand" href="#inicio" aria-label="Inicio">
        <span class="logo" aria-hidden="true"></span>
        <span>Mi Sitio</span>
      </a>
      <nav class="nav-links" aria-label="Principal">
        <a href="#features">Características</a>
        <a href="#sobre">Sobre</a>
        <a href="#contacto">Contacto</a>
        <a href="https://wa.me/521234567890?text=Hola%20quiero%20más%20información" target="_blank" class="btn" style="padding:.55rem .9rem">WhatsApp</a>
      </nav>
    </div>
  </header>

  <main id="inicio" class="hero container">
    <div class="content">
      <div>
        <span class="badge">🚀 Nuevo: plantilla lista para usar</span>
        <h1>Una página web moderna, rápida y bonita</h1>
        <p class="lead">Usa esta landing como base para tu proyecto. Es 100% responsive, accesible y fácil de personalizar.
        </p>
        <div class="cta">
          <a id="cta" class="btn" href="https://wa.me/521234567890?text=Hola%20quiero%20una%20demo" target="_blank">Solicitar demo por WhatsApp</a>
          <a class="btn ghost" href="#features">Ver características</a>
        </div>
        <div class="muted" style="margin-top:10px; font-size:.9rem">Sin frameworks • Un solo archivo • SEO básico</div>
      </div>

      <div class="hero-visual">
        <div class="glass card hero-card" role="img" aria-label="Vista previa de panel con estadísticas">
          <div style="display:flex; justify-content:space-between; align-items:center">
            <strong>Panel</strong>
            <span class="tag">v1.0</span>
          </div>
          <div class="kpis">
            <div class="kpi"><div class="num">3.2k</div><div class="muted">Visitas</div></div>
            <div class="kpi"><div class="num">128</div><div class="muted">Clientes</div></div>
            <div class="kpi"><div class="num">99.9%</div><div class="muted">Uptime</div></div>
          </div>
        </div>
        <div class="floating glass card" style="width:min(420px, 100%);">
          <strong style="display:block">Integraciones</strong>
          <div style="display:flex; gap:10px; flex-wrap:wrap; margin-top:10px">
            <span class="tag">API</span>
            <span class="tag">Pagos</span>
            <span class="tag">Analytics</span>
            <span class="tag">CRM</span>
            <span class="tag">Correo</span>
            <span class="tag">WhatsApp</span>
          </div>
        </div>
      </div>
    </div>
  </main>

  <section id="features" class="section">
    <div class="container">
      <h2>Características</h2>
      <p class="muted">Todo lo que necesitas para lanzar rápido.</p>
      <div class="grid cols-3" style="margin-top:14px">
        <article class="feature">
          <h3>Rendimiento</h3>
          <p>HTML y CSS puros, sin dependencias pesadas. Carga veloz en dispositivos móviles.</p>
        </article>
        <article class="feature">
          <h3>Accesibilidad</h3>
          <p>Etiquetas ARIA, buen contraste y navegación por teclado.</p>
        </article>
        <article class="feature">
          <h3>SEO básico</h3>
          <p>Metadatos listos para indexación y enlaces semánticos.</p>
        </article>
        <article class="feature">
          <h3>Secciones útiles</h3>
          <p>Hero, características, sobre nosotros, contacto y pie de página.</p>
        </article>
        <article class="feature">
          <h3>Estilo personalizable</h3>
          <p>Modifica los colores en <code>:root</code> para adaptar tu marca en segundos.</p>
        </article>
        <article class="feature">
          <h3>Listo para producción</h3>
          <p>Código limpio, responsive y fácil de mantener.</p>
        </article>
      </div>
    </div>
  </section>

  <section id="sobre" class="section" style="padding-top:24px">
    <div class="container about">
      <div>
        <h2>Sobre nosotros</h2>
        <p class="muted">Somos un equipo que construye productos digitales hermosos y eficientes. Esta plantilla es un punto de partida para tu proyecto o negocio.</p>
        <ul>
          <li>✔ Diseño moderno</li>
          <li>✔ Código accesible</li>
          <li>✔ Soporte para múltiples secciones</li>
        </ul>
      </div>
      <img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?q=80&w=1600&auto=format&fit=crop" alt="Escritorio con laptop y código" loading="lazy" />
    </div>
  </section>

  <section id="contacto" class="section" aria-labelledby="contacto-title">
    <div class="container">
      <h2 id="contacto-title">Contacto</h2>
      <p class="muted">¿Listo para empezar? Escríbenos directamente por WhatsApp.</p>
      <div class="cta" style="margin-top:14px">
        <a class="btn" href="https://wa.me/521234567890?text=Hola%20me%20interesa%20su%20servicio" target="_blank">Enviar mensaje por WhatsApp</a>
      </div>
    </div>
  </section>

  <footer>
    <div class="container" style="display:flex; align-items:center; justify-content:space-between; gap:12px; flex-wrap:wrap">
      <small>© <span id="year"></span> Mi Sitio. Todos los derechos reservados.</small>
      <div style="display:flex; gap:10px">
        <a class="tag" href="#">Términos</a>
        <a class="tag" href="#">Privacidad</a>
        <a class="tag" href="#">Soporte</a>
      </div>
    </div>
  </footer>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
