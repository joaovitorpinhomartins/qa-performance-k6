# Análise de resultados

Resultados da primeira rodada de testes de performance sobre a aplicação de estoque e aplicação de
fertilizantes, com base no [plano de performance](plano-de-performance.md).

## Resumo

- **A aplicação cumpre os limites até cerca de 50 usuários simultâneos** (por volta de 85 requisições por segundo,
  no perfil de uso do plano). Com 100 usuários, o p95 passa de 1 segundo em todas as operações, contra limites de
  300 e 500 ms.
- **A causa principal é o custo de cada requisição crescer com o número de pedidos acumulados**: cerca de 5 a 6 ms a
  cada 1.000 pedidos, até na consulta mais simples (de 0,79 ms com nenhum pedido
  para 48,5 ms com 8.000).
- Como a aplicação atende **uma requisição por vez**, esse custo vira um **teto de vazão que cai conforme os pedidos se
  acumulam**. Acima do teto, as requisições formam fila e a latência dispara.
- **Com 300 usuários, 16,5% das requisições esgotam o tempo** (10 s). 134 emissões de pedido ficaram sem confirmação.
- Recomendações principais: verificar pedidos vencidos só quando o dia mudar, paginar a lista de pedidos e tornar a
  emissão idempotente (seção 6).

## Ambiente

