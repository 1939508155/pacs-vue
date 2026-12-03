<template>
  <div class="registration-page">
    <header class="app-header">
      <div class="header-brand">
        <span class="brand-mark"><i></i><i></i><i></i><i></i></span>
        <span class="brand-name">PACS <small>云影像</small></span>
        <span class="brand-divider"></span>
        <span class="workspace-name">影像工作站</span>
        <nav class="workspace-nav"><router-link to="/registration">患者登记</router-link><router-link to="/report-writing">报告书写</router-link></nav>
      </div>
      <div class="header-actions">
        <div class="user-chip"><span class="user-avatar">{{ userInitial }}</span><span>{{ currentUser }}<small>登记员</small></span></div>
        <button class="logout-button" type="button" @click="logout">退出登录</button>
      </div>
    </header>

    <main class="workspace">
      <div class="page-heading">
        <div>
          <div class="breadcrumb"><span>工作台</span><b>/</b><strong>患者登记</strong></div>
          <h1>患者登记 <span>Patient Registration</span></h1>
          <p>录入患者基本信息与检查申请，创建新的影像检查登记。</p>
        </div>
        <div class="heading-meta"><span class="live-dot"></span> 影像服务正常 <i></i> {{ todayLabel }}</div>
      </div>

      <div v-if="successMessage" class="success-banner" role="status">
        <span class="success-icon">✓</span>
        <div><strong>登记已创建</strong><p>{{ successMessage }}</p></div>
        <button type="button" aria-label="关闭提示" @click="successMessage = ''">×</button>
      </div>

      <div class="content-grid">
        <form class="registration-form" @submit.prevent="submitRegistration">
          <section class="form-card">
            <div class="card-heading"><span class="step-number">01</span><div><h2>患者基本信息</h2><p>请填写患者身份及联系方式</p></div><span class="required-note"><b>*</b> 为必填项</span></div>
            <div class="fields-grid">
              <div class="field"><label for="patient-name">患者姓名 <b>*</b></label><input id="patient-name" v-model.trim="form.name" placeholder="请输入患者姓名" required maxlength="40" /></div>
              <div class="field"><label for="patient-gender">性别 <b>*</b></label><select id="patient-gender" v-model="form.gender" required><option disabled value="">请选择</option><option>女</option><option>男</option><option>未说明</option></select></div>
              <div class="field"><label for="patient-birth">出生日期 <b>*</b></label><input id="patient-birth" v-model="form.birthDate" type="date" required /></div>
              <div class="field"><label for="patient-phone">联系电话 <b>*</b></label><input id="patient-phone" v-model.trim="form.phone" type="tel" autocomplete="tel" placeholder="请输入联系电话" required maxlength="20" /></div>
              <div class="field"><label for="id-type">证件类型</label><select id="id-type" v-model="form.idType"><option>居民身份证</option><option>护照</option><option>其他证件</option></select></div>
              <div class="field"><label for="id-number">证件号码</label><input id="id-number" v-model.trim="form.idNumber" placeholder="请输入证件号码" maxlength="32" /></div>
              <div class="field"><label for="patient-card">患者卡号</label><input id="patient-card" v-model.trim="form.cardNumber" placeholder="选填，已有患者卡号" maxlength="32" /></div>
              <div class="field"><label for="patient-address">联系地址</label><input id="patient-address" v-model.trim="form.address" placeholder="省 / 市 / 区（选填）" maxlength="100" /></div>
            </div>
          </section>

          <section class="form-card exam-card">
            <div class="card-heading"><span class="step-number step-teal">02</span><div><h2>检查申请信息</h2><p>选择检查项目并补充临床信息</p></div></div>
            <div class="fields-grid">
              <div class="field"><label for="visit-type">就诊类型 <b>*</b></label><select id="visit-type" v-model="form.visitType" required><option disabled value="">请选择就诊类型</option><option>门诊</option><option>住院</option><option>急诊</option><option>体检</option></select></div>
              <div class="field"><label for="department">申请科室 <b>*</b></label><select id="department" v-model="form.department" required><option disabled value="">请选择申请科室</option><option>放射科</option><option>神经内科</option><option>骨科</option><option>心内科</option><option>急诊科</option><option>体检中心</option><option>其他</option></select></div>
              <div class="field"><label for="doctor">申请医生</label><input id="doctor" v-model.trim="form.doctor" placeholder="请输入医生姓名" maxlength="40" /></div>
              <div class="field"><label for="exam-date">检查日期 <b>*</b></label><input id="exam-date" v-model="form.examDate" type="date" required /></div>
              <div class="field"><label for="modality">检查设备 <b>*</b></label><select id="modality" v-model="form.modality" required><option disabled value="">请选择检查设备</option><option>CT</option><option>MR</option><option>DR</option><option>CR</option><option>超声</option><option>乳腺钼靶</option><option>PET-CT</option></select></div>
              <div class="field"><label for="body-part">检查部位 <b>*</b></label><input id="body-part" v-model.trim="form.bodyPart" placeholder="如：头颅、胸部、腰椎" required maxlength="60" /></div>
              <div class="field field-wide"><label for="clinical-info">临床诊断 / 检查目的 <b>*</b></label><textarea id="clinical-info" v-model.trim="form.clinicalInfo" placeholder="请填写临床诊断、主要症状或检查目的" rows="3" required maxlength="500"></textarea><span class="char-count">{{ form.clinicalInfo.length }}/500</span></div>
              <div class="field field-wide"><label>检查优先级</label><div class="priority-options"><label v-for="item in priorities" :key="item.value" :class="['priority-option', { selected: form.priority === item.value, urgent: item.value === '急诊' }]"><input v-model="form.priority" type="radio" :value="item.value" /><span class="radio-mark"></span>{{ item.label }}</label></div></div>
            </div>
          </section>

          <div class="form-actions"><span><svg viewBox="0 0 24 24" fill="none"><path d="M12 3 5 6v5c0 4.5 2.8 7.8 7 10 4.2-2.2 7-5.5 7-10V6l-7-3Z"/><path d="m9 12 2 2 4-4"/></svg> 患者信息仅用于本次模拟登记</span><button class="submit-button" type="submit"><span>＋</span> 保存登记</button></div>
        </form>

        <aside class="sidebar">
          <section class="queue-card">
            <div class="queue-heading"><div><span class="queue-icon">▤</span><h2>登记概览</h2></div><span class="today-tag">今日</span></div>
            <div class="queue-stat"><strong>{{ registrations.length }}</strong><span>本次会话登记</span><span class="stat-trend">模拟数据</span></div>
            <div class="queue-divider"></div>
            <div class="queue-info"><span>工作站状态</span><strong><i></i> 已就绪</strong></div>
            <div class="queue-info"><span>当前登记员</span><strong>{{ currentUser }}</strong></div>
          </section>
          <section class="tips-card"><div class="tips-title"><span>i</span> 登记提示</div><ul><li>请核对患者姓名与联系方式，确保信息准确。</li><li>检查部位与临床信息将用于后续影像检查流程。</li><li>带 <b>*</b> 的字段为必填项，完成后方可保存。</li></ul></section>
          <section class="recent-card"><div class="recent-heading"><h2>最近登记</h2><span>{{ registrations.length }} 条</span></div><div v-if="!registrations.length" class="empty-state"><span>▤</span><strong>暂无登记记录</strong><small>完成患者登记后将在这里显示</small></div><div v-else class="recent-list"><article v-for="item in registrations.slice(0, 4)" :key="item.id" class="recent-item"><span class="recent-avatar">{{ item.name.slice(0, 1) }}</span><div class="recent-main"><strong>{{ item.name }} <small>{{ item.gender }}</small></strong><span>{{ item.modality }} · {{ item.bodyPart }}</span></div><span class="recent-priority" :class="{ urgent: item.priority === '急诊' }">{{ item.priority }}</span></article></div></section>
        </aside>
      </div>

      <section v-if="registrations.length" class="records-card">
        <div class="records-heading"><div><h2>本次登记记录</h2><p>当前会话中创建的患者检查申请</p></div><span class="record-count">{{ registrations.length }} 条记录</span></div>
        <div class="table-scroll"><table><thead><tr><th>登记编号</th><th>患者</th><th>就诊类型</th><th>检查项目</th><th>申请科室</th><th>优先级</th><th>登记时间</th></tr></thead><tbody><tr v-for="item in registrations" :key="item.id"><td class="record-id">{{ item.id }}</td><td><strong>{{ item.name }}</strong><small class="cell-sub">{{ item.gender }} · {{ item.phone }}</small></td><td>{{ item.visitType }}</td><td><span class="modality-pill">{{ item.modality }}</span> {{ item.bodyPart }}</td><td>{{ item.department }}</td><td><span class="priority-pill" :class="{ urgent: item.priority === '急诊' }">{{ item.priority }}</span></td><td>{{ item.createdAt }}</td></tr></tbody></table></div>
      </section>
      <section class="orders-card">
        <div class="orders-heading"><div><h2>申请单列表</h2><p>查看影像检查申请并完成患者登记</p></div><span class="order-count">共 {{ filteredOrders.length }} / {{ orders.length }} 张申请单</span></div>
        <form class="order-filters" @submit.prevent="applyOrderFilters">
          <div class="filter-field"><label for="filter-order-no">申请单号</label><input id="filter-order-no" v-model.trim="orderFilterDraft.orderNo" placeholder="输入申请单号" /></div>
          <div class="filter-field"><label for="filter-name">患者姓名</label><input id="filter-name" v-model.trim="orderFilterDraft.patientName" placeholder="输入患者姓名" /></div>
          <div class="filter-field"><label for="filter-department">申请科室</label><select id="filter-department" v-model="orderFilterDraft.department"><option value="">全部科室</option><option v-for="department in departmentOptions" :key="department">{{ department }}</option></select></div>
          <div class="filter-field"><label for="filter-modality">检查设备</label><select id="filter-modality" v-model="orderFilterDraft.modality"><option value="">全部设备</option><option v-for="modality in modalityOptions" :key="modality">{{ modality }}</option></select></div>
          <div class="filter-field"><label for="filter-status">登记状态</label><select id="filter-status" v-model="orderFilterDraft.status"><option value="">全部状态</option><option>待登记</option><option>已登记</option></select></div>
          <div class="filter-field"><label for="filter-date">申请日期</label><input id="filter-date" v-model="orderFilterDraft.orderDate" type="date" /></div>
          <div class="filter-actions"><button class="query-button" type="submit">查询</button><button class="reset-button" type="button" @click="resetOrderFilters">重置</button></div>
        </form>
        <div class="table-scroll order-table-scroll"><table class="order-table"><thead><tr><th>申请单号</th><th>患者信息</th><th>申请科室</th><th>检查项目</th><th>申请医生</th><th>申请日期</th><th>登记状态</th><th>操作</th></tr></thead><tbody><tr v-for="order in filteredOrders" :key="order.id"><td class="record-id">{{ order.id }}</td><td><strong>{{ order.patientName }}</strong><small class="cell-sub">{{ order.gender }} · {{ order.phone }}</small></td><td>{{ order.department }}</td><td><span class="modality-pill">{{ order.modality }}</span>{{ order.bodyPart }}</td><td>{{ order.doctor }}</td><td>{{ order.orderDate }}</td><td><span class="order-status" :class="{ registered: order.status === '已登记' }"><i></i>{{ order.status }}</span></td><td><button class="view-order-button" type="button" @click="openOrder(order)">查看电子申请单</button></td></tr><tr v-if="!filteredOrders.length"><td class="no-orders" colspan="8"><span>⌕</span> 没有符合条件的申请单，请调整筛选条件。</td></tr></tbody></table></div>
      </section>

      <div v-if="showOrderDialog && selectedOrder" class="modal-backdrop" @click.self="closeOrderDialog">
        <section class="dialog order-dialog" role="dialog" aria-modal="true" aria-labelledby="order-dialog-title">
          <header class="dialog-header"><div><span class="dialog-eyebrow">ELECTRONIC REQUEST</span><h2 id="order-dialog-title">电子申请单</h2></div><button class="dialog-close" type="button" aria-label="关闭" @click="closeOrderDialog">×</button></header>
          <div class="request-number"><span>申请单号</span><strong>{{ selectedOrder.id }}</strong><span class="order-status" :class="{ registered: selectedOrder.status === '已登记' }"><i></i>{{ selectedOrder.status }}</span></div>
          <div class="request-section"><h3>患者信息</h3><div class="request-grid"><div><span>患者姓名</span><strong>{{ selectedOrder.patientName }}</strong></div><div><span>性别</span><strong>{{ selectedOrder.gender }}</strong></div><div><span>出生日期</span><strong>{{ selectedOrder.birthDate }}</strong></div><div><span>联系电话</span><strong>{{ selectedOrder.phone }}</strong></div></div></div>
          <div class="request-section"><h3>检查申请</h3><div class="request-grid"><div><span>就诊类型</span><strong>{{ selectedOrder.visitType }}</strong></div><div><span>申请科室</span><strong>{{ selectedOrder.department }}</strong></div><div><span>申请医生</span><strong>{{ selectedOrder.doctor }}</strong></div><div><span>申请日期</span><strong>{{ selectedOrder.orderDate }}</strong></div><div><span>检查设备</span><strong>{{ selectedOrder.modality }}</strong></div><div><span>检查部位</span><strong>{{ selectedOrder.bodyPart }}</strong></div><div><span>检查优先级</span><strong>{{ selectedOrder.priority }}</strong></div><div><span>临床诊断 / 检查目的</span><strong>{{ selectedOrder.clinicalInfo }}</strong></div></div></div>
          <footer class="dialog-footer"><button class="reset-button" type="button" @click="closeOrderDialog">关闭</button><button v-if="selectedOrder.status !== '已登记'" class="query-button" type="button" @click="openRegistrationDialog">登记</button><button v-else class="registered-button" type="button" disabled>已完成登记</button></footer>
        </section>
      </div>

      <div v-if="showRegistrationDialog && selectedOrder" class="modal-backdrop registration-backdrop" @click.self="closeRegistrationDialog">
        <form class="dialog registration-dialog" @submit.prevent="submitOrderRegistration">
          <header class="dialog-header"><div><span class="dialog-eyebrow">PATIENT CHECK-IN</span><h2>患者登记</h2></div><button class="dialog-close" type="button" aria-label="关闭" @click="closeRegistrationDialog">×</button></header>
          <div class="registration-order-ref"><span>关联申请单</span><strong>{{ selectedOrder.id }}</strong><span>{{ selectedOrder.modality }} · {{ selectedOrder.bodyPart }}</span></div>
          <div class="registration-dialog-grid">
            <div class="dialog-field"><label for="dialog-patient-name">患者姓名 <b>*</b></label><input id="dialog-patient-name" v-model.trim="registrationDraft.name" required maxlength="40" /></div>
            <div class="dialog-field"><label for="dialog-patient-gender">性别 <b>*</b></label><select id="dialog-patient-gender" v-model="registrationDraft.gender" required><option>女</option><option>男</option><option>未说明</option></select></div>
            <div class="dialog-field"><label for="dialog-birth-date">出生日期 <b>*</b></label><input id="dialog-birth-date" v-model="registrationDraft.birthDate" type="date" required /></div>
            <div class="dialog-field"><label for="dialog-phone">联系电话 <b>*</b></label><input id="dialog-phone" v-model.trim="registrationDraft.phone" type="tel" required maxlength="20" /></div>
            <div class="dialog-field"><label for="dialog-visit-type">就诊类型 <b>*</b></label><select id="dialog-visit-type" v-model="registrationDraft.visitType" required><option>门诊</option><option>住院</option><option>急诊</option><option>体检</option></select></div>
            <div class="dialog-field"><label for="dialog-department">申请科室</label><input id="dialog-department" v-model="registrationDraft.department" readonly /></div>
            <div class="dialog-field"><label for="dialog-exam-date">检查日期 <b>*</b></label><input id="dialog-exam-date" v-model="registrationDraft.examDate" type="date" required /></div>
            <div class="dialog-field"><label for="dialog-priority">检查优先级</label><select id="dialog-priority" v-model="registrationDraft.priority"><option>普通</option><option>优先</option><option>急诊</option></select></div>
          </div>
          <div class="registration-confirm-note"><span>✓</span> 确认患者信息无误后，保存并完成本次登记。</div>
          <footer class="dialog-footer"><button class="reset-button" type="button" @click="closeRegistrationDialog">取消</button><button class="query-button" type="submit">确认登记</button></footer>
        </form>
      </div>

      <footer class="workspace-footer">PACS 云影像工作平台 <span>·</span> 患者登记 <span>·</span> 模拟演示环境</footer>
    </main>
  </div>
