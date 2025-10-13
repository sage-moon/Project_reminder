<template>
  <div class="shop-container">
    <header>
      <h1>🛒 MyShop</h1>
      <nav>
        <ul>
          <li><a href="#">홈</a></li>
          <li><a href="#">상품</a></li>
          <li><a href="#">고객센터</a></li>
        </ul>
      </nav>
    </header>

    <main>
      <section class="intro">
        <h2>오늘의 추천 상품</h2>
        <p>{{ message }}</p>
      </section>

      <section class="product-list">
        <div v-for="n in 3" :key="n" class="product-card">
          <img :src="`/assets/product${n}.jpg`" alt="상품 이미지">
          <p>상품 {{ n }}</p>
          <button>구매하기</button>
        </div>
      </section>
    </main>

    <footer>
      <p>© 2025 MyShop</p>
    </footer>
  </div>
</template>

<script setup>
import axios from 'axios'
import { ref, onMounted } from 'vue'

const message = ref('서버 응답 대기 중...')

onMounted(async () => {
  try {
    const res = await axios.get('http://localhost:8080/')
    message.value = res.data
  } catch (e) {
    message.value = 'Spring Boot 서버 응답 실패'
    console.error(e)
  }
})
</script>

<style scoped>
.shop-container {
  font-family: 'Noto Sans KR', sans-serif;
  background-color: #f6f6f6;
  min-height: 100vh;
  margin: 0;
}
header {
  background-color: #2a9d8f;
  color: white;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 30px;
}
nav ul {
  display: flex;
  list-style: none;
  gap: 20px;
  margin: 0;
}
.product-list {
  display: flex;
  justify-content: center;
  gap: 30px;
  padding: 40px;
}
.product-card {
  background: white;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
  width: 200px;
  text-align: center;
}
footer {
  text-align: center;
  padding: 20px;
  background-color: #e9ecef;
}
</style>
