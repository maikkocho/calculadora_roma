# calculadora_roma
calculadora de unidades romanas
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Calculadora de Monedas Romanas</title>
  <style>
    :root {
      --bg-crema: #f4ead5;
      --panel-dorado: #b88428;
      --panel-oscuro: #3a1d11;
      --texto-oscuro: #24120a;
      --borde: #1a0d07;
    }

    * {
      box-sizing: border-box;
      font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      margin: 0;
      padding: 20px;
      background-color: var(--bg-crema);
      color: var(--texto-oscuro);
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
    }

    .calc-container {
      width: 100%;
      max-width: 560px;
      background: #fbf5e8;
      border: 4px solid var(--borde);
      border-radius: 14px;
      padding: 24px;
      box-shadow: 0 8px 0 var(--panel-oscuro);
    }

    h1 {
      margin: 0 0 6px;
      font-size: 1.5rem;
      text-align: center;
      color: var(--panel-oscuro);
      text-transform: uppercase;
      letter-spacing: 1px;
    }

    .subtitle {
      text-align: center;
      font-size: 0.9rem;
      margin-bottom: 20px;
      color: #5a3825;
    }

    .grid-inputs {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 14px;
      margin-bottom: 16px;
    }

    @media (max-width: 500px) {
      .grid-inputs {
        grid-template-columns: 1fr;
      }
    }

    label {
      display: block;
      font-weight: 700;
      margin-bottom: 6px;
      font-size: 0.9rem;
      color: var(--panel-oscuro);
    }

    input, select {
      width: 100%;
      padding: 10px 12px;
      border: 2px solid var(--borde);
      border-radius: 8px;
      font-size: 1rem;
      background-color: #fffdf9;
      color: var(--texto-oscuro);
    }

    .actions {
      display: flex;
      gap: 10px;
      margin-bottom: 20px;
    }

    button {
      flex: 1;
      padding: 11px 14px;
      border: 2px solid var(--borde);
      border-radius: 8px;
      font-weight: 700;
      font-size: 0.95rem;
      cursor: pointer;
      transition: transform 0.08s ease;
    }

    button:active {
      transform: translateY(2px);
    }

    .btn-convert {
      background-color: var(--panel-dorado);
      color: #fff;
    }

    .btn-reset {
      background-color: #e7dcc4;
      color: var(--texto-oscuro);
    }

    .results-box {
      background-color: var(--panel-dorado);
      border: 3px solid var(--borde);
      border-radius: 10px;
      padding: 16px;
      color: #fff;
    }

    .results-header {
      font-weight: 700;
      margin-bottom: 10px;
      font-size: 1rem;
      border-bottom: 1px solid rgba(255, 255, 255, 0.35);
      padding-bottom: 6px;
    }

    .results-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px 16px;
      font-size: 0.92rem;
    }

    @media (max-width: 500px) {
      .results-grid {
        grid-template-columns: 1fr;
      }
    }

    .result-item {
      display: flex;
      justify-content: space-between;
      background: rgba(36, 18, 10, 0.25);
      padding: 6px 10px;
      border-radius: 6px;
    }

    .result-val {
      font-weight: 700;
      color: #fff3c4;
    }
  </style>
</head>
<body>
  <div class="calc-container">
    <h1>Mensa Argentaria</h1>
    <p class="subtitle">Conversor de monedas romanas (base Quadrans)</p>

    <div class="grid-inputs">
      <div>
        <label for="cantidad">Cantidad</label>
        <input type="number" id="cantidad" value="1" min="0" step="any" />
      </div>

      <div>
        <label for="monedaOrigen">Moneda de origen</label>
        <select id="monedaOrigen">
          <option value="quadrans">Quadrans</option>
          <option value="semis">Semis</option>
          <option value="as">As</option>
          <option value="sestercio">Sestercio</option>
          <option value="quinario">Quinario</option>
          <option value="denario" selected>Denario</option>
          <option value="aureo">Áureo</option>
          <option value="mina">Mina</option>
          <option value="talento_plata">Talento de plata</option>
          <option value="talento_oro">Talento de oro</option>
        </select>
      </div>
    </div>

    <div class="actions">
      <button class="btn-convert" onclick="calcular()">Convertir todo</button>
      <button class="btn-reset" onclick="limpiar()">Reiniciar</button>
    </div>

    <div class="results-box">
      <div class="results-header" id="resumenTitulo">Equivalencias para 1 Denario</div>
      <div class="results-grid" id="resultados"></div>
    </div>
  </div>

  <script>
    const VALORES_EN_QUADRANS = {
      quadrans: 1,
      semis: 2,
      as: 4,
      sestercio: 16,
      quinario: 32,
      denario: 64,
      aureo: 1600,
      mina: 6400,
      talento_plata: 384000,
      talento_oro: 4800000
    };

    const NOMBRES_MONEDAS = {
      quadrans: "Quadrans",
      semis: "Semis",
      as: "As",
      sestercio: "Sestercio",
      quinario: "Quinario",
      denario: "Denario",
      aureo: "Áureo",
      mina: "Mina",
      talento_plata: "Talento de plata",
      talento_oro: "Talento de oro"
    };

    function formatearNumero(num) {
      if (!isFinite(num)) return "0";
      const redondeado = Number(num.toPrecision(8));
      return redondeado.toLocaleString("es-CO", { maximumFractionDigits: 8 });
    }

    function calcular() {
      const cantidadInput = parseFloat(document.getElementById("cantidad").value);
      const origen = document.getElementById("monedaOrigen").value;
      const cantidad = isNaN(cantidadInput) || cantidadInput < 0 ? 0 : cantidadInput;

      const totalQuadrans = cantidad * VALORES_EN_QUADRANS[origen];
      document.getElementById("resumenTitulo").textContent =
        `Equivalencias para ${formatearNumero(cantidad)} ${NOMBRES_MONEDAS[origen]}`;

      const contenedor = document.getElementById("resultados");
      contenedor.innerHTML = "";

      for (const [clave, valorEnQuadrans] of Object.entries(VALORES_EN_QUADRANS)) {
        const convertido = totalQuadrans / valorEnQuadrans;
        const fila = document.createElement("div");
        fila.className = "result-item";
        fila.innerHTML = `
          <span>${NOMBRES_MONEDAS[clave]}</span>
          <span class="result-val">${formatearNumero(convertido)}</span>
        `;
        contenedor.appendChild(fila);
      }
    }

    function limpiar() {
      document.getElementById("cantidad").value = 1;
      document.getElementById("monedaOrigen").value = "denario";
      calcular();
    }

    document.getElementById("cantidad").addEventListener("input", calcular);
    document.getElementById("monedaOrigen").addEventListener("change", calcular);

    calcular();
  </script>
</body>
</html>
