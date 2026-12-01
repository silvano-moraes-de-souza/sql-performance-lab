<p align="center">
  <img src="docs/assets/banner.svg" alt="SQL Performance Lab" width="100%">
</p>

<p align="center">
  <a href="https://github.com/silvano-moraes-de-souza/sql-performance-lab/actions/workflows/ci.yml"><img src="https://github.com/silvano-moraes-de-souza/sql-performance-lab/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/python-3.11%2B-2a78d6" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/PostgreSQL-16-336791?logo=postgresql&logoColor=white" alt="PostgreSQL 16">
  <img src="https://img.shields.io/badge/EXPLAIN-ANALYZE%2C%20BUFFERS-ef4444" alt="EXPLAIN ANALYZE">
  <img src="https://img.shields.io/badge/license-MIT-52514e" alt="MIT">
  <a href="https://github.com/silvano-moraes-de-souza/30-days-data-eng"><img src="https://img.shields.io/badge/30%20dias-dia%2005-0b0b0b" alt="30 Dias de Dados e Engenharia de Software"></a>
</p>

> Oito consultas que são lentas em quase todo banco jovem, cada uma com sua correção, medida com `EXPLAIN (ANALYZE, BUFFERS)` sobre um milhão de pedidos. Cada correção é verificada para retornar exatamente as mesmas linhas da versão lenta, e o custo dos índices nas escritas também é medido.

<table>
<tr>
<td align="center"><b>8 de 8</b><br/>correções retornam exatamente as linhas<br/>da consulta lenta</td>
<td align="center"><b>5.141x</b><br/>keyset contra OFFSET na metade<br/>de 1M de pedidos</td>
<td align="center"><b>24 KB vs 63 MB</b><br/>BRIN contra B-tree num log de 2,9M de linhas,<br/>1,8 ms contra 0,9 ms</td>
<td align="center"><b>20x</b><br/>inserts mais lentos com 7 índices<br/>do que só com a chave primária</td>
</tr>
</table>

<sub>Todos os números vêm de <a href="bench/run.py">bench/run.py</a> e de <a href="results/">results/</a>.</sub>

