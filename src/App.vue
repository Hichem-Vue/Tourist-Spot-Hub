<template>
  <div class="app">
    <header>
      <h1>🏛️ Tourist Spot Hub</h1>
      <p>معرض مواقع سياحية</p>
    </header>

    <main>
      <div class="controls">
        <div class="controls-left">
          <button class="btn btn-primary" @click="isAddSpot = true">+ إضافة نقطة سياحية</button>
        </div>
        <div class="stats">
          <span class="stat">إجمالي النقاط: {{ tourists.length }}</span>
          <span class="stat">المفضلة: {{ favorites.length }}</span>
        </div>
      </div>

      <div class="spots-grid">
        <TouristCard
          v-for="spot in tourists"
          :key="spot.id"
          :spot="spot"
          @toggleFavorite="toggleFavorite(spot)"
          @click="showSpot(spot)"
        >
          <template #footer>
            <button class="btn btn-danger" @click.stop="deleteSpot(spot.id)">حذف</button>
          </template>
        </TouristCard>
      </div>

      <div v-if="tourists.length === 0" class="empty-state">
        <p>لا توجد نقاط سياحية حالياً. ابدأ بإضافة نقطة جديدة!</p>
      </div>
    </main>

    <!-- Modal For Details -->
    <Transition name="modal">
      <Teleport to="body">
        <Modal v-if="isShowModal" @close="isShowModal = false" title="التفاصيل">
          <div class="modal-details">
            <img :src="selectSpot.image" :alt="selectSpot.name" />
            <h2 class="modal-title">{{ selectSpot.name }}</h2>
            <div class="rating">
              <span>{{ selectSpot.rating }}</span>
              <div class="stars">
                <span
                  v-for="star in 5"
                  :key="star"
                  :class="{ filled: star <= Math.round(selectSpot.rating) }"
                  >★</span
                >
              </div>
            </div>
            <p class="modal-description">
              {{ selectSpot.description }}
            </p>

            <div class="modal-tags">
              <span v-for="tag in selectSpot.tags" :key="tag">{{ tag }}</span>
            </div>
          </div>
        </Modal>
      </Teleport>
    </Transition>

    <!-- Modal For Add New Spot -->
    <Transition name="modal">
      <Teleport to="body">
        <Modal v-if="isAddSpot" @close="isAddSpot = false" title="إضافة نقطة سياحية جديدة">
          <SpotForm
            v-model:name="name"
            v-model:description="description"
            v-model:url="url"
            v-model:rating="rating"
            v-model:tagInput="tagInput"
            v-model:tags="tags"
            @addNewSpot="addNewSpot"
            @addTag="addTag"
            @removeTag="removeTag"
          />
        </Modal>
      </Teleport>
    </Transition>
  </div>
</template>

<script setup>
import { ref } from 'vue'

import TouristCard from './components/TouristCard.vue'
import Modal from './components/ShowDialog.vue'

import pyramids from './assets/images/pyramids.jpg'
import petra from './assets/images/petra.jpg'
import eiffel from './assets/images/eiffel-tower.jpg'
import khalifa from './assets/images/burj-khalifa.jpg'
import SpotForm from './components/SpotForm.vue'

const tourists = ref([
  {
    id: 1,
    name: 'أهرامات الجيزة',
    description:
      'أهرامات الجيزة هي مجمع أثري في مصر، وتتضمن ثلاثة أهرامات كبيرة وأبو الهول. تعد من عجائب الدنيا السبع القديمة, أهرامات الجيزة هي مجمع أثري في مصر، وتتضمن ثلاثة أهرامات كبيرة وأبو الهول. تعد من عجائب الدنيا السبع القديمة.',
    image: pyramids,
    rating: 4.1,
    tags: ['تاريخي', 'ثقافي', 'عجائب الدنيا'],
  },
  {
    id: 2,
    name: 'برج خليفة',
    description:
      'برج خليفة هو أطول مبنى في العالم، يقع في دبي. يوفر إطلالات خلابة على المدينة من سطح المراقبة.',
    image: khalifa,
    rating: 4.9,
    tags: ['عمارة', 'حديث', 'دبي'],
  },
  {
    id: 3,
    name: 'البتراء',
    description:
      'البتراء مدينة أثرية في الأردن، نحتت في الصخر الوردي. تعرف أيضاً باسم المدينة الوردية.',
    image: petra,
    rating: 4.7,
    tags: ['تاريخي', 'طبيعي', 'آثار'],
  },
  {
    id: 4,
    name: 'برج إيفل',
    description:
      'برج إيفل هو رمز باريس وفرنسا. يبلغ ارتفاعه 330 متراً وهو أحد أشهر المعالم السياحية في العالم.',
    image: eiffel,
    rating: 4.6,
    tags: ['عمارة', 'ثقافي', 'باريس'],
  },
])

