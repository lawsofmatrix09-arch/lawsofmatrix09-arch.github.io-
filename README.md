<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Illyrian — Private House &amp; Estate Care</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bodoni+Moda:ital,opsz,wght@0,6..96,400;0,6..96,500;0,6..96,600;0,6..96,700;1,6..96,400;1,6..96,500&family=Jost:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --black:#080706;
    --black-2:#121110;
    --black-3:#1a1815;
    --gold:#c9a463;
    --gold-bright:#e8cf94;
    --gold-deep:#8a6d3a;
    --gold-line:rgba(201,164,99,0.28);
    --cream:#f3ecdd;
    --muted:rgba(243,236,221,0.58);
    --muted-2:rgba(243,236,221,0.38);
    --serif:'Bodoni Moda', serif;
    --sans:'Jost', sans-serif;
    --ease:cubic-bezier(.22,1,.36,1);
  }

  *{margin:0;padding:0;box-sizing:border-box;}
  html{scroll-behavior:smooth;}

  body{
    background:var(--black);
    color:var(--cream);
    font-family:var(--sans);
    font-weight:300;
    overflow-x:hidden;
    -webkit-font-smoothing:antialiased;
  }

  ::selection{background:var(--gold);color:var(--black);}

  ::-webkit-scrollbar{width:10px;}
  ::-webkit-scrollbar-track{background:var(--black);}
  ::-webkit-scrollbar-thumb{background:linear-gradient(var(--gold-deep),var(--gold));border-radius:10px;}

  /* grain overlay */
  .grain{
    position:fixed;inset:0;z-index:999;pointer-events:none;
    opacity:0.05;mix-blend-mode:overlay;
    background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='120' height='120'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
  }

  a{color:inherit;text-decoration:none;}
  img{max-width:100%;display:block;}

  .wrap{max-width:1240px;margin:0 auto;padding:0 40px;}
  .eyebrow{
    font-family:var(--sans);
    font-size:12px;
    letter-spacing:0.35em;
    text-transform:uppercase;
    color:var(--gold);
    font-weight:500;
  }

  .ornament{
    display:flex;align-items:center;justify-content:center;gap:14px;
    color:var(--gold);
  }
  .ornament .line{height:1px;width:60px;background:linear-gradient(90deg,transparent,var(--gold-line));}
  .ornament .line.r{background:linear-gradient(90deg,var(--gold-line),transparent);}
  .ornament svg{width:14px;height:14px;flex-shrink:0;}

  /* ============ NAV ============ */
  header{
    position:fixed;top:0;left:0;right:0;z-index:500;
    padding:30px 0;
    transition:all .5s var(--ease);
    border-bottom:1px solid transparent;
  }
  header.scrolled{
    padding:16px 0;
    background:rgba(8,7,6,0.86);
    backdrop-filter:blur(14px);
    border-bottom:1px solid var(--gold-line);
  }
  nav{
    display:flex;align-items:center;justify-content:space-between;
    max-width:1240px;margin:0 auto;padding:0 40px;
  }
  .brand{
    font-family:var(--serif);
    font-size:24px;
    letter-spacing:0.18em;
    font-weight:600;
    color:var(--cream);
  }
  .brand span{color:var(--gold);}
  .nav-links{
    display:flex;gap:44px;list-style:none;
  }
  .nav-links a{
    font-size:12.5px;letter-spacing:0.14em;text-transform:uppercase;
    color:var(--muted);
    position:relative;
    padding-bottom:4px;
    transition:color .3s;
  }
  .nav-links a::after{
    content:'';position:absolute;left:0;bottom:0;width:0;height:1px;background:var(--gold);
    transition:width .35s var(--ease);
  }
  .nav-links a:hover{color:var(--gold-bright);}
  .nav-links a:hover::after{width:100%;}

  .nav-cta{
    border:1px solid var(--gold-line);
    padding:11px 26px;
    font-size:11.5px;letter-spacing:0.16em;text-transform:uppercase;
    color:var(--gold-bright);
    transition:all .35s var(--ease);
  }
  .nav-cta:hover{background:var(--gold);color:var(--black);border-color:var(--gold);}

  .burger{display:none;flex-direction:column;gap:5px;cursor:pointer;background:none;border:none;}
  .burger span{width:26px;height:1px;background:var(--gold);}

  /* ============ HERO ============ */
  .hero{
    min-height:100vh;
    display:flex;flex-direction:column;align-items:center;justify-content:center;
    text-align:center;
    position:relative;
    padding:160px 24px 100px;
    background:
      radial-gradient(ellipse 70% 55% at 50% 18%, rgba(201,164,99,0.10), transparent 60%),
      radial-gradient(ellipse 90% 60% at 50% 100%, rgba(201,164,99,0.06), transparent 60%),
      var(--black);
    overflow:hidden;
  }
  .hero::before{
    content:'';position:absolute;inset:0;
    background-image:
      linear-gradient(var(--gold-line) 1px, transparent 1px),
      linear-gradient(90deg, var(--gold-line) 1px, transparent 1px);
    background-size:64px 64px;
    opacity:0.05;
    mask-image:radial-gradient(ellipse 60% 50% at 50% 40%, black, transparent);
  }
  .particle{
    position:absolute;border-radius:50%;
    background:var(--gold);
    opacity:0;
    animation:rise linear infinite;
  }
  @keyframes rise{
    0%{transform:translateY(0) scale(0.6);opacity:0;}
    10%{opacity:0.7;}
    90%{opacity:0.35;}
    100%{transform:translateY(-620px) scale(1);opacity:0;}
  }

  .hero-inner{position:relative;z-index:2;}
  .hero .eyebrow{
    opacity:0;animation:fadeUp .9s var(--ease) .1s forwards;
    display:block;margin-bottom:26px;
  }
  .hero h1{
    font-family:var(--serif);
    font-weight:600;
    font-size:clamp(64px,13vw,168px);
    line-height:0.92;
    letter-spacing:0.02em;
    background:linear-gradient(180deg,var(--gold-bright) 5%, var(--gold) 40%, var(--gold-deep) 95%);
    -webkit-background-clip:text;background-clip:text;color:transparent;
    opacity:0;animation:fadeUp 1.1s var(--ease) .25s forwards;
    filter:drop-shadow(0 6px 40px rgba(201,164,99,0.18));
  }
  .hero h2{
    font-family:var(--serif);
    font-style:italic;
    font-weight:400;
    font-size:clamp(18px,2.6vw,28px);
    color:var(--muted);
    margin-top:22px;
    opacity:0;animation:fadeUp 1s var(--ease) .45s forwards;
  }
  .hero-cta{
    margin-top:52px;
    display:flex;gap:20px;align-items:center;justify-content:center;flex-wrap:wrap;
    opacity:0;animation:fadeUp 1s var(--ease) .6s forwards;
  }
  .btn-solid{
    background:linear-gradient(135deg,var(--gold-bright),var(--gold) 60%,var(--gold-deep));
    color:var(--black);
    padding:16px 38px;
    font-size:12.5px;letter-spacing:0.18em;text-transform:uppercase;font-weight:500;
    transition:transform .4s var(--ease), box-shadow .4s var(--ease);
    box-shadow:0 8px 30px rgba(201,164,99,0.18);
  }
  .btn-solid:hover{transform:translateY(-3px);box-shadow:0 14px 40px rgba(201,164,99,0.32);}
  .btn-ghost{
    border:1px solid var(--gold-line);
    padding:16px 34px;
    font-size:12.5px;letter-spacing:0.18em;text-transform:uppercase;color:var(--cream);
    transition:all .4s var(--ease);
  }
  .btn-ghost:hover{border-color:var(--gold);color:var(--gold-bright);}

  @keyframes fadeUp{
    from{opacity:0;transform:translateY(28px);}
    to{opacity:1;transform:translateY(0);}
  }

  .scroll-cue{
    position:absolute;bottom:40px;left:50%;transform:translateX(-50%);
    display:flex;flex-direction:column;align-items:center;gap:10px;
    opacity:0;animation:fadeUp 1s var(--ease) 1s forwards;
  }
  .scroll-cue .stem{width:1px;height:46px;background:linear-gradient(var(--gold),transparent);position:relative;overflow:hidden;}
  .scroll-cue .stem::after{
    content:'';position:absolute;top:-46px;left:0;width:1px;height:46px;background:var(--gold-bright);
    animation:drip 2.2s ease-in-out infinite;
  }
  @keyframes drip{ to{top:100%;} }
  .scroll-cue span{font-size:10px;letter-spacing:0.3em;text-transform:uppercase;color:var(--muted-2);}

  /* ============ MARQUEE ============ */
  .marquee{
    border-top:1px solid var(--gold-line);
    border-bottom:1px solid var(--gold-line);
    padding:22px 0;
    overflow:hidden;
    white-space:nowrap;
    background:var(--black-2);
  }
  .marquee-track{
    display:inline-flex;
    animation:scroll 32s linear infinite;
  }
  .marquee-track span{
    font-family:var(--serif);font-style:italic;font-weight:400;
    font-size:19px;color:var(--muted);
    padding:0 34px;
    display:inline-flex;align-items:center;gap:34px;
  }
  .marquee-track span::after{content:'✦';color:var(--gold);font-style:normal;font-size:12px;}
  @keyframes scroll{
    from{transform:translateX(0);}
    to{transform:translateX(-50%);}
  }

  /* ============ SECTION SHARED ============ */
  section{padding:150px 0;position:relative;}
  .section-head{text-align:center;max-width:640px;margin:0 auto 90px;}
  .section-head .eyebrow{display:block;margin-bottom:18px;}
  .section-head h2{
    font-family:var(--serif);font-weight:600;font-size:clamp(36px,5vw,58px);
    line-height:1.08;color:var(--cream);
  }
  .section-head p{
    margin-top:20px;color:var(--muted);font-size:16px;font-weight:300;line-height:1.7;
  }

  .reveal{opacity:0;transform:translateY(34px);transition:opacity .9s var(--ease), transform .9s var(--ease);}
  .reveal.in{opacity:1;transform:translateY(0);}

  /* ============ SERVICES ============ */
  .services-grid{
    display:grid;grid-template-columns:repeat(3,1fr);gap:1px;
    background:var(--gold-line);
    border:1px solid var(--gold-line);
  }
  .service-card{
    background:var(--black);
    padding:52px 40px;
    transition:background .5s var(--ease);
    position:relative;
  }
  .service-card:hover{background:var(--black-3);}
  .service-card .num{
    font-family:var(--serif);font-style:italic;color:var(--gold-deep);font-size:14px;margin-bottom:28px;
  }
  .service-card svg{width:34px;height:34px;stroke:var(--gold);margin-bottom:26px;}
  .service-card h3{
    font-family:var(--serif);font-weight:600;font-size:23px;margin-bottom:14px;color:var(--cream);
  }
  .service-card p{color:var(--muted);font-size:14.5px;line-height:1.75;font-weight:300;}

  /* ============ PHILOSOPHY ============ */
  .philosophy{background:var(--black-2);}
  .phil-grid{
    display:grid;grid-template-columns:0.9fr 1.1fr;gap:90px;align-items:center;
  }
  .phil-visual{
    aspect-ratio:4/5;
    position:relative;
    background:
      radial-gradient(circle at 30% 20%, rgba(201,164,99,0.22), transparent 55%),
      linear-gradient(155deg, var(--black-3), var(--black) 70%);
    border:1px solid var(--gold-line);
    display:flex;align-items:center;justify-content:center;
    overflow:hidden;
  }
  .phil-visual::before{
    content:'';position:absolute;inset:18px;border:1px solid var(--gold-line);
  }
  .phil-visual .mono{
    font-family:var(--serif);font-size:130px;color:var(--gold);opacity:0.9;font-weight:500;
  }
  .phil-text .quote{
    font-family:var(--serif);font-style:italic;font-weight:500;
    font-size:clamp(26px,3vw,36px);line-height:1.45;color:var(--cream);
    margin-bottom:34px;
  }
  .phil-text .quote::before{content:'“';color:var(--gold);}
  .phil-text .quote::after{content:'”';color:var(--gold);}
  .phil-text p.body{color:var(--muted);font-size:15.5px;line-height:1.85;margin-bottom:44px;}
  .stat-row{display:flex;gap:56px;}
  .stat h4{
    font-family:var(--serif);font-size:38px;color:var(--gold-bright);font-weight:600;
  }
  .stat span{
    display:block;margin-top:6px;font-size:11.5px;letter-spacing:0.14em;text-transform:uppercase;color:var(--muted-2);
  }

  /* ============ PROCESS ============ */
  .process-grid{
    display:grid;grid-template-columns:repeat(4,1fr);gap:50px;
  }
  .process-step{position:relative;padding-top:26px;border-top:1px solid var(--gold-line);}
  .process-step .roman{
    font-family:var(--serif);font-style:italic;font-size:16px;color:var(--gold);letter-spacing:0.08em;margin-bottom:22px;display:block;
  }
  .process-step h3{
    font-family:var(--serif);font-size:22px;font-weight:600;margin-bottom:12px;
  }
  .process-step p{color:var(--muted);font-size:14.5px;line-height:1.75;}

  /* ============ TESTIMONIALS ============ */
  .testimonials{background:var(--black-2);}
  .test-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1px;background:var(--gold-line);border:1px solid var(--gold-line);}
  .test-card{background:var(--black-2);padding:48px 38px;}
  .test-card .stars{color:var(--gold);letter-spacing:4px;font-size:13px;margin-bottom:24px;}
  .test-card p.quote{
    font-family:var(--serif);font-style:italic;font-size:18px;line-height:1.7;color:var(--cream);margin-bottom:30px;
  }
  .test-card .who{font-size:12px;letter-spacing:0.12em;text-transform:uppercase;color:var(--muted-2);}

  /* ============ CONTACT ============ */
  .contact-grid{
    display:grid;grid-template-columns:1fr 1.15fr;gap:90px;
  }
  .contact-info h2{
    font-family:var(--serif);font-weight:600;font-size:clamp(34px,4vw,50px);margin-bottom:26px;line-height:1.1;
  }
  .contact-info p{color:var(--muted);font-size:15.5px;line-height:1.85;margin-bottom:44px;max-width:400px;}
  .info-line{
    display:flex;gap:18px;align-items:flex-start;padding:20px 0;border-top:1px solid var(--gold-line);
  }
  .info-line:last-child{border-bottom:1px solid var(--gold-line);}
  .info-line svg{width:18px;height:18px;stroke:var(--gold);margin-top:2px;flex-shrink:0;}
  .info-line .lab{font-size:11px;letter-spacing:0.14em;text-transform:uppercase;color:var(--muted-2);margin-bottom:4px;}
  .info-line .val{font-size:15.5px;color:var(--cream);}

  form{display:flex;flex-direction:column;gap:26px;}
  .form-row{display:grid;grid-template-columns:1fr 1fr;gap:26px;}
  .field{display:flex;flex-direction:column;gap:10px;}
  .field label{font-size:11px;letter-spacing:0.14em;text-transform:uppercase;color:var(--muted-2);}
  .field input, .field select, .field textarea{
    background:transparent;
    border:none;border-bottom:1px solid var(--gold-line);
    padding:10px 2px;
    font-family:var(--sans);font-size:15px;color:var(--cream);
    transition:border-color .35s;
  }
  .field select option{background:var(--black-2);color:var(--cream);}
  .field input:focus, .field select:focus, .field textarea:focus{
    outline:none;border-color:var(--gold);
  }
  .field textarea{resize:none;min-height:90px;font-family:var(--sans);}
  .field input::placeholder, .field textarea::placeholder{color:var(--muted-2);}
  form .btn-solid{align-self:flex-start;border:none;cursor:pointer;margin-top:10px;}
  .form-note{font-size:12.5px;color:var(--muted-2);margin-top:-8px;}

  /* ============ FOOTER ============ */
  footer{
    border-top:1px solid var(--gold-line);
    padding:70px 0 34px;
  }
  .foot-top{
    display:flex;justify-content:space-between;align-items:flex-start;flex-wrap:wrap;gap:40px;
    padding-bottom:50px;
  }
  .foot-brand .brand{display:block;margin-bottom:14px;}
  .foot-brand p{color:var(--muted-2);font-size:13.5px;max-width:280px;line-height:1.7;}
  .foot-links{display:flex;gap:80px;flex-wrap:wrap;}
  .foot-col h5{font-size:11px;letter-spacing:0.14em;text-transform:uppercase;color:var(--gold);margin-bottom:18px;}
  .foot-col a{display:block;font-size:14px;color:var(--muted);margin-bottom:12px;transition:color .3s;}
  .foot-col a:hover{color:var(--gold-bright);}
  .foot-bottom{
    display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:16px;
    padding-top:30px;border-top:1px solid var(--gold-line);
    font-size:12px;color:var(--muted-2);letter-spacing:0.04em;
  }
  .foot-bottom .social{display:flex;gap:18px;}
  .foot-bottom .social a{width:34px;height:34px;border:1px solid var(--gold-line);border-radius:50%;display:flex;align-items:center;justify-content:center;transition:all .3s;}
  .foot-bottom .social a:hover{border-color:var(--gold);background:rgba(201,164,99,0.08);}
  .foot-bottom .social svg{width:14px;height:14px;stroke:var(--gold);}

  /* ============ RESPONSIVE ============ */
  @media (max-width:980px){
    .nav-links, .nav-cta{display:none;}
    .burger{display:flex;}
    .services-grid{grid-template-columns:1fr;}
    .phil-grid, .contact-grid{grid-template-columns:1fr;gap:50px;}
    .process-grid{grid-template-columns:1fr 1fr;}
    .test-grid{grid-template-columns:1fr;}
    .form-row{grid-template-columns:1fr;}
    section{padding:100px 0;}
    .stat-row{gap:36px;}
  }
  @media (max-width:560px){
    .wrap, nav{padding:0 22px;}
    .process-grid{grid-template-columns:1fr;}
    .foot-top{flex-direction:column;}
  }
