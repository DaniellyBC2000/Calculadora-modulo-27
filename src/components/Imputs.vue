<script setup>
const num1 = defineModel('num1', { default: 0 })
const num2 = defineModel('num2', { default: 0 })
</script>

<template>
    <div class="row">
        <div class="col-md-6 offset-md-3">
            <div class="card mt-5">
                <div class="card-body">
                    <div class="inputs-number">
                        <div class="inputs-number-card">
                            <div class="form">
                                <div class="form-group">
                                    <label for="numberInput">Insira o primeiro número:</label>
                                    <input type="number" class="form-control" id="numberInput" placeholder="1,2,3..."
                                        v-model.number="num1" />
                                </div>
                                <div class="form-group">
                                    <label for="stepInput">Insira o segundo número:</label>
                                    <input type="number" class="form-control" id="stepInput" placeholder="1,2,3..."
                                        v-model.number="num2" />
                                </div>
                            </div>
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