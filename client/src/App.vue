<script setup>
import { ref, onMounted } from 'vue'

const loading = ref(true)
const articles = ref([])
const authors = ref([])
const expandedArticles = ref(new Set())

onMounted(async () => {
  try {
    const response = await fetch('http://localhost:8000/gg/articles/')
    const responseAuthor = await fetch('http://localhost:8000/gg/author/')
    authors.value = await responseAuthor.json()
    articles.value = await response.json()
  } catch (error) {
    console.error('Ошибка загрузки:', error)
  } finally {
    loading.value = false
  }
})

const GetAuthorById = (authorId) => {
  const author = authors.value.find(author => author.id === authorId)
  return author ? author.name : 'Неизвестный автор'
}

const toggleContent = (articleId) => {
  if (expandedArticles.value.has(articleId)) {
    expandedArticles.value.delete(articleId)
  } else {
    expandedArticles.value.add(articleId)
  }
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
      </nav>
    </header>

    <main>
      <div v-if="loading" class="loading">Загрузка...</div>
      
      <div v-else class="articles">
        <div v-for="article in articles" :key="article.id" class="card">
          <h3>{{ article.title }}</h3>
          <p v-if="expandedArticles.has(article.id)">{{ article.content }}</p>
          <p v-else>{{ article.content.substring(0, 100) }}...</p>
          <button @click="toggleContent(article.id)">
            {{ expandedArticles.has(article.id) ? 'Свернуть' : 'Подробнее' }}
          </button>
          <div class="meta">
            <span>Автор: {{ GetAuthorById(article.author) }}</span>
            <span>{{ new Date(article.timestamp).toLocaleDateString() }}</span>
          </div>
        </div>
      </div>
    </main>

    <footer>
      <p>&copy; IT-News Курсач</p>
    </footer>
  </div>
</template>

<style scoped>
.app {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

.card>button{
  padding: 0.5em;
  border-radius: 15%;
  border: 0px;
  background-color: green;
  color: white;
  cursor: pointer;
}

button:hover{
  background-color: darkgreen;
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