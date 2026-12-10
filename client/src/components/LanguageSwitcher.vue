<template>
  <div class="language-switcher" :class="{ collapsed }">
    <button
      class="language-button"
      :title="collapsed ? localeName : undefined"
      :aria-label="collapsed ? localeName : undefined"
      @click="toggleDropdown"
      @blur="handleBlur"
    >
      <svg
        width="20"
        height="20"
        viewBox="0 0 20 20"
        fill="none"
        class="globe-icon"
      >
        <circle cx="10" cy="10" r="7.5" stroke="currentColor" stroke-width="1.5"/>
        <path d="M3 10H17" stroke="currentColor" stroke-width="1.5"/>
        <path d="M10 3C10 3 7.5 5.5 7.5 10C7.5 14.5 10 17 10 17" stroke="currentColor" stroke-width="1.5"/>
        <path d="M10 3C10 3 12.5 5.5 12.5 10C12.5 14.5 10 17 10 17" stroke="currentColor" stroke-width="1.5"/>
      </svg>
      <span class="language-label">{{ localeName }}</span>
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
      <button
        v-for="locale in availableLocales"
        :key="locale"
        class="dropdown-item"
        :class="{ active: currentLocale === locale }"
        @mousedown.prevent="selectLanguage(locale)"
      >
        <span class="language-name">{{ getLanguageName(locale) }}</span>
        <svg
          v-if="currentLocale === locale"
          width="18"
          height="18"
          viewBox="0 0 18 18"
          fill="none"
          class="check-icon"
        >
          <path d="M4 9L7.5 12.5L14 6" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useI18n } from '../composables/useI18n'

defineProps({
  collapsed: { type: Boolean, default: false }
})

const { currentLocale, setLocale, availableLocales, localeName } = useI18n()

const isDropdownOpen = ref(false)

const languageNames = {
  en: 'English',
  ja: '日本語'
}

const getLanguageName = (locale) => {
  return languageNames[locale] || locale
}

const toggleDropdown = () => {
  isDropdownOpen.value = !isDropdownOpen.value
}

const handleBlur = () => {
  // Delay to allow mousedown events on dropdown items to fire first
  setTimeout(() => {
    isDropdownOpen.value = false
  }, 200)
}

const selectLanguage = (locale) => {
  setLocale(locale)
  isDropdownOpen.value = false
}
</script>

<style scoped>
.language-switcher {
  position: relative;
}

.language-button {
  width: 100%;
  display: flex;
  align-items: center;
  gap: var(--ds-space-3);
  height: 40px;
  padding: 0 var(--ds-space-3);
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

.language-button:hover {
  background: var(--ds-surface-raised);
}

.language-button:focus-visible,
.dropdown-item:focus-visible {
  outline: 2px solid var(--ds-focus-ring);
  outline-offset: -2px;
}

.collapsed .language-button {
  justify-content: center;
  padding: 0;
}

.globe-icon {
  color: var(--ds-text-muted);
  flex-shrink: 0;
}

.language-label {
  flex: 1;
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
  min-width: 200px;
}


.collapsed .language-label {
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
  .collapsed .language-label {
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

  .collapsed .language-button {
    justify-content: flex-start;
    padding: 0 var(--ds-space-3);
  }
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
  justify-content: space-between;
}

.dropdown-item:hover {
  background: var(--ds-surface-raised);
  color: var(--ds-text);
}

.dropdown-item.active {
  background: var(--ds-accent-soft);
  color: var(--ds-accent-soft-text);
}

.language-name {
  flex: 1;
}

.check-icon {
  color: var(--ds-accent);
  flex-shrink: 0;
}
</style>
