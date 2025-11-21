<script setup>
import axios from 'axios'
import { ref, onMounted, reactive, computed } from 'vue'
import '../src/assets/main.css'

const loading = ref(true)
const articles = ref([])
const authors = ref([])
const tags = ref([])
const categories = ref([])
const expandedArticles = ref(new Set())
const showForm = ref(false)
const editingArticle = ref(null)
const searchTag = ref('')

// Данные формы
const formData = reactive({
  title: '',
  content: '',
  author: '',
  category: '',
  tags: []
})

// Объект для хранения ошибок валидации
const errors = reactive({
  title: '',
  content: '',
  author: '',
  category: ''
})

const api = axios.create({
  baseURL: 'http://127.0.0.1:8000/api/'
})

onMounted(async () => {
  try {
    const [articlesResponse, authorsResponse, categoriesResponse, tagsResponse] = await Promise.all([
      api.get('articles/'),
      api.get('authors/'),
      api.get('categories/'),
      api.get('tags/')
    ])
    tags.value = tagsResponse.data
    articles.value = articlesResponse.data
    authors.value = authorsResponse.data
    categories.value = categoriesResponse.data
  } catch (error) {
    console.error('Ошибка загрузки:', error)
  } finally {
    loading.value = false
  }
})

// Фильтрация статей
const filteredArticles = computed(() => {
  if (!searchTag.value.trim()) {
    return articles.value
  }
  
  const searchTerm = searchTag.value.toLowerCase().trim()
  return articles.value.filter(article => {
    if (!article.tags || article.tags.length === 0) return false
    
    return article.tags.some(tag => {
      if (tag && typeof tag === 'object' && tag.name) {
        return tag.name.toLowerCase().includes(searchTerm)
      } else if (typeof tag === 'string') {
        return tag.toLowerCase().includes(searchTerm)
      } else if (typeof tag === 'number') {
        const tagName = GetTagName(tag)
        return tagName.toLowerCase().includes(searchTerm)
      }
      return false
    })
  })
})

const GetTagName = (tagId) => {
  const tag = tags.value.find(t => t.id === tagId)
  return tag ? tag.name : 'Неизвестный тег'
}

const getTagKey = (tag) => {
  if (typeof tag === 'object') return tag.id
  return tag
}

const getTagDisplayName = (tag) => {
  if (typeof tag === 'object' && tag.name) return tag.name
  if (typeof tag === 'number') return GetTagName(tag)
  return tag
}

const GetAuthorById = (authorId) => {
  const author = authors.value.find(author => author.id === authorId)
  return author ? author.name : 'Неизвестный автор'
}

const GetCategoryById = (categoryId) => {
  const category = categories.value.find(cat => cat.id === categoryId)
  return category ? category.name : 'Без категории'
}

const toggleContent = (articleId) => {
  if (expandedArticles.value.has(articleId)) {
    expandedArticles.value.delete(articleId)
  } else {
    expandedArticles.value.add(articleId)
  }
}

// Очистка ошибок
const clearErrors = () => {
  errors.title = ''
  errors.content = ''
  errors.author = ''
  errors.category = ''
}

// Валидация формы
const validateForm = () => {
  clearErrors()
  let isValid = true
  if (!formData.title.trim()) {
    errors.title = 'Заголовок обязателен'
    isValid = false
  } else if (formData.title.length > 100) {
    errors.title = 'Заголовок не должен превышать 100 символов'
    isValid = false
  }
  if (!formData.content.trim()) {
    errors.content = 'Содержание статьи обязательно'
    isValid = false
  } else if (formData.content.length < 10) {
    errors.content = 'Содержание слишком короткое'
    isValid = false
  }
  if (!formData.author) {
    errors.author = 'Выберите автора'
    isValid = false
  }
  if (!formData.category) {
    errors.category = 'Выберите категорию'
    isValid = false
  }

  return isValid
}

const openCreateForm = () => {
  editingArticle.value = null
  formData.title = ''
  formData.content = ''
  formData.author = ''
  formData.category = ''
  formData.tags = []
  clearErrors() // Очищаем ошибки при открытии
  showForm.value = true
}

const openEditForm = (article) => {
  editingArticle.value = article
  formData.title = article.title
  formData.content = article.content
  formData.author = article.author
  formData.category = article.category
  formData.tags = [...article.tags]
  clearErrors() // Очищаем ошибки при открытии
  showForm.value = true
}

const closeForm = () => {
  showForm.value = false
  editingArticle.value = null
  clearErrors()
}

const submitForm = async () => {
  // Запуск валидации перед отправкой
  if (!validateForm()) {
    return // Прерываем отправку, если есть ошибки
  }

  try {
    if (editingArticle.value) {
      await api.put(`articles/${editingArticle.value.id}/`, formData)
    } else {
      await api.post('articles/', formData)
    }
    
    const response = await api.get('articles/')
    articles.value = response.data
    closeForm()
  } catch (error) {
    console.error('Ошибка сохранения:', error)
    alert('Произошла ошибка при сохранении данных')
  }
}

