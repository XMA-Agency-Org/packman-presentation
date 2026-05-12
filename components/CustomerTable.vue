<template>
  <DataTable
    title="Customers — 135 Records Exposed"
    :columns="columns"
    :rows="rows"
    href="https://docs.google.com/spreadsheets/d/1P5Jy9M3fB_M2P015CEthOZ1wQ9K4kqUKO6UzX09rnbk/edit?usp=sharing"
  />
</template>

<script setup>
import DataTable from './DataTable.vue'
import rawData from '../src/customers.json'

const columns = [
  { key: 'id', label: '#' },
  { key: 'name', label: 'Full Name' },
  { key: 'email', label: 'Email' },
  { key: 'phone', label: 'Phone' },
  { key: 'location', label: 'Location' },
]

const rows = rawData
</script>
