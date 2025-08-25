<template>
    <div class="card__block expense__block">
        <h1>Добавление расхода</h1>
        <form @submit.prevent="submit">
            <input type="number" v-model.number="amount" placeholder="Сумма" />
            <select v-model="category">
                <option>Еда</option>
                <option>Одежда</option>
                <option>Транспорт</option>
                <option>Остальное</option>
            </select>
            <button><i class="fa-solid fa-circle-minus"></i>Добавить</button>
        </form>
    </div>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add-expense'])
const amount = ref('')
const category = ref('Еда')

function submit() {
    emit('add-expense', {id: Date.now(), amount: amount.value, category: category.value, date: new Date().toLocaleDateString()})
    amount.value = ''
}
</script>

<style>
.forms__block {
    background: rgba(255, 255, 255, 0.1);
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    display: flex;
    flex-direction: column;
    gap: 10px;
    box-shadow: 0 8px 20px rgba(0, 0, 0, 0.4);
    transition: all 0.3s ease;
}
.forms__block:hover {
    transform: translateY(-3px);
    box-shadow: 0 12px 25px rgba(0, 0, 0, 0.6);
}
input, select {
    width: 100%;
    padding: 10px;
    border-radius: 10px;
    border: 1px solid #cccccc;
    text-align: center;
    margin-bottom: 15px;
    box-sizing: border-box;
    font-size: 1.3rem;
}
input::-webkit-inner-spin-button,
input::-webkit-outer-spin-button {
    -webkit-appearance: none;
}
input:focus, select:focus {
    border-color: #007bff;
    outline: none;
}
button {
    background: #4cafef;
    padding: 10px 15px;
    border: none;
    font-size: 1.2rem;
    border-radius: 10px;
    color: #ffffff;
    font-weight: bold;
    cursor: pointer;
    transition: all 0.3s;
}
button i {
    margin-right: 5px;
    font-size: 1.2rem;
}
button:hover {
    background: #2196f3;
}
.expense__block {
    padding: 15px;
    background: linear-gradient(135deg, rgba(231, 76, 60, 0.15), rgba(192, 57, 43, 0.25));
    border: 1px solid rgba(231, 76, 60, 0.4);
    border-radius: 10px;
    color: #e74c3c;
}
</style>