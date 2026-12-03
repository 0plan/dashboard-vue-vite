<script setup lang="ts">
import { managementPage, menu } from '~/console/menu'

const props = defineProps<{
  path: string
  text: (key: string) => string
  railOpen: boolean
}>()
const emit = defineEmits(['update:railOpen'])

const drawer = ref<HTMLElement>()

const activePage = computed(() => managementPage(props.path))
const group = computed(() => activePage.value ? menu.find(item => item.pages.some(child => child.key === activePage.value?.key)) : undefined)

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

function setRail(open: boolean) {
  emit('update:railOpen', open)
}

function followLink(event: MouseEvent) {
  if ((event.target as Element).closest('a'))
    drawer.value?.hidePopover()
}
</script>

<template>
  <div class="console-layout" :class="{ 'rail-closed': !props.railOpen }">
    <aside class="console-rail">
      <details :open="props.railOpen" @toggle="(e) => setRail((e.target as HTMLDetailsElement).open)">
        <summary @click.prevent>
          <strong aria-hidden="true">{{ props.text('console') }}</strong><ConsoleIcon name="panel" />
          <span class="rail-close-label sr-only">{{ props.text('collapse') }}</span>
          <span class="rail-open-label sr-only">{{ props.text('expand') }}</span>
        </summary>
        <nav class="console-tree" :aria-label="props.text('console')">
          <div class="console-brand">
            <RouterLink class="console-home-link flex items-center gap-2" to="/dashboard">
              <ConsoleIcon name="home" />
              <span>{{ props.text('home') }}</span>
            </RouterLink>
          </div>
          <div class="console-groups">
            <template v-for="item in menu" :key="item.key">
              <details
                class="console-menu-group"
                :open="groupOpen(item.key)"
                @toggle="(e) => toggleGroup(e, item.key)"
              >
                <summary class="console-menu-group-header" @click.prevent>
                  <ConsoleIcon :name="item.key" />
                  <span>{{ props.text(item.key) }}</span>
                  <i class="console-group-arrow" aria-hidden="true" />
                </summary>
                <ul class="console-menu-list">
                  <li v-for="page in item.pages" :key="page.key">
                    <RouterLink
                      :to="page.path"
                      :aria-current="page.path === props.path ? 'page' : undefined"
                      class="console-menu-link"
                      :class="{ 'console-menu-link-active': page.path === props.path }"
                    >
                      <ConsoleIcon :name="page.key" />
                      <span>{{ props.text(page.key) }}</span>
                    </RouterLink>
                  </li>
                </ul>
              </details>
            </template>
          </div>
        </nav>
      </details>
    </aside>
    <div class="console-body">
      <div class="console-trail">
        <button type="button" class="console-mobile-toggle" popovertarget="console-drawer" :aria-label="props.text('openMenu')">
          <ConsoleIcon name="menu" />
        </button>
        <span>{{ props.text('console') }}</span><span aria-hidden="true">/</span>
        <strong>{{ group?.key ? props.text(group.key) : props.text('home') }}</strong>
      </div>
      <slot />
    </div>
    <aside id="console-drawer" ref="drawer" popover="auto" :aria-label="props.text('console')" class="console-drawer" @click="followLink">
      <div class="drawer-title">
        <strong>{{ props.text('console') }}</strong>
        <button type="button" popovertarget="console-drawer" popovertargetaction="hide" :aria-label="props.text('closeMenu')">
          <ConsoleIcon name="close" />
        </button>
      </div>
      <nav class="console-tree" :aria-label="props.text('console')">
        <div class="console-brand">
          <RouterLink class="console-home-link flex items-center gap-2" to="/dashboard">
            <ConsoleIcon name="home" />
            <span>{{ props.text('home') }}</span>
          </RouterLink>
        </div>
        <div class="console-groups">
          <template v-for="item in menu" :key="item.key">
            <details
              class="console-menu-group"
              :open="groupOpen(item.key)"
              @toggle="(e) => toggleGroup(e, item.key)"
            >
              <summary class="console-menu-group-header" @click.prevent>
                <ConsoleIcon :name="item.key" />
                <span>{{ props.text(item.key) }}</span>
                <i class="console-group-arrow" aria-hidden="true" />
              </summary>
              <ul class="console-menu-list">
                <li v-for="page in item.pages" :key="page.key">
                  <RouterLink
                    :to="page.path"
                    :aria-current="page.path === props.path ? 'page' : undefined"
                    class="console-menu-link"
                    :class="{ 'console-menu-link-active': page.path === props.path }"
                  >
                    <ConsoleIcon :name="page.key" />
                    <span>{{ props.text(page.key) }}</span>
                  </RouterLink>
                </li>
              </ul>
            </details>
          </template>
        </div>
      </nav>
    </aside>
  </div>
