# Zumbis Idle (nome provisório)

Jogo idle de sobrevivência a zumbis para navegador: o jogador escolhe uma atividade para o sobrevivente, que a repete sozinho, com o jogo aberto ou fechado, e pode morrer de vez. A referência é o Project Zomboid. É o terceiro jogo de quem mantém o projeto; os dois primeiros, o Linha de Contenção (tower defense, pasta `../zombies-td`) e o Conquista (estratégia por turnos, pasta `../new-war`), deram o jeito de trabalhar e a equipe de agentes. Quem mantém o projeto ainda está aprendendo a fazer jogos.

O projeto está no começo. As decisões tomadas, as suposições do primeiro protótipo, o que segue em aberto e o estado atual estão no `README.md`.

## Antes de trabalhar

Leia `README.md`. Ele resume o objetivo, as decisões e o estado atual, e aponta para os detalhes.

## Restrições

- O jogo roda no navegador, sem etapa de build: módulos JavaScript que o navegador carrega direto. Biblioteca, framework, serviço externo, etapa de build ou arquivo de imagem, fonte ou som só depois de combinar com quem mantém o projeto; o combinado fica registrado nas decisões do `README.md`.
- O jogo é original. As mecânicas do Project Zomboid e do gênero podem ser usadas; o nome, o mapa e as cidades, os personagens, os textos, a arte, a marca e as listas dele copiadas (traços, profissões, itens, tabelas de números), não. O mesmo vale para qualquer outro jogo existente.
- As regras ficam separadas da tela e não dependem do navegador: nada de DOM, canvas, SVG, áudio ou armazenamento do navegador nas regras. As regras recebem o estado e uma ação (escolher uma atividade, por exemplo) e devolvem o novo estado, ou recusam a ação dizendo o motivo. A interface e os robôs de teste só mexem no jogo por essas ações. O que é válido, quanto dura e quanto arrisca é decidido nas regras; a tela pergunta a elas em vez de repetir a conta.
- O tempo entra nas regras como parâmetro. As regras não leem o relógio nem contam quadros: a página diz quantos segundos passaram, e as regras avançam o estado. Avançar uma hora de uma vez dá o mesmo resultado que avançar um segundo 3.600 vezes. O tempo com o jogo fechado é a mesma conta com um tempo maior, e nela o sobrevivente pode morrer. É isso que deixa os robôs jogarem dias de jogo em segundos, fora do navegador.
- Todo sorteio que decide o jogo (o que se acha, os encontros, os ferimentos) vem do gerador com semente das regras, e é feito por ciclo de atividade, nunca por passo de tempo: o mesmo estado, com as mesmas ações e os mesmos tempos, dá o mesmo resultado, qualquer que seja o tamanho dos passos. Animação e som usam sorteios próprios.
- O jogo salvo é o estado inteiro em JSON, com o número do formato. Um jogo salvo por uma versão anterior continua carregando, e todo campo novo ganha um valor padrão na carga. Um jogo salvo que não dá para ler (estragado, ou de uma versão mais nova) é recusado com um aviso na tela, sem derrubar a página e sem apagar o que estava guardado. Quando uma versão não tem como manter os jogos salvos antigos, isso é combinado antes e registrado em `docs/versoes.md`.
- A morte acontece sem o jogador ver, então ela precisa ser justa: o risco de uma atividade aparece antes da escolha, e o jogo conta o que aconteceu no tempo fora, com a causa de cada morte.
- A página fica aberta por horas, muitas vezes em segundo plano: ela não gasta processador quando nada muda na tela, e a volta depois de uma ausência longa não trava a página.
- Mantenha `window.__jogo` funcionando: os testes e os robôs dependem dele. O contrato está em `docs/arquitetura.md`.
- Textos do jogo e documentação em português do Brasil.
- Ao mudar uma regra ou um número de jogo, atualize `docs/design.md`. Ao mudar o equilíbrio da sobrevivência, registre o motivo em `docs/balanceamento.md`.
- A versão sobe uma vez por commit que muda o jogo. Se o número em `#versao` (`index.html`) ainda é o do último commit, suba-o e abra a entrada em `docs/versoes.md`; se já subiu, só acrescente a mudança a essa entrada. A regra de numeração está no mesmo arquivo.

## Onde fica cada coisa

- `README.md`: resumo do projeto (objetivo, decisões, estado atual e próximos passos). Quando houver jogo, também como rodar, os controles e o deploy. Mantenha o resumo curto e atual.
- `docs/design.md`: pilares, regras, números, metas de ritmo e aparência.
- `docs/balanceamento.md`: testes de equilíbrio e histórico do ajuste.
- `docs/arquitetura.md`: mapa dos arquivos, do tempo, do jogo salvo, do gancho de teste e das ferramentas.
- `docs/versoes.md`: regra de numeração e o que mudou em cada versão.
- `docs/roadmap.md`: próximos passos e referências de mercado.
- `ferramentas/`: testes sem dependências (robôs que jogam dias de jogo fora do navegador e o jogo em um Chrome sem janela). Nenhuma existe ainda; a lista planejada está em `docs/arquitetura.md`.
- `.claude/agents/`: a equipe de agentes que desenvolve o jogo (desenvolvedor, revisor, desempenho, tester e jogador).
- `.claude/skills/`: os comandos `/avaliar-funcionalidades`, que avalia o que o jogo tem e propõe o que construir, e `/nova-funcionalidade`, que constrói com a equipe.

Cada fato fica em um só documento; os outros apontam para ele.
