<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
    <!-- TAG SEO FONDAMENTALI PER TORINO -->
    <title>Ristrutturazioni Chiavi in Mano Torino | AA Ristrutturazioni</title>
    <meta name="description" content="Impresa edile specializzata in ristrutturazioni appartamenti chiavi in mano a Torino e provincia. Preventivo gratuito con rendering 3D incluso. Scopri i prezzi!">
    <meta name="keywords" content="ristrutturazioni torino, ristrutturazione chiavi in mano torino, impresa edile torino, rifacimento bagno torino, preventivo ristrutturazione torino">
    <link rel="canonical" href="https://aaristrutturazioni.it">
    
    <!-- DATI STRUTTURATI JSON-LD (Fanno capire a Google chi sei e dove operi) -->
    <script type="application/ld+json">
    {
      "@context": "https://schema.org",
      "@type": "HomeAndConstructionBusiness",
      "name": "AA Ristrutturazioni Torino",
      "image": "https://unsplash.com",
      "@id": "https://aaristrutturazioni.it",
      "url": "https://aaristrutturazioni.it",
      "telephone": "+393331234567",
      "priceRange": "$$$",
      "address": {
        "@type": "PostalAddress",
        "streetAddress": "Via Roma",
        "addressLocality": "Torino",
        "postalCode": "10121",
        "addressRegion": "TO",
        "addressCountry": "IT"
      },
      "geo": {
        "@type": "GeoCoordinates",
        "latitude": 45.0703,
        "longitude": 7.6869
      },
      "openingHoursSpecification": {
        "@type": "OpeningHoursSpecification",
        "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"],
        "opens": "08:00",
        "closes": "18:30"
      },
      "areaServed": [
        {"@type": "AdministrativeArea", "name": "Torino"},
        {"@type": "AdministrativeArea", "name": "Collegno"},
        {"@type": "AdministrativeArea", "name": "Moncalieri"},
        {"@type": "AdministrativeArea", "name": "Rivoli"},
        {"@type": "AdministrativeArea", "name": "Nichelino"}
      ]
    }
    </script>

    <style>
        :root {
            --primary: #ff6b00; /* Arancione Edilizia Moderno */
            --dark: #22252a;    /* Antracite Scuro */
            --light: #f8f9fa;   /* Sfondo Grigio Chiaro */
            --text: #333333;
            --white: #ffffff;
        }

        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Tahoma, sans-serif; scroll-behavior: smooth; }
        body { background-color: var(--light); color: var(--text); line-height: 1.6; }
        
        /* Menu di Navigazione */
        header { background-color: var(--dark); padding: 20px; position: sticky; top: 0; z-index: 1000; box-shadow: 0 4px 12px rgba(0,0,0,0.1); }
        .nav-container { max-width: 1200px; margin: 0 auto; display: flex; justify-content: space-between; align-items: center; }
        .logo { color: var(--white); font-size: 1.6rem; font-weight: bold; text-transform: uppercase; text-decoration: none; }
        .logo span { color: var(--primary); }
        nav a { color: #ccc; text-decoration: none; margin-left: 20px; font-weight: 500; transition: color 0.3s; }
        nav a:hover { color: var(--primary); }

        /* Sezione Hero / Copertina */
        .hero { background: linear-gradient(rgba(34,37,42,0.85), rgba(34,37,42,0.85)), url('https://unsplash.com') no-repeat center center/cover; height: 75vh; display: flex; align-items: center; justify-content: center; text-align: center; color: var(--white); padding: 0 20px; }
        .hero-content { max-width: 850px; }
        .hero h1 { font-size: 3.2rem; margin-bottom: 20px; font-weight: 800; text-transform: uppercase; letter-spacing: -1px; }
        .hero p { font-size: 1.3rem; margin-bottom: 35px; color: #ddd; }
        
        .btn { display: inline-block; background-color: var(--primary); color: var(--white); padding: 16px 35px; border-radius: 6px; text-decoration: none; font-weight: bold; text-transform: uppercase; transition: background 0.3s, transform 0.2s; box-shadow: 0 4px 15px rgba(255,107,0,0.3); }
        .btn:hover { background-color: #e05e00; transform: translateY(-2px); }

        /* Struttura Sezioni */
        section { padding: 90px 20px; max-width: 1200px; margin: 0 auto; }
        .section-title { text-align: center; font-size: 2.4rem; color: var(--dark); margin-bottom: 50px; text-transform: uppercase; font-weight: 700; }
        .section-title::after { content: ''; display: block; width: 70px; height: 5px; background-color: var(--primary); margin: 15px auto 0; border-radius: 3px; }

        /* Griglia Servizi SEO-Oriented */
        .services-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 30px; }
        .service-card { background: var(--white); padding: 35px; border-radius: 8px; box-shadow: 0 5px 20px rgba(0,0,0,0.04); border-top: 4px solid var(--dark); transition: all 0.3s; }
        .service-card:hover { transform: translateY(-5px); border-top-color: var(--primary); }
        .service-card h3 { margin-bottom: 15px; color: var(--dark); font-size: 1.4rem; }

        /* Sezione Interattiva Render 3D / Modulo */
        .render-container { background: var(--white); border-radius: 12px; box-shadow: 0 10px 40px rgba(0,0,0,0.06); overflow: hidden; display: grid; grid-template-columns: 1fr 1fr; margin-top: 30px; }
        .info-side { background-color: var(--dark); color: #ffffff; padding: 50px; display: flex; flex-direction: column; justify-content: center; }
        .info-side h2 { color: var(--primary); font-size: 2rem; margin-bottom: 20px; }
        .instructions-list { list-style: none; margin-top: 25px; }
        .instructions-list li { margin-bottom: 15px; padding-left: 30px; position: relative; }
        .instructions-list li::before { content: "✔"; position: absolute; left: 0; color: var(--primary); font-weight: bold; }
        .form-side { padding: 50px; }
        .form-group { margin-bottom: 20px; }
        .form-group label { display: block; margin-bottom: 8px; font-weight: 600; font-size: 0.9rem; }
        .form-control { width: 100%; padding: 12px; border: 2px solid #e2e8f0; border-radius: 6px; font-size: 1rem; }
        .form-control:focus { outline: none; border-color: var(--primary); }
        .file-dropzone { border: 2px dashed var(--primary); background: #fffaf7; padding: 25px; text-align: center; border-radius: 6px; position: relative; cursor: pointer; }
        .file-dropzone input[type="file"] { position: absolute; width: 100%; height: 100%; top: 0; left: 0; opacity: 0; cursor: pointer; }

        /* Sezione Prima/Dopo (Portfolio Visivo) */
        .bg-white-section { background-color: var(--white); width: 100%; max-width: 100% !important; padding: 90px 20px; }
        .portfolio-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); gap: 30px; max-width: 1200px; margin: 0 auto; }
        .portfolio-item { background: var(--light); border-radius: 8px; overflow: hidden; box-shadow: 0 4px 15px rgba(0,0,0,0.05); }
        .portfolio-img-container { display: flex; }
        .portfolio-img-container img { width: 50%; height: 200px; object-fit: cover; }
        .portfolio-desc { padding: 20px; font-weight: 700; color: var(--dark); text-align: center; }

        /* Sezione Recensioni Clienti */
        .reviews-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 30px; }
        .review-card { background: var(--white); padding: 30px; border-radius: 8px; box-shadow: 0 4px 15px rgba(0,0,0,0.03); border-left: 4px solid var(--primary); position: relative; }
        .stars { color: #ffbc00; font-size: 1.2rem; margin-bottom: 10px; }
        .review-text { font-style: italic; color: #555; margin-bottom: 15px; }
        .review-author { font-weight: bold; color: var(--dark); font-size: 0.95rem; }
        .review-author span { color: #777; font-weight: normal; font-size: 0.85rem; }

        /* Footer */
        footer { background-color: #1a1c1e; color: #888; padding: 50px 20px; text-align: center; font-size: 0.9rem; border-top: 1px solid #2d3135; }
        footer a { color: var(--primary); text-decoration: none; }

        @media (max-width: 768px) {
            .hero h1 { font-size: 2.2rem; }
            .render-container { grid-template-columns: 1fr; }
            .nav-container { flex-direction: column; gap: 15px; }
            nav a { margin: 0 10px; }
            .info-side, .form-side { padding: 30px; }
        }
    </style>
</head>
<body>

    <!-- Intestazione e Menu Semplificato (Ideale per non disperdere la SEO) -->
    <header>
        <div class="nav-container">
            <a href="#" class="logo">AA <span>Ristrutturazioni</span></a>
            <nav>
                <a href="#servizi">Servizi</a>
                <a href="#lavori">I Nostri Lavori</a>
                <a href="#render3d">Richiedi Render 3D</a>
                <a href="#recensioni">Recensioni</a>
            </nav>
        </div>
    </header>

    <!-- Impatto Visivo SEO: Parole chiave precise sopra la linea di piega -->
    <div class="hero">
        <div class="hero-content">
            <h1>Ristrutturazioni Chiavi in Mano a Torino e Provincia</h1>
            <p>Rinnoviamo il tuo appartamento con prezzi chiari, materiali d'eccellenza e gestione burocratica inclusa. Guarda la tua casa in 3D prima di iniziare!</p>
            <a href="#render3d" class="btn">Richiedi un Progetto 3D Gratuito</a>
        </div>
    </div>

    <!-- Sezione 1: Servizi Ottimizzati Local SEO -->
    <section id="servizi">
        <h2 class="section-title">Impresa Edile Specializzata a Torino</h2>
        <div class="services-grid">
            <div class="service-card">
