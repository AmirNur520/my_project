<template>
    <div class="card__block statistics__block">
        <h1>Статистика по категориям</h1>
        <ul>
            <li v-for="(sum, category) in stats" :key="category">
                {{ category }} : {{ sum }} $
            </li>
        </ul>
    </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
    expenses: {
        type: Array,
        default: () => []
    }
})

const stats = computed(() => {
    const stat = {}
    props.expenses.filter(e => e && e.category).forEach(expense => {
        if (!stat[expense.category]) {
            stat[expense.category] = 0
        }
        stat[expense.category] += expense.amount
    })
    return stat
})
</script>

<style>
ul {
    list-style-type: none;
    padding: 0;
}
li {
    margin-bottom: 5px;
    font-weight: bold;
}
.statistics__block {
    padding: 15px;
    background: linear-gradient(135deg, rgba(52, 152, 219, 0.15), rgba(41, 128, 185, 0.25));
    border: 1px solid rgba(46, 204, 113, 0.3);
    border-radius: 10px;
    margin-top: 30px;
    color: #3498db;
}
.statistics__block li {
    font-size: 1.3rem;
}
</style>