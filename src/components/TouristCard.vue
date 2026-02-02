<template>
  <div class="tourist-card">
    <div class="card-header">
      <img :src="spot.image" :alt="spot.name" />
      <button @click.stop="toggleFavorite" :class="{ active: isFavorite }">
        <svg
          xmlns="http://www.w3.org/2000/svg"
          viewBox="0 0 24 24"
          fill="currentColor"
          width="24"
          height="24"
        >
          <path
            d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"
          />
        </svg>
      </button>
    </div>

    <div class="card-body">
      <h3>{{ spot.name }}</h3>

      <div class="rating">
        <span>{{ spot.rating }}</span>
        <div class="stars">
          <span v-for="star in 5" :key="star" :class="{ filled: star <= Math.round(spot.rating) }"
            >★</span
          >
        </div>
      </div>

      <p class="description">
        {{ spot.description }}
      </p>

      <div class="tags">
        <span v-for="tag in spot.tags" :key="tag">{{ tag }}</span>
      </div>

      <div class="card-footer">
        <slot name="footer"></slot>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

defineProps(['spot'])

const emit = defineEmits(['toggleFavorite'])

const isFavorite = ref(false)

function toggleFavorite() {
  emit('toggleFavorite')
  isFavorite.value = !isFavorite.value
}
</script>

<style scoped>
.tourist-card {
  background-color: white;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  overflow: hidden;
  transition:
    transform 0.2s,
    box-shadow 0.2s;
  cursor: pointer;
  /* display: flex;
  flex-direction: column;
  height: 100%; */
}

.tourist-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
}

.card-header {
  position: relative;
  width: 100%;
  height: 200px;
  overflow: hidden;
}

.card-header img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s;
}

.tourist-card:hover img {
  transform: scale(1.05);
}

.card-header button {
  position: absolute;
  top: 12px;
  right: 12px;
  background-color: rgba(255, 255, 255, 0.9);
  border: none;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.2s;
  color: #ccc;
}

.card-header button:hover {
  background-color: white;
  transform: scale(1.1);
}

.card-header button.active {
  color: #e91e63;
}

.card-body {
  padding: 16px;
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.card-body h3 {
  margin: 0;
  font-size: 1.25rem;
  font-weight: 600;
  color: #333;
}

.rating > span {
  font-weight: 600;
  color: #666;
  font-size: 0.9rem;
}

.rating .stars > span {
  color: #ddd;
  font-size: 1.2rem;
}

.description {
  color: #666;
  font-size: 0.9rem;
  line-height: 1.5;
  margin: 0;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-top: auto;
}

.tags span {
  background-color: #e3f2fd;
  color: #1976d2;
  padding: 4px 10px;
  border-radius: 12px;
  font-size: 0.75rem;
  font-weight: 500;
}

.card-footer {
  padding-top: 12px;
}
</style>
