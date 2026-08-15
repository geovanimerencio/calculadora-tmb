<template>
  <div class="container">
    <div class="calculadora">
      <h1>Calculadora de TMB</h1>

      <p class="descricao">
        Descubra sua Taxa Metabólica Basal e uma estimativa
        das calorias necessárias para manter seu peso.
      </p>

      <form @submit.prevent="calcularTMB">

        <div class="campo">
          <label>Sexo</label>

          <select v-model="sexo">
            <option value="">Selecione</option>
            <option value="masculino">Masculino</option>
            <option value="feminino">Feminino</option>
          </select>
        </div>

        <div class="campo">
          <label>Idade</label>

          <input
            type="number"
            v-model.number="idade"
            placeholder="Ex: 34"
            min="1"
          />
        </div>

        <div class="campo">
          <label>Peso (kg)</label>

          <input
            type="number"
            v-model.number="peso"
            placeholder="Ex: 80"
            min="1"
            step="0.1"
          />
        </div>

        <div class="campo">
          <label>Altura (cm)</label>

          <input
            type="number"
            v-model.number="altura"
            placeholder="Ex: 165"
            min="50"
            step="0.1"
          />
        </div>

        <div class="campo">
          <label>Nível de atividade</label>

          <select v-model.number="atividade">
            <option value="1.2">
              Sedentário
            </option>

            <option value="1.375">
              Pouco ativo
            </option>

            <option value="1.55">
              Moderadamente ativo
            </option>

            <option value="1.725">
              Muito ativo
            </option>

            <option value="1.9">
              Extremamente ativo
            </option>
          </select>
        </div>

        <button type="submit">
          Calcular TMB
        </button>

      </form>

      <div v-if="resultado" class="resultado">

        <h2>Resultado</h2>

        <div class="card-resultado">
          <span>Sua TMB</span>

          <strong>
            {{ resultado.tmb.toFixed(0) }}
            kcal/dia
          </strong>
        </div>

        <div class="card-resultado">
          <span>Calorias para manutenção</span>

          <strong>
            {{ resultado.manutenção.toFixed(0) }}
            kcal/dia
          </strong>
        </div>

        <div class="card-resultado">
          <span>Déficit aproximado de 500 kcal</span>

          <strong>
            {{ resultado.deficit.toFixed(0) }}
            kcal/dia
          </strong>
        </div>

      </div>

      <p v-if="erro" class="erro">
        {{ erro }}
      </p>

    </div>
  </div>
</template>

<script>
export default {
  name: "App",

  data() {
    return {
      sexo: "",
      idade: null,
      peso: null,
      altura: null,
      atividade: 1.2,

      resultado: null,
      erro: ""
    };
  },

  methods: {
    calcularTMB() {

      this.erro = "";
      this.resultado = null;

      if (
        !this.sexo ||
        !this.idade ||
        !this.peso ||
        !this.altura
      ) {
        this.erro = "Preencha todos os campos.";
        return;
      }

      let tmb;

      if (this.sexo === "masculino") {

        tmb =
          (10 * this.peso) +
          (6.25 * this.altura) -
          (5 * this.idade) +
          5;

      } else {

        tmb =
          (10 * this.peso) +
          (6.25 * this.altura) -
          (5 * this.idade) -
          161;
      }

      const manutenção = tmb * this.atividade;

      const deficit = manutenção - 500;

      this.resultado = {
        tmb,
        manutenção,
        deficit
      };
    }
  }
};
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #f1f5f9;
}

.container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.calculadora {
  width: 100%;
  max-width: 500px;
  background: white;
  padding: 30px;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
}

h1 {
  text-align: center;
  margin-bottom: 10px;
}

.descricao {
  text-align: center;
  color: #666;
  margin-bottom: 25px;
  line-height: 1.5;
}

.campo {
  margin-bottom: 18px;
}

label {
  display: block;
  margin-bottom: 7px;
  font-weight: bold;
}

input,
select {
  width: 100%;
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 16px;
}

input:focus,
select:focus {
  outline: none;
  border-color: #2563eb;
}

button {
  width: 100%;
  padding: 14px;
  border: none;
  border-radius: 8px;
  background: #2563eb;
  color: white;
  font-size: 17px;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  background: #1d4ed8;
}

.resultado {
  margin-top: 30px;
}

.resultado h2 {
  text-align: center;
  margin-bottom: 15px;
}

.card-resultado {
  background: #f8fafc;
  border-left: 5px solid #2563eb;
  padding: 15px;
  margin-bottom: 12px;
  border-radius: 8px;
}

.card-resultado span {
  display: block;
  color: #555;
  margin-bottom: 5px;
}

.card-resultado strong {
  font-size: 21px;
}

.erro {
  margin-top: 20px;
  padding: 12px;
  background: #fee2e2;
  color: #b91c1c;
  border-radius: 8px;
  text-align: center;
}
</style>