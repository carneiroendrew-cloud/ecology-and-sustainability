<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Concurso Agrinho 2026</title>
    <style>
        /* PALETA DE CORES PASTÉIS MODERNAS
           Verde Claro: #E8F5E9 | Verde: #A5D6A7 / #388E3C
           Laranja Pastel: #FFE0B2 | Amarelo Pastel: #FFF9C4 */

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #E8F5E9; /* Verde claro pastel */
            color: #2E4A31;
            padding: 20px;
        }

        /* LAYOUT PRINCIPAL COM FLEXBOX */
        #container-principal {
            max-width: 900px;
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            gap: 25px;
        }

        /* HEADER */
        #cabecalho-site {
            background-color: #FFF9C4; /* Amarelo pastel */
            border-radius: 15px;
            padding: 40px 20px;
            text-align: center;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }

        #titulo-principal {
            font-size: 2.2rem;
            color: #1B5E20; /* Verde escuro para contraste */
            margin-bottom: 15px;
        }

        #subtitulo-site {
            font-size: 1.2rem;
            color: #E65100; /* Laranja escuro para contraste */
            font-style: italic;
        }

        /* FORMULÁRIO INTERATIVO (REQUISITO DA RUBRICA) */
        #secao-interativa {
            background-color: #FFE0B2; /* Laranja pastel */
            padding: 20px;
            border-radius: 12px;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 15px;
        }

        .formulario-grupo {
            display: flex;
            align-items: center;
            gap: 10px;
            flex-wrap: wrap;
            justify-content: center;
        }

        .label-customizada {
            font-weight: bold;
            font-size: 1.1rem;
        }

        .input-nome {
            padding: 10px;
            border: 2px solid #A5D6A7;
            border-radius: 8px;
            font-size: 1rem;
            outline: none;
        }

        .botao-interativo {
            background-color: #388E3C;
            color: white;
            border: none;
            padding: 10px 20px;
            font-size: 1rem;
            border-radius: 8px;
            cursor: pointer;
            transition: background 0.3s;
        }

        .botao-interativo:hover {
            background-color: #2E7D32;
        }

        #mensagem-boas-vindas {
            font-size: 1.2rem;
            font-weight: bold;
            color: #1B5E20;
            display: none; /* Escondido inicialmente, mostrado via JS */
            text-align: center;
            background-color: white;
            padding: 10px 20px;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
        }

        /* CONTEÚDO DA HISTÓRIA */
        .card-conteudo {
            background-color: #FFFFFF;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }

        .titulo-secao {
            color: #2E7D32;
            margin-bottom: 15px;
            border-bottom: 3px solid #FFF9C4;
            padding-bottom: 5px;
            display: inline-block;
        }

        .texto-narrativa {
            font-size: 1.1rem;
            line-height: 1.7;
            margin-bottom: 20px;
            text-align: justify;
        }

        /* DESTAQUE DA FALA DO AGRINHO */
        #fala-destacada-agrinho {
            background-color: #FFF9C4;
            border-left: 6px solid #FFB74D;
            padding: 20px;
            margin: 25px 0;
            border-radius: 0 12px 12px 0;
        }

        #fala-destacada-agrinho p {
            font-size: 1.2rem;
            font-weight: bold;
            color: #E65100;
            line-height: 1.5;
        }

        /* SEÇÃO FINAL E BOTÃO DO QUIZ */
        #secao-final {
            background-color: #A5D6A7; /* Verde médio pastel */
            padding: 35px;
            border-radius: 15px;
            text-align: center;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }

        #secao-final h3 {
            font-size: 1.6rem;
            margin-bottom: 15px;
            color: #1B5E20;
        }

        #secao-final p {
            font-size: 1.1rem;
            margin-bottom: 25px;
        }

        .botao-quiz {
            display: inline-block;
            background-color: #FF9800; /* Laranja moderno */
            color: white;
            text-decoration: none;
            padding: 15px 35px;
            font-size: 1.2rem;
            font-weight: bold;
            border-radius: 30px;
            box-shadow: 0 4px 10px rgba(255, 152, 0, 0.4);
            transition: transform 0.2s, box-shadow 0.2s;
        }

        .botao-quiz:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 15px rgba(255, 152, 0, 0.6);
        }
    </style>
