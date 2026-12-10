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
  right: 0;
  bottom: 0;
  background: var(--ds-overlay);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  padding: var(--ds-space-4);
  font-family: var(--ds-font);
}

.modal-container {
  background: var(--ds-surface);
  border: 1px solid var(--ds-border);
  border-radius: var(--ds-radius-lg);
  box-shadow: var(--ds-shadow-lg);
  color: var(--ds-text);
  width: 100%;
  max-height: 90vh;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: var(--ds-space-5) var(--ds-space-6);
  border-bottom: 1px solid var(--ds-border);
}

.modal-title {
  margin: 0;
  font-size: var(--ds-text-lg);
  font-weight: 600;
  color: var(--ds-heading);
}

.close-button {
  background: transparent;
  border: none;
  color: var(--ds-text-muted);
  cursor: pointer;
  width: 32px;
  height: 32px;
  padding: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: var(--ds-radius-md);
  transition: background var(--ds-transition), color var(--ds-transition);
}

.close-button:hover {
  background: var(--ds-surface-raised);
  color: var(--ds-text);
}

.close-button:focus-visible {
  outline: none;
  box-shadow: var(--ds-ring);
}

.modal-body {
  flex: 1;
  overflow-y: auto;
  padding: var(--ds-space-6);
}

.modal-footer {
  padding: var(--ds-space-4) var(--ds-space-6);
  border-top: 1px solid var(--ds-border);
  background: var(--ds-surface-muted);
  display: flex;
  justify-content: flex-end;
  gap: var(--ds-space-3);
}

.btn-secondary {
  height: var(--ds-control-height);
  padding: 0 var(--ds-space-4);
  background: var(--ds-surface);
  border: 1px solid var(--ds-border-strong);
  border-radius: var(--ds-radius-md);
  color: var(--ds-text);
  font-family: var(--ds-font);
  font-weight: 500;
  font-size: var(--ds-text-sm);
  cursor: pointer;
  transition: background var(--ds-transition), box-shadow var(--ds-transition);
}

.btn-secondary:hover {
  background: var(--ds-surface-raised);
}

.btn-secondary:focus-visible {
  outline: none;
  box-shadow: var(--ds-ring);
}

/* Modal transition animations */
@media (prefers-reduced-motion: no-preference) {
  .modal-enter-active,
  .modal-leave-active {
    transition: opacity 0.2s ease;
  }

  .modal-enter-active .modal-container,
  .modal-leave-active .modal-container {
    transition: transform 0.2s ease;
  }
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-from .modal-container,
.modal-leave-to .modal-container {
  transform: scale(0.98);
}

.modal-container { max-width: 700px; }

.modal-overlay { z-index: 1000; }

.modal-container {
  width: 90%;
  max-width: 700px;
  max-height: 85vh;
}

.tasks-modal-container {
  max-width: 900px;
}

/* Task Form */
.task-form {
  background: var(--ds-surface-muted);
  border: 1px solid var(--ds-border);
  border-radius: var(--ds-radius-md);
  padding: var(--ds-space-4);
  margin-bottom: var(--ds-space-6);
}

.form-row {
  display: flex;
  gap: var(--ds-space-4);
  margin-bottom: var(--ds-space-4);
}

.form-row:last-child {
  margin-bottom: 0;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: var(--ds-space-1);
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
  font-size: var(--ds-text-xs);
  font-weight: 500;
  color: var(--ds-text-muted);
}

.task-input,
.task-select {
  height: var(--ds-control-height);
  padding: 0 var(--ds-space-3);
  background: var(--ds-surface);
  color: var(--ds-text);
  border: 1px solid var(--ds-border-strong);
  border-radius: var(--ds-radius-md);
  font-size: var(--ds-text-sm);
  transition: border-color var(--ds-transition), box-shadow var(--ds-transition);
  font-family: var(--ds-font);
}

.task-input:focus,
.task-select:focus {
  outline: none;
  border-color: var(--ds-accent);
  box-shadow: var(--ds-ring);
}

.task-select {
  cursor: pointer;
}

.task-add-btn {
  height: var(--ds-control-height);
  padding: 0 var(--ds-space-4);
  background: var(--ds-accent);
  color: var(--ds-text-on-accent);
  border: 1px solid var(--ds-accent);
  border-radius: var(--ds-radius-md);
  font-family: var(--ds-font);
  font-size: var(--ds-text-sm);
  font-weight: 500;
  cursor: pointer;
  transition: background var(--ds-transition), box-shadow var(--ds-transition);
  white-space: nowrap;
}

.task-add-btn:hover:not(:disabled) {
  background: var(--ds-accent-hover);
  border-color: var(--ds-accent-hover);
}

.task-add-btn:focus-visible {
  outline: none;
  box-shadow: var(--ds-ring);
}

.task-add-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.tasks-divider {
  height: 1px;
  background: var(--ds-border);
  margin: var(--ds-space-6) 0;
}

.no-tasks {
  text-align: center;
  padding: var(--ds-space-10);
  color: var(--ds-text-muted);
  font-size: var(--ds-text-sm);
}

.tasks-list {
  display: flex;
  flex-direction: column;
  gap: var(--ds-space-3);
}

.task-item {
  background: var(--ds-surface);
  border: 1px solid var(--ds-border);
  border-radius: var(--ds-radius-md);
  padding: var(--ds-space-4);
  transition: background var(--ds-transition);
}

.task-item:hover {
  background: var(--ds-surface-muted);
}

.task-item.priority-high { border-left: 4px solid var(--ds-danger); }
.task-item.priority-medium { border-left: 4px solid var(--ds-warning); }
.task-item.priority-low { border-left: 4px solid var(--ds-info); }

.task-item.completed {
  opacity: 0.7;
}

.task-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: var(--ds-space-3);
  gap: var(--ds-space-4);
}

