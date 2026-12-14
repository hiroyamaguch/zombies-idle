# Versões

A versão do jogo aparece ao lado do título, na página. No código, o número fica em um só lugar: o texto do elemento `#versao`, em `index.html`.

## Como numerar

A versão tem três números, como `0.0.3`.

- **Último número:** sobe 1 a cada versão do protótipo, ou seja, a cada commit que muda o jogo.
- **Número do meio:** sobe quando o jogo chega a um marco, como a primeira demo pública. O último número volta a 0.
- **Primeiro número:** fica em 0 até o lançamento público, que será a versão `1.0.0`.

Mudança só de documentação não muda a versão.

## Como publicar uma versão

1. Troque o número em `#versao`, em `index.html`.
2. Acrescente a versão no topo do histórico abaixo, com a data e o que mudou para quem joga.
3. Se a versão mexe no jogo salvo, diga na entrada o que acontece com o progresso de quem já jogava: continua valendo, ou é descartado, e por quê.
4. Comece a mensagem do commit pelo número, como em `0.0.1: primeiro protótipo`.

## Histórico

Nenhuma versão ainda. A primeira será a `0.0.1`.