- k6 v2.4.0, aplicação do repositório [qa-estoque-fertilizantes](https://github.com/joaovitorpinhomartins/qa-estoque-fertilizantes)
  (Node.js, processo único, dados em memória).
- Windows, com o k6 e a aplicação na **mesma máquina**. Máquina: Intel(R) Core(TM) i3-4005U CPU @ 1.70GHz   1.70 GHz e 8,00 GB RAM.
- Execução em novembro de 2026. Resumos completos em [`resultados/`](resultados/).

## 1. Experimento de volume (1 usuário, sem concorrência)

Para cada nível, o script cria os pedidos que faltam e mede 100 vezes cada operação. Como não há fila, o resultado
mostra o custo de cada operação conforme os dados crescem. Cada célula mostra **média / p95**, em milissegundos.

| Pedidos acumulados | Tamanho da lista de pedidos | Consultar estoque | Consultar pedidos | Emitir pedido | Relatório | Agendar pedido |
|---|---|---|---|---|---|---|
| 0 | 12 KB | 0,79 / 1,40 | 0,98 / 1,61 | 1,47 / 3,01 | 2,34 / 3,16 | 1,13 / 2,28 |
| 1.000 | 256 KB | 5,35 / 9,69 | 10,3 / 15,2 | 6,39 / 11,1 | 5,77 / 9,44 | 5,77 / 10,1 |
| 2.000 | 501 KB | 9,55 / 13,7 | 17,6 / 24,1 | 10,7 / 17,9 | 10,4 / 13,8 | 10,8 / 15,9 |
| 4.000 | 990 KB | 21,6 / 34,5 | 38,5 / 63,6 | 23,6 / 42,9 | 26,0 / 48,7 | 21,4 / 34,9 |
| 8.000 | 1,92 MB | 48,5 / 123 | 90,9 / 227 | 53,4 / 143 | 51,0 / 104 | 50,9 / 99,4 |

![Latência p95 por volume de pedidos](img/volume-latencia.png)

O que isso mostra:

- **O custo cresce de forma aproximadamente linear com o volume.** A consulta de estoque devolve poucas centenas de
  bytes, então o tamanho da resposta não explica o crescimento: toda requisição faz trabalho proporcional ao número
  de pedidos. Isso confirma a hipótese H1.
- **A lista de pedidos pesa cerca de 250 bytes por pedido** (aproximadamente 2 MB com 8.100 pedidos) e custa quase o
  dobro da consulta de estoque com 8.000 pedidos (90,9 ms contra
  48,5 ms de média). Isso confirma a H2.
- **Com um usuário, nenhum limite é violado até 8.000 pedidos, mas a margem encolhe.** A lista chega a p95 de
  227 ms, contra o limite de 300 ms. Mantida a tendência linear, o limite seria
  ultrapassado com cerca de 10 mil pedidos (estimativa, ainda com um único usuário).

## 2. Stress (20 a 300 usuários, 1 minuto por nível)

| Usuários | Pedidos acumulados (média / máx.) | Req/s | p95 consultar estoque | p95 consultar pedidos | p95 emitir pedido | Falhas |
|---|---|---|---|---|---|---|
| 20 | 107 / 541 | 35,7 | 13,1 ms | 17,7 ms | 17,1 ms | 0,00% |
| 50 | 945 / 1.852 | 83,9 | 244 ms | 214 ms | 235 ms | 0,00% |
| 100 | 1.966 / 2.466 | 83,2 | 1,12 s | 1,13 s | 1,12 s | 0,00% |
| 200 | 3.383 / 4.082 | 61,7 | 3,49 s | 3,57 s | 3,51 s | 0,00% |
| 300 | 4.357 / 4.620 | 53,0 | 10,0 s | 9,99 s | 9,99 s | 16,51% |

Os limites são 300 ms para consultas e 500 ms para a emissão.

![Vazão e latência por nível de usuários](img/stress-vazao-latencia.png)

O que isso mostra:

- **O ponto de ruptura fica entre 50 e 100 usuários.** Com 50, tudo cumpre os limites, mas com pouca folga (a consulta
  de estoque chega a 244 ms, 81% do limite). Com 100, as três operações passam de 1 segundo.
- **As três operações ficam com a mesma latência em cada nível** (com 100 usuários: 1,12 s,
  1,13 s e 1,12 s), embora no experimento de volume a lista custe o
  dobro das demais. Isso indica espera em uma **fila comum**: o gargalo é o servidor atender uma requisição por vez,
  e não o custo individual de uma operação.
- **A vazão para de crescer**: de 84 req/s com 50 usuários para 83, 62 e 53 req/s com 100, 200 e 300 usuários. Mais
  usuários, menos requisições atendidas por segundo.
- **O volume de dados explode durante o teste**: de cerca de 100 para mais de 4.400 pedidos acumulados, com 2,9 GB
  trafegados (8,9 MB/s), em grande parte pela lista de pedidos.

## 3. Como os dois experimentos se explicam

Com o custo médio por requisição medido no experimento de volume (usando a mistura de operações do plano), dá para
estimar o teto de vazão de um servidor que atende uma requisição por vez: **capacidade ≈ 1 segundo ÷ custo por requisição**.
A tabela compara essa estimativa com o que o stress mediu. A demanda é de 1,8 req/s por usuário.

| Usuários | Pedidos acumulados (média) | Custo estimado por requisição | Capacidade estimada (req/s) | Demanda (req/s) | Vazão medida (req/s) |
|---|---|---|---|---|---|
| 50 | 945 | 6,59 ms | 152 | 90,0 | 83,9 |
| 100 | 1.966 | 11,9 ms | 84,3 | 180 | 83,2 |
| 200 | 3.383 | 22,0 ms | 45,4 | 360 | 61,7 |
| 300 | 4.357 | 29,6 ms | 33,8 | 540 | 53,0 (44,2 com sucesso) |

- Com 50 usuários, a capacidade estimada era maior que a demanda, e a vazão medida acompanhou a demanda.
- Com 100 usuários, a estimativa (84,3 req/s) praticamente coincide com a vazão medida (83 req/s): o sistema já
  trabalhava no limite.
- Com 200 e 300 usuários, a vazão medida ficou 30% a 40% **acima** da estimativa. É uma estimativa grosseira, e a
  diferença provavelmente vem de o tempo medido no experimento de volume incluir o cliente lendo a resposta sem
  sobreposição, o que não acontece sob concorrência. A tendência, porém, é a mesma: **o teto cai de cerca de 150 para
  85 e depois para menos de 50 req/s conforme os pedidos se acumulam**.
- Há um ciclo que se reforça: quanto mais pedidos são emitidos, mais lentas ficam todas as requisições, o que reduz o
  teto e aumenta a fila.

## 4. Falhas com 300 usuários

- 525 de 3.178 requisições falharam (16,5%), **todas sem resposta** (tempo esgotado em 10 s). O contador de respostas de
  erro (`falhas_http`) não aparece no resumo, ou seja, o servidor não devolveu nenhum 4xx ou 5xx: ele simplesmente não
  respondeu a tempo.
- **134 emissões de pedido ficaram sem confirmação** (`emissoes_sem_confirmacao`). Na primeira rodada do stress, a última
  listagem trazia 4.357 pedidos contra 4.296 emissões confirmadas, o que indica que **pelo menos 61 pedidos foram criados
  no servidor sem o cliente saber**. Nesta rodada a lista é lida por amostragem, então a conta não pode ser repetida.
- Consequência para o negócio: uma nova tentativa do usuário pode **duplicar o pedido**, e o estoque reservado por um
  pedido não confirmado fica preso.

## 5. Hipóteses do plano

| Hipótese | Veredito | Evidência |
|---|---|---|
| H1: a verificação de pedidos vencidos a cada requisição faz a latência crescer com o volume | **Confirmada** | A consulta de estoque vai de 0,79 ms (0 pedidos) a 48,5 ms (8.000), com 1 usuário |
| H2: a lista de pedidos sem paginação cresce com o volume | **Confirmada** | Cerca de 250 bytes por pedido (2 MB com 8.100) e custo duas vezes maior que a consulta de estoque |
| H3: o processo único satura com poucas dezenas de usuários | **Confirmada, com ressalva** | Ruptura entre 50 e 100 usuários, mas a capacidade depende do volume acumulado |

## 6. Recomendações

| Prioridade | Recomendação | Efeito esperado | Como validar |
|---|---|---|---|
| Alta | Verificar pedidos vencidos só quando o dia mudar (guardar a data da última verificação) ou manter um índice por data de emissão | A consulta de estoque deixa de crescer com o volume | Repetir o volume: o custo deve ficar quase constante até 8.000 pedidos |
| Alta | Paginar `GET /pedidos` e permitir filtro por status | Respostas de poucos KB em vez de MB | `bytes_lista_pedidos` constante por nível |
| Média | Tornar o relatório de demanda incremental (atualizar ao emitir e cancelar) ou usar cache | Custo constante do relatório | Repetir o volume: relatório estável |
| Média | Chave de idempotência na emissão de pedido | Nova tentativa sem duplicar pedidos | Teste funcional de emissão repetida e stress com emissões sem confirmação |
| Média | Limitar a fila e responder rápido sob sobrecarga (por exemplo, 503) em vez de segurar a requisição até o tempo esgotar | Falha rápida e previsível | Stress: sem esperas de 10 s |
| Baixa | Arquivar ou remover pedidos cancelados e concluídos | O volume deixa de crescer sem limite | Volume ao longo do tempo (soak) |

## 7. Limitações desta análise

- O k6 e a aplicação dividem a mesma máquina, então os números são **relativos**: servem para comparar execuções e
  achar gargalos, e não como capacidade de produção.
- O perfil de uso é estimado. No stress, cada usuário gera cerca de 1,8 req/s, bem mais que no load.
- Cada teste foi executado uma vez, sem repetições para medir a variação. A primeira rodada do stress, feita com uma
  versão anterior do script, apontou a mesma ruptura (entre 50 e 100 usuários).
- A estimativa de capacidade (seção 3) usa a mistura de operações do plano e assume crescimento linear.
- A lista de pedidos é interpretada pelo k6 em 1 de cada 25 consultas, então `pedidos_listados` é uma amostra.
- Os testes de spike e soak ainda não foram executados.

## 8. Próximos passos

1. Aplicar as duas recomendações de prioridade alta na aplicação, repetir o volume e o stress e comparar **antes e depois**.
2. Rodar spike e soak.
3. Incluir smoke e load no pipeline de CI, com os limites como critério de aprovação.
