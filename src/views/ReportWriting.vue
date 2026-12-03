<template>
  <div class="report-page">
    <header class="app-header">
      <div class="header-brand">
        <span class="brand-mark"><i></i><i></i><i></i><i></i></span>
        <span class="brand-name">PACS <small>云影像</small></span>
        <span class="brand-divider"></span>
        <span class="workspace-name">影像工作站</span>
        <nav class="workspace-nav"><router-link to="/registration">患者登记</router-link><router-link to="/report-writing">报告书写</router-link></nav>
      </div>
      <div class="header-actions"><div class="user-chip"><span class="user-avatar">{{ userInitial }}</span><span>{{ currentUser }}<small>影像医师</small></span></div><button class="logout-button" type="button" @click="$router.push('/')">退出登录</button></div>
    </header>

    <main class="report-workspace">
      <div class="page-heading">
        <div><div class="breadcrumb"><span>工作台</span><b>/</b><strong>报告书写</strong></div><h1>报告书写 <span>Imaging Report</span></h1><p>查看检查影像信息，完成诊断报告书写与提交。</p></div>
        <div class="heading-meta"><span class="live-dot"></span> PACS 影像已同步 <i></i> {{ todayLabel }}</div>
      </div>

      <div v-if="toast" class="report-toast" role="status"><span>✓</span>{{ toast }}<button type="button" aria-label="关闭提示" @click="toast = ''">×</button></div>

      <div class="report-layout">
        <aside class="worklist-panel">
          <div class="worklist-heading"><div><span class="worklist-icon">▤</span><div><h2>检查工作列表</h2><p>选择检查开始书写报告</p></div></div><span class="worklist-total">{{ filteredStudies.length }}</span></div>
          <div class="worklist-filters"><label class="search-field"><svg viewBox="0 0 24 24" fill="none"><circle cx="10.8" cy="10.8" r="6.3"/><path d="m15.5 15.5 5 5"/></svg><input v-model.trim="searchText" placeholder="搜索患者姓名 / 检查号" /></label><select v-model="statusFilter" aria-label="按报告状态筛选"><option value="全部状态">全部状态</option><option>待书写</option><option>草稿</option><option>已完成</option></select></div>
          <div class="worklist-list"><button v-for="study in filteredStudies" :key="study.id" type="button" :class="['study-item', { active: selectedStudyId === study.id }]" @click="selectStudy(study)"><span class="study-avatar" :class="study.modality.toLowerCase()">{{ study.modality }}</span><span class="study-info"><strong>{{ study.patientName }} <small>{{ study.gender }} · {{ study.age }}岁</small></strong><span>{{ study.bodyPart }} · {{ study.examType }}</span><small class="study-id">{{ study.id }}</small></span><span class="study-state" :class="study.statusClass">{{ study.status }}</span></button><div v-if="!filteredStudies.length" class="worklist-empty"><span>⌕</span><strong>没有匹配的检查</strong><small>试试更换筛选条件</small></div></div>
          <div class="worklist-footer"><span><i class="legend-dot pending"></i>待书写</span><span><i class="legend-dot draft"></i>草稿</span><span><i class="legend-dot done"></i>已完成</span></div>
        </aside>

        <section v-if="selectedStudy" class="report-editor">
          <div class="editor-topbar"><div class="selected-exam"><span class="exam-type-icon">{{ selectedStudy.modality }}</span><div><div class="exam-number">检查号 <strong>{{ selectedStudy.id }}</strong></div><span>{{ selectedStudy.modality }} · {{ selectedStudy.bodyPart }} · {{ selectedStudy.examDate }}</span></div></div><div class="editor-tools"><span class="sync-indicator"><i></i> 影像已加载</span><button type="button" class="tool-button" @click="toast = '影像预览已准备就绪。'">⤢ <span>影像预览</span></button></div></div>

          <div class="patient-strip"><div class="patient-avatar">{{ selectedStudy.patientName.slice(0, 1) }}</div><div class="patient-main"><strong>{{ selectedStudy.patientName }}</strong><span>{{ selectedStudy.gender }} · {{ selectedStudy.age }} 岁 · {{ selectedStudy.patientId }}</span></div><div class="patient-meta"><span>申请科室</span><strong>{{ selectedStudy.department }}</strong></div><div class="patient-meta"><span>申请医生</span><strong>{{ selectedStudy.doctor }}</strong></div><div class="patient-meta"><span>检查时间</span><strong>{{ selectedStudy.examDate }}</strong></div><div class="report-status" :class="selectedStudy.statusClass"><i></i>{{ selectedStudy.status }}</div></div>

          <div class="editor-body">
            <div class="image-panel">
              <div class="image-panel-top"><span><i></i> SERIES 01 <b>·</b> {{ selectedStudy.modality }}</span><span>1 / 24</span></div>
              <div class="image-canvas"><div class="crosshair horizontal"></div><div class="crosshair vertical"></div><div class="scan-frame"><div class="scan-ring ring-one"></div><div class="scan-ring ring-two"></div><div class="scan-core"><div class="scan-organ"></div><div class="scan-spine"></div><span class="scan-highlight"></span></div></div><span class="image-orientation top">A</span><span class="image-orientation bottom">P</span><span class="image-orientation left">R</span><span class="image-orientation right">L</span><span class="image-scale">50 mm</span><span class="image-notice">演示影像 · 非诊断图像</span></div>
              <div class="image-controls"><button type="button" aria-label="上一张" @click="imageIndex = Math.max(1, imageIndex - 1)">‹</button><span>图像 <strong>{{ imageIndex }}</strong> / 24</span><input v-model.number="imageIndex" type="range" min="1" max="24" aria-label="影像序号" /><button type="button" aria-label="下一张" @click="imageIndex = Math.min(24, imageIndex + 1)">›</button></div>
              <div class="study-facts"><div><span>检查设备</span><strong>{{ selectedStudy.modality }}</strong></div><div><span>检查部位</span><strong>{{ selectedStudy.bodyPart }}</strong></div><div><span>临床信息</span><strong>{{ selectedStudy.clinicalInfo }}</strong></div></div>
            </div>

            <div class="report-form-panel">
              <div class="report-form-heading"><div><span class="form-eyebrow">DIAGNOSTIC REPORT</span><h2>诊断报告</h2></div><div class="template-control"><label for="report-template">报告模板</label><select id="report-template" v-model="templateType" @change="applyTemplate"><option value="">选择模板</option><option value="CT">CT 常规模板</option><option value="MR">MR 常规模板</option></select></div></div>
              <div class="report-fields">
                <div class="report-field"><label for="report-findings">检查所见 <span>Findings</span></label><textarea id="report-findings" v-model="reportDraft.findings" rows="6" placeholder="请描述影像所见，包括病灶部位、大小、形态、密度 / 信号及周围组织情况…"></textarea><small>{{ reportDraft.findings.length }} 字</small></div>
                <div class="report-field"><label for="report-impression">诊断意见 <b>*</b> <span>Impression</span></label><textarea id="report-impression" v-model.trim="reportDraft.impression" rows="4" placeholder="请填写影像诊断结论…"></textarea><small>{{ reportDraft.impression.length }} 字</small></div>
                <div class="report-field"><label for="report-recommendation">建议 <span>Recommendation</span></label><textarea id="report-recommendation" v-model="reportDraft.recommendation" rows="3" placeholder="选填：随访或进一步检查建议"></textarea><small>{{ reportDraft.recommendation.length }} 字</small></div>
              </div>
              <div class="report-author"><span class="author-avatar">{{ userInitial }}</span><span>报告医师 <strong>{{ currentUser }}</strong></span><span class="author-time">{{ nowLabel }}</span></div>
              <div class="report-actions"><span class="draft-note"><i></i> {{ selectedStudy.status === '已完成' ? '报告已提交' : '草稿仅保存在当前演示会话' }}</span><div><button class="save-button" type="button" :disabled="selectedStudy.status === '已完成'" @click="saveDraft">保存草稿</button><button class="submit-report-button" type="button" :disabled="selectedStudy.status === '已完成'" @click="submitReport">提交报告 <span>→</span></button></div></div>
            </div>
          </div>
        </section>
        <section v-else class="no-study-panel"><span>▤</span><strong>请选择一项检查</strong><p>从左侧检查列表中选择患者检查，开始书写报告。</p></section>
      </div>
      <footer class="workspace-footer">PACS 云影像工作平台 <span>·</span> 报告书写 <span>·</span> 模拟演示环境</footer>
    </main>
  </div>