const favorites = ref([])

function toggleFavorite(spot) {
  if (favorites.value.includes(spot.id)) {
    const index = favorites.value.indexOf(spot.id)
    favorites.value.splice(index, 1)
  } else {
    favorites.value.push(spot.id)
  }
}

function deleteSpot(id) {
  if (confirm('هل أنت متأكد من حذف هذه النقطة السياحية؟')) {
    tourists.value = tourists.value.filter((spot) => spot.id !== id)

    const index = favorites.value.indexOf(id)

    favorites.value.splice(index, 1)
  }
}

const isShowModal = ref(false)

const selectSpot = ref({})

function showSpot(spot) {
  selectSpot.value = spot
  isShowModal.value = true
}

const isAddSpot = ref(false)

const name = ref('')
const description = ref('')
const url = ref('')
const rating = ref(5.0)
const tagInput = ref('')
const tags = ref([])

function addTag() {
  tags.value.push(tagInput.value)
  tagInput.value = ''
}

function removeTag(tag) {
  const index = tags.value.indexOf(tag)
  tags.value.splice(index, 1)
}

function addNewSpot() {
  tourists.value.push({
    id: new Date(),
    name: name.value,
    description: description.value,
    image: url.value,
    rating: rating.value,
    tags: tags.value.length > 0 ? tags.value : ['عام'],
  })

  isAddSpot.value = false

  name.value = ''
  description.value = ''
  url.value = ''
  rating.value = 5.0
  tags.value = []
}
</script>

<style scoped>
.app {
  min-height: 100vh;
  padding: 20px;
}

header {
  text-align: center;
  color: white;
  margin-bottom: 32px;
  padding: 20px;
}

header h1 {
  font-size: 2.5rem;
  margin-bottom: 8px;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}

header p {
  font-size: 1.2rem;
  opacity: 0.9;
}

main {
  max-width: 1200px;
  margin: 0 auto;
}

.controls {
  background-color: white;
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  margin-bottom: 24px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 16px;
}

.sort-controls {
  display: flex;
  align-items: center;
  gap: 8px;
}

.sort-controls label {
  font-weight: 500;
  color: #333;
}

.select-input {
  padding: 5px 12px;
  border: 1px solid #ddd;
  border-radius: 6px;
  cursor: pointer;
}

.stats {
  display: flex;
  gap: 16px;
}

.stat {
  background: #f5f5f5;
  padding: 5px 16px;
  border-radius: 8px;
  font-weight: 500;
  color: #666;
}

/* Attracions Spots */
.spots-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 24px;
  margin-bottom: 24px;
}

.empty-state {
  text-align: center;
  padding: 60px 20px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.empty-state p {
  font-size: 1.1rem;
  color: #666;
}

/* Modal Styles */
.modal-details {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.modal-details img {
  width: 100%;
  height: 300px;
  object-fit: cover;
  border-radius: 8px;
}

.modal-title {
  font-size: 1.75rem;
  color: #333;
  margin: 0;
}

.rating > span {
  font-weight: 600;
  color: #666;
  font-size: 1.1rem;
}

.rating .stars > span {
  color: #ddd;
  font-size: 1.4rem;
}

.modal-description {
  color: #666;
  line-height: 1.7;
  font-size: 1rem;
  margin: 0;
}

@media (max-width: 768px) {
  header h1 {
    font-size: 2rem;
  }

  .controls {
    flex-direction: column;
    align-items: stretch;
  }

  .spots-grid {
    grid-template-columns: 1fr;
  }
}

.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.3s ease;
}
.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}
</style>
