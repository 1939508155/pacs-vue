<template>
  <div class="home">
    <h1>首页</h1>
    <p>Vue 2.7 + Vite + vue-router 3 + Vuex 3</p>

    <h2>Vuex 计数器示例</h2>
    <p>count：<strong>{{ count }}</strong>，doubleCount：<strong>{{ doubleCount }}</strong></p>
    <div class="actions">
      <button @click="decrement">-1</button>
      <button @click="increment">+1</button>
      <button @click="incrementAsync">异步 +1</button>
    </div>
  </div>
</template>

<script>
import { mapState, mapGetters, mapMutations, mapActions } from 'vuex'

export default {
  name: 'HomeView',
  computed: {
    ...mapState(['count']),
    ...mapGetters(['doubleCount'])
  },
  methods: {
    ...mapMutations(['increment', 'decrement']),
    ...mapActions(['incrementAsync'])
  }
}
</script>

<style scoped>
.actions {
  display: flex;
  gap: 12px;
}

button {
  padding: 8px 16px;
  border: 1px solid #41b883;
  border-radius: 4px;
  background: #ffffff;
  color: #41b883;
  cursor: pointer;
}

button:hover {
  background: #41b883;
  color: #ffffff;
}
</style>
