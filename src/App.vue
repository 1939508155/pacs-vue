<template>
  <div id="app">
    <nav v-if="!['Login', 'Registration', 'ReportWriting'].includes($route.name)" class="nav">
      <span class="brand">pacs-vue</span>
      <router-link to="/home">首页</router-link>
      <router-link to="/about">关于</router-link>
    </nav>
    <main :class="{ main: !['Login', 'Registration', 'ReportWriting'].includes($route.name) }">
      <router-view />
    </main>
  </div>
</template>

<script>
export default {
  name: 'App'
}
</script>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: 'Helvetica Neue', Arial, 'PingFang SC', 'Microsoft YaHei', sans-serif;
  color: #2c3e50;
  background: #f5f7fa;
}

.nav {
  display: flex;
  align-items: center;
  gap: 24px;
  padding: 0 32px;
  height: 56px;
  background: #ffffff;
  border-bottom: 1px solid #e4e7ed;
}

.nav .brand {
  font-weight: 700;
  color: #41b883;
}

.nav a {
  color: #606266;
  text-decoration: none;
}

.nav a.router-link-exact-active {
  color: #41b883;
  font-weight: 600;
}

.main {
  max-width: 960px;
  margin: 32px auto;
  padding: 24px;
  background: #ffffff;
  border-radius: 8px;
}
</style>
