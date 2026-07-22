<template>
  <div class="app">
    <Sidebar
      @show-profile-details="showProfileDetails = true"
      @show-tasks="showTasks = true"
    />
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
import { ref, onMounted, computed } from 'vue'
import { api } from './api'
import { useAuth } from './composables/useAuth'
import FilterBar from './components/FilterBar.vue'
import ProfileDetailsModal from './components/ProfileDetailsModal.vue'
import TasksModal from './components/TasksModal.vue'
import Sidebar from './components/Sidebar.vue'

export default {
  name: 'App',
  components: {
    FilterBar,
    ProfileDetailsModal,
    TasksModal,
    Sidebar
  },
  setup() {
    const { currentUser } = useAuth()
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

    onMounted(loadTasks)

    return {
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
  font-family: var(--dxc-font-sans);
  background: var(--dxc-bg);
  color: var(--dxc-charcoal-900);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Two-column shell: fixed-width Sidebar (own width via --dxc-sidebar-width)
   + a content column filling the rest, both full viewport height. */
.app {
  display: flex;
  flex-direction: row;
  min-height: 100vh;
}

.content-column {
  flex: 1;
  /* min-width: 0 overrides the flex item's default min-width:auto, so wide
     tables/charts inside can shrink/scroll instead of pushing past the sidebar. */
  min-width: 0;
  display: flex;
  flex-direction: column;
}

.main-content {
  flex: 1;
  max-width: 1600px;
  width: 100%;
  margin: 0 auto;
  padding: 1.5rem 2rem;
}

.page-header {
  margin-bottom: var(--dxc-space-5);
}

.page-header h2 {
  font-size: var(--dxc-text-2xl);
  font-weight: 700;
  color: var(--dxc-charcoal-900);
  margin-bottom: var(--dxc-space-2);
  letter-spacing: -0.025em;
}

.page-header p {
  color: var(--dxc-charcoal-600);
  font-size: var(--dxc-text-sm);
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--dxc-space-5);
  margin-bottom: var(--dxc-space-5);
}

.stat-card {
  background: var(--dxc-white);
  padding: var(--dxc-space-5);
  border-radius: var(--dxc-radius-md);
  border: 1px solid var(--dxc-border);
  transition: all 0.2s ease;
}

.stat-card:hover {
  border-color: var(--dxc-border);
  box-shadow: var(--dxc-shadow-md);
}

.stat-label {
  color: var(--dxc-charcoal-600);
  font-size: var(--dxc-text-sm);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: var(--dxc-space-3);
}

.stat-value {
  font-size: var(--dxc-text-3xl);
  font-weight: 700;
  color: var(--dxc-charcoal-900);
  letter-spacing: -0.025em;
}

.stat-card.warning .stat-value {
  color: var(--dxc-warning);
}

.stat-card.success .stat-value {
  color: var(--dxc-success);
}

.stat-card.danger .stat-value {
  color: var(--dxc-danger);
}

.stat-card.info .stat-value {
  color: var(--dxc-info);
}

.card {
  background: var(--dxc-white);
  border-radius: var(--dxc-radius-md);
  padding: var(--dxc-space-5);
  border: 1px solid var(--dxc-border);
  margin-bottom: var(--dxc-space-5);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: var(--dxc-space-4);
  padding-bottom: var(--dxc-space-3);
  border-bottom: 1px solid var(--dxc-border);
}

.card-title {
  font-size: var(--dxc-text-lg);
  font-weight: 700;
  color: var(--dxc-charcoal-900);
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
  background: var(--dxc-bg);
  border-top: 1px solid var(--dxc-border);
  border-bottom: 1px solid var(--dxc-border);
}

th {
  text-align: left;
  padding: var(--dxc-space-2) var(--dxc-space-3);
  font-weight: 600;
  color: var(--dxc-charcoal-600);
  font-size: var(--dxc-text-xs);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

td {
  padding: var(--dxc-space-2) var(--dxc-space-3);
  border-top: 1px solid var(--dxc-border);
  color: var(--dxc-charcoal-600);
  font-size: var(--dxc-text-sm);
}

tbody tr {
  transition: background-color 0.15s ease;
}

tbody tr:hover {
  background: var(--dxc-bg);
}

.badge {
  display: inline-block;
  padding: var(--dxc-space-1) var(--dxc-space-3);
  border-radius: var(--dxc-radius-sm);
  font-size: var(--dxc-text-xs);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}

.badge.success {
  background: var(--dxc-success-bg);
  color: var(--dxc-success);
}

.badge.warning {
  background: var(--dxc-warning-bg);
  color: var(--dxc-warning);
}

.badge.danger {
  background: var(--dxc-danger-bg);
  color: var(--dxc-danger);
}

.badge.info {
  background: var(--dxc-info-bg);
  color: var(--dxc-info);
}

.badge.increasing {
  background: var(--dxc-success-bg);
  color: var(--dxc-success);
}

.badge.decreasing {
  background: var(--dxc-danger-bg);
  color: var(--dxc-danger);
}

/* "stable" collapsed into the info semantic per design-token mapping */
.badge.stable {
  background: var(--dxc-info-bg);
  color: var(--dxc-info);
}

.badge.high {
  background: var(--dxc-danger-bg);
  color: var(--dxc-danger);
}

.badge.medium {
  background: var(--dxc-warning-bg);
  color: var(--dxc-warning);
}

.badge.low {
  background: var(--dxc-info-bg);
  color: var(--dxc-info);
}

.loading {
  text-align: center;
  padding: var(--dxc-space-7);
  color: var(--dxc-charcoal-600);
  font-size: var(--dxc-text-sm);
}

.error {
  background: var(--dxc-danger-bg);
  border: 1px solid var(--dxc-danger);
  color: var(--dxc-danger);
  padding: var(--dxc-space-4);
  border-radius: var(--dxc-radius-md);
  margin: var(--dxc-space-4) 0;
  font-size: var(--dxc-text-sm);
}
</style>
