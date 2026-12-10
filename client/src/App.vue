<template>
  <div class="app" :class="{ 'sidebar-collapsed': railMode, 'drawer-open': drawerOpen }">
    <!-- Slim top bar, only visible below 900px -->
    <header class="topbar">
      <button
        type="button"
        class="icon-btn"
        :aria-label="t('nav.openMenu')"
        :aria-expanded="drawerOpen"
        aria-controls="app-sidebar"
        @click="toggleDrawer"
      >
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 6h16M4 12h16M4 18h16" /></svg>
      </button>
      <span class="topbar-brand">{{ t('nav.companyName') }}</span>
    </header>

    <div class="sidebar-backdrop" @click="closeDrawer"></div>

    <aside id="app-sidebar" class="sidebar">
      <div class="sidebar-brand">
        <div class="brand-text">
          <h1>{{ t('nav.companyName') }}</h1>
          <span class="subtitle">{{ t('nav.subtitle') }}</span>
        </div>
        <button
          v-if="!isMobile"
          type="button"
          class="icon-btn collapse-btn"
          :aria-label="collapsed ? t('nav.expand') : t('nav.collapse')"
          :title="collapsed ? t('nav.expand') : t('nav.collapse')"
          :aria-expanded="!collapsed"
          @click="toggleCollapsed"
        >
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <!-- chevron flips direction with state -->
            <path :d="collapsed ? 'M9 6l6 6-6 6' : 'M15 6l-6 6 6 6'" />
          </svg>
        </button>
        <button
          v-else
          type="button"
          class="icon-btn"
          :aria-label="t('nav.closeMenu')"
          @click="closeDrawer"
        >
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M6 6l12 12M18 6L6 18" /></svg>
        </button>
      </div>

      <nav class="sidebar-nav" :aria-label="t('nav.mainNavigation')">
        <div v-for="group in navGroups" :key="group.key" class="nav-group">
          <div class="nav-group-label">{{ t(group.label) }}</div>
          <router-link
            v-for="item in group.items"
            :key="item.path"
            :to="item.path"
            class="nav-link"
            :title="railMode ? t(item.label) : null"
          >
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path :d="item.icon" /></svg>
            <span class="nav-text">{{ t(item.label) }}</span>
          </router-link>
        </div>
      </nav>

      <div class="sidebar-footer">
        <LanguageSwitcher :collapsed="railMode" />
        <ProfileMenu
          :collapsed="railMode"
          @show-profile-details="showProfileDetails = true"
          @show-tasks="showTasks = true"
        />
      </div>
    </aside>

    <div class="content-column">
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
import { ref, onMounted, onBeforeUnmount, computed, watch } from 'vue'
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
    const showProfileDetails = ref(false)
    const showTasks = ref(false)
    const apiTasks = ref([])
    const route = useRoute()

    // ---- Sidebar state ----
    const STORAGE_KEY = 'sidebar-collapsed'
    // Same 900px breakpoint as FilterBar.vue and all views' media queries
    const MOBILE_QUERY = '(max-width: 900px)'

    // localStorage can throw (blocked/private mode), so every access is guarded
    const readCollapsed = () => {
      try {
        return localStorage.getItem(STORAGE_KEY) === 'true'
      } catch (e) {
        return false
      }
    }
    const collapsed = ref(readCollapsed())
    // Initialised synchronously so a phone with a stored collapsed flag never paints the desktop rail
    const isMobile = ref(typeof window !== 'undefined' && !!window.matchMedia?.(MOBILE_QUERY).matches)
    const drawerOpen = ref(false)
    // Drawer mode never uses the icon rail, so children only see collapsed on desktop
    const railMode = computed(() => collapsed.value && !isMobile.value)

    const toggleCollapsed = () => {
      collapsed.value = !collapsed.value
      try {
        localStorage.setItem(STORAGE_KEY, String(collapsed.value))
      } catch (e) {
        // ignore: preference simply will not persist
      }
    }
    const closeDrawer = () => { drawerOpen.value = false }
    const toggleDrawer = () => { drawerOpen.value = !drawerOpen.value }

    // Mirror the CSS 900px breakpoint in JS so the collapsed prop and rail mode stay in sync
    let mql = null
    const onMediaChange = (e) => {
      isMobile.value = e.matches
      if (!e.matches) drawerOpen.value = false
    }
    const onKeydown = (e) => {
      if (e.key === 'Escape') drawerOpen.value = false
    }
    onMounted(() => {
      if (typeof window !== 'undefined' && window.matchMedia) {
        mql = window.matchMedia(MOBILE_QUERY)
        isMobile.value = mql.matches
        mql.addEventListener('change', onMediaChange)
      }
      window.addEventListener('keydown', onKeydown)
    })
    onBeforeUnmount(() => {
      if (mql) mql.removeEventListener('change', onMediaChange)
      window.removeEventListener('keydown', onKeydown)
    })

    // Close the drawer after navigating
    watch(() => route.path, closeDrawer)

    // Nav structure. Icons are 24x24 stroke paths; keys are route paths.
    const navGroups = [
      {
        key: 'operations',
        label: 'nav.groupOperations',
        items: [
          { path: '/', label: 'nav.overview', icon: 'M3 3h7v9H3zM14 3h7v5h-7zM14 12h7v9h-7zM3 16h7v5H3z' },
          { path: '/inventory', label: 'nav.inventory', icon: 'M21 8l-9-5-9 5 9 5 9-5zM3 8v8l9 5 9-5V8M12 13v8' },
          { path: '/orders', label: 'nav.orders', icon: 'M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 012-2h2a2 2 0 012 2v0a2 2 0 01-2 2h-2a2 2 0 01-2-2zM9 12h6M9 16h4' },
          { path: '/demand', label: 'nav.demandForecast', icon: 'M3 17l6-6 4 4 8-8M15 7h6v6' }
        ]
      },
      {
        key: 'finance',
        label: 'nav.groupFinance',
        items: [
          { path: '/spending', label: 'nav.finance', icon: 'M12 2v20M17 6H9.5a3.5 3.5 0 000 7h5a3.5 3.5 0 010 7H6' },
          { path: '/reports', label: 'nav.reports', icon: 'M14 3H7a2 2 0 00-2 2v14a2 2 0 002 2h10a2 2 0 002-2V8zM14 3v5h5M9 13h6M9 17h6' }
        ]
      }
    ]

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

    onMounted(loadTasks)

    return {
      t,
      collapsed,
      railMode,
      isMobile,
      drawerOpen,
      toggleCollapsed,
      closeDrawer,
      toggleDrawer,
      navGroups,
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
/*
 * Design tokens
 * - --color-*: slate palette + blue primary; success/warning/danger for status
 * - --space-*: 4px-based spacing scale
 * - --radius-*, --shadow-*: two shadow levels only
 * - --sidebar-width(-collapsed): layout widths; --topbar-height is 0 on desktop
 *   and 56px below 900px (FilterBar uses it as its sticky offset)
 * z-index layers: FilterBar 90 < topbar 180 < backdrop 190 < sidebar 200 < modals 1000/2000
 */
:root {
  --color-text: #0f172a;
  --color-text-secondary: #334155;
  --color-muted: #64748b;
  --color-border: #e2e8f0;
  --color-bg: #f8fafc;
  --color-surface: #ffffff;
  --color-surface-muted: #f1f5f9;
  --color-primary: #2563eb;
  --color-primary-hover: #1d4ed8;
  --color-primary-soft: #eff6ff;
  --color-primary-light: #3b82f6;
  --color-success: #16a34a;
  --color-warning: #ca8a04;
  --color-danger: #ef4444;

  --space-1: .25rem;
  --space-2: .5rem;
  --space-3: .75rem;
  --space-4: 1rem;
  --space-5: 1.25rem;
  --space-6: 1.5rem;
  --space-8: 2rem;

  --radius-sm: 6px;
  --radius-md: 8px;
  --radius-lg: 12px;

  --shadow-sm: 0 1px 2px rgba(15, 23, 42, .06);
  --shadow-md: 0 4px 12px rgba(15, 23, 42, .08);

  --sidebar-width: 256px;
  --sidebar-width-collapsed: 72px;
  --topbar-height: 0px;
  --transition: 150ms ease;
}

@media (max-width: 900px) {
  :root {
    --topbar-height: 56px;
  }
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  background: var(--color-bg);
  color: var(--color-text);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* ---------- Layout ---------- */
.app {
  display: grid;
  grid-template-columns: var(--sidebar-width) minmax(0, 1fr);
  min-height: 100vh;
  transition: grid-template-columns var(--transition);
}

.app.sidebar-collapsed {
  grid-template-columns: var(--sidebar-width-collapsed) minmax(0, 1fr);
}

.content-column {
  min-width: 0; /* lets tables and SVG charts shrink instead of widening the page */
}

.main-content {
  max-width: 1600px;
  width: 100%;
  margin: 0 auto;
  padding: var(--space-6) var(--space-8);
}

/* ---------- Sidebar ---------- */
.sidebar {
  position: sticky;
  top: 0;
  align-self: start; /* required for sticky inside a grid */
  height: 100vh;
  z-index: 200;
  display: flex;
  flex-direction: column;
  background: var(--color-surface);
  border-right: 1px solid var(--color-border);
}

.sidebar-brand {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-2);
  padding: var(--space-5) var(--space-4);
  border-bottom: 1px solid var(--color-border);
  min-height: 72px;
}

.brand-text {
  min-width: 0;
}

.brand-text h1 {
  font-size: 1.125rem;
  font-weight: 700;
  color: var(--color-text);
  letter-spacing: -0.025em;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.subtitle {
  display: block;
  font-size: 0.75rem;
  color: var(--color-muted);
  margin-top: 2px;
}

.icon-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  width: 36px;
  height: 36px;
  border: 1px solid transparent;
  border-radius: var(--radius-md);
  background: transparent;
  color: var(--color-muted);
  cursor: pointer;
  transition: background var(--transition), color var(--transition);
}

.icon-btn:hover {
  background: var(--color-surface-muted);
  color: var(--color-text);
}

.icon-btn:focus-visible,
.nav-link:focus-visible {
  outline: 2px solid var(--color-primary-light);
  outline-offset: 2px;
}

.sidebar-nav {
  flex: 1;
  overflow-y: auto;
  padding: var(--space-4) var(--space-3);
}

.nav-group + .nav-group {
  margin-top: var(--space-5);
}

.nav-group-label {
  padding: 0 var(--space-3);
  margin-bottom: var(--space-2);
  font-size: 0.6875rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--color-muted);
  white-space: nowrap;
}