const toggleTag = (tagId) => {
  const index = formData.tags.indexOf(tagId)
  if (index > -1) {
    formData.tags.splice(index, 1)
  } else {
    formData.tags.push(tagId)
  }
}

const isTagSelected = (tagId) => {
  return formData.tags.includes(tagId)
}

const clearSearch = () => {
  searchTag.value = ''
}
</script>

<template>
  <div class="app">
    <header>
      <h1>IT-News</h1>
      <nav>
        <a href="/">Главная</a>
        <a href="/about">О нас</a>
        <a href="/contact">Контакты</a>
        <button @click="openCreateForm" class="create-btn">Создать статью</button>
      </nav>
    </header>

    <main>
      <!-- Поиск по тегам -->
      <div class="search-section">
        <div class="search-container">
          <input 
            v-model="searchTag" 
            type="text" 
            placeholder="Поиск по тегам..."
            class="search-input"
          >
          <button v-if="searchTag" @click="clearSearch" class="clear-search">×</button>
        </div>
        <div v-if="searchTag" class="search-info">
          Найдено статей: {{ filteredArticles.length }}
        </div>
      </div>

      <div v-if="loading" class="loading">Загрузка...</div>
      
      <div v-else class="articles">
        <div v-if="filteredArticles.length === 0" class="no-results">
          <p v-if="searchTag">Статьи с тегом "{{ searchTag }}" не найдены</p>
          <p v-else>Статьи не найдены</p>
        </div>
        
        <div v-for="article in filteredArticles" :key="article.id" class="card">
          <h3>{{ article.title }}</h3>
          <p v-if="expandedArticles.has(article.id)">{{ article.content }}</p>
          <p v-else>{{ article.content.substring(0, 100) }}...</p>
          
          <!-- Отображение тегов -->
          <div v-if="article.tags && article.tags.length > 0" class="tags">
            <span 
              v-for="tag in article.tags" 
              :key="getTagKey(tag)" 
              class="tag"
              @click="searchTag = getTagDisplayName(tag)"
            >
              {{ getTagDisplayName(tag) }}
            </span>
          </div>
          <div v-else class="no-tags">Тегов нет</div>
          
          <div class="card-actions">
            <button @click="toggleContent(article.id)">
              {{ expandedArticles.has(article.id) ? 'Свернуть' : 'Подробнее' }}
            </button>
            <button @click="openEditForm(article)" class="edit-btn">Редактировать</button>
          </div>
          <div class="meta">
            <span>Автор: {{ GetAuthorById(article.author) }}</span>
            <span>Категория: {{ GetCategoryById(article.category) }}</span>
            <span>{{ new Date(article.timestamp).toLocaleDateString() }}</span>
          </div>
        </div>
      </div>
    </main>

    <!-- Форма создания/редактирования -->
    <div v-if="showForm" class="modal-overlay" @click="closeForm">
      <div class="modal-form" @click.stop>
        <h2>{{ editingArticle ? 'Редактировать статью' : 'Создать статью' }}</h2>
        
        <!-- novalidate, чтобы использовать нашу JS валидацию -->
        <form @submit.prevent="submitForm" novalidate>
          <div class="form-group">
            <label>Заголовок:</label>
            <input 
              v-model="formData.title" 
              type="text" 
              :class="{ 'is-invalid': errors.title }"
            >
            <span v-if="errors.title" class="error-message">{{ errors.title }}</span>
          </div>
          
          <div class="form-group">
            <label>Содержание:</label>
            <textarea 
              v-model="formData.content" 
              rows="6" 
              :class="{ 'is-invalid': errors.content }"
            ></textarea>
            <span v-if="errors.content" class="error-message">{{ errors.content }}</span>
          </div>
          
          <div class="form-group">
            <label>Автор:</label>
            <select 
              v-model="formData.author" 
              :class="{ 'is-invalid': errors.author }"
            >
              <option value="">Выберите автора</option>
              <option v-for="author in authors" :key="author.id" :value="author.id">
                {{ author.name }}
              </option>
            </select>
            <span v-if="errors.author" class="error-message">{{ errors.author }}</span>
          </div>
          
          <div class="form-group">
            <label>Категория:</label>
            <select 
              v-model="formData.category" 
              :class="{ 'is-invalid': errors.category }"
            >
              <option value="">Выберите категорию</option>
              <option v-for="category in categories" :key="category.id" :value="category.id">
                {{ category.name }}
              </option>
            </select>
            <span v-if="errors.category" class="error-message">{{ errors.category }}</span>
          </div>
          
          <div class="form-group">
            <label>Теги:</label>
            <div class="tags-selector">
              <div 
                v-for="tag in tags" 
                :key="tag.id"
                :class="['tag-option', { selected: isTagSelected(tag.id) }]"
                @click="toggleTag(tag.id)"
              >
                {{ tag.name }}
              </div>
            </div>
            <div class="selected-tags">
              <span>Выбрано: {{ formData.tags.length }}</span>
            </div>
          </div>
          
          <div class="form-actions">
            <button type="button" @click="closeForm" class="cancel-btn">Отмена</button>
            <button type="submit" class="submit-btn">
              {{ editingArticle ? 'Обновить' : 'Создать' }}
            </button>
          </div>
        </form>
      </div>
    </div>

    <footer>
      <p>&copy; IT-News</p>
    </footer>
  </div>
