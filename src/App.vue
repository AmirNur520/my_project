<template>
  <div class="wrapper">
      <PreloaderApp :loading="isLoading"></PreloaderApp>
      <div v-if="!isLoading">
  <h1 class="title__block">Учет затрат <i class="fa-solid fa-file-invoice-dollar"></i></h1>
  <BalanceApp :profits="profits" :expenses="expenses"></BalanceApp>
  <div class="forms__block">
    <ProfitApp @add-profit="add_profit"></ProfitApp>
    <ExpenseApp @add-expense="add_expense"></ExpenseApp>
    </div>
    <div class="lists__block">
      <ProfitList @del_profit="del_profit" :profits="profits"></ProfitList>
      <ExpenseList @del_expense="del_expense" :expenses="expenses"></ExpenseList>
      </div>
      <CategoryApp :expenses="expenses"></CategoryApp>
      <StatisticsApp :profits="profits" :expenses="expenses"></StatisticsApp>
      </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue'
import BalanceApp from './components/BalanceApp.vue'
import ProfitApp from './components/ProfitApp.vue'
import ExpenseApp from './components/ExpenseApp.vue'
import ExpenseList from './components/ExpenseList.vue'
import ProfitList from './components/ProfitList.vue'
import StatisticsApp from './components/StatisticsApp.vue'
import CategoryApp from './components/CategoryApp.vue'
import PreloaderApp from './components/PreloaderApp.vue'

const profits = ref([])
const expenses = ref([])
const isLoading = ref(true)

onMounted(() => {
  setTimeout(() => {
    isLoading.value = false
  }, 3000)

  const savedProf = localStorage.getItem('profits')
  const savedExp = localStorage.getItem('expenses')

  if (savedProf) {
    profits.value = JSON.parse(savedProf)
  }
  
  if (savedExp) {
    expenses.value = JSON.parse(savedExp)
  }
})

watch(profits, (upd) => {
  localStorage.setItem('profits', JSON.stringify(upd))
}, { deep: true })

watch(expenses, (upd) => {
  localStorage.setItem('expenses', JSON.stringify(upd))
}, { deep: true })

function add_profit(profit) {
  profits.value.push(profit)
}

function add_expense(expense) {
  expenses.value.push(expense)
}

function del_profit(id) {
  profits.value = profits.value.filter(p => p.id !== id)
}

function del_expense(id) {
  expenses.value = expenses.value.filter(e => e.id !== id)
}
</script>

<style>
.wrapper {
  min-height: 100vh;
  font-family: sans-serif;
  display: flex;
  flex-direction: column;
  gap: 20px;
  padding: 20px;
  box-sizing: border-box;
  animation: block 0.5s ease;
}
.title__block {
  text-align: center;
}
.forms__block, .lists__block {
  display: flex;
  margin-bottom: 20px;
  flex-wrap: wrap;
}
.forms__block > .card__block,
.lists__block > .card__block {
  flex: 1 1 48%;
  min-width: 280px;
}
@keyframes block {
  from {
    opacity: 0; 
    transform: translateY(-30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
@media screen and (max-width: 768px) {
  .forms__block,
  .lists__block {
    flex-direction: column;
    
  }

  .forms__block > .card__block,
  .lists__block > .card__block {
    flex: 1 1 100%;
  }

  h1 {
    font-size: 1.5rem;
    text-align: center;
  }

  input, select, button {
    font-size: 1rem;
    padding: 8px 12px;
  }

  li {
    font-size: 1rem;
  }
}
@media screen and (max-width: 480px) {
  .wrapper {
    padding: 10px;
  }

  .title__block {
    font-size: 1.8rem;
  }


  input, select, button {
    width: 100%;
  }

  li {
    flex-direction: column;
    align-items: flex-start;
    gap: 15px;
  }

  li button {
    width: 100%;
    text-align: center;
    font-size: 0.9rem;
  }
}
</style>