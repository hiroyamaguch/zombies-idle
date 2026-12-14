# Arquitetura

Mapa dos arquivos do jogo, do tempo, do jogo salvo, do gancho de teste e das ferramentas. Ainda não há código; esta página registra o que se planeja e deve ser reescrita conforme o jogo for construído.

## Arquivos (planejado)

- `index.html`: a página, o estilo e o `#versao`.
- `jogo/regras.js`: o estado do jogo, as ações válidas em cada momento, a aplicação de uma ação, o avanço do estado por um tempo decorrido, o gerador com semente e o jogo salvo (o estado virar texto, e um texto voltar a ser estado, inclusive o de versões anteriores). Sem página e sem relógio; roda também no Node.
- `jogo/dados.js`: as tabelas do jogo usadas pelas regras: as atividades, os prédios e o que há em cada um, os itens, as habilidades e os números das necessidades.
- A interface, o desenho, o som, o laço da página (que lê o relógio e diz às regras quanto tempo passou) e a gravação do jogo salvo no navegador, em arquivos próprios em `jogo/`.

## O estado: o que é do mundo e o que é do sobrevivente

A morte troca o sobrevivente e mantém o mundo. Por isso o estado tem duas partes, e todo campo novo precisa dizer de qual é: o que é do sobrevivente (saúde, necessidades, habilidades, ferimentos, atividade em curso) zera na morte; o que é do mundo (o dia, o abrigo, o estoque, o estado dos prédios, o recorde, o gerador com semente) fica.

## O tempo

As regras não sabem que horas são. A página lê o relógio, calcula quantos segundos passaram desde o último passo e entrega esse número às regras, que o convertem em tempo de jogo pela escala de `docs/design.md`. Disso saem quatro coisas, a confirmar na primeira rodada:

- Uma aba em segundo plano, onde o navegador roda o laço uma vez por segundo ou menos, rende o mesmo que uma aba à vista.
- A volta depois de uma ausência é um passo grande, com o tempo que o jogo ficou fechado (até o teto de `docs/design.md`).
- Um passo grande e muitos passos pequenos que somam o mesmo tempo dão o mesmo resultado. Para isso, por dentro, um passo anda de acontecimento em acontecimento (o fim de um ciclo de atividade, uma necessidade que chega ao limite, o prazo de uma mordida, a morte), e os sorteios são feitos por ciclo, nunca por passo.
- O passo para na morte: nada acontece com um sobrevivente morto, e o mundo espera o jogador.

O relógio do computador pode andar para trás (ajuste de hora, mudança de fuso). Tempo negativo conta como zero.

## Números

O jogo não tem números gigantes: dias, itens, níveis e porcentagens cabem com folga nos números comuns do JavaScript. A escrita dos números e do tempo na tela (dias, horas, quantidades) fica em um lugar só do código.

## Jogo salvo

A definir na primeira rodada. O que já vale, por `CLAUDE.md`: é o estado inteiro em JSON, com o número do formato; um jogo salvo por uma versão anterior continua carregando; um texto que não dá para ler é recusado com aviso, sem apagar o que estava guardado. Quando existir, documente aqui os campos, o número do formato atual, o que mudou em cada formato e onde o navegador guarda o texto.

## Gancho de teste: `window.__jogo`

É por ele que os robôs e as ferramentas jogam e leem o estado. Quando existir, documente aqui a tabela de funções (nome, parâmetros, retorno), o formato das ações e os campos do estado que os robôs usam.

Um ponto de partida para o contrato, a confirmar na primeira rodada: `novoJogo({ semente })`, `estado()`, `acoesValidas()`, `agir(acao)`, que devolve o novo estado ou o motivo da recusa, `avancar(segundos)`, que faz o jogo andar esse tempo, e `salvar()` e `carregar(texto)`, que entregam e recebem o jogo salvo.

O que não pode quebrar, desde já:

- Os nomes, parâmetros e retornos documentados.
- Toda ação do jogador que muda o jogo passa pelo gancho e é a mesma ação que a interface usa.
- As regras não dependem da página nem do relógio.
- Todo sorteio que afeta o jogo usa o gerador com semente das regras; o mesmo estado, com as mesmas ações e os mesmos tempos, dá o mesmo resultado.
- Um jogo salvo pela versão anterior carrega na atual.

## Ferramentas de teste

Ficam em `ferramentas/`, rodam com Node 22 ou mais novo, sem dependências, e não alteram o jogo. Nenhuma existe ainda. A equipe de agentes conta com estas, e quem as construir deve documentar aqui o que de fato fazem:

| Arquivo | Para quê |
|---|---|
| `navegador.js` | Abre o jogo em um Chrome sem janela, mudo, com o relógio da página nas mãos da ferramenta: tanto os quadros quanto a data, que é o que o jogo usa para saber quanto tempo passou. O jogo só anda com `avancar`. `conferir` (carrega, confere o gancho, escolhe atividades, avança o tempo, salva e carrega, e leva um sobrevivente até a morte e o seguinte; termina com `ok`); sessões (`abrir`/`fechar --sessao <nome>`) para jogar clicando (num ponto da tela, num botão pelo texto), `avancar <segundos>`, um comando de ausência (fecha a página, adianta o relógio em horas e abre de novo, como quem volta depois), `ver` (captura), `painel` (texto da página) e `avaliar "<expressão>"`; `medir` (trabalho da página com o jogo parado, tempo de resposta ao clique, tarefas longas, tempo da volta depois de uma ausência, quadros durante animações, memória e peso da página e do jogo salvo); `servir` (serve o jogo para abrir num navegador comum); `ajuda` lista os comandos. A parte de abrir o Chrome sem dependências, manter sessões e servir o jogo pode partir de `../new-war/ferramentas/navegador.js` |
| `cenarios.js` | As cenas que `medir` monta pelo gancho: `inicio` (mundo novo), `meio` (vários dias de jogo, estoque cheio, registro comprido), `fim` (muitos sobreviventes depois, com o mundo quase todo saqueado) e `volta` (um jogo salvo de 8 horas atrás sendo carregado) |
| `simular.js` | Robôs de balanceamento: vidas inteiras em segundos, fora do navegador, pelas regras, com sementes fixas e robôs que são jeitos diferentes de jogar. Espera-se algo como `--vidas <n>` (quantos sobreviventes cada robô joga), `--robos <lista>` e `--html <index.html>` (as regras de outra versão, para comparar) |
