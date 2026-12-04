<script setup lang="ts">
import type { ColumnDef, PaginationState, SortingState } from '@tanstack/vue-table'
import type { MenuPage } from '~/console/menu'
import type { Filter, Text, Workspace } from '~/console/workspace'
import { getCoreRowModel, getPaginationRowModel, useVueTable } from '@tanstack/vue-table'
import { registerFor, siteSettings } from '~/console/workspace'

const props = defineProps<{ page: MenuPage, state: Workspace, filter: Filter, result?: string, t: Text, common: Text }>()
const emit = defineEmits<{ save: [fields: FormData] }>()

type TableRow = { id: string } & Record<string, string>

const PAGE_SIZES = [10, 25, 50, 100] as const
const DEFAULT_PAGE_SIZE = 10

function loadSavedSorting(pageKey: string): SortingState {
  try {
    const raw = localStorage.getItem(`dashboard-vue-vite.table.sort.${pageKey}`)
    return raw ? JSON.parse(raw) as SortingState : []
  }
  catch {
    return []
  }
}

function persistSorting(pageKey: string, sorting: SortingState) {
  try {
    localStorage.setItem(`dashboard-vue-vite.table.sort.${pageKey}`, JSON.stringify(sorting))
  }
  catch {
    // ignore storage errors (SSG, private mode)
  }
}

const register = computed(() => registerFor(props.page.key, props.state, props.filter, props.t))
const site = computed(() => siteSettings(props.state))
const router = useRouter()

const columns = computed<ColumnDef<TableRow>[]>(() => register.value.columns.map(key => ({ accessorKey: key, header: key })))
const data = computed<TableRow[]>(() => register.value.rows.map((row) => {
  const cells = { id: row.id } as TableRow
  register.value.columns.forEach((key, index) => (cells[key] = row.cells[index]))
  return cells
}))

const sorting = ref<SortingState>(loadSavedSorting(props.page.key))
const pagination = ref<PaginationState>({ pageIndex: 0, pageSize: DEFAULT_PAGE_SIZE })

const table = useVueTable({
  get data() { return data.value },
  get columns() { return columns.value },
  state: {
    get sorting() { return sorting.value },
    get pagination() { return pagination.value },
  },
  onSortingChange: (updater) => {
    sorting.value = typeof updater === 'function' ? updater(sorting.value) : updater
    persistSorting(props.page.key, sorting.value)
  },
  onPaginationChange: (updater) => {
    pagination.value = typeof updater === 'function' ? updater(pagination.value) : updater
  },
  getCoreRowModel: getCoreRowModel(),
  getPaginationRowModel: getPaginationRowModel(),
})

const actionById = computed(() => new Map(register.value.rows.map(row => [row.id, row.action])))
const totalRows = computed(() => data.value.length)
const totalPageCount = computed(() => table.getPageCount())

function submitEdit(event: SubmitEvent) {
  emit('save', new FormData(event.currentTarget as HTMLFormElement))
}
function applyFilter(event: SubmitEvent) {
  const fields = new FormData(event.target as HTMLFormElement)
  void router.push({ path: props.page.path, query: { q: String(fields.get('q')), status: String(fields.get('status')) } })
}
function changePageSize(size: number) {
  pagination.value = { pageIndex: 0, pageSize: size }
}
function sortIndicator(columnId: string) {
  const sorted = table.getColumn(columnId)?.getIsSorted()
  return sorted === 'asc' ? '▲' : sorted === 'desc' ? '▼' : ''
}
function ariaSort(columnId: string) {
  const sorted = table.getColumn(columnId)?.getIsSorted()
  return sorted === 'asc' ? 'ascending' : sorted === 'desc' ? 'descending' : undefined
}
const rangeLabel = computed(() => {
  if (!totalRows.value)
    return '0'
  const start = pagination.value.pageIndex * pagination.value.pageSize + 1
  const end = Math.min((pagination.value.pageIndex + 1) * pagination.value.pageSize, totalRows.value)
  return `${start} - ${end}`
})
</script>

