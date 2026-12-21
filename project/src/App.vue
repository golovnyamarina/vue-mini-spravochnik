<script setup>
import { ref, computed, onMounted, watch } from 'vue'
import initialData from './employees.json'

const STORAGE_KEY = 'employees_db'

const employees = ref([])

const searchQuery = ref('')
const selectedDepartment = ref('')

const sortKey = ref('id')
const sortOrder = ref(1)

const newName = ref('')
const newDepartment = ref('IT')
const newSalary = ref('')
const errorMessage = ref('')

onMounted(() => {
  const saved = localStorage.getItem(STORAGE_KEY)
  if (saved) {
    employees.value = JSON.parse(saved)
  } else {
    employees.value = initialData
  }
})

watch(employees, (newVal) => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(newVal))
}, { deep: true })

const sortBy = (key) => {
  if (sortKey.value === key) {
    sortOrder.value *= -1
  } else {
    sortKey.value = key
    sortOrder.value = 1
  }
}

const filteredAndSortedEmployees = computed(() => {
  return employees.value
    .filter((emp) => {
      const matchesName = emp.name.toLowerCase().includes(searchQuery.value.toLowerCase().trim())
      const matchesDept = selectedDepartment.value === '' || emp.department === selectedDepartment.value
      return matchesName && matchesDept
    })
    .sort((a, b) => {
      const valA = a[sortKey.value]
      const valB = b[sortKey.value]
      if (valA < valB) return -1 * sortOrder.value
      if (valA > valB) return 1 * sortOrder.value
      return 0
    })
})

const totalEmployees = computed(() => employees.value.length)

const averageSalary = computed(() => {
  if (employees.value.length === 0) return 0
  const sum = employees.value.reduce((acc, emp) => acc + Number(emp.salary), 0)
  return Math.round(sum / employees.value.length)
})

const addEmployee = () => {
  errorMessage.value = ''

  if (!newName.value.trim()) {
    errorMessage.value = 'Ошибка: Имя не должно быть пустым'
    return
  }

  if (!newSalary.value || Number(newSalary.value) <= 0) {
    errorMessage.value = 'Ошибка: Зарплата должна быть больше 0'
    return
  }

  const nextId = employees.value.length > 0 
    ? Math.max(...employees.value.map(e => e.id)) + 1 
    : 1

  employees.value.push({
    id: nextId,
    name: newName.value.trim(),
    department: newDepartment.value,
    salary: Number(newSalary.value)
  })

  newName.value = ''
  newDepartment.value = 'IT'
  newSalary.value = ''
}

const deleteEmployee = (id) => {
  if (confirm('Точно удалить сотрудника?')) {
    employees.value = employees.value.filter(emp => emp.id !== id)
  }
}
</script>
<template>
  <div>
    <h1>Справочник сотрудников</h1>
    <p>
      <strong>Всего сотрудников: {{ totalEmployees }}</strong> | 
      <strong>Средняя зарплата: {{ averageSalary }} ₽</strong>
    </p>
    <hr />
    <div>
      <input 
        v-model="searchQuery" 
        type="text" 
        placeholder="Поиск по имени..." 
      />

      <select v-model="selectedDepartment">
        <option value="">Все отделы</option>
        <option value="IT">IT</option>
        <option value="HR">HR</option>
        <option value="Sales">Sales</option>
      </select>
    </div>

    <br />

    <table border="1" cellpadding="8" cellspacing="0">
      <thead>
        <tr>
          <th @click="sortBy('id')" style="cursor: pointer">
            ID {{ sortKey === 'id' ? (sortOrder === 1 ? '▲' : '▼') : '' }}
          </th>
          <th @click="sortBy('name')" style="cursor: pointer">
            Имя {{ sortKey === 'name' ? (sortOrder === 1 ? '▲' : '▼') : '' }}
          </th>
          <th @click="sortBy('department')" style="cursor: pointer">
            Отдел {{ sortKey === 'department' ? (sortOrder === 1 ? '▲' : '▼') : '' }}
          </th>
          <th @click="sortBy('salary')" style="cursor: pointer">
            Зарплата {{ sortKey === 'salary' ? (sortOrder === 1 ? '▲' : '▼') : '' }}
          </th>
          <th>Действие</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="emp in filteredAndSortedEmployees" :key="emp.id">
          <td>{{ emp.id }}</td>
          <td>{{ emp.name }}</td>
          <td>{{ emp.department }}</td>
          <td>{{ emp.salary }}</td>
          <td>
            <button @click="deleteEmployee(emp.id)">Удалить</button>
          </td>
        </tr>
        <tr v-if="filteredAndSortedEmployees.length === 0">
          <td colspan="5">Ничего не найдено</td>
        </tr>
      </tbody>
    </table>

    <hr />


    <h3>Добавить сотрудника</h3>
    <form @submit.prevent="addEmployee">
      <input v-model="newName" type="text" placeholder="Имя и фамилия" />
      
      <select v-model="newDepartment">
        <option value="IT">IT</option>
        <option value="HR">HR</option>
        <option value="Sales">Sales</option>
      </select>

      <input v-model.number="newSalary" type="number" placeholder="Зарплата" />

      <button type="submit">Добавить</button>
    </form>
    <p v-if="errorMessage" style="color: red">{{ errorMessage }}</p>
  </div>
</template>