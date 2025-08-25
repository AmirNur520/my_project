<template>
    <div class="card__block profit__block">
        <h1>Добавление дохода</h1>
        <form @submit.prevent="submit">
            <input type="number" v-model.number="amount" placeholder="Сумма" />
            <button><i class="fa-solid fa-circle-plus"></i>Добавить</button>
        </form>
    </div>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add-profit'])
const amount = ref('')

function submit() {
    emit('add-profit', { id: Date.now(), amount: amount.value, date: new Date().toLocaleDateString() })
    amount.value = ''
}
</script>

<style>
.profit__block {
    padding: 15px;
    background: linear-gradient(135deg, rgba(46, 204, 113, 0.15), rgba(39, 174, 96, 0.25));
    border: 1px solid rgba(46, 204, 113, 0.4);
    border-radius: 10px;
    color: #2ecc71;
}
</style>