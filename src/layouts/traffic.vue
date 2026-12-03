<script setup lang="ts">
import { ChevronRight, Globe, Grid, LogOut, Menu, Moon, Sun, User } from 'lucide-vue-next'
import { isDark, toggleDark } from '~/composables/dark'
import { managementPage } from '~/console/menu'
import { demoSignedIn, signOutDemo } from '~/modules/demo-session'
import { preferredLanguage } from '~/modules/i18n'
import '~/styles/dashboard.css'

const { t } = useI18n()
const router = useRouter()
const route = useRoute()
const consolePage = computed(() => route.name === 'dashboard' || managementPage(route.path))

const railOpen = ref(true)
function setRail(open: boolean) {
  railOpen.value = open
}

const breadcrumb = computed(() => {
  const parts: string[] = []
  if (route.name === 'dashboard') {
    parts.push(t('common.home'))
  }
  else if (managementPage(route.path)) {
    parts.push(t('common.home'))
    const page = managementPage(route.path)
    if (page)
      parts.push(t(page.key))
  }
  return parts
})

function logout() {
  signOutDemo()
  return router.replace('/login')
}

useHead(() => ({
  meta: [{ name: 'theme-color', content: isDark.value ? '#191919' : '#f7f7f7' }],
}))
</script>

<template>
  <div class="traffic-shell">
    <header class="traffic-header">
      <nav class="traffic-width traffic-bar">
        <div class="traffic-lead">
          <button type="button" class="traffic-rail-toggle" :aria-label="t('common.sidebar')" @click="setRail(!railOpen)">
            <Menu class="traffic-icon" />
          </button>
          <RouterLink class="traffic-brand" to="/">
            <img :src="isDark ? '/favicon-dark.svg' : '/favicon.svg'" alt="" width="28" height="28">
            <span>{{ t('common.appName') }}</span>
            <span>{{ t('common.workspace') }}</span>
          </RouterLink>
          <button type="button" class="traffic-app-switcher" :aria-label="t('common.appSwitcher')" title="App switcher">
            <Grid class="traffic-icon" />
          </button>
        </div>
        <div v-if="breadcrumb.length" class="traffic-breadcrumb">
          <RouterLink to="/" :aria-label="t('common.home')" class="traffic-crumb">{{ t('common.home') }}</RouterLink>
          <ChevronRight class="traffic-crumb-sep" />
          <span v-if="breadcrumb.length > 1" class="traffic-crumb current">{{ breadcrumb[breadcrumb.length - 1] }}</span>
        </div>
        <div class="traffic-actions">
          <div v-if="demoSignedIn" class="traffic-sidebar-toggle hidden sm:flex items-center gap-2">
            <span class="traffic-label">{{ t('common.sidebar') }}</span>
            <button
              role="switch"
              :aria-checked="railOpen"
              :title="railOpen ? t('common.collapse') : t('common.expand')"
              class="traffic-sidebar-switch"
              @click="setRail(!railOpen)"
            >
              <span class="traffic-switch-thumb" />
            </button>
          </div>
          <UButton variant="ghost" square :aria-label="t('common.theme')" :title="t('common.theme')" @click="toggleDark()">
            <Sun v-if="isDark" class="traffic-icon" />
            <Moon v-else class="traffic-icon" />
          </UButton>
          <UButton variant="ghost" square :aria-label="t('common.language')" :title="t('common.language')" @click="preferredLanguage = preferredLanguage === 'en' ? 'ko' : 'en'">
            <Globe class="traffic-icon" />
          </UButton>
          <div v-if="demoSignedIn" class="traffic-user flex items-center gap-2">
            <div class="traffic-avatar">
              <User class="traffic-icon traffic-avatar-icon" />
            </div>
            <span class="traffic-user-name hidden sm:inline">{{ t('common.admin') }}</span>
            <UButton variant="ghost" square :aria-label="t('common.signOut')" :title="t('common.signOut')" @click="logout">
              <LogOut class="traffic-icon" />
            </UButton>
          </div>
        </div>
      </nav>
    </header>
    <main class="traffic-width traffic-main">
      <ConsoleLayout v-if="demoSignedIn && consolePage" :path="route.path" :text="key => t(`common.${key}`)" :rail-open="railOpen" @update:rail-open="setRail">
        <RouterView />
      </ConsoleLayout>
      <RouterView v-else />
    </main>
    <footer class="traffic-width traffic-footer">
      <span>{{ t('common.appName') }}</span>
      <a href="https://github.com/0plan/dashboard-vue-vite" target="_blank" rel="noreferrer">GitHub</a>
    </footer>
  </div>
</template>

