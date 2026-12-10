<template>
  <div class="profile-menu" :class="{ collapsed }">
    <button
      class="profile-button"
      :title="collapsed ? currentUser.name : undefined"
      :aria-label="collapsed ? currentUser.name : undefined"
      @click="toggleDropdown"
      @blur="handleBlur"
    >
      <div class="avatar">
        {{ getInitials(currentUser.name) }}
      </div>
      <span class="profile-name">{{ currentUser.name }}</span>
      <svg
        class="chevron"
        :class="{ 'chevron-open': isDropdownOpen }"
        width="16"
        height="16"
        viewBox="0 0 16 16"
        fill="none"
      >
        <path d="M4 6L8 10L12 6" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
      </svg>
    </button>

    <div v-if="isDropdownOpen" class="dropdown-menu">
      <div class="dropdown-header">
        <div class="avatar-large">
          {{ getInitials(currentUser.name) }}
        </div>
        <div class="user-info">
          <div class="user-name">{{ currentUser.name }}</div>
          <div class="user-email">{{ currentUser.email }}</div>
        </div>
      </div>

      <div class="dropdown-divider"></div>

      <button
        class="dropdown-item"
        @mousedown.prevent="showProfileDetails"
      >
        <svg width="18" height="18" viewBox="0 0 18 18" fill="none">
          <path d="M9 9C10.6569 9 12 7.65685 12 6C12 4.34315 10.6569 3 9 3C7.34315 3 6 4.34315 6 6C6 7.65685 7.34315 9 9 9Z" stroke="currentColor" stroke-width="1.5"/>
          <path d="M15 15C15 12.7909 12.3137 11 9 11C5.68629 11 3 12.7909 3 15" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
        </svg>
        {{ t('profile.profileDetails') }}
      </button>

      <button
        class="dropdown-item"
        @mousedown.prevent="showTasks"
      >
        <svg width="18" height="18" viewBox="0 0 18 18" fill="none">
          <path d="M15 3H3C2.44772 3 2 3.44772 2 4V14C2 14.5523 2.44772 15 3 15H15C15.5523 15 16 14.5523 16 14V4C16 3.44772 15.5523 3 15 3Z" stroke="currentColor" stroke-width="1.5"/>
          <path d="M6 7L8 9L12 5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
        {{ t('profile.myTasks') }}
        <span v-if="pendingTaskCount > 0" class="task-badge">{{ pendingTaskCount }}</span>
      </button>

      <div class="dropdown-divider"></div>

      <button
        class="dropdown-item logout"
        @mousedown.prevent="handleLogout"
      >
        <svg width="18" height="18" viewBox="0 0 18 18" fill="none">
          <path d="M7 15H4C3.44772 15 3 14.5523 3 14V4C3 3.44772 3.44772 3 4 3H7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
          <path d="M11 12L15 9M15 9L11 6M15 9H7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
        {{ t('profile.logout') }}
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useAuth } from '../composables/useAuth'
import { useI18n } from '../composables/useI18n'

const { currentUser, logout, getInitials } = useAuth()
const { t } = useI18n()

defineProps({
  collapsed: { type: Boolean, default: false }
})

const isDropdownOpen = ref(false)
const emit = defineEmits(['show-profile-details', 'show-tasks'])

const pendingTaskCount = computed(() => {
  return currentUser.value.tasks.filter(task => task.status === 'pending').length
})

const toggleDropdown = () => {
  isDropdownOpen.value = !isDropdownOpen.value
}

const handleBlur = () => {
  // Delay to allow mousedown events on dropdown items to fire first
  setTimeout(() => {
    isDropdownOpen.value = false
  }, 200)
}

const showProfileDetails = () => {
  isDropdownOpen.value = false
  emit('show-profile-details')
}

const showTasks = () => {
  isDropdownOpen.value = false
  emit('show-tasks')
}

const handleLogout = () => {
  isDropdownOpen.value = false
  logout()
}
</script>

<style scoped>
.profile-menu {
  position: relative;
}

.profile-button {
  width: 100%;
  display: flex;
  align-items: center;
  gap: var(--ds-space-3);
  height: 40px;
  padding: 0 var(--ds-space-2);
  background: transparent;
  border: none;
  border-radius: var(--ds-radius-md);
  color: var(--ds-text-secondary);
  cursor: pointer;
  font-family: inherit;
  font-size: var(--ds-text-sm);
  font-weight: 500;
  text-align: left;
  transition: background var(--ds-transition);
}

