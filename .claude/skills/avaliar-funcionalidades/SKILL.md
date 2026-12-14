---
name: avaliar-funcionalidades
description: "Avalia o que o Zumbis Idle (pasta zombies-idle) tem hoje e propõe, em ordem de prioridade, o que acrescentar. Use quando o usuário perguntar o que o jogo já tem, o que falta, o que fazer em seguida, pedir ideias de funcionalidades ou quiser escolher a próxima coisa a desenvolver."
argument-hint: "[foco opcional, por exemplo: primeiros minutos, atividades, a volta, a morte, habilidades, tema]"
---

# Avaliar as funcionalidades do jogo

Esta avaliação responde a duas perguntas de quem mantém o Zumbis Idle (nome provisório), um jogo idle de sobrevivência a zumbis para navegador, que tem o Project Zomboid como referência: o que o jogo tem hoje e o quanto cada parte funciona; e o que vale a pena construir em seguida, em que ordem.

Quem mantém o projeto ainda está aprendendo a fazer jogos. O que ajuda é uma recomendação com motivo, e não um catálogo de trinta ideias.

Foco pedido: $ARGUMENTS

Sem foco, avalie o jogo inteiro. Com foco, faça o levantamento geral mais curto e aprofunde a área pedida.

Esta skill só lê. Ela não altera o jogo nem a documentação.

A raiz do jogo é a pasta que contém `CLAUDE.md` e `docs/`; se a sessão foi aberta na pasta de cima, é `zombies-idle/`.

## 1. Levantar o que existe

Leia `README.md` (decisões, estado atual e próximos passos), `docs/design.md`, `docs/balanceamento.md`, `docs/roadmap.md` e `docs/versoes.md`. Depois confirme no código: a documentação pode estar atrasada e o que chega ao jogador é o código. Uma divergência entre os dois é um achado e entra no relatório.

**Se ainda não há jogo**, a avaliação vira uma proposta de primeiro protótipo, a partir das decisões do `README.md`. Para cada decisão em aberto de que o protótipo dependa, traga duas ou três opções, com o que cada uma dá a quem joga, o que ela pede de esforço num jogo de navegador sem build, o risco para o equilíbrio e qual protótipo testaria a ideia mais rápido. Pule os passos 2 a 4 e siga para o 5 com candidatas a primeiro protótipo.

## 2. Juntar evidência de jogo

O levantamento diz o que existe. Ele não diz se funciona para quem joga. Há duas fontes baratas para isso:

- **Uma sessão de jogo.** Inicie o agente `jogador` logo no começo, para ele jogar a versão atual enquanto você faz o resto. Peça só que jogue e conte como foi. Não adiante o que você suspeita: um agente que recebe a hipótese pronta tende a devolvê-la confirmada. Dispense a sessão se o usuário pediu uma avaliação rápida, se já há nesta conversa um relato do jogador sobre esta mesma versão, ou se `ferramentas/navegador.js` ainda não permite jogar.
- **O equilíbrio.** Use os resultados de `docs/balanceamento.md` se forem da versão atual (compare com o número em `#versao`, no `index.html`). Se estiverem velhos e `ferramentas/simular.js` existir, rode-o com poucas vidas.

## 3. Montar o inventário

Uma tabela com uma linha por área: o que existe, o estado e a evidência.

Áreas: o loop central (o que o jogador decide em cada visita e por quê); os primeiros minutos (o jogador entende sozinho o que fazer, e algo acontece logo?); as atividades (quantas são, e se alguma domina ou nunca é escolhida); o sobrevivente (necessidades, saúde, ferimentos); o saque e o mundo (o que há para achar, e o que acontece quando acaba); os zumbis e o risco; as habilidades; o abrigo; o que piora com os dias (luz, água, a horda); o tempo com o jogo fechado e a volta (o jogo conta o que aconteceu?); a morte e o sobrevivente seguinte (a morte parece justa? o que fica ajuda?); o ritmo (de quanto em quanto tempo há algo para ver ou decidir); a leitura da tela; interface e avisos; tema (parece um mundo com zumbis?); a distância do jogo de referência (o que foi mantido, o que mudou, e se há algo copiado que precisa virar próprio); arte; som; o jogo salvo (gravação automática, exportar e importar, versões antigas); acessibilidade e opções (cores, tamanho dos alvos de clique, movimento na tela); base técnica (o custo de deixar a aba aberta, a volta depois de uma ausência longa, tela pequena, testes, deploy).

