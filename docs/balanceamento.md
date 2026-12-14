# Balanceamento

Testes de equilíbrio e histórico do ajuste. Ainda não há jogo para testar.

## Método de teste

A definir junto com os robôs de `ferramentas/simular.js` (ver [arquitetura.md](arquitetura.md#ferramentas-de-teste)). Os robôs são jeitos diferentes de jogar (por exemplo: cauteloso, que só sai com o sobrevivente inteiro e o estoque baixo; imprudente, que saqueia sem parar; ao acaso; ausente, que escolhe uma atividade e só volta 8 horas depois), jogando vidas inteiras em segundos, fora do navegador, com sementes fixas.

O que se mede é quanto tempo cada sobrevivente aguenta e do que ele morre. O que se planeja medir, porque é onde um jogo assim costuma falhar:

- **Dias sobrevividos:** por robô, com a mediana, o menor e o maior, contra as metas de [design.md](design.md#metas-de-ritmo).
- **Escolha contra descuido:** o robô cauteloso deve aguentar claramente mais que o imprudente e que o que joga ao acaso. Se todos morrem no mesmo dia, quem decide é o sorteio ou o relógio.
- **Causa da morte:** quantos morrem de fome, de sede, de ferimento e de mordida. Uma causa só, ou a morte no primeiro encontro, é sinal de problema.
- **Sorte:** o mesmo robô, com sementes diferentes, não deve oscilar entre morrer no primeiro dia e durar um mês.
- **Atividade dominante e atividade morta:** o que os robôs que jogam bem fazem sempre, e o que nunca fazem.
- **Pressão ao longo dos dias:** o estoque e o risco a cada dia. Um trecho longo sem aperto é um trecho sem decisão; um aperto sem saída também é ruim.
- **Presente contra ausente:** o ausente deve aguentar menos que o presente, mas deixar o sobrevivente numa atividade segura, com estoque, e sair por uma noite tem de ser viável.
- **De um sobrevivente para o outro:** o que o segundo encontra. Se ele herda uma rua vazia e morre de fome em um dia, o jogo acabou sem avisar.
- **Habilidades:** quanto sobem numa vida, e se mudam o resultado.
- **Saúde dos números:** nada de `NaN`, `Infinity`, estoque negativo ou necessidade fora dos limites.

## Histórico

Nenhum teste ainda.
