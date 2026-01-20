# Create a simple HTML file for the loan game and save it so the user can download/open it

html_content = """
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Juego de Préstamos 💰</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f2f2f2;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    .card {
      background: white;
      padding: 20px;
      border-radius: 10px;
      width: 300px;
      text-align: center;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }
    .hidden {
      display: none;
    }
    button {
      margin-top: 10px;
      padding: 10px;
      width: 100%;
      border: none;
      border-radius: 5px;
      background: #4CAF50;
      color: white;
      font-size: 16px;
      cursor: pointer;
    }
    input {
      width: 100%;
      padding: 8px;
      margin-top: 10px;
    }
  </style>
</head>
<body>

<!-- Página 1 -->
<div id="page1" class="card">
  <h2>Juego de Préstamos 💰</h2>
  <p>Empezás con $100.000. Podés pedir préstamos y tratar de crecer sin fundirte.</p>
  <button onclick="goToPage(2)">Comenzar</button>
</div>

<!-- Página 2 -->
<div id="page2" class="card hidden">
  <h2>Pedir préstamo</h2>
  <p>Dinero actual: $<span id="money">100000</span></p>
  <input type="number" id="loanAmount" placeholder="Monto del préstamo" />
  <button onclick="takeLoan()">Pedir préstamo</button>
  <button onclick="goToPage(3)">Siguiente</button>
</div>

<!-- Página 3 -->
<div id="page3" class="card hidden">
  <h2>Resultado</h2>
  <p>Deuda total: $<span id="debt">0</span></p>
  <p>Dinero final: $<span id="finalMoney">100000</span></p>
  <button onclick="restart()">Reiniciar juego</button>
</div>

<script>
  let money = 100000;
  let debt = 0;

  function goToPage(page) {
    document.getElementById("page1").classList.add("hidden");
    document.getElementById("page2").classList.add("hidden");
    document.getElementById("page3").classList.add("hidden");
    document.getElementById("page" + page).classList.remove("hidden");
  }

  function takeLoan() {
    let amount = parseInt(document.getElementById("loanAmount").value);
    if (!isNaN(amount) && amount > 0) {
      money += amount;
      debt += amount;
      document.getElementById("money").innerText = money;
      document.getElementById("debt").innerText = debt;
      document.getElementById("finalMoney").innerText = money;
      document.getElementById("loanAmount").value = "";
    }
  }

  function restart() {
    money = 100000;
    debt = 0;
    document.getElementById("money").innerText = money;
    document.getElementById("debt").innerText = debt;
    document.getElementById("finalMoney").innerText = money;
    goToPage(1);
  }
</script>

</body>
</html>
"""

file_path = "/mnt/data/juego_prestamos.html"
with open(file_path, "w", encoding="utf-8") as f:
    f.write(html_content)

file_path