Estados: **sólido**, **raso** ou **ausente**. Raso é o que existe, mas não gera decisão, não é percebido por quem joga ou não dá gosto de usar.

A evidência é um número dos robôs, uma observação do jogador, uma medição de desempenho ou um trecho do código. Quando não houver evidência, diga que é a sua leitura.

## 4. Diagnosticar

O que está segurando o jogo hoje, considerando a etapa do roadmap em que ele está? Dois a quatro pontos, tirados da evidência.

Separe os problemas no que já existe, que se resolvem ajustando, das coisas que faltam, que se resolvem construindo. Em um protótipo que ainda está validando o loop de jogo, aprofundar o loop vale mais do que acrescentar conteúdo: mais dez prédios para saquear não salvam um jogo em que a escolha da atividade não pesa. Neste jogo, os primeiros minutos, o peso de cada escolha, a morte que dá para entender e o motivo para voltar costumam vir antes de quase tudo.

## 5. Listar as candidatas

Fontes de ideias: o diagnóstico; os itens pendentes do roadmap; as mecânicas do Project Zomboid que ainda não entraram, e o que quem o joga sentiria falta; o que quem joga jogos idle espera do gênero; as outras referências de `docs/roadmap.md`; e os pilares do próprio jogo, com a pergunta "o que faria o pilar principal importar mais?".

As mecânicas do jogo de referência e do gênero podem ser usadas à vontade. O nome, o mapa, as cidades, os personagens, os textos, a aparência e as listas dele (traços, profissões, itens), não: proponha coisas originais.

Para cada candidata:

- **O que o jogador ganha**, em uma frase, nas palavras de quem joga.
- **Qual ponto do diagnóstico resolve.**
- **Qual pilar atende** (os pilares estão em `docs/design.md`). Uma candidata que não atende a nenhum precisa de um motivo forte.
- **Tamanho**: pequena (cabe em uma rodada da equipe), média, ou grande. Se for grande, diga como dividir.
- **Riscos**: para o equilíbrio (uma atividade que domina as outras, a morte rara demais ou ao acaso demais, a ausência que sempre mata), para o desempenho (o custo da aba aberta e a volta da ausência), para os jogos salvos (a mudança mexe no jogo de quem já joga?) e para a complexidade das regras, que o jogador precisa entender e os robôs precisam saber jogar.
- **Precisa de algo a combinar?** Biblioteca, arquivo de imagem, fonte ou som, serviço externo: diga, porque isso depende de quem mantém o projeto (ver `CLAUDE.md`).
- **Como a equipe valida**: um rascunho de três a cinco critérios de aceite e o que o tester e o jogador devem observar.

## 6. Priorizar

Ordene pelo quanto cada candidata aumenta a chance de o jogador ficar e voltar, em relação ao esforço. Recomende as três primeiras e justifique a ordem entre elas.

O resto vai em uma linha cada, em "depois" ou "agora não", com o motivo. Dizer o que não fazer agora é tão útil quanto dizer o que fazer.

## 7. Entregar

Responda na conversa, sem criar arquivo, começando pela recomendação:

1. As três funcionalidades recomendadas (ou as decisões propostas, se o jogo ainda não existe), com o detalhe do passo 5.
2. O diagnóstico que as sustenta.
3. O inventário em tabela, se houver jogo.
4. As demais candidatas, uma linha cada.
5. As divergências encontradas entre a documentação e o código, se houver.

Se o jogador ainda não terminou a sessão, espere o relato dele antes de concluir; é a evidência principal e não pode ser suposta.

Termine perguntando qual funcionalidade desenvolver. Quando o usuário escolher, siga com `/nova-funcionalidade`, levando a descrição e os critérios de aceite. Atualize `docs/roadmap.md` ou as decisões do `README.md` só se o usuário pedir ou decidir.
