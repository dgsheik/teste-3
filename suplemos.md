<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Suplementos Acadêmicos</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <style>
        body {
            margin: 0;
            font-family: Arial, Helvetica, sans-serif;
            background-color: #f4f4f4;
            color: #333;
        }

        header {
            background: #111;
            color: #fff;
            padding: 30px;
            text-align: center;
        }

        nav a {
            color: #fff;
            margin: 0 15px;
            text-decoration: none;
            font-weight: bold;
        }

        section {
            padding: 40px 20px;
            max-width: 1000px;
            margin: auto;
        }

        h2 {
            color: #111;
            margin-bottom: 20px;
        }

        .cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 20px;
        }

        .card {
            background: #fff;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }

        footer {
            background: #111;
            color: #fff;
            text-align: center;
            padding: 20px;
            font-size: 14px;
        }

        .alerta {
            background: #ffeaea;
            border-left: 5px solid #ff4d4d;
            padding: 15px;
            margin-top: 20px;
        }
    </style>
</head>

<body>

<header>
    <h1>Suplementos Acadêmicos</h1>
    <p>Informação, desempenho e saúde</p>
    <nav>
        <a href="#sobre">Sobre</a>
        <a href="#tipos">Tipos</a>
        <a href="#beneficios">Benefícios</a>
    </nav>
</header>

<section id="sobre">
    <h2>O que são suplementos?</h2>
    <p>
        Suplementos acadêmicos são produtos utilizados para complementar a alimentação
        de praticantes de atividades físicas, auxiliando no ganho de massa muscular,
        recuperação e desempenho físico.
    </p>
</section>

<section id="tipos">
    <h2>Principais tipos de suplementos</h2>

    <div class="cards">
        <div class="card">
            <h3>Whey Protein</h3>
            <p>Auxilia no ganho de massa muscular e na recuperação pós-treino.</p>
        </div>

        <div class="card">
            <h3>Creatina</h3>
            <p>Melhora força, explosão muscular e desempenho em treinos intensos.</p>
        </div>

        <div class="card">
            <h3>BCAA</h3>
            <p>Ajuda na recuperação muscular e reduz a fadiga.</p>
        </div>

        <div class="card">
            <h3>Pré-treino</h3>
            <p>Aumenta foco, energia e disposição durante os treinos.</p>
        </div>
    </div>
</section>

<section id="beneficios">
    <h2>Benefícios do uso correto</h2>
    <ul>
        <li>Melhor recuperação muscular</li>
        <li>Maior rendimento nos treinos</li>
        <li>Auxílio no ganho de massa magra</li>
        <li>Complemento nutricional eficiente</li>
    </ul>

    <div class="alerta">
         <strong>Atenção:</strong> O uso de suplementos deve ser orientado por um
        nutricionista ou profissional da saúde.
    </div>
</section>

<footer>
    <p>© 2026 - Suplementos Acadêmicos | Projeto educacional</p>
</footer>

</body>
</html>

