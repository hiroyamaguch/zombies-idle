---
name: nova-funcionalidade
description: "Desenvolve uma funcionalidade do Zumbis Idle (pasta zombies-idle) com a equipe de agentes. O desenvolvedor constrói; o revisor e o agente de desempenho conferem o código e o peso; o tester e o jogador validam a entrega, o equilíbrio da sobrevivência e o engajamento. Use quando o usuário pedir para criar, mudar ou ajustar algo no jogo."
argument-hint: "<o que desenvolver>"
---

# Desenvolver uma funcionalidade com a equipe

Pedido: $ARGUMENTS

Você coordena uma equipe de cinco agentes, definidos em `.claude/agents/`:

| Agente | Pergunta que responde |
|---|---|
| `desenvolvedor` | Como construir isto dentro das regras do projeto? |
| `revisor` | O código está certo e a documentação bate com ele? |
| `desempenho` | O jogo ficou pesado para ficar aberto por horas no navegador? |
| `tester` | A funcionalidade foi entregue? A sobrevivência continua tensa e justa? |
| `jogador` | Uma pessoa que só quer se divertir ficou presa ao jogo? |

O seu trabalho é escrever o pedido de cada um, ler os relatórios, decidir o que volta para correção e contar o resultado ao usuário. Os agentes não enxergam esta conversa: tudo de que um deles precisa tem de estar no pedido que você escreve.

A raiz do jogo é a pasta que contém `CLAUDE.md` e `docs/`; se a sessão foi aberta na pasta de cima, é `zombies-idle/`.

## 1. Fechar o pedido

Leia `README.md` e `docs/design.md` e escreva na conversa:

- **O que o jogador passa a poder fazer ou ver.**
- **Critérios de aceite**: de três a seis, cada um verificável na tela ou pelo gancho de teste.
- **Fora do escopo**: o que esta rodada não faz.

Se o pedido deixa em aberto algo que mudaria o que será construído, pergunte ao usuário uma vez, antes de começar. Se não, declare as suposições e siga. Se o pedido contraria um pilar do jogo ou uma restrição de `CLAUDE.md`, diga isso antes de construir.

Se o `README.md` ainda lista como abertas decisões de que o pedido depende (o que passa de um sobrevivente para o outro, se o jogo tem fim, uma biblioteca, um serviço externo), leve-as ao usuário antes de construir. Biblioteca só entra combinada, e o combinado vai para as decisões do `README.md`.

**Primeira rodada.** Enquanto não existirem o gancho `window.__jogo` e `ferramentas/navegador.js conferir`, os outros agentes não têm como testar nada. Inclua nos critérios de aceite o gancho mínimo, `conferir`, uma sessão de jogo por comandos (`abrir`, cliques, `avancar`, `ver`, `fechar`) com o relógio da página nas mãos da ferramenta, um comando de ausência, e `ferramentas/simular.js` com ao menos dois robôs que joguem de jeitos diferentes, conforme a lista planejada em `docs/arquitetura.md`.

**Originalidade.** A referência do jogo é o Project Zomboid, e dele vêm só as mecânicas. Se o pedido trouxer o nome, o mapa, as cidades, os personagens, os textos, a aparência ou uma lista dele (traços, profissões, itens), ou de outro jogo existente, proponha um equivalente próprio antes de construir (ver `CLAUDE.md`).

## 2. Guardar a base

Os avaliadores comparam o antes com o depois. Na raiz do jogo:

```
git status --short
BASE=$(git stash create); BASE=${BASE:-HEAD}
mkdir -p <pasta temporária>/antes && git archive "$BASE" | tar -x -C <pasta temporária>/antes
```

`git stash create` registra o estado atual dos arquivos em um commit solto e não altera nada na pasta; quando não há mudança pendente ele não devolve nada, e a base é o último commit. Anote a referência e o caminho de `<pasta temporária>/antes/index.html` para passar aos agentes.

Se o último commit ainda não tem `index.html`, não há base: diga aos agentes que é a primeira versão e que avaliam só a atual.

Se já havia trabalho sem commit, a comparação parte desse estado, e não do último commit. Avise o usuário no relatório final.

## 3. Desenvolver

Inicie o `desenvolvedor` com a descrição, os critérios de aceite e o que está fora do escopo. Leia o resumo dele com atenção às suposições e às pendências declaradas.

## 4. Conferência técnica: revisor e desempenho, ao mesmo tempo

Esses dois vêm primeiro, e juntos, por dois motivos. O revisor só lê, então não atrapalha a medição; o tester e o jogador abrem navegadores e rodam simulações, o que distorce os números de desempenho. E não compensa validar o jogo com um código que ainda vai mudar.

Passe a cada um: a descrição e os critérios, o resumo do desenvolvedor, a referência da base e o caminho do `index.html` da pasta de base.

