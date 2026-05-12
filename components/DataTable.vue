<template>
  <div class="table-wrap">
    <div class="table-header">
      <h2 class="table-title">{{ title }}</h2>
      <span class="table-count">{{ rows.length }} records</span>
      <a v-if="href" :href="href" target="_blank" rel="noopener" class="open-btn">
        Open Sheet ↗
      </a>
    </div>
    <div class="scroll-body">
      <table>
        <thead>
          <tr>
            <th v-for="col in columns" :key="col.key">{{ col.label }}</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(row, i) in rows" :key="i">
            <td v-for="col in columns" :key="col.key" :class="col.key">
              {{ row[col.key] || '—' }}
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup>
defineProps({
  title: { type: String, required: true },
  columns: { type: Array, required: true },
  rows: { type: Array, required: true },
  href: { type: String, default: null },
})
</script>

<style scoped>
.table-wrap {
  display: flex;
  flex-direction: column;
  height: 100%;
  padding: 1.5rem 2rem;
  background: oklch(0.98 0.005 95);
  gap: 1rem;
}

.table-header {
  display: flex;
  align-items: baseline;
  gap: 1rem;
  flex-shrink: 0;
}

.table-title {
  font-size: 1.8rem;
  font-weight: 900;
  color: oklch(0.32 0.09 285);
  letter-spacing: -0.02em;
  margin: 0;
}

.table-count {
  font-size: 0.85rem;
  font-weight: 600;
  color: oklch(1 0 0);
  background: oklch(0.58 0.22 27);
  padding: 0.15rem 0.6rem;
  border-radius: 999px;
}

.open-btn {
  margin-left: auto;
  font-size: 0.8rem;
  font-weight: 700;
  color: oklch(0.32 0.09 285);
  background: oklch(0.94 0.22 117);
  border: none;
  padding: 0.3rem 0.85rem;
  border-radius: 6px;
  text-decoration: none;
  cursor: pointer;
  transition: background 0.15s;
}

.open-btn:hover {
  background: oklch(0.88 0.22 117);
}

.scroll-body {
  overflow-y: auto;
  border-radius: 10px;
  border: 1px solid oklch(0.21 0.034 264 / 0.1);
  flex: 1;
}

.scroll-body::-webkit-scrollbar {
  width: 6px;
}

.scroll-body::-webkit-scrollbar-track {
  background: oklch(0.95 0.005 95);
}

.scroll-body::-webkit-scrollbar-thumb {
  background: oklch(0.32 0.09 285 / 0.3);
  border-radius: 3px;
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.8rem;
}

thead {
  position: sticky;
  top: 0;
  z-index: 1;
}

th {
  background: oklch(0.32 0.09 285);
  color: oklch(0.94 0.22 117);
  padding: 0.6rem 1rem;
  text-align: left;
  font-weight: 700;
  font-size: 0.75rem;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  white-space: nowrap;
}

td {
  padding: 0.45rem 1rem;
  border-bottom: 1px solid oklch(0.21 0.034 264 / 0.06);
  color: oklch(0.21 0.034 264);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  max-width: 220px;
}

tr:nth-child(even) td {
  background: oklch(0.97 0.013 290);
}

tr:hover td {
  background: oklch(0.94 0.22 117 / 0.15);
}

td.id {
  font-weight: 700;
  color: oklch(0.32 0.09 285);
  width: 50px;
  max-width: 50px;
}

td.email {
  font-family: 'Fira Code', monospace;
  font-size: 0.72rem;
  color: oklch(0.45 0.045 257);
}

td.phone {
  font-family: 'Fira Code', monospace;
  font-size: 0.72rem;
  color: oklch(0.53 0.22 27);
}
</style>
