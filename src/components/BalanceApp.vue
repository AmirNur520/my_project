<template>
    <div class="card__block balance__block">
    <h1>Баланс<i class="fa-solid fa-wallet"></i></h1>
    <p>Доход: {{ totalProfit }} $</p>
    <p>Расход: {{ totalExpense }} $</p>
    <p>Баланс: {{ balance }} $</p>
    <p v-if="maxExpence">Максимальный расход: {{ maxExpence.category }} - {{ maxExpence.amount }} $</p>
    </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
    profits: Array,
    expenses: Array
})
const totalProfit = computed(() => 
    props.profits.reduce((s, p) => s + p.amount, 0))
const totalExpense = computed(() => 
    props.expenses.reduce((s, e) => s + e.amount, 0))
const balance = computed(() => 
    totalProfit.value - totalExpense.value)
const maxExpence = computed(() => 
    props.expenses.length ? props.expenses.reduce((a, b) => a.amount > b.amount? a : b) : null)
</script>

<style>
.card__block {
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
    transition: all 0.3s ease;
    margin: 15px 0;
}
.card__block:hover {
    transform: translateY(-5px);
    box-shadow: 0 6px 18px rgba(0, 0, 0, 0.25);
}
.balance__block {
    padding: 15px;
    background: linear-gradient(135deg, rgba(241, 196, 15, 0.15), rgba(243, 156, 18, 0.25));
    border: 1px solid rgba(241, 196, 15, 0.4);
    border-radius: 10px;
    color: #f1c40f;
}
p {
    font-size: 1.2rem;
}
h1 i {
    margin-left: 10px;
    font-size: 2.5rem;
}
</style>