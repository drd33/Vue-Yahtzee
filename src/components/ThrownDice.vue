<template>
    <div>
        <ul v-if="localNumbers.length > 0">
            <li v-for="(number, index) in localNumbers" :key="index">
                {{ number }}
            </li>
        </ul>
        <button @click="rerollNumbers">Roll Dice</button>
    </div>
</template>

<script>
export default {
    props: {
        modelValue: Array,
    },
    computed: {
        localNumbers() {
            return this.modelValue;
        },
    },
    methods: {
        rerollNumbers() {
            const newNumbers = Array.from({length: 5}, () => Math.floor(Math.random() * 6) + 1);
            this.$emit('update:modelValue', newNumbers);
        },
    },
};
</script>
