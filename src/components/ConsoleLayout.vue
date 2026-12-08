<script setup lang="ts">
import { ChevronRight } from 'lucide-vue-next'
import { isDark } from '~/composables/dark'
import { managementPage, menu } from '~/console/menu'

const props = defineProps<{
  path: string
  text: (key: string) => string
}>()

const activePage = computed(() => managementPage(props.path))

function isGroupActive(item: typeof menu[number]) {
  return item.pages.some(child => child.key === activePage.value?.key)
}

function groupOpen(key: string) {
  try {
    return localStorage.getItem(`console.group.${key}`) !== 'closed'
  }
  catch { return true }
}

function toggleGroup(event: Event, key: string) {
  event.preventDefault()
  try {
    const isOpen = groupOpen(key)
    localStorage.setItem(`console.group.${key}`, isOpen ? 'closed' : 'open')
  }
  catch { /* Optional preference. */ }
}
</script>

<template>
  <UDashboardSidebar
    class="console-sidebar"
    collapsible
    :toggle="false"
    :default-size="16"
    :min-size="12"
    :max-size="20"
    :collapsed-size="4"
  >
    <template #header="{ collapsed }">
      <RouterLink to="/dashboard" class="console-brand" :aria-label="text('appName')">
        <img :src="isDark ? '/favicon-dark.svg' : '/favicon.svg'" alt="" width="28" height="28">
        <span v-if="!collapsed">{{ text('appName') }}</span>
      </RouterLink>
    </template>

    <template #default="{ collapsed }">
      <p v-if="!collapsed" class="console-nav-heading">
        {{ text('console') }}
      </p>
      <nav class="console-nav" :class="{ 'is-compact': collapsed }" :aria-label="text('console')">
        <RouterLink
          to="/dashboard"
          class="console-nav-link"
          :class="{ 'is-active': path === '/dashboard' }"
          :aria-current="path === '/dashboard' ? 'page' : undefined"
          :title="collapsed ? text('home') : undefined"
        >
          <ConsoleIcon name="home" />
          <span v-if="!collapsed" class="console-nav-label">{{ text('home') }}</span>
        </RouterLink>

        <details
          v-for="item in menu"
          :key="item.key"
          class="console-nav-group"
          :open="groupOpen(item.key)"
          @toggle="(e) => toggleGroup(e, item.key)"
        >
          <summary
            class="console-nav-link"
            :class="{ 'is-group-active': isGroupActive(item) }"
            :title="collapsed ? text(item.key) : undefined"
            @click.prevent
          >
            <ConsoleIcon :name="item.key" />
            <span v-if="!collapsed" class="console-nav-label">{{ text(item.key) }}</span>
            <ChevronRight v-if="!collapsed" class="console-nav-chevron" aria-hidden="true" />
          </summary>
          <ul class="console-nav-list">
            <li v-for="page in item.pages" :key="page.key">
              <RouterLink
                :to="page.path"
                class="console-nav-link console-nav-child"
                :class="{ 'is-active': page.path === path }"
                :aria-current="page.path === path ? 'page' : undefined"
                :title="collapsed ? text(page.key) : undefined"
              >
                <i v-if="collapsed" class="console-nav-dot" aria-hidden="true" />
                <span v-if="!collapsed" class="console-nav-label">{{ text(page.key) }}</span>
              </RouterLink>
            </li>
          </ul>
        </details>
      </nav>
    </template>
  </UDashboardSidebar>
</template>
