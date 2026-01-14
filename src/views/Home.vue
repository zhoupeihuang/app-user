<template>
  <div class="user-app">
    <h2>User Management (Sub-App)</h2>
    <el-table :data="tableData" style="width: 100%">
      <el-table-column prop="date" label="Date" width="180" />
      <el-table-column prop="name" label="Name" width="180" />
      <el-table-column prop="address" label="Address" />
      <el-table-column label="Operations">
        <template #default>
          <el-button size="small">Edit</el-button>
          <el-button size="small" type="danger">Delete</el-button>
        </template>
      </el-table-column>
    </el-table>
  </div>
</template>

<script setup lang="ts">
const tableData = [
  {
    date: '2024-05-01',
    name: 'Tom',
    address: 'No. 189, Grove St, Los Angeles',
  },
  {
    date: '2024-05-02',
    name: 'Jerry',
    address: 'No. 189, Grove St, Los Angeles',
  },
  {
    date: '2024-05-03',
    name: 'Spike',
    address: 'No. 189, Grove St, Los Angeles',
  },
]
</script>

<style scoped>
.user-app {
  padding: 20px;
}
</style>
