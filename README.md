<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mirador del Águila - Hotel Familiar en Mina Clavero</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.css">
    <style>
        :root {
            --verde-principal: #2d5a27;
            --verde-claro: #4a7c45;
            --calido: #f5e9d4;
            --beige: #e8dfca;
            --blanco: #ffffff;
            --texto-oscuro: #333333;
            --sombra: rgba(0, 0, 0, 0.1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            color: var(--texto-oscuro);
            background-color: var(--blanco);
            line-height: 1.6;
        }

        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header y Navegación */
        header {
            background-color: var(--blanco);
            box-shadow: 0 2px 15px var(--sombra);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
        }

        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .logo-img {
            height: 60px;
            width: auto;
            object-fit: contain;
        }

        .logo-text h1 {
            font-size: 1.8rem;
            color: var(--verde-principal);
            line-height: 1.2;
        }

        .logo-text .eslogan {
            font-size: 0.9rem;
            color: var(--verde-claro);
            font-style: italic;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 30px;
        }

        nav a {
            text-decoration: none;
            color: var(--texto-oscuro);
            font-weight: 600;
            font-size: 1rem;
            transition: color 0.3s;
            padding: 5px 0;
        }

        nav a:hover {
            color: var(--verde-principal);
            border-bottom: 2px solid var(--verde-claro);
        }

        .menu-toggle {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--verde-principal);
        }

        /* Sección Hero */
        .hero {
            height: 100vh;
            background: linear-gradient(rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.3)), 
                        url('https://i.postimg.cc/nVqZzjKx/FRENTE-HOTEL-ACTUALIZADO.jpg') center/cover no-repeat;
            display: flex;
            align-items: center;
            text-align: center;
            color: var(--blanco);
            margin-top: 90px;
            padding: 0 20px;
        }

        .hero-content {
            max-width: 800px;
            margin: 0 auto;
           
            padding: 40px;
            border-radius: 15px;
          
        }

        .hero h2 {
            font-size: 3.5rem;
            margin-bottom: 20px;
            text-shadow: 2px 2px 5px rgba(0, 0, 0, 0.5);
        }

        .hero p {
            font-size: 1.3rem;
            margin-bottom: 30px;
            text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.5);
        }

        .btn {
            display: inline-block;
            background-color: var(--verde-principal);
            color: var(--blanco);
            padding: 15px 30px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            font-size: 1.1rem;
            transition: all 0.3s;
            border: 2px solid var(--verde-principal);
        }

        .btn:hover {
            background-color: transparent;
            color: var(--verde-principal);
            background-color: rgba(255, 255, 255, 0.9);
        }

        /* Botón WhatsApp */
        .whatsapp-btn {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background-color: #25D366;
            color: white;
            width: 60px;
            height: 60px;
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 2rem;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
            z-index: 999;
            transition: all 0.3s;
            text-decoration: none;
        }

        .whatsapp-btn:hover {
            transform: scale(1.1);
            background-color: #128C7E;
        }

        /* Secciones generales */
        section {
            padding: 80px 0;
        }

        .section-title {
            text-align: center;
            margin-bottom: 50px;
            color: var(--verde-principal);
        }

        .section-title h2 {
            font-size: 2.5rem;
            position: relative;
            display: inline-block;
            padding-bottom: 15px;
        }

        .section-title h2::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 100px;
            height: 3px;
            background-color: var(--verde-claro);
        }

        /* Sección Nosotros */
        .about {
            background-color: var(--calido);
        }

        .about-content {
            display: flex;
            align-items: center;
            gap: 50px;
        }

        .about-text {
            flex: 1;
        }

        .about-text p {
            margin-bottom: 20px;
            font-size: 1.1rem;
        }

        .about-img {
            flex: 1;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 10px 30px var(--sombra);
        }

        .about-img img {
            width: 100%;
            height: 400px;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .about-img img:hover {
            transform: scale(1.05);
        }

        /* Sección Habitaciones */
        .rooms {
            background-color: var(--blanco);
        }

        .rooms-content {
            display: flex;
            align-items: center;
            gap: 50px;
            margin-bottom: 60px;
        }

        .rooms-text {
            flex: 1;
        }

        .rooms-text h3 {
            color: var(--verde-principal);
            font-size: 1.8rem;
            margin-bottom: 20px;
        }

        .rooms-text ul {
            list-style: none;
            padding-left: 0;
        }

        .rooms-text li {
            margin-bottom: 12px;
            font-size: 1.1rem;
            padding-left: 30px;
            position: relative;
        }

        .rooms-text li:before {
            content: "✓";
            color: var(--verde-claro);
            font-weight: bold;
            position: absolute;
            left: 0;
            font-size: 1.2rem;
        }

        .rooms-img {
            flex: 1;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 10px 30px var(--sombra);
        }

        .rooms-img img {
            width: 100%;
            height: 400px;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .rooms-img img:hover {
            transform: scale(1.05);
        }

        /* Carrousel */
        .carousel-section {
            background-color: var(--blanco);
        }

        .swiper {
            width: 100%;
            height: 500px;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 30px var(--sombra);
        }

        .swiper-slide {
            position: relative;
        }

        .swiper-slide img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .slide-caption {
            position: absolute;
            bottom: 30px;
            left: 30px;
            color: white;
            background-color: rgba(0, 0, 0, 0.6);
            padding: 15px 25px;
            border-radius: 10px;
            max-width: 70%;
        }

        /* Servicios */
        .services {
            background-color: var(--beige);
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }

        .service-card {
            background-color: var(--blanco);
            border-radius: 10px;
            padding: 30px;
            text-align: center;
            box-shadow: 0 5px 15px var(--sombra);
            transition: transform 0.3s;
            min-height: 300px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .service-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
        }

        .service-icon {
            font-size: 2.8rem;
            color: var(--verde-principal);
            margin-bottom: 20px;
            height: 60px;
        }

        .service-card h3 {
            margin-bottom: 15px;
            color: var(--verde-principal);
            font-size: 1.4rem;
        }

        .service-card ul {
            text-align: left;
            margin-top: 15px;
            padding-left: 20px;
        }

        .service-card li {
            margin-bottom: 8px;
            font-size: 0.95rem;
        }

        /* Contacto */
        .contact-info {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }

        .contact-item {
            display: flex;
            align-items: flex-start;
            gap: 15px;
            background-color: var(--calido);
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 5px 15px var(--sombra);
        }

        .contact-icon {
            font-size: 1.8rem;
            color: var(--verde-principal);
            min-width: 40px;
            text-align: center;
        }

        .contact-item h3 {
            margin-bottom: 10px;
            color: var(--verde-principal);
        }

        .owners-note {
            grid-column: 1 / -1;
            background-color: var(--verde-claro);
            color: white;
            padding: 25px;
            border-radius: 10px;
            text-align: center;
            margin-top: 20px;
            font-size: 1.1rem;
        }

        /* Footer */
        footer {
            background-color: var(--verde-principal);
            color: var(--blanco);
            padding: 50px 0 20px;
        }

        .footer-content {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-logo .logo-text h1 {
            color: var(--blanco);
        }

        .footer-logo .eslogan {
            color: var(--beige);
        }

        .social-links {
            display: flex;
            gap: 20px;
            margin-top: 20px;
        }

        .social-links a {
            color: var(--blanco);
            font-size: 1.5rem;
            transition: color 0.3s;
        }

        .social-links a:hover {
            color: var(--calido);
        }

        .footer-bottom {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            font-size: 0.9rem;
            color: var(--beige);
        }

        /* Responsive */
        @media (max-width: 992px) {
            .about-content, .rooms-content {
                flex-direction: column;
            }
            
            .hero h2 {
                font-size: 2.8rem;
            }
            
            nav ul {
                gap: 20px;
            }
            
            .hero-content {
                padding: 30px;
                margin: 0 20px;
            }
        }

        @media (max-width: 768px) {
            .menu-toggle {
                display: block;
            }
            
            nav ul {
                position: fixed;
                top: 90px;
                left: -100%;
                width: 100%;
                height: calc(100vh - 90px);
                background-color: var(--blanco);
                flex-direction: column;
                align-items: center;
                justify-content: flex-start;
                padding-top: 40px;
                transition: left 0.3s;
                gap: 30px;
            }
            
            nav ul.active {
                left: 0;
            }
            
            .hero h2 {
                font-size: 2.2rem;
            }
            
            .hero p {
                font-size: 1.1rem;
            }
            
            .section-title h2 {
                font-size: 2rem;
            }
            
            .swiper {
                height: 400px;
            }
            
            .services-grid {
                grid-template-columns: 1fr;
            }
        }

        @media (max-width: 576px) {
            .hero {
                margin-top: 70px;
                height: 80vh;
            }
            
            .logo-text h1 {
                font-size: 1.4rem;
            }
            
            .swiper {
                height: 300px;
            }
            
            .footer-content {
                flex-direction: column;
            }
            
            .contact-item {
                padding: 20px;
            }
            
            .hero-content {
                padding: 20px;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container header-container">
            <div class="logo">
                <div class="logo-img">
                    <img src="https://i.postimg.cc/tJQGtr4X/logo.png" alt="Logo Mirador del Águila" style="height: 60px; width: auto;">
                </div>
                <div class="logo-text">
                    <h1>MIRADOR DEL ÁGUILA</h1>
                    <p class="eslogan">Vistas que enamoran, descansos que renuevan</p>
                </div>
            </div>
            
            <div class="menu-toggle" id="menuToggle">
                <i class="fas fa-bars"></i>
            </div>
            
            <nav>
                <ul id="navMenu">
                    <li><a href="#inicio">Inicio</a></li>
                    <li><a href="#nosotros">Nuestro Hotel</a></li>
                    <li><a href="#habitaciones">Habitaciones</a></li>
                    <li><a href="#galeria">Galería</a></li>
                    <li><a href="#servicios">Servicios</a></li>
                    <li><a href="#contacto">Contacto</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Sección Hero (Inicio) -->
    <section class="hero" id="inicio">
        <div class="hero-content">
            <h2>Mirador del Águila</h2>
            
            <a href="#contacto" class="btn">Consultar Disponibilidad</a>
        </div>
    </section>

    <!-- Botón WhatsApp -->
    <a href="https://wa.me/549354315697646?text=Hola,%20me%20interesa%20hacer%20una%20reserva%20en%20Mirador%20del%20Águila" class="whatsapp-btn" target="_blank">
        <i class="fab fa-whatsapp"></i>
    </a>

    <!-- Sección Nosotros -->
    <section class="about" id="nosotros">
        <div class="container">
            <div class="section-title">
                <h2>Nuestro Hotel Familiar</h2>
            </div>
            <div class="about-content">
                <div class="about-text">
                    <p>Ubicado en el corazón de Mina Clavero, Córdoba, el <strong>Mirador del Águila</strong> es un hotel familiar atendido personalmente por sus dueños, <strong>Mabel y Antonio</strong>. Ofrecemos una experiencia única con las mejores vistas panorámicas de las sierras cordobesas.</p>
                    <p>Nuestro compromiso es brindarte una atención personalizada, cálida y familiar, asegurando que tu estadía sea inolvidable. Con más de 30 años en la hotelería, sabemos cómo hacerte sentir como en casa.</p>
                    <p><strong>📍 Aguaribay 1690 esquina Los Lirios, Mina Clavero, Córdoba, Argentina</strong></p>
                </div>
                <div class="about-img">
                    <img src="https://i.postimg.cc/bNLGFFBw/Screenshot-20251217-110913-Instagram.jpg" alt="Vista panorámica del Mirador del Águila">
                </div>
            </div>
        </div>
    </section>

    <!-- Sección Habitaciones (NUEVA) -->
    <section class="rooms" id="habitaciones">
        <div class="container">
            <div class="section-title">
                <h2>Nuestras Habitaciones</h2>
            </div>
            <div class="rooms-content">
                <div class="rooms-text">
                    <h3>Comodidad y Descanso Garantizado</h3>
                    <p>Nuestras habitaciones están diseñadas pensando en tu confort y descanso. Cada espacio combina funcionalidad, comodidad y las mejores vistas de Mina Clavero.</p>
                    
                    <h3 style="margin-top: 30px;">Características de nuestras habitaciones:</h3>
                    <ul>
                        <li>Baño privado completo en cada habitación</li>
                        <li>Aire acondicionado frío/calor para todas las estaciones</li>
                        <li>Frigobar para tus bebidas y alimentos</li>
                        <li>TV LED 
                        <li>Ropa de cama 
                        
                        
                        
                    </ul>
                </div>
                <div class="rooms-img">
                    <img src="https://i.postimg.cc/NMH9J6yq/IMG-20251217-WA0020.jpg" alt="Habitación del Mirador del Águila">
                </div>
            </div>
        </div>
    </section>

    <!-- Sección Carrousel -->
    <section class="carousel-section" id="galeria">
        <div class="container">
            <div class="section-title">
                <h2>Conocé Nuestras Instalaciones</h2>
            </div>
            
            <div class="swiper">
                <div class="swiper-wrapper">
                    <div class="swiper-slide">
                        <img src="https://i.postimg.cc/nVqZzjKx/FRENTE-HOTEL-ACTUALIZADO.jpg" alt="Frente actualizado del hotel Mirador del Águila">
                        <div class="slide-caption">
                            
                        </div>
                    </div>
                    <div class="swiper-slide">
                        <img src="https://i.postimg.cc/52fdgxhy/IMG-20251217-WA0026.jpg" alt="Vista panorámica del hotel">
                        <div class="slide-caption">
                            
                        </div>
                    </div>
                    <div class="swiper-slide">
                        <img src="https://i.postimg.cc/gJdsHT78/PILETRA-MINA.jpg" alt="Piscina del hotel">
                        <div class="slide-caption">
                            
                        </div>
                    </div>
                    <div class="swiper-slide">
                        <img src="https://i.postimg.cc/SQ5w4yYn/Screenshot-20251217-120204-Maps.jpg" alt="Área de recreación">
                        <div class="slide-caption">
                           
                        </div>
                    </div>
                    <div class="swiper-slide">
                        <img src="https://i.postimg.cc/QCzjFv6R/IMG-20251217-WA0025.jpg" alt="Hotel desde otra perspectiva">
                        <div class="slide-caption">
                            
                        </div>
                    </div>
                    <div class="swiper-slide">
                        <img src="https://i.postimg.cc/sDFCSp9G/Screenshot-20251217-120231-Maps.jpg" alt="Desayuno del hotel">
                        <div class="slide-caption">
                            </div>
                    </div>
                </div>
                <div class="swiper-pagination"></div>
                <div class="swiper-button-next"></div>
                <div class="swiper-button-prev"></div>
            </div>
        </div>
    </section>

    <!-- Sección Servicios -->
    <section class="services" id="servicios">
        <div class="container">
            <div class="section-title">
                <h2>Nuestros Servicios y Comodidades</h2>
            </div>
            
            <div class="services-grid">
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-bed"></i>
                    </div>
                    <h3>Habitaciones</h3>
                    <ul>
                        <li>Baño privado en todas las habitaciones</li>
                        <li>Aire acondicionado frío/calor</li>
                        <li>Frigobar</li>
                        <li>TV LED</li>
                    </ul>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-swimming-pool"></i>
                    </div>
                    <h3>Recreación y Espacios</h3>
                    <ul>
                        <li>Piscina amplia</li>
                        <li>Quincho con asador</li>
                        <li>Comedor compartido</li>
                        <li>Parque con juegos para niños</li>
                    </ul>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-wifi"></i>
                    </div>
                    <h3>Servicios Generales</h3>
                    <ul>
                        <li>Wi-Fi cubierto en todas las áreas</li>
                       <li>Mirador con vista panorámica 360º</li>
                    </ul>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-utensils"></i>
                    </div>
                    <h3>Alimentación</h3>
                    <ul>
                        <li>Desayuno completo incluido</li>
                        <li>Venta de helados y bebidas</li>
                    </ul>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-car"></i>
                    </div>
                    <h3>Estacionamiento</h3>
                    <ul>
                        <li>Cocheras cubiertas </li>
                       
                    </ul>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-users"></i>
                    </div>
                    <h3>Atención Personal</h3>
                    <ul>
                        <li>Atención personalizada por los dueños</li>
                        <li>Información turística</li>
                        <li>Ambiente familiar y cálido</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Sección Contacto -->
    <section id="contacto">
        <div class="container">
            <div class="section-title">
                <h2>Contacto y Reservas</h2>
            </div>
            
            <div class="contact-info">
                <div class="contact-item">
                    <div class="contact-icon">
                        <i class="fas fa-map-marker-alt"></i>
                    </div>
                    <div>
                        <h3>Dirección</h3>
                        <p><strong>Aguaribay 1690 esquina Los Lirios</strong><br>Mina Clavero, Córdoba<br>Argentina</p>
                    </div>
                </div>
                
                <div class="contact-item">
                    <div class="contact-icon">
                        <i class="fas fa-phone"></i>
                    </div>
                    <div>
                        <h3>Teléfonos</h3>
                        <p><strong>Fijo:</strong> 03544-472307<br>
                           <strong>Teléfono o Whatsapp:</strong> 351-2072707<br>
                           <strong>Teléfono o WhatsApp:</strong> 3543-697646</p>
                    </div>
                </div>
                
                <div class="contact-item">
                    <div class="contact-icon">
                        <i class="fas fa-envelope"></i>
                    </div>
                    <div>
                        <h3>Email</h3>
                        <p>miradordelaguila@hotmail.com</p>
                    </div>
                </div>
                
                <div class="owners-note">
                    <p><i class="fas fa-heart" style="margin-right: 10px;"></i> 
                    <strong>Atención personal por los dueños:</strong> Mabel y Antonio te esperan para brindarte una experiencia hotelera cálida y familiar. ¡Tu comodidad es nuestra prioridad!</p>
                </div>
            </div>
            <!-- PEGA ESTO en tu sección de contacto, después de los datos y antes del cierre del </div> -->

<div class="map-container" style="grid-column: 1 / -1; margin-top: 40px; background-color: var(--calido); padding: 30px; border-radius: 10px; box-shadow: 0 5px 15px rgba(0,0,0,0.1);">
    <h3 style="text-align: center; color: var(--verde-principal); margin-bottom: 25px; font-size: 1.8rem;">
        <i class="fas fa-map-marker-alt" style="color: var(--verde-claro); margin-right: 10px;"></i>
        Ubicación del Hotel
    </h3>
    
    <p style="text-align: center; margin-bottom: 20px; color: var(--texto-oscuro);">
        <i class="fas fa-map-pin" style="color: #e74c3c;"></i>
        <strong>Aguaribay 1690 esquina Los Lirios, Mina Clavero, Córdoba</strong>
    </p>
    
    <!-- TU MAPA DE GOOGLE MAPS -->
    <iframe 
        src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3393.504292068871!2d-65.00360692510148!3d-31.72943341145324!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x942d25df554ade13%3A0x27455f769f830e06!2sMirador%20del%20%C3%81guila!5e0!3m2!1ses-419!2sar!4v1766001168250!5m2!1ses-419!2sar" 
        width="100%" 
        height="450" 
        style="border:0; border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" 
        allowfullscreen="" 
        loading="lazy" 
        referrerpolicy="no-referrer-when-downgrade"
        title="Mapa de ubicación del Hotel Mirador del Águila en Mina Clavero">
    </iframe>
    
    <div style="display: flex; justify-content: center; gap: 15px; margin-top: 20px; flex-wrap: wrap;">
        <a href="https://maps.google.com/?q=Aguaribay+1690+Mina+Clavero+Córdoba" 
           target="_blank" 
           style="background-color: var(--verde-principal); color: white; padding: 12px 25px; border-radius: 50px; text-decoration: none; display: inline-flex; align-items: center; gap: 10px; font-weight: 600; transition: all 0.3s;">
            <i class="fas fa-directions"></i> Indicaciones en Google Maps
        </a>
        
        </a>
        
    </div>
</div>
        </div>
        
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-logo">
                    <div class="logo-text">
                        <h1>MIRADOR DEL ÁGUILA</h1>
                        <p class="eslogan">Hotel Familiar - Atendido por Mabel y Antonio</p>
                    </div>
                    <div class="social-links">
                        <a href="https://www.instagram.com/miradordelaguila/" target="_blank" title="Instagram">
                            <i class="fab fa-instagram"></i>
                        </a>
                        <a href="https://www.facebook.com/p/Mirador-del-%C3%81guila-Mina-Clavero-100064374806321/" target="_blank" title="Facebook">
                            <i class="fab fa-facebook"></i>
                        </a>
                        <a href="mailto:miradordelaguila@hotmail.com" title="Email">
                            <i class="fas fa-envelope"></i>
                        </a>
                        <a href="https://wa.me/549354315697646" target="_blank" title="WhatsApp">
                            <i class="fab fa-whatsapp"></i>
                        </a>
                    </div>
                </div>
                
                <div>
                    <h3>Enlaces Rápidos</h3>
                    <ul style="list-style: none; margin-top: 15px;">
                        <li style="margin-bottom: 10px;"><a href="#inicio" style="color: var(--beige); text-decoration: none;">Inicio</a></li>
                        <li style="margin-bottom: 10px;"><a href="#nosotros" style="color: var(--beige); text-decoration: none;">Nuestro Hotel</a></li>
                        <li style="margin-bottom: 10px;"><a href="#habitaciones" style="color: var(--beige); text-decoration: none;">Habitaciones</a></li>
                        <li style="margin-bottom: 10px;"><a href="#galeria" style="color: var(--beige); text-decoration: none;">Galería</a></li>
                        <li style="margin-bottom: 10px;"><a href="#servicios" style="color: var(--beige); text-decoration: none;">Servicios</a></li>
                        <li style="margin-bottom: 10px;"><a href="#contacto" style="color: var(--beige); text-decoration: none;">Contacto</a></li>
                    </ul>
                </div>
                
                <div>
                    <h3>Como Llegar</h3>
                    <p style="margin-top: 15px; color: var(--beige); max-width: 250px;">
                        En Mina Clavero, sobre calle Aguaribay 1690, esquina Los Lirios. A solo 3 cuadras del centro y a 4 cuadras del rio Mina Clavero.
                    </p>
                </div>
            </div>
            
            <div class="footer-bottom">
                <p>&copy; 2026 Mirador del Águila - Hotel Familiar en Mina Clavero. Todos los derechos reservados.</p>
                <p style="margin-top: 10px; font-size: 0.8rem;">Diseñado con ❤️ para ofrecerte la mejor experiencia en las Sierras de Córdoba</p>
            </div>
        </div>
    </footer>

    <!-- Scripts -->
    <script src="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.js"></script>
    <script>
        // Menú móvil
        const menuToggle = document.getElementById('menuToggle');
        const navMenu = document.getElementById('navMenu');
        
        menuToggle.addEventListener('click', () => {
            navMenu.classList.toggle('active');
        });
        
        // Cerrar menú al hacer clic en un enlace
        document.querySelectorAll('nav a').forEach(link => {
            link.addEventListener('click', () => {
                navMenu.classList.remove('active');
            });
        });
        
        // Inicializar Swiper (Carrousel)
        const swiper = new Swiper('.swiper', {
            direction: 'horizontal',
            loop: true,
            autoplay: {
                delay: 5000,
                disableOnInteraction: false,
            },
            pagination: {
                el: '.swiper-pagination',
                clickable: true,
            },
            navigation: {
                nextEl: '.swiper-button-next',
                prevEl: '.swiper-button-prev',
            },
            effect: 'slide',
            speed: 600,
        });
        
        // Smooth scroll para enlaces internos
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if(targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if(targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 90,
                        behavior: 'smooth'
                    });
                }
            });
        });
        
        // Actualizar año en el footer
        document.addEventListener('DOMContentLoaded', function() {
            const yearSpan = document.getElementById('current-year');
            if(yearSpan) {
                yearSpan.textContent = new Date().getFullYear();
            }
        });
    </script>
</body>
</html>