</style>
</head>
<body>

<div class="grain"></div>

<header id="siteHeader">
  <nav>
    <div class="brand">ILLYRIAN<span>.</span></div>
    <ul class="nav-links">
      <li><a href="#services">Services</a></li>
      <li><a href="#philosophy">Philosophy</a></li>
      <li><a href="#process">Process</a></li>
      <li><a href="#testimonials">Testimonials</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
    <a href="#contact" class="nav-cta">Reserve</a>
    <button class="burger" id="burger" aria-label="menu"><span></span><span></span><span></span></button>
  </nav>
</header>

<!-- ============ HERO ============ -->
<section class="hero">
  <div id="particles"></div>
  <div class="hero-inner">
    <span class="eyebrow">By Appointment Only · Est. 2014</span>
    <h1>ILLYRIAN</h1>
    <h2>The quiet art of an immaculate home</h2>
    <div class="hero-cta">
      <a href="#contact" class="btn-solid">Request a Consultation</a>
      <a href="#services" class="btn-ghost">View Services</a>
    </div>
  </div>
  <div class="scroll-cue"><div class="stem"></div><span>Scroll</span></div>
</section>

<div class="marquee">
  <div class="marquee-track" id="marqueeTrack">
    <span>Bespoke Attention</span>
    <span>Discreet Service</span>
    <span>Uncompromising Standards</span>
    <span>White&#8209;Glove Care</span>
    <span>Bespoke Attention</span>
    <span>Discreet Service</span>
    <span>Uncompromising Standards</span>
    <span>White&#8209;Glove Care</span>
  </div>
