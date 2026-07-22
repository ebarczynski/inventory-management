<template>
  <Teleport to="body">
    <Transition name="modal">
      <div v-if="isOpen" class="modal-overlay" @click="close">
        <div class="modal-container tasks-modal-container" @click.stop>
          <div class="modal-header">
            <h3 class="modal-title">{{ t('tasks.title') }}</h3>
            <button class="close-button" @click="close">
              <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
                <path d="M15 5L5 15M5 5L15 15" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </button>
          </div>

          <div class="modal-body">
            <!-- Add Task Form -->
            <div class="task-form">
              <div class="form-row">
                <div class="form-group flex-1">
                  <label for="task-title">{{ t('tasks.taskTitle') }}</label>
                  <input
                    id="task-title"
                    v-model="newTask.title"
                    type="text"
                    :placeholder="t('tasks.taskTitlePlaceholder')"
                    class="task-input"
                    @keyup.enter="handleAddTask"
                  />
                </div>
              </div>

              <div class="form-row">
                <div class="form-group">
                  <label for="task-priority">{{ t('tasks.priority') }}</label>
                  <select
                    id="task-priority"
                    v-model="newTask.priority"
                    class="task-select"
                  >
                    <option value="high">{{ t('priority.high') }}</option>
                    <option value="medium">{{ t('priority.medium') }}</option>
                    <option value="low">{{ t('priority.low') }}</option>
                  </select>
                </div>

                <div class="form-group">
                  <label for="task-due-date">{{ t('tasks.dueDate') }}</label>
                  <input
                    id="task-due-date"
                    v-model="newTask.dueDate"
                    type="date"
                    class="task-input"
                  />
                </div>

                <div class="form-group-btn">
                  <button @click="handleAddTask" class="task-add-btn" :disabled="!newTask.title.trim() || !newTask.dueDate">
                    {{ t('tasks.addTask') }}
                  </button>
                </div>
              </div>
            </div>

            <div class="tasks-divider"></div>

            <!-- Tasks List -->
            <div v-if="sortedTasks.length === 0" class="no-tasks">
              {{ t('tasks.noTasks') }}
            </div>

            <div v-else class="tasks-list">
              <div
                v-for="task in sortedTasks"
                :key="task.id"
                class="task-item"
                :class="[`priority-${task.priority}`, { completed: task.status === 'completed' }]"
              >
                <div class="task-header">
                  <div class="task-check-title">
                    <input
                      type="checkbox"
                      :checked="task.status === 'completed'"
                      @change="$emit('toggle-task', task.id)"
                      class="task-checkbox"
                    />
                    <span class="task-title" @click="$emit('toggle-task', task.id)">{{ task.title }}</span>
                  </div>
                  <button @click="$emit('delete-task', task.id)" class="task-delete-btn" title="Delete task">
                    ×
                  </button>
                </div>

                <div class="task-footer">
                  <span class="priority-badge" :class="task.priority">
                    {{ translatePriority(task.priority) }}
                  </span>
                  <div class="task-due-date">
                    <svg width="14" height="14" viewBox="0 0 14 14" fill="none">
                      <rect x="2" y="3" width="10" height="9" rx="1" stroke="currentColor" stroke-width="1.2"/>
                      <path d="M4.5 1.5V4.5M9.5 1.5V4.5M2 6H12" stroke="currentColor" stroke-width="1.2" stroke-linecap="round"/>
                    </svg>
                    {{ formatDueDate(task.dueDate) }}
                  </div>
                  <span class="status-badge" :class="getStatusClass(task.dueDate, task.status)">
                    {{ getStatusText(task.dueDate, task.status) }}
                  </span>
                </div>
              </div>
            </div>
          </div>

          <div class="modal-footer">
            <button class="btn-secondary" @click="close">{{ t('profileDetails.close') }}</button>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script>