<template>
  <section class="console-page" aria-labelledby="console-title">
    <h1 id="console-title">
      {{ common(page.key) }}
    </h1>
    <p class="console-description">
      {{ t('description') }}
    </p>
    <p v-if="result === 'saved'" role="status" class="console-feedback">
      {{ common('saved') }}
    </p>
    <p v-if="result === 'invalid'" role="alert" class="console-feedback">
      {{ common('invalid') }}
    </p>
    <form v-if="page.key === 'settings'" class="console-settings" @submit.prevent="submitEdit">
      <label>{{ t('name') }}<UInput name="name" required :maxlength="60" :default-value="site.name" /></label>
      <label>{{ t('email') }}<UInput type="email" name="email" required :maxlength="254" :default-value="site.email" /></label>
      <UButton type="submit">
        {{ t('save') }}
      </UButton>
    </form>
    <template v-else>
      <dl v-if="register.metrics" class="console-counts">
        <div v-for="metric in register.metrics" :key="metric.label">
          <dt>{{ t(metric.label) }}</dt><dd>{{ metric.value }}</dd>
        </div>
      </dl>
      <form v-if="register.statuses" :key="`${page.key}-${filter.q}-${filter.status}`" class="console-filters" method="get" :action="page.path" @submit.prevent="applyFilter">
        <label>{{ common('search') }}<UInput type="search" name="q" :maxlength="80" :default-value="filter.q" /></label>
        <label>{{ common('status') }}
          <select name="status">
            <option value="" :selected="!filter.status">{{ common('all') }}</option>
            <option v-for="status in register.statuses" :key="status" :value="status" :selected="filter.status === status">{{ t(status) }}</option>
          </select>
        </label>
        <UButton type="submit">
          {{ common('filter') }}
        </UButton>
        <RouterLink v-if="filter.q || filter.status" :to="page.path">
          {{ common('reset') }}
        </RouterLink>
      </form>
      <div class="console-list">
        <table aria-labelledby="console-title">
          <thead>
            <tr>
              <th
                v-for="column in table.getAllColumns()" :key="column.id" scope="col"
                :aria-sort="ariaSort(column.id)"
                @click="column.toggleSorting()"
              >
                {{ t(column.id) }} {{ sortIndicator(column.id) }}
              </th>
              <th v-if="register.statuses" scope="col">
                {{ common('action') }}
              </th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="row in table.getRowModel().rows" :key="row.original.id">
              <th scope="row">
                {{ row.original[table.getAllColumns()[0]!.id] }}
              </th>
              <td
                v-for="column in table.getAllColumns().slice(1)" :key="column.id"
                :data-label="t(column.id)"
              >
                <span v-if="column.id === 'status'" class="console-state">{{ row.original[column.id] }}</span>
                <template v-else>
                  {{ row.original[column.id] }}
                </template>
              </td>
              <td v-if="register.statuses" class="console-row-action">
                <form v-if="actionById.get(row.original.id)" @submit.prevent="submitEdit">
                  <input type="hidden" name="id" :value="row.original.id">
                  <input type="hidden" name="value" :value="actionById.get(row.original.id)!.value">
                  <input type="hidden" name="q" :value="filter.q">
                  <input type="hidden" name="status" :value="filter.status">
                  <UButton type="submit" variant="outline">
                    {{ t(actionById.get(row.original.id)!.label) }}<span class="sr-only"> · {{ row.original[table.getAllColumns()[0]!.id] }}</span>
                  </UButton>
                </form>
                <span v-else aria-hidden="true">—</span>
              </td>
            </tr>
          </tbody>
        </table>
        <div v-if="totalRows" class="console-pagination">
          <label for="page-size">{{ common('rowsPerPage') }}</label>
          <select id="page-size" :value="pagination.pageSize" @change="changePageSize(Number(($event.target as HTMLSelectElement).value))">
            <option v-for="size in PAGE_SIZES" :key="size" :value="size">
              {{ size }}
            </option>
          </select>
          <UButton variant="outline" :disabled="!table.getCanPreviousPage()" @click="table.previousPage()">
            {{ common('prev') }}
          </UButton>
          <span>{{ pagination.pageIndex + 1 }} / {{ totalPageCount }}</span>
          <UButton variant="outline" :disabled="!table.getCanNextPage()" @click="table.nextPage()">
            {{ common('next') }}
          </UButton>
          <span class="console-pagination-range">{{ rangeLabel }}{{ common('of') }}{{ totalRows }}</span>
        </div>
        <p v-if="!register.rows.length" class="console-empty">
          {{ common('empty') }}
        </p>
      </div>
    </template>
    <p class="console-note">
      {{ common('demoNote') }}
    </p>
  </section>
</template>
