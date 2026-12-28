<script setup>
defineProps({
    result: {
        type: Number,
        default: null
    }
})
</script>

<template>
    <div class="row">
        <div class="col-md-6 offset-md-3">
            <div class="card mt-5">
                <div class="card-body">
                    <main>
                        <!--card resultado-->
                        <div class="result-card">
                            <h2 class="text-center">Resultado: {{ result ?? '-' }}</h2>
                        </div>
                    </main>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped lang="scss">
@use '../styles/main.scss';
</style>