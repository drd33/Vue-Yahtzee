<template>
    <div>
        <ThrownDice v-model="randomNumbers" />
        <ScoreTable :diceRolls="randomNumbers" />
    </div>
</template>

<script>
import ScoreTable from './components/ScoreTable.vue';
import ThrownDice from './components/ThrownDice.vue';

export default {
    components: {ThrownDice, ScoreTable},
    data() {
        return {
            randomNumbers: [],
        };
    },
    methods: {
        getRandomNumber() {
            return Math.floor(Math.random() * 6) + 1;
        },
    },
};
</script>