.nav-link {
  position: relative;
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-2) var(--space-3);
  margin-bottom: 2px;
  border-radius: var(--radius-md);
  color: var(--color-text-secondary);
  text-decoration: none;
  font-size: 0.875rem;
  font-weight: 500;
  transition: background var(--transition), color var(--transition);
}

.nav-link svg {
  flex-shrink: 0;
}

.nav-text {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.nav-link:hover {
  background: var(--color-surface-muted);
  color: var(--color-text);
}

/* Active state comes from router-link's built-in class */
.nav-link.router-link-exact-active {
  background: var(--color-primary-soft);
  color: var(--color-primary);
}

.nav-link.router-link-exact-active::before {
  content: '';
  position: absolute;
  left: 0;
  top: 6px;
  bottom: 6px;
  width: 3px;
  border-radius: 0 3px 3px 0;
  background: var(--color-primary);
}

/* Footer must not clip: language/profile dropdowns open upward past its edge */
.sidebar-footer {
  overflow: visible;
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
  padding: var(--space-3);
  border-top: 1px solid var(--color-border);
}

/* Collapsed icon rail (desktop only; class is never set in drawer mode) */
.sidebar-collapsed .sidebar-brand {
  flex-direction: column;
  justify-content: center;
  padding: var(--space-3) 0;
}

.sidebar-collapsed .brand-text,
.sidebar-collapsed .nav-text,
.sidebar-collapsed .nav-group-label {
  display: none;
}

.sidebar-collapsed .sidebar-nav {
  padding: var(--space-4) var(--space-2);
}

.sidebar-collapsed .nav-group + .nav-group {
  margin-top: var(--space-3);
  padding-top: var(--space-3);
  border-top: 1px solid var(--color-border);
}

.sidebar-collapsed .nav-link {
  justify-content: center;
  padding: var(--space-3) 0;
}

.sidebar-collapsed .sidebar-footer {
  align-items: center;
}

/* Top bar and backdrop are mobile-only */
.topbar,
.sidebar-backdrop {
  display: none;
}

@media (max-width: 900px) {
  .app,
  .app.sidebar-collapsed {
    grid-template-columns: minmax(0, 1fr);
  }

  .topbar {
    display: flex;
    align-items: center;
    gap: var(--space-3);
    position: sticky;
    top: 0;
    z-index: 180;
    grid-column: 1;
    height: var(--topbar-height);
    padding: 0 var(--space-3);
    background: var(--color-surface);
    border-bottom: 1px solid var(--color-border);
  }

  .topbar-brand {
    font-weight: 700;
    font-size: 1rem;
    color: var(--color-text);
    letter-spacing: -0.025em;
  }

  /* Drawer: taken out of the grid flow and slid in from the left */
  .sidebar {
    position: fixed;
    top: 0;
    left: 0;
    bottom: 0;
    width: var(--sidebar-width);
    max-width: 85vw;
    transform: translateX(-100%);
    visibility: hidden; /* keeps closed drawer links out of the tab order */
    transition: transform 200ms ease, visibility 200ms;
    box-shadow: var(--shadow-md);
  }

  .drawer-open .sidebar {
    transform: translateX(0);
    visibility: visible;
  }

  .sidebar-backdrop {
    display: block;
    position: fixed;
    inset: 0;
    z-index: 190;
    background: rgba(15, 23, 42, 0.4);
    opacity: 0;
    pointer-events: none;
    transition: opacity 200ms ease;
  }

  .drawer-open .sidebar-backdrop {
    opacity: 1;
    pointer-events: auto;
  }

  .content-column {
    grid-column: 1;
  }

  .main-content {
    padding: var(--space-4);
  }
}

/* ---------- Shared components ---------- */
.page-header {
  margin-bottom: var(--space-6);
}

.page-header h2 {
  font-size: 1.75rem;
  font-weight: 700;
  color: var(--color-text);
  margin-bottom: 0.375rem;
  letter-spacing: -0.025em;
}

.page-header p {
  color: var(--color-muted);
  font-size: 0.938rem;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: var(--space-5);
  margin-bottom: var(--space-6);
}

.stat-card {
  background: var(--color-surface);
  padding: var(--space-5);
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-sm);
  transition: box-shadow var(--transition), border-color var(--transition);
}

