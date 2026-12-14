# Zumbis Idle (nome provisório)

Jogo idle de sobrevivência a zumbis para navegador: o jogador escolhe o que o sobrevivente faz, e ele faz sozinho, com o jogo aberto ou fechado. Este arquivo é o ponto de partida do repositório: resume o projeto para quem chega, pessoa ou assistente, e aponta para os detalhes em `docs/`.

## Objetivo

Fazer um jogo com as regras e o funcionamento de um jogo de sobrevivência a zumbis como o Project Zomboid (um sobrevivente, fome, sede e cansaço, casas para saquear, habilidades que sobem com o uso, morte definitiva), com uma diferença: ser idle. O jogador não conduz o sobrevivente passo a passo. Ele escolhe uma atividade, o sobrevivente a repete sozinho, e o jogo continua andando com a aba fechada.

A estrutura e a equipe de agentes vieram do Conquista (`../new-war`), que as tinha herdado do Linha de Contenção (`../zombies-td`).

## Decisões

Tomadas por quem mantém o projeto em 13 de dezembro de 2026.

- **Gênero e referência:** idle de sobrevivência a zumbis. A referência é o Project Zomboid: vêm dele as mecânicas e o jeito de o mundo funcionar.
- **Originalidade:** do jogo de referência entram as mecânicas: necessidades, saque, habilidades que sobem com o uso, barulho que atrai zumbis, mordida fatal, luz e água que acabam, morte definitiva num mundo que continua. Não entram o nome, o mapa e as cidades, os personagens, os textos, a arte, nem as listas dele copiadas (traços, profissões, itens, tabelas de números). "Zomboid" não pode estar no nome do jogo. O cenário, os nomes e os números são próprios.
- **Como se joga:** uma atividade por vez. O jogador escolhe o que o sobrevivente faz (saquear um prédio, descansar, e as que vierem), e ele repete a atividade sozinho até o jogador trocar ou até não haver mais o que fazer nela. Há um sobrevivente só.
- **Jogo fechado:** o jogo continua andando com a aba fechada, pela mesma conta do jogo aberto, e o sobrevivente pode morrer sem o jogador ver. A atividade em que o jogador deixa o sobrevivente antes de sair é uma decisão do jogo.
- **Morte:** definitiva. Chega um novo sobrevivente ao mesmo mundo: o abrigo, o estoque e os prédios já saqueados ficam como estavam, e as habilidades recomeçam do zero. Faz o papel do recomeço dos jogos idle.
- **Plataforma:** navegador, sem etapa de build (ver `CLAUDE.md`).
- **Equipe de agentes:** a mesma do Conquista, adaptada a este jogo (`.claude/agents/` e `.claude/skills/`).

### Suposições do primeiro protótipo

Postas na coordenação da primeira rodada, para o protótipo poder ser construído. Nenhuma foi decidida por quem mantém o projeto, e todas podem mudar.

- **Escala de tempo:** um dia de jogo dura uma hora de verdade.
- **Teto do tempo fora:** o jogo conta até 8 horas de ausência. Depois disso o tempo não anda.
- **Cenário:** uma rua de uma cidade fictícia do interior do Brasil.
- **Aparência:** painéis e texto em HTML comum, sem imagem. Computador primeiro, com um layout de uma coluna que já cabe no celular.
- **Jogo salvo:** no próprio navegador, gravado sozinho.
- **Números:** os comuns do JavaScript. O jogo não tem números gigantes.

### Em aberto

- **O que entra depois do primeiro protótipo, e em que ordem:** o abrigo com barricada e os ataques à noite; luz e água que acabam; o barulho; fabricação e cozinha; plantar e pescar; traços do sobrevivente; veículos.
- **O que passa de um sobrevivente para o outro além do mundo:** um diário, um recorde, algo aprendido.
- **Tamanho e fim:** se o jogo tem um fim, ou se o objetivo é só aguentar o máximo de dias.
- **Progresso entre aparelhos,** que pede um serviço à parte, e exportar e importar o jogo salvo por texto.
- **Deploy:** onde publicar. Os dois jogos anteriores estão na Vercel.
- **Nome:** "Zumbis Idle" é provisório.

## Estado atual

Atualizado em 13 de dezembro de 2026.

- **Código:** nenhum ainda.
- **Ferramentas de teste:** nenhuma ainda; a lista planejada está em [docs/arquitetura.md](docs/arquitetura.md#ferramentas-de-teste).

## Próximos passos

1. Primeiro protótipo jogável: um sobrevivente numa rua, com necessidades, saque com risco de zumbi, habilidades que sobem com o uso, morte e novo sobrevivente no mesmo mundo, e o jogo andando com a aba fechada. Junto, o gancho `window.__jogo`, o `ferramentas/navegador.js` com `conferir` e o `ferramentas/simular.js` com robôs simples. As regras estão em [docs/design.md](docs/design.md#regras).
2. Avaliar o protótipo com a equipe e escolher o que entra em seguida.
