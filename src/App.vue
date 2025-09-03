<template>
  <div class="container">
    <!-- SECTION 1: Converter -->
    <section class="converter">
      <div class="converter-card">
        <h2 class="section-title">💱 Currency Converter</h2>
        <div class="form">
          <div class="input-group">
            <label>Amount</label>
            <input v-model="amount" type="number" placeholder="Enter amount" class="amount-input" />
          </div>
          <div class="currency-selects">
            <div class="select-group">
              <label>From</label>
              <div class="select-with-flag">
                <img v-if="fromCurrency" :src="getFlag(fromCurrency)" class="currency-flag" />
<select v-model="fromCurrency" class="currency-select">
  <option v-for="(c, code) in currencies" :key="code" :value="c.short_code">
    <!-- <img :src="getFlagUrl(code)" class="flag" /> -->
   {{ c.name }}({{ c.short_code }})
  </option>
</select>

              </div>
            </div>
            <div class="swap-button-container">
              <button @click="swapCurrencies" class="swap-btn" type="button" title="Swap currencies">
                ⇄
              </button>
            </div>
            <div class="select-group">
              <label>To</label>
              <div class="select-with-flag">
                <img v-if="toCurrency" :src="getFlag(toCurrency)" class="currency-flag" />
                <select v-model="toCurrency" class="currency-select">
  <option v-for="(c, code) in currencies" :key="code" :value="c.short_code">
    <!-- <img :src="getFlagUrl(code)" class="flag" /> -->
      {{ c.name }}({{ c.short_code }})
  </option>
