<script setup>
const operation = defineModel('operation', { default: '+' })

const operations = [
    { value: '+', label: 'Soma' },
    { value: '-', label: 'Subtração' },
    { value: '*', label: 'Multiplicação' },
    { value: '/', label: 'Divisão' }
]
</script>

<template>
    <div class="row">
        <div class="col-md-6 offset-md-3">
            <div class="card mt-5">
                <div class="card-body">
                    <div class="operationBtn">
                            <div class="operation-select">
                                <label for="operationInput">Escolha uma operação:</label>

                                <select
                                    id="operationInput"
                                    class="form-select"
                                    v-model="operation"
                                >
                                    <option
                                        v-for="item in operations"
                                        :key="item.value"
                                        :value="item.value"
                                    >
                                        {{ item.value }} {{ item.label }}
                                    </option>
                                </select>
                            </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped lang="scss">
@use '../styles/main.scss';
</style>