</div>

<!-- ============ SERVICES ============ -->
<section id="services">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow">What We Offer</span>
      <h2>A Standard of Care, Not a Checklist</h2>
      <p>Every residence is different. Our services are calibrated to the fabrics, finishes, and rhythms of your home — never a generic routine.</p>
    </div>

    <div class="services-grid">
      <div class="service-card reveal">
        <span class="num">01</span>
        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 21c0-6 4-9 8-9s8 3 8 9"/><circle cx="12" cy="7" r="4"/></svg>
        <h3>Residential Estates</h3>
        <p>Full-home deep care attentive to fine furnishings, textiles, stone, and art — handled by a dedicated, vetted team.</p>
      </div>
      <div class="service-card reveal">
        <span class="num">02</span>
        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 21h18M6 21V8l6-4 6 4v13M10 21v-6h4v6"/></svg>
        <h3>Corporate &amp; Boutique</h3>
        <p>Discreet maintenance for private offices, galleries, and showrooms — scheduled around your hours, never disruptive.</p>
      </div>
      <div class="service-card reveal">
        <span class="num">03</span>
        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2l2.5 6.5L21 11l-6.5 2.5L12 20l-2.5-6.5L3 11l6.5-2.5z"/></svg>
        <h3>Post-Event Restoration</h3>
        <p>Same-night turnaround after private events and soirées, returning every room to its original composure by morning.</p>
      </div>
      <div class="service-card reveal">
        <span class="num">04</span>
        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 12l9-9 9 9M5 10v10h14V10"/></svg>
        <h3>Move-In / Move-Out</h3>
        <p>White-glove preparation for new occupancy or handover, so a space is presented — or received — flawlessly.</p>
      </div>
      <div class="service-card reveal">
        <span class="num">05</span>
        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3v3M12 18v3M4.2 4.2l2.1 2.1M17.7 17.7l2.1 2.1M3 12h3M18 12h3M4.2 19.8l2.1-2.1M17.7 6.3l2.1-2.1"/><circle cx="12" cy="12" r="4"/></svg>
        <h3>Seasonal Deep Clean</h3>
        <p>A quarterly intensive service — from ceiling to baseboard — that preserves a home's finishes for the long term.</p>
      </div>
      <div class="service-card reveal">
        <span class="num">06</span>
        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2l7 4v6c0 5-3.5 8.5-7 10-3.5-1.5-7-5-7-10V6z"/></svg>
        <h3>Concierge Care</h3>
        <p>An ongoing relationship with a dedicated house team who come to know your preferences as their own.</p>
      </div>
    </div>
  </div>
