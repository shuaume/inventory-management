<template>
  <div class="app app-shell" :class="{ 'sidebar-open': sidebarOpen, 'sidebar-collapsed': sidebarCollapsed }">
    <aside class="sidebar" id="app-sidebar">
      <div class="sidebar-brand">
        <span class="brand-mark" aria-hidden="true">{{ t('nav.companyName').charAt(0) }}</span>
        <span class="brand-text">
          <span class="brand-name">{{ t('nav.companyName') }}</span>
          <span class="brand-sub">{{ t('nav.subtitle') }}</span>
        </span>
      </div>

      <nav class="sidebar-nav" aria-label="Main navigation">
        <router-link to="/" class="nav-item" :title="t('nav.overview')">
          <svg class="nav-icon" viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="3" width="7" height="9"/><rect x="14" y="3" width="7" height="5"/><rect x="14" y="12" width="7" height="9"/><rect x="3" y="16" width="7" height="5"/></svg>
          <span class="nav-label">{{ t('nav.overview') }}</span>
        </router-link>
        <router-link to="/inventory" class="nav-item" :title="t('nav.inventory')">
          <svg class="nav-icon" viewBox="0 0 24 24" aria-hidden="true"><path d="M21 8l-9-5-9 5v8l9 5 9-5V8z"/><path d="M3 8l9 5 9-5M12 13v8"/></svg>
          <span class="nav-label">{{ t('nav.inventory') }}</span>
        </router-link>
        <router-link to="/orders" class="nav-item" :title="t('nav.orders')">
          <svg class="nav-icon" viewBox="0 0 24 24" aria-hidden="true"><rect x="5" y="4" width="14" height="17"/><path d="M9 4V3h6v1M9 10h6M9 14h6"/></svg>
          <span class="nav-label">{{ t('nav.orders') }}</span>
        </router-link>
        <router-link to="/spending" class="nav-item" :title="t('nav.finance')">
          <svg class="nav-icon" viewBox="0 0 24 24" aria-hidden="true"><path d="M3 20h18M6 16v-5M11 16V7M16 16v-8M21 16V4" stroke-linecap="square"/></svg>
          <span class="nav-label">{{ t('nav.finance') }}</span>
        </router-link>
        <router-link to="/demand" class="nav-item" :title="t('nav.demandForecast')">
          <svg class="nav-icon" viewBox="0 0 24 24" aria-hidden="true"><path d="M3 17l6-6 4 4 8-8"/><path d="M15 7h6v6"/></svg>
          <span class="nav-label">{{ t('nav.demandForecast') }}</span>
        </router-link>
        <router-link to="/reports" class="nav-item" title="Reports">
          <svg class="nav-icon" viewBox="0 0 24 24" aria-hidden="true"><path d="M14 3H6v18h12V7l-4-4z"/><path d="M14 3v4h4M9 12h6M9 16h6"/></svg>
          <span class="nav-label">Reports</span>
        </router-link>
      </nav>

      <button
        class="collapse-toggle"
        type="button"
        :aria-expanded="!sidebarCollapsed"
        aria-controls="app-sidebar"
        :aria-label="sidebarCollapsed ? 'Expand sidebar' : 'Collapse sidebar'"
        :title="sidebarCollapsed ? 'Expand sidebar' : 'Collapse sidebar'"
        @click="toggleSidebar"
      >
        <svg class="nav-icon collapse-icon" viewBox="0 0 24 24" aria-hidden="true"><path d="M15 6l-6 6 6 6"/></svg>
        <span class="nav-label">Collapse</span>
      </button>

      <div class="sidebar-footer">
        <LanguageSwitcher :collapsed="sidebarCollapsed" />
        <ProfileMenu
          :collapsed="sidebarCollapsed"
          @show-profile-details="showProfileDetails = true"
          @show-tasks="showTasks = true"
        />
      </div>
    </aside>

    <div class="sidebar-backdrop" @click="sidebarOpen = false"></div>

    <div class="app-main">
      <header class="app-topbar">
        <button
          class="menu-toggle"
          type="button"
          :aria-expanded="sidebarOpen"
          aria-controls="app-sidebar"
          aria-label="Toggle navigation"
          @click="sidebarOpen = !sidebarOpen"
        >
          <svg viewBox="0 0 24 24" width="20" height="20" aria-hidden="true">
            <path d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>
        <span class="topbar-title">{{ t('nav.companyName') }}</span>
      </header>
      <FilterBar />
      <main class="main-content">
        <router-view />
      </main>
    </div>

    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />

    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>

