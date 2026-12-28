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
                        <h2 class="text-center">Escolha uma operação</h2>

                        <div class="operation-options">
                            <button
                                v-for="item in operations"
                                :key="item.value"
                                type="button"
                                class="operation-option"
                                :class="{ selected: operation === item.value }"
                                :aria-pressed="operation === item.value"
                                @click="operation = item.value"
                            >
                                <span class="operation-symbol">{{ item.value }}</span>
                                <span class="operation-label">{{ item.label }}</span>
                                <span v-if="operation === item.value">✓</span>
                            </button>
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