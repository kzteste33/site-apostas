# site-apostas
Simulador de Apostas futebol
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Simulador</title>
</head>
<body>

<h2>Jogos do Dia</h2>

<div>
  <p>Flamengo vs Palmeiras</p>
  <button onclick="addAposta('Flamengo', 1.8)">Flamengo (1.8)</button>
  <button onclick="addAposta('Empate', 3.2)">Empate (3.2)</button>
  <button onclick="addAposta('Palmeiras', 2.1)">Palmeiras (2.1)</button>
</div>

<h3>Seu Bilhete</h3>
<ul id="bilhete"></ul>

<script>
let bilhete = [];

function addAposta(time, odd) {
  bilhete.push({time, odd});
  render();
}

function render() {
  const lista = document.getElementById("bilhete");
  lista.innerHTML = "";

  bilhete.forEach(aposta => {
    lista.innerHTML += `<li>${aposta.time} - Odd: ${aposta.odd}</li>`;
  });
}
</script>

</body>
</html>
