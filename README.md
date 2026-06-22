
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Web Chiapas Tech | Desarrollo Web, Inteligencia Artificial y Diseño Profesional</title>
    <meta name="description" content="Web Chiapas Tech transforma ideas en soluciones digitales. Creamos sitios web profesionales, agentes de IA automatizados y diseños de marca para empresas.">
    <meta name="keywords" content="Desarrollo web en Chiapas, Creación de páginas web profesionales, Agentes de inteligencia artificial, Automatización empresarial, Diseño de logotipos profesionales, Desarrollo web México, Chatbots inteligentes, Servicios de IA para empresas">
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.3/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#1e3a8a',
                        secondary: '#1e40af',
                        dark: '#111827',
                        accent: '#3b82f6'
                    },
                    animation: {
                        'fade-in': 'fadeIn 1s ease-in-out'
                    },
                    keyframes: {
                        fadeIn: {
                            '0%': { opacity: 0 },
                            '100%': { opacity: 1 }
                        }
                    }
                }
            }
        }
    </script>
    <style>
        .whatsapp-button {
            position: fixed;
            bottom: 30px;
            right: 30px;
            z-index: 999;
            animation: pulse 2s infinite;
        }
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }
    </style>
</head>
<body class="font-sans bg-gray-50 text-gray-800">
    <!-- Header -->
    <header class="bg-white shadow-sm fixed w-full z-50">
        <nav class="container mx-auto px-6 py-4">
            <div class="flex justify-between items-center">
                <a href="#" class="text-2xl font-bold text-primary">Web Chiapas Tech</a>
                <div class="hidden md:flex space-x-8">
                    <a href="#services" class="hover:text-secondary">Servicios</a>
                    <a href="#about" class="hover:text-secondary">Nosotros</a>
                    <a href="#why-us" class="hover:text-secondary">Por Qué Nosotros</a>
                    <a href="#contact" class="hover:text-secondary">Contacto</a>
                </div>
                <a href="#quote" class="hidden md:block bg-secondary text-white px-6 py-2 rounded-lg hover:bg-primary transition">
                    Cotización
                </a>
                <button class="md:hidden text-gray-800">
                    <i class="fas fa-bars text-2xl"></i>
                </button>
            </div>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="pt-32 pb-20 px-6 bg-gradient-to-r from-primary to-secondary text-white">
        <div class="container mx-auto flex flex-col md:flex-row items-center">
            <div class="md:w-1/2 mb-12 md:mb-0 animate-fade-in">
                <h1 class="text-4xl md:text-5xl lg:text-6xl font-bold mb-6">Impulsamos tu negocio con tecnología inteligente</h1>
                <p class="text-lg md:text-xl mb-8 text-gray-100">En Web Chiapas Tech transformamos ideas en soluciones digitales. Creamos sitios web profesionales, agentes de inteligencia artificial automatizados y diseños de marca que ayudan a empresas a crecer, vender más y destacar en el mercado.</p>
                <div class="flex flex-col sm:flex-row space-y-4 sm:space-y-0 sm:space-x-4">
                    <a href="#quote" class="bg-white text-primary px-8 py-3 rounded-lg font-medium text-center hover:bg-gray-100 transition">
                        Solicitar Cotización
                    </a>
                    <a href="https://wa.me/529613672856" class="bg-accent text-white px-8 py-3 rounded-lg font-medium text-center hover:bg-blue-500 transition" target="_blank">
                        Contactar por WhatsApp
                    </a>
                </div>
            </div>
            <div class="md:w-1/2 flex justify-center">
                <img src="https://picsum.photos/600/400?random=1" alt="Technology solutions" class="rounded-lg shadow-xl" loading="lazy">
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20 px-6 bg-white">
        <div class="container mx-auto">
            <div class="flex flex-col md:flex-row items-center">
                <div class="md:w-1/2 mb-12 md:mb-0">
                    <img src="https://picsum.photos/600/400?random=2" alt="Web Chiapas Tech team" class="rounded-lg shadow-md" loading="lazy">
                </div>
                <div class="md:w-1/2 md:pl-12">
                    <h2 class="text-3xl md:text-4xl font-bold text-primary mb-6">¿Quiénes Somos?</h2>
                    <p class="text-lg mb-6">Web Chiapas Tech es una empresa especializada en innovación digital y automatización empresarial. Nuestro objetivo es ayudar a emprendedores, negocios y empresas a modernizar su presencia digital mediante soluciones tecnológicas de alta calidad.</p>
                    <p class="text-lg mb-6">Bajo el liderazgo de nuestro fundador, Isaac Antonio Toala Albores, y nuestro CEO, Natan Nahum Toala Vera, trabajamos con compromiso, profesionalismo y atención personalizada para cada cliente.</p>
                    <p class="text-lg">Creemos que la tecnología debe ser una herramienta para generar crecimiento, confianza y nuevas oportunidades de negocio.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="py-20 px-6 bg-gray-50">
        <div class="container mx-auto">
            <h2 class="text-3xl md:text-4xl font-bold text-center text-primary mb-16">Nuestros Servicios</h2>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Web Development -->
                <div class="bg-white p-8 rounded-xl shadow-md hover:shadow-lg transition">
                    <div class="text-accent text-4xl mb-4">
                        <i class="fas fa-code"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-4">Desarrollo Web</h3>
                    <ul class="space-y-2">
                        <li class="flex items-start">
                            <i class="fas fa-check text-green-500 mt-1 mr-2"></i>
                            <span>Sitios web corporativos</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fas fa-check text-green-500 mt-1 mr-2"></i>
                            <span>Landing pages</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fas fa-check text-green-500 mt-1 mr-2"></i>
                            <span>Tiendas en línea</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fas fa-check text-green-500 mt-1 mr-2"></i>
                            <span>Portafolios profesionales</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fas fa-check text-green-500 mt-1 mr-2"></i>
                            <span>Optimización SEO</span>
                        </li>
                    </ul>
                </div>

                <!-- AI Agents -->
                <div class="bg-white p-8 rounded-xl shadow-md hover:shadow-lg transition">
                    <div class="text-accent text-4xl mb-4">
                        <i class="fas fa-robot"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-4">Agentes de Inteligencia Artificial</h3>
                    <ul class="space-y-2">
                        <li class="flex items-start">
                            <i class="fas fa-check text-green-500 mt-1 mr-2"></i>
                            <span>Automatización de atención al cliente</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fas fa-check text-green-500 mt-1 mr-2"></i>
                            <span>Chatbots inteligentes</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fas fa-check text-green-500 mt-1 mr-2"></i>
                            <span>Agentes para WhatsApp</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fas fa-check text-green-500 mt-1 mr-2"></i>
                            <span>Automatización de procesos empresariales</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fas fa-check text-green-500 mt-1 mr-2"></i>
                            <span>Integración con CRM y sistemas externos</span>
                        </li>
                    </ul>
                </div>

                <!-- Logo Design -->
                <div class="bg-white p-8 rounded-xl shadow-md hover:shadow-lg transition">
                    <div class="text-accent text-4xl mb-4">
                        <i class="fas fa-palette"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-4">Diseño de Logos y Branding</h3>
                    <ul class="space-y-2">
                        <li class="flex items-start">
                            <i class="fas fa-check text-green-500 mt-1 mr-2"></i>
                            <span>Diseño de logotipos profesionales</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fas fa-check text-green-500 mt-1 mr-2"></i>
                            <span>Identidad visual</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fas fa-check text-green-500 mt-1 mr-2"></i>
                            <span>Manual de marca</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fas fa-check text-green-500 mt-1 mr-2"></i>
                            <span>Material corporativo</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fas fa-check text-green-500 mt-1 mr-2"></i>
                            <span>Diseño para redes sociales</span>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Why Choose Us -->
    <section id="why-us" class="py-20 px-6 bg-primary text-white">
        <div class="container mx-auto">
            <h2 class="text-3xl md:text-4xl font-bold text-center mb-16">¿Por Qué Elegirnos?</h2>
            
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
                <div class="bg-white bg-opacity-10 p-6 rounded-lg">
                    <div class="text-3xl text-accent mb-4">
                        <i class="fas fa-user-tie"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-3">Profesionalismo</h3>
                    <p>Desarrollamos soluciones modernas y funcionales.</p>
                </div>
                
                <div class="bg-white bg-opacity-10 p-6 rounded-lg">
                    <div class="text-3xl text-accent mb-4">
                        <i class="fas fa-users"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-3">Atención Personalizada</h3>
                    <p>Cada proyecto recibe seguimiento directo.</p>
                </div>
                
                <div class="bg-white bg-opacity-10 p-6 rounded-lg">
                    <div class="text-3xl text-accent mb-4">
                        <i class="fas fa-microchip"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-3">Tecnología Actual</h3>
                    <p>Utilizamos herramientas modernas e inteligencia artificial.</p>
                </div>
                
                <div class="bg-white bg-opacity-10 p-6 rounded-lg">
                    <div class="text-3xl text-accent mb-4">
                        <i class="fas fa-chart-line"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-3">Resultados Reales</h3>
                    <p>Creamos soluciones enfocadas en generar crecimiento para tu negocio.</p>
                </div>
                
                <div class="bg-white bg-opacity-10 p-6 rounded-lg">
                    <div class="text-3xl text-accent mb-4">
                        <i class="fas fa-headset"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-3">Soporte</h3>
                    <p>Acompañamos a nuestros clientes antes, durante y después de cada proyecto.</p>
                </div>
                
                <div class="bg-white bg-opacity-10 p-6 rounded-lg">
                    <div class="text-3xl text-accent mb-4">
                        <i class="fas fa-handshake"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-3">Confianza</h3>
                    <p>Trabajamos con transparencia y compromiso para construir relaciones duraderas.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonial Section -->
    <section class="py-20 px-6 bg-white">
        <div class="container mx-auto max-w-4xl text-center">
            <h2 class="text-3xl md:text-4xl font-bold text-primary mb-8">Nuestro compromiso es tu éxito</h2>
            <p class="text-xl mb-8">Sabemos que confiar en un proveedor tecnológico es una decisión importante. Por eso trabajamos con comunicación clara, entregas profesionales y soluciones adaptadas a las necesidades reales de cada cliente.</p>
            <p class="text-xl">Nuestro objetivo no es solo desarrollar un proyecto, sino convertirnos en un aliado estratégico para el crecimiento de tu empresa.</p>
        </div>
    </section>

    <!-- Quote Form -->
    <section id="quote" class="py-20 px-6 bg-gray-50">
        <div class="container mx-auto max-w-4xl">
            <div class="bg-white p-8 md:p-12 rounded-xl shadow-md">
                <h2 class="text-3xl font-bold text-primary mb-8 text-center">Solicita tu Cotización Gratuita</h2>
                <form id="quoteForm" class="space-y-6">
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <div>
                            <label for="name" class="block text-sm font-medium text-gray-700 mb-1">Nombre completo</label>
                            <input type="text" id="name" name="name" required class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-secondary focus:border-transparent">
                        </div>
                        <div>
                            <label for="company" class="block text-sm font-medium text-gray-700 mb-1">Empresa</label>
                            <input type="text" id="company" name="company" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-secondary focus:border-transparent">
                        </div>
                    </div>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <div>
                            <label for="email" class="block text-sm font-medium text-gray-700 mb-1">Correo electrónico</label>
                            <input type="email" id="email" name="email" required class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-secondary focus:border-transparent">
                        </div>
                        <div>
                            <label for="phone" class="block text-sm font-medium text-gray-700 mb-1">Teléfono</label>
                            <input type="tel" id="phone" name="phone" required class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-secondary focus:border-transparent">
                        </div>
                    </div>
                    <div>
                        <label for="service" class="block text-sm font-medium text-gray-700 mb-1">Servicio de interés</label>
                        <select id="service" name="service" required class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-secondary focus:border-transparent">
                            <option value="">Selecciona un servicio</option>
                            <option value="web">Desarrollo Web</option>
                            <option value="ai">Int