</select>
              </div>
            </div>
          </div>
          <button @click="convertCurrency" class="convert-btn">Convert Currency</button>
        </div>
        <div v-if="convertedAmount" class="result">
          <div class="result-card">
            <div class="amount-display">
              <span class="from-amount">{{ formatNumber(amount) }} {{ fromCurrency }}</span>
              <span class="equals">=</span>
              <span class="to-amount">{{ formatNumber(convertedAmount) }} {{ toCurrency }}</span>
            </div>
            <div class="flag-comparison">
              <div class="flag-item">
                <img :src="getFlag(fromCurrency)" class="comparison-flag" />
                <span>{{ fromCurrency }}</span>
              </div>
              <div class="flag-item">
                <img :src="getFlag(toCurrency)" class="comparison-flag" />
                <span>{{ toCurrency }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <div class="divider"></div>

    <!-- SECTION 2: Latest Rates -->
    <section class="rates">
      <div class="rates-card">
        <h2 class="section-title">📊 Latest Exchange Rates</h2>
        <div class="filters">
          <div class="filter-group">
            <label>Search Currency</label>
            <input v-model="searchCurrency" placeholder="Filter by currency code..." class="filter-input" />
          </div>
          <div class="filter-group">
            <label>Min Rate</label>
            <input v-model.number="minRate" type="number" placeholder="0.00" class="filter-input" step="0.01" />
          </div>
          <div class="filter-group">
            <label>Max Rate</label>
            <input v-model.number="maxRate" type="number" placeholder="999.99" class="filter-input" step="0.01" />
          </div>
        </div>
        <div class="table-container">
          <table>
            <thead>
              <tr>
                <th>Currency Code</th>
                <th>Exchange Rate (vs {{ baseCurrency }})</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(rate, code) in filteredRates" :key="code">
                <td class="currency-code">
                     <img :src="getFlagByCode(code)" class="table-flag" />
       {{ rate.name }} {{ code }}</td>
                <td class="rate-value">{{ typeof rate === 'number' ? rate.toFixed(4) : rate }}</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from "vue";

const apiKey = "1SMxQumaAcC996SUXGsnlBPW44t2RR82";
const currencies = ref({});
const fromCurrency = ref("USD");
const toCurrency = ref("AUD");
const amount = ref(100);
const convertedAmount = ref(null);
const rates = ref({});
const baseCurrency = ref("USD");
const searchCurrency = ref("");
const minRate = ref(null);
const maxRate = ref(null);

// Currency to country code mapping
const currencyToCountry = {
  AED: "ae", AFN: "af", ALL: "al", AMD: "am", ANG: "cw", AOA: "ao", ARS: "ar", AUD: "au", 
  AWG: "aw", AZN: "az", BAM: "ba", BBD: "bb", BDT: "bd", BGN: "bg", BHD: "bh", BIF: "bi", 
  BMD: "bm", BND: "bn", BOB: "bo", BRL: "br", BSD: "bs", BTN: "bt", BWP: "bw", BYN: "by", 
  BZD: "bz", CAD: "ca", CDF: "cd", CHF: "ch", CLP: "cl", CNY: "cn", COP: "co", CRC: "cr", 
  CUP: "cu", CVE: "cv", CZK: "cz", DJF: "dj", DKK: "dk", DOP: "do", DZD: "dz", EGP: "eg", 
  ERN: "er", ETB: "et", EUR: "eu", FJD: "fj", FKP: "fk", FOK: "fo", GBP: "gb", GEL: "ge", 
  GGP: "gg", GHS: "gh", GIP: "gi", GMD: "gm", GNF: "gn", GTQ: "gt", GYD: "gy", HKD: "hk", 
  HNL: "hn", HRK: "hr", HTG: "ht", HUF: "hu", IDR: "id", ILS: "il", IMP: "im", INR: "in", 
  IQD: "iq", IRR: "ir", ISK: "is", JEP: "je", JMD: "jm", JOD: "jo", JPY: "jp", KES: "ke", 
  KGS: "kg", KHR: "kh", KID: "ki", KMF: "km", KRW: "kr", KWD: "kw", KYD: "ky", KZT: "kz", 
  LAK: "la", LBP: "lb", LKR: "lk", LRD: "lr", LSL: "ls", LYD: "ly", MAD: "ma", MDL: "md", 
  MGA: "mg", MKD: "mk", MMK: "mm", MNT: "mn", MOP: "mo", MRU: "mr", MUR: "mu", MVR: "mv", 
  MWK: "mw", MXN: "mx", MYR: "my", MZN: "mz", NAD: "na", NGN: "ng", NIO: "ni", NOK: "no", 
  NPR: "np", NZD: "nz", OMR: "om", PAB: "pa", PEN: "pe", PGK: "pg", PHP: "ph", PKR: "pk", 
  PLN: "pl", PYG: "py", QAR: "qa", RON: "ro", RSD: "rs", RUB: "ru", RWF: "rw", SAR: "sa", 
  SBD: "sb", SCR: "sc", SDG: "sd", SEK: "se", SGD: "sg", SHP: "sh", SLL: "sl", SOS: "so", 
  SRD: "sr", SSP: "ss", STN: "st", SYP: "sy", SZL: "sz", THB: "th", TJS: "tj", TMT: "tm", 
  TND: "tn", TOP: "to", TRY: "tr", TTD: "tt", TVD: "tv", TWD: "tw", TZS: "tz", UAH: "ua", 
  UGX: "ug", USD: "us", UYU: "uy", UZS: "uz", VES: "ve", VND: "vn", VUV: "vu", WST: "ws", 
  XAF: "cm", XCD: "ag", XDR: "imf", XOF: "bj", XPF: "pf", YER: "ye", ZAR: "za", ZMW: "zm", 
  ZWL: "zw"
};

// Fetch currency list
onMounted(async () => {
  const res = await fetch(
    `https://api.currencybeacon.com/v1/currencies?api_key=${apiKey}`
  );
  const data = await res.json();
  currencies.value = data.response;
  
  // fetch latest rates
  const resRates = await fetch(
    `https://api.currencybeacon.com/v1/latest?api_key=${apiKey}`
  );
  const dataRates = await resRates.json();
  rates.value = dataRates.response.rates;
  baseCurrency.value = dataRates.response.base;
});

async function convertCurrency() {
  const res = await fetch(
    `https://api.currencybeacon.com/v1/convert?api_key=${apiKey}&from=${fromCurrency.value}&to=${toCurrency.value}&amount=${amount.value}`
  );
  const data = await res.json();
  convertedAmount.value = data.response.value;
}

function swapCurrencies() {
  const temp = fromCurrency.value;
  fromCurrency.value = toCurrency.value;
  toCurrency.value = temp;
  // Clear previous result to avoid confusion
  convertedAmount.value = null;
}

function getFlag(currencyName) {
  // Find the currency code from the name
  const code = Object.keys(currencies.value).find(
    key => currencies.value[key].name === currencyName
  );
  return code ? `https://flagcdn.com/24x18/${currencyToCountry[code]}.png` : '';
}

function getFlagByCode(code) {
  return `https://flagcdn.com/24x18/${currencyToCountry[code]}.png`;
}

function formatNumber(num) {
  return new Intl.NumberFormat('en-US', {
    maximumFractionDigits: 2
  }).format(num);
}

const filteredRates = computed(() => {
  return Object.fromEntries(
    Object.entries(rates.value).filter(([code, rate]) => {
      const matchesCurrency = code
        .toLowerCase()
        .includes(searchCurrency.value.toLowerCase());
      const matchesMin = minRate.value ? rate >= minRate.value : true;
      const matchesMax = maxRate.value ? rate <= maxRate.value : true;
      return matchesCurrency && matchesMin && matchesMax;
    })
  );
});
</script>

<style>
* {
  box-sizing: border-box;
}

.container {
  max-width: 1000px;
  margin: 2rem auto;
  padding: 1.5rem;
  font-family: 'Inter', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
  border-radius: 16px;
}

.converter, .rates {
  margin-bottom: 2.5rem;
}

.converter-card, .rates-card {
  background: rgba(255, 255, 255, 0.98);
  backdrop-filter: blur(10px);
  border-radius: 24px;
  padding: 2.5rem;
  box-shadow: 0 25px 50px rgba(0, 0, 0, 0.15);
  border: 1px solid rgba(255, 255, 255, 0.3);
}

.section-title {
  font-size: 2rem;
  font-weight: 800;
  color: #2d3748;
  margin: 0 0 2rem 0;
  text-align: center;
  background: linear-gradient(135deg, #667eea, #764ba2);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  letter-spacing: -0.5px;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.input-group {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.input-group label, .select-group label, .filter-group label {
  font-weight: 600;
  color: #4a5568;
  font-size: 0.95rem;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.amount-input {
  padding: 1.2rem;
  font-size: 1.2rem;
  border: 2px solid #e2e8f0;
  border-radius: 14px;
  background: white;
  transition: all 0.3s ease;
  font-weight: 500;
  color: black;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.04);
}

.amount-input:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1), 0 4px 6px rgba(0, 0, 0, 0.04);
}

