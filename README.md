# Punjabigril
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Punjabi Grill Curry and Kebabs | Best Restaurant in Mansarovar</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        brand: {
                            red: '#8B0000',
                            orange: '#F97316',
                            cream: '#FDFBF7',
                            charcoal: '#1F2937'
                        }
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        serif: ['Playfair Display', 'serif'],
                    }
                }
            }
        }
    </script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&family=Playfair+Display:wght@700&display=swap');
        
        .hero-bg {
            background-image: linear-gradient(rgba(0, 0, 0, 0.6), rgba(0, 0, 0, 0.6)), url('https://images.unsplash.com/photo-1599487488170-d11ec9c172f0?ixlib=rb-1.2.1&auto=format&fit=crop&w=1950&q=80');
            background-size: cover;
            background-position: center;
        }
    </style>
</head>
<body class="bg-brand-cream text-brand-charcoal font-sans antialiased">

    <!-- NAVIGATION -->
    <nav class="bg-white shadow-md fixed w-full z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-20 items-center">
                <div class="flex-shrink-0 flex items-center">
                    <span class="font-serif text-2xl font-bold text-brand-red">Punjabi Grill</span>
                </div>
                <div class="hidden md:flex space-x-8 items-center">
                    <a href="#menu" class="text-gray-700 hover:text-brand-orange font-medium">Menu</a>
                    <a href="#reviews" class="text-gray-700 hover:text-brand-orange font-medium">Reviews</a>
                    <a href="#location" class="text-gray-700 hover:text-brand-orange font-medium">Location</a>
                    <a href="tel:07822811234" class="bg-brand-red text-white px-5 py-2 rounded-full font-bold hover:bg-red-800 transition">
                        <i class="fas fa-phone-alt mr-2"></i> Call Now
                    </a>
                </div>
                <!-- Mobile menu button -->
                <div class="md:hidden flex items-center">
                    <button class="text-gray-700 hover:text-brand-red focus:outline-none">
                        <i class="fas fa-bars text-2xl"></i>
                    </button>
                </div>
            </div>
        </div>
    </nav>

    <!-- HERO SECTION -->
    <section class="hero-bg h-screen flex items-center justify-center text-center px-4 pt-20">
        <div class="max-w-4xl mx-auto text-white">
            <h1 class="font-serif text-5xl md:text-7xl font-bold mb-6 leading-tight">
                Authentic Punjabi Flavors in the Heart of Mansarovar
            </h1>
            <p class="text-xl md:text-2xl mb-10 text-gray-200 font-light">
                Freshly grilled kebabs, rich curries, and unforgettable North Indian taste.
            </p>
            <div class="flex flex-col md:flex-row gap-4 justify-center">
                <a href="tel:07822811234" class="bg-brand-red text-white px-8 py-4 rounded-lg font-bold text-lg hover:bg-red-800 transition shadow-lg">
                    Call Now
                </a>
                <a href="#reservation" class="bg-brand-orange text-white px-8 py-4 rounded-lg font-bold text-lg hover:bg-orange-600 transition shadow-lg">
                    Reserve Table
                </a>
                <a href="#" class="bg-white text-brand-charcoal px-8 py-4 rounded-lg font-bold text-lg hover:bg-gray-100 transition shadow-lg">
                    Order Online
                </a>
            </div>
            <div class="mt-8 flex items-center justify-center space-x-4 text-sm font-semibold text-gray-300">
                <span class="flex items-center"><i class="fas fa-star text-brand-orange mr-2"></i> 4.3 Rating</span>
                <span>•</span>
                <span>1200+ Happy Customers</span>
            </div>
        </div>
    </section>

    <!-- WHY US -->
    <section class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="font-serif text-4xl font-bold text-brand-charcoal mb-4">Why People Love Us</h2>
                <div class="w-24 h-1 bg-brand-red mx-auto"></div>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8 text-center">
                <div class="p-6">
                    <div class="text-brand-red text-4xl mb-4"><i class="fas fa-utensils"></i></div>
                    <h3 class="font-bold text-xl mb-2">Authentic Recipes</h3>
                    <p class="text-gray-600">Traditional Punjabi spices and cooking methods.</p>
                </div>
                <div class="p-6">
                    <div class="text-brand-red text-4xl mb-4"><i class="fas fa-drumstick-bite"></i></div>
                    <h3 class="font-bold text-xl mb-2">Generous Portions</h3>
                    <p class="text-gray-600">Satisfying servings perfect for sharing.</p>
                </div>
                <div class="p-6">
                    <div class="text-brand-red text-4xl mb-4"><i class="fas fa-couch"></i></div>
                    <h3 class="font-bold text-xl mb-2">Cozy Ambience</h3>
                    <p class="text-gray-600">A warm atmosphere for families and friends.</p>
                </div>
                <div class="p-6">
                    <div class="text-brand-red text-4xl mb-4"><i class="fas fa-smile"></i></div>
                    <h3 class="font-bold text-xl mb-2">Friendly Service</h3>
                    <p class="text-gray-600">Hospitality that makes you feel at home.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- FEATURED DISHES -->
    <section id="menu" class="py-20 bg-brand-cream">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="font-serif text-4xl font-bold text-brand-charcoal mb-4">Our Signature Dishes</h2>
                <p class="text-gray-600">A taste of the best of North India.</p>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Dish 1 -->
                <div class="bg-white rounded-xl shadow-lg overflow-hidden hover:shadow-xl transition">
                    <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80" alt="Chicken Tikka" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <div class="flex justify-between items-center mb-2">
                            <h3 class="font-bold text-xl">Chicken Tikka</h3>
                            <span class="text-brand-red font-bold">₹320</span>
                        </div>
                        <p class="text-gray-600 text-sm mb-4">Marinated in yogurt and spices, grilled to perfection.</p>
                        <button class="w-full bg-brand-charcoal text-white py-2 rounded hover:bg-gray-800">View Details</button>
                    </div>
                </div>
                <!-- Dish 2 -->
                <div class="bg-white rounded-xl shadow-lg overflow-hidden hover:shadow-xl transition">
                    <img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80" alt="Paneer Tikka" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <div class="flex justify-between items-center mb-2">
                            <h3 class="font-bold text-xl">Paneer Tikka</h3>
                            <span class="text-brand-red font-bold">₹210</span>
                        </div>
                        <p class="text-gray-600 text
