<template>
  <div class="auth-page">
    <div class="auth-card">
      <!-- HEADER -->
      <div class="header">
        <h1 class="title">{{ isLogin ? 'Sign In' : 'Register' }}</h1>
        <p class="subtitle">
          {{ isLogin ? 'Welcome back' : 'Create your account' }}
        </p>
      </div>

      <!-- TABS -->
      <div class="tabs">
        <button
          :class="['tab', { active: isLogin }]"
          @click="step = 1"
        >
          Sign In
        </button>
        <button
          :class="['tab', { active: !isLogin }]"
          @click="step = 2"
        >
          Register
        </button>
      </div>

      <!-- LOGIN FORM -->
      <form v-show="isLogin" @submit.prevent="handleLogin" class="form">
        <div class="form-group">
          <label>Email</label>
          <input
            v-model="loginData.email"
            type="email"
            placeholder="you@example.com"
            required
          />
        </div>

        <div class="form-group">
          <label>Password</label>
          <div class="password-input">
            <input
              v-model="loginData.password"
              :type="showPass ? 'text' : 'password'"
              placeholder="••••••••"
              required
            />
            <button
              type="button"
              class="toggle-pass"
              @click="showPass = !showPass"
            >
              {{ showPass ? '🙈' : '👁️' }}
            </button>
          </div>
        </div>

        <button type="submit" class="btn-submit" :disabled="loading">
          {{ loading ? 'Signing in...' : 'Sign In' }}
        </button>
      </form>

      <!-- REGISTER FORM -->
      <form v-show="!isLogin" @submit.prevent="handleRegister" class="form">
        <div class="form-group">
          <label>Email</label>
          <input
            v-model="regData.email"
            type="email"
            placeholder="you@example.com"
            required
          />
        </div>

        <div class="form-group">
          <label>Password</label>
          <input
            v-model="regData.password"
            type="password"
            placeholder="Create a password"
            required
          />
        </div>

        <div class="form-group">
          <label>Full Name (Thai)</label>
          <input
            v-model="regData.name_th"
            type="text"
            placeholder="ชื่อ-นามสกุล"
            required
          />
        </div>

        <div class="form-row">
          <div class="form-group">
            <label>Department</label>
            <select v-model="regData.department_id" required :disabled="loadingData">
              <option value="">Select</option>
              <option v-for="d in data_departments" :key="d.id" :value="d.id">
                {{ d.name_th }}
              </option>
            </select>
          </div>

          <div class="form-group">
            <label>Org Group</label>
            <select v-model="regData.org_group_id" required :disabled="loadingData">
              <option value="">Select</option>
              <option v-for="o in org_groups" :key="o.id" :value="o.id">
                {{ o.name_th }}
              </option>
            </select>
          </div>
        </div>

        <button type="submit" class="btn-submit" :disabled="loading">
          {{ loading ? 'Creating...' : 'Register' }}
        </button>
      </form>
    </div>

    <!-- NOTIFICATION -->
    <Transition name="notify">
      <div v-if="snackbar.show" class="notification" :class="snackbar.type">
        {{ snackbar.text }}
      </div>
    </Transition>
  </div>
</template>

<script setup>
import { ref, computed, reactive, onMounted } from 'vue'
import axios from 'axios'
import { useAuthStore } from '~/stores/auth'
import { useRouter } from 'vue-router'

definePageMeta({
  layout: false
})

const step = ref(1)
const showPass = ref(false)
const loading = ref(false)
const loadingData = ref(false)

const isLogin = computed(() => step.value === 1)

const authStore = useAuthStore()
const router = useRouter()

const data_departments = ref([])
const org_groups = ref([])

const loginData = reactive({ email: '', password: '' })
const regData = reactive({
  email: '',
  password: '',
  name_th: '',
  department_id: null,
  org_group_id: null
})

const snackbar = reactive({ show: false, text: '', type: 'success' })

const fetchDropdownData = async () => {
  loadingData.value = true
  try {
    const [deptRes, orgRes] = await Promise.all([
      axios.get('http://localhost:7000/api/users/departments_show_all'),
      axios.get('http://localhost:7000/api/users/org_groups_show_all')
    ])
    data_departments.value = deptRes.data.data_departments
    org_groups.value = orgRes.data.data_org_groups
  } catch (error) {
    showSnackbar('Failed to load data', 'error')
  } finally {
    loadingData.value = false
  }
}