.currency-selects {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  gap: 1.5rem;
  align-items: end;
}

.select-group {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.select-with-flag {
  position: relative;
  display: flex;
  align-items: center;
}

.currency-flag {
  position: absolute;
  left: 12px;
  z-index: 1;
  pointer-events: none;
}

.currency-select {
  padding: 1.2rem 1.2rem 1.2rem 42px;
  font-size: 1.1rem;
  border: 2px solid #e2e8f0;
  border-radius: 14px;
  background: white;
  transition: all 0.3s ease;
  cursor: pointer;
  color: black;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.04);
  width: 100%;
  appearance: none;
}

.currency-select:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1), 0 4px 6px rgba(0, 0, 0, 0.04);
}

.swap-button-container {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 0.75rem;
}

.swap-btn {
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
  border: none;
  width: 55px;
  height: 55px;
  border-radius: 50%;
  font-size: 1.3rem;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 10px 25px rgba(102, 126, 234, 0.35);
}

.swap-btn:hover {
  transform: rotate(180deg) scale(1.1);
  box-shadow: 0 15px 35px rgba(102, 126, 234, 0.45);
}

.convert-btn {
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
  border: none;
  padding: 1.2rem 2.5rem;
  font-size: 1.2rem;
  font-weight: 700;
  border-radius: 14px;
  cursor: pointer;
  transition: all 0.3s ease;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  box-shadow: 0 10px 25px rgba(102, 126, 234, 0.35);
  margin-top: 0.5rem;
}

