<script setup>

  import { ref, computed } from 'vue'

  import Cabecalho from './components/Cabecalho.vue';
  import Imputs from './components/Imputs.vue';
  import OperacaoBtn from './components/OperacaoBtn.vue';
  import Resultado from './components/Resultado.vue';

const num1 = ref(0)
const num2 = ref(0)
const operation = ref('+')

const result = computed(() => {
    switch (operation.value) {
        case '+':
            return num1.value + num2.value
        case '-':
            return num1.value - num2.value
        case '*':
            return num1.value * num2.value
        case '/':
            return num2.value !== 0 ? num1.value / num2.value : null
        default:
            return null
    }
})

</script>

<template>
    <div class="container">
    <Cabecalho />

    <div class="row align-items-stretch">
        <div class="col-8">
            <Imputs v-model:num1="num1" v-model:num2="num2" />
            <Resultado :result="result" />
        </div>

        <div class="col-4">
        <OperacaoBtn v-model:operation="operation" />
        </div>
    </div>
</div>
</template>

<style lang="scss">
@use './styles/main.scss';
</style>