<script>
import { ref, onMounted, onUnmounted, computed, watch } from 'vue'
import { useRoute } from 'vue-router'
import { api } from './api'
import { useAuth } from './composables/useAuth'
import { useI18n } from './composables/useI18n'
import FilterBar from './components/FilterBar.vue'
import ProfileMenu from './components/ProfileMenu.vue'
import ProfileDetailsModal from './components/ProfileDetailsModal.vue'
import TasksModal from './components/TasksModal.vue'
import LanguageSwitcher from './components/LanguageSwitcher.vue'

export default {
  name: 'App',
  components: {
    FilterBar,
    ProfileMenu,
    ProfileDetailsModal,
    TasksModal,
    LanguageSwitcher
  },
  setup() {
    const { currentUser } = useAuth()
    const { t } = useI18n()
    const route = useRoute()
    const sidebarOpen = ref(false)
    watch(() => route.path, () => { sidebarOpen.value = false })

    const STORAGE_KEY = 'sidebar-collapsed'
    const BREAKPOINT = '(max-width: 1200px)'
    const mq = typeof window !== 'undefined' && window.matchMedia ? window.matchMedia(BREAKPOINT) : null
    const readStored = () => {
      try {
        const v = window.localStorage.getItem(STORAGE_KEY)
        if (v === '1') return true
        if (v === '0') return false
      } catch (e) { /* storage unavailable */ }
      return null
    }
    const stored = readStored()
    const sidebarCollapsed = ref(stored !== null ? stored : !!(mq && mq.matches))

    const toggleSidebar = () => {
      sidebarCollapsed.value = !sidebarCollapsed.value
      try {
        window.localStorage.setItem(STORAGE_KEY, sidebarCollapsed.value ? '1' : '0')
      } catch (e) { /* storage unavailable */ }
    }

    const onBreakpointChange = (e) => { sidebarCollapsed.value = e.matches }
    const onKeydown = (e) => {
      if (e.key === 'Escape') sidebarOpen.value = false
    }

    const showProfileDetails = ref(false)
    const showTasks = ref(false)
    const apiTasks = ref([])

    // Merge mock tasks from currentUser with API tasks
    const tasks = computed(() => {
      return [...currentUser.value.tasks, ...apiTasks.value]
    })

    const loadTasks = async () => {
      try {
        apiTasks.value = await api.getTasks()
      } catch (err) {
        console.error('Failed to load tasks:', err)
      }
    }

    const addTask = async (taskData) => {
      try {
        const newTask = await api.createTask(taskData)
        // Add new task to the beginning of the array
        apiTasks.value.unshift(newTask)
      } catch (err) {
        console.error('Failed to add task:', err)
      }
    }

    const deleteTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const isMockTask = currentUser.value.tasks.some(t => t.id === taskId)

        if (isMockTask) {
          // Remove from mock tasks
          const index = currentUser.value.tasks.findIndex(t => t.id === taskId)
          if (index !== -1) {
            currentUser.value.tasks.splice(index, 1)
          }
        } else {
          // Remove from API tasks
          await api.deleteTask(taskId)
          apiTasks.value = apiTasks.value.filter(t => t.id !== taskId)
        }
      } catch (err) {
        console.error('Failed to delete task:', err)
      }
    }

    const toggleTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const mockTask = currentUser.value.tasks.find(t => t.id === taskId)

        if (mockTask) {
          // Toggle mock task status
          mockTask.status = mockTask.status === 'pending' ? 'completed' : 'pending'
        } else {
          // Toggle API task
          const updatedTask = await api.toggleTask(taskId)
          const index = apiTasks.value.findIndex(t => t.id === taskId)
          if (index !== -1) {
            apiTasks.value[index] = updatedTask
          }
        }
      } catch (err) {
        console.error('Failed to toggle task:', err)
      }
    }

    onMounted(() => {
      loadTasks()
      if (mq) mq.addEventListener('change', onBreakpointChange)
      window.addEventListener('keydown', onKeydown)
    })

    onUnmounted(() => {
      if (mq) mq.removeEventListener('change', onBreakpointChange)
      window.removeEventListener('keydown', onKeydown)
    })

    return {
      t,
      sidebarOpen,
      sidebarCollapsed,
      toggleSidebar,
      showProfileDetails,
      showTasks,
      tasks,
      addTask,
      deleteTask,
      toggleTask
    }
  }
}
</script>


