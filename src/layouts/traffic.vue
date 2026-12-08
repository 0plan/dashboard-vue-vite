<script setup lang="ts">
import { ChevronRight, Globe, LogOut, Moon, PanelLeft, Sun, User } from 'lucide-vue-next'
import { isDark, toggleDark } from '~/composables/dark'
import { managementPage, menu } from '~/console/menu'
import { demoSignedIn, signOutDemo } from '~/modules/demo-session'
import { preferredLanguage } from '~/modules/i18n'
import '~/styles/dashboard.css'

const { t } = useI18n()
const router = useRouter()
const route = useRoute()
const consolePage = computed(() => route.name === 'dashboard' || Boolean(managementPage(route.path)))
const activePage = computed(() => managementPage(route.path))
const activeGroup = computed(() => menu.find(group => group.pages.some(page => page.key === activePage.value?.key)))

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
    <UDashboardGroup v-if="demoSignedIn && consolePage" class="traffic-dashboard" unit="rem">
      <ConsoleLayout :path="route.path" :text="key => t(`common.${key}`)" />
      <div class="traffic-column">
        <UDashboardNavbar class="traffic-navbar" :toggle="false">
          <template #leading>
            <UDashboardSidebarCollapse :icon="PanelLeft" class="hidden lg:inline-flex" />
            <UDashboardSidebarToggle :icon="PanelLeft" class="lg:hidden" />
            <nav class="console-crumbs" :aria-label="t('common.breadcrumb')">
              <RouterLink to="/dashboard" class="console-crumb">{{ t('common.console') }}</RouterLink>
              <ChevronRight class="console-crumb-sep" aria-hidden="true" />
              <template v-if="activePage">
                <span class="console-crumb">{{ t(`common.${activeGroup!.key}`) }}</span>
                <ChevronRight class="console-crumb-sep" aria-hidden="true" />
                <span class="console-crumb is-current" aria-current="page">{{ t(`common.${activePage.key}`) }}</span>
              </template>
              <span v-else class="console-crumb is-current" aria-current="page">{{ t('common.home') }}</span>
            </nav>
          </template>
          <template #right>
            <UButton variant="ghost" square :aria-label="t('common.theme')" :title="t('common.theme')" @click="toggleDark()">
              <Sun v-if="isDark" class="traffic-icon" />
              <Moon v-else class="traffic-icon" />
            </UButton>
            <UButton variant="ghost" square :aria-label="t('common.language')" :title="t('common.language')" @click="preferredLanguage = preferredLanguage === 'en' ? 'ko' : 'en'">
              <Globe class="traffic-icon" />
            </UButton>
            <div v-if="demoSignedIn" class="traffic-user">
              <div class="traffic-avatar">
                <User class="traffic-icon traffic-avatar-icon" aria-hidden="true" />
              </div>
              <span class="traffic-user-name hidden sm:inline">{{ t('common.admin') }}</span>
              <UButton variant="ghost" square :aria-label="t('common.signOut')" :title="t('common.signOut')" @click="logout">
                <LogOut class="traffic-icon" />
              </UButton>
            </div>
          </template>
        </UDashboardNavbar>
        <main class="traffic-dashboard-main">
          <div class="traffic-dashboard-content">
            <RouterView />
          </div>
        </main>
      </div>
    </UDashboardGroup>
    <template v-else>
      <header class="traffic-header">
        <nav class="traffic-width traffic-bar">
          <RouterLink class="traffic-brand" to="/">
            <img :src="isDark ? '/favicon-dark.svg' : '/favicon.svg'" alt="" width="28" height="28">
            <span>{{ t('common.appName') }}</span>
            <span>{{ t('common.workspace') }}</span>
          </RouterLink>
          <div class="traffic-actions">
            <UButton variant="ghost" square :aria-label="t('common.theme')" :title="t('common.theme')" @click="toggleDark()">
              <Sun v-if="isDark" class="traffic-icon" />
              <Moon v-else class="traffic-icon" />
            </UButton>
            <UButton variant="ghost" square :aria-label="t('common.language')" :title="t('common.language')" @click="preferredLanguage = preferredLanguage === 'en' ? 'ko' : 'en'">
              <Globe class="traffic-icon" />
            </UButton>
          </div>
        </nav>
      </header>
      <main class="traffic-width traffic-main">
        <RouterView />
      </main>
      <footer class="traffic-width traffic-footer">
        <span>{{ t('common.appName') }}</span>
        <a href="https://github.com/0plan/dashboard-vue-vite" target="_blank" rel="noreferrer">GitHub</a>
      </footer>
    </template>
  </div>
</template>

<style>
.traffic-shell {
  color-scheme: light;
  --ui-header-height: 56px;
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
  --ui-bg-muted: var(--muted);
  --ui-bg-elevated: var(--accent);
  --ui-bg-accented: var(--accent);
  --ui-text: var(--foreground);
  --ui-text-toned: var(--muted-foreground);
  --ui-text-muted: var(--muted-foreground);
  --ui-text-highlighted: var(--foreground);
  --ui-text-inverted: var(--primary-foreground);
  --ui-bg-inverted: var(--primary);
  --ui-border: var(--border);
  --ui-border-muted: var(--border);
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

/* Dashboard shell */
.traffic-dashboard {
  background: var(--background);
  color: var(--foreground);
}
.traffic-column {
  display: flex;
  flex: 1;
  flex-direction: column;
  min-width: 0;
}
.traffic-navbar {
  background: var(--card);
}
.traffic-dashboard-main {
  flex: 1;
  min-width: 0;
  overflow-y: auto;
}
/* Same body gutter as vrtn .console-body. */
.traffic-dashboard-content {
  min-width: 0;
  padding: 0 clamp(16px, 3.5vw, 56px) 40px;
}
@media (min-width: 1024px) {
  .traffic-dashboard-content {
    padding-top: 6px;
  }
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

/* Breadcrumb */
.console-crumbs {
  display: flex;
  align-items: center;
  gap: 4px;
  min-width: 0;
  overflow: hidden;
  white-space: nowrap;
}
.console-crumb {
  flex-shrink: 1;
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  font-size: 13px;
  color: var(--muted-foreground);
  text-decoration: none;
}
.console-crumb:hover {
  color: var(--foreground);
}
.console-crumb.is-current {
  color: var(--foreground);
  font-weight: 600;
}
/* Keep the header on one line: show only the current page. */
@media (max-width: 699px) {
  .console-crumbs > :not(:last-child) {
    display: none;
  }
}
.console-crumb-sep {
  width: 14px;
  height: 14px;
  flex: none;
  flex-shrink: 0;
  color: var(--muted-foreground);
}

/* Actions */
.traffic-actions {
  display: flex;
  align-items: center;
  gap: 2px;
}
.traffic-user {
  display: flex;
  align-items: center;
  gap: 8px;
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
.traffic-shell h2 {
  line-height: 1.2;
}
</style>
