DOCTYPE html>
<html lang="pt-BR">
  <head>
    <meta charset="UTF-8" />
    <title>Roblox interativo</title>
    <style>
      body { font-family: Arial, sans-serif; padding: 20px; }
      button { margin: 5px; padding: 10px 15px; font-size: 16px; }
      #resultado { margin-top: 20px; font-size: 18px; }
    </style>
  </head>
  <body>
    <h1>Roblox interativo</h1>
    <p>Bem-vindo ao meu site</p>
    <p>Qual jogo é o mais favorito? Se você acertar, ganha 1 ponto!</p>

    <div id="pontos">Pontos: 0</div>

    <button id="vote1">Campo de batalha</button>
    <button id="vote2">Lendas do vôlei</button>
    <button id="vote3">Evade</button>
    <button id="showPercent">Mostrar porcentagens</button>

    <div id="resultado">Clique em um jogo para votar e ganhar pontos.</div>

    <script>
      const votos = { campo: 0, volei: 0, evade: 0 };
      const resultado = document.getElementById('resultado');
      const pontosDisplay = document.getElementById('pontos');
      let pontos = 0;
      const respostaCorreta = 'campo';

      function atualizaResultado() {
        resultado.textContent = `Votos: Campo de batalha ${votos.campo}, Lendas do vôlei ${votos.volei}, Evade ${votos.evade}.`;
      }

      function atualizaPontos() {
        pontosDisplay.textContent = `Pontos: ${pontos}`;
      }

      function registrarResposta(escolha) {
        if (escolha === respostaCorreta) {
          pontos += 1;
          atualizaPontos();
          resultado.textContent = 'Acertou! Você ganhou 1 ponto.';
          return;
        }

        resultado.textContent = 'Não foi dessa vez. Tente outra escolha para ganhar ponto!';
      }

      function mostrarPorcentagens() {
        const total = votos.campo + votos.volei + votos.evade;
        if (total === 0) {
          resultado.textContent = 'Ainda não há votos. Vote em um jogo primeiro!';
          return;
        }

        const pcCampo = ((votos.campo / total) * 100).toFixed(1);
        const pcVolei = ((votos.volei / total) * 100).toFixed(1);
        const pcEvade = ((votos.evade / total) * 100).toFixed(1);

        resultado.innerHTML = `Porcentagens:<br>
          Campo de batalha: ${pcCampo}%<br>
          Lendas do vôlei: ${pcVolei}%<br>
          Evade: ${pcEvade}%`;
      }

      document.getElementById('vote1').addEventListener('click', () => {
        votos.campo += 1;
        registrarResposta('campo');
        atualizaResultado();
      });

      document.getElementById('vote2').addEventListener('click', () => {
        votos.volei += 1;
        registrarResposta('volei');
        atualizaResultado();
      });

      document.getElementById('vote3').addEventListener('click', () => {
        votos.evade += 1;
        registrarResposta('evade');
        atualizaResultado();
      });

      document.getElementById('showPercent').addEventListener('click', mostrarPorcentagens);
      atualizaPontos();
    </script>
  </body>
</html>
