<script>
export default {
    data() {
        return {
            playerChoice: '',
            computerChoice: '',
            result: '',
            wins: 0,
            losses: 0,
            draws: 0,
            choices: ['Камень', 'Ножницы', 'Бумага']
        }
    },

    methods: {
        play(choice) {
            this.playerChoice = choice

            const randomIndex = Math.floor(
                Math.random() * this.choices.length
            )

            this.computerChoice = this.choices[randomIndex]

            if (this.playerChoice === this.computerChoice) {
                this.result = 'Ничья!'
                this.draws++
            }
            else if (
                (choice === 'Камень' && this.computerChoice === 'Ножницы') ||
                (choice === 'Ножницы' && this.computerChoice === 'Бумага') ||
                (choice === 'Бумага' && this.computerChoice === 'Камень')
            ) {
                this.result = 'Ты победил!'
                this.wins++
            }
            else {
                this.result = 'Ты проиграл!'
                this.losses++
            }
        },

        resetGame() {
            this.playerChoice = ''
            this.computerChoice = ''
            this.result = ''
            this.wins = 0
            this.losses = 0
            this.draws = 0
        }
    }
}
</script>

<template>
    <div id="app">
        <h1>Камень, ножницы, бумага</h1>

        <p>Выбери свой вариант:</p>

        <div class="buttons">
            <button @click="play('Камень')">Камень</button>
            <button @click="play('Ножницы')">Ножницы</button>
            <button @click="play('Бумага')">Бумага</button>
        </div>

        <div class="result" v-if="playerChoice">
            <h2>Результат раунда</h2>

            <p>Ты выбрал: {{ playerChoice }}</p>
            <p>Компьютер выбрал: {{ computerChoice }}</p>

            <h3>{{ result }}</h3>
        </div>

        <div class="score">
            <h2>Счёт</h2>
            <p>Победы: {{ wins }}</p>
            <p>Поражения: {{ losses }}</p>
            <p>Ничьи: {{ draws }}</p>
        </div>

        <button class="reset" @click="resetGame">
            Начать заново
        </button>
    </div>
</template>
