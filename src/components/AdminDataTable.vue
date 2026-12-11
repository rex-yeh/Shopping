<script setup>
import { computed, ref, watch } from 'vue'

const props = defineProps({
  rows: { type: Array, default: () => [] },
  columns: { type: Array, required: true },
  searchKeys: { type: Array, default: () => [] },
  searchPlaceholder: { type: String, default: '搜尋資料…' },
  rowKey: { type: String, default: 'id' },
  initialPageSize: { type: Number, default: 10 },
})

const search = ref('')
const sortKey = ref(props.columns[0]?.key || '')
const sortDirection = ref(1)
const page = ref(1)
const pageSize = ref(props.initialPageSize)

const filteredRows = computed(() => {
  const query = search.value.trim().toLocaleLowerCase()
  const matching = query
    ? props.rows.filter((row) =>
        (props.searchKeys.length ? props.searchKeys : props.columns.map((column) => column.key))
          .some((key) => String(row[key] ?? '').toLocaleLowerCase().includes(query)),
      )
    : [...props.rows]

  if (!sortKey.value) return matching
  const column = props.columns.find((item) => item.key === sortKey.value)
  return matching.sort((left, right) => {
    const leftValue = column?.sortValue ? column.sortValue(left) : left[sortKey.value]
    const rightValue = column?.sortValue ? column.sortValue(right) : right[sortKey.value]
    if (typeof leftValue === 'number' && typeof rightValue === 'number') {
      return (leftValue - rightValue) * sortDirection.value
    }
    return String(leftValue ?? '').localeCompare(String(rightValue ?? ''), 'zh-TW', {
      numeric: true,
      sensitivity: 'base',
    }) * sortDirection.value
  })
})

const pageCount = computed(() => Math.max(1, Math.ceil(filteredRows.value.length / pageSize.value)))
const visibleRows = computed(() =>
  filteredRows.value.slice((page.value - 1) * pageSize.value, page.value * pageSize.value),
)

watch([search, pageSize], () => {
  page.value = 1
})

watch(pageCount, (count) => {
  if (page.value > count) page.value = count
})

const sortBy = (column) => {
  if (column.sortable === false) return
  if (sortKey.value === column.key) sortDirection.value *= -1
  else {
    sortKey.value = column.key
    sortDirection.value = 1
  }
}
</script>

<template>
  <div class="admin-datatable">
    <div class="datatable-toolbar">
      <label class="datatable-search">
        <span>搜尋</span>
        <input v-model="search" type="search" :placeholder="searchPlaceholder" />
      </label>
      <label class="datatable-page-size">
        <span>每頁</span>
        <select v-model.number="pageSize">
          <option :value="10">10</option>
          <option :value="20">20</option>
          <option :value="50">50</option>
          <option :value="100">100</option>
        </select>
        <span>筆</span>
      </label>
    </div>
    <div class="datatable-mobile-hint">↔ 左右滑動可查看完整欄位與操作</div>
    <div class="datatable-scroll">
      <table>
        <thead>
          <tr>
            <th v-for="column in columns" :key="column.key" :class="column.class">
              <button
                v-if="column.sortable !== false"
                type="button"
                @click="sortBy(column)"
              >
                {{ column.label }}
                <span v-if="sortKey === column.key">{{ sortDirection === 1 ? '↑' : '↓' }}</span>
              </button>
              <span v-else>{{ column.label }}</span>
            </th>
            <th v-if="$slots.actions">操作</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="row in visibleRows" :key="row[rowKey]">
            <td v-for="column in columns" :key="column.key" :class="column.class">
              <slot :name="`cell-${column.key}`" :row="row" :value="row[column.key]">
                {{ column.format ? column.format(row[column.key], row) : (row[column.key] ?? '—') }}
              </slot>
            </td>
            <td v-if="$slots.actions" class="datatable-actions"><slot name="actions" :row="row" /></td>
          </tr>
          <tr v-if="!visibleRows.length">
            <td :colspan="columns.length + ($slots.actions ? 1 : 0)" class="datatable-empty">
              {{ search ? '沒有符合搜尋條件的資料。' : '目前沒有資料。' }}
            </td>
          </tr>
        </tbody>
      </table>
    </div>
    <div class="datatable-pagination">
      <span>顯示 {{ filteredRows.length ? (page - 1) * pageSize + 1 : 0 }}–{{ Math.min(page * pageSize, filteredRows.length) }} 筆，共 {{ filteredRows.length }} 筆</span>
      <div>
        <button type="button" :disabled="page <= 1" @click="page -= 1">上一頁</button>
        <strong>{{ page }} / {{ pageCount }}</strong>
        <button type="button" :disabled="page >= pageCount" @click="page += 1">下一頁</button>
      </div>
    </div>
  </div>
</template>