</head>
<body>

    <div id="container-principal">
        
        <header id="cabecalho-site">
            <h1 id="titulo-principal">Agro forte, futuro sustentável: equilíbrio entre produção e meio ambiente</h1>
            <p id="subtitulo-site">A força do Sol é o insumo da natureza que desenvolve a produção</p>
        </header>

        <section id="secao-interativa">
            <div class="formulario-grupo">
                <label for="inputNomeUsuario" class="label-customizada">Antes de começar, qual é o seu nome?</label>
                <input type="text" id="inputNomeUsuario" class="input-nome" placeholder="Digite seu nome aqui...">
                <button id="btnEnviarNome" class="botao-interativo">Entrar na Fazenda</button>
            </div>
            <div id="mensagem-boas-vindas"></div>
        </section>

        <main class="card-conteudo">
            
            <h2 class="titulo-secao">☀️ A Jornada da Energia Solar no Campo</h2>
            
            <p class="texto-narrativa">
                Olá, amigos! Eu sou o <strong>Agrinho</strong>! Hoje quero contar para vocês uma história cheia de luz e inovação que aconteceu aqui na nossa fazenda parceira. Antigamente, gastava-se muita energia elétrica tradicional para bombear água, iluminar os galpões e alimentar as máquinas de beneficiamento. Além da conta de luz ser caríssima, nós sabíamos que essa energia muitas vezes vinha de fontes poluentes.
            </p>

            <p class="texto-narrativa">
                Tudo mudou quando decidimos cobrir os telhados dos galpões com <strong>placas solares fotovoltaicas</strong>. A partir desse dia, a fazenda passou a produzir muito mais, sem nenhum desperdício! O sistema capta o calor e a luz do dia e os transforma instantaneamente em eletricidade para as atividades do agro. A economia na conta de luz foi tão grande que sobrou orçamento para investir em tecnologias de irrigação gota a gota, reduzindo também o uso da água. É a tecnologia trabalhando de mãos dadas com o planeta!
            </p>

            <h2 class="titulo-secao">🔬 Como as Placas Solares Funcionam?</h2>
            
            <p class="texto-narrativa">
                Mas você deve estar se perguntando: <em>"Agrinho, como esses painéis pretos conseguem criar energia?"</em> É pura ciência! As placas são feitas principalmente de <strong>silício</strong>, um elemento químico semicondutor muito abundante na Terra (encontrado na areia!). 
            </p>

            <p class="texto-narrativa">
                Quando as partículas de luz do Sol (chamadas fótons) atingem as células de silício da placa solar, elas movimentam os elétrons desse material. Esse movimento ordenado gera uma corrente elétrica contínua, que passa por um aparelho chamado inversor e se transforma na energia prontinha para ligar qualquer aparelho na fazenda.
            </p>

            <p class="texto-narrativa">
                O <strong>potencial</strong> das placas solares no Brasil é gigantesco! Como nosso país recebe uma quantidade massiva de radiação solar o ano inteiro, uma pequena área com placas consegue abastecer propriedades inteiras. Além disso, elas duram mais de 25 anos gerando energia limpa, silenciosa e totalmente renovável, evitando a emissão de toneladas de gases poluentes na atmosfera.
            </p>

            <div id="fala-destacada-agrinho">
                <p>🗣️ Agrinho resume: "Instalar placas solares no campo é unir a inteligência humana à generosidade do Sol. Produzimos mais alimentos, economizamos dinheiro e preservamos a natureza para as próximas gerações!"</p>
            </div>

        </main>

        <section id="secao-final">
            <h3>🎯 Hora de testar seus conhecimentos!</h3>
            <p>Agora que você aprendeu tudo sobre energia solar e o agro sustentável comigo, que tal encarar um desafio divertido?</p>
            <a href="https://wayground.com/join?gc=09160969" target="_blank" class="botao-quiz">Jogar o Quiz no Wayground 🚀</a>
        </section>

    </div>

    <script>
        // Seleção dos elementos do HTML (DOM)
        const botaoEnviar = document.getElementById('btnEnviarNome');
        const inputNome = document.getElementById('inputNomeUsuario');
        const painelBoasVindas = document.getElementById('mensagem-boas-vindas');

        // Adiciona um evento de clique ao botão
        botaoEnviar.addEventListener('click', function() {
            // Armazenamento do valor em uma variável antes de exibir (Requisito da rubrica)
            let nomeDoVisitante = inputNome.value.trim();

            // Validação simples: se o usuário não digitar nada, definimos um nome padrão
            if (nomeDoVisitante === "") {
                nomeDoVisitante = "Amigo(a) do Agro";
            }

            // Manipulação do DOM: altera o texto interno do elemento
            painelBoasVindas.innerHTML = `🌱 Olá, <strong>${nomeDoVisitante}</strong>! O Agrinho preparou essa história especial para você. Vamos aprender juntos!`;
            
            // Manipulação do DOM: altera a propriedade de estilo para exibir a div oculta
            painelBoasVindas.style.display = "block";
            
            // Limpa o campo de texto após o envio
            inputNome.value = "";
        });
    </script>
</body>
</html>
