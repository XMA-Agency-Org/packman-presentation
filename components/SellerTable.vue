<template>
  <DataTable
    title="Sellers — 84 Records Exposed"
    :columns="columns"
    :rows="rows"
    href="https://docs.google.com/spreadsheets/d/1ivYhYwuMPNKU2yv3sxZG8BbvJfLXN_2X1ebWoG0s1vQ/edit?usp=sharing"
  />
</template>

<script setup>
import DataTable from './DataTable.vue'
import rawData from '../src/sellers.json'

const columns = [
  { key: 'id', label: '#' },
  { key: 'name', label: 'Name' },
  { key: 'email', label: 'Email' },
  { key: 'store', label: 'Store' },
  { key: 'phone', label: 'Phone' },
]

const rows = rawData
</script>
