<template>
  <div class="login-page">
    <header class="topbar">
      <div class="brand">
        <span class="brand-mark"><span></span><span></span><span></span><span></span></span>
        <span class="brand-name">PACS<span>云影像</span></span>
      </div>
      <div class="topbar-right"><span class="status-dot"></span> 智慧医疗影像工作平台</div>
    </header>

    <main class="login-layout">
      <section class="intro">
        <div class="intro-content">
          <div class="eyebrow"><span></span> 新一代医疗影像平台</div>
          <h1>让影像诊断<br /><em>更简单，更高效。</em></h1>
          <p class="intro-copy">连接影像、数据与临床，<br />为每一次精准诊断提供可靠支持。</p>
          <div class="feature-list">
            <div><span class="feature-icon">✳</span><span>高效阅片<small>流畅浏览，精准诊断</small></span></div>
            <div><span class="feature-icon">◇</span><span>安全可靠<small>数据守护，安心使用</small></span></div>
            <div><span class="feature-icon">⌘</span><span>互联协同<small>打破壁垒，高效协作</small></span></div>
          </div>
        </div>
        <div class="visual" aria-hidden="true">
          <div class="visual-grid"></div>
          <div class="orbit orbit-one"></div><div class="orbit orbit-two"></div>
          <div class="visual-glow"></div>
          <div class="scan-card">
            <div class="scan-top"><span><i></i> IMAGING WORKSPACE</span><span>•••</span></div>
            <div class="scan-body">
              <div class="scan-sidebar"><b></b><b></b><b></b><b></b><b></b></div>
              <div class="scan-screen">
                <div class="scan-label">STUDY VIEW <span>01 / 04</span></div>
                <svg viewBox="0 0 280 220" class="scan-image" fill="none" xmlns="http://www.w3.org/2000/svg">
                  <defs><radialGradient id="scanGlow"><stop stop-color="#8BBDFF" stop-opacity=".45"/><stop offset="1" stop-color="#3F7ECD" stop-opacity="0"/></radialGradient><linearGradient id="bone" x1="0" y1="0" x2="1" y2="1"><stop stop-color="#C4DEFF" stop-opacity=".8"/><stop offset="1" stop-color="#73A8EE" stop-opacity=".15"/></linearGradient></defs>
                  <ellipse cx="140" cy="111" rx="112" ry="100" fill="url(#scanGlow)"/>
                  <path d="M140 26c-17-10-41-8-55 7-16 16-18 37-23 56-5 24-15 45-12 64 3 21 17 31 35 34 21 4 40-7 55-17 15 10 34 21 55 17 18-3 32-13 35-34 3-19-7-40-12-64-5-19-7-40-23-56-14-15-38-17-55-7Z" stroke="url(#bone)" stroke-width="2"/>
                  <path d="M132 43C114 32 95 37 85 53 74 70 76 91 69 112c-8 24-14 48 0 58 14 11 39 2 56-12 7-6 9-15 9-26V55c0-5 0-9-2-12Zm16 0c18-11 37-6 47 10 11 17 9 38 16 59 8 24 14 48 0 58-14 11-39 2-56-12-7-6-9-15-9-26V55c0-5 0-9 2-12Z" fill="#83B5F2" fill-opacity=".13" stroke="#B7D7FF" stroke-opacity=".5"/>
                  <path d="M140 26v126m-9-114 9 6 9-6M89 55l38 21m-44-5 44 20m-48-3 48 19m-52-2 52 18m64-68-38 21m44-5-44 20m48-3-48 19m52-2-52 18" stroke="#B7D7FF" stroke-opacity=".32" stroke-width="1.5"/>
                  <path d="M140 26v-9m-9 0h18M38 110h16m172 0h16M140 187v12" stroke="#7BB8FF" stroke-opacity=".5"/>
                </svg>
                <div class="scan-bottom"><span>R</span><span>DIAGNOSTIC IMAGE</span><span>L</span></div>
              </div>
            </div>
          </div>
          <div class="float-label float-one"><span class="pulse-icon">✚</span><div>影像中心<small>智能诊断工作站</small></div></div>
          <div class="float-label float-two"><span class="float-check">✓</span><div>系统运行正常<small>安全 · 稳定 · 高效</small></div></div>
        </div>
        <div class="intro-bottom"><span>专注医疗影像，助力精准诊断</span><span>01 / 03</span></div>
      </section>

      <section class="login-panel">
        <div class="form-wrap">
          <div class="form-heading"><div class="welcome-tag">WELCOME BACK <span></span></div><h2>欢迎回来</h2><p>登录您的账号，开启高效影像工作</p></div>
          <form @submit.prevent="submitLogin">
            <label for="username">账号</label>
            <div class="input-wrap"><svg viewBox="0 0 24 24" fill="none" aria-hidden="true"><circle cx="12" cy="8" r="3.5"/><path d="M5 20c.4-3.8 3-6 7-6s6.6 2.2 7 6"/></svg><input id="username" v-model.trim="username" autocomplete="username" placeholder="请输入您的账号" required /></div>
            <label for="password" class="password-label">密码</label>
            <div class="input-wrap"><svg viewBox="0 0 24 24" fill="none" aria-hidden="true"><rect x="5" y="10" width="14" height="10" rx="2"/><path d="M8 10V7a4 4 0 0 1 8 0v3m-4 4v2"/></svg><input id="password" v-model="password" :type="showPassword ? 'text' : 'password'" autocomplete="current-password" placeholder="请输入您的密码" required /><button class="show-password" type="button" :aria-label="showPassword ? '隐藏密码' : '显示密码'" @click="showPassword = !showPassword"><svg viewBox="0 0 24 24" fill="none" aria-hidden="true"><path d="M2.5 12s3.5-5 9.5-5 9.5 5 9.5 5-3.5 5-9.5 5-9.5-5-9.5-5Z"/><circle cx="12" cy="12" r="2.5"/><path v-if="showPassword" d="M4 4l16 16"/></svg></button></div>
            <div class="form-options"><label class="remember"><input v-model="remember" type="checkbox" /> <span>记住账号</span></label><span class="help-text">忘记密码？请联系管理员</span></div>
            <button class="submit-button" type="submit">登 录 <span>→</span></button>
            <p v-if="message" class="form-message" role="status">{{ message }}</p>
          </form>
          <div class="secure-note"><svg viewBox="0 0 24 24" fill="none" aria-hidden="true"><path d="M12 3 5 6v5c0 4.5 2.8 7.8 7 10 4.2-2.2 7-5.5 7-10V6l-7-3Z"/><path d="m9 12 2 2 4-4"/></svg> 安全连接，保护您的数据与隐私</div>
        </div>
        <footer class="panel-footer">© 2025 PACS 云影像平台 <span>·</span> 用科技守护健康</footer>
      </section>
    </main>
  </div>
