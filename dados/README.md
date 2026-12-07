# Dados das execuções

Este diretório contém os dados que originaram as tabelas do trabalho de
conclusão de curso *Avaliação da Aplicação de Heurísticas no Treinamento de
Agentes por Aprendizado por Reforço em Simulação Automobilística*.

## `replicas_por_semente.csv`

Uma linha por execução avaliada: 3 condições × 8 sementes × 2 circuitos,
48 linhas. É a medição individual que está por trás de **todas** as médias
publicadas.

| Coluna | Significado |
|---|---|
| `condicao` | `rl_puro`, `rl_heuristica` (substitutiva) ou `rl_desvio` (aditiva) |
| `semente` | semente de inicialização, 0 a 7 |
| `circuito` | `treinamento` (694,02 m) ou `interlagos` (avaliação, 1.075,94 m) |
| `distancia_m` | distância percorrida em 300 s de simulação |
| `vel_media_kmh` | velocidade média no episódio |
| `vel_max_kmh` | velocidade de pico no episódio |
| `batidas` | contatos com os limites da pista |
| `ritmo_s` | **tempo médio de volta**, em segundos — a métrica das tabelas |

Cada execução treinou por 300 mil passos e foi avaliada em modo
determinístico, por 300 s em cada circuito.

## Como as tabelas são reproduzidas

Média e desvio-padrão amostral de `ritmo_s`, agrupados por `condicao` e
`circuito`:

```bash
python - <<'PY'
import csv, statistics, collections
linhas = list(csv.DictReader(open("dados/replicas_por_semente.csv")))
g = collections.defaultdict(list)
for x in linhas:
    g[(x["condicao"], x["circuito"])].append(float(x["ritmo_s"]))
for k, v in g.items():
    print(k, len(v), round(statistics.mean(v), 2), round(statistics.stdev(v), 2))
PY
```

Resultado:

| Condição | Circuito de treinamento | Circuito de avaliação |
|---|---|---|
| `rl_puro` | 36,60 ± 1,36 | 59,60 ± 3,56 |
| `rl_heuristica` | 36,36 ± 1,80 | 57,35 ± 4,84 |
| `rl_desvio` | 36,97 ± 1,47 | 55,71 ± 2,48 |

O **índice de desempenho** é a média dividida pelo limite calculado para a
linha central do circuito (40,8 s no treinamento, 56,7 s na avaliação), e a
**lacuna de transferência** é a diferença entre os dois índices:

| Condição | Índice (treino) | Índice (avaliação) | Lacuna |
|---|---|---|---|
| `rl_puro` | 0,897 | 1,051 | 0,154 |
| `rl_heuristica` | 0,891 | 1,011 | 0,120 |
| `rl_desvio` | 0,906 | 0,982 | 0,076 |

Os limites da linha central são obtidos com `train/linha_otima.py` sobre o
traçado de cada circuito; o procedimento está descrito no README principal.

## Reexecução

Para gerar os dados do zero, e não apenas recalcular as tabelas, veja
`train/replicar.sh` no README principal: são as mesmas 8 sementes por
condição, com os mesmos hiperparâmetros.