</section>

<!-- ============ PHILOSOPHY ============ -->
<section id="philosophy" class="philosophy">
  <div class="wrap phil-grid">
    <div class="phil-visual reveal">
      <span class="mono">I</span>
    </div>
    <div class="phil-text reveal">
      <span class="eyebrow" style="display:block;margin-bottom:22px;">Our Philosophy</span>
      <p class="quote">Cleanliness is not a task performed upon a home. It is a respect shown toward it.</p>
      <p class="body">Illyrian was founded on a simple conviction: that the finest homes deserve care as considered as their design. Our teams are trained in the handling of marble, silk, lacquer, and heirloom pieces — and bound, always, to absolute discretion. We do not send strangers into your home. We send the same trusted team, every time.</p>
      <div class="stat-row">
        <div class="stat"><h4>12+</h4><span>Years in Service</span></div>
        <div class="stat"><h4>500+</h4><span>Estates Cared For</span></div>
        <div class="stat"><h4>100%</h4><span>Discretion</span></div>
      </div>
    </div>
  </div>
</section>

<!-- ============ PROCESS ============ -->
<section id="process">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow">How It Works</span>
      <h2>A Considered Process</h2>
      <p>From first consultation to ongoing care, every step is unhurried and precise.</p>
    </div>
    <div class="process-grid">
      <div class="process-step reveal">
        <span class="roman">I.</span>
        <h3>Consultation</h3>
        <p>A private walkthrough to understand your home, materials, and standards — no obligation, no rush.</p>
      </div>
      <div class="process-step reveal">
        <span class="roman">II.</span>
        <h3>Bespoke Plan</h3>
        <p>We compose a care plan and schedule suited entirely to your residence and routine.</p>
      </div>
      <div class="process-step reveal">
        <span class="roman">III.</span>
        <h3>White-Glove Execution</h3>
        <p>A dedicated team arrives, trained in the specific needs of your home's finishes and furnishings.</p>
      </div>
      <div class="process-step reveal">
        <span class="roman">IV.</span>
        <h3>Ongoing Care</h3>
        <p>A single point of contact oversees your account, refining the plan as your needs evolve.</p>
      </div>
    </div>
  </div>