</template>

<style scoped>
.app {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  position: relative;
}

/* --- СТИЛИ ВАЛИДАЦИИ --- */
.is-invalid {
  border-color: #dc3545 !important;
  background-color: #fff8f8;
}

.error-message {
  display: block;
  color: #dc3545;
  font-size: 12px;
  margin-top: 4px;
}
/* ------------------------------ */

/* Стили для поиска */
.search-section {
  margin-bottom: 20px;
}

.search-container {
  position: relative;
  max-width: 300px;
}

.search-input {
  width: 100%;
  padding: 10px 35px 10px 15px;
  border: 1px solid #ddd;
  border-radius: 20px;
  font-size: 14px;
}

.clear-search {
  position: absolute;
  right: 10px;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  font-size: 18px;
  cursor: pointer;
  color: #999;
}

.clear-search:hover {
  color: #333;
}

.search-info {
  margin-top: 10px;
  font-size: 14px;
  color: #666;
}

/* Стили для тегов */
.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
  margin: 10px 0;
}

.tag {
  background-color: #e9ecef;
  padding: 4px 8px;
  border-radius: 12px;
  font-size: 12px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.tag:hover {
  background-color: #007bff;
  color: white;
}

.no-tags {
  font-size: 12px;
  color: #999;
  font-style: italic;
  margin: 10px 0;
}

/* Стили для выбора тегов в форме */
.tags-selector {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin: 10px 0;
}

.tag-option {
  background-color: #f8f9fa;
  padding: 6px 12px;
  border: 1px solid #dee2e6;
  border-radius: 16px;
  font-size: 12px;
  cursor: pointer;
  transition: all 0.2s;
}

.tag-option:hover {
  background-color: #e9ecef;
}

.tag-option.selected {
  background-color: #007bff;
  color: white;
  border-color: #007bff;
}

.selected-tags {
  font-size: 12px;
  color: #666;
  margin-top: 5px;
}

.no-results {
  text-align: center;
  padding: 40px;
  color: #666;
}

.card-actions {
  display: flex;
  gap: 10px;
  margin: 10px 0;
}

.card-actions button {
  padding: 0.5em 1em;
  border-radius: 4px;
  border: 0px;
  color: white;
  cursor: pointer;
}

.card-actions button:first-child {
  background-color: green;
}

.card-actions button:first-child:hover {
  background-color: darkgreen;
}

.edit-btn {
  background-color: #007bff;
}

.edit-btn:hover {
  background-color: #0056b3;
}

.create-btn {
  padding: 0.5em 1em;
  background-color: #28a745;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  margin-left: 15px;
}

.create-btn:hover {
  background-color: #218838;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-form {
  background: white;
  padding: 30px;
  border-radius: 8px;
  width: 90%;
  max-width: 500px;
  max-height: 90vh;
  overflow-y: auto;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.form-group {
  margin-bottom: 15px;
}

.form-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}

.form-group input,
.form-group textarea,
.form-group select {
  width: 100%;
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  box-sizing: border-box;
}

/* Фокус для полей */
.form-group input:focus,
.form-group textarea:focus,
.form-group select:focus {
  border-color: #80bdff;
  outline: 0;
  box-shadow: 0 0 0 0.2rem rgba(0, 123, 255, 0.25);
}

.form-actions {
  display: flex;
  gap: 10px;
  justify-content: flex-end;
  margin-top: 20px;
}

.cancel-btn {
  padding: 8px 16px;
  background-color: #6c757d;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.cancel-btn:hover {
  background-color: #545b62;
}

.submit-btn {
  padding: 8px 16px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.submit-btn:hover {
  background-color: #0056b3;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
}

nav a {
  margin-left: 15px;
  text-decoration: none;
  color: #333;
}

.loading {
  text-align: center;
  padding: 40px;
}

.articles {
  display: grid;
  gap: 20px;
}

.card {
  border: 1px solid #ddd;
  padding: 20px;
  border-radius: 8px;
}

.card h3 {
  margin: 0 0 10px 0;
}

.meta {
  display: flex;
  justify-content: space-between;
  margin-top: 15px;
  font-size: 0.9em;
  color: #666;
}

footer {
  text-align: center;
  margin-top: 40px;
  padding-top: 20px;
  border-top: 1px solid #ddd;
}
</style>