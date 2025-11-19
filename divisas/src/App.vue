<template>
  <div class="app">
    <div class="card">
      <h1>Convertidor de divisas</h1>
      <p class="subtitle">Cotizaciones actualizadas en tiempo real</p>

      <div class="field">
        <label>Monto</label>
        <input
          type="number"
          v-model.number="amount"
          min="0"
          placeholder="Escribe un monto"
        />
      </div>

      <div class="row">
        <div class="field">
          <label>De</label>
          <select v-model="from">
            <option v-for="c in currencies" :key="c.code" :value="c.code">
              {{ c.code }} - {{ c.name }}
            </option>
          </select>
        </div>

        <div class="field">
          <label>A</label>
          <select v-model="to">
            <option v-for="c in currencies" :key="c.code" :value="c.code">
              {{ c.code }} - {{ c.name }}
            </option>
          </select>
        </div>
      </div>

      <button @click="convert">Convertir</button>

      <p v-if="result !== null" class="result">
        {{ amount }} {{ from }} =
        <strong>{{ result.toFixed(6) }}</strong> {{ to }}
      </p>

      <p v-if="error" class="error">
        {{ error }}
      </p>

      <p v-if="lastUpdate" class="info">
        {{ lastUpdate }}
      </p>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      amount: 1,
      from: "ARS",
      to: "EUR",
      result: null,
      error: "",
      lastUpdate: "",
      intervalId: null,
      currencies: [
        { code: "ARS", name: "Peso argentino" },
        { code: "BLUE", name: "Dólar blue" },
        { code: "OFICIAL", name: "Dólar oficial" },
        { code: "EUR", name: "Euro" },
        { code: "BRL", name: "Real brasileño" },
        { code: "CLP", name: "Peso chileno" },
      ],
    };
  },
  methods: {
    getArsPerUnit(code, fxRates, blueRate, oficialRate) {
      if (code === "ARS") return 1;

      if (code === "BLUE") return blueRate;
      if (code === "OFICIAL") return oficialRate;

 
      const rateFromArsToCode = fxRates[code];
      if (!rateFromArsToCode) return null;

      return 1 / rateFromArsToCode;
    },

    async convert() {
      this.error = "";
      this.result = null;

      if (!this.amount || this.amount <= 0) {
        this.error = "Ingresa un monto mayor que 0";
        return;
      }

      try {
        const fxRes = await fetch("https://open.er-api.com/v6/latest/ARS");
        const fxData = await fxRes.json();

        if (!fxData.rates) {
          this.error = "No se pudo obtener las cotizaciones generales";
          return;
        }

        const fxRates = fxData.rates;

        let blueRate = null;
        let oficialRate = null;

        if (
          this.from === "BLUE" ||
          this.to === "BLUE" ||
          this.from === "OFICIAL" ||
          this.to === "OFICIAL"
        ) {
          const blueRes = await fetch("https://api.bluelytics.com.ar/v2/latest");
          const blueData = await blueRes.json();

          blueRate = blueData?.blue?.value_sell;
          oficialRate = blueData?.oficial?.value_sell;

          if (!blueRate || !oficialRate) {
            this.error = "No se pudo obtener la cotización del dólar blue/oficial";
            return;
          }
        }

        const arsPerFrom = this.getArsPerUnit(
          this.from,
          fxRates,
          blueRate,
          oficialRate
        );
        const arsPerTo = this.getArsPerUnit(
          this.to,
          fxRates,
          blueRate,
          oficialRate
        );

        if (arsPerFrom == null || arsPerTo == null) {
          this.error = "No se encontró la cotización para alguna moneda seleccionada";
          return;
        }

        const rateFromTo = arsPerFrom / arsPerTo;

        this.result = this.amount * rateFromTo;
        this.lastUpdate = `Basado en ARS. 1 ${this.from} = ${rateFromTo.toFixed(
          6
        )} ${this.to}`;
      } catch (e) {
        console.error(e);
        this.error = "No se pudo conectar con las APIs de cotización";
      }
    },
  },
  mounted() {

    this.convert();

    this.intervalId = setInterval(() => {
      this.convert();
    }, 300000);
  },
  beforeUnmount() {
    if (this.intervalId) {
      clearInterval(this.intervalId);
    }
  },
};
</script>

<style>

.app {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;

  background: #e7dfd8;
  background-image:
    radial-gradient(circle at 15% 20%, rgba(180, 164, 150, 0.35), transparent 60%),
    radial-gradient(circle at 80% 80%, rgba(206, 193, 180, 0.25), transparent 70%);

  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  color: #3a3a3a;
}


.card {
  background: #f5f1ed;
  padding: 28px;
  border-radius: 18px;
  width: 100%;
  max-width: 400px;
  box-shadow: 0 8px 22px rgba(0, 0, 0, 0.08);
  border: 1px solid #d4cfc9;
}

h1 {
  text-align: center;
  margin-bottom: 4px;
  font-size: 22px;
  color: #3f3a36;
}

.subtitle {
  text-align: center;
  margin-bottom: 20px;
  font-size: 13px;
  color: #6c665f;
}

/* Campos */
.field {
  display: flex;
  flex-direction: column;
  margin-bottom: 14px;
}

.row {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

label {
  font-size: 13px;
  color: #6c665f;
}

input,
select {
  padding: 10px;
  border-radius: 8px;
  border: 1px solid #c8c2ba;
  background: #faf7f4;
  font-size: 14px;
  color: #3a3a3a;
  transition: 0.2s;
}

input:focus,
select:focus {
  outline: none;
  border-color: #9d8c7c;
}

button {
  width: 100%;
  padding: 12px;
  border-radius: 8px;
  background: #8f9a74;
  border: none;
  color: white;
  font-weight: 600;
  font-size: 15px;
  cursor: pointer;
  transition: 0.2s;
}

button:hover {
  background: #7c8963;
}

.result {
  margin-top: 18px;
  font-size: 16px;
  text-align: center;
  color: #3f3a36;
}

.result strong {
  font-size: 17px;
}

.error {
  text-align: center;
  margin-top: 10px;
  color: #a63d3d;
}

.info {
  text-align: center;
  margin-top: 6px;
  font-size: 12px;
  color: #6c665f;
}
</style>