</template>

<script>
const createEmptyForm = () => ({
  name: '', gender: '', birthDate: '', phone: '', idType: '居民身份证', idNumber: '', cardNumber: '', address: '',
  visitType: '', department: '', doctor: '', examDate: new Date().toISOString().slice(0, 10), modality: '', bodyPart: '',
  clinicalInfo: '', priority: '普通'
})

export default {
  name: 'PatientRegistrationView',
  data() {
    return {
      form: createEmptyForm(),
      registrations: [],
      successMessage: '',
      orders: [
        { id: 'REQ-20250618-0031', patientName: '林晓宁', gender: '女', birthDate: '1988-04-16', phone: '138****2056', visitType: '门诊', department: '神经内科', doctor: '周医生', orderDate: '2025-06-18', modality: 'MR', bodyPart: '头颅', clinicalInfo: '反复头晕一周，建议头颅 MRI 检查。', priority: '普通', status: '待登记' },
        { id: 'REQ-20250618-0030', patientName: '陈建国', gender: '男', birthDate: '1965-11-02', phone: '139****7812', visitType: '住院', department: '骨科', doctor: '王医生', orderDate: '2025-06-18', modality: 'DR', bodyPart: '胸椎', clinicalInfo: '胸背部疼痛，术前影像评估。', priority: '优先', status: '待登记' },
        { id: 'REQ-20250618-0029', patientName: '许安然', gender: '女', birthDate: '2001-08-27', phone: '186****4190', visitType: '急诊', department: '急诊科', doctor: '李医生', orderDate: '2025-06-18', modality: 'CT', bodyPart: '胸部', clinicalInfo: '急诊胸痛，排查肺部及纵隔情况。', priority: '急诊', status: '待登记' },
        { id: 'REQ-20250617-0028', patientName: '赵明远', gender: '男', birthDate: '1979-02-11', phone: '137****6034', visitType: '门诊', department: '心内科', doctor: '刘医生', orderDate: '2025-06-17', modality: 'CT', bodyPart: '冠状动脉', clinicalInfo: '冠心病随访，冠脉 CTA 检查。', priority: '优先', status: '已登记' },
        { id: 'REQ-20250617-0027', patientName: '沈美华', gender: '女', birthDate: '1958-06-05', phone: '158****9921', visitType: '门诊', department: '放射科', doctor: '陈医生', orderDate: '2025-06-17', modality: 'DR', bodyPart: '腰椎', clinicalInfo: '腰部不适，腰椎正侧位检查。', priority: '普通', status: '待登记' },
        { id: 'REQ-20250616-0026', patientName: '高子涵', gender: '男', birthDate: '2014-09-13', phone: '135****1480', visitType: '门诊', department: '骨科', doctor: '吴医生', orderDate: '2025-06-16', modality: 'CT', bodyPart: '左踝关节', clinicalInfo: '运动后左踝肿痛，评估骨折可能。', priority: '普通', status: '待登记' },
        { id: 'REQ-20250616-0025', patientName: '唐慧敏', gender: '女', birthDate: '1972-12-20', phone: '136****5577', visitType: '体检', department: '体检中心', doctor: '赵医生', orderDate: '2025-06-16', modality: '超声', bodyPart: '甲状腺', clinicalInfo: '年度健康体检。', priority: '普通', status: '待登记' }
      ],
      orderFilterDraft: { orderNo: '', patientName: '', department: '', modality: '', status: '', orderDate: '' },
      orderFilters: { orderNo: '', patientName: '', department: '', modality: '', status: '', orderDate: '' },
      selectedOrder: null,
      showOrderDialog: false,
      showRegistrationDialog: false,
      registrationDraft: {},
      priorities: [
        { value: '普通', label: '普通' },
        { value: '优先', label: '优先' },
        { value: '急诊', label: '急诊' }
      ]
    }
  },
  computed: {
    departmentOptions() {
      return [...new Set(this.orders.map(order => order.department))]
    },
    modalityOptions() {
      return [...new Set(this.orders.map(order => order.modality))]
    },
    filteredOrders() {
      const filters = this.orderFilters
      return this.orders.filter(order =>
        (!filters.orderNo || order.id.toLowerCase().includes(filters.orderNo.toLowerCase())) &&
        (!filters.patientName || order.patientName.includes(filters.patientName)) &&
        (!filters.department || order.department === filters.department) &&
        (!filters.modality || order.modality === filters.modality) &&
        (!filters.status || order.status === filters.status) &&
        (!filters.orderDate || order.orderDate === filters.orderDate)
      )
    },
    currentUser() {
      return localStorage.getItem('pacs-remembered-username') || '演示用户'
    },
    userInitial() {
      return this.currentUser.slice(0, 1).toUpperCase()
    },
    todayLabel() {
      return new Intl.DateTimeFormat('zh-CN', { year: 'numeric', month: 'long', day: 'numeric', weekday: 'long' }).format(new Date())
    }
  },
  methods: {
    applyOrderFilters() {
      this.orderFilters = { ...this.orderFilterDraft }
    },
    resetOrderFilters() {
      this.orderFilterDraft = { orderNo: '', patientName: '', department: '', modality: '', status: '', orderDate: '' }
      this.orderFilters = { ...this.orderFilterDraft }
    },
    openOrder(order) {
      this.selectedOrder = order
      this.showOrderDialog = true
    },
    closeOrderDialog() {
      this.showOrderDialog = false
      this.selectedOrder = null
    },
    openRegistrationDialog() {
      const order = this.selectedOrder
      this.registrationDraft = {
        name: order.patientName,
        gender: order.gender,
        birthDate: order.birthDate,
        phone: order.phone,
        visitType: order.visitType,
        department: order.department,
        examDate: order.orderDate,
        modality: order.modality,
        bodyPart: order.bodyPart,
        priority: order.priority,
        clinicalInfo: order.clinicalInfo
      }
      this.showOrderDialog = false
      this.showRegistrationDialog = true
    },
    closeRegistrationDialog() {
      this.showRegistrationDialog = false
      this.registrationDraft = {}
      this.selectedOrder = null
    },
    submitOrderRegistration() {
      const order = this.selectedOrder
      const now = new Date()
      const registrationId = `PACS${now.getFullYear()}${String(now.getMonth() + 1).padStart(2, '0')}${String(now.getDate()).padStart(2, '0')}-${String(this.registrations.length + 1).padStart(3, '0')}`
      const createdAt = new Intl.DateTimeFormat('zh-CN', { hour: '2-digit', minute: '2-digit' }).format(now)
      this.registrations.unshift({ ...this.registrationDraft, id: registrationId, createdAt })
      this.orders = this.orders.map(item => item.id === order.id ? { ...item, status: '已登记' } : item)
      this.successMessage = `${this.registrationDraft.name} 的 ${this.registrationDraft.modality} 检查申请已登记，登记编号 ${registrationId}。`
      this.showRegistrationDialog = false
      this.registrationDraft = {}
      this.selectedOrder = null
      window.scrollTo({ top: 0, behavior: 'smooth' })
    },
    submitRegistration() {
      const now = new Date()
      const id = `PACS${now.getFullYear()}${String(now.getMonth() + 1).padStart(2, '0')}${String(now.getDate()).padStart(2, '0')}-${String(this.registrations.length + 1).padStart(3, '0')}`
      const createdAt = new Intl.DateTimeFormat('zh-CN', { hour: '2-digit', minute: '2-digit' }).format(now)
      this.registrations.unshift({ ...this.form, id, createdAt })
      this.successMessage = `${this.form.name} 的 ${this.form.modality} 检查申请已保存，登记编号 ${id}。`
      this.form = createEmptyForm()
      window.scrollTo({ top: 0, behavior: 'smooth' })
    },
    logout() {
      this.$router.push({ name: 'Login' })
    }
  }
}
</script>

