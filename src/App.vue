<script setup>
import { ref } from 'vue'

const searchQuery = ref('')
const weatherData = ref({
  city: 'Warszawa',
  temp: '22',
  condition: 'Słonecznie',
  humidity: '45',
  wind: '12'
})
const isLoading = ref(false)

const searchWeather = () => {
  if (!searchQuery.value) return;
  
  isLoading.value = true;
  // Mock API call
  setTimeout(() => {
    const mockCities = {
      'londyn': { temp: '15', condition: 'Deszczowo', humidity: '80', wind: '20' },
      'paryz': { temp: '25', condition: 'Pochmurnie', humidity: '55', wind: '8' },
      'nowy jork': { temp: '18', condition: 'Wietrznie', humidity: '60', wind: '25' },
    }
    
    const key = searchQuery.value.toLowerCase()
    if (mockCities[key]) {
      weatherData.value = { city: searchQuery.value.charAt(0).toUpperCase() + searchQuery.value.slice(1), ...mockCities[key] }
    } else {
      // Random mock data for other cities
      weatherData.value = {
        city: searchQuery.value.charAt(0).toUpperCase() + searchQuery.value.slice(1),
        temp: Math.floor(Math.random() * 30).toString(),
        condition: ['Słonecznie', 'Pochmurnie', 'Deszczowo'][Math.floor(Math.random() * 3)],
        humidity: Math.floor(Math.random() * 60 + 30).toString(),
        wind: Math.floor(Math.random() * 30).toString()
      }
    }
    isLoading.value = false;
    searchQuery.value = '';
  }, 600)
}
</script>

<template>
  <div class="app-container">
    <div class="weather-card">
      <div class="search-box">
        <input 
          v-model="searchQuery" 
          @keyup.enter="searchWeather"
          type="text" 
          class="search-input" 
          placeholder="Wpisz nazwę miasta..."
        >
        <button @click="searchWeather" class="search-btn" :disabled="isLoading">
          {{ isLoading ? '...' : 'Szukaj' }}
        </button>
      </div>

      <div v-if="weatherData" class="weather-info">
        <h2 class="city-name">{{ weatherData.city }}</h2>
        <div class="condition">{{ weatherData.condition }}</div>
        <div class="temperature">{{ weatherData.temp }}°C</div>
        
        <div class="details">
          <div class="detail-item">
            <span class="detail-label">Wilgotność</span>
            <span class="detail-value">{{ weatherData.humidity }}%</span>
          </div>
          <div class="detail-item">
            <span class="detail-label">Wiatr</span>
            <span class="detail-value">{{ weatherData.wind }} km/h</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