<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: var(--ds-font);
  font-size: var(--ds-text-base);
  line-height: 1.5;
  background: var(--ds-bg);
  color: var(--ds-text);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.app-shell {
  min-height: 100vh;
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  margin: -1px;
  padding: 0;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

/* ---------- Sidebar ---------- */
.sidebar {
  position: fixed;
  inset: 0 auto 0 0;
  width: var(--ds-sidebar-width);
  display: flex;
  flex-direction: column;
  gap: var(--ds-space-6);
  padding: var(--ds-space-5) var(--ds-space-3);
  background: var(--ds-sidebar-bg);
  border-right: 1px solid var(--ds-border);
  z-index: 40;
}

.sidebar-brand {
  display: flex;
  align-items: center;
  gap: var(--ds-space-3);
  padding: 0 var(--ds-space-2);
  min-height: 36px;
}

.brand-mark {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  flex-shrink: 0;
  background: var(--ds-accent);
  color: var(--ds-text-on-accent);
  border-radius: var(--ds-radius-md);
  font-size: var(--ds-text-base);
  font-weight: 600;
}

.brand-text {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.brand-name {
  font-size: var(--ds-text-base);
  font-weight: 600;
  color: var(--ds-text);
  line-height: 1.2;
}

.brand-sub {
  font-size: var(--ds-text-xs);
  color: var(--ds-text-muted);
}

.sidebar-nav {
  display: flex;
  flex-direction: column;
  gap: var(--ds-space-1);
  flex: 1;
  min-height: 0;
  overflow-y: auto;
}

.nav-item,
.collapse-toggle {
  display: flex;
  align-items: center;
  gap: var(--ds-space-3);
  height: 40px;
  padding: 0 var(--ds-space-3);
  border-radius: var(--ds-radius-md);
  color: var(--ds-text-secondary);
  font-family: inherit;
  font-size: var(--ds-text-sm);
  font-weight: 500;
  text-decoration: none;
  transition: background var(--ds-transition), color var(--ds-transition);
}

.nav-item:hover,
.collapse-toggle:hover {
  background: var(--ds-surface-raised);
  color: var(--ds-text);
}

.nav-item.router-link-exact-active,
.nav-item[aria-current="page"] {
  background: var(--ds-accent-soft);
  color: var(--ds-accent-soft-text);
}

.nav-item:focus-visible,
.collapse-toggle:focus-visible {
  outline: 2px solid var(--ds-focus-ring);
  outline-offset: -2px;
}

.nav-icon {
  width: 20px;
  height: 20px;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.75;
  stroke-linecap: round;
  stroke-linejoin: round;
  flex-shrink: 0;
}

.collapse-toggle {
  width: 100%;
  background: transparent;
  border: none;
  cursor: pointer;
  text-align: left;
}

.collapse-icon {
  transition: transform var(--ds-transition);
}

.sidebar-footer {
  display: flex;
  flex-direction: column;
  gap: var(--ds-space-2);
  padding-top: var(--ds-space-4);
  border-top: 1px solid var(--ds-border);
}

.app-main {
  margin-left: var(--ds-sidebar-width);
  min-width: 0;
}

.main-content {
  width: 100%;
  max-width: var(--ds-content-max);
  margin: 0 auto;
  padding: var(--ds-space-8);
}

.menu-toggle,
.sidebar-backdrop,
.app-topbar {
  display: none;
}

/* ---------- Collapsed rail ---------- */
.sidebar-collapsed .sidebar {
  width: var(--ds-sidebar-width-collapsed);
}

.sidebar-collapsed .app-main {
  margin-left: var(--ds-sidebar-width-collapsed);
}

.sidebar-collapsed .sidebar-brand {
  justify-content: center;
  padding: 0;
}

.sidebar-collapsed .brand-text,
.sidebar-collapsed .nav-label {
  position: absolute;
  width: 1px;
  height: 1px;
  margin: -1px;
  padding: 0;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

.sidebar-collapsed .nav-item,
.sidebar-collapsed .collapse-toggle {
  justify-content: center;
  padding: 0;
}

.sidebar-collapsed .collapse-icon {
  transform: rotate(180deg);
}

@media (prefers-reduced-motion: no-preference) {
  .sidebar {
    transition: width 200ms ease, transform 200ms ease;
  }

  .app-main {
    transition: margin-left 200ms ease;
  }
}

/* ---------- Mobile drawer (always expanded; must stay after rail rules) ---------- */
@media (max-width: 900px) {
  .sidebar,
  .sidebar-collapsed .sidebar {
    top: var(--ds-header-height);
    width: var(--ds-sidebar-width);
    transform: translateX(-100%);
    box-shadow: var(--ds-shadow-lg);
  }

  .sidebar-open .sidebar {
    transform: none;
  }

  .sidebar-open .sidebar-backdrop {
    display: block;
    position: fixed;
    inset: 0;
    background: var(--ds-overlay);
    z-index: 30;
  }

  .app-main,
  .sidebar-collapsed .app-main {
    margin-left: 0;
  }

  .sidebar-collapsed .sidebar-brand {
    justify-content: flex-start;
    padding: 0 var(--ds-space-2);
  }

  .sidebar-collapsed .brand-text,
  .sidebar-collapsed .nav-label {
    position: static;
    width: auto;
    height: auto;
    margin: 0;
    overflow: visible;
    clip: auto;
    white-space: normal;
  }

  .sidebar-collapsed .brand-text {
    overflow: hidden;
  }

  .sidebar-collapsed .nav-item {
    justify-content: flex-start;
    padding: 0 var(--ds-space-3);
  }

  .collapse-toggle,
  .sidebar-collapsed .collapse-toggle {
    display: none;
  }

  .app-topbar {
    display: flex;
    align-items: center;
    gap: var(--ds-space-3);
    height: var(--ds-header-height);
    padding: 0 var(--ds-space-4);
    background: var(--ds-sidebar-bg);
    border-bottom: 1px solid var(--ds-border);
    position: sticky;
    top: 0;
    z-index: 50;
  }

  .topbar-title {
    font-weight: 600;
    color: var(--ds-heading);
  }

  .menu-toggle {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: var(--ds-control-height);
    height: var(--ds-control-height);
    background: none;
    border: 1px solid var(--ds-border-strong);
    border-radius: var(--ds-radius-md);
    color: var(--ds-text);
    cursor: pointer;
  }

  .menu-toggle:hover {
    background: var(--ds-surface-raised);
  }

  .menu-toggle svg {
    fill: none;
    stroke: currentColor;
    stroke-width: 1.75;
  }

  .menu-toggle:focus-visible {
    outline: 2px solid var(--ds-focus-ring);
    outline-offset: 2px;
  }

  .main-content {
    padding: var(--ds-space-4);
  }
}

/* ---------- Page ---------- */
.page-header {
  margin-bottom: var(--ds-space-6);
}

.page-header h2 {
  font-size: var(--ds-text-xl);
  font-weight: 600;
  color: var(--ds-heading);
  margin-bottom: var(--ds-space-1);
  line-height: 1.3;
}

.page-header p {
  color: var(--ds-text-muted);
  font-size: var(--ds-text-sm);
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: var(--ds-space-4);
  margin-bottom: var(--ds-space-6);
}

.stat-card,
.card {
  background: var(--ds-surface);
  border: 1px solid var(--ds-border);
  border-radius: var(--ds-radius-lg);
  padding: var(--ds-space-5);
  box-shadow: var(--ds-shadow-sm);
}

.card {
  margin-bottom: var(--ds-space-5);
}

.stat-card {
  transition: border-color var(--ds-transition), box-shadow var(--ds-transition);
}

.stat-card:hover {
  border-color: var(--ds-border-strong);
  box-shadow: var(--ds-shadow-md);
}

.stat-label {
  font-size: var(--ds-text-sm);
  font-weight: 500;
  color: var(--ds-text-muted);
  margin-bottom: var(--ds-space-2);
}

.stat-value {
  font-size: var(--ds-text-2xl);
  font-weight: 600;
  font-variant-numeric: tabular-nums;
  color: var(--ds-text);
  line-height: 1.2;
}

.stat-card.warning .stat-value { color: var(--ds-warning); }
.stat-card.success .stat-value { color: var(--ds-success); }
.stat-card.danger .stat-value { color: var(--ds-danger); }
.stat-card.info .stat-value { color: var(--ds-info); }

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: var(--ds-space-4);
}

.card-title {
  font-size: var(--ds-text-lg);
  font-weight: 600;
  color: var(--ds-text);
}

/* ---------- Tables ---------- */
.table-container {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
  font-variant-numeric: tabular-nums;
}

thead {
  background: var(--ds-surface-muted);
}

th {
  text-align: left;
  padding: var(--ds-space-3) var(--ds-space-4);
  font-weight: 600;
  color: var(--ds-text-muted);
  font-size: var(--ds-text-xs);
  text-transform: uppercase;
  letter-spacing: 0.04em;
  background: var(--ds-surface-muted);
}

td {
  padding: var(--ds-space-3) var(--ds-space-4);
  border-top: 1px solid var(--ds-border);
  color: var(--ds-text);
  font-size: var(--ds-text-sm);
}

tbody tr:hover {
  background: var(--ds-hover);
}

/* ---------- Badges ---------- */
.badge {
  display: inline-block;
  padding: 2px var(--ds-space-2);
  border: none;
  border-radius: var(--ds-radius-full);
  background: var(--ds-surface-raised);
  color: var(--ds-text-secondary);
  font-size: var(--ds-text-xs);
  font-weight: 500;
  line-height: 1.5;
  white-space: nowrap;
}

.badge.success,
.badge.increasing {
  background: var(--ds-success-soft);
  color: var(--ds-success);
}

.badge.warning,
.badge.medium {
  background: var(--ds-warning-soft);
  color: var(--ds-warning);
}

.badge.danger,
.badge.decreasing,
.badge.high {
  background: var(--ds-danger-soft);
  color: var(--ds-danger);
}

.badge.info,
.badge.stable,
.badge.low {
  background: var(--ds-info-soft);
  color: var(--ds-info);
}

/* ---------- States ---------- */
.loading {
  text-align: center;
  padding: var(--ds-space-10);
  color: var(--ds-text-muted);
  font-size: var(--ds-text-sm);
}

.error {
  background: var(--ds-danger-soft);
  border: 1px solid var(--ds-danger);
  color: var(--ds-danger);
  padding: var(--ds-space-4);
  border-radius: var(--ds-radius-md);
  margin: var(--ds-space-4) 0;
}

/* ---------- Buttons ---------- */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--ds-space-2);
  height: var(--ds-control-height);
  padding: 0 var(--ds-space-4);
  border: 1px solid transparent;
  border-radius: var(--ds-radius-md);
  font-family: var(--ds-font);
  font-size: var(--ds-text-sm);
  font-weight: 500;
  cursor: pointer;
  transition: background var(--ds-transition), border-color var(--ds-transition), box-shadow var(--ds-transition);
}

.btn:focus-visible {
  outline: none;
  box-shadow: var(--ds-ring);
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-primary {
  background: var(--ds-accent);
  color: var(--ds-text-on-accent);
}

.btn-primary:hover:not(:disabled) {
  background: var(--ds-accent-hover);
}

.btn-secondary {
  background: var(--ds-surface);
  border-color: var(--ds-border-strong);
  color: var(--ds-text);
}

.btn-secondary:hover:not(:disabled) {
  background: var(--ds-surface-raised);
}

.btn-danger {
  background: transparent;
  border-color: var(--ds-danger);
  color: var(--ds-danger);
}

.btn-danger:hover:not(:disabled) {
  background: var(--ds-danger-soft);
}
</style>