</section>

<!-- ============ TESTIMONIALS ============ -->
<section id="testimonials" class="testimonials">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow">Client Word</span>
      <h2>Spoken Quietly, Meant Sincerely</h2>
    </div>
    <div class="test-grid">
      <div class="test-card reveal">
        <div class="stars">★★★★★</div>
        <p class="quote">They treat our home the way we would treat it ourselves — perhaps more carefully.</p>
        <div class="who">— Private Residence, Society Hill</div>
      </div>
      <div class="test-card reveal">
        <div class="stars">★★★★★</div>
        <p class="quote">The same two faces every visit. No explaining ourselves twice. That alone is worth the fee.</p>
        <div class="who">— Longstanding Client Since 2019</div>
      </div>
      <div class="test-card reveal">
        <div class="stars">★★★★★</div>
        <p class="quote">Our gallery has never looked better before an opening. Illyrian simply understands presentation.</p>
        <div class="who">— Private Gallery Owner</div>
      </div>
    </div>
  </div>
</section>

<!-- ============ CONTACT ============ -->
<section id="contact">
  <div class="wrap contact-grid">
    <div class="contact-info reveal">
      <span class="eyebrow">Get In Touch</span>
      <h2 style="margin-top:20px;">Begin With a Private Consultation</h2>
      <p>Tell us a little about your home. A member of our team will respond personally within one business day.</p>

      <div class="info-line">
        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.9v3a2 2 0 0 1-2.2 2 19.8 19.8 0 0 1-8.6-3 19.5 19.5 0 0 1-6-6 19.8 19.8 0 0 1-3-8.7A2 2 0 0 1 4.1 2h3a2 2 0 0 1 2 1.7c.1.9.3 1.8.6 2.7a2 2 0 0 1-.5 2.1L8 9.7a16 16 0 0 0 6 6l1.2-1.2a2 2 0 0 1 2.1-.5c.9.3 1.8.5 2.7.6a2 2 0 0 1 1.7 2.1z"/></svg>
        <div><div class="lab">Telephone</div><div class="val">(215) 555-0142</div></div>
      </div>
      <div class="info-line">
        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round"><path d="M4 4h16v16H4z"/><path d="M22 6l-10 7L2 6"/></svg>
        <div><div class="lab">Email</div><div class="val">enquiries@illyrian.co</div></div>
      </div>
      <div class="info-line">
        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><path d="M12 6v6l4 2"/></svg>
        <div><div class="lab">Hours</div><div class="val">By appointment, seven days a week</div></div>
      </div>
    </div>

    <form id="bookingForm">
      <div class="form-row">
        <div class="field"><label>Full Name</label><input type="text" placeholder="Your name" required></div>
        <div class="field"><label>Phone</label><input type="tel" placeholder="(215) 000-0000"></div>
      </div>
      <div class="form-row">
        <div class="field"><label>Email</label><input type="email" placeholder="you@email.com" required></div>
        <div class="field">
          <label>Property Type</label>
          <select>
            <option>Private Residence</option>
            <option>Estate</option>
            <option>Corporate / Boutique</option>
            <option>Other</option>
          </select>
        </div>
      </div>
      <div class="field"><label>Preferred Date</label><input type="date"></div>
      <div class="field"><label>Message</label><textarea placeholder="Tell us about your home and needs..."></textarea></div>
      <button type="submit" class="btn-solid">Request Consultation</button>
      <div class="form-note" id="formNote"></div>
    </form>
  </div>