import { ref, computed } from 'vue'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'TasksModal',
  props: {
    isOpen: {
      type: Boolean,
      required: true
    },
    tasks: {
      type: Array,
      default: () => []
    }
  },
  emits: ['close', 'add-task', 'delete-task', 'toggle-task'],
  setup(props, { emit }) {
    const { t, currentLocale } = useI18n()
    const newTask = ref({
      title: '',
      priority: 'medium',
      dueDate: ''
    })

    const sortedTasks = computed(() => {
      // Don't sort - just return tasks in their current order (newest first)
      return [...props.tasks]
    })

    const close = () => {
      emit('close')
    }

    const handleAddTask = () => {
      if (newTask.value.title.trim() && newTask.value.dueDate) {
        emit('add-task', {
          title: newTask.value.title.trim(),
          priority: newTask.value.priority,
          dueDate: newTask.value.dueDate
        })
        newTask.value = {
          title: '',
          priority: 'medium',
          dueDate: ''
        }
      }
    }

    const formatDueDate = (dateString) => {
      const date = new Date(dateString)
      const today = new Date()
      today.setHours(0, 0, 0, 0)
      const dueDate = new Date(date)
      dueDate.setHours(0, 0, 0, 0)

      const diffTime = dueDate - today
      const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24))

      const isJapanese = currentLocale.value === 'ja'

      if (diffDays === 0) return isJapanese ? '今日' : 'today'
      if (diffDays === 1) return isJapanese ? '明日' : 'tomorrow'
      if (diffDays === -1) return isJapanese ? '昨日' : 'yesterday'
      if (diffDays < 0) return isJapanese ? `${Math.abs(diffDays)}日前` : `${Math.abs(diffDays)} days ago`
      if (diffDays < 7) return isJapanese ? `${diffDays}日後` : `in ${diffDays} days`

      const locale = isJapanese ? 'ja-JP' : 'en-US'
      return date.toLocaleDateString(locale, {
        month: 'short',
        day: 'numeric',
        year: date.getFullYear() !== today.getFullYear() ? 'numeric' : undefined
      })
    }

    const getStatusClass = (dueDate, status) => {
      if (status === 'completed') return 'completed'

      const today = new Date()
      today.setHours(0, 0, 0, 0)
      const due = new Date(dueDate)
      due.setHours(0, 0, 0, 0)

      const diffTime = due - today
      const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24))

      if (diffDays < 0) return 'overdue'
      if (diffDays <= 1) return 'urgent'
      return 'upcoming'
    }

    const getStatusText = (dueDate, status) => {
      const isJapanese = currentLocale.value === 'ja'

      if (status === 'completed') return isJapanese ? '完了' : 'Completed'

      const statusClass = getStatusClass(dueDate, status)
      if (statusClass === 'overdue') return isJapanese ? '期限超過' : 'Overdue'
      if (statusClass === 'urgent') return isJapanese ? 'もうすぐ期限' : 'Due Soon'
      return isJapanese ? '予定' : 'Upcoming'
    }

    const translatePriority = (priority) => {
      const priorityMap = {
        'high': t('priority.high'),
        'medium': t('priority.medium'),
        'low': t('priority.low')
      }
      return priorityMap[priority] || priority
    }

    return {
      t,
      newTask,
      sortedTasks,
      close,
      handleAddTask,
      formatDueDate,
      getStatusClass,
      getStatusText,
      translatePriority
    }
  }
}
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  /* Overlay tinted with --dxc-navy-900 (#0a1a35); no rgba() form of a CSS var */
  background: rgba(10, 26, 53, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal-container {
  background: var(--dxc-white);
  border-radius: var(--dxc-radius-md);
  box-shadow: var(--dxc-shadow-lg);
  width: 90%;
  max-width: 700px;
  max-height: 85vh;
  display: flex;
  flex-direction: column;
}

.tasks-modal-container {
  max-width: 900px;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: var(--dxc-space-5) var(--dxc-space-6);
  border-bottom: 2px solid var(--dxc-border);
}

.modal-title {
  font-size: var(--dxc-text-xl);
  font-weight: 600;
  color: var(--dxc-charcoal-900);
  margin: 0;
}

.close-button {
  background: none;
  border: none;
  color: var(--dxc-charcoal-600);
  cursor: pointer;
  padding: var(--dxc-space-2);
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: var(--dxc-radius-sm);
  transition: all 0.2s ease;
}

.close-button:hover {
  background: var(--dxc-bg);
  color: var(--dxc-charcoal-900);
}

.modal-body {
  padding: var(--dxc-space-6);
  overflow-y: auto;
  flex: 1;
}

.modal-footer {
  padding: var(--dxc-space-5) var(--dxc-space-6);
  border-top: 2px solid var(--dxc-border);
  display: flex;
  justify-content: flex-end;
  gap: var(--dxc-space-4);
}

.btn-secondary {
  padding: var(--dxc-space-3) var(--dxc-space-5);
  background: var(--dxc-bg);
  color: var(--dxc-charcoal-600);
  border: none;
  border-radius: var(--dxc-radius-pill);
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-secondary:hover {
  background: var(--dxc-border);
}

/* Task Form */
.task-form {
  background: var(--dxc-bg);
  border-radius: var(--dxc-radius-md);
  padding: var(--dxc-space-5);
  margin-bottom: var(--dxc-space-5);
}

.form-row {
  display: flex;
  gap: var(--dxc-space-4);
  margin-bottom: var(--dxc-space-4);
}

.form-row:last-child {
  margin-bottom: 0;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: var(--dxc-space-2);
  flex: 1;
}

.form-group.flex-1 {
  flex: 1;
}

.form-group-btn {
  display: flex;
  align-items: flex-end;
}

label {
  font-size: var(--dxc-text-sm);
  font-weight: 600;
  color: var(--dxc-charcoal-600);
}

.task-input,
.task-select {
  padding: var(--dxc-space-3);
  border: 2px solid var(--dxc-border);
  border-radius: var(--dxc-radius-md);
  font-size: var(--dxc-text-base);
  transition: border-color 0.2s ease;
  font-family: inherit;
}

.task-input:focus,
.task-select:focus {
  outline: none;
  /* No purple/indigo token in the palette; nearest accent is the electric-blue token */
  border-color: var(--dxc-blue-600);
}

.task-select {
  cursor: pointer;
  background: var(--dxc-white);
}

.task-add-btn {
  padding: var(--dxc-space-3) var(--dxc-space-6);
  /* Original purple gradient (#667eea/#764ba2) replaced with the navy->blue brand gradient */
  background: linear-gradient(135deg, var(--dxc-navy-900) 0%, var(--dxc-blue-600) 100%);
  color: var(--dxc-white);
  border: none;
  border-radius: var(--dxc-radius-pill);
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s ease, opacity 0.2s ease;
  white-space: nowrap;
  height: fit-content;
}

.task-add-btn:hover:not(:disabled) {
  transform: translateY(-2px);
}

.task-add-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.tasks-divider {
  height: 1px;
  background: var(--dxc-border);
  margin: var(--dxc-space-6) 0;
}

.no-tasks {
  text-align: center;
  padding: var(--dxc-space-7);
  color: var(--dxc-charcoal-600);
  font-size: var(--dxc-text-lg);
  font-style: italic;
}

.tasks-list {
  display: flex;
  flex-direction: column;
  gap: var(--dxc-space-3);
}

.task-item {
  background: var(--dxc-white);
  border: 2px solid var(--dxc-border);
  border-radius: var(--dxc-radius-md);
  padding: var(--dxc-space-4) var(--dxc-space-5);
  transition: all 0.2s ease;
}

.task-item:hover {
  border-color: var(--dxc-border);
  box-shadow: var(--dxc-shadow-sm);
}

.task-item.priority-high {
  border-left: 4px solid var(--dxc-danger);
}

.task-item.priority-medium {
  border-left: 4px solid var(--dxc-warning);
}

.task-item.priority-low {
  border-left: 4px solid var(--dxc-info);
}

.task-item.completed {
  opacity: 0.6;
}

.task-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: var(--dxc-space-3);
  gap: var(--dxc-space-4);
}

.task-check-title {
  display: flex;
  align-items: center;
  gap: var(--dxc-space-3);
  flex: 1;
}

.task-checkbox {
  width: 20px;
  height: 20px;
  cursor: pointer;
  accent-color: var(--dxc-blue-600);
  flex-shrink: 0;
}

.task-title {
  flex: 1;
  cursor: pointer;
  user-select: none;
  color: var(--dxc-charcoal-900);
  font-size: var(--dxc-text-base);
  font-weight: 600;
  line-height: 1.4;
}

.task-item.completed .task-title {
  text-decoration: line-through;
  color: var(--dxc-charcoal-600);
}

.task-delete-btn {
  width: 28px;
  height: 28px;
  background: var(--dxc-danger);
  color: var(--dxc-white);
  border: none;
  border-radius: var(--dxc-radius-pill);
  font-size: var(--dxc-text-lg);
  line-height: 1;
  cursor: pointer;
  transition: all 0.2s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0;
  flex-shrink: 0;
}

/* Bespoke lighter/darker red shades collapsed into the single --dxc-danger token */
.task-delete-btn:hover {
  background: var(--dxc-danger);
  transform: scale(1.1);
}

.task-footer {
  display: flex;
  align-items: center;
  gap: var(--dxc-space-4);
}

.priority-badge {
  font-size: var(--dxc-text-xs);
  font-weight: 600;
  text-transform: uppercase;
  padding: var(--dxc-space-1) var(--dxc-space-3);
  border-radius: var(--dxc-radius-md);
  letter-spacing: 0.025em;
}

.priority-badge.high {
  background: var(--dxc-danger-bg);
  color: var(--dxc-danger);
}

.priority-badge.medium {
  background: var(--dxc-warning-bg);
  color: var(--dxc-warning);
}

.priority-badge.low {
  background: var(--dxc-info-bg);
  color: var(--dxc-info);
}

.task-due-date {
  display: flex;
  align-items: center;
  gap: var(--dxc-space-2);
  font-size: var(--dxc-text-xs);
  color: var(--dxc-charcoal-600);
}

.task-due-date svg {
  color: var(--dxc-charcoal-600);
}

.status-badge {
  font-size: var(--dxc-text-xs);
  font-weight: 600;
  padding: var(--dxc-space-1) var(--dxc-space-3);
  border-radius: var(--dxc-radius-md);
  margin-left: auto;
}

.status-badge.overdue {
  background: var(--dxc-danger-bg);
  color: var(--dxc-danger);
}

.status-badge.urgent {
  background: var(--dxc-warning-bg);
  color: var(--dxc-warning);
}

.status-badge.upcoming {
  background: var(--dxc-info-bg);
  color: var(--dxc-info);
}

.status-badge.completed {
  background: var(--dxc-success-bg);
  color: var(--dxc-success);
}

/* Modal transitions */
.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.3s ease;
}

.modal-enter-active .modal-container,
.modal-leave-active .modal-container {
  transition: transform 0.3s ease;
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-from .modal-container,
.modal-leave-to .modal-container {
  transform: scale(0.9);
}
</style>