</template>

<script>
export default {
  name: 'LoginView',
  data() {
    return { username: '', password: '', remember: false, showPassword: false, message: '' }
  },
  mounted() {
    this.username = localStorage.getItem('pacs-remembered-username') || ''
    this.remember = Boolean(this.username)
  },
  methods: {
    submitLogin() {
      if (this.remember) localStorage.setItem('pacs-remembered-username', this.username)
      else localStorage.removeItem('pacs-remembered-username')
      this.message = '登录服务尚未接入，请联系管理员。'
    }
  }
}
</script>

<style scoped>
.login-page { min-height: 100vh; color: #17243d; background: #fff; }
.topbar { height: 76px; padding: 0 6%; display: flex; align-items: center; justify-content: space-between; border-bottom: 1px solid #edf0f5; }
.brand { display: flex; align-items: center; gap: 11px; }
.brand-mark { width: 34px; height: 34px; display: grid; grid-template-columns: repeat(2, 1fr); gap: 3px; transform: rotate(-8deg); }
.brand-mark span { background: #3978eb; border-radius: 4px; }
.brand-mark span:nth-child(2) { background: #83b3ff; }.brand-mark span:nth-child(3) { background: #6e9ff5; }
.brand-name { font-size: 20px; font-weight: 800; letter-spacing: -.8px; color: #183052; }.brand-name span { margin-left: 5px; font-size: 15px; letter-spacing: 0; font-weight: 600; }
.topbar-right { color: #8995a8; font-size: 12px; letter-spacing: .5px; }.status-dot { display: inline-block; width: 7px; height: 7px; margin-right: 6px; border-radius: 50%; background: #62c5ae; }
.login-layout { min-height: calc(100vh - 76px); display: grid; grid-template-columns: 55% 45%; }
.intro { position: relative; overflow: hidden; min-height: 700px; background: linear-gradient(145deg, #f3f8ff 0%, #eaf3ff 55%, #e0edff 100%); }
.intro-content { position: relative; z-index: 2; margin: 11% 0 0 12%; }.eyebrow { display: inline-flex; align-items: center; gap: 8px; padding: 7px 11px; border: 1px solid #d2e4ff; border-radius: 5px; color: #4a7fc9; font-size: 11px; letter-spacing: 1px; font-weight: 600; background: rgba(255,255,255,.55); }.eyebrow span { width: 6px; height: 6px; border-radius: 50%; background: #5f97f1; }
.intro h1 { margin: 25px 0 19px; font-size: clamp(32px, 3vw, 45px); line-height: 1.4; letter-spacing: 1px; font-weight: 700; color: #213a5c; }.intro h1 em { color: #3979e6; font-style: normal; }.intro-copy { margin: 0; color: #8192aa; font-size: 14px; line-height: 1.9; }
.feature-list { display: flex; gap: 28px; margin-top: 34px; }.feature-list > div { display: flex; gap: 9px; align-items: flex-start; color: #435b7b; font-size: 12px; font-weight: 600; white-space: nowrap; }.feature-list small { display: block; margin-top: 6px; color: #9baac0; font-size: 10px; font-weight: 400; }.feature-icon { display: flex; align-items: center; justify-content: center; width: 30px; height: 30px; background: #fff; border: 1px solid #e3edfc; border-radius: 8px; color: #548bea; font-size: 17px; }
.visual { position: absolute; width: 520px; height: 410px; right: 2%; bottom: 4%; }.visual-grid { position: absolute; inset: 0; opacity: .45; background-image: linear-gradient(#b9d3f6 1px, transparent 1px), linear-gradient(90deg, #b9d3f6 1px, transparent 1px); background-size: 42px 42px; mask-image: radial-gradient(ellipse, #000, transparent 72%); }.visual-glow { position: absolute; width: 380px; height: 260px; left: 70px; top: 85px; background: #a4cafa; filter: blur(75px); opacity: .55; }.orbit { position: absolute; border: 1px solid rgba(110,161,230,.2); border-radius: 50%; transform: rotate(-18deg); }.orbit-one { width: 440px; height: 285px; top: 60px; left: 32px; }.orbit-two { width: 375px; height: 375px; top: 12px; left: 65px; }
.scan-card { position: absolute; width: 315px; height: 255px; left: 105px; top: 73px; border: 5px solid rgba(255,255,255,.75); border-radius: 13px; overflow: hidden; background: #142942; box-shadow: 0 24px 55px rgba(62,110,178,.25); transform: rotate(-3deg); }.scan-top { height: 28px; padding: 0 12px; display: flex; align-items: center; justify-content: space-between; background: #203a59; color: #8da8c7; font-size: 7px; letter-spacing: 1px; }.scan-top i { display: inline-block; width: 5px; height: 5px; margin-right: 5px; border-radius: 50%; background: #68b4ff; }.scan-body { display: flex; height: calc(100% - 28px); }.scan-sidebar { width: 40px; padding: 17px 12px; background: #1b3451; }.scan-sidebar b { display: block; height: 15px; margin-bottom: 12px; border-radius: 3px; background: #395777; }.scan-sidebar b:first-child { background: #5b9bed; }.scan-screen { flex: 1; position: relative; padding: 12px; background: radial-gradient(ellipse at center, #254563, #101e30 75%); }.scan-label,.scan-bottom { display: flex; justify-content: space-between; color: #6c8cac; font-size: 6px; letter-spacing: 1px; }.scan-image { display: block; width: 100%; height: 175px; }.scan-bottom { color: #72a1ce; }
.float-label { position: absolute; display: flex; align-items: center; gap: 10px; padding: 12px 15px; background: rgba(255,255,255,.95); border: 1px solid #fff; border-radius: 10px; box-shadow: 0 10px 30px rgba(70,120,184,.14); font-size: 11px; font-weight: 600; color: #3a5474; }.float-label small { display: block; margin-top: 4px; color: #a3b0c0; font-size: 9px; font-weight: 400; }.float-one { top: 49px; right: 5px; }.float-two { bottom: 42px; left: 28px; }.pulse-icon,.float-check { display: grid; place-items: center; width: 30px; height: 30px; background: #eaf3ff; border-radius: 8px; color: #5793ea; }.float-check { background: #e6f7f2; color: #5dbfa5; }
.intro-bottom { position: absolute; bottom: 32px; left: 12%; right: 8%; display: flex; justify-content: space-between; color: #a2b3c9; font-size: 10px; letter-spacing: 1px; }
.login-panel { position: relative; display: flex; align-items: center; justify-content: center; padding: 70px 40px 100px; }.form-wrap { width: min(100%, 380px); }.welcome-tag { display: flex; align-items: center; gap: 10px; color: #73a0e8; font-size: 10px; font-weight: 700; letter-spacing: 2px; }.welcome-tag span { width: 24px; height: 1px; background: #b8d1f7; }.form-heading h2 { margin: 15px 0 10px; font-size: 30px; letter-spacing: 1px; }.form-heading p { margin: 0 0 40px; color: #9aa7b8; font-size: 13px; }
form > label { display: block; margin-bottom: 10px; color: #43536a; font-size: 13px; font-weight: 600; }.password-label { margin-top: 24px; }.input-wrap { display: flex; align-items: center; height: 52px; padding: 0 15px; border: 1px solid #e3e9f1; border-radius: 6px; transition: border-color .2s, box-shadow .2s; }.input-wrap:focus-within { border-color: #78a6ed; box-shadow: 0 0 0 3px #edf4ff; }.input-wrap > svg,.show-password svg { width: 19px; height: 19px; stroke: #9aaabd; stroke-width: 1.5; }.input-wrap input { min-width: 0; flex: 1; height: 100%; padding: 0 12px; border: 0; outline: 0; font: inherit; font-size: 13px; color: #263e5e; background: transparent; }.input-wrap input::placeholder { color: #bdc8d5; }.show-password { display: flex; padding: 4px; border: 0; background: transparent; cursor: pointer; }.form-options { display: flex; justify-content: space-between; align-items: center; gap: 10px; margin: 19px 0 28px; font-size: 12px; }.remember { display: flex; align-items: center; gap: 5px; color: #75859a; cursor: pointer; }.remember input { accent-color: #3979e6; }.help-text { color: #a0adbd; }.submit-button { width: 100%; height: 52px; position: relative; border: 0; border-radius: 6px; color: #fff; background: #3979e6; box-shadow: 0 7px 15px rgba(57,121,230,.2); font-size: 14px; font-weight: 600; cursor: pointer; transition: background .2s; }.submit-button:hover { background: #2869d8; }.submit-button span { position: absolute; right: 19px; font-size: 19px; font-weight: 400; top: 14px; }.form-message { color: #b16d39; font-size: 12px; }.secure-note { display: flex; justify-content: center; align-items: center; gap: 7px; margin-top: 33px; color: #aab7c6; font-size: 11px; }.secure-note svg { width: 15px; height: 15px; stroke: #9eb5d0; stroke-width: 1.5; }.panel-footer { position: absolute; bottom: 31px; color: #b6c0cd; font-size: 11px; }.panel-footer span { padding: 0 5px; }
@media (max-width: 1000px) { .login-layout { grid-template-columns: 50% 50%; }.intro-content { margin-left: 9%; }.feature-list { gap: 12px; }.feature-list small { display: none; }.visual { right: -50px; transform: scale(.82); transform-origin: bottom right; } }
@media (max-width: 700px) { .topbar { height: 66px; padding: 0 24px; }.topbar-right { font-size: 10px; }.login-layout { min-height: calc(100vh - 66px); display: block; }.intro { min-height: 230px; }.intro-content { margin: 0; padding: 30px 25px; }.intro h1 { margin: 13px 0 8px; font-size: 27px; line-height: 1.35; }.intro-copy { font-size: 12px; }.feature-list,.visual,.intro-bottom { display: none; }.login-panel { min-height: 500px; padding: 48px 25px 90px; }.form-heading p { margin-bottom: 30px; }.panel-footer { bottom: 25px; } }
</style>