</template>

<script>
const blankReport = () => ({ findings: '', impression: '', recommendation: '' })

export default {
  name: 'ReportWritingView',
  data() {
    return {
      searchText: '',
      statusFilter: '全部状态',
      selectedStudyId: 'IMG-250618-0042',
      imageIndex: 1,
      templateType: '',
      reportDraft: blankReport(),
      toast: '',
      studies: [
        { id: 'IMG-250618-0042', patientId: 'P-008315', patientName: '林晓宁', gender: '女', age: 37, phone: '138****2056', modality: 'MR', bodyPart: '头颅', examType: '平扫', examDate: '2025-06-18 09:42', department: '神经内科', doctor: '周医生', clinicalInfo: '反复头晕一周，建议头颅 MRI 检查。', status: '待书写', statusClass: 'pending', report: blankReport() },
        { id: 'IMG-250618-0041', patientId: 'P-004172', patientName: '陈建国', gender: '男', age: 59, phone: '139****7812', modality: 'CT', bodyPart: '胸部', examType: '平扫', examDate: '2025-06-18 09:25', department: '呼吸内科', doctor: '王医生', clinicalInfo: '咳嗽两周，低热，排查肺部感染。', status: '草稿', statusClass: 'draft', report: { findings: '双肺纹理清晰，右肺下叶见少许条索状密度增高影。', impression: '右肺下叶少许纤维灶。', recommendation: '结合临床，建议随访复查。' } },
        { id: 'IMG-250618-0039', patientId: 'P-010086', patientName: '许安然', gender: '女', age: 24, phone: '186****4190', modality: 'CT', bodyPart: '胸部', examType: '增强', examDate: '2025-06-18 08:56', department: '急诊科', doctor: '李医生', clinicalInfo: '急诊胸痛，排查肺部及纵隔情况。', status: '待书写', statusClass: 'pending', report: blankReport() },
        { id: 'IMG-250617-0036', patientId: 'P-005248', patientName: '赵明远', gender: '男', age: 46, phone: '137****6034', modality: 'DR', bodyPart: '腰椎', examType: '正侧位', examDate: '2025-06-17 16:32', department: '骨科', doctor: '刘医生', clinicalInfo: '腰痛伴下肢麻木。', status: '已完成', statusClass: 'done', report: { findings: '腰椎生理曲度变直，椎体序列尚整齐，椎间隙未见明显狭窄。', impression: '腰椎退行性改变。', recommendation: '结合临床症状，必要时进一步检查。' } },
        { id: 'IMG-250617-0033', patientId: 'P-007921', patientName: '沈美华', gender: '女', age: 67, phone: '158****9921', modality: 'CT', bodyPart: '头颅', examType: '平扫', examDate: '2025-06-17 14:08', department: '神经内科', doctor: '陈医生', clinicalInfo: '头痛伴恶心，既往高血压。', status: '待书写', statusClass: 'pending', report: blankReport() },
        { id: 'IMG-250616-0028', patientId: 'P-003410', patientName: '高子涵', gender: '男', age: 10, phone: '135****1480', modality: 'MR', bodyPart: '膝关节', examType: '平扫', examDate: '2025-06-16 11:14', department: '骨科', doctor: '吴医生', clinicalInfo: '运动后膝关节肿痛。', status: '待书写', statusClass: 'pending', report: blankReport() }
      ]
    }
  },
  computed: {
    filteredStudies() {
      const query = this.searchText.toLowerCase()
      return this.studies.filter(study => {
        const matchesQuery = !query || study.patientName.toLowerCase().includes(query) || study.id.toLowerCase().includes(query)
        return matchesQuery && (this.statusFilter === '全部状态' || study.status === this.statusFilter)
      })
    },
    selectedStudy() {
      return this.studies.find(study => study.id === this.selectedStudyId) || null
    },
    currentUser() {
      return localStorage.getItem('pacs-remembered-username') || '演示用户'
    },
    userInitial() {
      return this.currentUser.slice(0, 1).toUpperCase()
    },
    todayLabel() {
      return new Intl.DateTimeFormat('zh-CN', { year: 'numeric', month: 'long', day: 'numeric', weekday: 'long' }).format(new Date())
    },
    nowLabel() {
      return new Intl.DateTimeFormat('zh-CN', { hour: '2-digit', minute: '2-digit' }).format(new Date())
    }
  },
  created() {
    this.loadStudyReport(this.selectedStudy)
  },
  methods: {
    selectStudy(study) {
      this.selectedStudyId = study.id
      this.loadStudyReport(study)
      this.imageIndex = 1
      this.templateType = ''
      this.toast = ''
    },
    loadStudyReport(study) {
      this.reportDraft = study ? { ...study.report } : blankReport()
    },
    applyTemplate() {
      if (!this.templateType || !this.selectedStudy || this.selectedStudy.status === '已完成') return
      const bodyPart = this.selectedStudy.bodyPart
      if (this.templateType === 'CT') {
        this.reportDraft = {
          findings: `${bodyPart}层面扫描示：\n\n`,
          impression: '',
          recommendation: ''
        }
      } else {
        this.reportDraft = {
          findings: `${bodyPart} MRI 平扫示：\n\n`,
          impression: '',
          recommendation: '建议结合临床，必要时随诊复查。'
        }
      }
    },
    saveDraft() {
      if (!this.selectedStudy || this.selectedStudy.status === '已完成') return
      this.selectedStudy.report = { ...this.reportDraft }
      this.selectedStudy.status = '草稿'
      this.selectedStudy.statusClass = 'draft'
      this.toast = `已保存 ${this.selectedStudy.patientName} 的报告草稿。`
    },
    submitReport() {
      if (!this.reportDraft.impression.trim()) {
        this.toast = '请先填写诊断意见，再提交报告。'
        return
      }
      this.selectedStudy.report = { ...this.reportDraft }
      this.selectedStudy.status = '已完成'
      this.selectedStudy.statusClass = 'done'
      this.toast = `${this.selectedStudy.patientName} 的影像报告已提交。`
    }
  }
}
</script>

