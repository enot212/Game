<template>
  <div class="game">
    <h1>Игра: Быки и Коровы</h1>

    <div v-if="!gameOver">
      <input
          v-model="guess"
          maxlength="4"
          placeholder="Введите число"
          @keyup.enter="checkGuess"
      />
      <button @click="checkGuess">Проверить</button>

      <ul>
        <li v-for="(item, index) in attempts" :key="index">
          {{ item.number }} → 🐂 {{ item.bulls }} | 🐄 {{ item.cows }}
        </li>
      </ul>
    </div>

    <div v-else>
      <h2>🎉 Поздравляем! Загаданное число: {{ secret }}</h2>
      <button @click="resetGame">Играть снова</button>
    </div>
  </div>
</template>

<script>
export default {
  name: "BullsAndCows",
  data() {
    return {
      secret: "", // загаданное число
      guess: "",
      attempts: [],
      gameOver: false,
    };
  },
  mounted() {
    this.generateSecret();
  },
  methods: {
    generateSecret() {
      this.secret = "";
      for (let i = 0; i < 4; i++) {
        this.secret += Math.floor(Math.random() * 10).toString();
      }
      console.log("Секретное число:", this.secret); // для отладки
    },
    checkGuess() {
      if (this.guess.length !== 4 || isNaN(this.guess)) {
        alert("Введите корректное 4-значное число!");
        return;
      }

      let bulls = 0;
      let cows = 0;

      for (let i = 0; i < 4; i++) {
        if (this.guess[i] === this.secret[i]) {
          bulls++;
        } else if (this.secret.includes(this.guess[i])) {
          cows++;
        }
      }

      this.attempts.push({
        number: this.guess,
        bulls,
        cows,
      });

      if (bulls === 4) {
        this.gameOver = true;
      }

      this.guess = "";
    },
    resetGame() {
      this.attempts = [];
      this.gameOver = false;
      this.generateSecret();
    },
  },
};
</script>

<style scoped>
.game {
  max-width: 400px;
  margin: auto;
  text-align: center;
}
input {
  padding: 5px;
  font-size: 16px;
  margin-right: 10px;
}
button {
  padding: 5px 10px;
  font-size: 16px;
  cursor: pointer;
}
ul {
  list-style: none;
  padding: 0;
}
</style>