.task-check-title {
  display: flex;
  align-items: center;
  gap: var(--ds-space-3);
  flex: 1;
}

.task-checkbox {
  width: 16px;
  height: 16px;
  cursor: pointer;
  accent-color: var(--ds-accent);
  flex-shrink: 0;
}

.task-title {
  flex: 1;
  cursor: pointer;
  user-select: none;
  color: var(--ds-text);
  font-size: var(--ds-text-sm);
  font-weight: 600;
  line-height: 1.4;
}

.task-item.completed .task-title {
  text-decoration: line-through;
  color: var(--ds-text-muted);
}

.task-delete-btn {
  width: 32px;
  height: 32px;
  background: transparent;
  color: var(--ds-danger);
  border: 1px solid var(--ds-danger);
  border-radius: var(--ds-radius-md);
  font-size: var(--ds-text-lg);
  line-height: 1;
  cursor: pointer;
  transition: background var(--ds-transition);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0;
  flex-shrink: 0;
}

.task-delete-btn:hover {
  background: var(--ds-danger-soft);
}

.task-delete-btn:focus-visible {
  outline: none;
  box-shadow: var(--ds-ring);
}

.task-footer {
  display: flex;
  align-items: center;
  gap: var(--ds-space-4);
}

.priority-badge,
.status-badge {
  display: inline-block;
  font-size: var(--ds-text-xs);
  font-weight: 500;
  line-height: 1.5;
  padding: 2px var(--ds-space-2);
  border: none;
  border-radius: var(--ds-radius-full);
  white-space: nowrap;
}

.priority-badge.high { background: var(--ds-danger-soft); color: var(--ds-danger); }
.priority-badge.medium { background: var(--ds-warning-soft); color: var(--ds-warning); }
.priority-badge.low { background: var(--ds-info-soft); color: var(--ds-info); }

.task-due-date {
  display: flex;
  align-items: center;
  gap: var(--ds-space-2);
  font-size: var(--ds-text-xs);
  font-variant-numeric: tabular-nums;
  color: var(--ds-text-muted);
}

.task-due-date svg {
  color: var(--ds-text-muted);
}

.status-badge {
  margin-left: auto;
}

.status-badge.overdue { background: var(--ds-danger-soft); color: var(--ds-danger); }
.status-badge.urgent { background: var(--ds-warning-soft); color: var(--ds-warning); }
.status-badge.upcoming { background: var(--ds-info-soft); color: var(--ds-info); }
.status-badge.completed { background: var(--ds-success-soft); color: var(--ds-success); }
</style>
