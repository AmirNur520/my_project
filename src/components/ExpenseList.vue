<template>
    <div class="card__block expense_block">
        <h1>Расходы</h1>
        <transition-group tag="ul" name="list">
            <li v-for="e in expenses" :key="e.id">
                <i v-if="e.category === 'Еда'" class="fa-solid fa-utensils"></i>
                <i v-else-if="e.category === 'Транспорт'" class="fa-solid fa-bus"></i>
                <i v-else-if="e.category === 'Одежда'" class="fa-solid fa-shirt"></i>
                <i v-else-if="e.category === 'Остальное'" class="fa-solid fa-list"></i>
                {{ e.category }}: {{ e.amount }}$ - {{ e.date }}
                <button class="btn_red" @click="$emit('del_expense', e.id)"><i class="fa-solid fa-trash"></i>Удалить</button>
            </li>
        </transition-group>
    </div>
</template>

<script setup>
defineProps({ expenses: Array})
defineEmits(['del_expense'])
</script>

<style>
ul {
    list-style-type: none;
    padding: 0;
}
li {
    display: flex;
    align-items: center;
    gap: 15px;
    margin-top: 20px;
}
li i {
    font-size: 2rem;
}
.list-enter-active, .list-leave-active {
    transition: all 0.4s ease;
}
.list-enter-from {
    opacity: 0;
    transform: translateY(20px);
}
.list-leave-to {
    opacity: 0;
    transform: translateY(-20px);
}
.expense_block {
    padding: 15px;
    background: linear-gradient(135deg, rgba(192, 57, 43, 0.1), rgba(231, 76, 60, 0.2));
    border: 1px solid rgba(192, 57, 43, 0.35);
    border-radius: 10px;
    color: #c0392b;
}
.expense_block li {
    font-size: 1.3rem;
}
.btn_red {
    background: #ef6d4c;
    padding: 10px 15px;
    border: none;
    font-size: 1.3rem;
    border-radius: 10px;
    color: #ffffff;
    font-weight: bold;
    cursor: pointer;
    transition: 0.3s;
}
.btn_red i {
    margin-right: 10px;
    font-size: 1.2rem;
}
.btn_red:hover {
    background: #dd5533;
}
.btn_red:active {
    transform: scale(0.95);
}
</style>