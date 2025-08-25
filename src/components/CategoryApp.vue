<template>
  <div class="card__block categories__block">
    <h1>Расходы по категориям</h1>
    <div v-for="(items, category) in grouped" :key="category" class="category">
      <h3>{{ category }}</h3>
      <ul>
        <li v-for="e in items" :key="e.id">
          {{ e.amount }} $ — {{ e.date }}
        </li>
      </ul>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  expenses: Array
})

const grouped = computed(() => {
  const groups = {}
  props.expenses.filter(e => e && e.category).forEach(e => {
    if (!groups[e.category]) groups[e.category] = []
    groups[e.category].push(e)
  })
  return groups
})
</script>

<style>
.categories__block {
  background: linear-gradient(135deg, rgba(52, 152, 219, 0.15), rgba(41, 128, 185, 0.25));
  padding: 15px;
  border-radius: 10px;
}
.category {
  margin-bottom: 15px;
}
.category li {
    font-size: 1.2rem;
}
.category h3 {
  margin: 0 0 8px;
  color: #2980b9;
}
</style>
