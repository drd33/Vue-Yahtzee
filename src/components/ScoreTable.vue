<template>
    <div>
        <h3>Yahtzee Score Table</h3>
        <table border="1">
            <tr>
                <th>Category</th>
                <th>Score</th>
            </tr>
            <tr v-for="(score, category) in scores" :key="category">
                <td>{{ category }}</td>
                <td>{{ score }}</td>
            </tr>
            <tr>
                <td><strong>Total Score</strong></td>
                <td>
                    <strong>{{ totalScore }}</strong>
                </td>
            </tr>
        </table>
    </div>
</template>

<script>
export default {
    props: {
        diceRolls: Array,
    },
    computed: {
        scores() {
            const counts = this.diceRolls.reduce((acc, roll) => {
                acc[roll] = (acc[roll] || 0) + 1;
                return acc;
            }, {});

            const scoreCategories = {
                Ones: (counts[1] || 0) * 1,
                Twos: (counts[2] || 0) * 2,
                Threes: (counts[3] || 0) * 3,
                Fours: (counts[4] || 0) * 4,
                Fives: (counts[5] || 0) * 5,
                Sixes: (counts[6] || 0) * 6,
                'Three of a Kind': this.threeOfAKind(counts) ? this.sumOfDice() : 0,
                'Four of a Kind': this.fourOfAKind(counts) ? this.sumOfDice() : 0,
                'Full House': this.fullHouse(counts) ? 25 : 0,
                'Small Straight': this.smallStraight() ? 30 : 0,
                'Large Straight': this.largeStraight() ? 40 : 0,
                Yahtzee: this.yahtzee(counts) ? 50 : 0,
                Chance: this.sumOfDice(),
            };

            return scoreCategories;
        },
        totalScore() {
            return Object.values(this.scores).reduce((total, score) => total + score, 0);
        },
    },
    methods: {
        sumOfDice() {
            return this.diceRolls.reduce((a, b) => a + b, 0);
        },
        threeOfAKind(counts) {
            return Object.values(counts).some(count => count >= 3);
        },
        fourOfAKind(counts) {
            return Object.values(counts).some(count => count >= 4);
        },
        fullHouse(counts) {
            const values = Object.values(counts);
            return values.includes(3) && values.includes(2);
        },
        smallStraight() {
            const straights = [1, 2, 3, 4, 5, 2, 3, 4, 5, 6];
            return straights.some((start, index) => {
                return index < 3 && [start, start + 1, start + 2, start + 3].every(num => this.diceRolls.includes(num));
            });
        },
        largeStraight() {
            return (
                this.diceRolls.includes(2) &&
                this.diceRolls.includes(3) &&
                this.diceRolls.includes(4) &&
                this.diceRolls.includes(5) &&
                (this.diceRolls.includes(1) || this.diceRolls.includes(6))
            );
        },
        yahtzee(counts) {
            return Object.values(counts).some(count => count === 5);
        },
    },
};
</script>
