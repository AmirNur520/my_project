<template>
    <div class="card__block profit_block">
        <h1>Доходы</h1>
        <transition-group tag="ul" name="list">
            <li v-for="p in profits" :key="p.id">
                {{ p.amount }}$ - {{ p.date }}
                <button class="btn_green" @click="$emit('del_profit', p.id)"><i class="fa-solid fa-trash"></i>Удалить</button>
            </li>
        </transition-group>
    </div>
</template>

<script setup>
defineProps({ profits: Array})
defineEmits(['del_profit'])
</script>

<style>
ul {
    list-style-type: none;
    padding: 0;
}
li {
    font-size: 1.2rem;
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
.profit_block {
    padding: 15px;
    background: linear-gradient(135deg, rgba(39, 174, 96, 0.1), rgba(46, 204, 113, 0.2));
    border: 1px solid rgba(39, 174, 96, 0.35);
    border-radius: 10px;
    color: #2ecc71;
}
.profit_block li {
    font-size: 1.2rem;
}
.btn_green {
    background: #75ef4c;
    padding: 10px 15px;
    border: none;
    font-size: 1.3rem;
    border-radius: 10px;
    color: #ffffff;
    font-weight: bold;
    cursor: pointer;
    transition: 0.3s;
}
.btn_green i {
    margin-right: 10px;
    font-size: 1.2rem;
}
.btn_green:hover {
    background: #4bc92c;
}
.btn_green:active {
    transform: scale(0.95);
}
</style>