.profile-button:hover {
  background: var(--ds-surface-raised);
}

.profile-button:focus-visible,
.dropdown-item:focus-visible {
  outline: 2px solid var(--ds-focus-ring);
  outline-offset: -2px;
}

.collapsed .profile-button {
  justify-content: center;
  padding: 0;
}

.avatar,
.avatar-large {
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--ds-accent-soft);
  border-radius: var(--ds-radius-md);
  color: var(--ds-accent-soft-text);
  font-weight: 600;
  flex-shrink: 0;
}

.avatar {
  width: 32px;
  height: 32px;
  font-size: var(--ds-text-xs);
}

.avatar-large {
  width: 40px;
  height: 40px;
  font-size: var(--ds-text-sm);
}

.profile-name {
  flex: 1;
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  color: var(--ds-text);
}

.chevron {
  color: var(--ds-text-muted);
  flex-shrink: 0;
  transform: rotate(180deg);
}

.chevron-open {
  transform: none;
}

.dropdown-menu {
  position: absolute;
  bottom: calc(100% + 8px);
  left: 0;
  right: 0;
  background: var(--ds-surface);
  border: 1px solid var(--ds-border);
  border-radius: var(--ds-radius-lg);
  box-shadow: var(--ds-shadow-lg);
  z-index: 1000;
  overflow: hidden;
}

.collapsed .dropdown-menu {
  left: calc(100% + 8px);
  right: auto;
  bottom: 0;
  min-width: 240px;
}


.collapsed .profile-name {
  position: absolute;
  width: 1px;
  height: 1px;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
}

.collapsed .chevron {
  position: absolute;
  width: 1px;
  height: 1px;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
}

@media (max-width: 900px) {
  .collapsed .profile-name {
    position: static;
    width: auto;
    height: auto;
    margin: 0;
    overflow: visible;
    clip: auto;
  }

  .collapsed .chevron {
    position: static;
    width: auto;
    height: auto;
    margin: 0;
    overflow: visible;
    clip: auto;
  }

  .collapsed .dropdown-menu {
    bottom: calc(100% + 8px);
    left: 0;
    right: 0;
    min-width: 0;
  }

  .collapsed .profile-button {
    justify-content: flex-start;
    padding: 0 var(--ds-space-2);
  }
}

.dropdown-header {
  padding: var(--ds-space-4);
  display: flex;
  gap: var(--ds-space-3);
  align-items: center;
  background: var(--ds-surface-muted);
}

.user-info {
  flex: 1;
  min-width: 0;
}

.user-name {
  font-weight: 600;
  color: var(--ds-text);
  font-size: var(--ds-text-sm);
}

.user-email {
  font-size: var(--ds-text-xs);
  color: var(--ds-text-muted);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.dropdown-divider {
  height: 1px;
  background: var(--ds-border);
  margin: var(--ds-space-1) 0;
}

.dropdown-item {
  width: 100%;
  display: flex;
  align-items: center;
  gap: var(--ds-space-3);
  padding: var(--ds-space-3) var(--ds-space-4);
  background: none;
  border: none;
  text-align: left;
  cursor: pointer;
  transition: background var(--ds-transition);
  font-family: inherit;
  font-size: var(--ds-text-sm);
  font-weight: 500;
  color: var(--ds-text-secondary);
}

.dropdown-item:hover {
  background: var(--ds-surface-raised);
  color: var(--ds-text);
}

.dropdown-item svg {
  color: var(--ds-text-muted);
  flex-shrink: 0;
}

.dropdown-item.logout,
.dropdown-item.logout svg {
  color: var(--ds-danger);
}

.dropdown-item.logout:hover {
  background: var(--ds-danger-soft);
}

.task-badge {
  margin-left: auto;
  background: var(--ds-accent-soft);
  color: var(--ds-accent-soft-text);
  font-size: var(--ds-text-xs);
  font-weight: 500;
  padding: 0 var(--ds-space-2);
  border-radius: var(--ds-radius-full);
  min-width: 20px;
  text-align: center;
}
</style>