O agente de desempenho e o tester têm orçamento de tempo próprio (uns 15 minutos cada), escrito na definição deles. No pedido, diga o que é específico desta mudança (o que exercitar, a suspeita de custo, se as regras, os números ou o formato do jogo salvo mudaram) e não encomende baterias: nada de fixar número de vidas, robôs extras, perfis ou listas de medições. No primeiro jogo, pedidos assim ("20 partidas por robô, e também em outras duas dificuldades", "meça 1, 2, 3 e 4") fizeram rodadas de 30 a 45 minutos. Se uma pergunta precisa mesmo de mais, peça-a no lugar de outra coisa e diga por quê.

## 5. Validação de jogo: tester e jogador, ao mesmo tempo

Ao `tester`: a descrição e os critérios, o resumo do desenvolvedor, a base, se as regras ou os números mudaram em relação a ela (sem mudança neles, ele pula a simulação) e se o estado do jogo ganhou ou perdeu campos (com mudança, ele confere um jogo salvo da versão anterior).

Ao `jogador`: quase nada. Ele não recebe a especificação, nem o resumo do desenvolvedor, nem detalhe técnico. Peça que jogue a versão atual e conte como foi. Sobre a novidade, no máximo a linha que um jogador leria em uma nota de atualização; muitas vezes é melhor não dizer nada e ver se ele a percebe sozinho. Se a funcionalidade mira um tipo de jogador diferente do perfil padrão do agente, descreva esse perfil no pedido.

Enquanto o jogo não tem nada jogável (só a base técnica), dispense o jogador e diga isso no relatório.

## 6. Correções

Os relatórios são evidência, não ordens. Separe os apontamentos em três grupos:

1. **Causado por esta funcionalidade e quebra um critério, uma regra do projeto ou um limite de desempenho.** Volta para o desenvolvedor.
2. **Causado por esta funcionalidade, mas é uma questão de escolha.** Decida você; se a decisão muda o que foi pedido, leve ao usuário.
3. **Já existia, ou está fora do escopo.** Vai para o relatório final como sugestão e não entra neste ciclo. O relato do jogador costuma trazer vários desses, e eles são boa matéria-prima para `/avaliar-funcionalidades`.

Envie o grupo 1 ao mesmo agente `desenvolvedor` que fez o trabalho, continuando a conversa com ele para aproveitar o contexto. Inclua o texto dos avaliadores como veio, com o cenário e a evidência; um resumo seu perde os passos para reproduzir.

Depois da correção, repita só as avaliações cujo veredito pode mudar: uma correção em regra ou em número de jogo pede revisor e tester; uma correção na tela ou no laço da página pede revisor e desempenho; uma troca de texto pede, no máximo, o revisor.

São no máximo duas rodadas de correção por etapa. Se ainda assim não fechar, pare e leve o impasse ao usuário com as opções, em vez de continuar girando.

Quando dois avaliadores discordarem, por exemplo o tester dizendo que o equilíbrio melhorou e o jogador dizendo que se entediou, não tire a média. Os robôs medem o equilíbrio e o jogador mede a experiência; apresente os dois, com a evidência de cada um.

## 7. Fechar

- Confira se a documentação acompanhou a mudança, conforme `CLAUDE.md`: regras e números em `docs/design.md`, gancho, estrutura, formato do jogo salvo e ferramentas em `docs/arquitetura.md`, versão em `docs/versoes.md`, estado no `README.md`. Se o equilíbrio mudou, registre o resultado do tester em `docs/balanceamento.md`, que é onde fica o histórico dos testes.
- Se o estado do jogo mudou, confira que `docs/versoes.md` diz o que acontece com os jogos salvos das versões anteriores.
- Rode `node ferramentas/navegador.js conferir` uma última vez e feche as sessões que tenham ficado abertas: `for s in dev revisor tester jogador; do node ferramentas/navegador.js fechar --sessao $s; done`.
- Não faça commit nem push. Ofereça.

Relate ao usuário, nesta ordem:

1. O que mudou para quem joga e como ver (abrir o `index.html` ou o servidor local, conforme o `README.md`).
2. O veredito de cada agente, uma linha por agente.
3. O que foi corrigido pelo caminho.
4. O que ficou em aberto e as sugestões fora do escopo.
5. Qualquer avaliação que não foi feita ou não terminou, dito com todas as letras.

## Proporção

A equipe inteira é para uma funcionalidade. Para mudanças menores, use só quem tem o que dizer e informe no relatório quem ficou de fora e por quê:

- **Só uma regra ou um número de jogo:** desenvolvedor, tester e revisor (este para conferir a documentação).
- **Só visual ou texto:** desenvolvedor, revisor e desempenho; o jogador entra se a mudança altera o que se entende na tela.
- **Correção de bug:** desenvolvedor, revisor e tester.
