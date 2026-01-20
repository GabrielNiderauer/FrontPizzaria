<template>
  <Message :msg="msg" v-show="msg" />
  <div id="pizza-table">
    <div>
      <div id="pizza-table-heading">
        <div class="order-id">#:</div>
        <div>Cliente:</div>
        <div>Massa:</div>
        <div>Sabor:</div>
        <div>Opcionais:</div>
        <div>Ações:</div>
      </div>
    </div>
    <div id="pizza-table-rows">
      <div class="pizza-table-row" v-for="pizza in pizzas" :key="pizza.id">
        <div class="order-number">{{ pizza.id }}</div>
        <div>{{ pizza.nome }}</div>
        <div>{{ pizza.massa }}</div>
        <div>{{ pizza.sabor }}</div>
        <div>
          <ul v-for="(opcional, index) in pizza.opcionais" :key="index">
            <li>{{ opcional }}</li>
          </ul>
        </div>
        <div>
          <select name="status" class="status" @change="updatePizza($event, pizza.id)">
            <option
              :value="s.tipo"
              v-for="s in status"
              :key="s.id"
              :selected="pizza.status == s.tipo"
            >
              {{ s.tipo }}
            </option>
          </select>
          <button class="delete-btn" @click="deletePizza(pizza.id)">Cancelar</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import Message from '../components/Message.vue'

export default {
  name: "DashPedidos",
  components: {
    Message
  },
  data() {
    return {
      pizzas: null,
      pizza_id: null,
      status: [],
      msg: null
    };
  },
  methods: {
    async getPedidos() {
      const req = await fetch('http://localhost:3000/pizzas');
      const data = await req.json();
      this.pizzas = data;
      this.getStatus();
    },
    async getStatus() {
      const req = await fetch('http://localhost:3000/status');
      const data = await req.json();
      this.status = data;
    },
    async deletePizza(id) {
      const req = await fetch(`http://localhost:3000/pizzas/${id}`, {
        method: "DELETE"
      });
      const res = await req.json();
      this.getPedidos();
      this.msg = "Pedido cancelado com sucesso!";
      setTimeout(() => (this.msg = ""), 3000);
    },
    async updatePizza(event, id) {
      const option = event.target.value;
      const dataJson = JSON.stringify({ status: option });

      const req = await fetch(`http://localhost:3000/pizzas/${id}`, {
        method: "PATCH",
        headers: { "Content-Type": "application/json" },
        body: dataJson
      });

      const res = await req.json();
      this.msg = "Status do pedido atualizado!";
      setTimeout(() => (this.msg = ""), 3000);
    }
  },
  mounted() {
    this.getPedidos();
  }
};
</script>

<style scoped>
#pizza-table {
  max-width: 1200px;
  margin: 0 auto;
}

#pizza-table-heading,
#pizza-table-rows,
.pizza-table-row {
  display: flex;
  flex-wrap: wrap;
}

#pizza-table-heading {
  font-weight: bold;
  padding: 12px;
  border-bottom: 3px solid #333;
}

.pizza-table-row {
  width: 100%;
  padding: 12px;
  border-bottom: 1px solid #CCC;
}

#pizza-table-heading div,
.pizza-table-row div {
  width: 19%;
}

#pizza-table-heading .order-id,
.pizza-table-row .order-number {
  width: 5%;
}

select {
  padding: 12px 6px;
  margin-right: 12px;
}

.delete-btn {
  background-color: #222;
  color: #fcba03;
  font-weight: bold;
  border: 2px solid #222;
  padding: 10px;
  font-size: 16px;
  cursor: pointer;
  transition: .5s;
}

.delete-btn:hover {
  background-color: transparent;
  color: #222;
}
</style>