**Conteúdo:** [Problema](#problema) · [Os oito casos](#os-oito-casos) · [Quickstart](#quickstart) · [Resultados](#resultados) · [Como funciona](#como-funciona) · [Decisões de engenharia](#decisoes-de-engenharia) · [Testes](#testes) · [Limitações](#limitacoes)

## Problema

Uma aplicação nova roda bem com alguns milhares de linhas. Um ano depois as mesmas páginas levam segundos, e a reação usual é adicionar índices até melhorar. Alguns ajudam, outros não fazem nada, e todos deixam as escritas mais lentas. A saída é ler o plano, corrigir a causa específica e medir.

Este lab carrega dados do [ShopFlow](https://github.com/silvano-moraes-de-souza/shopflow-datagen) no PostgreSQL 16 apenas com chaves primárias, o estado em que a maioria dos bancos começa, e trabalha oito consultas lentas comuns.

## Os oito casos

| Caso | Consulta | Correção | Por que funciona |
|---|---|---|---|
| `customer_history` | últimos 20 pedidos de um cliente | índice composto `(customer_id, ordered_at DESC)` | filtro e ordenação vêm do índice: 20 entradas lidas, sem sort |
| `login_email` | `WHERE lower(email) = ...` | índice de expressão sobre `lower(email)` | um índice sobre `email` não responde `lower(email)` |
| `pending_queue` | 50 pedidos pendentes mais antigos | índice parcial `WHERE status = 'pending'` | o índice guarda só as linhas que a consulta pode retornar |
| `month_revenue` | faturamento de um mês | `INCLUDE (status, total_cents)` | index-only scan: a tabela nunca é visitada |
| `event_log_day` | eventos de um dia num log append-only | BRIN sobre `event_at` | o log é escrito em ordem de tempo; um resumo por faixa de blocos basta |
| `deep_pagination` | uma página no meio de uma listagem | keyset (`WHERE order_id > last`) | `OFFSET` lê e descarta todas as linhas anteriores |
| `function_on_column` | pedidos feitos num dia | range sobre a coluna crua | `date(column) = x` esconde a coluna do seu índice |
| `items_of_order` | itens de um pedido | índice sobre a chave estrangeira | o Postgres não indexa chaves estrangeiras sozinho |

## Quickstart

```bash
git clone https://github.com/silvano-moraes-de-souza/sql-performance-lab
cd sql-performance-lab
docker compose up --build    # Postgres 16, dataset pequeno, todos os oito casos
```

Sem Docker (Python 3.11 ou 3.12; um PostgreSQL 16 embutido inicia para os testes):

```bash
uv sync
uv run pytest                                   # 25 testes contra um Postgres real
uv run sqllab generate --scale 1 --out data/sf1
uv run sqllab run --data data/sf1 --url postgresql://user:pass@localhost:5432/lab
uv run python -m bench.run                      # reconstrói results/ e os gráficos
```

## Resultados

Medido em um laptop (Intel Tiger Lake de 11ª geração, 6 núcleos, 24 GB de RAM, Windows 11) contra um PostgreSQL 16 embutido com configuração padrão (`shared_buffers` 128 MB). Tempo de execução de `EXPLAIN (ANALYZE, BUFFERS)`, mediana de 7 execuções depois de 2 aquecimentos. Cada JSON em [`results/`](results/) tem os planos, contagens de buffers, parâmetros, máquina e commit.

Escala 10 do ShopFlow: 1.000.000 de pedidos, 1.700.433 itens de pedido, 200.000 clientes, 2.920.432 eventos de pedido.

![Oito consultas lentas e suas correções](docs/assets/cases_scale_10.png)

| Caso | Como escrito | Correção | Speedup | Plano depois da correção |
|---|---:|---:|---:|---|
| Página no meio de uma listagem | 108 ms | 0,021 ms | 5.141x | Index Scan na chave primária, 5 páginas em vez de 8.110 |
| Login por e-mail, sem distinção de maiúsculas | 67,2 ms | 0,034 ms | 1.978x | Index Scan sobre `lower(email)` |
| Itens de um pedido | 65,0 ms | 0,045 ms | 1.444x | Index Scan sobre `order_id` |
| 50 pedidos pendentes mais antigos | 56,8 ms | 0,053 ms | 1.072x | Index Scan no índice parcial |
| Últimos 20 pedidos de um cliente | 52,7 ms | 0,088 ms | 599x | Bitmap Heap Scan + Sort |
| Eventos de um dia no log | 123 ms | 1,82 ms (BRIN) | 68x | Bitmap Heap Scan sobre 130 páginas |
| Pedidos feitos num dia | 45,9 ms | 1,27 ms | 36x | Bitmap Index Scan sobre `ordered_at` |
| Faturamento de um mês | 55,9 ms | 10,2 ms | 5x | Index Only Scan, 264 páginas em vez de 13.512 |

### As correções que não funcionaram, ou não como esperado

| Caso | Variante | Tempo | Tamanho do índice | O que aconteceu |
|---|---|---:|---:|---|
| Login por e-mail | índice sobre `email` | 69,7 ms | 9,9 MB | Ainda um sequential scan: o índice não responde `lower(email)` |
| Fila de pendentes | índice `(status, ordered_at)` | 0,17 ms | 47,2 MB | Rápido, mas o índice parcial tem 0,14 MB e é mais rápido (0,05 ms) |
| Últimos pedidos de um cliente | índice `(customer_id)` | 0,10 ms | 9,6 MB | Tão rápido quanto o composto nesta escala |
| Últimos pedidos de um cliente | índice `(customer_id, ordered_at DESC)` | 0,09 ms | 38,7 MB | O Postgres ainda escolheu bitmap + sort na escala 10; na escala 1 leu o índice em ordem sem sort (0,02 ms) |
| Faturamento de um mês | índice sobre `ordered_at` | 24,0 ms | 21,4 MB | 2,3x: ainda visita 13.083 páginas da tabela; o covering visita 264 |
| Eventos de um dia | B-tree sobre `event_at` | 0,89 ms | 62,6 MB | Duas vezes mais rápido que o BRIN (1,82 ms), e 2.670 vezes maior (BRIN: 24 KB) |

O resultado do índice composto merece uma segunda olhada. O cliente escolhido é o que tem mais pedidos, e mesmo assim o planejador julgou que buscar as linhas desse cliente e ordená-las era mais barato do que percorrer o índice composto. O índice composto compensa quando as linhas a ordenar crescem, o que a execução na escala 1 mostra no sentido contrário: lá ele foi usado em ordem e pulou o sort.

### O que os índices custam

Inserindo 100.000 pedidos, 3 execuções cada.

| Índices em `orders` | Execuções (s) | Mediana |
|---|---|---:|
| só chave primária | 0,32 a 0,40 | 0,40 s |
| chave primária + 7 índices | 5,38 a 10,0 | 7,97 s (20x) |

Os 7 são todos os índices que os casos de pedidos criam, incluindo as alternativas que perderam (o índice simples ao lado do covering, o índice completo ao lado do parcial). É nisso que "adicionar índices até melhorar" termina, e é por isso que as variantes perdedoras valem ser removidas.

### Escala 1 contra escala 10

| Caso | Escala 1 (100 mil pedidos) | Escala 10 (1M de pedidos) |
|---|---|---|
| Página no meio, OFFSET | 14,1 ms | 108 ms |
| Login por e-mail, sem índice | 14,9 ms | 67,2 ms |
| Itens de um pedido, sem índice | 7,1 ms | 65,0 ms |
| Itens de um pedido, com o índice | 0,01 ms | 0,04 ms |

As versões lentas crescem com a tabela; as corrigidas quase não se movem. Gráficos da escala 1: [`cases_scale_1.png`](docs/assets/cases_scale_1.png).

## Como funciona

### Um caso, várias variantes

[`cases.py`](src/sql_performance_lab/cases.py) define cada caso como uma lista de variantes. A primeira é a consulta como as pessoas costumam escrevê-la, numa tabela só com a chave primária. As outras são correções: um índice a criar, uma consulta reescrita, ou os dois. Alguns casos incluem uma correção que não funciona (um índice sobre `email` para um filtro `lower(email)`, um índice simples onde um parcial cabe), porque essas são as primeiras que as pessoas tentam.

### Medição

[`lab.py`](src/sql_performance_lab/lab.py) roda cada variante sozinha: derruba todos os índices que o caso pode criar, cria os índices da variante (tempo de construção e tamanho registrados), roda `ANALYZE`, aquece o cache com duas execuções e depois roda `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)` várias vezes. Guarda o tempo de execução mediano, os tipos de nó do plano da execução mediana e as contagens de buffers.

### Mesmas linhas ou não conta

Depois da cronometragem, o resultado de cada variante é buscado e comparado com o da primeira, linha a linha e em ordem. O benchmark aborta se qualquer correção mudar a resposta. Uma consulta mais rápida que retorna linhas diferentes é um bug, não uma otimização.

### Custo de escrita

[`write_cost`](src/sql_performance_lab/lab.py) insere 100.000 pedidos só com a chave primária, depois com todos os índices que os casos de pedidos criam, e compara os tempos.

## Decisões de engenharia

| Decisão | Alternativa | Motivo |
|---|---|---|
| `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)` | Cronômetro em volta de `execute` | Tempo de execução sem rede e sem overhead de cliente, mais o plano e as páginas tocadas, que explicam o tempo. |
| Mediana de 7 depois de 2 aquecimentos | Uma execução fria | Execuções frias medem o disco, não o plano. O cache quente é o estado normal de uma consulta quente. |
| Cada variante sozinha, outros índices derrubados | Adicionar índices cumulativamente | Caso contrário o planejador pode escolher um índice de uma variante anterior e a comparação perde o sentido. |
| Comparar as linhas de resultado de cada variante | Confiar na reescrita | Paginação keyset e reescritas de range são fáceis de errar sutilmente (off by one, fuso). O benchmark se recusa a salvar uma correção que mude a resposta. |
| Parâmetros escolhidos a partir dos dados (o cliente mais ocupado, o e-mail do meio) | ids fixos | Funciona em qualquer escala e evita escolher um caso fácil por acidente. |
| `VACUUM (ANALYZE)` depois de carregar | Só `ANALYZE` | Index-only scans precisam do visibility map, que só o VACUUM define. |
| Configuração padrão do Postgres | `work_mem`, `shared_buffers` ajustados | O objetivo é o desenho da consulta e do índice; ajustar o servidor borraria qual mudança fez o quê. |


## Testes

25 testes em Python 3.11, 3.12 e 3.13 no CI contra PostgreSQL 16, mais um job Docker Compose que roda todos os oito casos.

| O quê | Verificado por |
|---|---|
| Toda correção retorna as mesmas linhas da consulta lenta | um teste por caso |
| A correção remove o sequential scan | tipos de nó do plano da primeira e da última variante |
| Um índice sobre `email` não serve `lower(email)` | a variante de índice simples ainda planeja um `Seq Scan` |
| O índice covering dá um index-only scan | tipo de nó do plano |
| O índice parcial é menor que o completo; o BRIN é bem menor que o B-tree | `pg_relation_size` |
| Parâmetros são determinísticos; o teste de escrita limpa linhas e índices | consultas diretas |

## Limitações

- Só cache quente. Em disco frio as variantes lentas seriam bem mais lentas e as diferenças maiores; não medido aqui.
- Uma consulta por vez. Sob concorrência, sequential scans também competem por I/O e buffers com todo o resto.
- Configuração padrão num laptop. Um servidor ajustado muda os números absolutos e, às vezes, o plano.
- Consulta paralela está ligada (padrão do Postgres) e as variantes lentas a usam (`Gather` em seus planos). Execuções com ela desligada não foram medidas.
- O custo de escrita usa `INSERT ... SELECT` em uma transação. Muitos inserts pequenos vindos de uma aplicação também pagam overhead por statement.
- `pg_trgm` para busca com `LIKE '%term%'` não é coberto: o servidor embutido usado localmente não traz a extensão.


## Estrutura do projeto

```
src/sql_performance_lab/
  db.py          ShopFlow para Postgres, só chaves primárias, mais um log de eventos append-only
  cases.py       os oito casos e suas variantes
  lab.py         drop, create, ANALYZE, aquecer, EXPLAIN ANALYZE, comparar linhas; custo de escrita
  cli.py         sqllab generate | run
bench/           benchmark em duas escalas, gráficos, helper de Postgres embutido
results/         saída do benchmark (JSON com planos, buffers, máquina e commit)
tests/
```

## Parte da série

Dia 05 de [30 Dias de Dados e Engenharia de Software](https://github.com/silvano-moraes-de-souza/30-days-data-eng). Dados de [shopflow-datagen](https://github.com/silvano-moraes-de-souza/shopflow-datagen) (dia 00), as mesmas tabelas que [ecommerce-data-pipeline](https://github.com/silvano-moraes-de-souza/ecommerce-data-pipeline) (dia 01) carrega.

## Autor

**Silvano Moraes de Souza** · [LinkedIn](https://www.linkedin.com/in/silvano-moraes-de-souza) · [Portfólio](https://silvanomsouza.vercel.app/)
