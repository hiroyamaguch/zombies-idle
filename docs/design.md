# Design

Pilares, regras, números, metas de ritmo e aparência do jogo. As decisões de quem mantém o projeto estão no [README](../README.md#decisões); aqui fica o detalhe.

## Pilares

Propostos a partir das decisões de 13 de dezembro de 2026; a confirmar com o primeiro protótipo.

1. **Um sobrevivente, uma atividade.** O jogador não conduz o sobrevivente: escolhe o que ele faz, e ele faz sozinho. A decisão do jogo é qual atividade escolher agora, e qual deixar rodando antes de sair.
2. **O perigo não espera.** O mundo anda com o jogo fechado, e o sobrevivente pode morrer sem o jogador ver. Sair rende e arrisca; ficar no abrigo é seguro e gasta o estoque.
3. **A morte é definitiva, e o mundo continua.** Cada sobrevivente é uma história com fim. O abrigo, o estoque e os prédios vazios ficam para o próximo.
4. **Aprende-se fazendo.** As habilidades sobem com o uso, e um sobrevivente experiente faz diferença.

Duas exigências saem dos pilares 2 e 3, porque sem elas a morte parece roubo:

- O risco de uma atividade aparece na tela antes de o jogador escolhê-la.
- O jogo conta o que aconteceu enquanto o jogador não olhava, e toda morte tem uma causa que dá para ler.

A medida de progresso é o número de dias que um sobrevivente aguenta, e o recorde entre eles.

## Regras

O esqueleto do primeiro protótipo. Os detalhes e os números entram aqui quando forem construídos.

- **Tempo.** O jogo tem dias e horas próprios, que andam numa escala fixa em relação ao relógio de verdade (ver [Números](#números)), com o jogo aberto ou fechado.
- **Sobrevivente.** Um por vez. Tem saúde e três necessidades: fome, sede e cansaço. As necessidades andam com o tempo de jogo. Comer e beber gastam o estoque do abrigo; descansar tira o cansaço. Uma necessidade no limite tira saúde, e saúde em zero mata.
- **Atividades.** Uma por vez, em ciclos. Cada ciclo leva um tempo de jogo e dá um resultado. O sobrevivente repete a atividade até o jogador trocar ou até ela não ter mais o que fazer; aí ele volta ao abrigo e descansa.
- **Saque.** A rua tem prédios. Cada prédio tem uma quantidade finita de coisas para achar e um risco. O que foi tirado não volta.
- **Zumbis.** Saquear pode dar em encontro, que se resolve sozinho, conforme a habilidade e o estado do sobrevivente. Ele pode sair ileso, ferido ou mordido. Ferimento sara com descanso. Mordida mata, depois de um prazo.
- **Habilidades.** Sobem com o uso da atividade ligada a elas e melhoram o resultado dela.
- **Morte.** A tela diz quantos dias o sobrevivente aguentou e do que ele morreu. Chega um novo sobrevivente ao mesmo mundo, com as habilidades do zero; o abrigo, o estoque e o estado dos prédios ficam. O recorde de dias fica guardado.
- **Tempo fora.** É o mesmo cálculo do jogo aberto, até um teto de horas. O sobrevivente continua na atividade em que foi deixado e corre os mesmos riscos. Se ele morre, o mundo espera o jogador voltar.

Fora do primeiro protótipo: barricar o abrigo e os ataques à noite, luz e água que acabam, o barulho, fabricação e cozinha, plantar e pescar, traços do sobrevivente, veículos.

## Números

A definir no primeiro protótipo. Dois pontos de partida, que são suposições (ver o [README](../README.md#suposições-do-primeiro-protótipo)): um dia de jogo dura uma hora de verdade, e o tempo fora conta até 8 horas.

## Metas de ritmo

A definir com o primeiro protótipo. São os alvos que os robôs e o tester usam para dizer se o jogo está equilibrado (o método está em [balanceamento.md](balanceamento.md)):

- Tempo até o primeiro resultado de uma atividade, para quem acabou de abrir o jogo.
- De quanto em quanto tempo o jogador presente tem uma decisão a tomar.
- Quantos dias aguenta um sobrevivente bem conduzido, um mal conduzido e um deixado sozinho.
- Quanto estoque é preciso para atravessar uma noite fora.
- O que o segundo sobrevivente encontra, e se ele tem como ir mais longe que o primeiro.

## Arte e tema

O cenário é próprio (ver o README). A tela precisa deixar claro, de relance, como o sobrevivente está, o que ele está fazendo e quanto falta, o que há no estoque, e o risco de cada escolha.

## Som

A definir.