.stat-card:hover {
  border-color: #cbd5e1;
  box-shadow: var(--shadow-md);
}

.stat-label {
  color: var(--color-muted);
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: var(--space-2);
}

.stat-value {
  font-size: 2rem;
  font-weight: 700;
  color: var(--color-text);
  letter-spacing: -0.025em;
}

.stat-card.warning .stat-value {
  color: #ea580c;
}

.stat-card.success .stat-value {
  color: #059669;
}

.stat-card.danger .stat-value {
  color: #dc2626;
}

.stat-card.info .stat-value {
  color: var(--color-primary);
}

.card {
  background: var(--color-surface);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-sm);
  margin-bottom: var(--space-5);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: var(--space-4);
  padding-bottom: var(--space-4);
  border-bottom: 1px solid var(--color-border);
}

.card-title {
  font-size: 1.0625rem;
  font-weight: 700;
  color: var(--color-text);
  letter-spacing: -0.025em;
}

.table-container {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background: var(--color-surface-muted);
  border-top: 1px solid var(--color-border);
  border-bottom: 1px solid var(--color-border);
}

th {
  text-align: left;
  padding: var(--space-2) var(--space-3);
  font-weight: 600;
  color: var(--color-muted);
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

td {
  padding: var(--space-3);
  border-top: 1px solid var(--color-surface-muted);
  color: var(--color-text-secondary);
  font-size: 0.875rem;
}

tbody tr {
  transition: background-color var(--transition);
}

tbody tr:hover {
  background: var(--color-surface-muted);
}

.badge {
  display: inline-block;
  padding: 0.25rem 0.625rem;
  border-radius: var(--radius-sm);
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}

.badge.success,
.badge.increasing {
  background: #dcfce7;
  color: #166534;
}

.badge.warning,
.badge.medium {
  background: #fef3c7;
  color: #92400e;
}

.badge.danger,
.badge.decreasing,
.badge.high {
  background: #fee2e2;
  color: #991b1b;
}

.badge.info,
.badge.low {
  background: #dbeafe;
  color: #1e40af;
}

.badge.stable {
  background: #e0e7ff;
  color: #3730a3;
}

.loading {
  text-align: center;
  padding: 3rem;
  color: var(--color-muted);
  font-size: 0.938rem;
}

.error {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #991b1b;
  padding: var(--space-4);
  border-radius: var(--radius-md);
  margin: var(--space-4) 0;
  font-size: 0.938rem;
}
</style>
