<template>
  <aside class="sidebar">
    <div class="brand">
      <h1>{{ t('nav.companyName') }}</h1>
      <span class="subtitle">{{ t('nav.subtitle') }}</span>
    </div>

    <nav class="nav-list">
      <router-link
        v-for="item in navItems"
        :key="item.path"
        :to="item.path"
        class="nav-item"
        :class="{ active: $route.path === item.path }"
      >
        {{ t(item.labelKey) }}
      </router-link>
    </nav>

    <div class="sidebar-footer">
      <LanguageSwitcher />
      <ProfileMenu
        @show-profile-details="emit('show-profile-details')"
        @show-tasks="emit('show-tasks')"
      />
    </div>
  </aside>
</template>

<script setup>
import { useI18n } from '../composables/useI18n'
import LanguageSwitcher from './LanguageSwitcher.vue'
import ProfileMenu from './ProfileMenu.vue'

const { t } = useI18n()

const emit = defineEmits(['show-profile-details', 'show-tasks'])

// Single nav-config source driving the sidebar list (path + i18n label key)
// instead of one hardcoded <router-link> per item.
const navItems = [
  { path: '/', labelKey: 'nav.overview' },
  { path: '/inventory', labelKey: 'nav.inventory' },
  { path: '/orders', labelKey: 'nav.orders' },
  { path: '/spending', labelKey: 'nav.finance' },
  { path: '/demand', labelKey: 'nav.demandForecast' },
  { path: '/reports', labelKey: 'nav.reports' }
]
</script>

<style scoped>
.sidebar {
  width: var(--dxc-sidebar-width);
  flex-shrink: 0;
  min-height: 100vh;
  background: var(--dxc-navy-900);
  color: var(--dxc-white);
  display: flex;
  flex-direction: column;
  position: sticky;
  top: 0;
  align-self: flex-start;
}

.brand {
  display: flex;
  flex-direction: column;
  gap: var(--dxc-space-1);
  padding: var(--dxc-space-5) var(--dxc-space-5) var(--dxc-space-4);
  border-bottom: 1px solid rgba(255, 255, 255, 0.12);
}

.brand h1 {
  font-family: var(--dxc-font-sans);
  font-size: var(--dxc-text-lg);
  font-weight: 700;
  color: var(--dxc-white);
  letter-spacing: -0.02em;
  line-height: 1.2;
}

.subtitle {
  font-family: var(--dxc-font-sans);
  font-size: var(--dxc-text-xs);
  color: rgba(255, 255, 255, 0.6);
  font-weight: 400;
}

.nav-list {
  display: flex;
  flex-direction: column;
  gap: var(--dxc-space-1);
  padding: var(--dxc-space-4) var(--dxc-space-3);
}

.nav-item {
  display: flex;
  align-items: center;
  padding: var(--dxc-space-3) var(--dxc-space-4);
  border-left: 3px solid transparent;
  border-radius: 0 var(--dxc-radius-md) var(--dxc-radius-md) 0;
  color: rgba(255, 255, 255, 0.75);
  text-decoration: none;
  font-family: var(--dxc-font-sans);
  font-size: var(--dxc-text-sm);
  font-weight: 500;
  transition: background-color 0.2s ease, color 0.2s ease, border-color 0.2s ease;
}

.nav-item:hover {
  background: rgba(255, 255, 255, 0.06);
  color: var(--dxc-white);
}

.nav-item.active {
  background: rgba(0, 184, 255, 0.12);
  border-left-color: var(--dxc-blue-400);
  color: var(--dxc-white);
  font-weight: 600;
}

.sidebar-footer {
  margin-top: auto;
  padding: var(--dxc-space-4) var(--dxc-space-4) var(--dxc-space-5);
  border-top: 1px solid rgba(255, 255, 255, 0.12);
  display: flex;
  flex-direction: column;
  gap: var(--dxc-space-3);
}
</style>
