# Type Rush V12 — Multiplayer

## Jogar no Windows (Node.js 18 ou superior)

1. Extraia o ZIP inteiro.
2. Abra a pasta `type-rush-v12` no terminal (PowerShell ou Prompt de Comando).
3. Execute `npm start` (ou `node server.js`). Não é necessário instalar dependências npm.
4. Abra http://localhost:3000 no navegador.
5. Clique em Multiplayer, crie uma sala, copie o código e compartilhe com seus amigos.

Para testar sozinho, abra uma segunda aba ou janela. Cada aba tem uma conexão própria; você pode editar o apelido e escolher um carro antes de entrar. A sala aceita de 2 a 4 jogadores, e o anfitrião inicia quando os convidados estiverem prontos.

## Amigos em outros computadores

- Na mesma rede Wi-Fi: execute `ipconfig` no PC que está rodando o servidor e use o endereço IPv4 da rede local, por exemplo `http://192.168.1.10:3000`. O firewall do Windows deve permitir Node.js na rede privada. Todos precisam acessar o mesmo servidor.
- Pela internet: hospede o projeto em um serviço que execute um servidor Node.js persistente. Comando de inicialização: `npm start`. O servidor usa a variável de ambiente `PORT` quando definida. Compartilhe a URL publicada e o código da sala. O ZIP não publica o servidor automaticamente; não é indicado usar apenas hospedagem estática ou funções serverless, pois as salas ficam na memória de uma instância única.
- O modo solo ainda funciona abrindo `index.html` diretamente, mas o multiplayer exige o servidor.

## Funcionalidades

- Sala privada com código de seis caracteres, anfitrião, estado de pronto, carro e apelido do jogador.
- Modos tempo, palavras e código, texto compartilhado, largada sincronizada, progresso e classificação atualizados aproximadamente a cada 220 ms (mais latência da rede).
- Resultado calculado pelo servidor com nome, posição, carro, tempo, PPM, erros e acerto. Modo palavras: até 180 segundos para terminar; jogadores que não concluem são identificados.
- Revanche na mesma sala; quem sai durante a corrida aparece como não concluinte. Salas vazias/inativas são descartadas; reiniciar o servidor elimina salas.
- 12 carros, garagem, bots no modo solo, histórico local e motores sintetizados preservados.
- Nova trilha original de rock com guitarra distorcida, baixo e bateria, renderizada localmente em MP3; pausa durante a corrida e no resultado.

## Limitações do protótipo

Não inclui contas, ranking global, matchmaking público, persistência de salas ou proteção competitiva completa contra trapaças. O backend calcula os resultados a partir das entradas recebidas, mas um cliente modificado ainda pode automatizar a digitação. Para exposição pública em escala, adicione limitação de requisições, autenticação, observabilidade, armazenamento compartilhado e HTTPS por meio da plataforma de hospedagem. Não há custos de API ou banco de dados no projeto; a hospedagem pode ter custos próprios.

Validação: sintaxe Node.js e teste de dois clientes Chromium carregados em memória, comunicando-se com o servidor HTTP real através de uma ponte de teste. Criação/entrada na sala, configurações, pronto, largada, texto idêntico, atualização de progresso, correção de erro, classificação e revanche passaram. A abertura direta do servidor no navegador foi bloqueada pelo ambiente de teste; não houve teste externo pela internet nem validação auditiva humana da música.