<style scoped>
.registration-page { min-height: 100vh; background: #f4f7fb; color: #253550; }
.app-header { height: 68px; display: flex; align-items: center; justify-content: space-between; padding: 0 max(calc((100vw - 1280px) / 2), 5.2%); background: #fff; border-bottom: 1px solid #e9eef5; }
.header-brand,.header-actions,.user-chip { display: flex; align-items: center; }.header-brand { gap: 12px; }.brand-mark { width: 28px; height: 28px; display: grid; grid-template-columns: repeat(2,1fr); gap: 3px; transform: rotate(-8deg); }.brand-mark i { border-radius: 3px; background: #3979e6; }.brand-mark i:nth-child(2) { background: #83b3ff; }.brand-mark i:nth-child(3) { background: #6e9ff5; }.brand-name { color: #19385e; font-size: 17px; font-weight: 800; letter-spacing: -.5px; }.brand-name small { margin-left: 3px; font-size: 13px; }.brand-divider { height: 20px; width: 1px; margin: 0 2px 0 7px; background: #e6ebf2; }.workspace-name { color: #7a8aa0; font-size: 12px; }.workspace-nav { display: flex; align-items: center; gap: 5px; margin-left: 16px; }.workspace-nav a { padding: 8px 10px; border-radius: 5px; color: #7d8da2; text-decoration: none; font-size: 11px; }.workspace-nav a:hover,.workspace-nav a.router-link-exact-active { color: #3979e6; background: #f0f5ff; }.header-actions { gap: 22px; }.user-chip { gap: 9px; color: #43536b; font-size: 12px; font-weight: 600; }.user-chip small { display: block; margin-top: 3px; color: #9ba8b8; font-size: 10px; font-weight: 400; }.user-avatar { display: grid; place-items: center; width: 32px; height: 32px; border-radius: 50%; color: #4a82d8; background: #e9f2ff; font-size: 13px; }.logout-button { padding: 8px 13px; border: 1px solid #e4eaf2; border-radius: 5px; color: #75849a; background: #fff; font: inherit; font-size: 11px; cursor: pointer; }.logout-button:hover { color: #3979e6; border-color: #b8d1f6; }
.workspace { max-width: 1280px; margin: 0 auto; padding: 31px 28px 20px; }.page-heading { display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 22px; }.breadcrumb { display: flex; gap: 9px; align-items: center; color: #a0acbb; font-size: 11px; }.breadcrumb b { color: #c7d0db; font-weight: 400; }.breadcrumb strong { color: #6585b1; font-weight: 500; }.page-heading h1 { margin: 14px 0 7px; color: #203552; font-size: 25px; letter-spacing: .2px; }.page-heading h1 span { margin-left: 8px; color: #a0aec0; font-size: 11px; font-weight: 400; letter-spacing: .7px; }.page-heading p { margin: 0; color: #91a0b3; font-size: 12px; }.heading-meta { display: flex; align-items: center; gap: 8px; padding-bottom: 3px; color: #8291a6; font-size: 11px; }.live-dot,.queue-info i { width: 7px; height: 7px; border-radius: 50%; background: #5dc3a8; }.heading-meta i { height: 14px; width: 1px; margin: 0 4px; background: #dce3ec; }
.success-banner { position: relative; display: flex; align-items: center; gap: 13px; margin-bottom: 18px; padding: 13px 16px; border: 1px solid #caeadf; border-radius: 7px; background: #f0faf6; color: #397960; }.success-icon { display: grid; place-items: center; width: 27px; height: 27px; border-radius: 50%; color: #fff; background: #57b996; font-size: 15px; }.success-banner strong { font-size: 12px; }.success-banner p { margin: 4px 25px 0 0; color: #71998b; font-size: 11px; }.success-banner button { position: absolute; right: 14px; top: 10px; border: 0; color: #8daf9f; background: none; font-size: 20px; cursor: pointer; }
.content-grid { display: grid; grid-template-columns: minmax(0,1fr) 290px; align-items: start; gap: 18px; }.registration-form { display: grid; gap: 15px; }.form-card,.queue-card,.tips-card,.recent-card,.records-card { border: 1px solid #e9eef5; border-radius: 8px; background: #fff; box-shadow: 0 3px 12px rgba(32,58,91,.025); }.form-card { padding: 22px 24px 25px; }.card-heading { display: flex; align-items: center; gap: 12px; margin-bottom: 21px; }.step-number { display: grid; place-items: center; width: 34px; height: 34px; border-radius: 8px; color: #5288dc; background: #edf4ff; font-size: 11px; font-weight: 700; }.step-teal { color: #44a994; background: #e9f7f4; }.card-heading h2,.queue-heading h2,.recent-heading h2 { margin: 0; color: #334861; font-size: 14px; font-weight: 650; }.card-heading p { margin: 5px 0 0; color: #9ca9b8; font-size: 10px; }.required-note { margin-left: auto; color: #a1adbb; font-size: 10px; }.required-note b,.field label b { color: #ed8b78; font-weight: 500; }.fields-grid { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); gap: 17px 18px; }.field { position: relative; min-width: 0; }.field label { display: block; margin-bottom: 7px; color: #627187; font-size: 11px; font-weight: 600; }.field input,.field select,.field textarea { display: block; width: 100%; height: 39px; padding: 0 11px; border: 1px solid #e3e9f0; border-radius: 5px; outline: 0; color: #344860; background: #fff; font: inherit; font-size: 11px; transition: border-color .18s, box-shadow .18s; }.field textarea { height: auto; min-height: 76px; padding: 10px 11px; resize: vertical; line-height: 1.6; }.field input::placeholder,.field textarea::placeholder { color: #b6c0cc; }.field input:focus,.field select:focus,.field textarea:focus { border-color: #8bb1ec; box-shadow: 0 0 0 3px #f0f5ff; }.field select:invalid { color: #b6c0cc; }.field-wide { grid-column: 1/-1; }.char-count { position: absolute; right: 10px; bottom: 8px; color: #b0bbc8; font-size: 9px; }.priority-options { display: flex; gap: 9px; }.priority-option { display: flex; align-items: center; gap: 7px; min-width: 77px; padding: 8px 11px; border: 1px solid #e5eaf0; border-radius: 5px; color: #8491a2; font-size: 10px; cursor: pointer; }.priority-option.selected { border-color: #8fb3ed; color: #4f82d3; background: #f5f8ff; }.priority-option.urgent.selected { border-color: #f0b0a5; color: #d77c69; background: #fff8f6; }.priority-option input { position: absolute; opacity: 0; width: 1px; height: 1px; }.radio-mark { width: 12px; height: 12px; border: 1px solid #cbd4df; border-radius: 50%; }.priority-option.selected .radio-mark { border: 4px solid #6395e2; }.priority-option.urgent.selected .radio-mark { border-color: #df907e; }
.form-actions { display: flex; align-items: center; justify-content: space-between; padding: 2px 1px 0; }.form-actions > span { display: flex; align-items: center; gap: 6px; color: #a3afbd; font-size: 10px; }.form-actions svg { width: 14px; height: 14px; stroke: #9fb4cc; stroke-width: 1.5; }.submit-button { display: flex; align-items: center; justify-content: center; gap: 8px; min-width: 137px; height: 40px; border: 0; border-radius: 5px; color: #fff; background: #3979e6; box-shadow: 0 5px 12px rgba(57,121,230,.18); font: inherit; font-size: 12px; font-weight: 600; cursor: pointer; transition: background .18s, transform .18s; }.submit-button:hover { background: #2869d8; transform: translateY(-1px); }.submit-button span { font-size: 17px; font-weight: 300; }
.sidebar { display: grid; gap: 14px; }.queue-card { padding: 17px 18px 16px; }.queue-heading { display: flex; justify-content: space-between; align-items: center; }.queue-heading > div { display: flex; align-items: center; gap: 8px; }.queue-icon { display: grid; place-items: center; width: 27px; height: 27px; border-radius: 6px; color: #548ae0; background: #edf4ff; font-size: 15px; }.queue-heading h2 { font-size: 12px; }.today-tag { padding: 4px 7px; border-radius: 3px; color: #7e91aa; background: #f3f6fa; font-size: 9px; }.queue-stat { display: flex; align-items: baseline; gap: 8px; padding: 20px 0 17px; }.queue-stat strong { color: #3879e3; font-size: 30px; font-weight: 650; }.queue-stat > span:nth-child(2) { color: #8e9caf; font-size: 10px; }.stat-trend { margin-left: auto; color: #adb8c5; font-size: 9px; }.queue-divider { height: 1px; background: #edf0f4; }.queue-info { display: flex; justify-content: space-between; align-items: center; padding-top: 13px; color: #9aa7b7; font-size: 10px; }.queue-info strong { display: flex; align-items: center; gap: 6px; color: #71839a; font-size: 10px; font-weight: 500; }.queue-info i { display: inline-block; width: 6px; height: 6px; }
.tips-card { padding: 16px 17px 14px; border-color: #e5edf8; background: #f9fbff; }.tips-title { display: flex; align-items: center; gap: 8px; color: #5e7da7; font-size: 11px; font-weight: 600; }.tips-title span { display: grid; place-items: center; width: 16px; height: 16px; border: 1px solid #8fb3e7; border-radius: 50%; color: #6c96d1; font-family: serif; font-size: 10px; }.tips-card ul { margin: 12px 0 0; padding-left: 16px; color: #8b9bb0; font-size: 10px; line-height: 1.7; }.tips-card li { padding: 0 0 6px 1px; }.tips-card li::marker { color: #8eb3e9; }.tips-card li b { color: #ed8b78; }
.recent-card { overflow: hidden; }.recent-heading { display: flex; justify-content: space-between; align-items: center; padding: 15px 17px 12px; border-bottom: 1px solid #f0f2f6; }.recent-heading h2 { font-size: 12px; }.recent-heading > span { color: #a2aebe; font-size: 9px; }.empty-state { min-height: 125px; display: flex; flex-direction: column; justify-content: center; align-items: center; color: #bac4d0; }.empty-state > span { display: grid; place-items: center; width: 34px; height: 34px; margin-bottom: 7px; border-radius: 50%; color: #a9b9ce; background: #f4f7fb; font-size: 15px; }.empty-state strong { color: #8998ab; font-size: 10px; font-weight: 500; }.empty-state small { margin-top: 5px; color: #b2bdc9; font-size: 9px; }.recent-list { padding: 0 15px; }.recent-item { display: flex; align-items: center; gap: 9px; padding: 11px 0; border-bottom: 1px solid #f2f4f7; }.recent-item:last-child { border: 0; }.recent-avatar { flex: 0 0 28px; display: grid; place-items: center; width: 28px; height: 28px; border-radius: 50%; color: #628fd1; background: #edf4ff; font-size: 11px; }.recent-main { min-width: 0; flex: 1; }.recent-main strong { display: block; overflow: hidden; color: #596b82; font-size: 10px; font-weight: 600; text-overflow: ellipsis; white-space: nowrap; }.recent-main strong small { margin-left: 3px; color: #a4afbc; font-size: 9px; font-weight: 400; }.recent-main > span { display: block; overflow: hidden; margin-top: 4px; color: #a2afbd; font-size: 9px; text-overflow: ellipsis; white-space: nowrap; }.recent-priority { padding: 3px 5px; border-radius: 3px; color: #7c9bd0; background: #f0f5ff; font-size: 8px; }.recent-priority.urgent { color: #d57c68; background: #fff1ed; }
.records-card { margin-top: 18px; overflow: hidden; }.records-heading { display: flex; align-items: center; justify-content: space-between; padding: 17px 20px; }.records-heading h2 { margin: 0; color: #334861; font-size: 13px; }.records-heading p { margin: 5px 0 0; color: #9ca9b8; font-size: 10px; }.record-count { padding: 5px 8px; border-radius: 4px; color: #7592bd; background: #f1f6ff; font-size: 9px; }.table-scroll { overflow-x: auto; }table { width: 100%; border-collapse: collapse; text-align: left; white-space: nowrap; }thead { background: #f8fafd; }th { padding: 10px 16px; color: #9aa7b7; font-size: 9px; font-weight: 500; }td { padding: 12px 16px; border-top: 1px solid #f0f3f7; color: #718198; font-size: 10px; }td strong { color: #50637d; font-weight: 600; }.record-id { color: #5681c4; font-family: monospace; }.cell-sub { display: block; margin-top: 4px; color: #a3afbd; font-size: 9px; }.modality-pill { margin-right: 5px; padding: 3px 5px; border-radius: 3px; color: #589c91; background: #edf8f5; font-size: 9px; }.priority-pill { padding: 3px 6px; border-radius: 3px; color: #7c9bd0; background: #f0f5ff; font-size: 9px; }.priority-pill.urgent { color: #d57c68; background: #fff1ed; }.workspace-footer { padding: 22px 0 5px; color: #adb8c5; text-align: center; font-size: 9px; }.workspace-footer span { padding: 0 5px; color: #d1d8e1; }
@media (max-width: 900px) { .content-grid { grid-template-columns: minmax(0,1fr) 250px; gap: 13px; }.workspace { padding-right: 18px; padding-left: 18px; }.form-card { padding: 19px; }.app-header { padding: 0 22px; } }
@media (max-width: 700px) { .app-header { height: 60px; padding: 0 15px; }.brand-divider,.workspace-name { display: none; }.header-actions { gap: 10px; }.user-chip { gap: 6px; }.logout-button { padding: 7px 9px; }.workspace { padding: 22px 14px 15px; }.page-heading { display: block; }.page-heading h1 { font-size: 22px; }.page-heading h1 span { display: block; margin: 5px 0 0; }.heading-meta { margin-top: 14px; }.content-grid { grid-template-columns: 1fr; }.sidebar { grid-template-columns: 1fr 1fr; }.recent-card { grid-column: 1/-1; }.form-card { padding: 17px 14px; }.fields-grid { gap: 14px 10px; }.field input,.field select { height: 38px; }.card-heading { gap: 9px; }.required-note { font-size: 9px; }.form-actions { gap: 12px; align-items: flex-start; }.form-actions > span { max-width: 54%; line-height: 1.5; }.submit-button { min-width: 120px; }.records-card { margin-top: 14px; } }
@media (max-width: 430px) { .sidebar { grid-template-columns: 1fr; }.recent-card { grid-column: auto; }.fields-grid { grid-template-columns: 1fr; }.field-wide { grid-column: auto; }.priority-options { gap: 6px; }.priority-option { min-width: 0; flex: 1; padding: 8px 7px; }.user-chip > span:last-child { display: none; }.page-heading h1 span { font-size: 10px; } }
.orders-card { margin-top: 18px; overflow: hidden; border: 1px solid #e9eef5; border-radius: 8px; background: #fff; box-shadow: 0 3px 12px rgba(32,58,91,.025); }.orders-heading { display: flex; align-items: center; justify-content: space-between; padding: 18px 20px 15px; }.orders-heading h2 { margin: 0; color: #334861; font-size: 14px; }.orders-heading p { margin: 5px 0 0; color: #9ca9b8; font-size: 10px; }.order-count { color: #9aa8b9; font-size: 10px; }.order-filters { display: grid; grid-template-columns: 1.05fr 1fr 1fr .9fr .85fr 1fr auto; align-items: end; gap: 10px; padding: 14px 18px 16px; border-top: 1px solid #f0f3f7; border-bottom: 1px solid #edf1f6; background: #fbfcfe; }.filter-field { min-width: 0; }.filter-field label { display: block; margin-bottom: 6px; color: #7d8ba0; font-size: 9px; }.filter-field input,.filter-field select { display: block; width: 100%; min-width: 0; height: 34px; padding: 0 8px; border: 1px solid #e4eaf1; border-radius: 4px; outline: 0; color: #53667e; background: #fff; font: inherit; font-size: 10px; }.filter-field input:focus,.filter-field select:focus { border-color: #8bb1ec; box-shadow: 0 0 0 2px #f0f5ff; }.filter-field input::placeholder { color: #b6c0cc; }.filter-actions { display: flex; gap: 6px; }.query-button,.reset-button,.registered-button { display: inline-flex; align-items: center; justify-content: center; min-width: 60px; height: 34px; padding: 0 12px; border: 1px solid #3979e6; border-radius: 4px; color: #fff; background: #3979e6; font: inherit; font-size: 10px; cursor: pointer; }.query-button:hover { background: #2869d8; }.reset-button { min-width: 50px; border-color: #e2e8f0; color: #77869b; background: #fff; }.reset-button:hover { border-color: #b9c9de; color: #4f6e99; }.order-table-scroll { max-height: 390px; }.order-table { min-width: 950px; }.order-table th,.order-table td { padding: 11px 14px; }.order-status { display: inline-flex; align-items: center; gap: 5px; padding: 4px 7px; border-radius: 10px; color: #c18a4f; background: #fff7e9; font-size: 9px; }.order-status i { width: 5px; height: 5px; border-radius: 50%; background: #dfa74f; }.order-status.registered { color: #55a48e; background: #edf8f4; }.order-status.registered i { background: #63b99f; }.view-order-button { padding: 6px 9px; border: 1px solid #d9e7fb; border-radius: 4px; color: #4e83ce; background: #f7faff; font: inherit; font-size: 9px; white-space: nowrap; cursor: pointer; }.view-order-button:hover { color: #fff; border-color: #3979e6; background: #3979e6; }.no-orders { height: 110px; color: #a6b1bf; text-align: center; }.no-orders span { margin-right: 5px; font-size: 15px; }
.modal-backdrop { position: fixed; z-index: 50; inset: 0; display: flex; align-items: center; justify-content: center; overflow-y: auto; padding: 24px; background: rgba(20,37,61,.48); backdrop-filter: blur(3px); }.dialog { width: min(100%, 620px); max-height: calc(100vh - 48px); overflow-y: auto; border: 1px solid rgba(255,255,255,.75); border-radius: 10px; background: #fff; box-shadow: 0 24px 75px rgba(18,39,70,.25); }.dialog-header { display: flex; align-items: center; justify-content: space-between; padding: 21px 24px 17px; border-bottom: 1px solid #edf1f6; }.dialog-eyebrow { color: #8da9d0; font-size: 8px; font-weight: 700; letter-spacing: 1.6px; }.dialog-header h2 { margin: 5px 0 0; color: #2c405c; font-size: 18px; }.dialog-close { display: grid; place-items: center; width: 30px; height: 30px; border: 0; border-radius: 5px; color: #9ba8b7; background: #f5f7fa; font-size: 21px; cursor: pointer; }.dialog-close:hover { color: #5c718e; background: #edf2f8; }.request-number { display: flex; align-items: center; gap: 9px; margin: 18px 24px 0; padding: 11px 13px; border: 1px solid #e6eef9; border-radius: 5px; background: #f8fbff; }.request-number > span:first-child { color: #8b9bb0; font-size: 10px; }.request-number strong { flex: 1; color: #527ebd; font-family: monospace; font-size: 11px; }.request-section { margin: 20px 24px 0; }.request-section h3 { margin: 0 0 11px; color: #526984; font-size: 11px; }.request-grid { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); border-top: 1px solid #edf1f5; border-left: 1px solid #edf1f5; }.request-grid > div { display: flex; gap: 10px; align-items: flex-start; min-height: 38px; padding: 10px; border-right: 1px solid #edf1f5; border-bottom: 1px solid #edf1f5; }.request-grid > div span { flex: 0 0 88px; color: #96a4b5; font-size: 9px; }.request-grid > div strong { color: #54667d; font-size: 10px; font-weight: 500; line-height: 1.5; }.dialog-footer { display: flex; justify-content: flex-end; gap: 9px; padding: 17px 24px 20px; }.dialog-footer .query-button,.dialog-footer .reset-button,.dialog-footer .registered-button { height: 37px; min-width: 83px; font-size: 11px; }.registered-button { border-color: #dcefe8; color: #61a68f; background: #eff8f4; cursor: default; }.registration-dialog { width: min(100%, 540px); }.registration-order-ref { display: flex; flex-wrap: wrap; align-items: center; gap: 7px; margin: 17px 23px 0; padding: 10px 12px; border-radius: 5px; color: #8192a8; background: #f5f8fc; font-size: 9px; }.registration-order-ref strong { color: #5681c4; font-family: monospace; font-size: 10px; }.registration-order-ref > span:last-child { margin-left: auto; }.registration-dialog-grid { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); gap: 14px 12px; padding: 19px 24px 0; }.dialog-field label { display: block; margin-bottom: 6px; color: #697b91; font-size: 10px; }.dialog-field label b { color: #e8907e; font-weight: 500; }.dialog-field input,.dialog-field select { display: block; width: 100%; height: 36px; padding: 0 9px; border: 1px solid #e3e9f0; border-radius: 4px; outline: 0; color: #465c76; background: #fff; font: inherit; font-size: 10px; }.dialog-field input:focus,.dialog-field select:focus { border-color: #8bb1ec; box-shadow: 0 0 0 2px #f0f5ff; }.dialog-field input[readonly] { color: #8391a3; background: #f8fafc; }.registration-confirm-note { display: flex; align-items: center; gap: 7px; margin: 18px 24px 0; padding: 10px; border-radius: 4px; color: #7d988f; background: #f2faf6; font-size: 9px; }.registration-confirm-note span { color: #5cb394; font-size: 13px; }
@media (max-width: 900px) { .order-filters { grid-template-columns: repeat(3,minmax(0,1fr)); }.filter-actions { grid-column: 1/-1; justify-content: flex-end; } }
@media (max-width: 700px) { .orders-heading { padding: 15px; }.order-filters { grid-template-columns: repeat(2,minmax(0,1fr)); padding: 13px; }.order-table { min-width: 920px; }.modal-backdrop { align-items: flex-start; padding: 14px; }.dialog { max-height: calc(100vh - 28px); }.dialog-header { padding: 17px 17px 14px; }.request-number { margin-right: 17px; margin-left: 17px; }.request-section { margin-right: 17px; margin-left: 17px; }.dialog-footer { padding: 14px 17px 17px; }.registration-dialog-grid { padding-right: 17px; padding-left: 17px; }.registration-order-ref { margin-right: 17px; margin-left: 17px; }.registration-confirm-note { margin-right: 17px; margin-left: 17px; } }
@media (max-width: 430px) { .request-grid { grid-template-columns: 1fr; }.request-grid > div { min-height: 34px; }.registration-dialog-grid { gap: 12px 8px; }.registration-order-ref > span:last-child { width: 100%; margin-left: 0; }.filter-actions { grid-column: auto; } }
</style>
