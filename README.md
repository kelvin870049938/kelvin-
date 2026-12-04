<!DOCTYPE html>
<html lang="pt">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Proteção na Internet - Projeto Profissional</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{
font-family:Arial,sans-serif;
background:#f4f8fc;
line-height:1.6;
}

header{
background:linear-gradient(135deg,#003366,#0077cc);
color:white;
text-align:center;
padding:50px;
}

nav{
background:#0055aa;
padding:15px;
position:sticky;
top:0;
}

nav a{
color:white;
text-decoration:none;
margin:15px;
font-weight:bold;
}

section{
padding:40px;
}

.card{
background:white;
padding:25px;
margin-bottom:20px;
border-radius:15px;
box-shadow:0 0 10px rgba(0,0,0,0.2);
}

h2{
color:#003366;
margin-bottom:15px;
}

.stats{
display:flex;
justify-content:space-around;
flex-wrap:wrap;
}

.stat{
background:#0077cc;
color:white;
padding:20px;
margin:10px;
border-radius:10px;
width:200px;
text-align:center;
}

button{
background:#0077cc;
color:white;
border:none;
padding:12px 20px;
border-radius:8px;
cursor:pointer;
}

button:hover{
background:#003366;
}

footer{
background:#003366;
color:white;
text-align:center;
padding:20px;
}
</style>
</head>

<body>

<header>
<h1>🔐 Proteção na Internet</h1>
<p>Projeto Educativo sobre Segurança Digital</p>
</header>

<nav>
<a href="#sobre">Sobre</a>
<a href="#ameacas">Ameaças</a>
<a href="#dicas">Dicas</a>
<a href="#quiz">Quiz</a>
<a href="#contacto">Contacto</a>
</nav>

<section id="sobre">
<div class="card">
<h2>O Que é Cibersegurança?</h2>

<p>
A cibersegurança é a prática de proteger computadores,
telemóveis, redes e dados contra ataques digitais.
Com o crescimento da Internet, tornou-se essencial
para estudantes, empresas e famílias.
</p>

<p>
Hoje, milhões de pessoas utilizam a Internet todos os dias,
o que torna a segurança digital uma necessidade importante.
</p>

</div>
</section>

<section id="ameacas">
<div class="card">

<h2>⚠ Principais Ameaças</h2>

<ul>
<li>🦠 Vírus Informáticos</li>
<li>🎣 Phishing</li>
<li>🔑 Roubo de Senhas</li>
<li>👤 Roubo de Identidade</li>
<li>😔 Ciberbullying</li>
<li>💰 Fraudes Online</li>
<li>📱 Aplicações Maliciosas</li>
</ul>

</div>
</section>

<section>
<h2 style="text-align:center;">📊 Estatísticas</h2>

<div class="stats">

<div class="stat">
<h3>100%</h3>
<p>Precisam de proteção online</p>
</div>

<div class="stat">
<h3>24h</h3>
<p>Ameaças digitais ativas</p>
</div>

<div class="stat">
<h3>+1M</h3>
<p>Sites visitados diariamente</p>
</div>

</div>

</section>

<section id="dicas">
<div class="card">

<h2>🛡 Dicas de Segurança</h2>

<ul>
<li>Utilizar palavras-passe fortes.</li>
<li>Nunca partilhar dados pessoais.</li>
<li>Atualizar programas regularmente.</li>
<li>Usar antivírus.</li>
<li>Evitar links suspeitos.</li>
<li>Verificar páginas antes de fazer downloads.</li>
</ul>

<button onclick="alert('Excelente! Continue a aprender sobre segurança digital.')">
Clique Aqui
</button>

</div>
</section>

<section id="quiz">
<div class="card">

<h2>🎓 Quiz</h2>

<p>Qual destas opções é mais segura?</p>

<button onclick="alert('Correto!')">
Palavra-passe forte
</button>

<button onclick="alert('Errado!')">
123456
</button>

</div>
</section>

<section id="contacto">
<div class="card">

<h2>📞 Contacto</h2>

<p><strong>Nome:</strong> Kelvin</p>

<p><strong>Telefone:</strong> 870049938</p>

<form>

<label>Nome:</label><br>
<input type="text" style="width:100%;padding:10px;"><br><br>

<label>Email:</label><br>
<input type="email" style="width:100%;padding:10px;"><br><br>

<label>Mensagem:</label><br>
<textarea style="width:100%;height:120px;"></textarea><br><br>

<button type="submit">Enviar</button>

</form>

</div>
</section>

<footer>

<p>🌍 Projeto Escolar de Proteção na Internet</p>

<p>Desenvolvido por Kelvin</p>

</footer>

</body>
</html>
