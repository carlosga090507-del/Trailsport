# Trailsport
Trabajo
```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TrailSport - Rutas Deportivas Temáticas</title>
    <style>
        /* Paleta de colores Futurista */
        :root {
            --bg-dark: #050914;
            --panel-bg: rgba(10, 15, 30, 0.6);
            --neon-cyan: #0ff;
            --neon-magenta: #f0f;
            --neon-green: #0f0;
            --text-main: #f0f4f8;
            --text-muted: #8b9bb4;
            --font-main: 'Segoe UI', system-ui, -apple-system, sans-serif;
        }

        /* Configuración Base */
        * { margin: 0; padding: 0; box-sizing: border-box; }

        body {
            background-color: var(--bg-dark);
            color: var(--text-main);
            font-family: var(--font-main);
            overflow-x: hidden;
            line-height: 1.6;
            background: linear-gradient(45deg, #050914, #0a1128, #050914);
            background-size: 400% 400%;
            animation: gradientBG 15s ease infinite;
        }

        @keyframes gradientBG {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        /* Efectos de Texto */
        h1, h2, h3 { text-transform: uppercase; letter-spacing: 3px; font-weight: 800; }
        
        .glitch-text {
            color: #fff;
            text-shadow: 2px 0 var(--neon-magenta), -2px 0 var(--neon-cyan);
            animation: glitch 3s infinite alternate;
        }

        @keyframes glitch {
            0%, 100% { text-shadow: 2px 0 var(--neon-magenta), -2px 0 var(--neon-cyan); }
            50% { text-shadow: -2px 0 var(--neon-magenta), 2px 0 var(--neon-cyan); }
        }

        .glow-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3.5rem;
            color: var(--text-main);
            text-shadow: 0 0 10px rgba(0, 255, 255, 0.3);
        }

        /* Contenedores */
        .container { max-width: 1200px; margin: 0 auto; padding: 0 20px; }

        /* Navegación Superior */
        header {
            position: fixed;
            top: 0; width: 100%; z-index: 999;
            background: rgba(5, 9, 20, 0.85);
            backdrop-filter: blur(15px);
            border-bottom: 1px solid rgba(0, 255, 255, 0.2);
            padding: 15px 0;
        }
        nav { display: flex; justify-content: space-between; align-items: center; }
        nav .logo { font-size: 1.8rem; font-weight: 900; color: var(--text-main); letter-spacing: 2px; }
        nav .logo span { color: var(--neon-cyan); }
        nav ul { list-style: none; display: flex; align-items: center; gap: 25px; }
        nav a { 
            color: var(--text-main); 
            text-decoration: none; 
            text-transform: uppercase; 
            font-size: 0.8rem;
            letter-spacing: 1px;
            transition: 0.3s;
        }
        nav a:hover { color: var(--neon-cyan); }

        /* Botón Instagram Dinámico */
        .btn-social {
            background: rgba(255, 0, 255, 0.15);
            border: 1px solid var(--neon-magenta);
            color: #fff;
            padding: 10px 20px;
            border-radius: 4px;
            font-size: 0.75rem;
            font-weight: bold;
            text-decoration: none;
            text-transform: uppercase;
            transition: all 0.3s ease;
            box-shadow: 0 0 15px rgba(255, 0, 255, 0.2);
        }
        .btn-social:hover {
            background: var(--neon-magenta);
            box-shadow: 0 0 25px var(--neon-magenta);
            transform: translateY(-2px);
        }

        /* Sección Hero */
        .hero {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding-top: 80px;
        }
        .hero h1 { font-size: 4.5rem; margin-bottom: 20px; line-height: 1.1; }
        .hero p { font-size: 1.2rem; color: var(--text-muted); max-width: 750px; margin-bottom: 40px; }

        /* Botón de Acción Principal */
        .btn-core {
            background: transparent;
            color: var(--neon-cyan);
            border: 2px solid var(--neon-cyan);
            padding: 18px 45px;
            font-size: 1rem;
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 4px;
            cursor: pointer;
            border-radius: 0;
            transition: 0.4s;
            box-shadow: 0 0 15px rgba(0, 255, 255, 0.1);
        }
        .btn-core:hover {
            background: var(--neon-cyan);
            color: var(--bg-dark);
            box-shadow: 0 0 30px var(--neon-cyan);
            transform: scale(1.05);
        }

        /* Secciones Generales */
        section { padding: 120px 0; }

        /* Grid de Servicios */
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 40px;
        }

        /* Tarjetas de Servicio */
        .card {
            background: var(--panel-bg);
            border: 1px solid rgba(255,255,255,0.05);
            border-left: 4px solid var(--neon-cyan);
            padding: 40px 30px;
            backdrop-filter: blur(10px);
            transition: all 0.4s ease;
        }
        .card:hover {
            transform: translateY(-10px) translateX(5px);
            background: rgba(15, 25, 45, 0.8);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4);
        }
        .card h3 { color: #fff; margin-bottom: 15px; font-size: 1.4rem; }
        .card p { color: var(--text-muted); margin-bottom: 30px; min-height: 80px; }
        
        .price-tag {
            font-size: 2rem;
            font-weight: 900;
            color: var(--neon-magenta);
            margin-bottom: 25px;
            display: block;
        }
        .price-tag span { font-size: 0.8rem; color: var(--text-muted); font-weight: normal; }

        /* Botón de Compra Interactivo */
        .btn-buy {
            width: 100%;
            padding: 15px;
            background: transparent;
            color: var(--neon-magenta);
            border: 1px solid var(--neon-magenta);
            text-transform: uppercase;
            font-weight: bold;
            letter-spacing: 2px;
            cursor: pointer;
            transition: 0.3s;
        }
        .btn-buy:hover {
            background: var(--neon-magenta);
            color: #fff;
            box-shadow: 0 0 20px rgba(255, 0, 255, 0.4);
        }

        /* Lista de Perfiles */
        .cyber-list { display: grid; grid-template-columns: repeat(auto-fit, minmax(400px, 1fr)); gap: 20px; list-style: none; }
        .cyber-list li {
            background: rgba(255, 255, 255, 0.03);
            border-bottom: 1px solid rgba(0, 255, 255, 0.1);
            padding: 20px;
            transition: 0.3s;
        }
        .cyber-list li:hover { background: rgba(0, 255, 255, 0.05); }
        .cyber-list strong { color: var(--neon-cyan); display: block; margin-bottom: 8px; font-size: 1.1rem; }

        /* Footer */
        footer {
            text-align: center;
            padding: 80px 20px;
            background: #020408;
            border-top: 1px solid rgba(255,255,255,0.05);
        }
        .footer-logo { font-size: 2rem; font-weight: 900; margin-bottom: 20px; }
        .footer-logo span { color: var(--neon-cyan); }

        @media (max-width: 768px) {
            .hero h1 { font-size: 2.8rem; }
            .cyber-list { grid-template-columns: 1fr; }
            nav ul { display: none; }
        }
    </style>
</head>
<body>

    <header>
        <div class="container">
            <nav>
                <div class="logo">TRAIL<span>SPORT</span></div>
                <ul>
                    <li><a href="#inicio">Inicio</a></li>
                    <li><a href="#proyecto">Proyecto</a></li>
                    <li><a href="#servicios">Servicios</a></li>
                    <li><a href="#equipo">Equipo</a></li>
                    <li><a href="https://www.instagram.com/vivetrailsport_2026?igsh=MWc0eHE5bzBzdXBkbg==" target="_blank" class="btn-social">Instagram</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <section id="inicio" class="hero container">
        <h2 style="color: var(--neon-magenta); font-size: 1rem; margin-bottom: 20px; letter-spacing: 5px;">SISTEMA OPERATIVO TFG</h2>
        <h1 class="glitch-text">TRAILSPORT</h1>
        <p>Expertos en la creación de rutas deportivas temáticas en Mazagón. Fusionamos el ejercicio físico con la inmersión cultural y natural del entorno de Huelva.</p>
        <button class="btn-core" onclick="document.getElementById('servicios').scrollIntoView({behavior: 'smooth'})">
            Explorar Rutas
        </button>
    </section>

    <section id="proyecto" style="background: rgba(0,0,0,0.2);">
        <div class="container">
            <h2 class="glow-title">ESTRUCTURA DEL PROYECTO</h2>
            <div class="grid">
                <div class="card">
                    <h3>Propuesta</h3>
                    <p>Desarrollo de experiencias turísticas sostenibles enfocadas en el Guía del Medio Natural. Fomento del patrimonio local a través del deporte.</p>
                </div>
                <div class="card">
                    <h3>Forma Jurídica</h3>
                    <p>Sociedad Limitada (S.L.). Gestión profesional del capital con responsabilidad limitada, asegurando la viabilidad del proyecto a largo plazo.</p>
                </div>
                <div class="card">
                    <h3>Ubicación</h3>
                    <p>Mazagón, Huelva. Un entorno privilegiado con acceso directo a dunas, playas y la biodiversidad del Parque Natural de Doñana.</p>
                </div>
            </div>
        </div>
    </section>

    <section id="servicios">
        <div class="container">
            <h2 class="glow-title">MÓDULOS DE AVENTURA</h2>
            <div class="grid">
                <div class="card">
                    <h3>Senderismo</h3>
                    <p>Rutas interpretativas, nocturnas y temáticas diseñadas para descubrir los secretos del terreno.</p>
                    <div class="price-tag">15€ <span>/ persona</span></div>
                    <button class="btn-buy" onclick="window.open('https://www.instagram.com/vivetrailsport_2026', '_blank')">Reservar Ahora</button>
                </div>
                <div class="card">
                    <h3>Cicloturismo</h3>
                    <p>Iniciación y rutas avanzadas en BTT por senderos naturales con soporte técnico incluido.</p>
                    <div class="price-tag">25€ <span>/ jornada</span></div>
                    <button class="btn-buy" onclick="window.open('https://www.instagram.com/vivetrailsport_2026', '_blank')">Reservar Ahora</button>
                </div>
                <div class="card">
                    <h3>Rutas Ecuestres</h3>
                    <p>Paseos a caballo por la orilla del mar y rutas por el pinar. Conexión total con la fauna local.</p>
                    <div class="price-tag">50€ <span>/ sesión</span></div>
                    <button class="btn-buy" onclick="window.open('https://www.instagram.com/vivetrailsport_2026', '_blank')">Reservar Ahora</button>
                </div>
                <div class="card">
                    <h3>Rutas Acuáticas</h3>
                    <p>Experiencias en Kayak y Paddle Surf explorando la biodiversidad de nuestra costa.</p>
                    <div class="price-tag">40€ <span>/ alquiler pack</span></div>
                    <button class="btn-buy" onclick="window.open('https://www.instagram.com/vivetrailsport_2026', '_blank')">Reservar Ahora</button>
                </div>
                <div class="card">
                    <h3>Multiaventura</h3>
                    <p>Pack combinado de rappel, orientación y retos deportivos para grupos y empresas.</p>
                    <div class="price-tag">25€ <span>/ desde</span></div>
                    <button class="btn-buy" onclick="window.open('https://www.instagram.com/vivetrailsport_2026', '_blank')">Reservar Ahora</button>
                </div>
                <div class="card">
                    <h3>Pack Combinado</h3>
                    <p>La experiencia TrailSport completa: rutas mixtas de tierra y agua en un solo día.</p>
                    <div class="price-tag">90€ <span>/ Full Day</span></div>
                    <button class="btn-buy" style="border-color: var(--neon-cyan); color: var(--neon-cyan);" onclick="window.open('https://www.instagram.com/vivetrailsport_2026', '_blank')">Reserva VIP</button>
                </div>
            </div>
        </div>
    </section>

    <section id="target">
        <div class="container">
            <h2 class="glow-title">CLIENTES OBJETIVO</h2>
            <ul class="cyber-list">
                <li><strong>Jóvenes y Adultos</strong> Enfoque en el bienestar físico y la desconexión mental.</li>
                <li><strong>Centros Educativos</strong> Diversión dirigida al aprendizaje del medio natural.</li>
                <li><strong>Empresas (Team Building)</strong> Dinámicas de grupo para fortalecer la cohesión.</li>
                <li><strong>Inclusión Social</strong> Programas adaptados para personas con diversidad funcional.</li>
            </ul>
        </div>
    </section>

    <section id="equipo">
        <div class="container">
            <h2 class="glow-title">EQUIPO DIRECTIVO</h2>
            <div class="card" style="max-width: 700px; margin: 0 auto; text-align: center; border-left: none; border-bottom: 4px solid var(--neon-green);">
                <p style="font-size: 1.2rem; letter-spacing: 2px; color: var(--text-main);">
                    Irene Gómez &nbsp;|&nbsp; Carlos González &nbsp;|&nbsp; Rafael González<br>
                    Javier Vicente &nbsp;|&nbsp; Álvaro Ramos &nbsp;|&nbsp; Urtzi Bilbao
                </p>
                <div style="margin-top: 40px;">
                    <p style="color: var(--neon-cyan); font-weight: bold; text-transform: uppercase;">Tutorización: Javier Cruz López</p>
                    <p style="font-size: 0.9rem; color: var(--text-muted); margin-top: 5px;">I.E.S. Carabelas - Mazagón</p>
                </div>
            </div>
        </div>
    </section>

    <footer>
        <div class="container">
            <div class="footer-logo">TRAIL<span>SPORT</span></div>
            <p style="color: var(--text-muted); margin-bottom: 30px;">Técnico en Guía del Medio Natural y de Tiempo Libre</p>
            <a href="https://www.instagram.com/vivetrailsport_2026?igsh=MWc0eHE5bzBzdXBkbg==" target="_blank" class="btn-social">Síguenos en Instagram</a>
            <p style="margin-top: 50px; font-size: 0.8rem; opacity: 0.4;">© 2026 Proyecto TrailSport. Todos los derechos reservados.</p>
        </div>
    </footer>

</body>
</html>