const handleLogin = async () => {
  loading.value = true
  try {
    const response = await axios.post('http://localhost:7000/api/auth/login', {
      email: loginData.email,
      password: loginData.password
    })
    authStore.setAuth(response.data.token, response.data.user)
    showSnackbar('Welcome back!', 'success')

    setTimeout(() => {
      const role = authStore.user?.role
      if (role === 'admin') router.push('/EvaluationPeriods')
      else if (role === 'evaluatee') router.push('/EvidenceSubmission')
      else if (role === 'evaluator') router.push('/evaluation_index')
      else router.push('/')
    }, 1000)
  } catch (error) {
    showSnackbar('Invalid email or password', 'error')
  } finally {
    loading.value = false
  }
}

const handleRegister = async () => {
  loading.value = true
  try {
    await axios.post('http://localhost:7000/api/users/create', { ...regData })
    showSnackbar('Account created! Please sign in', 'success')

    setTimeout(() => {
      step.value = 1
      loginData.email = regData.email
      regData.email = ''
      regData.password = ''
      regData.name_th = ''
      regData.department_id = null
      regData.org_group_id = null
    }, 1500)
  } catch (error) {
    showSnackbar('Registration failed', 'error')
  } finally {
    loading.value = false
  }
}

const showSnackbar = (text, type) => {
  snackbar.text = text
  snackbar.type = type
  snackbar.show = true
  setTimeout(() => {
    snackbar.show = false
  }, 3000)
}

onMounted(() => {
  fetchDropdownData()
})
</script>

<style scoped>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
}

.auth-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.auth-card {
  background: white;
  border-radius: 12px;
  padding: 40px;
  width: 100%;
  max-width: 400px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.15);
}

/* HEADER */
.header {
  text-align: center;
  margin-bottom: 30px;
}

.title {
  font-size: 28px;
  font-weight: 700;
  margin: 0;
  color: #1f2937;
}

.subtitle {
  font-size: 14px;
  color: #6b7280;
  margin: 8px 0 0 0;
}

/* TABS */
.tabs {
  display: flex;
  gap: 10px;
  margin-bottom: 30px;
  background: #f3f4f6;
  padding: 4px;
  border-radius: 8px;
}

.tab {
  flex: 1;
  padding: 10px;
  border: none;
  background: transparent;
  font-size: 14px;
  font-weight: 600;
  color: #6b7280;
  cursor: pointer;
  border-radius: 6px;
  transition: all 0.3s ease;
}

.tab.active {
  background: white;
  color: #667eea;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

/* FORM */
.form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 15px;
}

label {
  font-size: 14px;
  font-weight: 600;
  color: #374151;
}

input,
select {
  padding: 12px;
  border: 1px solid #d1d5db;
  border-radius: 8px;
  font-size: 14px;
  transition: all 0.3s ease;
  font-family: inherit;
}

input:focus,
select:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.password-input {
  position: relative;
  display: flex;
}

.password-input input {
  flex: 1;
  margin: 0;
}

.toggle-pass {
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  font-size: 18px;
  cursor: pointer;
  padding: 0;
}

/* BUTTON */
.btn-submit {
  padding: 12px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-top: 10px;
}

.btn-submit:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.4);
}

.btn-submit:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

/* NOTIFICATION */
.notification {
  position: fixed;
  top: 20px;
  right: 20px;
  padding: 14px 20px;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 500;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.notification.success {
  background: #d1fae5;
  color: #065f46;
}

.notification.error {
  background: #fee2e2;
  color: #991b1b;
}

.notify-enter-active,
.notify-leave-active {
  transition: all 0.3s ease;
}

.notify-enter-from {
  opacity: 0;
  transform: translateY(-10px);
}

.notify-leave-to {
  opacity: 0;
  transform: translateX(100px);
}

/* RESPONSIVE */
@media (max-width: 480px) {
  .auth-card {
    padding: 24px;
  }

  .title {
    font-size: 24px;
  }

  .form-row {
    grid-template-columns: 1fr;
  }
}
</style>