</section>

<!-- ============ FOOTER ============ -->
<footer>
  <div class="wrap">
    <div class="foot-top">
      <div class="foot-brand">
        <span class="brand">ILLYRIAN<span>.</span></span>
        <p>Private house and estate care, for those who notice the difference.</p>
      </div>
      <div class="foot-links">
        <div class="foot-col">
          <h5>Navigate</h5>
          <a href="#services">Services</a>
          <a href="#philosophy">Philosophy</a>
          <a href="#process">Process</a>
          <a href="#contact">Contact</a>
        </div>
        <div class="foot-col">
          <h5>Services</h5>
          <a href="#services">Residential Estates</a>
          <a href="#services">Corporate &amp; Boutique</a>
          <a href="#services">Concierge Care</a>
        </div>
      </div>
    </div>
    <div class="foot-bottom">
      <span id="year"></span>
      <div class="social">
        <a href="#" aria-label="Instagram"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.4"><rect x="3" y="3" width="18" height="18" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r="0.8" fill="currentColor"/></svg></a>
        <a href="#" aria-label="Mail"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.4"><path d="M4 4h16v16H4z"/><path d="M22 6l-10 7L2 6"/></svg></a>
      </div>
    </div>
  </div>
</footer>

<script>
  // year
  document.getElementById('year').textContent = '© ' + new Date().getFullYear() + ' Illyrian. All rights reserved.';

  // header scroll state
  const header = document.getElementById('siteHeader');
  window.addEventListener('scroll', () => {
    header.classList.toggle('scrolled', window.scrollY > 40);
  });

  // reveal on scroll
  const io = new IntersectionObserver((entries) => {
    entries.forEach((e, i) => {
      if(e.isIntersecting){
        setTimeout(() => e.target.classList.add('in'), i * 60);
        io.unobserve(e.target);
      }
    });
  }, {threshold:0.15});
  document.querySelectorAll('.reveal').forEach(el => io.observe(el));

  // hero particles
  const pField = document.getElementById('particles');
  for(let i=0;i<24;i++){
    const p = document.createElement('div');
    p.className = 'particle';
    const size = Math.random()*3+1.5;
    p.style.width = size+'px';
    p.style.height = size+'px';
    p.style.left = Math.random()*100+'%';
    p.style.bottom = '-20px';
    p.style.animationDuration = (10 + Math.random()*10)+'s';
    p.style.animationDelay = (Math.random()*12)+'s';
    pField.appendChild(p);
  }

  // mobile burger -> simple toggle of nav links as a dropdown
  const burger = document.getElementById('burger');
  const navLinks = document.querySelector('.nav-links');
  burger.addEventListener('click', () => {
    const open = navLinks.style.display === 'flex';
    navLinks.style.display = open ? 'none' : 'flex';
    navLinks.style.cssText += 'position:fixed;top:70px;left:0;right:0;flex-direction:column;background:rgba(8,7,6,0.97);padding:30px 40px;gap:24px;border-bottom:1px solid rgba(201,164,99,0.28);';
  });

  // form submit
  const form = document.getElementById('bookingForm');
  const note = document.getElementById('formNote');
  form.addEventListener('submit', (e) => {
    e.preventDefault();
    note.textContent = 'Thank you — your request has been received. We will be in touch within one business day.';
    note.style.color = 'var(--gold)';
    form.reset();
  });
</script>

</body>
</html>
