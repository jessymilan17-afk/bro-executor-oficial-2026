# bro-executor-oficial-2026
Ns

<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BRO EXECUTOR</title>
<style>
body {
  margin: 0;
  background: #080b19;
  color: white;
  font-family: Arial, sans-serif;
  text-align: center;
}
header {
  padding: 35px 15px;
  background: linear-gradient(135deg,#151b49,#7026a5);
}
h1 { font-size: 38px; }
button {
  background: #8b42ff;
  color: white;
  border: 0;
  border-radius: 12px;
  padding: 14px 24px;
  font-size: 17px;
  margin: 10px;
}
.panel {
  margin: 20px;
  padding: 20px;
  background: #171d35;
  border-radius: 18px;
}
input {
  padding: 13px;
  border-radius: 10px;
  width: 75%;
}
</style>
</head>
<body>
<header>
  <h1>🔥 BRO EXECUTOR 🔥</h1>
  <p>¡Bienvenido a nuestro mundo, bro!</p>
</header>
<div class="panel">
  <h2>🚀 CENTRO BRO</h2>
  <p>15 minijuegos en preparación</p>
  <button onclick="alert('¡Pronto comenzará la batalla!')">BATALLAS</button>
  <button onclick="alert('¡Próximamente!')">MINIJUEGOS</button>
</div>
<div class="panel">
  <h2>🐱🐶 MASCOTAS</h2>
  <p>SNOWY y DOGGY te esperan.</p>
</div>
<div class="panel">
  <h2>🎁 CÓDIGOS</h2>
  <input id="codigo" placeholder="Escribe tu código">
  <br>
  <button onclick="canjear()">CANJEAR</button>
  <p id="resultado"></p>
</div>
<script>
function canjear() {
  let c = document.getElementById("codigo").value.trim().toUpperCase();
  document.getElementById("resultado").innerText =
    c === "CAT" ? "¡SNOWY te espera! 🐱" :
    c === "DOG" ? "¡DOGGY te espera! 🐶" :
    "Código no válido, bro.";
}
</script>
</body>
</html>
