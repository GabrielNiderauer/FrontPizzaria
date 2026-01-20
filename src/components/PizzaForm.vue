<template>
  <div class="pizza-form-container">
    <Message :msg="msg" v-show="msg" />

    <h2>Monte a sua pizza:</h2>

    <form @submit.prevent="criarPizza">
      <div class="form-group">
        <label for="nome">Nome do cliente:</label>
        <input type="text" id="nome" v-model="nome" placeholder="Digite o seu nome" />
      </div>

      <div class="form-group">
        <label for="massa">Escolha a massa:</label>
        <select id="massa" v-model="massa">
          <option disabled value="">Selecione</option>
          <option v-for="massa in massas" :key="massa.id" :value="massa.tipo">
            {{ massa.tipo }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label for="sabor">Escolha o sabor da sua pizza:</label>
        <select id="sabor" v-model="sabor">
          <option disabled value="">Selecione</option>
          <option v-for="sabor in sabores" :key="sabor.id" :value="sabor.tipo">
            {{ sabor.tipo }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label>Escolha opcionais de borda:</label>
        <div v-for="op in opcionais" :key="op.id">
          <label>
            <input
              type="checkbox"
              :value="op.tipo"
              v-model="opcionaisSelecionados"
            />
            {{ op.tipo }}
          </label>
        </div>
      </div>

      <button type="submit">Criar minha pizza!</button>
    </form>
  </div>
</template>

<script>
import Message from '../components/Message.vue'

export default {
  name: "PizzaForm",
  components: {
    Message
  },
  data() {
    return {
      nome: "",
      massa: "",
      sabor: "",
      massas: [],
      sabores: [],
      opcionais: [],
      opcionaisSelecionados: [],
      msg: ""
    };
  },
  methods: {
    async carregarOpcoes() {
      try {
        const [resMassas, resSabores, resOpcionais] = await Promise.all([
          fetch("http://localhost:3000/massa"),
          fetch("http://localhost:3000/sabores"),
          fetch("http://localhost:3000/opcionais")
        ]);

        this.massas = await resMassas.json();
        this.sabores = await resSabores.json();
        this.opcionais = await resOpcionais.json();
      } catch (erro) {
        console.error("Erro ao buscar dados:", erro);
      }
    },
    async criarPizza() {
      const data = {
        nome: this.nome,
        massa: this.massa,
        sabor: this.sabor,
        opcionais: this.opcionaisSelecionados,
        status: "Solicitado"
      };

      try {
        const res = await fetch("http://localhost:3000/pizzas", {
          method: "POST",
          headers: { "Content-type": "application/json" },
          body: JSON.stringify(data)
        });

        const resultado = await res.json();
        console.log(resultado);

        this.msg = "Pedido realizado com sucesso!";
        setTimeout(() => (this.msg = ""), 3000);

        this.nome = "";
        this.massa = "";
        this.sabor = "";
        this.opcionaisSelecionados = [];

      } catch (erro) {
        console.error("Erro ao criar pizza:", erro);
      }
    }
  },
  mounted() {
    this.carregarOpcoes();
  }
};
</script>

<style scoped>
.pizza-form-container {
  max-width: 400px;
  margin: 50px auto;
  padding: 20px;
  border: 2px solid rgb(0, 0, 0);
  border-radius: 8px;
  text-align: left;
}

h2 {
  text-align: center;
  margin-bottom: 20px;
}

.form-group {
  margin-bottom: 15px;
}

label {
  display: block;
  font-weight: bold;
  margin-bottom: 5px;
}

input[type="text"],
select {
  width: 100%;
  padding: 8px;
  box-sizing: border-box;
}

button {
  display: block;
  width: 100%;
  padding: 10px;
  background-color: #1e1e1e;
  color: white;
  border: none;
  cursor: pointer;
}

button:hover {
  background-color: #333;
}
</style>
