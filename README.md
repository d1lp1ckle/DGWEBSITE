<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dil Gul | Web Developer for Small Businesses</title>
    <meta name="description" content="Dil Gul - 17-year-old entrepreneur helping small businesses grow online with professional websites. Affordable, modern, and hassle-free web design.">
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; }
        .gradient-text {
            background: linear-gradient(135deg, #2563eb 0%, #1e40af 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .hover-lift {
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }
        .hover-lift:hover {
            transform: translateY(-4px);
            box-shadow: 0 10px 40px -10px rgba(0,0,0,0.1);
        }
    </style>
</head>
<body class="bg-white text-slate-900 antialiased">

    <!-- Navigation -->
    <nav class="fixed w-full bg-white/80 backdrop-blur-md border-b border-slate-100 z-50">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <div class="flex-shrink-0 flex items-center">
                    <span class="text-xl font-bold text-slate-900">DG</span>
                    <span class="ml-2 text-sm text-slate-500 hidden sm:block">Dil Gul</span>
                </div>
                <div class="hidden md:flex space-x-8">
                    <a href="#about" class="text-slate-600 hover:text-blue-600 transition-colors">About</a>
                    <a href="#services" class="text-slate-600 hover:text-blue-600 transition-colors">Services</a>
                    <a href="#pricing" class="text-slate-600 hover:text-blue-600 transition-colors">Pricing</a>
                    <a href="#contact" class="text-slate-600 hover:text-blue-600 transition-colors">Contact</a>
                </div>
                <a href="#contact" class="hidden md:inline-flex items-center px-4 py-2 border border-transparent text-sm font-medium rounded-md text-white bg-blue-600 hover:bg-blue-700 transition-colors">
                    Get Started
                </a>
                <button onclick="toggleMobileMenu()" class="md:hidden p-2 rounded-md text-slate-600 hover:text-blue-600">
                    <i data-lucide="menu" class="w-6 h-6"></i>
                </button>
            </div>
        </div>
        <!-- Mobile Menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-t border-slate-100">
            <div class="px-2 pt-2 pb-3 space-y-1 sm:px-3">
                <a href="#about" class="block px-3 py-2 text-slate-600 hover:text-blue-600">About</a>
                <a href="#services" class="block px-3 py-2 text-slate-600 hover:text-blue-600">Services</a>
                <a href="#pricing" class="block px-3 py-2 text-slate-600 hover:text-blue-600">Pricing</a>
                <a href="#contact" class="block px-3 py-2 text-blue-600 font-medium">Get Started</a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="pt-32 pb-20 px-4 sm:px-6 lg:px-8 max-w-6xl mx-auto">
        <div class="text-center max-w-3xl mx-auto">
            <div class="inline-flex items-center px-3 py-1 rounded-full bg-blue-50 text-blue-600 text-sm font-medium mb-6">
                <span class="flex h-2 w-2 rounded-full bg-blue-600 mr-2"></span>
                17 & Building Dreams
            </div>
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-slate-900 mb-6">
                Helping small businesses <span class="gradient-text">grow online</span>
            </h1>
            <p class="text-lg sm:text-xl text-slate-600 mb-4 max-w-2xl mx-auto">
                Professional websites that actually work—without the agency price tag or the corporate headache.
            </p>
            <p class="text-sm text-slate-500 mb-8 italic">
                (Trying to make it out of the Matrix 😉)
            </p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center">
                <a href="#contact" class="inline-flex items-center justify-center px-8 py-3 border border-transparent text-base font-medium rounded-md text-white bg-blue-600 hover:bg-blue-700 transition-all hover-lift">
                    Get Your Website Today
                    <i data-lucide="arrow-right" class="ml-2 w-5 h-5"></i>
                </a>
                <a href="#pricing" class="inline-flex items-center justify-center px-8 py-3 border border-slate-300 text-base font-medium rounded-md text-slate-700 bg-white hover:bg-slate-50 transition-all">
                    View Pricing
                </a>
            </div>
            <div class="mt-8 flex items-center justify-center space-x-6 text-sm text-slate-500">
                <div class="flex items-center">
                    <i data-lucide="check-circle" class="w-4 h-4 text-blue-600 mr-1"></i>
                    Mobile Ready
                </div>
                <div class="flex items-center">
                    <i data-lucide="check-circle" class="w-4 h-4 text-blue-600 mr-1"></i>
                    Fast Delivery
                </div>
                <div class="flex items-center">
                    <i data-lucide="check-circle" class="w-4 h-4 text-blue-600 mr-1"></i>
                    No Hidden Fees
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20 bg-slate-50">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid md:grid-cols-2 gap-12 items-center">
                <div class="order-2 md:order-1">
                    <h2 class="text-3xl font-bold text-slate-900 mb-6">Hey, I'm Dil 👋</h2>
                    <div class="space-y-4 text-slate-600 leading-relaxed">
                        <p>
                            I'm 17, slightly obsessed with code, and genuinely excited about helping small businesses look professional online. While my friends are grinding video games, I'm grinding websites.
                        </p>
                        <p>
                            I started this because I noticed something: big agencies charge thousands for websites that sit around doing nothing, while small business owners just need something clean, functional, and affordable that brings in customers.
                        </p>
                        <p>
                            No corporate jargon. No endless meetings. Just straight-up good work, fast communication, and websites that actually help your business grow. I handle everything personally—from the first pixel to the final launch.
                        </p>
                        <div class="flex items-center space-x-4 pt-4">
                            <div class="flex items-center text-sm text-slate-500">
                                <i data-lucide="map-pin" class="w-4 h-4 mr-1 text-blue-600"></i>
                                Available Worldwide
                            </div>
                            <div class="flex items-center text-sm text-slate-500">
                                <i data-lucide="clock" class="w-4 h-4 mr-1 text-blue-600"></i>
                                Response time: &lt;24hrs
                            </div>
                        </div>
                    </div>
                </div>
                <div class="order-1 md:order-2 flex justify-center">
                    <div class="relative">
                        <div class="absolute inset-0 bg-blue-600 rounded-2xl transform rotate-6 opacity-10"></div>
                        <div class="relative bg-white p-8 rounded-2xl shadow-lg border border-slate-100 max-w-sm">
                            <div class="w-20 h-20 bg-blue-100 rounded-full flex items-center justify-center mb-4">
                                <i data-lucide="user" class="w-10 h-10 text-blue-600"></i>
                            </div>
                            <h3 class="text-xl font-semibold text-slate-900 mb-2">Why work with me?</h3>
                            <ul class="space-y-3 text-slate-600">
                                <li class="flex items-start">
                                    <i data-lucide="zap" class="w-5 h-5 text-blue-600 mr-2 mt-0.5 flex-shrink-0"></i>
                                    <span>Hungry to prove myself—every project is personal</span>
                                </li>
                                <li class="flex items-start">
                                    <i data-lucide="smartphone" class="w-5 h-5 text-blue-600 mr-2 mt-0.5 flex-shrink-0"></i>
                                    <span>I actually understand how people browse on phones</span>
                                </li>
                                <li class="flex items-start">
                                    <i data-lucide="wallet" class="w-5 h-5 text-blue-600 mr-2 mt-0.5 flex-shrink-0"></i>
                                    <span>No overhead = fair prices for quality work</span>
                                </li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services & Pricing Section -->
    <section id="services" class="py-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-bold text-slate-900 mb-4">Simple Pricing, Real Results</h2>
                <p class="text-slate-600 max-w-2xl mx-auto">No packages with confusing names. Just choose what works for your business.</p>
            </div>

            <div class="grid md:grid-cols-3 gap-8 mb-12">
                <!-- One-Time Build -->
                <div class="bg-white rounded-2xl border border-slate-200 p-8 hover-lift relative">
                    <div class="absolute top-0 right-0 bg-slate-100 text-slate-600 text-xs font-semibold px-3 py-1 rounded-bl-lg rounded-tr-lg">
                        Most Popular
                    </div>
                    <div class="mb-6">
                        <i data-lucide="rocket" class="w-10 h-10 text-blue-600 mb-4"></i>
                        <h3 class="text-xl font-bold text-slate-900 mb-2">One-Time Website Build</h3>
                        <div class="flex items-baseline mb-2">
                            <span class="text-4xl font-bold text-slate-900">$100</span>
                            <span class="text-slate-500 ml-2">one-time</span>
                        </div>
                        <p class="text-sm text-slate-600">Perfect if you just need to get online fast.</p>
                    </div>
                    <ul class="space-y-3 mb-8 text-sm text-slate-600">
                        <li class="flex items-start">
                            <i data-lucide="check" class="w-4 h-4 text-blue-600 mr-2 mt-0.5"></i>
                            Custom homepage
                        </li>
                        <li class="flex items-start">
                            <i data-lucide="check" class="w-4 h-4 text-blue-600 mr-2 mt-0.5"></i>
                            About & Services pages
                        </li>
                        <li class="flex items-start">
                            <i data-lucide="check" class="w-4 h-4 text-blue-600 mr-2 mt-0.5"></i>
                            Contact page with form
                        </li>
                        <li class="flex items-start">
                            <i data-lucide="check" class="w-4 h-4 text-blue-600 mr-2 mt-0.5"></i>
                            Mobile & desktop optimized
                        </li>
                        <li class="flex items-start">
                            <i data-lucide="check" class="w-4 h-4 text-blue-600 mr-2 mt-0.5"></i>
                            Basic SEO setup
                        </li>
                    </ul>
                    <a href="#contact" class="block w-full text-center py-3 border-2 border-blue-600 text-blue-600 font-semibold rounded-lg hover:bg-blue-600 hover:text-white transition-all">
                        Get Started
                    </a>
                </div>

                <!-- 3-Month Plan -->
                <div class="bg-white rounded-2xl border-2 border-blue-600 p-8 hover-lift relative shadow-lg">
                    <div class="absolute -top-4 left-1/2 transform -translate-x-1/2 bg-blue-600 text-white text-xs font-bold px-4 py-1 rounded-full">
                        Best Value
                    </div>
                    <div class="mb-6">
                        <i data-lucide="refresh-cw" class="w-10 h-10 text-blue-600 mb-4"></i>
                        <h3 class="text-xl font-bold text-slate-900 mb-2">3-Month Flexible Plan</h3>
                        <div class="flex items-baseline mb-2">
                            <span class="text-4xl font-bold text-slate-900">$50</span>
                            <span class="text-slate-500 ml-2">/month</span>
                        </div>
                        <p class="text-sm text-slate-500 mb-1">3 months minimum commitment</p>
                    </div>
                    <ul class="space-y-3 mb-8 text-sm text-slate-600">
                        <li class="flex items-start">
                            <i data-lucide="check" class="w-4 h-4 text-blue-600 mr-2 mt-0.5"></i>
                            <strong>Everything in One-Time Build</strong>
                        </li>
                        <li class="flex items-start">
                            <i data-lucide="check" class="w-4 h-4 text-blue-600 mr-2 mt-0.5"></i>
                            Unlimited updates & edits
                        </li>
                        <li class="flex items-start">
                            <i data-lucide="check" class="w-4 h-4 text-blue-600 mr-2 mt-0.5"></i>
                            Priority support (WhatsApp/Email)
                        </li>
                        <li class="flex items-start">
                            <i data-lucide="check" class="w-4 h-4 text-blue-600 mr-2 mt-0.5"></i>
                            Monthly performance checks
                        </li>
                        <li class="flex items-start">
                            <i data-lucide="check" class="w-4 h-4 text-blue-600 mr-2 mt-0.5"></i>
                            Content adjustments anytime
                        </li>
                    </ul>
                    <a href="#contact" class="block w-full text-center py-3 bg-blue-600 text-white font-semibold rounded-lg hover:bg-blue-700 transition-all">
                        Choose This Plan
                    </a>
                </div>

                <!-- Maintenance -->
                <div class="bg-white rounded-2xl border border-slate-200 p-8 hover-lift">
                    <div class="mb-6">
                        <i data-lucide="shield" class="w-10 h-10 text-blue-600 mb-4"></i>
                        <h3 class="text-xl font-bold text-slate-900 mb-2">Long-Term Maintenance</h3>
                        <div class="flex items-baseline mb-2">
                            <span class="text-4xl font-bold text-slate-900">$25</span>
                            <span class="text-slate-500 ml-2">/month</span>
                        </div>
                        <p class="text-sm text-slate-600">For existing sites that need care.</p>
                    </div>
                    <ul class="space-y-3 mb-8 text-sm text-slate-600">
                        <li class="flex items-start">
                            <i data-lucide="check" class="w-4 h-4 text-blue-600 mr-2 mt-0.5"></i>
                            Regular security updates
                        </li>
                        <li class="flex items-start">
                            <i data-lucide="check" class="w-4 h-4 text-blue-600 mr-2 mt-0.5"></i>
                            Content updates (2-3/month)
                        </li>
                        <li class="flex items-start">
                            <i data-lucide="check" class="w-4 h-4 text-blue-600 mr-2 mt-0.5"></i>
                            Backup management
                        </li>
                        <li class="flex items-start">
                            <i data-lucide="check" class="w-4 h-4 text-blue-600 mr-2 mt-0.5"></i>
                            Technical support
                        </li>
                        <li class="flex items-start">
                            <i data-lucide="check" class="w-4 h-4 text-blue-600 mr-2 mt-0.5"></i>
                            Uptime monitoring
                        </li>
                    </ul>
                    <a href="#contact" class="block w-full text-center py-3 border-2 border-slate-300 text-slate-700 font-semibold rounded-lg hover:border-blue-600 hover:text-blue-600 transition-all">
                        Keep My Site Healthy
                    </a>
                </div>
            </div>

            <!-- Add-ons -->
            <div id="pricing" class="bg-slate-50 rounded-2xl p-8 max-w-4xl mx-auto">
                <h3 class="text-xl font-bold text-slate-900 mb-6 text-center">Optional Add-Ons</h3>
                <div class="grid sm:grid-cols-2 gap-4">
                    <div class="flex items-center justify-between p-4 bg-white rounded-lg border border-slate-200">
                        <div class="flex items-center">
                            <i data-lucide="file-plus" class="w-5 h-5 text-blue-600 mr-3"></i>
                            <span class="font-medium text-slate-900">Extra Pages</span>
                        </div>
                        <span class="text-blue-600 font-semibold">$10 – $20</span>
                    </div>
                    <div class="flex items-center justify-between p-4 bg-white rounded-lg border border-slate-200">
                        <div class="flex items-center">
                            <i data-lucide="image" class="w-5 h-5 text-blue-600 mr-3"></i>
                            <span class="font-medium text-slate-900">Photo Galleries / Menus</span>
                        </div>
                        <span class="text-blue-600 font-semibold">$10 – $30</span>
                    </div>
                    <div class="flex items-center justify-between p-4 bg-white rounded-lg border border-slate-200">
                        <div class="flex items-center">
                            <i data-lucide="share-2" class="w-5 h-5 text-blue-600 mr-3"></i>
                            <span class="font-medium text-slate-900">Social Media Integration</span>
                        </div>
                        <span class="text-blue-600 font-semibold">$10 – $20</span>
                    </div>
                    <div class="flex items-center justify-between p-4 bg-white rounded-lg border border-slate-200">
                        <div class="flex items-center">
                            <i data-lucide="search" class="w-5 h-5 text-blue-600 mr-3"></i>
                            <span class="font-medium text-slate-900">Advanced SEO Setup</span>
                        </div>
                        <span class="text-blue-600 font-semibold">$20 – $50</span>
                    </div>
                </div>
                <p class="text-center text-sm text-slate-500 mt-4">
                    Prices vary based on complexity. Let's chat about what you need!
                </p>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-20 bg-slate-900 text-white">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid md:grid-cols-2 gap-12">
                <div>
                    <h2 class="text-3xl font-bold mb-6">Let's Build Something Together</h2>
                    <p class="text-slate-300 mb-8 text-lg">
                        Whether you're ready to start or just have questions, I'm here. No pressure, no salesy nonsense—just real talk about your business needs.
                    </p>
                    
                    <div class="space-y-6">
                        <a href="tel:7327180111" class="flex items-center group">
                            <div class="w-12 h-12 bg-blue-600 rounded-lg flex items-center justify-center mr-4 group-hover:bg-blue-500 transition-colors">
                                <i data-lucide="phone" class="w-6 h-6"></i>
                            </div>
                            <div>
                                <div class="text-sm text-slate-400">Phone</div>
                                <div class="font-semibold">(732) 718-0111</div>
                            </div>
                        </a>
                        
                        <a href="mailto:dilpikle23@gmail.com" class="flex items-center group">
                            <div class="w-12 h-12 bg-blue-600 rounded-lg flex items-center justify-center mr-4 group-hover:bg-blue-500 transition-colors">
                                <i data-lucide="mail" class="w-6 h-6"></i>
                            </div>
                            <div>
                                <div class="text-sm text-slate-400">Email</div>
                                <div class="font-semibold">dilpikle23@gmail.com</div>
                            </div>
                        </a>
                    </div>

                    <div class="mt-8 p-4 bg-slate-800 rounded-lg border border-slate-700">
                        <p class="text-sm text-slate-400 italic">
                            "I usually respond within a few hours during the day. If I'm in class, it might take a bit longer—but I promise I'm not ignoring you!"
                        </p>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-8 text-slate-900">
                    <form onsubmit="handleSubmit(event)" class="space-y-6">
                        <div>
                            <label class="block text-sm font-medium text-slate-700 mb-2">Your Name</label>
                            <input type="text" required class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-none transition-all" placeholder="John Doe">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-slate-700 mb-2">Email Address</label>
                            <input type="email" required class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-none transition-all" placeholder="john@business.com">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-slate-700 mb-2">What do you need?</label>
                            <select class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-none transition-all">
                                <option>One-Time Website Build ($100)</option>
                                <option>3-Month Flexible Plan ($50/mo)</option>
                                <option>Maintenance Only ($25/mo)</option>
                                <option>Not sure yet—let's talk</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-slate-700 mb-2">Tell me about your project</label>
                            <textarea rows="4" required class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-none transition-all" placeholder="I need a website for my coffee shop..."></textarea>
                        </div>
                        <button type="submit" class="w-full py-3 bg-blue-600 text-white font-semibold rounded-lg hover:bg-blue-700 transition-colors flex items-center justify-center">
                            Send Message
                            <i data-lucide="send" class="w-4 h-4 ml-2"></i>
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-8 border-t border-slate-800">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row justify-between items-center">
            <div class="mb-4 md:mb-0">
                <span class="text-white font-bold">Dil Gul</span>
                <span class="ml-2 text-sm">© 2024</span>
            </div>
            <div class="flex space-x-6 text-sm">
                <a href="#about" class="hover:text-white transition-colors">About</a>
                <a href="#services" class="hover:text-white transition-colors">Services</a>
                <a href="#contact" class="hover:text-white transition-colors">Contact</a>
            </div>
            <div class="mt-4 md:mt-0 text-xs">
                Built with caffeine and curiosity
            </div>
        </div>
    </footer>

    <script>
        // Initialize Lucide icons
        lucide.createIcons();

        // Mobile menu toggle
        function toggleMobileMenu() {
            const menu = document.getElementById('mobile-menu');
            menu.classList.toggle('hidden');
        }

        // Form submission handler
        function handleSubmit(e) {
            e.preventDefault();
            alert('Thanks for reaching out! I\'ll get back to you within 24 hours. - Dil');
            e.target.reset();
        }

        // Smooth scroll for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                    // Close mobile menu if open
                    document.getElementById('mobile-menu').classList.add('hidden');
                }
            });
        });
    </script>
<script src="https://deepsite.hf.co/deepsite-badge.js"></script>
</body>
</html>
