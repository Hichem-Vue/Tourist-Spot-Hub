<template>
  <form class="form" @submit.prevent="$emit('addNewSpot')">
    <div class="form-group">
      <label for="name">الاسم:</label>
      <input
        id="name"
        type="text"
        class="form-input"
        placeholder="مثال: أهرامات الجيزة"
        v-model="name"
      />
    </div>

    <div class="form-group">
      <label for="description">الوصف:</label>
      <textarea
        id="description"
        class="form-input"
        rows="3"
        placeholder="وصف مختصر عن النقطة السياحية..."
        v-model="description"
      ></textarea>
    </div>

    <div class="form-group">
      <label for="image">رابط الصورة:</label>
      <input
        id="image"
        type="url"
        class="form-input"
        placeholder="https://example.com/image.jpg"
        v-model="url"
      />
    </div>

    <div class="form-group">
      <label for="rating">التقييم (1-5):</label>
      <input
        id="rating"
        type="number"
        min="1"
        max="5"
        step="0.1"
        class="form-input"
        v-model="rating"
      />
    </div>

    <div class="form-group">
      <label for="tags">العلامات:</label>
      <input
        id="tags"
        type="text"
        class="form-input"
        placeholder="تاريخي، ثقافي، طبيعي"
        v-model="tagInput"
        @keyup.ctrl="$emit('addTag')"
      />
    </div>

    <div class="modal-tags">
      <span v-for="tag in tags" :key="tag">
        {{ tag }}
        <button type="button" @click="$emit('removeTag', tag)">X</button>
      </span>
    </div>

    <button type="submit" class="btn btn-success">إضافة</button>
  </form>
</template>

<script setup>
defineEmits(['addNewSpot', 'addTag', 'removeTag'])
const name = defineModel('name')
const description = defineModel('description')
const url = defineModel('url')
const rating = defineModel('rating')
const tagInput = defineModel('tagInput')
const tags = defineModel('tags')
</script>

<style scoped>
.form {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.form-group label {
  font-weight: 500;
  color: #555;
  font-size: 0.9rem;
}

.form-input {
  padding: 5px 12px;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 0.9rem;
}

.form-input:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.modal-tags span {
  position: relative;
}

.modal-tags button {
  position: absolute;
  top: -4px;
  right: -3px;
  background-color: #b61313;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 11px;
}
</style>