<style scoped>
.report-page { min-height: 100vh; background: #f4f7fb; color: #253550; }.app-header { height: 68px; display: flex; align-items: center; justify-content: space-between; padding: 0 max(calc((100vw - 1440px) / 2), 4%); background: #fff; border-bottom: 1px solid #e9eef5; }.header-brand,.header-actions,.user-chip { display: flex; align-items: center; }.header-brand { gap: 12px; }.brand-mark { width: 28px; height: 28px; display: grid; grid-template-columns: repeat(2,1fr); gap: 3px; transform: rotate(-8deg); }.brand-mark i { border-radius: 3px; background: #3979e6; }.brand-mark i:nth-child(2) { background: #83b3ff; }.brand-mark i:nth-child(3) { background: #6e9ff5; }.brand-name { color: #19385e; font-size: 17px; font-weight: 800; letter-spacing: -.5px; }.brand-name small { margin-left: 3px; font-size: 13px; }.brand-divider { width: 1px; height: 20px; margin: 0 2px 0 7px; background: #e6ebf2; }.workspace-name { color: #7a8aa0; font-size: 12px; }.workspace-nav { display: flex; align-items: center; gap: 5px; margin-left: 16px; }.workspace-nav a { padding: 8px 10px; border-radius: 5px; color: #7d8da2; text-decoration: none; font-size: 11px; }.workspace-nav a:hover,.workspace-nav a.router-link-exact-active { color: #3979e6; background: #f0f5ff; }.header-actions { gap: 18px; }.user-chip { gap: 9px; color: #43536b; font-size: 12px; font-weight: 600; }.user-chip small { display: block; margin-top: 3px; color: #9ba8b8; font-size: 10px; font-weight: 400; }.user-avatar { display: grid; place-items: center; width: 32px; height: 32px; border-radius: 50%; color: #4a82d8; background: #e9f2ff; font-size: 13px; }.logout-button { padding: 8px 13px; border: 1px solid #e4eaf2; border-radius: 5px; color: #75849a; background: #fff; font: inherit; font-size: 11px; cursor: pointer; }.logout-button:hover { color: #3979e6; border-color: #b8d1f6; }
.report-workspace { max-width: 1480px; margin: 0 auto; padding: 25px 24px 18px; }.page-heading { display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 17px; }.breadcrumb { display: flex; gap: 9px; align-items: center; color: #a0acbb; font-size: 11px; }.breadcrumb b { color: #c7d0db; font-weight: 400; }.breadcrumb strong { color: #6585b1; font-weight: 500; }.page-heading h1 { margin: 11px 0 6px; color: #203552; font-size: 23px; }.page-heading h1 span { margin-left: 8px; color: #a0aec0; font-size: 10px; font-weight: 400; letter-spacing: .7px; }.page-heading p { margin: 0; color: #91a0b3; font-size: 11px; }.heading-meta { display: flex; align-items: center; gap: 8px; padding-bottom: 3px; color: #8291a6; font-size: 10px; }.live-dot { width: 7px; height: 7px; border-radius: 50%; background: #5dc3a8; }.heading-meta i { width: 1px; height: 14px; margin: 0 4px; background: #dce3ec; }.report-toast { position: relative; display: flex; align-items: center; gap: 9px; margin-bottom: 12px; padding: 10px 14px; border: 1px solid #cdeade; border-radius: 6px; color: #538775; background: #f1faf6; font-size: 11px; }.report-toast > span { display: grid; place-items: center; width: 19px; height: 19px; border-radius: 50%; color: #fff; background: #62b89b; }.report-toast button { margin-left: auto; border: 0; color: #8faf9f; background: none; font-size: 19px; cursor: pointer; }
.report-layout { display: grid; grid-template-columns: 310px minmax(0,1fr); gap: 14px; min-height: 670px; }.worklist-panel,.report-editor,.no-study-panel { overflow: hidden; border: 1px solid #e7edf4; border-radius: 8px; background: #fff; box-shadow: 0 3px 12px rgba(32,58,91,.025); }.worklist-panel { display: flex; flex-direction: column; max-height: 790px; }.worklist-heading { display: flex; align-items: center; justify-content: space-between; padding: 16px 16px 13px; border-bottom: 1px solid #eff2f6; }.worklist-heading > div { display: flex; align-items: center; gap: 9px; }.worklist-icon { display: grid; place-items: center; width: 29px; height: 29px; border-radius: 7px; color: #5689d9; background: #edf4ff; font-size: 15px; }.worklist-heading h2 { margin: 0; color: #354b67; font-size: 12px; }.worklist-heading p { margin: 4px 0 0; color: #a1adbb; font-size: 9px; }.worklist-total { display: grid; place-items: center; width: 22px; height: 22px; border-radius: 50%; color: #6087bd; background: #f1f6ff; font-size: 9px; }.worklist-filters { display: grid; gap: 8px; padding: 12px; border-bottom: 1px solid #eff2f6; background: #fbfcfe; }.search-field { display: flex; align-items: center; height: 34px; padding: 0 9px; border: 1px solid #e5ebf2; border-radius: 5px; background: #fff; }.search-field svg { width: 15px; height: 15px; flex: 0 0 auto; stroke: #9eacbd; stroke-width: 1.7; }.search-field input { flex: 1; min-width: 0; height: 100%; padding-left: 7px; border: 0; outline: 0; color: #52657d; font: inherit; font-size: 10px; }.search-field input::placeholder { color: #b4bfcb; }.worklist-filters select { height: 32px; padding: 0 8px; border: 1px solid #e5ebf2; border-radius: 5px; outline: 0; color: #708097; background: #fff; font: inherit; font-size: 10px; }.worklist-list { flex: 1; overflow-y: auto; }.study-item { position: relative; display: flex; width: 100%; align-items: center; gap: 9px; padding: 13px 12px; border: 0; border-bottom: 1px solid #f0f3f7; color: inherit; background: #fff; text-align: left; cursor: pointer; }.study-item:hover { background: #f8faff; }.study-item.active { background: #f1f6ff; box-shadow: inset 3px 0 #4c86e3; }.study-avatar { flex: 0 0 35px; display: grid; place-items: center; width: 35px; height: 35px; border-radius: 7px; color: #5085d7; background: #ebf3ff; font-size: 9px; font-weight: 700; }.study-avatar.ct { color: #4ba495; background: #eaf7f4; }.study-avatar.dr { color: #a182cb; background: #f4effa; }.study-info { min-width: 0; flex: 1; }.study-info strong { display: block; overflow: hidden; color: #52667f; font-size: 10px; font-weight: 600; text-overflow: ellipsis; white-space: nowrap; }.study-info strong small { margin-left: 3px; color: #a2afbd; font-size: 8px; font-weight: 400; }.study-info > span { display: block; margin-top: 4px; color: #8292a7; font-size: 9px; }.study-id { display: block; margin-top: 4px; color: #aeb9c7; font-family: monospace; font-size: 8px; }.study-state { flex: 0 0 auto; align-self: flex-start; padding: 4px 6px; border-radius: 9px; color: #c08a4e; background: #fff7e9; font-size: 8px; }.study-state.draft { color: #668dca; background: #eff5ff; }.study-state.done { color: #54a089; background: #edf8f4; }.worklist-empty { display: flex; flex-direction: column; align-items: center; justify-content: center; height: 190px; color: #a2afbd; }.worklist-empty span { font-size: 20px; }.worklist-empty strong { margin-top: 8px; color: #8696aa; font-size: 10px; font-weight: 500; }.worklist-empty small { margin-top: 5px; font-size: 9px; }.worklist-footer { display: flex; justify-content: space-around; padding: 11px 8px; border-top: 1px solid #edf1f6; color: #98a6b7; background: #fbfcfe; font-size: 8px; }.worklist-footer span { display: flex; align-items: center; gap: 5px; }.legend-dot { width: 6px; height: 6px; border-radius: 50%; }.legend-dot.pending { background: #dfae61; }.legend-dot.draft { background: #79a2dc; }.legend-dot.done { background: #65b59b; }
.report-editor { min-width: 0; display: flex; flex-direction: column; }.editor-topbar { display: flex; align-items: center; justify-content: space-between; min-height: 62px; padding: 10px 16px; border-bottom: 1px solid #edf1f6; }.selected-exam { display: flex; align-items: center; gap: 9px; }.exam-type-icon { display: grid; place-items: center; width: 34px; height: 34px; border-radius: 7px; color: #5289dd; background: #edf4ff; font-size: 9px; font-weight: 700; }.selected-exam > div > span { display: block; margin-top: 4px; color: #94a1b2; font-size: 9px; }.exam-number { color: #9aa8b8; font-size: 9px; }.exam-number strong { margin-left: 4px; color: #5d7fae; font-family: monospace; font-weight: 500; }.editor-tools { display: flex; align-items: center; gap: 13px; }.sync-indicator { display: flex; align-items: center; gap: 5px; color: #75a792; font-size: 9px; }.sync-indicator i { width: 6px; height: 6px; border-radius: 50%; background: #64bd9e; }.tool-button { padding: 6px 9px; border: 1px solid #e5eaf1; border-radius: 4px; color: #71829a; background: #fff; font: inherit; font-size: 9px; cursor: pointer; }.tool-button:hover { color: #4a7dcb; border-color: #c9dbf5; }.patient-strip { display: flex; align-items: center; gap: 10px; min-height: 64px; padding: 10px 16px; border-bottom: 1px solid #edf1f6; background: #fcfdff; }.patient-avatar,.author-avatar { display: grid; place-items: center; flex: 0 0 34px; width: 34px; height: 34px; border-radius: 50%; color: #5b8bd0; background: #edf4ff; font-size: 12px; }.patient-main { min-width: 130px; flex: 1; }.patient-main strong { display: block; color: #435873; font-size: 11px; }.patient-main span { display: block; margin-top: 4px; color: #9ba8b7; font-size: 8px; }.patient-meta { display: grid; gap: 4px; min-width: 68px; padding-left: 11px; border-left: 1px solid #e9eef4; }.patient-meta span { color: #a1adbb; font-size: 8px; }.patient-meta strong { color: #687a91; font-size: 9px; font-weight: 500; }.report-status { display: flex; align-items: center; gap: 5px; padding: 5px 7px; border-radius: 10px; color: #bf8a4d; background: #fff7e9; font-size: 8px; }.report-status i { width: 5px; height: 5px; border-radius: 50%; background: #dfae61; }.report-status.draft { color: #668dca; background: #eff5ff; }.report-status.draft i { background: #79a2dc; }.report-status.done { color: #54a089; background: #edf8f4; }.report-status.done i { background: #65b59b; }
.editor-body { display: grid; grid-template-columns: minmax(230px,.76fr) minmax(0,1.24fr); flex: 1; min-height: 0; }.image-panel { display: flex; flex-direction: column; min-width: 0; padding: 13px; border-right: 1px solid #edf1f6; background: #fbfcfe; }.image-panel-top { display: flex; justify-content: space-between; margin-bottom: 9px; color: #8192a8; font-size: 8px; letter-spacing: .3px; }.image-panel-top i { display: inline-block; width: 5px; height: 5px; margin-right: 4px; border-radius: 50%; background: #66bfa1; }.image-panel-top b { color: #c4ced9; }.image-canvas { position: relative; display: grid; place-items: center; min-height: 260px; flex: 1; overflow: hidden; border: 1px solid #253d57; border-radius: 4px; background: radial-gradient(ellipse at center, #233d56 0%, #13253a 57%, #0e1b2b 100%); }.crosshair { position: absolute; z-index: 1; opacity: .17; }.crosshair.horizontal { left: 0; right: 0; top: 50%; height: 1px; background: #96b9d8; }.crosshair.vertical { top: 0; bottom: 0; left: 50%; width: 1px; background: #96b9d8; }.scan-frame { position: relative; display: grid; place-items: center; width: min(75%,230px); aspect-ratio: 1; border: 1px solid rgba(134,178,214,.23); border-radius: 50%; box-shadow: 0 0 35px rgba(92,146,187,.15), inset 0 0 35px rgba(92,146,187,.12); }.scan-ring { position: absolute; border: 1px solid rgba(137,179,210,.23); border-radius: 50%; }.ring-one { inset: 12%; }.ring-two { inset: 23%; border-color: rgba(160,194,218,.18); }.scan-core { position: relative; display: flex; align-items: center; justify-content: center; gap: 7px; width: 42%; height: 58%; border: 1px solid rgba(168,201,220,.48); border-radius: 46% 46% 40% 40%; background: radial-gradient(ellipse, rgba(176,199,210,.38), rgba(65,100,126,.18) 61%, transparent 72%); filter: drop-shadow(0 0 13px rgba(149,190,215,.2)); }.scan-organ { width: 28%; height: 54%; border-radius: 50%; background: linear-gradient(90deg, rgba(177,202,217,.45), rgba(89,126,153,.18), rgba(177,202,217,.45)); }.scan-spine { width: 13%; height: 68%; border: 1px solid rgba(185,211,225,.42); border-radius: 10px; background: repeating-linear-gradient(to bottom, rgba(193,214,225,.37) 0 5px, transparent 5px 8px); }.scan-highlight { position: absolute; top: 28%; right: 22%; width: 7px; height: 7px; border: 1px solid #8bc6dc; border-radius: 50%; box-shadow: 0 0 10px #7ebbd4; }.image-orientation { position: absolute; z-index: 2; color: #83a1b8; font-size: 8px; }.image-orientation.top { top: 8px; left: 50%; }.image-orientation.bottom { bottom: 8px; left: 50%; }.image-orientation.left { left: 9px; top: 50%; }.image-orientation.right { right: 9px; top: 50%; }.image-scale { position: absolute; right: 10px; bottom: 24px; color: #7894aa; font-size: 7px; }.image-notice { position: absolute; left: 9px; bottom: 9px; color: rgba(165,189,208,.7); font-size: 7px; }.image-controls { display: flex; align-items: center; gap: 8px; padding: 9px 0; color: #8b9aae; font-size: 8px; }.image-controls button { display: grid; place-items: center; width: 20px; height: 20px; border: 1px solid #e3e9f0; border-radius: 4px; color: #7a8da4; background: #fff; cursor: pointer; }.image-controls strong { color: #537daf; }.image-controls input { min-width: 20px; flex: 1; height: 3px; accent-color: #5a91df; }.study-facts { display: grid; gap: 8px; padding: 10px; border: 1px solid #edf1f6; border-radius: 5px; background: #fff; }.study-facts div { display: flex; justify-content: space-between; gap: 8px; }.study-facts span { flex: 0 0 48px; color: #a0adbc; font-size: 8px; }.study-facts strong { overflow: hidden; color: #687b93; font-size: 8px; font-weight: 500; text-align: right; text-overflow: ellipsis; }.report-form-panel { display: flex; flex-direction: column; min-width: 0; padding: 15px 17px 13px; }.report-form-heading { display: flex; align-items: center; justify-content: space-between; margin-bottom: 12px; }.form-eyebrow { color: #9bb0cb; font-size: 7px; font-weight: 700; letter-spacing: 1.5px; }.report-form-heading h2 { margin: 4px 0 0; color: #354b66; font-size: 14px; }.template-control { display: flex; align-items: center; gap: 7px; }.template-control label { color: #98a6b6; font-size: 8px; }.template-control select { height: 28px; padding: 0 7px; border: 1px solid #e4eaf1; border-radius: 4px; outline: 0; color: #73849a; background: #fff; font: inherit; font-size: 8px; }.report-fields { display: grid; gap: 10px; }.report-field { position: relative; }.report-field label { display: flex; align-items: baseline; gap: 6px; margin-bottom: 5px; color: #586c85; font-size: 9px; font-weight: 600; }.report-field label span { color: #aab5c2; font-size: 7px; font-weight: 400; letter-spacing: .4px; }.report-field label b { color: #e18c7a; font-weight: 500; }.report-field textarea { display: block; width: 100%; min-height: 52px; padding: 8px 9px 17px; resize: vertical; border: 1px solid #e4eaf1; border-radius: 4px; outline: 0; color: #556a83; background: #fff; font: inherit; font-size: 9px; line-height: 1.7; transition: border-color .18s, box-shadow .18s; }.report-field textarea::placeholder { color: #b8c2ce; }.report-field textarea:focus { border-color: #8bb1ec; box-shadow: 0 0 0 2px #f0f5ff; }.report-field small { position: absolute; right: 8px; bottom: 6px; color: #b2bdc9; font-size: 7px; }.report-author { display: flex; align-items: center; gap: 7px; margin-top: auto; padding: 10px 0 9px; color: #a0adbc; font-size: 8px; }.author-avatar { flex-basis: 22px; width: 22px; height: 22px; font-size: 8px; }.report-author strong { margin-left: 4px; color: #73859b; font-weight: 500; }.author-time { margin-left: auto; }.report-actions { display: flex; align-items: center; justify-content: space-between; gap: 8px; padding-top: 10px; border-top: 1px solid #edf1f6; }.draft-note { display: flex; align-items: center; gap: 5px; color: #a0adbb; font-size: 8px; }.draft-note i { width: 6px; height: 6px; border-radius: 50%; background: #dfae61; }.report-actions > div { display: flex; gap: 7px; }.save-button,.submit-report-button { height: 33px; padding: 0 12px; border: 1px solid #e0e7ef; border-radius: 4px; color: #71839a; background: #fff; font: inherit; font-size: 9px; cursor: pointer; }.save-button:hover { color: #4d7fc4; border-color: #c8daf2; }.submit-report-button { border-color: #3979e6; color: #fff; background: #3979e6; }.submit-report-button:hover { background: #2869d8; }.submit-report-button span { margin-left: 6px; font-size: 13px; }.save-button:disabled,.submit-report-button:disabled { opacity: .5; cursor: not-allowed; }.no-study-panel { display: flex; min-height: 440px; flex-direction: column; align-items: center; justify-content: center; color: #9eacbd; }.no-study-panel > span { display: grid; place-items: center; width: 48px; height: 48px; border-radius: 50%; color: #8ba9ce; background: #f0f5fc; font-size: 20px; }.no-study-panel strong { margin-top: 13px; color: #71839a; font-size: 12px; }.no-study-panel p { color: #a5b1bf; font-size: 10px; }.workspace-footer { padding: 19px 0 2px; color: #adb8c5; text-align: center; font-size: 9px; }.workspace-footer span { padding: 0 5px; color: #d1d8e1; }
@media (max-width: 1100px) { .report-layout { grid-template-columns: 270px minmax(0,1fr); }.editor-body { grid-template-columns: minmax(200px,.65fr) minmax(0,1.35fr); }.patient-meta { min-width: 58px; padding-left: 7px; }.patient-main { min-width: 105px; } }
@media (max-width: 820px) { .report-layout { grid-template-columns: 1fr; }.worklist-panel { max-height: none; }.worklist-list { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); max-height: 260px; }.study-item:nth-child(odd) { border-right: 1px solid #f0f3f7; }.worklist-empty { grid-column: 1/-1; }.report-editor { min-height: 660px; }.patient-strip { flex-wrap: wrap; }.patient-main { flex: 1; }.report-status { margin-left: auto; } }
@media (max-width: 600px) { .app-header { height: 60px; padding: 0 12px; }.brand-divider,.workspace-name { display: none; }.workspace-nav { margin-left: 2px; }.workspace-nav a { padding: 7px 6px; font-size: 9px; }.header-actions { gap: 8px; }.user-chip { gap: 5px; }.user-chip > span:last-child { display: none; }.logout-button { padding: 7px 8px; }.report-workspace { padding: 19px 10px 14px; }.page-heading { display: block; }.heading-meta { margin-top: 12px; }.editor-body { grid-template-columns: 1fr; }.image-panel { min-height: 430px; border-right: 0; border-bottom: 1px solid #edf1f6; }.image-canvas { min-height: 275px; }.report-editor { min-height: 0; }.report-form-panel { padding: 15px 13px; }.patient-strip { gap: 8px; padding: 11px; }.patient-meta { min-width: calc(33.3% - 8px); margin-top: 5px; }.report-status { margin-left: 0; }.worklist-list { grid-template-columns: 1fr; }.study-item:nth-child(odd) { border-right: 0; }.editor-topbar { padding: 9px 11px; }.sync-indicator { display: none; } }
</style>
