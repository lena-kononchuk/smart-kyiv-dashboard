<template>
  <div id="app" class="min-h-screen bg-gradient-to-br from-blue-50 to-yellow-50">
    <header class="bg-white shadow-md">
      <nav class="container mx-auto px-6 py-4">
        <div class="flex items-center justify-between">
          <h1 class="text-3xl font-bold text-kyiv-blue">
             Smart Kyiv Dashboard
          </h1>
          <div class="flex gap-4">
            <router-link to="/" class="px-4 py-2 rounded-lg hover:bg-kyiv-blue hover:text-white transition">
              Dashboard
            </router-link>
          </div>
        </div>
      </nav>
    </header>

    <main class="container mx-auto px-6 py-8">
      <router-view />
    </main>

    <footer class="bg-white mt-12 py-6 text-center text-gray-600">
      <p>Made with ❤️ for Kyiv</p>
    </footer>
  </div>
</template>
