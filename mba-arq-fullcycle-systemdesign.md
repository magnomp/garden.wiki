## Requisitos não funcionais

Não dizem respeito a funcionalidades, mas sim a atributos do sistema: Disponibilidade, aguentar uma quantidade X de usuários simultaneamente, etc.

Teorema CAP - Balanceamento entre Consistency/Availability/Partition tolerance. Basicamente, você escolhe dois desses e abre mão do terceiro. Tolerância de partição é a capacidade de um sistema distribuído tolerar uma falha na rede que o separe em duas ou mais partições isoladas

Você precisa ter dados sobre a solução. Exemplo:
- Quantos DAU (Daily Active Users) são esperados?
- Destes, quantos vão parar na home e quantos vão até o checkout?
- Qual a taxa de conversão?
- Quantos requests vão ocorrer por usuário?
- Quanto de dados será trafegado? 

Estes dados podem vir de um sistema anterior, um caso de uso semelhante, ou serem estimativas. No fim das contas sempre vai haver algum nível de estimativa, mas ter dados proximos da realidade é importante para ajudar a dimensionar o hardware necessario para rodar a solução, qual a latencia esse hardware vai alcançar, custos, etc.