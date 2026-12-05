# Meu-primeiro-site.
Meu primeiro site.

<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Meu Site Profissional</title>

<style>
* {
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  margin: 0;
  background: #090919;
  color: white;
  font-family: Arial, sans-serif;
}

header {
  background: #15152c;
  padding: 25px;
  text-align: center;
  border-bottom: 2px solid #00e5ff;
}

header h1 {
  color: #00e5ff;
  margin: 0;
}

nav {
  display: flex;
  justify-content: center;
  gap: 25px;
  padding: 18px;
  background: #20203d;
  flex-wrap: wrap;
}

nav a {
  color: white;
  text-decoration: none;
  font-weight: bold;
}

nav a:hover {
  color: #00e5ff;
}

main {
  text-align: center;
  padding: 65px 20px;
  animation: aparecer 1s ease;
}

main h2 {
  color: #00e5ff;
  font-size: 32px;
}

main p {
  color: #ccccdd;
}

.botao {
  display: inline-block;
  background: #00e5ff;
  color: #090919;
  padding: 15px 35px;
  border-radius: 12px;
  border: none;
  font-size: 17px;
  font-weight: bold;
  margin-top: 20px;
  cursor: pointer;
  transition: 0.3s;
}

.botao:hover {
  transform: scale(1.08);
  box-shadow: 0 0 20px #00e5ff;
}

section {
  text-align: center;
  padding: 40px 20px;
  margin: 20px;
  background: #15152c;
  border-radius: 18px;
}

section h2 {
  color: #00e5ff;
}

footer {
  text-align: center;
  padding: 25px;
  background: #15152c;
  color: #aaa;
}

@keyframes aparecer {
  from {
    opacity: 0;
    transform: translateY(20px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
</head>

<body>

<header>
<h1>MEU SITE</h1>
<p>Meu projeto profissional</p>
</header>

<nav>
<a href="#inicio">Início</a>
<a href="#sobre">Sobre</a>
<a href="#contato">Contato</a>
</nav>

<main id="inicio">
<h2>Bem-vindo ao meu site!</h2>

<p>Estou aprendendo a criar sites profissionais.</p>

<button class="botao"
onclick="alert('Bem-vindo ao meu site!')">
Entrar
</button>
</main>

<section id="sobre">
<h2>Sobre mim</h2>
<p>Este é meu projeto de desenvolvimento web.</p>
</section>

<section id="contato">
<h2>Contato</h2>
<p>Obrigado por visitar meu site!</p>
</section>

<footer>
<p>Meu Site © 2026</p>
</footer>

</body>
</html>


