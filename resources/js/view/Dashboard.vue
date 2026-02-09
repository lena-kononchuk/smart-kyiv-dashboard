<template>
  <div class="space-y-6">
    <h2 class="text-4xl font-bold text-gray-800">Welcome to Smart Kyiv Dashboard </h2>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      <!-- Weather Widget -->
      <div class="bg-white rounded-xl shadow-lg p-6 hover:shadow-xl transition">
        <h3 class="text-xl font-semibold mb-4 flex items-center">
          <span class="text-3xl mr-2"></span>
          Weather
        </h3>
        <p class="text-gray-600">Weather data will be here...</p>
      </div>

      <!-- Air Quality Widget -->
      <div class="bg-white rounded-xl shadow-lg p-6 hover:shadow-xl transition">
        <h3 class="text-xl font-semibold mb-4 flex items-center">
          <span class="text-3xl mr-2"></span>
          Air Quality
        </h3>
        <p class="text-gray-600">Air quality data will be here...</p>
      </div>

      <!-- Transport Widget -->
      <div class="bg-white rounded-xl shadow-lg p-6 hover:shadow-xl transition">
        <h3 class="text-xl font-semibold mb-4 flex items-center">
          <span class="text-3xl mr-2"></span>
          Transport
        </h3>
        <p class="text-gray-600">Metro & bikes status will be here...</p>
      </div>

      <!-- Events Widget -->
      <div class="bg-white rounded-xl shadow-lg p-6 hover:shadow-xl transition">
        <h3 class="text-xl font-semibold mb-4 flex items-center">
          <span class="text-3xl mr-2"></span>
          Events Today
        </h3>
        <p class="text-gray-600">Top events will be here...</p>
      </div>

      <!-- Traffic Widget -->
      <div class="bg-white rounded-xl shadow-lg p-6 hover:shadow-xl transition">
        <h3 class="text-xl font-semibold mb-4 flex items-center">
          <span class="text-3xl mr-2"></span>
          Traffic
        </h3>
        <p class="text-gray-600">Traffic map will be here...</p>
      </div>

      <!-- 3D City Widget -->
      <div class="bg-white rounded-xl shadow-lg p-6 hover:shadow-xl transition">
        <h3 class="text-xl font-semibold mb-4 flex items-center">
          <span class="text-3xl mr-2"></span>
          3D City View
        </h3>
        <p class="text-gray-600">3D visualization will be here...</p>
      </div>
    </div>

        <!-- <ul class="space-y-2 text-gray-700">
          <li>Погода в реальному часі</li>
          <li> Якість повітря</li>
          <li> Статус транспорту (метро, велопрокат)</li>
          <li> Події сьогодні</li>
          <li> Карта трафіку</li>
          <li> 3D візуалізація міста</li>
        </ul> -->

  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const widgets = ref([]);

onMounted(() => {
  console.log('Dashboard mounted! 🎉');
});
</script>