.convert-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 15px 35px rgba(102, 126, 234, 0.45);
}

.convert-btn:active {
  transform: translateY(0);
}

.result {
  margin-top: 2rem;
}

.result-card {
  background: linear-gradient(135deg, #667eea, #764ba2);
  padding: 2rem;
  border-radius: 20px;
  color: white;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  box-shadow: 0 15px 35px rgba(102, 126, 234, 0.35);
}

.amount-display {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  flex-wrap: wrap;
  text-align: center;
}

.from-amount {
  font-size: 1.3rem;
  font-weight: 500;
}

.equals {
  font-size: 1.8rem;
  font-weight: bold;
}

.to-amount {
  font-size: 1.6rem;
  font-weight: 800;
}

.flag-comparison {
  display: flex;
  justify-content: center;
  gap: 2rem;
}

.flag-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
}

.comparison-flag {
  width: 36px;
  height: auto;
  border-radius: 3px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.divider {
  height: 2px;
  background: linear-gradient(135deg, #667eea, #764ba2);
  border-radius: 2px;
  margin: 3.5rem 0;
  opacity: 0.3;
}

.filters {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.filter-group {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.filter-input {
  padding: 1rem;
  font-size: 1rem;
  border: 2px solid #e2e8f0;
  border-radius: 12px;
  background: white;
  transition: all 0.3s ease;
  color: black;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.04);
}

.filter-input:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1), 0 4px 6px rgba(0, 0, 0, 0.04);
}

.table-container {
  background: white;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.08);
  border: 1px solid #e2e8f0;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th {
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
  padding: 1.2rem 1rem;
  text-align: left;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  font-size: 0.95rem;
}

td {
  padding: 1.2rem 1rem;
  border-bottom: 1px solid #e2e8f0;
  transition: background-color 0.2s ease;
}

tr:hover td {
  background-color: #f7fafc;
}

tr:last-child td {
  border-bottom: none;
}

.flag-cell {
  width: 60px;
  padding: 0.8rem 1rem;
}

.table-flag {
  width: 24px;
  height: auto;
  border-radius: 2px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.currency-code {
  font-weight: 700;
  color: #2d3748;
}

.rate-value {
  font-family: 'JetBrains Mono', 'Courier New', monospace;
  color: #4a5568;
  font-weight: 600;
}

/* Responsive Design */
@media (max-width: 900px) {
  .container {
    margin: 1rem;
    padding: 1rem;
  }
  
  .converter-card, .rates-card {
    padding: 2rem;
  }
  
  .currency-selects {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }
  
  .swap-button-container {
    margin: 0;
    order: 3;
  }
  
  .result-card {
    padding: 1.5rem;
  }
  
  .amount-display {
    flex-direction: column;
    gap: 0.5rem;
  }
  
  .filters {
    grid-template-columns: 1fr;
  }
  
  table {
    font-size: 0.95rem;
  }
  
  th, td {
    padding: 1rem 0.8rem;
  }
}

@media (max-width: 600px) {
  .section-title {
    font-size: 1.7rem;
  }
  
  .converter-card, .rates-card {
    padding: 1.5rem;
  }
  
  .amount-input, .currency-select {
    padding: 1rem 1rem 1rem 38px;
    font-size: 1rem;
  }
  
  .currency-flag {
    left: 10px;
  }
  
  th, td {
    padding: 0.8rem 0.6rem;
    font-size: 0.9rem;
  }
  
  .flag-cell {
    width: 50px;
    padding: 0.6rem;
  }
  
  .convert-btn {
    padding: 1rem 2rem;
    font-size: 1.1rem;
  }
}
</style>