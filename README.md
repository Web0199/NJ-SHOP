
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>NJ SHOP | Premium Shopping</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="style.css">
<script type="importmap">
{
  "imports": {
    "react/": "https://esm.sh/react@^19.2.4/",
    "react": "https://esm.sh/react@^19.2.4"
  }
}
</script>
</head>
<body class="bg-slate-50 text-slate-900">
  
  <!-- Header -->
  <header class="sticky top-0 z-40 w-full bg-white/80 backdrop-blur-md border-b border-slate-200 shadow-sm">
    <div class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
      <div id="logo-btn" class="flex items-center gap-2 cursor-pointer">
        <div class="w-10 h-10 bg-indigo-600 rounded-lg flex items-center justify-center text-white shadow-indigo-200 shadow-lg">
          <i class="fas fa-shopping-bag text-lg"></i>
        </div>
        <span class="text-xl font-bold tracking-tight text-slate-800">NJ SHOP</span>
      </div>
      
      <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
        <button id="nav-shop" class="text-indigo-600 transition-colors font-semibold">Shop</button>
        <button id="nav-admin" class="hidden hover:text-indigo-600 transition-colors font-semibold">Admin Panel</button>
        <a href="#" class="hover:text-indigo-600 transition-colors">Contact</a>
      </nav>

      <div class="flex items-center gap-4">
        <div id="auth-section">
          <!-- Dynamically filled -->
          <button id="login-trigger" class="text-sm font-semibold text-slate-500 hover:text-indigo-600 flex items-center gap-2 px-3 py-1.5 rounded-lg hover:bg-slate-50 transition-all">
            <i class="fas fa-user-shield"></i>
            <span>Admin Login</span>
          </button>
        </div>
        <button class="p-2 text-slate-500 hover:text-indigo-600 transition-colors relative">
          <i class="fas fa-cart-shopping"></i>
          <span class="absolute top-1 right-1 w-2 h-2 bg-indigo-500 rounded-full"></span>
        </button>
      </div>
    </div>
  </header>

  <main id="main-content" class="flex-grow max-w-7xl mx-auto px-4 py-8 w-full">
    <!-- Hero & Grid dynamically rendered here -->
  </main>

  <footer class="bg-white border-t border-slate-100 py-12 mt-12">
    <div class="max-w-7xl mx-auto px-4 flex flex-col md:flex-row justify-between items-center gap-8">
      <div class="text-center md:text-left">
        <div class="flex items-center gap-2 justify-center md:justify-start mb-2">
          <div class="w-6 h-6 bg-indigo-600 rounded flex items-center justify-center text-white text-[10px]">
            <i className="fas fa-shopping-bag"></i>
          </div>
          <span class="text-lg font-bold text-slate-800">NJ SHOP</span>
        </div>
        <p class="text-sm text-slate-400">© 2024 NJ SHOP. All rights reserved.</p>
      </div>
      <div class="flex gap-6 text-slate-400">
        <a href="#" class="hover:text-indigo-600 transition-colors"><i class="fab fa-instagram"></i></a>
        <a href="#" class="hover:text-indigo-600 transition-colors"><i class="fab fa-twitter"></i></a>
        <a href="#" class="hover:text-indigo-600 transition-colors"><i class="fab fa-facebook"></i></a>
      </div>
    </div>
  </footer>

  <!-- Modals Container -->
  <div id="modal-root"></div>

  <!-- Notification Container -->
  <div id="notification-root" class="fixed bottom-8 left-1/2 -translate-x-1/2 z-[100]"></div>

  <script type="module" src="script.js"></script>
</body>
</html>