<style>
.traffic-shell {
  color-scheme: light;
  --background: #f7f7f7;
  --foreground: #242424;
  --card: #fff;
  --muted: #ededed;
  --muted-foreground: #555;
  --primary: #404040;
  --primary-foreground: #fafafa;
  --accent: #dedede;
  --destructive: #292929;
  --border: #d6d6d6;
  --input: #777;
  --ring: var(--primary);
  --ui-primary: var(--primary);
  --ui-bg: var(--card);
  --ui-bg-elevated: var(--accent);
  --ui-text: var(--foreground);
  --ui-text-muted: var(--muted-foreground);
  --ui-text-highlighted: var(--foreground);
  --ui-text-inverted: var(--primary-foreground);
  --ui-bg-inverted: var(--primary);
  --ui-border: var(--border);
  --ui-border-accented: var(--input);
}
.dark .traffic-shell {
  color-scheme: dark;
  --background: #191919;
  --foreground: #e8e8e8;
  --card: #242424;
  --muted: #303030;
  --muted-foreground: #b5b5b5;
  --primary: #ccc;
  --primary-foreground: #222;
  --accent: #404040;
  --destructive: #e2e2e2;
  --border: #494949;
  --input: #858585;
}

/* Header */
.traffic-header {
  position: sticky;
  top: 0;
  z-index: 50;
  border-bottom: 1px solid var(--border);
  background: var(--card);
}
.traffic-bar {
  min-height: 64px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}
.traffic-lead {
  display: flex;
  align-items: center;
  gap: 8px;
}
.traffic-rail-toggle {
  display: grid;
  place-items: center;
  width: 44px;
  height: 44px;
  border: 1px solid var(--border);
  border-radius: 6px;
  background: var(--card);
  color: var(--foreground);
  cursor: pointer;
}
.traffic-brand {
  display: flex;
  align-items: center;
  gap: 10px;
  min-height: 44px;
  font-weight: 750;
  font-size: 18px;
  text-decoration: none;
  color: inherit;
}
.traffic-brand img {
  flex: none;
}
.traffic-brand span {
  border-inline-start: 1px solid var(--border);
  padding-inline-start: 12px;
  color: var(--muted-foreground);
  font-size: 14px;
  font-weight: 500;
}
.traffic-app-switcher {
  display: grid;
  place-items: center;
  width: 44px;
  height: 44px;
  border: 1px solid var(--border);
  border-radius: 6px;
  background: var(--card);
  color: var(--foreground);
  cursor: pointer;
}

/* Breadcrumb */
.traffic-breadcrumb {
  flex: 1;
  display: flex;
  align-items: center;
  gap: 1px;
  justify-content: center;
  min-width: 0;
}
.traffic-crumb {
  font-size: 13px;
  color: var(--muted-foreground);
  text-decoration: none;
}
.traffic-crumb:hover {
  color: var(--foreground);
}
.traffic-crumb.current {
  color: var(--foreground);
  font-weight: 600;
}
.traffic-crumb-sep {
  width: 14px;
  height: 14px;
  flex: none;
  color: var(--muted-foreground);
}

/* Actions */
.traffic-actions {
  display: flex;
  align-items: center;
  gap: 2px;
}
.traffic-actions button,
.traffic-actions .traffic-sidebar-switch {
  min-width: 44px;
  height: 44px;
  border-radius: 6px;
}
.traffic-sidebar-toggle {
  gap: 2px;
}
.traffic-label {
  font-size: 12px;
  color: var(--muted-foreground);
}
.traffic-sidebar-switch {
  position: relative;
  display: inline-flex;
  width: 36px;
  height: 20px;
  cursor: pointer;
  border: 1px solid transparent;
  background: var(--primary);
  border-radius: 9999px;
}
.traffic-switch-thumb {
  display: block;
  width: 18px;
  height: 18px;
  border-radius: 9999px;
  background: currentColor;
  transform: translateX(16px);
  transition: transform 0.2s;
}
.traffic-actions button:hover,
.traffic-period button:not([aria-pressed='true']):hover {
  background: var(--accent);
}

.traffic-field label {
  font-size: 14px;
  font-weight: 500;
  line-height: 1;
}
.traffic-field input {
  padding-inline: 0.75rem;
}
.traffic-shell h2 {
  line-height: 1.2;
}
.traffic-submit {
  background: var(--primary);
  color: var(--primary-foreground);
}
.traffic-submit:hover {
  background: color-mix(in srgb, var(--primary) 90%, var(--card));
}

.traffic-icon {
  width: 18px;
  height: 18px;
  flex-shrink: 0;
}
.traffic-avatar {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background: var(--muted);
  display: grid;
  place-items: center;
  overflow: hidden;
}
.traffic-avatar-icon {
  width: 20px;
  height: 20px;
  color: var(--muted-foreground);
}
.traffic-user-name {
  font-size: 14px;
  font-weight: 500;
  color: var(--foreground);
}
.hidden {
  display: none;
}
@media (min-width: 640px) {
  .sm\:flex {
    display: flex;
  }
}
@media (min-width: 1024px) {
  .hidden.sm\:flex {
    display: flex;
  }
  .hidden.sm\:inline {
    display: inline;
  }
}
</style>