</template>

<style scoped>
.console-layout {
  --rail-bg: #242424;
  --rail-text: #fafafa;
  --rail-muted: #c4c4c4;
  --rail-hover: #393939;
  --rail-active: #f3f3f3;
  flex: 1;
  display: grid;
  grid-template-columns: minmax(0, 1fr);
}
.dark .console-layout {
  --rail-bg: #151515;
}

/* Sidebar rail (desktop) */
.console-rail {
  display: none;
}
.console-rail,
.console-drawer {
  background: var(--rail-bg);
  color: var(--rail-text);
}

.console-layout :is(.console-rail, .console-drawer) :focus-visible {
  outline: 2px solid currentColor;
  outline-offset: -3px;
}

.console-layout summary {
  cursor: pointer;
  list-style: none;
}
.console-layout summary::-webkit-details-marker {
  display: none;
}

.drawer-title,
.rail-toggle > summary {
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: 62px;
  padding-inline: 18px;
  border-bottom: 1px solid #4c4c4c;
}
.drawer-title strong,
.rail-toggle > summary strong {
  font-size: 1rem;
  font-weight: 700;
}

.console-tree {
  padding: 12px 9px;
}
.console-tree :is(a, summary),
.console-shortcuts a {
  display: flex;
  align-items: center;
  gap: 10px;
  min-height: 44px;
  border-radius: 5px;
  padding: 0 10px;
  font-size: 0.875rem;
  text-decoration: none;
  color: inherit;
}
.console-tree summary,
.console-home {
  font-weight: 650;
}
.console-tree :is(a, summary):hover,
.console-shortcuts a:hover,
.rail-toggle > summary:hover {
  background: var(--rail-hover);
}

/* Active menu item */
.console-menu-link-active {
  background: var(--rail-active);
  color: var(--foreground);
  font-weight: 650;
}
.console-tree a[aria-current='page'],
.console-shortcuts :is(a[aria-current='page'], a[data-selected='true']) {
  background: var(--rail-active);
  color: var(--foreground);
  font-weight: 650;
}

/* Group header */
.console-group-arrow {
  margin-inline-start: auto;
  width: 7px;
  height: 7px;
  border: solid var(--rail-muted);
  border-width: 0 1.5px 1.5px 0;
  transform: rotate(-45deg);
  transition: transform 0.2s;
}
.console-menu-group[open] .console-group-arrow {
  transform: rotate(45deg);
}

.console-menu-list {
  border-inline-start: 1px solid #626262;
  margin-inline-start: 19px;
  padding-inline-start: 9px;
  color: var(--rail-muted);
}

.console-mobile-toggle,
.drawer-title button {
  display: grid;
  place-items: center;
  width: 44px;
  height: 44px;
  cursor: pointer;
}
.console-mobile-toggle {
  margin-inline-start: -8px;
  border: 1px solid var(--border);
  border-radius: 6px;
  background: var(--card);
  color: var(--foreground);
}
.console-drawer {
  position: fixed;
  inset: 0 auto 0 0;
  margin: 0;
  width: min(284px, calc(100vw - 48px));
  max-height: none;
  height: 100dvh;
  padding: 0;
  border: 0;
  overflow-y: auto;
}
.console-drawer::backdrop {
  background: rgb(0 0 0 / 0.45);
}

/* Body */
.console-body {
  min-width: 0;
  padding: 0 clamp(16px, 3.5vw, 56px) 40px;
}
.console-trail {
  min-height: 58px;
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 0.8125rem;
  color: var(--muted-foreground);
}
.console-trail strong {
  color: var(--foreground);
  font-weight: 600;
}

@media (min-width: 1024px) {
  .console-layout {
    grid-template-columns: 226px minmax(0, 1fr);
  }
  .console-layout.rail-closed {
    grid-template-columns: 64px minmax(0, 1fr);
  }
  .console-rail {
    display: block;
  }
  .console-mobile-toggle,
  .console-drawer:popover-open {
    display: none;
  }
  .console-body {
    padding-top: 6px;
  }
}
</style>
