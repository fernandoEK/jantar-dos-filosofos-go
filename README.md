# Jantar dos Filósofos em Go

Quatro versões do problema clássico do **Jantar dos Filósofos**, escritas em Go, para comparar **deadlock, starvation, concorrência e desempenho** entre estratégias de sincronização.

> Trabalho 1 de **Fundamentos de Processamento Paralelo e Distribuído**, Engenharia de Software, PUCRS (2026). Equipe: Eduardo Alcaria Lopes, Fernando Engelmann Kunst e Ethan Soares da Rosa.

## O problema

Cinco filósofos sentam em volta de uma mesa, com um garfo entre cada par. Para comer, cada um precisa dos dois garfos ao seu lado. Se todos pegarem o garfo da esquerda ao mesmo tempo, ninguém consegue o da direita e o sistema para.

## As quatro versões

| Versão | Estratégia | Resultado |
|---|---|---|
| `v0-sequencial` | Um filósofo de cada vez, sem concorrência (adaptada do exemplo do professor Cesar De Rose) | Referência sequencial |
| `v1-deadlock` | Cada garfo é um `sync.Mutex`; todos pegam o da esquerda e depois o da direita | Entrou em deadlock na rodada 1 nas 5 execuções |
| `v2-mesa-global` | Um mutex global na mesa: só um filósofo pega garfos e come por vez | Sem deadlock, mas as refeições ficam em fila |
| `v3-semaforo` | Um canal com 4 posições funciona como semáforo e deixa no máximo 4 filósofos disputarem os garfos | Sem deadlock e com 2 comendo ao mesmo tempo |

Parâmetros em todas: 5 filósofos, 20 ciclos cada (100 no total), 2 s pensando e 3 s comendo.

## Resultados

Média de cinco execuções de cada versão.

| Versão | Tempo total médio | Espera média | Maior espera | Máx. comendo juntos | Ciclos concluídos |
|---|---|---|---|---|---|
| V0 | 500,207 s | não se aplica | não se aplica | 1 | 20 de 20 em todos |
| V1 | deadlock | – | – | 0 | nenhum |
| V2 | 302,048 s | 9,801 s | 12,002 s | 1 | 20 de 20 em todos |
| V3 | 153,824 s | 2,498 s | 9,002 s* | 2 | 20 de 20 em todos |

*Na maior espera, V2 e V3 mostram o máximo observado nas 5 execuções. Na V0, as medições foram feitas no macOS; a V2 e a V3, no Windows.

## O que a análise mostrou

- **As quatro condições do deadlock aparecem na V1:** exclusão mútua, segura e espera, sem preempção e espera circular (P1 espera P2, que espera P3, até P5 esperar P1). O próprio Go detecta e encerra com `all goroutines are asleep - deadlock!`.
- **Os tempos batem com um modelo simples:** 2 s de pensar mais 300 s de comer divididos pelo número de filósofos comendo juntos. Deu 302 s com 1 comendo (V2) e cerca de 152 s com 2 (V3). A V0 fica em 500 s porque o pensar também é sequencial.
- **Mais sincronização não é melhor desempenho:** a V2 sincroniza mais que a V3 e levou quase o dobro do tempo, com espera média cerca de 4 vezes maior. O que pesa é o tamanho do trecho protegido: a V2 trava a mesa inteira enquanto alguém come, e a V3 só limita quantos entram na disputa.
- **Starvation:** não foi observada na V2 nem na V3, mas isso é uma observação nos testes, não uma garantia formal.

## Ambiente

- **Ambiente 1 (V0 e V1):** Go 1.27.0, macOS 26.6.1, Apple M3 Pro.
- **Ambiente 2 (V0, V2 e V3):** Go 1.27.0, Windows 10 Pro, AMD Ryzen 7 5700X.

As métricas de espera, simultaneidade e ciclos vieram de um módulo de telemetria usado nas medições, com resultados em CSV e gráficos feitos com `gonum/plot`. Esse módulo não está neste repositório, que traz as quatro versões do algoritmo.

## Tecnologias

- Go
- `sync.Mutex`, `sync.WaitGroup` e canais com buffer usados como semáforo

## Como executar

Pré-requisito: Go instalado.

```bash
go run ./v0-sequencial
go run ./v1-deadlock     # tende a travar logo na primeira rodada
go run ./v2-mesa-global
go run ./v3-semaforo
```

Cada versão imprime o que cada filósofo está fazendo e, no fim, o tempo total.

## Minha contribuição

Trabalho em trio. Minha parte principal foi a V0 (sequencial) e a V1 (versão com deadlock).
